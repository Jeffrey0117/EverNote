---
layout: ../../layouts/PostLayout.astro
title: 設定沒變，成品卻是舊的：快取鑰匙漏了畫圖的程式
date: 2026-12-23T19:52
description: 先出好的成品鑰匙只算設定沒算程式，改了畫法還拿到舊片；手寫清單抄兩份只守一份，測試也沒釘住接線。
tags:
  - TypeScript
  - Node.js
  - 開發觀念
interactive: true
---
拍吧的「先出好」在編輯畫面停 2 秒後，就開始在背景把整支片做好，按出片時設定沒變就直接拿，commit 記的是 0.8 秒完成。11-28 晚上改了圖解的畫法，設定沒變的片卻拿到舊程式畫的那支。

- **程式也是快取的輸入**：成品是程式拿設定畫出來的。鑰匙只算了設定、原片、速度和壓縮版本，沒算畫圖的程式，c3b5bca 把出片程式的指紋加進鑰匙。內層的字圖層快取第一天就有這一項，外層從零開始想就漏了。
- **手寫清單漏一個是變錯，不是變慢**：整個資料夾走一遍，多算只會多重出一次；手寫清單漏登記會安靜地給舊成品，讀不到的檔還被 catch 跳過。
- **同一份清單抄兩份，測試只守一份**：打包指紋和成品指紋各寫一次「出片會載入哪些檔」，自動測試只比對打包那份。scenes-dev.js 在成品清單漏了 25 小時，frame-look.js 兩份都漏，測試紅了之後下一個 commit 補上。
- **測試要釘住接線**：把鑰匙裡的程式指紋拿掉，成品快取的測試照樣全過。

| 檢查 | 結果 |
|---|---|
| 刪掉 `.update(codeVersion())` 再跑成品快取的測試 | 2 個照樣全過 |
| 打包清單的偵測函式套在 d6409a3 | 抓到 frame-look.js |
| 成品清單在 4e37924 到 810b3ee 之間 | 漏 scenes-dev.js，沒有測試會紅 |
| 算一次程式指紋（24 個檔、約 222 KB） | 約 2 毫秒 |

互動版可以先出好一支片、換成新畫法再按出片，切換鑰匙要不要算進程式；下面的時間軸一站一站看兩份清單在每次加檔、漏檔、補檔的 commit 是什麼樣子。

<p style="margin:1.5em 0"><a href="/EverNote/w/plottr-final-cache-code-fingerprint/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
