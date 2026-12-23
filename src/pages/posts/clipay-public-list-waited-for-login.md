---
layout: ../../layouts/PostLayout.astro
title: 不用登入就能看的清單，卻在等登入
date: 2026-12-23T20:26
description: 公開清單跟著所有請求一起等登入元件，第一次打開要 2.1 秒。先問答案跟你是誰有沒有關係，再決定要不要排隊。
tags:
  - React
  - 前端
  - 效能
  - 開發觀念
interactive: true
---
Clipay 是我做的翻譯字幕市集，首頁的清單誰都能看。可是第一次打開要 2.1 秒才看到第一張卡，其中一秒多在等登入元件載入。改成不等之後是 0.9 秒。

這篇拆三個觀念：

1. **先問答案跟你是誰有沒有關係。** 沒有關係，就不要讓它排登入的隊。登入服務掛掉的時候，舊版連公開清單都要陪等 6 秒。
2. **先給上次的，再換成新的。** 500 是「我不知道」，留著舊的；404 是「沒有了」，舊的要馬上丟掉。
3. **晚到的新資料，不能蓋掉你做的事。** 按過「看更多」，就不讓第一頁再蓋上去。

頁面裡可以拉網路延遲、關掉登入服務，也可以讓假伺服器回 500 或 404，看畫面留下什麼。

<p style="margin:1.5em 0"><a href="/EverNote/w/clipay-public-list-waited-for-login/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
