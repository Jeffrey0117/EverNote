---
layout: ../../layouts/PostLayout.astro
title: 複製一份 git index，同一秒改的字就不見了
date: 2026-12-23T19:40
description: Flaude 複製一份 git index 來拍快照。檔案寫好、commit、再改成一樣長，三件事落在同一秒，副本又拿到新的時間，git 就把改動當成沒改。修正三行：把副本的時間設回原本的。
tags:
  - 開發觀念
  - Node.js
  - Git
interactive: true
---
Flaude 可以把專案連同還沒 commit 的改動複製一份，讓 Claude 在副本裡做，做完你再決定要不要收。做副本時它複製一份專案的 git index，讓 git 用複本去收檔案，不碰專案自己的 index。

修正只有三行：記下原本 index 的時間（捨去到整秒）、複製、把副本的時間設回去。少了這一步，檔案寫好、commit、再改成一樣長，三件事落在同一秒裡，git 就會把它當成沒改，副本裡少了那個改動，也沒有任何錯誤訊息。只在 Linux 和 macOS 出事，Windows 複製檔案會保留時間。

這篇拆三個觀念：

1. **git 判斷檔案有沒有改，先看大小和時間，不打開檔案。** 這是 `git status` 快的原因，也是這個 bug 的入口。
2. **index 檔自己的時間是最後一道防線。** 跟 index 同一秒或更晚改的檔案，git 不敢相信，會打開來比。複本換了時間，這道防線就沒了。
3. **時間捨去到整秒，寧可讓 git 多讀。** 早一點只會多讀幾個檔，晚一點會漏掉改動。

另外查了為什麼 Linux 和 macOS 的副本會拿到新時間：Node 底下的 libuv 想保留時間，卻先設時間才寫資料。libuv 在 2026 年 11 月修了，還沒發版。

頁面裡有一個小實驗：調檔案什麼時候改、改成多長、中間有沒有跑 `git status`、副本帶哪個時間，看 git 會不會打開檔案，副本裡拍到的是哪個版本。

<p style="margin:1.5em 0"><a href="/EverNote/w/flaude-git-index-copy-same-second/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
