---
layout: ../../layouts/PostLayout.astro
title: 連按三下「下一個」，畫面只動了一格
date: 2026-12-23T20:15
description: 等資料的時候再按，舊寫法會少算，晚到的舊結果還會蓋掉新的。位置要在等之前先記，等到了再確認還要不要。
tags:
  - JavaScript
  - 前端
  - 開發觀念
interactive: true
---
看成品的頁面有「上一個人」「下一個人」兩顆按鈕，每按一下要等伺服器回資料。等的時候再按，舊寫法連按三下只動一格，先按後按的結果還會互相蓋掉。

這篇拆三個觀念：

1. **「現在在哪」和「要去哪」是兩件事。** 位置在按下去的那一刻就記，不要等資料回來才記。
2. **等到了，先問一句還要嗎。** 先送出的請求不一定先回來，晚到的舊結果不能蓋掉新的。沒抓到時，位置也要退回去。
3. **先抓好左右兩個人，存的是「正在抓」。** 把 Promise 放進 Map，抓到一半就按也不會重複要。

頁面裡可以切換新舊寫法連按看看，也可以讓先按的那一下回得比較慢。

<p style="margin:1.5em 0"><a href="/EverNote/w/fanyi-test-fast-clicks-last-one-wins/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
