---
layout: ../../layouts/PostLayout.astro
title: 同一串聲音，只把 16000 改成 8000，它就聽懂了
date: 2026-12-24T00:53
description: 語音辨識前先把聲音縮成一半，取樣率卻還寫 16000，跟原速比，350 個字差了 149 個；同一串數字說成 8000，只差 17 個。省下的時間也是那個錯標籤給的。
tags:
  - 開發觀念
  - Python
  - 語音辨識
interactive: true
---
ClaudeBot 收到語音，會先在電腦上轉成文字。為了快一點，它曾經把聲音縮成一半的樣本數再拿去辨識，取樣率卻還寫著 16000。這個做法待了 254 天。2026 年 11 月 9 日拿掉的時候，commit 說原因是音高升了八度，還有高頻摺下來變成雜音。這次我把它們分開量。

這篇拆三件事：

1. **聲音是一串數字，加上一個「每秒幾個」。** 同一串數字，說 16000，跟原速比，350 個字差了 149 個；說 8000，只差 17 個。數字一個都沒有變。
2. **嫌疑犯有三個，一次只開一個。** 節奏變快、音高變高、高頻疊進來，八種組合各跑一遍。最容易被懷疑的高頻雜音（aliasing），在另外兩個都開著的時候，離原速只多差 2 個字。
3. **省下來的時間，也是那個錯標籤給的。** 註解說 20 秒的語音省 1 到 2 秒，我平常跑只量到 0.2 秒，向 Windows 要求用省電的方式跑（EcoQoS）才量到 1.6 秒。快慢差了快十倍，有一件事相同：取樣率一說對，省的幾乎就沒了。

| 送進辨識程式的 | 20 秒的聲音，平常跑 | EcoQoS | 350 個字跟原速差幾個 |
| --- | --- | --- | --- |
| 原速 | 0.45 秒 | 4.0 秒 | 拿它當基準 |
| 縮一半，說 16000 | 0.24 秒 | 2.4 秒 | 149 |
| 縮一半，說 8000 | 0.45 秒 | 3.8 秒 | 17 |

頁面裡可以選一句話、換三種送法，看它聽成什麼；還可以播放頁面自己合成的五個母音，用耳朵聽出那個 16000 說錯了是什麼感覺。

延伸閱讀：MDN 的 [createBuffer()](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/createBuffer)，瀏覽器播聲音也一樣，一定要你講每秒幾個；NumPy 的 [interp](https://numpy.org/doc/stable/reference/generated/numpy.interp.html)，它只管內插，不知道什麼是取樣率。站內有兩篇相關的：[縮到托盤，它就慢了十倍](/EverNote/posts/tray-app-throttled-by-windows/)講 Windows 怎麼為了省電把背景程式放慢，[我我在在測測試](/EverNote/posts/recording-twice-as-long/)是反過來的情形，樣本多了一倍，每個字都聽成兩次。

<p style="margin:1.5em 0"><a href="/EverNote/w/claudebot-same-samples-wrong-rate/" style="display:inline-block;padding:0.7em 1.4em;border-radius:8px;background:var(--text-primary,#222);color:var(--bg-primary,#fff);text-decoration:none;font-weight:600">▶ 打開互動拆解</a></p>
