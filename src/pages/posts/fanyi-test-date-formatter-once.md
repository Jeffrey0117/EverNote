---
layout: ../../layouts/PostLayout.astro
title: 名單開一次 542 毫秒，七成在排日期
date: 2026-12-23T20:15
description: 最像兇手的是讀檔，量完才知道是 toLocaleString 每次都重新準備格式器。只換兩行，542 毫秒變 163，再加讀檔快取變 38。
tags:
  - Node.js
  - JavaScript
  - 效能
  - 開發觀念
interactive: true
---
一個後台名單頁，資料一多就慢。直覺會去修讀檔，因為每次打開都會重讀資料檔。量完才知道，542 毫秒裡有七成花在把時間戳記變成「12/1 11:04」。

這篇拆三個觀念：

1. **貴的是準備工作，不是排那一下。** 帶著語言和選項叫 `toLocaleString`，每次都重新準備一個格式器。建一次留著用，6000 個日期從 338 毫秒變 11 毫秒。
2. **換寫法時，出錯的樣子會變。** 舊寫法遇到壞的時間回一串字，新寫法會丟錯誤，一筆壞資料就讓整頁打不開。
3. **快取可以留著，但每次都看一眼。** 只看修改時間和大小，沒變才用手上那份，手動改檔也馬上看得到。

頁面裡可以用你自己的瀏覽器現場量，看兩種寫法差幾倍。

<p style="margin:1.5em 0"><a href="/EverNote/w/fanyi-test-date-formatter-once/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
