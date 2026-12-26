---
layout: ../../layouts/PostLayout.astro
title: 影片說格式錯誤，其實播放的請求根本沒送到
date: 2026-12-26T16:15
description: ReVid 升級 Electron 後，每支影片都是 Format error，481 個測試全過也看不出來。真正的原因是跨來源讀取要兩邊都同意，少了一邊。
tags:
  - Electron
  - 前端
  - 開發觀念
interactive: true
---
ReVid 把 Electron 從 31 升到 45，481 個測試全過，app 也打得開，但是每支影片都說 Format error。檔案沒壞，播放的請求根本沒送到讀檔的程式。

- **要讀影片的畫面，兩邊都要同意**：頁面寫了 `crossOrigin`，協定卻沒登記 `corsEnabled`。結果不是「只能播不能讀」，是連播都不能播。
- **以前能動，是因為沒人檢查**：相鄰的 40.9.2 和 40.9.3 之間，Electron 補上了這個檢查。規矩沒變，只是開始有人查。
- **錯誤訊息只知道最後一站**：影片元件說格式錯誤，協定收到的請求卻是 0 次。真正的原因寫在 console。

測試是用 Node 跑的，Electron 是替身，所以 481 個都看不到這件事。升級之後，要拿 app 最主要的那件事真的做一遍。

互動版可以切換 Electron 版本和兩個設定，看影片和縮圖各會變成怎樣。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-electron45-format-error/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
