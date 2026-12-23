---
layout: ../../layouts/PostLayout.astro
title: 按了才下載：把大套件從頁面一開始的那包拿出來
date: 2026-12-23T17:57
description: xlsx 改成按匯出才載入、Markdown 點開才下載、對話框開過才放上去，三個頁面一開始各少 145 到 265 KB。
tags:
  - 觀念
  - React
  - 專案
interactive: true
---
課程平台 Classroo 做了一次打包健檢。程式只改了五十多行，三個頁面一開始要下載的 JavaScript 各少了 145 到 265 KB。

這篇拆三個觀念：

1. **函式庫在函式裡面才 import。** 匯出 Excel 用的 xlsx 套件原始碼約 900 KB，改成按下匯出才下載。代價是函式變成 async，下載失敗要有人接，不然按鈕按了沒反應。
2. **點了才看得到的元件才延後。** 一打開就看得到的文章照舊在伺服器轉好；對話框、展開的公告、「載入更多」的貼文才用 `next/dynamic` 延後。
3. **對話框沒開過就不放，開過就留著。** 只換成 dynamic import 不夠，元件一放上畫面就會下載；但一關就拿掉，關閉動畫又播不完。

頁面裡有一個小實驗：選頁面、切修正前後，看一開始下載多少，再按按鈕看延後的那包什麼時候才抓，還能模擬下載失敗。

<p style="margin:1.5em 0"><a href="/EverNote/w/lazy-load-heavy-packages/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
