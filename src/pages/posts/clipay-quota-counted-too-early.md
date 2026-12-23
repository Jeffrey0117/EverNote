---
layout: ../../layouts/PostLayout.astro
title: 每期 5 包，為什麼拿得到 12 包
date: 2026-12-23T20:27
description: 數完等一下再給，數字就過期了；3 月 31 日往前一個月變成 3 月 3 日，又被夾成現在，等於沒數。
tags:
  - Node.js
  - 開發觀念
interactive: true
---
Clipay 是我做的翻譯字幕市集，訂閱的人每期可以拿 5 包。程式明明有數，數完才給，還是有兩種情況會給超過。

這篇拆三個觀念：

1. **檢查和動作要在同一步。** Node 一次只跑一段程式，但每個 await 都是讓別人先跑的地方。數過之後再等一下，數字就過期了。
2. **「我試過了沒事」只證明那一種時機沒事。** 12 個一般請求同時送，舊版 20 輪都沒出錯；換成同一條連線一次塞 12 個，每輪都給出 12 包。
3. **把數字夾進範圍之前，先問夾到邊上代表什麼。** 3 月 31 日往前一個月會變成 3 月 3 日，舊版發現日期在未來就改用「現在」，結果一包都沒數到。

頁面裡可以換送法和新舊版程式，看「數」和「給」的順序；也可以自己填到期日，看這期從哪天開始數。

<p style="margin:1.5em 0"><a href="/EverNote/w/clipay-quota-counted-too-early/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
