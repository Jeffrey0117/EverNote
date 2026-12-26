---
layout: ../../layouts/PostLayout.astro
title: 按一下就開始錄，按第二下再反悔
date: 2026-12-26T16:32
description: 同一顆鍵，按一下是錄音，連按兩下是別的事。不要等 0.45 秒才決定，先開始錄，第二下來了再作廢
tags:
  - Electron
  - JavaScript
  - 前端
  - 開發觀念
interactive: true
---
聲聲慢按一下右 Ctrl 或右 Alt 開始錄音。後來同一顆鍵多了一個功能：連按兩下換剪貼簿。第一下按下去的時候，程式不知道有沒有第二下，它也不等，先開始錄，450 毫秒內又來一下，就把剛開的錄音丟掉。按一下的人不用多等。

這篇拆三個觀念：

1. **還不知道的時候，先做收得回來的那個。** 等，是每個人每次都要付。先開始再反悔，只有連按兩下的人才付。前提是第一下真的收得回來。
2. **時間從這次錄音開始算，不從上一下開始算。** 講完停止、馬上又開一段，兩下也很近，可是那不是連按。
3. **敢先做，取消就要隨時都有效。** 開始錄音要等麥克風，還在等的時候被取消，醒來要發現自己過期了，自己收掉。

互動頁有一顆可以按的鍵，讓你比較等 0.45 秒和不等差多少，也可以看兩種算時間的方法，哪一種會把你新的那段話吃掉。

<p style="margin:1.5em 0"><a href="/EverNote/w/speakslow-record-first-undo-later/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
