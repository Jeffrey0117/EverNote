---
layout: ../../layouts/PostLayout.astro
title: JavaScript 的 Intl 說 2027 年春節是 2 月 7 日：新月離半夜只差 4 分鐘
date: 2026-12-23T21:08
description: allbox 的生肖對照表不用 Intl 算農曆，因為它把 2027 年春節算成 2 月 7 日。差一天，是因為新月離半夜只差 4 分鐘；連 ICU 自己的修法也是一張表
tags:
  - 前端
  - JavaScript
  - 開發觀念
  - 專案心得
interactive: true
---
allbox 的生肖年齡對照表要知道每年春節是哪一天。JavaScript 內建的 Intl 就會算農曆，可是 allbox 沒用它，而是把香港天文台 1912 到 2036 年的 125 個過年日期抄成一張表，程式註解寫著 Intl 在 1954、2027、2030 年差一天。我們重測，Node、Chrome、WebKit 的 Intl 都說 2027 年春節是 2 月 7 日，人事行政總處、中央氣象署和香港天文台都是 2 月 6 日。

這篇拆三個觀念：

1. **瀏覽器本來就會算農曆。** 語系後面加上 `-u-ca-chinese`，`Intl.DateTimeFormat` 就能把西元日期換成農曆的月和日。比較新的 `Temporal` 也會算，Intl 錯的 1954、2027、2030 年，Chrome 的 Temporal 都算對，同一個瀏覽器的兩個 API 答案不一樣。
2. **差一天，是因為新月離半夜只差 4 分鐘。** 2027 年那次新月在台灣時間 2 月 6 日 23:56，照 ICU（瀏覽器裡負責日曆的函式庫）的簡化天文公式重算，是 2 月 7 日 00:03，跨過了半夜。ICU 的問題單早就有人回報，修正還沒合併，而且那個修正也是把九個新月寫死成表。
3. **抄官方的表，再讓測試在表用完之前先紅。** 表只到 2036 年，測試要求表至少涵蓋到今年再加三年，2034 年元旦起就會紅，比 build 壞掉早一年。

頁面裡有一個小實驗：讓你的瀏覽器用 Intl 把 125 年的春節算一次，跟官方的表逐年比對，看它錯在哪幾年。瀏覽器有 Temporal 的話，也用它再算一次。

<p style="margin:1.5em 0"><a href="/EverNote/w/allbox-intl-lunar-new-year/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
