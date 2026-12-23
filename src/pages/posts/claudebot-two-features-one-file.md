---
layout: ../../layouts/PostLayout.astro
title: 程式一行沒改，只是重啟，就開始每分鐘錯一次
date: 2026-12-24T00:52
description: 兩個功能選了同一個檔名，格式不一樣。快取讓它安靜了 40 小時，重啟之後每分鐘錯一次，連錯 1,966 次，使用者看得到的地方卻都正常。
tags:
  - 開發觀念
  - Node.js
  - TypeScript
interactive: true
---
ClaudeBot 有個提醒功能，時間到就在 Telegram 傳訊息給我。2026 年 11 月 11 日凌晨，Windows 更新把電腦重開，bot 跟著重啟了一次，從那之後它每分鐘錯一次，連錯 1,966 次。重啟之前的 40 小時一個錯都沒有，專案裡也沒有新的 commit。原因是更早加的另一個功能，存檔時選了同一個檔名 `data/tasks.json`，格式卻不一樣。

這篇拆三件事：

1. **檔名是沒有人檢查的全域變數。** TypeScript 的 `as` 只是把希望的格式寫下來；路徑一個寫成一段、一個拆成兩段，搜尋只找得到一半；當時 39 個測試檔，沒有一個會跑到提醒功能。
2. **檔案早就不對了，只是還沒有人去讀。** 提醒功能啟動後第一次檢查時讀一次，之後都用手上那一份。快取沒有擋住這個錯，它把這個錯往後挪了兩天，挪到一次無關的重啟上。
3. **每一個看得到的地方都正常。** 新增提醒會回「已新增任務」，清單也列得出來，錯誤只寫在紀錄檔裡。從第一個錯誤到修好之前，紀錄檔多了 11,803 行，有 11,796 行都是它。

頁面裡是一台小小的 bot：你決定事情的順序，重啟、過一分鐘、新增提醒、讓另一個功能多記一筆，看硬碟上的檔案、手上的那一份、聊天畫面和紀錄檔各自變成什麼樣子。錯誤訊息是你的瀏覽器跑到那一行時自己丟出來的。

延伸閱讀：TypeScript 官方手冊的 [Type Assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)，說明 `as` 在執行的時候什麼都不檢查。站內的[上傳了 API 服務卻沒反應](/EverNote/posts/cloudpipe-service-require-cache-pitfall/)是同一種快取的另一個樣子：檔案變了，手上那份沒變。

<p style="margin:1.5em 0"><a href="/EverNote/w/claudebot-two-features-one-file/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
