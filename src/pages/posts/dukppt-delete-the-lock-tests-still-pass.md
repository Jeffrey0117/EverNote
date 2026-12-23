---
layout: ../../layouts/PostLayout.astro
title: 刪掉上鎖的那一行，64 個測試照樣全過
date: 2026-12-24T01:44
description: Electron 沒收到指示的時候，網頁來要鏡頭會直接給。補了規則、測試全過，把編輯器上鎖的那一行刪掉，測試還是全過。規則寫對，和有沒有接上，要分開檢查
tags:
  - Electron
  - 資安
  - 測試
  - 開發觀念
interactive: true
---
dukppt 是我用 Electron 做的簡報程式，裡面有一塊「上網找圖」，任何網站都能在裡面打開。2026-12-23 做安全檢查才發現，加了這塊的 26 天裡，那些網站來要鏡頭和麥克風，程式會直接給，沒有問人，因為 Electron 沒收到指示的時候預設是直接答應。0.8.1 補了規則，也寫了測試。寫這篇的時候我故意把編輯器上鎖的那一行刪掉，64 個測試照樣全過，只有另一個會開真視窗去問的檢查看得出來。

這篇拆三個觀念：

1. **沒人吩咐的時候，答案是框架給的。** 同樣用 Chromium，Chrome 會先問人，Electron 什麼都沒設定就直接答應。換一種外殼，先查它沒設定的時候怎麼答。
2. **問一下和開口要，是兩扇門。** 查狀態和真的要權限由兩個處理函式回答。只裝查詢那扇，網頁讀到的是 denied，開口要鏡頭卻真的拿得到。
3. **規則寫對，和有沒有接上，是兩件事。** 鎖裝在 session 上，要有人去裝。把接上的那一行刪掉，看哪個檢查會失敗，才知道它守著什麼。根本沒寫的那種刪不出來，要在程式最前面掛上 `session-created`，每開一份就先鎖。

互動頁可以選三種寫錯和一種沒寫錯，看是 64 個測試還是真視窗的檢查會發現；也可以拆掉其中一扇門，看陌生網頁拿得到什麼。

<p style="margin:1.5em 0"><a href="/EverNote/w/dukppt-delete-the-lock-tests-still-pass/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
