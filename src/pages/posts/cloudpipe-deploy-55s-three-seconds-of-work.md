---
layout: ../../layouts/PostLayout.astro
title: 部署要 55 秒，真正做事只有 3 秒
date: 2026-12-23T20:01
description: 健康檢查先睡再問、DNS 每次重建，都是一定白等的，先拿掉；剩下不知道慢在哪的，先裝計時，隔天的紀錄把範圍縮小到一個啟動指令。
tags:
  - Node.js
  - 效能
  - 開發觀念
interactive: true
---
CloudPipe 是我自己的部署平台。一個不用建置的專案，推上去要等 55 秒，其中抓程式、合併大約 3 秒。這次先拿掉一定是白等的，再替剩下的裝上計時。

這篇拆三個觀念：

1. **先睡再問，最快也要睡完。** 健康檢查原本每次先睡 3 秒。改成馬上問、每 0.25 秒再問，並且要答兩次才算活著，免得把快掛掉的程式當成好的。
2. **只要做一次的事，做完記下來。** 難的是什麼時候該忘記：失敗不記、刪掉就忘、超過一天重做。
3. **不知道慢在哪，就先裝計時。** 隔天的紀錄把範圍縮小到一個地方：啟動指令一次 18 秒，一次部署跑兩遍。

頁面裡可以拉「服務幾秒後起來」，看新舊兩種檢查各等多久。有一種情況新的反而比較慢，也寫在裡面。

<p style="margin:1.5em 0"><a href="/EverNote/w/cloudpipe-deploy-55s-three-seconds-of-work/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
