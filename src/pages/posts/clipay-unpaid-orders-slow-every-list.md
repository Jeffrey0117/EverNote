---
layout: ../../layouts/PostLayout.astro
title: 沒付錢的訂單，也會讓整站變慢
date: 2026-12-23T20:25
description: 每按一次購買就多一筆訂單，清單每支片都把明細從頭看一遍。索引讓每筆變便宜，上限讓筆數有頂，兩個都要。
tags:
  - Node.js
  - 效能
  - 開發觀念
interactive: true
---
Clipay 是我做的翻譯字幕市集。登入的人按「購買」不付錢，每按一次就多一筆訂單。按 2,000 次，所有人看到的合集清單從 15 毫秒變成 287 毫秒。

這篇拆三個觀念：

1. **慢的是乘法。** 清單上每支片都要數一次賣了幾份，每數一次就把訂單明細從頭看到尾。150 支片乘上一萬列，就是 150 萬列。
2. **索引只讓它慢得比較慢。** 索引改的是每筆訂單的代價，沒有改訂單可以有幾筆。沒付錢的訂單要重用，也要有上限。
3. **測試查「怎麼讀」，不查「花幾毫秒」。** 毫秒會跳，資料少的時候也看不出差別。

頁面裡可以拉「按了幾次」，再一個一個打開修正，看訂單數和讀的列數怎麼變。

<p style="margin:1.5em 0"><a href="/EverNote/w/clipay-unpaid-orders-slow-every-list/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
