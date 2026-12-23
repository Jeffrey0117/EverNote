---
layout: ../../layouts/PostLayout.astro
title: 別人寫的字，交給會聽話的程式之前
date: 2026-12-23T20:16
description: 網址會被 yt-dlp 當成選項，字幕會被 claude 當成指示。能畫線就加兩個減號，畫不了線就把工具全部拿掉。
tags:
  - Node.js
  - AI
  - 開發觀念
interactive: true
---
dukReel 會把貼進來的網址交給 yt-dlp，把影片的標題和字幕交給 claude。兩個都會照收到的字做事，所以要先分清楚哪些字是資料、哪些是命令。commit 6329b6a 補了三道。

- **參數清單分不出選項和資料**：用陣列傳參數，開頭是 `-` 的字還是會被當成選項。網址前面放一個 `--`，後面就只會被當成網址。
- **檢查要列「收什麼」，順序也算數**：只收 http(s) 網址和存在的影音檔。網路路徑要在問「檔案在不在」之前就擋，因為問這一句本身就會連出去。
- **語言模型沒有 `--`，只能把工具拿掉**：同一台電腦上，叫 claude 時手上的工具從 123 個變成 0 個。
- **我試著騙它，沒有成功**：假字幕叫它去開檔案，新舊參數四次都沒上當。差別在一個靠它判斷，一個不用靠判斷。

互動版可以選不同的來源，切換兩道防護，看它最後被當成網址還是選項。

<p style="margin:1.5em 0"><a href="/EverNote/w/dukreel-text-that-gives-orders/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
