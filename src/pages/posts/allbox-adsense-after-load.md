---
layout: ../../layouts/PostLayout.astro
title: 整頁載完要 2.8 秒，一半在等廣告：async 的程式也會拖住 load
date: 2026-12-23T21:10
description: async 的廣告程式不擋畫面，卻讓 load 事件等整串廣告跑完。改成 load 之後才放，模擬手機上整頁載完從 2.8 秒變 1.3 秒；再加一個 3 秒保底，和只走一次的出口
tags:
  - 前端
  - 效能
  - 開發觀念
  - 專案心得
interactive: true
---
allbox 幾乎每一頁都有 Google AdSense 的廣告程式，原本照 AdSense 給的程式碼放在 head，加了 async。在模擬的手機上，commit 記錄整頁載完要 2.8 秒，把廣告擋掉只要 1.3 秒。12 月 23 日改成等 load 之後才把廣告程式放進頁面，兩個小時後又補了 3 秒的保底，當天晚上 8 點左右部署到 allbox.cc。

這篇拆三個觀念：

1. **加了 async，瀏覽器不用等它下載，可是 load 要等它。** HTML 規格要 load 事件等到沒有東西拖住它才發出。有 src 的 script 從下載到執行完都算，它在 load 之前插進來的程式和 iframe 也算。AdSense 的第一支程式（loader）還會再載入別的程式和廣告 iframe，load 就等整串跑完。
2. **別人的程式，等 load 之後再請進來。** 改成在 load 事件裡才做出 script 元素放進頁面，load 已經發出去了，就不用等它。/symbols/bracket 從 2,753 ms 變 1,315 ms，幾乎跟把廣告擋掉一樣快。
3. **等 load 的程式，要留一個不會永遠等下去的出口。** 頁面上有東西卡住，load 就永遠不來，廣告也永遠不來。改成 load 和 3 秒的計時器一起等，先到的那個放廣告；兩個出口只能走一次，所以兩邊都寫 `() => go()`，直接傳 `go`，兩個都到的頁面會放兩次。

頁面裡有兩個小實驗：一條時間軸，切換寫法和頁面狀況，看 load 落在哪裡；另一個把 `() => go()` 和 `go` 兩種寫法真的跑一次，數它們各放了幾次廣告程式。

<p style="margin:1.5em 0"><a href="/EverNote/w/allbox-adsense-after-load/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
