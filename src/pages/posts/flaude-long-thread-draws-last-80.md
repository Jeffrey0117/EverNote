---
layout: ../../layouts/PostLayout.astro
title: 重新載入從 0.8 秒變 0.3 秒：長對話先畫最後 80 則
date: 2026-12-23T19:40
description: Flaude 一格對話最多留 400 則，四格一起重新載入要 0.8 秒。改成先畫最後 80 則、捲上去再補，變成 0.3 秒；補上面那段時，量同一則的位置差，不要再加一次高度。
tags:
  - 前端
  - 效能
  - 開發觀念
interactive: true
---
Flaude 一格對話最多留 400 則。原本打開時整串畫完，四格一起重新載入要 0.8 秒；改成先畫最後 80 則、捲到上面再一段一段補，變成 0.3 秒。`public/view.js` 加了 68 行、刪了 11 行。

這篇拆三個觀念：

1. **只畫看得到的那一段。** 其他的留在陣列裡，捲到離頂端不到一個畫面，再補 80 則。
2. **補上面時，量同一則的位置差，不要加上補進來的高度。** Chrome 和 Firefox 會自己做捲動錨定，再加一次高度，你在讀的那則就整段飛走。我在 Chrome 裡量到跳了 11,773 px。
3. **少畫的那一段是有代價的。** Ctrl+F 找不到還沒畫的部分；隔天新做的手機頁每收到一段字就把對話整個重建，又從最後 80 則開始畫，12 月 21 日修好。

頁面裡有一個小實驗：一串 400 則的假對話，切換「全部畫」和「先畫最後 80 則」，看元素數量和畫出來要多久；再用四種做法補上面那段，看你正在讀的那則會不會跳。

<p style="margin:1.5em 0"><a href="/EverNote/w/flaude-long-thread-draws-last-80/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
