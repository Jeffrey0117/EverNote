---
layout: ../../layouts/PostLayout.astro
title: 寫著「不會擋住畫面」的 defer，擋住了整個畫面
date: 2026-12-23T18:42
description: ReVid 視窗出現從 1.2 秒降到 0.5 秒：defer 和 module script 排同一條隊、改成 async 的代價，以及啟動時間怎麼量才算數。
tags:
  - Electron
  - React
  - 前端
  - 開發觀念
interactive: true
---
ReVid 視窗能顯示的時間從大約 1.2 秒降到 0.5 秒，第一個畫面從約 1 秒降到 0.4 秒。其中一個改動只有 index.html 裡一個字：登入用的外部 script 從 `defer` 改成 `async`。原本的註解還寫著「defer so it never blocks first paint」。

- **defer 和 module 是排隊執行的**：defer 不擋 HTML 解析，但 defer 的 script 會照文件順序執行，`type="module"` 也排在同一條隊伍。登入 script 排在 React 前面，網路慢，React 就等。`async` 不排隊。
- **async 的代價是「它隨時會到」**：原本等 5 秒就放棄當訪客，改成 async 後 script 可能更晚到，所以多聽一個 `load` 事件，放棄之後還接得住。14 個工具對話框、hls.js、繁簡轉換、更新套件也都延後載入，各自處理了晚到或用不到的情況。
- **數字怎麼量的**：腳本載入真的主程序、用空的設定檔、從程序建立開始算、跑 5 次取中位數、修改前後交錯量兩輪。量的是開發用啟動方式，不是安裝版；也沒有拆出每項改動各省多少。

| 項目 | 修改前 | 修改後 |
|---|---|---|
| 視窗可以顯示 | 1255 / 1198 ms | 508 / 492 ms |
| 第一個內容畫出來 | 1059 / 997 ms | 397 / 382 ms |
| 所有程序記憶體 | 375 / 377 MB | 329 / 329 MB |
| 啟動時載入的程式碼 | 1387 kB | 717 kB |

互動版可以拉動登入 script 的下載時間，看 defer 和 async 時 React 什麼時候畫出第一個畫面。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-startup-defer-blocks-first-paint/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
