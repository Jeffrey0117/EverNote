---
layout: ../../layouts/PostLayout.astro
title: 改一章，不用重讀整本小說
date: 2026-12-24T01:59
description: claude 每讀完一章留一張筆記，改一章只重讀一章，再從頭合一次。省到的是讀稿，合併會跟著書變長；有四樣東西，變了程式也看不出來。
tags:
  - Node.js
  - AI
  - 開發觀念
interactive: true
---
writty 是我寫小說用的小工具，會請 claude 讀稿子，記住人物和還沒收的伏筆。稿子天天在改，所以每一章留一張筆記，改了哪一章就重寫哪一張，再把所有筆記合成一份。沒變就不重做，可是有四樣東西，變了程式也看不出來。

這篇拆三個觀念：

1. **結論每次從頭合，不要接著上次的改。** 拿掉一章，只在那一章出場的人就不會留下來。合的時候整理錯的，也不會一路帶下去。
2. **省了一段，帳會跑到沒省的那一段。** 200 章的書改一章，送出去的字有 98% 花在合併筆記。
3. **想知道快取鑰匙漏了什麼，就從零做一次來比。** 把書複製一份，刪掉記憶重讀，送出去的字跟上次不一樣，就是該重做。漏的四樣是這樣找到的。

頁面裡可以拉書的長短，看改一章要送多少字。也可以選 12 種改動，看程式有沒有漏掉。

<p style="margin:1.5em 0"><a href="/EverNote/w/writty-one-note-per-chapter/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
