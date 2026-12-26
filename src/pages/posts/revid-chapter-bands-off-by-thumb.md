---
layout: ../../layouts/PostLayout.astro
title: 進度條的 0% 不在最左邊：色塊跟軌道對齊了，點下去還是跳錯
date: 2026-12-26T16:15
description: ReVid 把章節顏色疊在播放器的進度條上，跟軌道只差一個像素，點下去卻跳到別的時間。看得到的軌道和真正對應時間的寬度差了一個圓鈕。
tags:
  - Electron
  - 前端
  - 開發觀念
interactive: true
---
ReVid 把影片章節畫成一段一段的顏色，疊在進度條上。色塊跟軌道對得很準，點下去卻跳到別的時間。功能做好 11 分鐘後修掉，只改了兩個值。

- **一條進度條有兩把尺**：看得到的軌道寬 174 px，換算時間用的寬度是 161 px，差的 13 px 就是圓鈕的寬度。0% 在圓鈕中心，不在最左邊。
- **畫錯還是跳錯，拿掉一個再量**：把色塊整層拿掉，點同樣的位置，跳到的時間完全一樣。所以錯的是畫，不是跳。
- **第一次檢查量了中間**：舊畫法的誤差在 46% 的地方剛好是 0，當時點的是 40%，看起來沒問題。會隨位置變的誤差，要量兩頭。

重做一頁來量，九段章節各點一次正中間，修改前中 5 段，修改後中 8 段。沒中的那段只有 1.6 px 寬，再怎麼對齊都救不了。

互動版可以切換修改前後，親手點每一段色塊看它跳到哪裡。

<p style="margin:1.5em 0"><a href="/EverNote/w/revid-chapter-bands-off-by-thumb/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
