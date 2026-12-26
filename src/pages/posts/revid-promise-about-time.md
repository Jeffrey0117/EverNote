---
layout: ../../layouts/PostLayout.astro
title: 不報位置，只說好時間：兩台電腦怎麼把同一支影片播在一起
date: 2026-12-26T16:15
description: ReVid 的分頻同步播放只傳一句「從幾點幾分起，影片在第幾秒」，再替兩台電腦對時。晚到的訊息不會讓誰走偏，對時的極限是來回時間的一半。
tags:
  - Electron
  - 前端
  - 開發觀念
interactive: true
---
ReVid 的分頻功能讓兩台電腦放同一支影片，一台出低音，一台出中高音，要幾乎同時發聲。它不一直報「我播到哪了」，只說一句「從幾點幾分起，影片在第幾秒」。

- **位置會過期，約定不會**：報位置，收到時已經舊了。附上時間並且對過時，落後就補得回來。先說好時間再多給一樣：講一次就夠，還能講還沒發生的事。
- **對時最多錯來回時間的一半**：問十次，挑來回最快的那次。網路偶爾卡住時它贏過平均，從不卡住時反而是平均準。
- **差一點調速度，差很多才跳**：超過 250 毫秒才跳轉，其他時候用最多 4% 的快慢慢慢追。

也寫了兩個容易騙到自己的地方：同一台電腦開兩個視窗，測不到對時有沒有錯；畫面上顯示的差距，也看不到對時的錯。

互動版可以切換三種做法、讓網路卡住、讓訊息晚到，看另一台差多少。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-promise-about-time/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
