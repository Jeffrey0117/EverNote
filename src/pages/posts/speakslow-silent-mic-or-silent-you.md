---
layout: ../../layouts/PostLayout.astro
title: 沒有字，是你沒講話，還是麥克風壞了
date: 2026-12-26T16:32
description: 每一層都回報成功，使用者只看到什麼都沒發生。用整段錄音最大聲的那一刻，把兩種「沒有字」分開
tags:
  - JavaScript
  - Electron
  - 除錯
  - 開發觀念
interactive: true
---
聲聲慢有一天三次錄音都沒有字，也沒有任何錯誤。隔了八個小時才發現，麥克風的 USB 掉了，程式自動改用一個沒插東西的孔，錄到的只有雜訊。每一層都回報成功，使用者只看到什麼都沒發生。

這篇拆四個觀念：

1. **每一層都成功，加起來可以是失敗。** 改用別支、錄到資料、沒有人聲、不貼上，每一步都對，可是沒有人說使用者要的東西沒出來。
2. **兩種情況叫人做的事不一樣，就要分開說。** 用整段錄音最大聲的那一刻，把「麥克風沒收到聲音」和「你沒講話」分開。猜錯的代價要小，門檻才可以簡單。
3. **沒量到不是量到零。** JavaScript 的 `Number(null)` 是 0，什麼都不知道會變成說得最肯定。
4. **話要講在他正在看的地方。** 通知跳在藏起來的視窗上，等於沒有說。

互動頁讓你拉門檻，看六種錄音各會被說成什麼，再把擋 null 的那一行拿掉，看哪一種會被冤枉。

<p style="margin:1.5em 0"><a href="/EverNote/w/speakslow-silent-mic-or-silent-you/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
