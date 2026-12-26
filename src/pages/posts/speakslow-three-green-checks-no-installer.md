---
layout: ../../layouts/PostLayout.astro
title: 三個綠勾，新版卻沒有安裝檔
date: 2026-12-26T16:32
description: 上傳那一步問的是「最新的版本是哪個」，不是「叫我來的是哪個版本」，於是新的安裝檔蓋掉了舊版的，流程還一路綠燈
tags:
  - GitHub Actions
  - CLI
  - 自動化
  - 開發觀念
interactive: true
---
聲聲慢推了 v1.0.33，三個平台都是綠勾，可是那一版沒有下載頁，安裝檔全部蓋到前一版的頁面上。上傳那一步問的是「最新的版本是哪個」，那時候新版的頁面還沒建，答案就是上一版。這篇把當天的紀錄翻出來，還找到更早一次沒有人發現的。

這篇拆三個觀念：

1. **「最新的」是一個會變的答案。** 問的是誰最新，要的是這批檔案屬於誰。平常答案一樣，中間又發一版就分開了。一開始就知道的名字，帶著走就好。
2. **綠勾只說每一步都沒有出錯。** 傳到別人家也是上傳成功。檢查和動作用同一個變數，變數錯了就一起錯。
3. **驗收要站在下載的人那邊問。** 另外一個工作，自己帶標籤名字，去看那一頁真的有沒有檔案、版本對不對、大小像不像樣。

互動頁讓你自己發一次版：選有沒有先建頁面、上傳怎麼問、幾分鐘後又發下一版，看檔案最後放在哪一頁，還有綠勾照樣亮。

<p style="margin:1.5em 0"><a href="/EverNote/w/speakslow-three-green-checks-no-installer/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
