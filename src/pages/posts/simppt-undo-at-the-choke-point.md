---
layout: ../../layouts/PostLayout.astro
title: 「上一動」記在每個改動都會經過的那一點
date: 2026-12-23T20:12
description: 把上一動記在每個改動本來就要呼叫的 scheduleSave 裡：多叫幾次也沒關係、連續打字算一步、Ctrl+Z 讓給正在打字的框。
tags:
  - 前端
  - 開發觀念
interactive: true
---
SimPPT 是在瀏覽器裡寫的 Markdown 簡報工具。它的上一動、下一動（Ctrl+Z、Ctrl+Y），2026-11-13 下午換了兩次：先是加整頁操作時做的「只記一步」的復原，61 分鐘後整個換成一條歷史，打字、拖曳、版型、配色、整頁操作、全部取代、AI 改寫都在裡面。

這篇拆三件事：

1. **記在必經之路。** 不是每個功能各記各的，而是在 `scheduleSave()`（改完內容本來就要呼叫，把內容存進瀏覽器）的第一行加一句 `noteHistory()`。簡報整份就是一段文字，拍下全文就是拍下全部狀態。記錄這件事被做成「多叫幾次也沒關係」，內容沒變就不多記一步。到 2026-11-27（7d7e23d）為止，之後 22 個改過 index.html 的 commit，沒有一個動到歷史的程式，新功能自己就記進歷史。
2. **連續打字算一步，其他各算一步。** 只有使用者真的按鍵打的字（看 input 事件的 `isTrusted` 和 `inputType`），停手不到 900 毫秒、這一步還不到 5 秒，才會併在一起。
3. **上一動要分清楚是哪一份、哪一個框。** 打開內容不一樣的另一份簡報要丟掉歷史；游標在搜尋框時，Ctrl+Z 留給搜尋框。同一個 commit 也修了搜尋框把焦點送進簡報的 bug：在搜尋框打 accent，範本檔頭那行 `accent: #f4b860` 會變成 `ccentccent: #f4b860`。

文章裡的前後對照，是在新舊兩版編輯器實際按鍵得到的。互動頁的「改寫前」那一欄是照舊程式寫的模型，「現在」那一欄跑的是現在真的歷史程式，兩邊可以同時操作；也可以自己打字，看每一下是併進這一步還是新的一步。

<p style="margin:1.5em 0"><a href="/EverNote/w/simppt-undo-at-the-choke-point/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
