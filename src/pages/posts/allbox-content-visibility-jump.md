---
layout: ../../layouts/PostLayout.astro
title: 點第 40 題卻停錯地方：content-visibility 讓瀏覽器用猜的高度算位置
date: 2026-12-23T21:11
description: 考古題加了 content-visibility，瀏覽器只排畫面附近的題目，第一次畫面快了 0.6 秒；可是要跳到第 40 題，得先知道上面每一題多高，瀏覽器只能用猜的。修法不是猜得更準，是要跳之前先把整份排好
tags:
  - CSS
  - 前端
  - 效能
  - 除錯
interactive: true
---
allbox 的考古題網頁版，一份考卷幾十題。12 月 23 日中午加了一條 CSS，`content-visibility: auto`，讓瀏覽器只排畫面附近的題目，模擬手機上 114 學測社會的第一次畫面從 2,308 ms 變 1,720 ms。同一條 CSS 也讓「跳到第 40 題」停錯地方：另一個模型審這次改動時抓到，下午補了修法。這兩個 commit 在 12 月 23 日晚上 8 點左右部署到 allbox.cc。

這篇拆三個觀念：

1. **沒排的題目，用猜的高度佔位。** `content-visibility: auto` 讓瀏覽器跳過離畫面很遠的題目，先不排；它們的高度由 `contain-intrinsic-size` 決定，中午的版本猜 420 px。加了 `auto`，排過一次的題目會記住真的高度。一路往下讀的時候，高度的變化發生在畫面下面；往上捲時，靠瀏覽器的捲動錨定讓畫面不跳。
2. **跳到第 40 題，目的地是用猜的高度算的。** 115 學測英文的第 40 題上面，題目框大多還沒排，每個照猜的佔 442 px，真的高度中位數只有 204 px。平滑捲動途中，經過的題目排好、縮回真的高度，目的地卻已經定了。我們重測：播動畫的 Chromium 衝過頭四千多 px；Playwright 的 WebKit 停在半路，把捲動錨定關掉，它也改成衝過頭。iPhone 上兩種都可能，我們沒有實機測。
3. **要跳的那一刻，不要猜。** 下午也把猜的高度改成 220 px，但那只接近英文考卷。讓跳對的是另一件事：點頁內連結、用帶 `#q-40` 的網址打開、按上一頁的時候，先在 `<html>` 加一個 class，讓每一題都正常排版，下一個畫格再捲。代價是帶 `#q-40` 進來的人，省下的排版就沒了。

頁面裡有一個小實驗：60 張卡片的捲動框，切換「只排看得到的」、猜的高度、平滑捲動和修法，按「跳到第 40 題」，看第 40 題停在哪裡。最後列了修法還沒蓋到的地方：讀到一半重新整理、程式還沒跑起來就點的連結、從搜尋結果帶 `#:~:text=` 進來。

<p style="margin:1.5em 0"><a href="/EverNote/w/allbox-content-visibility-jump/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
