---
layout: ../../layouts/PostLayout.astro
title: 拆成兩條佇列，省下的是比較短的那一步
date: 2026-12-23T20:16
description: 下載和輸出拆成兩條隊伍，每多一段省的是比較短的那一步；尾巴那行 catch 為什麼不能拿掉，還有一個還沒修的 bug。
tags:
  - Node.js
  - 開發觀念
interactive: true
---
dukReel 按「輸出」要先下載一段，再交給 Concat 做成影片。commit 5e4984a 把一條隊伍拆成兩條，下一段趁前一段在輸出時先下載。

- **省的是比較短的那一步**：每多一段，省下的是下載和輸出裡比較短的那個時間。commit 寫「少等一次下載」，要輸出不比下載短才成立。
- **隊伍就是一個 Promise，尾巴的 catch 做兩件事**：讓一段失敗不卡住後面，也讓提早失敗的下載不會把整個 Node 程序帶走。拿掉那行，小實驗裡程序直接結束。
- **慢的事放在哪條隊伍**：叫 claude 補翻譯從輸出那步搬到下載那步，Concat 不用停下來等。
- **還沒修的 bug**：Promise.all 一個失敗就馬上失敗，翻譯先失敗時，會同時跑兩個下載。

| 下載／輸出（秒），連按三段 | 一條隊伍 | 兩條隊伍（跑出來） |
|---|---|---|
| 20／5 | 75 | 67.0 |
| 10／10 | 60 | 41.0 |
| 5／20 | 75 | 65.7 |
| 20／20 | 120 | 80.4 |

互動版可以拉段數和兩步的秒數，看兩種排法各要等多久。

<p style="margin:1.5em 0"><a href="/EverNote/w/dukreel-two-queues-save-the-shorter-step/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
