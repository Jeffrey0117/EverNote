---
layout: ../../layouts/PostLayout.astro
title: 測試全過，npm test 卻失敗：把測試留下的東西數出來
date: 2026-12-23T19:40
description: Flaude 的測試在暫存資料夾留下大約 94,000 個資料夾。修正讓整輪測試用自己的暫存資料夾，跑完清點，留下東西就讓 npm test 失敗，還說得出是哪支測試檔留的。
tags:
  - 開發觀念
  - Node.js
  - 測試
interactive: true
---
Flaude 的測試會在系統的暫存資料夾開資料夾，很多跑完沒刪。2026 年 12 月 15 日的 commit 說明寫，暫存資料夾裡累積了大約 94,000 個 flaude- 開頭的資料夾，約 62 GB。修正除了把測試開資料夾全部改走同一個 fixture，還讓整輪測試用自己的暫存資料夾，跑完清點，留下任何東西就讓 npm test 失敗，就算每個測試都過了。

這篇拆三個觀念：

1. **先隔開，才數得出來。** 系統的暫存資料夾大家共用，前後各數一次分不出是誰留的。npm test 先開一個這一輪自己的資料夾，把 TEMP、TMP、TMPDIR 指過去，測試和它們啟動、沒有另外指定位置的程式，暫存檔都開在這裡。
2. **留下東西就失敗，而且說出是誰。** 每支測試檔的資料夾放在以它命名的資料夾底下，裡面寫著 `.made-by`；清點印出「哪支測試檔：裡面還有什麼」。12 月 23 日兩次「測試全過，npm test 卻以 1 結束（left 7）」，就是它抓到當天新加的測試檔自己開資料夾、沒有刪。
3. **先停掉還在寫的，再刪。** `node:test` 的 `after()` 照登記順序跑，共用瀏覽器的關閉排在刪資料夾後面；改成 `endFirst` 交給 fixture 先關再刪。我在 Windows 上量到：瀏覽器開著時刪了 5.8 秒還是 EBUSY，先關再刪 0.1 到 0.4 秒。

頁面裡有一個小實驗：選暫存資料夾放哪、測試怎麼開資料夾、測試有沒有過，連跑幾輪，看 npm test 印出什麼、系統暫存資料夾會不會一直變多。

<p style="margin:1.5em 0"><a href="/EverNote/w/flaude-test-leftovers-fail-the-run/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
