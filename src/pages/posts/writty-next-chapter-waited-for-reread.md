---
layout: ../../layouts/PostLayout.astro
title: 點了下一章，伺服器先把整本書讀了兩遍
date: 2026-12-24T02:00
description: 換章要等，是因為重讀整本排在我點的那一章前面。順便把 commit 裡的「429 毫秒」再量一次：8 次裡混了兩種，中間值取到慢的那一半。
tags:
  - Node.js
  - 前端
  - 開發觀念
interactive: true
---
writty 是我寫小說用的小工具，跑在自己的電腦上。改完一章點另一章，伺服器會先把整本書讀兩遍，才輪到我點的那一章，畫面就白在那裡等。

這篇拆三個觀念：

1. **寫在後面的那一行，可能先送出去。** 換章要等 React 重畫以後才去要內文，重讀卻是當場就送。要排在後面，就等前面那件事真的發生。
2. **有 await 不等於有讓位。** await 一個現成的答案，剛進門的請求還是輪不到。
3. **混了兩種，先分開再取中間值。** 量了 8 次，四次有重讀、四次沒有，取到的剛好是慢的那一半裡最快的一次。

頁面裡可以換新舊版的畫面和伺服器，看你點的那一章前面排了多少檔案。也可以在自己的瀏覽器裡試，看 await 什麼時候才讓得出去。

<p style="margin:1.5em 0"><a href="/EverNote/w/writty-next-chapter-waited-for-reread/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
