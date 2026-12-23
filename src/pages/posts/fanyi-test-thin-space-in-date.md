---
layout: ../../layouts/PostLayout.astro
title: 測試說兩行字不一樣，我看到的是一模一樣
date: 2026-12-23T20:15
description: Node 22.16 全過、22.24 紅兩個，差在日期後面一個看不見的細空白。語系資料跟著 Node 小版本換了。
tags:
  - Node.js
  - 測試
  - 開發觀念
interactive: true
---
同一份程式、同一批測試，在 Node 22.16 全過，換到 22.24 就紅了兩個。錯誤訊息印出來的兩段字，看起來一個字都沒差。差的是日期後面的那個空白。

這篇拆三個觀念：

1. **看起來一樣，就不要再用看的。** 把每個字換成編號，U+0020 和 U+2009 一眼就分出來。
2. **程式沒動，字典動了。** 日期格式來自 Node 裡包的 ICU 語系資料，同樣是 Node 22，小版本也會換。
3. **改基準，還是改程式。** 重存基準只是換一台機器紅。讓輸出不跟著版本變，紅燈才有意義。

頁面裡可以切換 Node 版本，把兩行字一個一個攤開看差在哪。

<p style="margin:1.5em 0"><a href="/EverNote/w/fanyi-test-thin-space-in-date/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
