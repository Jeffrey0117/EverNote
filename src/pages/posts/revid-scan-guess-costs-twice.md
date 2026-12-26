---
layout: ../../layouts/PostLayout.astro
title: 猜一下比較快，猜錯卻要付兩次：掃描整部影集的十分鐘教訓
date: 2026-12-26T16:15
description: ReVid 找片頭時先猜位置、只解一小段聲音，量起來快 7 倍。掃整部影集卻可能比不猜還慢，因為猜錯要付兩次。修法是每一季各猜各的，猜錯就忘。
tags:
  - Electron
  - 前端
  - 開發觀念
interactive: true
---
ReVid 要在整部影集裡找出每一集的片頭或片尾。先猜位置、只解一小段聲音，量起來快 7 倍。可是八季一起掃時，會比完全不猜還慢。十分鐘後補了一個修正。

- **猜錯要付兩次**：先解一段，找不到，再整集解。照當時的數字，猜中的比例低於 13.9% 就不如不猜，八季只中一季是 12.5%。
- **猜測出了那一季就過期**：位置是從前三集學來的，前三集全在第一季。
- **跟著走，錯了就忘**：改成每個資料夾記最近五次的位置，取中間那個，猜錯就丟掉最舊的一筆。

| 虛構的八季 160 集，一次掃 6 集 | 算出來的時間 |
|---|---|
| 不猜 | 96.0 秒 |
| 固定猜一個 | 102.3 秒 |
| 每季各猜各的 | 43.1 秒 |

互動版可以拉動每季的位置差多少，看三種猜法誰快誰慢。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-scan-guess-costs-twice/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
