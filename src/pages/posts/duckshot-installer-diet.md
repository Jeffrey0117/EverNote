---
layout: ../../layouts/PostLayout.astro
title: 安裝檔瘦 18 MB：一個布林值決定了載哪個檔
date: 2026-12-23T17:58
description: DuckShot 安裝檔從 146.6 MB 降到 128.1 MB：tesseract.js 把布林當數字比，只留真的會載入的 OCR 核心，排除規則用測試釘住，再關掉沒人用的差量更新壓縮。
tags:
  - 專案
  - Electron
  - 觀念
interactive: true
---
DuckShot 的安裝檔從 146.6 MB 降到 128.1 MB。改的地方不到 30 行，全在打包設定裡。

這篇拆三個觀念：

1. **傳的是布林，比的是數字。** tesseract.js 7 把 `true` 傳給一個拿 `[3, 1].includes()` 比的函式，結果名字有 `-lstm` 的核心在 Node 端永遠不會被載入。舊設定剛好留錯了：帶著三個用不到的核心，卻把老電腦要用的那個排除掉。
2. **排除規則要有測試盯著。** `build.files` 裡的 glob 寫錯不會報錯，所以直接拿進測試，用 `path.matchesGlob` 檢查「要用的一定在、用不到的一定不在」，連套件選核心的寫法也一起釘住。
3. **差量更新的壓縮方式，沒人用就白多 11 MB。** 沒裝 electron-updater，blockmap 沒人讀，關掉 `differentialPackage` 改成 solid 壓縮，一行設定省 11.4 MB。

頁面裡有一個小實驗：選電腦、選傳進去的值、選新舊打包設定，看 Tesseract 挑到哪個檔、那個檔有沒有在安裝檔裡。

<p style="margin:1.5em 0"><a href="/EverNote/w/duckshot-installer-diet/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
