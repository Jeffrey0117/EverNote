---
layout: ../../layouts/PostLayout.astro
title: iPhone 上的題目一行只剩一個字：Safari 把浮動的 legend 拿出了 grid
date: 2026-12-23T21:09
description: 考古題在 iPhone 上一行只剩一個字。fieldset 設成 grid、legend 加 float，Chrome 照規格把題號放進 grid，WebKit 先把 float 清成 none，legend 又變回標題
tags:
  - CSS
  - 前端
  - 除錯
  - 開發觀念
interactive: true
---
allbox 考古題的網頁版，每一題排成兩欄：左邊題號、右邊題目。選擇題用 fieldset 包起來，題號放在 legend；fieldset 設成兩欄的 grid，legend 加了 `float: left`。Chrome 上都對，iPhone 上題目卻掉進 2.3em 寬的題號欄，一行只剩一個字，長的字還被切成兩半。用 Playwright 的 WebKit 量，一題拉到 1,004.7 px 高。修正只動了 3 行 CSS。

這篇拆三個觀念：

1. **fieldset 的標題 legend 不在 grid 裡。** HTML 規格把 fieldset 分成「當標題的 legend」和「裝其他內容的匿名框」，`display: grid` 只套在匿名框上。有 float 的 legend 不算標題，才會變成 grid 的一格。
2. **WebKit 先把 float 清掉，legend 又變回標題。** grid 的孩子 float 不起作用，WebKit 在算樣式時直接把它改成 none，legend 就被拿出 grid，題目換到窄的第一欄。這是 WebKit 從 2021 年開到現在的 bug 220793。
3. **要兩邊一樣，就別讓 fieldset 當 grid 或 flex。** 改回一般的區塊，題號浮在左邊、題目讓出 2.3em，兩個引擎排得一樣。一起加的回歸測試只比對字串，守不住排版。

頁面裡有一個小實驗：切換修正前後的 CSS，再選「你的瀏覽器自己排」或「模擬 WebKit」，看題目排到哪裡，底下的數字是你的瀏覽器當場量的。

<p style="margin:1.5em 0"><a href="/EverNote/w/allbox-safari-fieldset-legend-grid/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
