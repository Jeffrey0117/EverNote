---
layout: ../../layouts/PostLayout.astro
title: 寫檔一恢復，看門狗就把 bot 砍了
date: 2026-12-24T00:55
description: 看門狗說 bot 卡住 47 秒，就砍掉重開。紀錄一行一行對完，卡住的是寫檔；看門狗自己也要寫檔，跟著停住，一醒來就砍了剛恢復的 bot。
tags:
  - 開發觀念
  - Node.js
  - Windows
interactive: true
---
ClaudeBot 是我的 Telegram 機器人，跑在自己的電腦上。一支啟動器當看門狗：bot 每 2 秒寫一次心跳檔，超過 30 秒沒更新就砍掉重開。2026 年 12 月 13 日凌晨到 14 日下午一點，它砍了 24 次。修正加了 31 行：門檻放寬到 120 秒，再讓心跳寫下自己每一步花多久。紀錄跑了九天，答案跟我想的不一樣。

這篇拆三件事：

1. **從紀錄的形狀看出是哪一層卡住。** 同一秒印出 37 行，從 79 秒到 6 秒，差不多每 2 秒一格。每一次心跳都準時開始，然後一起等到同一刻才寫完，所以程式沒有停，停的是寫檔。
2. **看門狗自己也要寫檔。** 它要讀心跳檔、寫自己的紀錄檔，還要替沒在用的副 bot 寫心跳，寫檔一卡它也跟著停。寫檔一恢復，它醒來讀到的是 47 秒前的時間，就把剛恢復的 bot 砍掉。它喊過的 137 次裡有 74 次太晚，從紀錄的順序看得出來，它是跟 bot 一起醒來的。
3. **改好的門檻九天都沒有生效。** 量測寫在 bot 裡，bot 重開就換新；門檻寫在啟動器裡，啟動器那九天沒有重開過。

怎麼確認的：同一台電腦放一支探針 40 分鐘，不經過執行緒池的寫檔，58 次長停頓次次跟著卡。是不是硬碟的錯，我本來要寫是，對過 Windows 的磁碟計數器才改掉：錄到的 30 次裡有 15 次，磁碟的平均寫入時間從頭到尾沒有超過 50 毫秒。再把整套關係縮成十分之一，讓三隻看門狗看同一支沒有壞的程式：讀檔又寫檔的誤判 12 次，只讀檔的 26 次，心跳和自己都不碰檔案的 0 次。

頁面裡可以拉長寫檔卡住的時間、換門檻、換恢復時誰先跑，看它砍不砍、紀錄檔會印出什麼。

延伸閱讀：Node.js 官方文件的 [UV_THREADPOOL_SIZE](https://nodejs.org/api/cli.html#uv_threadpool_sizesize)，列出哪些工作共用那四條執行緒。站內的[「問不到」不是「沒有」](/EverNote/w/cloudpipe-unknown-is-not-no/)講的是同一類判斷：沒有新消息，程式就自己填了一個答案。

<p style="margin:1.5em 0"><a href="/EverNote/w/claudebot-watchdog-shared-stall/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
