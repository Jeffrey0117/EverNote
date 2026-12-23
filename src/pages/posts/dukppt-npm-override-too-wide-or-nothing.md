---
layout: ../../layouts/PostLayout.astro
title: npm overrides 寫太寬，多換兩份；寫剛好，一份都沒換
date: 2026-12-24T01:43
description: 打包工具裡有一份 semver 要換掉。第一版 overrides 多換了兩份，第二版只換那一份，可是帶著原本的 lock 檔，npm 10 會一份都不換，還說裝好了。答案要去 lock 裡數
tags:
  - Node.js
  - 套件管理
  - 打包工具
  - 開發觀念
interactive: true
---
dukppt 是我做的簡報桌面程式，用 electron-builder 打包。打包工具裡有一份 semver 7.7.4，公告說有漏洞，要換成 7.8.6。2026-12-23 我在 package.json 加了 `overrides`，該換的換了，另外兩份沒有問題的 semver 也一起被換掉，四分鐘後才改成只換那一份。寫這篇的時候把步驟重跑一次，又撞到第二件事：如果一開始就寫成後來那個「剛好」的樣子，帶著原本的 lock 檔去裝，npm 10 會一份都不換，還說裝好了。

這篇拆三個觀念：

1. **「底下」不是下一層，是整棵子樹。** 寫在 app-builder-lib 底下，它的孩子、孫子都算。跟直接寫在最上層比，這次裝出來的 lock 檔一個位元組都不差。
2. **鍵裡寫的是「誰要的」，不是「裝了哪一份」。** `semver@~7.7.3` 比的是每個套件自己寫的範圍，有重疊就歸這條規則管。頁面把範圍畫成線段，可以換不同的鍵看管到誰。
3. **npm 說裝好了，不等於換好了。** 照「剛好」的寫法，npm 10 帶著原本的 lock 裝，舊的那份會留在原地，結束碼一樣是 0。npm 10 的 `npm ls` 還會兩邊都說錯，所以要去 lock 裡數。換不掉的時候怎麼辦，頁面也寫了。

互動頁有四種寫法、兩個 npm 版本、兩種起點，共 16 種組合，每一種都是真的跑 npm 得到的結果。

<p style="margin:1.5em 0"><a href="/EverNote/w/dukppt-npm-override-too-wide-or-nothing/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
