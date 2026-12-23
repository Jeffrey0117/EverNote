---
layout: ../../layouts/PostLayout.astro
title: 快取規則改好了，舊檔還是只留四小時：304 也要帶新標頭
date: 2026-12-23T20:01
description: 檔名會變的檔案請瀏覽器留一年，規則只套在 200。舊檔每次問到的是 304，標頭一直是舊的。改一個條件，兩種狀態碼都帶新標頭。
tags:
  - Node.js
  - 效能
  - 開發觀念
interactive: true
---
我在部署平台加了一條規則：檔名會跟著內容變的檔案，請瀏覽器留一年。規則寫對了，測試也過，但 Cloudflare 手上已經有的舊檔，標頭怎麼都不更新。漏掉的是 304。

這篇拆三個觀念：

1. **最便宜的一趟，是不用跑的那一趟。** 程式幾毫秒就回，訪客等的是來回的路。
2. **304 不是「什麼都沒說」。** 快取收到 304，會拿裡面的標頭更新手上那份。304 帶著舊標頭，舊檔就一直照舊的走。
3. **用猜的規則，要知道它會猜錯什麼。** 少留只是慢一點，不該留的留了一年就叫不回來。

頁面裡可以扮演訪客，看規則只管 200 和兩種都管差在哪；也可以打一個檔名，看它會不會被留一年。

<p style="margin:1.5em 0"><a href="/EverNote/w/cloudpipe-304-carries-the-new-header/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
