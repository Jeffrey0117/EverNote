---
layout: ../../layouts/PostLayout.astro
title: 按的是 npm test 底下的允許，放行的卻是 rm -rf build
date: 2026-12-24T00:54
description: 按鈕只帶對話編號，按下去才問現在是哪一題，問到的永遠是最新那題。按舊訊息底下的允許，放行的是另一個指令；按鈕裡要帶著當初看到的那一題。
tags:
  - 開發觀念
  - TypeScript
interactive: true
---
ClaudeBot 讓我在手機上指揮電腦裡的 Claude。Claude 要跑指令之前會先問，手機跳出一則訊息，底下有「允許」和「不允許」。第一版寫好的時候，按舊訊息底下的允許，會放行另一個指令。這個錯在 commit 裡只待了 4 分 34 秒，檢查程式時就抓到了，沒有上線過。

這篇拆三件事：

1. **按下去才問「現在是哪一題」，等於沒有檢查。** 按鈕只帶對話的編號，按下去先去要最新的題目，再拿它的編號去回答。後面那道「編號對不對」的檢查還在，只是擋不到按舊按鈕的人。
2. **按鈕要說得出自己是為哪一題出現的。** 修法是把題目編號算成 8 個字的記號放進按鈕，按下去先比對。Telegram 的按鈕最多帶 64 個位元組，加上記號之後用掉 30。
3. **晚按有兩種，測試只想到一種。** 原本的 17 條測試全綠，想到的是「題目已經沒了」，沒想到「題目已經換了一題」。

頁面裡有一支手機和一台電腦：`npm test` 那題已經在電腦上答掉了，這時去按手機上那則舊訊息的允許，看 Claude 收到的是什麼，然後換成修過的版本再按一次。表格裡前後兩版的結果，是把真的程式接起來跑出來的。

延伸閱讀：Telegram 官方文件的 [InlineKeyboardButton](https://core.telegram.org/bots/api#inlinekeyboardbutton)（`callback_data` 的長度上限），和 MDN 的 [If-Match](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Match)，網頁存檔用的是同一個想法：帶著你看到的那一版回來。站內的[「已存檔」三個字，什麼時候才算數](/EverNote/w/simppt-saved-means-read-back/)把它用在存檔上。

<p style="margin:1.5em 0"><a href="/EverNote/w/claudebot-old-button-new-question/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
