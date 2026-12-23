---
layout: ../../layouts/PostLayout.astro
title: 拆 2900 行的檔案之前，先把它每個回答錄下來
date: 2026-12-23T18:43
description: 用假的 Electron 把真的 main.cjs 在 Node 裡跑起來，錄下 102 種情況的回答再拆檔；以及這張網子後來被發現的洞。
tags:
  - Electron
  - Node.js
  - 開發觀念
interactive: true
---
ReVid 的主程序檔 `main.cjs` 長到 2902 行，主程序註冊了 86 個 IPC handler，大多擠在同一個兩千多行的函式裡，幾乎沒有測試。拆它之前先做的是錄口供：用一個假的 Electron 把真的 main.cjs 在 Node 裡跑起來，把 102 種情況下 handler 的回答、組出來的 ffmpeg 指令、送給畫面的訊息存成一個 JSON。拆完只問一件事：每個回答都跟錄下來的一字不差嗎？

- **換掉 require('electron')**：改 Node 載入模組的入口，給一個會記帳的假 Electron；跑 ffmpeg 的函式換成記帳版本，回傳值從排好的隊伍拿，能指定「硬體編碼器失敗」去走退路。
- **答案要穩定**：暫存路徑、反斜線、時間戳、作業系統的錯誤訊息都先正規化，不同電腦錄出來一樣。
- **錄音帶本身也會被弄壞**：更新答案時如果只跑了部分測試，檔案會被寫成只剩那部分。修正後要看到最後一個測試跑完、沒有任何 scene 爆掉才准寫。

結果：main.cjs 從 2902 行拆成 758 行加 12 個模組，拆檔的 commit 沒動錄好的答案，commit 訊息說 102 筆全部對上。這篇也老實寫出這張網子還剩的三個洞：篩選條件留著最後一個測試時舊問題還在、爆在 scene 外面時擋不住、反斜線正規化讓它分不出 `\` 和 `/`。

互動版有一個縮小的 main.js，可以錄下來、選一種搬家常犯的錯、看哪幾筆變紅，再試試更新答案時新舊規則各寫出什麼。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-golden-master-before-refactor/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
