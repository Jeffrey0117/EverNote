---
layout: ../../layouts/PostLayout.astro
title: 122 次貼上，0 次還原
date: 2026-12-23T18:33
description: 聲聲慢「貼完把你原本的剪貼簿還回去」這個功能，在 log 裡一次都沒成功過，也一次都沒報錯過。原因是 Electron 的剪貼簿改成回傳 Promise，而一個 Promise 永遠不等於字串
tags:
  - Electron
  - JavaScript
  - 除錯
---

[聲聲慢](/EverNote/posts/shengshengman-intro) 把聽寫的文字送到游標處，靠的是剪貼簿。

先把文字放進剪貼簿，再模擬按下 Ctrl+V。

這有一個副作用：你原本剪貼簿裡的東西會被蓋掉。
剛複製的網址、帳號、一段要貼的文字，講一句話就沒了。

所以聲聲慢有一段程式負責善後：**貼上之前先記住你原本的剪貼簿，貼完再還回去。**

這段程式碼一直都在。
它的 log 也一直都在。

某天我去數了一下 log：

```text
貼上：122 次
已還原：0 次
還原失敗的警告：0 次
```

一百多次貼上，沒有一次還原成功。
更詭異的是，也沒有一次失敗。

**這段程式從來沒有跑到過。**

## 一個永遠成立的不等式

還原的程式長這樣（簡化過：省略了寫回後讀回驗證、失敗就退避重試最多四次的部分）：

```javascript
const originalClipboard = clipboard.readText();
clipboard.writeText(text);
pressCtrlV();

setTimeout(() => {
  // 剪貼簿已經被別人改過了，就別亂還原
  if (clipboard.readText() !== text) return;

  clipboard.writeText(originalClipboard);
  log("已還原");
}, 400);
```

中間那個 `if` 是好意。
如果貼完之後，使用者又自己複製了別的東西，剪貼簿就不再是聽寫的文字，這時候不該把它蓋回去。

問題是，`clipboard.readText()` 回傳的已經不是字串了。

它回傳的是 Promise。

一個 Promise 跟一個字串用 `!==` 比，永遠是 true。
所以每一次都走進 `return`，每一次都安靜地離開。

沒有例外，因為比較兩個不同型別的值是完全合法的 JavaScript。
沒有警告，因為程式覺得「剪貼簿被別人改過了」是正常情況，本來就該安靜退出。

### 剪貼簿為什麼變成 Promise

[Electron](https://www.electronjs.org/) 依照 [RFC 0019](https://github.com/electron/rfcs/blob/main/text/0019-clipboard-rearchitecture.md) 把剪貼簿模組重新設計，對齊瀏覽器的 [W3C Clipboard API](https://w3c.github.io/clipboard-apis/)。

[官方的 breaking changes](https://github.com/electron/electron/blob/main/docs/breaking-changes.md) 寫得很清楚：

```text
clipboard.readText() returns Promise<string>.
clipboard.writeText(text) returns Promise<void>.
```

這個改動列在 **Electron 44.0**。
聲聲慢這個 repo 的紀錄從第一筆開始，裝的就是 `^45.2.1`。

（修的時候，commit 訊息跟程式註解都寫成「Electron 45 改的」，那是憑印象寫的；寫這篇時對了官方文件，才發現是 44，不影響結論。）

**這個 repo 從第一筆起裝的就已經是 Promise 版的剪貼簿，所以還原這段程式很可能從來沒成功過。**
手上的 log 能直接證明的，是那 122 次。

## 被吃掉的不只是還原

同一顆雷還炸到了另一個地方。

聲聲慢有個操作模式，可以用講的叫它「把選取的文字轉繁體」「翻譯這段」。
它抓選取文字的方式，也是透過剪貼簿：先模擬 Ctrl+C，再讀剪貼簿。

```javascript
const selection = clipboard.readText();
if (!selection || selection.trim() === "") return;
```

這次就沒那麼安靜了。
Promise 沒有 `.trim()`，直接丟 `TypeError`。

轉繁體、轉簡體、翻譯，這幾個指令全壞。

同一個原因，兩種死法：
**拿去比較的，安靜地永遠走錯路；拿去呼叫方法的，大聲地炸掉。**
而安靜的那個，比較難抓。

## 怎麼確定是這個原因

數 log 只能證明「沒有還原」，不能證明「是這個原因」。

真正讓我確定的，是另一個數字：
當下剪貼簿裡的文字長度，正好等於最後一次聽寫的字數。

也就是說，剪貼簿裡躺著的就是最後一次聽寫的內容。
使用者原本複製的東西，早就被蓋掉了，沒有任何地方告訴他。

## 不管哪一版都要能用

最直接的修法是全部補上 `await`。

但我想到另一件事：
這個 bug 存在，是因為程式假設了某一版 Electron 的行為，而那個假設在升級時無聲失效。
如果只是把假設換成「現在是非同步」，下次再變，又是同一個故事。

所以我包了一層：

```javascript
const isThenable = (v) => !!v && typeof v.then === "function";

async function readText() {
  try {
    const v = clipboard.readText();
    const text = isThenable(v) ? await v : v;
    return typeof text === "string" ? text : "";
  } catch (e) {
    return "";
  }
}
```

回傳值是 Promise 就等它，是字串就直接用。
[thenable](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Promise#thenable) 指的是「有 `then` 方法的東西」，Promise 就是其中一種。

讀不到就回空字串，不丟錯。
剪貼簿是一個隨時可能被別的程式佔住的東西，讀寫失敗不該把整個聽寫流程炸掉。

貼上還原、剪貼簿交換、操作模式（6 處讀、14 處寫），全部改走這一層並補上 `await`。

| 做法 | 舊版同步 API | 新版非同步 API | 之後又變 |
|------|--------------|----------------|----------|
| 照舊寫同步 | 正常 | 靜默失效 | — |
| 全部補 `await` | 正常（`await` 字串會直接拿到字串） | 正常 | 改成別的型別就又壞 |
| **包一層，判斷是不是 thenable，再驗型別** | 正常 | 正常 | 型別不對回空字串，至少不會炸 |

其實光是補 `await` 就能同時吃兩種 API，因為 `await` 一個字串會直接得到那個字串。
多包一層的價值，是把「讀失敗」「型別不對」這些情況集中處理，而且之後所有呼叫點只有一個入口可以改。

### 把錯誤寫法釘在測試裡

測試裡有一條很特別，它斷言的是**錯的寫法為什麼錯**：

```javascript
test("回歸：直接拿 readText() 的回傳值跟字串比對會永遠不相等", async () => {
  const raw = api.readText();
  assert.equal(isThenable(raw), true);
  assert.notEqual(raw, "某段文字", "Promise 不等於字串——舊寫法就是這樣靜默失效的");

  assert.equal(await readText(), "某段文字");
});
```

這條測試不是在保護什麼功能。
它是一份說明書：下一個看到 `if (clipboard.readText() !== text)` 覺得「這樣寫很正常啊」的人，會先在這裡看到它為什麼不正常。

## 型別不會幫你喊

回頭看，這個 bug 能活這麼久，是因為它剛好落在 JavaScript 最寬容的地方。

`!==` 可以比任何兩個東西。
比較的結果是 true 還是 false，程式都會繼續跑。

如果這段是 TypeScript，`Promise<string> !== string` 會被編譯器當場攔下來。
聲聲慢的主行程是純 JavaScript，沒有人攔。

**升級套件的時候，型別改了，邏輯沒報錯，那個 `if` 就默默換了意思。**

這次能發現，是因為「已還原」跟「還原失敗」本來就各自會留 log。
122 次貼上，兩個都是 0，代表那段程式根本沒跑到。

只記失敗的 log，會把「從來沒跑過」看成「一切正常」。

GitHub Repo: [Jeffrey0117/SpeakSlow](https://github.com/Jeffrey0117/SpeakSlow)
