---
layout: ../../layouts/PostLayout.astro
title: 「問不到」不是「沒有」：三個讓系統停擺的判斷
date: 2026-12-23T20:01
description: 部署不能用、排程不跑、353 個工具消失，三個 bug 是同一種錯：問不到答案時，程式自己填了一個，然後一直相信它。
tags:
  - Node.js
  - 開發觀念
interactive: true
---
CloudPipe 大約兩個星期內修了三個 bug：整個平台不能部署、排程全部不跑、353 個工具一次消失。錯的是同一種地方：問不到答案的時候，程式自己填了一個答案，然後一直相信它。

這篇拆三個觀念：

1. **這次怎麼做，和以後記住什麼，是兩件事。** 沒回應時這次可以先擋，但不能記成「不行」。
2. **東西在，不等於它活著。** 連線物件做得出來，不代表另一頭有人。要真的問一聲。
3. **空的結果，不能蓋掉好的結果。** 353 個工具不會在下一秒變成 0 個。

頁面裡可以自己決定每一次「有回應、沒回應、不認得」，看新舊兩版各擋下幾次。

<p style="margin:1.5em 0"><a href="/EverNote/w/cloudpipe-unknown-is-not-no/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
