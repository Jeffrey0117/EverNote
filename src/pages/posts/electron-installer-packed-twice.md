---
layout: ../../layouts/PostLayout.astro
title: 同一份 React，我的安裝檔裝了兩次
date: 2026-12-23T17:56
description: 聲聲慢的安裝檔從 1,224 MB 瘦到 1,035 MB，最有意思的發現是 Vite 已經打包過的套件又被 electron-builder 整包塞進去一次；順便讓「缺後端、缺模型」的安裝檔再也打不出來
tags:
  - Electron
  - 打包
  - Vite
---

[聲聲慢](/EverNote/posts/shengshengman-intro) 的完整安裝檔一直是 1.2 GB。

我一直覺得這很合理。
裡面有四個語音模型，光標點模型就兩百多 MB，辨識模型也有兩百多 MB，串流模型更大。

模型大，安裝檔就大，天經地義。

直到有一天我把裝好的資料夾打開，一個一個看。

模型確實大，但除了模型以外，還有一堆不該在那裡的東西。

**同一份 React，在裡面躺了兩次。**

## 已經打包過的，又被打包一次

先講一下 Electron app 的畫面是怎麼來的。

畫面那邊我用 [Vite](https://vite.dev/) 建置：它會把 React、圖示庫、通知元件這些畫面要用的套件，全部打成幾個 JS 檔，放在 `src/dist`。

到這一步，React 已經「進去」了。
畫面執行時讀的是 `src/dist` 裡那幾個檔，根本不會再去 `node_modules` 找 React。

然後輪到 [electron-builder](https://www.electron.build/) 做安裝檔。

它有一條很單純的規則：**`package.json` 裡 `dependencies` 列的套件，整包複製進 `app.asar`。**

[`app.asar`](https://www.electronjs.org/docs/latest/tutorial/asar-archives) 是 Electron 把程式碼包成一個檔的格式，有點像 zip，只是不壓縮、可以直接讀。

問題就在這裡。

我的 `react`、`react-dom`、`lucide-react`、`sonner`、`next-themes` 都寫在 `dependencies`。
因為一開始用 `npm install react` 裝的時候，它預設就是進 `dependencies`。

於是 electron-builder 很盡責地把這五個套件的完整原始碼，連同 **2,598 個 `.map` 檔**，一起塞進安裝檔。

`.map` 是 source map，除錯時把壓縮後的程式對回原始碼用的，使用者這輩子都用不到。

一份在 `src/dist` 裡（真的會用到），一份在 `node_modules` 裡（永遠不會被讀）。

### 為什麼平常不會發現

因為 app 完全正常。

多出來的那份不會出錯、不會變慢，只是安靜地佔空間。
沒有警告，沒有 log，什麼都沒有。

一般網頁專案不會遇到這個問題，因為部署的時候只上傳 `dist`，`node_modules` 根本不會跟著走。
Electron 不一樣，主行程（跑 Node 的那一半）真的需要 `node_modules` 裡的東西，像是資料庫的 [better-sqlite3](https://github.com/WiseLibs/better-sqlite3)、抓鍵盤的 [uiohook-napi](https://github.com/SnosMe/uiohook-napi)。

所以 electron-builder 只能看 `dependencies` 來猜「哪些是執行時要的」。
**你寫在 `dependencies`，它就當你要。**

### 改法是換個抽屜放

規則變成：

| 套件誰在用 | 放哪 | 會進安裝檔嗎 |
|------------|------|--------------|
| 主行程（Node 那邊）執行時要 `require` 的 | `dependencies` | 會，而且必須會 |
| 只有畫面用、Vite 已經打包進 `src/dist` 的 | `devDependencies` | 不會，也不需要 |
| 建置工具（Vite、Tailwind、ESLint） | `devDependencies` | 不會 |

React 那五個搬到 `devDependencies`，就這樣。

`npm install` 還是會把它們裝回來，開發跟 Vite 建置完全不受影響。
差別只在 electron-builder 不會再複製它們。

另一條路是在 `files` 裡一個一個排除 `node_modules/react` 這些資料夾。
但套件一多一定會漏，下次新裝的畫面套件也不會自動被排除。
放對抽屜，等於讓「誰會進安裝檔」跟著分類走，不用靠我記得。

我順手把專案的說明檔也補上這條，不然下一次 `npm install 某個畫面套件`，它又會默默跑回 `dependencies`。

## 其他順手搖掉的

打開資料夾之後，其實還翻到不少東西。

模型資料夾裡有測試音檔和範例腳本，是下載模型時一起來的。
串流模型同時有原版和 int8 量化版（量化就是把數字的精度降低，換更小的檔案），程式只會用其中一個。
Chromium 的介面語系檔有 55 個，聲聲慢只需要英文、簡中、繁中三個。
`better-sqlite3` 把整份 SQLite 的 C 原始碼也帶進來了，那是編譯時才用的。

這些都是在 `package.json` 的 [`files` 跟 `extraResources`](https://www.electron.build/configuration/contents) 裡寫清楚「只要哪幾個檔」解決的。

模型那段我從「整個資料夾帶走」改成逐檔列出：

```json
{
  "from": "poc-sherpa/sherpa-onnx-paraformer-zh-2023-09-14",
  "to": "sherpa-backend/poc-sherpa/sherpa-onnx-paraformer-zh-2023-09-14",
  "filter": ["model.int8.onnx", "tokens.txt"]
}
```

語系檔則是 Windows 設定加一個 `electronLanguages`：

```json
"win": {
  "electronLanguages": ["en-US", "zh-CN", "zh-TW"]
}
```

全部加起來，安裝檔從 **1,224 MB 變 1,035 MB**，裝好之後從 1,735 MB 變 1,419 MB。

模型還是大頭，這個我認了。
但那 189 MB 是執行時根本用不到的東西，不該讓使用者下載。

想看更一般的 Electron 瘦身方法，可以看之前寫的：[Electron 肥是你不會 Tree Shaking](/EverNote/posts/electron-tree-shaking)。

### 一個差點讓我更肥的坑

改設定的時候我想：「Windows 要排除的東西，寫在 `win` 區塊裡的 `files` 就好。」

結果打出來，**整個專案都進了 `app.asar`**。
整個專案資料夾都進去了，連測試跟文件都在。

原因是 electron-builder 的平台區塊（`win`、`mac`）如果自己寫了 `files`，它不是「再加幾條」，而是**整個取代上層的 `files`**。
我在 `win` 裡只寫了幾條排除，等於上層那串「只收這些」的清單直接消失了。

所以排除規則一律寫在上層，平台區塊不碰 `files`。
我還寫了一條測試專門擋這件事，因為這種錯不會報錯，只會讓安裝檔變胖。

## 打包工具只會「警告一下」

瘦身做完，我順便處理了另一件一直讓我不安的事。

聲聲慢的辨識跑在一個 Python 寫的後端上，打包時要先用 [PyInstaller](https://pyinstaller.org/) 把它變成 exe（就是你雙擊的那種程式檔，不用另外裝 Python），再讓 electron-builder 把 exe 和模型放進安裝檔。

那如果忘了先建後端呢？

electron-builder 的做法是：**印一行警告，然後繼續打。**

`extraResources` 指到一個不存在的資料夾，它覺得沒什麼大不了。
最後產出一個 1 GB 的安裝檔，看起來一切正常，裝起來按下錄音鍵——沒反應，因為根本沒有後端。

模型少一個檔也一樣，後端有時候比 Python 原始碼還舊也一樣（改了 code 忘了重建）。

打一次安裝檔要十分鐘，打完還要裝起來試才知道壞了。
這種錯，越晚發現越貴。

### 用 beforePack 把門關起來

electron-builder 有一個 [`beforePack`](https://www.electron.build/hooks) 掛鉤，在真正開始複製檔案之前會呼叫你指定的腳本。
**腳本丟出錯誤，整個打包就停下來。**

```json
"build": {
  "beforePack": "./scripts/packaging-checks.cjs"
}
```

腳本做的事很樸素，就是一張清單一張清單對：

```javascript
async function beforePack(context) {
  const problems = findProblems({
    projectDir: context.packager.projectDir,
    platform: context.electronPlatformName,
    config: context.packager.config,
  });
  if (problems.length > 0) {
    throw new Error(`打包前檢查沒過，這樣打出來的安裝檔不能用：\n  - ${problems.join("\n  - ")}`);
  }
}
```

`findProblems` 裡檢查三件事：

後端 exe 在不在，而且**修改時間要比三個 Python 原始檔都新**，不然代表改了 code 沒重建。
畫面的三個 HTML 在不在 `src/dist`。
每個模型的每個必要檔在不在，而且**大小不能小於實際大小的八成左右**。

最後那個大小門檻是被下載中斷教訓出來的。
下載到一半斷掉的模型檔「存在」，只是只有幾十 MB，光檢查有沒有這個檔會放它過去。

輕量版安裝檔不帶模型（第一次開啟時才下載），所以腳本會先看設定裡有沒有要包模型，沒有就跳過模型檢查。

現在缺任何東西，打包在開始複製檔案之前就停。
缺後端或缺畫面時，錯誤訊息會直接告訴你該跑哪個指令補。

## 安靜的錯最貴

這次修的幾個坑，我都是碰巧才發現的。
**它們一個錯都沒報。**

React 被裝兩次，app 照跑。
平台區塊的 `files` 蓋掉上層，打包照過。
缺後端的安裝檔，照樣產出一個漂亮的 `.exe`。

會當掉的 bug 反而好處理，它自己會跳出來找你。
安靜的，只能我自己去翻，或者先把門關上。

這次兩個都做了。

其實還有些東西可以聊，像是：

- **後端 exe 也能瘦** — PyInstaller 打完之後，[OpenCC](https://github.com/BYVoid/OpenCC)（簡繁轉換）和 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)（語音辨識引擎）帶了一堆編譯用的 `.lib`、標頭檔和命令列工具，刪掉省 8 MB
- **下載腳本在 Windows 上被 ✅ 弄當** — 輸出被導到檔案時，Python 預設編碼印不出 emoji，要設 `PYTHONUTF8`

這兩件寫在續篇：[一個打勾符號，讓我的下載腳本只在打包時當掉](/EverNote/posts/python-emoji-crash-when-redirected)。

GitHub Repo: [Jeffrey0117/SpeakSlow](https://github.com/Jeffrey0117/SpeakSlow)
