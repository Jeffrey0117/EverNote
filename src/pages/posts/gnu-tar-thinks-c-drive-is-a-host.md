---
layout: ../../layouts/PostLayout.astro
title: 在 tar 眼裡，C 槽是一台電腦
date: 2026-12-23T18:20
description: 聲聲慢的輕量版在 Windows 上下載完模型卻永遠解不開，因為 Git 帶的 GNU tar 把 C:\ 的冒號當成「遠端主機:路徑」；錯誤訊息還一起把人往「壓縮檔壞了」的方向帶
tags:
  - Windows
  - Electron
  - 命令列工具
---

[聲聲慢](/EverNote/posts/shengshengman-intro) 有一個輕量版安裝檔，不帶語音模型。

第一次打開時才去下載模型，下載完解壓，就能用了。

v1.0.30 跟 v1.0.31 的輕量版都是這樣出貨的。

然後我實機跑了一次完整流程：模型下載了 225 MB，進度條跑完，畫面卻一直停在「準備中」。

**下載是成功的，解壓永遠失敗。這兩版的輕量版，裝了等於不能用。**

## 兩行錯誤，一行是真的

log 裡的錯誤是這樣：

```
tar (child): Cannot connect to C: resolve failed
bzip2.exe: Compressed file ends unexpectedly;
	perhaps it is corrupted?
```

我在暫存資料夾做了一個小壓縮檔，在自己電腦上重現，跳出來的就是這兩段。

第二段特別壞。
bzip2 說「壓縮檔可能壞了」，看到這句，直覺會去懷疑下載不完整、伺服器給錯檔。

但壓縮檔完全沒壞。
真正的線索在第一行：**tar 想連線到一台叫做 `C` 的主機。**

## 冒號在 tar 眼裡是網路位址

[tar](https://www.gnu.org/software/tar/) 是 Unix 世界打包檔案的老工具，`.tar.bz2` 就是先用 tar 包、再用 bzip2 壓。

GNU 版的 tar 有一個古老的功能：可以直接讀寫另一台機器上的磁帶機。
寫法是 `主機名:路徑`，像這樣：

```bash
tar -xf backupserver:/dev/tape
```

這是磁帶備份年代留下來的設計（說明在 [GNU tar 手冊的 Remote Tape Server](https://www.gnu.org/software/tar/manual/html_node/Remote-Tape-Server.html)）。

GNU tar 自己的說明裡，也有一個專門關掉這個行為的參數：

```
--force-local    archive file is local even if it has a colon
```

「就算有冒號，也是本機檔案」。
這個參數就是給這種情況用的。

那 Windows 的路徑長怎樣？

```
C:\Users\me\AppData\Roaming\聲聲慢\models\model.tar.bz2
```

冒號前面是 `C`，後面是路徑。
GNU tar 看了一眼：喔，主機 `C`，路徑 `\Users\me\...`，我去連連看。

連不到，失敗。
我推測是 tar 沒有吐資料給 bzip2，bzip2 拿到空的輸入，就說壓縮檔「意外結束」。

**兩行都沒說謊，但第二行只是第一行的後果，看起來卻像另一個問題。**

## 為什麼只有某些電腦會壞

Windows 10 其實內建了 tar，在 `C:\Windows\System32\tar.exe`。
微軟在 2017 年底的 Insider 組建 17063 加進來（[官方公告](https://devblogs.microsoft.com/commandline/tar-and-curl-come-to-windows/)），隔年春天的 1803 正式版就有了。

但它不是 GNU tar，是 [bsdtar](https://www.libarchive.org/)（libarchive 那一套），沒有遠端磁帶這個功能，看到 `C:` 就當成一般路徑。

問題是，很多開發者的電腦上不只一個 tar。

[Git for Windows](https://gitforwindows.org/) 會帶一個 GNU tar，放在它自己的 `usr\bin` 底下。
只要那個資料夾在 PATH（系統找指令的資料夾清單）上、又排在 System32 前面，Electron 用 `spawn("tar")` 叫到的就是它。

我自己的電腦剛好兩個都有：

```
$ /usr/bin/tar --version
tar (GNU tar) 1.35

$ /c/Windows/System32/tar.exe --version
bsdtar 3.8.9 - libarchive 3.8.9 ...
```

同一個壓縮檔、同一個 `C:\` 路徑，bsdtar 解得開，GNU tar 去找主機 `C`。

所以這是一個「乾淨的 Windows 上沒事，PATH 上有 Git 那個 tar 就會壞」的 bug。
開發者的電腦最容易中，但輕量版的下載流程沒在實機上完整跑過一遍，就這樣出貨了兩版。

## 能想到的修法

| 做法 | GNU tar | bsdtar | 問題 |
|------|---------|--------|------|
| 加 `--force-local`，叫 GNU tar 別把冒號當主機 | 解得開 | `Option --force-local is not supported` | 叫到 bsdtar 就換它壞 |
| 寫死 `C:\Windows\System32\tar.exe` | — | 解得開 | 舊版 Windows 或被精簡過的系統可能沒有 |
| 換成 Node 的解壓套件 | — | — | 要再多一個依賴，可能還要另外找 bz2 支援 |
| **工作目錄設成目標資料夾，只傳檔名** | 解得開 | 解得開 | 壓縮檔要跟解壓目標在同一層，否則跨磁碟又會出現冒號 |

`--force-local` 是最直覺的。
我實際試了，GNU tar 加上它就正常。

但 bsdtar 不認得這個參數，直接報錯退出。
而程式不知道 PATH 上會找到哪一個 tar，所以加了也只是把 bug 換到另一群人身上。

### 讓冒號根本不出現

最後的做法是換個角度：**不要讓指令裡出現冒號。**

`spawn` 是 Node 啟動外部程式的函式，`cwd` 是那個程式的工作目錄，也就是「站在哪個資料夾執行」。
下面是簡化過的版本：

```javascript
const archiveDir = path.dirname(tarPath);
const archiveName = path.basename(tarPath);
const relFromTarget = path.relative(targetRoot, archiveDir);
const archiveArg = relFromTarget
  ? path.join(relFromTarget, archiveName).split(path.sep).join("/")
  : archiveName;

spawn("tar", ["-xjf", archiveArg], { cwd: targetRoot });
```

`cwd` 設成要解壓到的資料夾，壓縮檔只傳檔名或相對路徑。
原本的 `-C 目標資料夾` 也不需要了，因為已經站在那裡。

指令從

```
tar -xjf C:\...\model.tar.bz2 -C C:\...\models
```

變成

```
tar -xjf model.tar.bz2
```

沒有冒號，GNU tar 跟 bsdtar 都沒有東西可以誤會。

修正在發現的當天（11 月 7 日）就跟著 v1.0.32 出去了。
修好之後用一個獨立的使用者資料夾實機跑一遍（不碰我自己正在用的那份）：下載 225 MB、解壓、驗證，全過，64 秒。

## 冒號又溜回來了

這件事還有後續。

聲聲慢除了主模型，還有一個串流模型，下載流程是另一段程式碼。
那段把壓縮檔下載到系統的暫存資料夾（`os.tmpdir()`），再解壓到使用者資料夾。

平常兩個都在 C 槽，相對路徑算出來是 `..\..\Temp\xxx.tar.bz2` 這種，沒有冒號。

但如果使用者資料夾跟暫存資料夾在不同磁碟呢？

`path.relative` 在跨磁碟的時候沒辦法算相對路徑，只能回傳絕對路徑。
**冒號又回來了。**

所以下一版（v1.0.33）把壓縮檔一律下載到解壓目標的同一層，相對路徑永遠只是檔名。
再後來，三份「下載、解壓、刪壓縮檔」的程式碼也併成同一個函式，規則只寫一次。

### 用測試把規則釘住

這個 bug 的規則其實很單純：**丟給 tar 的參數裡，不准有冒號。**

所以測試就直接檢查這件事：把 `spawn` 換成一個假的，記下它收到什麼參數，然後一個一個看。

```javascript
for (const arg of args) {
  assert.ok(!arg.includes(":"), `參數帶冒號會讓 GNU tar 當成遠端主機：${arg}`);
}
assert.equal(opts.cwd, root);
assert.deepEqual(args, ["-xjf", "model.tar.bz2"]);
```

測試不需要真的有 GNU tar，也不需要 Windows。
在任何一台機器上跑，只要有人改壞了，它就會說出原因。

## 你不知道 spawn("tar") 會叫到誰

這次學到的是：**在 Windows 上 `spawn("tar")`，你不知道會叫到誰。**

同樣叫 `tar`，可能是微軟的 bsdtar，可能是 Git 帶的 GNU tar，可能是使用者自己裝的別的版本。
它們對同一個參數的理解可以完全不同。

與其猜會叫到哪一個、再針對它加參數，不如把參數寫成每一個版本都不會誤會的樣子。

這次是拿掉冒號。
下次換成別的指令，大概也是同一招：**找出所有版本都同意的那一小塊，只用那一塊。**

GitHub Repo: [Jeffrey0117/SpeakSlow](https://github.com/Jeffrey0117/SpeakSlow)
