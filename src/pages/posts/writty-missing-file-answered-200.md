---
layout: ../../layouts/PostLayout.astro
title: 樣式檔不見了，Chrome 說載好了
date: 2026-12-24T01:58
description: 找不到就給首頁，是很常見的伺服器寫法。樣式檔不見的時候，它也給首頁、說 200，Chrome 一聲不吭。同樣是不見，誰會喊，誰不會。
tags:
  - Node.js
  - 前端
  - 開發觀念
interactive: true
---
writty 是我寫小說用的小工具，用瀏覽器開，跑在自己的電腦上。它的伺服器有一條規則，找不到的網址就拿首頁來回答。結果樣式檔不見的時候，它也拿首頁來回答，還說 200，Chrome 就說載好了，一行錯誤都沒有。

這篇拆三個觀念：

1. **「找不到」有兩種。** 網頁自己認得的網址，本來就沒有檔案，給首頁是對的。應該有卻不見的檔案，要老實說 404。
2. **同樣是不見，有的會喊，有的不會。** 腳本會說類型不對，樣式檔在 Chrome 裡常常一聲不吭，標籤還說載好了。
3. **只看狀態碼，會以為都在。** 連回來的是什麼類型一起看，才抓得到。

頁面裡可以自己拿掉一個檔案，看伺服器、標籤、主控台和檢查程式各怎麼說。也可以叫你的瀏覽器把這一頁當成樣式檔載一次，看它怎麼回答。

<p style="margin:1.5em 0"><a href="/EverNote/w/writty-missing-file-answered-200/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
