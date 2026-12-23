---
layout: ../../layouts/PostLayout.astro
title: 回了 304，伺服器還是讀了 360 個檔
date: 2026-12-23T20:16
description: 把 304 和記得讀過的檔拆開各量一次：304 省的是傳送，每次輪詢從 29 毫秒降到 6 毫秒，靠的是不重讀沒變的檔。
tags:
  - Node.js
  - 開發觀念
interactive: true
---
dukReel 的網頁每 1 到 4 秒問一次伺服器「清單有變嗎」。commit 5e4984a 同時做了兩件事：沒變就回 304，沒變的檔不再重讀。我把兩件事拆開各量一次，發現省的是不同的東西。

- **304 省的是傳送，不是計算**：伺服器要先做出整份清單才算得出指紋，回 304 之前已經讀了 360 個檔。工具跑在自己電腦上，63 KB 幾乎不用時間傳，所以只加 304，等的時間沒變。
- **不打開檔案，也能知道它沒變**：看修改時間和大小，一樣就用上次讀到的。每次輪詢打開的檔從 360 個變成 0 個。
- **這個判斷會漏掉什麼**：內容換了、長度一樣、時間又被設回去，清單就看不出來。

| 版本（40 支影片、每支 8 段） | 每次輪詢（三輪） | 回應內容 |
|---|---|---|
| 都沒改 | 28.8／29.0／26.9 ms | 63 KB |
| 只加 304 | 26.1／31.3／26.0 ms | 0 |
| 只記得讀過的檔 | 6.4／7.6／6.5 ms | 63 KB |
| 兩個都做 | 6.2／5.9／6.1 ms | 0 |

互動版可以自己切換兩個做法，看伺服器每問一次真的打開哪些檔。

<p style="margin:1.5em 0"><a href="/EverNote/w/dukreel-304-still-reads-every-file/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
