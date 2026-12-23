---
layout: ../../layouts/PostLayout.astro
title: 手機上的字幕，每個 s 都不見了
date: 2026-12-23T18:40
description: 寫在反引號字串裡的 /\s+/ 送到手機變成 /s+/，安靜地吃掉每個字母 s。為什麼不會報錯、怎麼用測試抓、怎麼讓它不再發生。
tags:
  - 前端
  - 開發觀念
  - Node.js
interactive: true
---
ReVid（桌面影片播放器）可以把電腦裡的影片分享給同一個網路裡的手機看。有一天手機上的英文字幕少了所有的字母 s，「the best life sentence」變成「the be t life entence」，電腦上卻完全正常。

原因是一個反斜線。手機那頁是電腦用一個大反引號字串（template literal）現場產生的，新加的一行寫了 `/\s+/g`，反引號字串先把 `\s` 的反斜線吃掉，送到手機的是 `/s+/g`：

- **反引號字串會先處理反斜線**：`\s` 不是跳脫字元，JavaScript 直接丟掉反斜線。在反引號字串裡寫程式，每個 `\` 都要打兩個。
- **壞掉的 regex 照樣合法**：`/s+/g` 的意思是「一個以上的字母 s」，不會報錯，只是安靜地把 s 換成空格。
- **測試要測真正送出去的那一份**：切字幕的邏輯當時有兩份，有測試的那份沒有人在跑。修正加的兩個測試都去讀產生出來的整頁 HTML，第二個會粗略掃出像 `/\d+/g`、`/\w+/g` 這種掉了反斜線的寫法。

三天後，為了讓字幕邏輯變成可以共用的模組，它被搬進真的 .js 檔，再用 `${}` 把內容放進頁面。放進去的是值，不會再被跳脫處理，切字幕的程式也從兩份變一份。

互動版可以自己在反引號字串裡寫 regex，看瀏覽器真的處理一次之後手機收到什麼，再跑一次同樣的守門測試。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-template-literal-eats-backslash/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
