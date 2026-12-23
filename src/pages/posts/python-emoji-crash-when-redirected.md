---
layout: ../../layouts/PostLayout.astro
title: 一個打勾符號，讓我的下載腳本只在打包時當掉
date: 2026-12-23T18:05
description: Windows 上的 Python 在終端機印 ✅ 沒事，輸出一被導走就 UnicodeEncodeError；順便把 PyInstaller 的 --collect-all 多收的 8 MB 編譯用檔案清掉
tags:
  - Python
  - Windows
  - 打包
---

上一篇 [同一份 React，我的安裝檔裝了兩次](/EverNote/posts/electron-installer-packed-twice) 講的是 Electron 那一半。

這篇講 [聲聲慢](/EverNote/posts/shengshengman-intro) 的另一半：Python 寫的辨識後端。

打包前有一支腳本負責下載語音模型。
我自己在終端機跑過幾十次，從來沒出過事。

然後我把它接進 `npm run dist:win`，讓打包流程自動呼叫它。

它當掉了。

**當掉的原因是一個 ✅。**

## 終端機裡好好的

下載腳本每裝好一個模型，會印一行：

```python
print(f"  ✅ 完成: {folder}")
```

我在 Windows Terminal 裡跑，一切正常，打勾漂漂亮亮。

換成被 Node 叫起來、輸出被導走的時候，就變成這樣：

```
UnicodeEncodeError: 'cp950' codec can't encode character '\u2705' in position 2: illegal multibyte sequence
```

同一支腳本，同一台電腦，同一個 Python 3.12。
我自己跑了幾十次都沒事，一開始完全想不到問題在哪。

唯一的差別，是輸出給螢幕看，還是被導到別的地方。

### cp950 是誰

[cp950](https://zh.wikipedia.org/wiki/%E4%BB%A3%E7%A2%BC%E9%A0%81950) 是繁體中文 Windows 的預設編碼，基本上就是 Big5 加一點擴充。

它認得「完成」兩個字，但不認得 ✅。
Big5 誕生的年代，emoji 還沒出生。

### 為什麼螢幕上沒事

Python 對 Windows 的終端機有特別待遇。

從 3.6 開始（[PEP 528](https://peps.python.org/pep-0528/)），輸出是真的終端機時，Python 改用 Windows 的 Unicode 終端機 API 寫字，不經過 cp950，所以編碼上不會出錯（畫不畫得出來是字型的事）。

但輸出被導到檔案或管線（pipe，就是一個程式的輸出接到另一個程式的輸入）時，Python 不知道對面是誰，只好用系統預設編碼。
繁中 Windows 上就是 cp950，英文 Windows 上是 cp1252。

我自己重現了一次，三行就看得出來：

```bash
python -c "print('✅')"              # 在 Windows Terminal 裡：正常
python -c "print('✅')" > out.txt    # 導到檔案：UnicodeEncodeError
PYTHONUTF8=1 python -c "print('✅')" > out.txt   # 正常
```

npm 腳本串接、CI、輸出被接成管線的子程序，都會落在「被導走」這一種。
就算 Node 用 `stdio: "inherit"` 把終端機傳下去，只要上一層本來就被導走，一樣會中。

**所以這種 bug 有一個很賤的特性：開發者自己永遠測不到。**

## 三種修法

| 做法 | 改哪裡 | 代價 |
|------|--------|------|
| 拿掉 emoji，改印 `[OK]` | Python 腳本 | 最保險，但每支腳本都要記得 |
| 腳本開頭 `sys.stdout.reconfigure(encoding="utf-8")` | Python 腳本 | 只救這一支，別支照當 |
| 呼叫的人帶 `PYTHONUTF8=1` | 叫 Python 的那一邊 | 一次救整個子程序，包括它 import 的套件 |

`PYTHONUTF8=1` 會打開 Python 的 [UTF-8 模式](https://docs.python.org/3/library/os.html#utf8-mode)：不管系統預設編碼是什麼，輸入輸出和開檔一律用 UTF-8。

我選第三種。
原因是下載腳本不是唯一會印中文的東西，它呼叫的套件也可能印。
在呼叫端一次設好，比在每支腳本裡補洞可靠。

Node 那邊就是一行：

```javascript
spawnSync(python, ["download_all_models.py"], {
  stdio: "inherit",
  env: { ...process.env, PYTHONUTF8: "1" },
});
```

CI 的 workflow 裡也設了同一個環境變數。

Python 官方也覺得這個預設很坑，[PEP 686](https://peps.python.org/pep-0686/) 已經定案，從 3.15 起 UTF-8 模式就是預設。
但我的專案釘在 3.12，裝的人電腦上也不一定是新版，所以還是自己帶著。

## PyInstaller 多收的 8 MB

後端在打包時會用 [PyInstaller](https://pyinstaller.org/) 變成一個資料夾的 exe，使用者不用裝 Python 就能跑。

sherpa-onnx（語音辨識引擎）和 [OpenCC](https://github.com/BYVoid/OpenCC)（簡繁轉換）這種帶原生程式的套件，PyInstaller 自己追不到全部的檔，所以我用 `--collect-all` 叫它整包收。

整包收就是真的整包收。

打完翻 `_internal` 資料夾，裡面有：

OpenCC 的靜態庫、C 的標頭檔，還有它的命令列工具。
sherpa-onnx 的 `.lib` 和標頭檔。

這些是「拿這個套件去編譯別的程式」才用得到的東西。
Python 執行時一個都不會載入。

### 打完再剪

`--collect-all` 沒有「收一半」的選項，所以我選擇打完之後再剪：

```javascript
const prune = [
  path.join("opencc", "clib", "lib"),
  path.join("opencc", "clib", "bin"),
  path.join("opencc", "clib", "include"),
  path.join("sherpa_onnx", "include"),
];
for (const relative of prune) {
  rmSync(path.join(internal, relative), { recursive: true, force: true });
}
// sherpa_onnx/lib 底下只刪 .lib，.dll 留著
```

剪完印一行省了多少，這次是 **8.1 MB**。

跟上一篇的 189 MB 比起來不多。
但這些檔案躺在使用者電腦上，一次都不會被載入。

### 順手關掉 UPX

[UPX](https://upx.github.io/) 是一個壓縮執行檔的工具，PyInstaller 偵測到電腦上有裝就會自動拿來壓 DLL。

聽起來是好事，問題有兩個。

有沒有裝 UPX 每台電腦不一樣，同一份程式碼在兩台電腦打出來的東西就不一樣。
被 UPX 壓過的 DLL 也常被防毒軟體誤判，因為很多惡意程式也這樣壓（這是常見說法，我自己沒遇過）。

所以 PyInstaller 指令加了 `--noupx`，明講不用。
打包的結果應該只取決於程式碼，不該取決於打包的人裝了什麼。

## 兩個坑，同一個教訓

✅ 那個坑跟 UPX 那個坑，本質一樣：**結果取決於執行環境，而不是程式碼。**

開發時最容易測的環境，偏偏是最不像正式環境的那一個。

所以現在我寫給打包流程用的腳本，一律假設輸出會被導走、環境變數要自己帶、外部工具要明講用或不用。
寫起來多幾行。
換來的是：打包的人換成誰，結果都一樣。

GitHub Repo: [Jeffrey0117/SpeakSlow](https://github.com/Jeffrey0117/SpeakSlow)
