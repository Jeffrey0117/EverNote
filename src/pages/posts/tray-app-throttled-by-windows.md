---
layout: ../../layouts/PostLayout.astro
title: 縮到托盤，它就慢了十倍
date: 2026-12-23T18:40
description: 聲聲慢常駐在系統匣時，放開按鍵到文字貼上要 4.6 秒。辨識本身沒變慢，是 Windows 把它當成背景程式，替你省電。一個 SetProcessInformation 呼叫，解碼從 2.1 秒回到 0.2 秒
tags:
  - Windows
  - Python
  - Electron
  - 效能
---

[聲聲慢](/EverNote/posts/shengshengman-intro) 是一個常駐在系統匣的語音輸入工具。

按一下鍵開始講，再按一下停，文字就貼到游標處。

原本從放開按鍵到文字出現，大約 0.4 秒。
快到我從來沒想過它會慢。

後來我把它裝起來、縮到右下角，當成每天的輸入法在用。

然後它開始慢了。

沒有報錯。
沒有當掉。
就是每講完一句話，都要等。
我量了一下，**放開按鍵到貼上，4.6 秒**。

同一台電腦、同一個模型，程式一行都沒改，只差在它縮到了托盤。

那到底是誰把它拖慢的？

## 背景程式的待遇

我先把時間拆開來看。

4.6 秒裡面，光是辨識那一步（把錄音丟給模型、拿回文字）就吃掉 2.1 秒。
同一段 4.8 秒的錄音，平常只要 0.2 秒。

模型沒換，錄音沒換，慢了十倍。
我的推測是：**CPU 給它的不是全力。**

但推測歸推測，我得先找到是誰在扣。

查下去，Windows 真的有一套會對程式扣速度的機制。

**程式沒變，變的是 Windows 怎麼看它。**

Windows 有一套 [QoS 分級](https://learn.microsoft.com/en-us/windows/win32/procthread/quality-of-service)。
QoS 不是什麼遊戲裡的畫質設定，是 Quality of Service，服務品質。
意思是 Windows 會替每個程式分等級，等級越低，給的 CPU 越省。

程式自己沒表態時，等級是 Windows 自己推斷的。
官方文件寫得很直白：視窗在前景的是 High；視窗看不到、縮小或被完全擋住的，連同它底下開出來的子程序，是 Low。
最狠的一級叫 [EcoQoS](https://devblogs.microsoft.com/performance-diagnostics/introducing-ecoqos/)，Eco 就是你想的那個 Eco，文件說它「永遠」選最省電的時脈，在有大小核的 CPU 上排去省電的小核。

我這台是 i5-14400F，剛好就是大小核混在一起的那種。

聲聲慢的辨識程序，就是那個「看不到的視窗底下開出來的子程序」。

這裡有一個我解釋不完的地方：文件寫 Low 只有在**用電池時**才降時脈，而我這台是插著電的桌機。
文件之外 Windows 實際怎麼排，我從外面看不到；我手上有的是結果，插著電也慢了十倍。

一個常駐在托盤、沒有任何可見視窗的語音工具，在 Windows 眼裡就是標準的背景程式。
Windows 不知道你下一秒就要按快捷鍵，正盯著游標等字出來。

它省錯了對象：你正在等的那個。

### 自己重現一次

寫這篇的時候我想確定，這 2.1 秒真的是省電造成的，不是別的巧合。

Windows 什麼時候決定對一個程式省電，是它自己的判斷，很難每次都剛好重現。
但這個開關是可以手動扳的。

所以我寫了一個小腳本，同一個模型、同一段錄音、同一個程序。
先要求「不要節流」，再要求「要節流」，各解碼五次取中位數，來回兩輪。
（測試錄音是模型自帶的範例檔，跟當時那段 4.8 秒的不是同一段。）

```text
錄音 5.6 秒：不節流 0.124 / 0.117 秒，強制節流 3.158 / 2.638 秒
錄音 4.5 秒：不節流 0.097 / 0.090 秒，強制節流 2.820 / 1.742 秒
```

**一樣的程式碼，差了將近二十到三十倍。**

（這支腳本是寫這篇時臨時寫的，沒有放進 repo。）

我強制打開的節流，就是最狠的 EcoQoS，比 Windows 自己推斷的 Low 更重；錄音也不同。
所以倍數不能跟當時的 2.1 秒直接比。
但方向完全一致：CPU 一被叫去省電，同一個模型就慢下來。

## 跟 Windows 說，這個不要省

既然 Windows 會自己決定要不要節流，那就別讓它決定。

[SetProcessInformation](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation) 這個 API 可以讓程式對自己表態。
傳進去的是一個 [PROCESS_POWER_THROTTLING_STATE](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-process_power_throttling_state)，裡面兩個欄位：

| 欄位 | 意思 |
|------|------|
| `ControlMask` | 這幾項我要自己管，不交給系統判斷 |
| `StateMask` | 我自己管的那幾項，要不要節流 |

兩個都是 0，就是「全交給 Windows」，也是每個程式一開始的狀態。

要讓 Windows 別碰，就把 `ControlMask` 的執行速度那一位打開，`StateMask` 那一位留 0：
**這項我自己管，而且我說不要節流。**

能選的做法其實不只一種：

| 做法 | 好處 | 代價 |
|------|------|------|
| 什麼都不做，交給 Windows 猜 | 最省電 | 常駐時被猜成背景，慢十倍 |
| **整個辨識程序都要求不節流** | 一行呼叫，永遠全速 | 閒著的時候也不省電 |
| 平常讓它省，按下快捷鍵才切成全速 | 兩邊都顧到 | 要多管一個切換時機，切晚了一樣慢 |

我選第二種。
辨識程序閒著的時候只是在等下一個指令，本來就沒什麼電可省；切換時機算錯的代價，卻是每一句話都要等。

### Python 叫不到 Win32，就借 ctypes

聲聲慢的辨識後端是 Python，不能直接呼叫 Win32 API，就用 [ctypes](https://docs.python.org/3/library/ctypes.html) 叫 `kernel32.dll`：

```python
import ctypes, sys

PROCESS_POWER_THROTTLING = 4  # 要設定的是「省電節流」這一類
EXECUTION_SPEED = 0x1         # 節流的是執行速度

class ThrottlingState(ctypes.Structure):
    _fields_ = [
        ("Version", ctypes.c_ulong),
        ("ControlMask", ctypes.c_ulong),
        ("StateMask", ctypes.c_ulong),
    ]

def disable_power_throttling():
    if sys.platform != "win32":
        return False
    try:
        k = ctypes.WinDLL("kernel32", use_last_error=True)
        # GetCurrentProcess 回的是 -1 這種假 handle，不宣告成指標，64 位元下會被截斷
        k.GetCurrentProcess.restype = ctypes.c_void_p
        k.SetProcessInformation.argtypes = [
            ctypes.c_void_p, ctypes.c_int, ctypes.c_void_p, ctypes.c_ulong,
        ]
        k.SetProcessInformation.restype = ctypes.c_int  # BOOL，非 0 就是成功
        state = ThrottlingState(1, EXECUTION_SPEED, 0)  # 我自己管，不要節流
        ok = k.SetProcessInformation(
            k.GetCurrentProcess(), PROCESS_POWER_THROTTLING,
            ctypes.byref(state), ctypes.sizeof(state),
        )
        return bool(ok)
    except Exception:
        return False
```

辨識程序一啟動、還沒載入模型之前，就先呼叫這個。

### 要不到也得照常跑

失敗只回 `False`，不丟例外。
macOS、Linux、跑在容器裡的網頁版，都沒有這個機制。
沒有就照常跑，不該因為「沒辦法要求不省電」就整個起不來。

裝好的版本啟動時，log 裡會多一行：

```text
省電節流: 已要求不節流
```

### 設了有沒有生效，讀回來看

設定完不讀回來確認，等於沒設。

同一個 API 有一個對應的 [GetProcessInformation](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocessinformation)，可以把目前的狀態讀出來。
這支檔案自己直接執行，就會印出設定前後的值：

```text
{"platform": "win32", "before": [0, 0], "applied": true, "after": [1, 0], "opted_out": true}
```

`before` 是 `[0, 0]`，全交給 Windows。
`after` 是 `[1, 0]`，執行速度這項自己管，而且不節流。

測試裡也是這樣驗的：真的在 Windows 上跑一次，讀回來，斷言 `ControlMask` 那一位是 1、`StateMask` 那一位是 0，而不是看有沒有呼叫到那個函式就算數。

## 另一半的時間

4.6 秒扣掉辨識的 2.1 秒，還有一大段。

這段落在「辨識完成」到「文字貼上」之間，在 [Electron](https://www.electronjs.org/) 那一側。

Electron 底下是 [Chromium](https://www.chromium.org/)，而 Chromium 對看不到的視窗也有一套省電：
看不到的分頁降低優先權，計時器降頻。
這在瀏覽器裡很合理，你開了五十個分頁，不需要每個都全速跑。

但聲聲慢大部分時間就是沒有可見視窗。
從 Chromium 的角度，它整個 app 都是那個「看不到的分頁」。

所以主行程啟動時，在 app ready 之前加三個 Chromium 的開關：

```javascript
app.commandLine.appendSwitch("disable-renderer-backgrounding");
app.commandLine.appendSwitch("disable-background-timer-throttling");
app.commandLine.appendSwitch("disable-backgrounding-occluded-windows");
```

三個開關各管一件事：看不到的畫面程序不降優先權、計時器不降頻、被別的視窗擋住時不被當成隱藏。
名稱和說明可以在 [Chromium 命令列開關清單](https://peter.sh/experiments/chromium-command-line-switches/)查到。

這裡有個陷阱：開關加晚了不會報錯，就只是沒效果。
它們要在 ready 之前加，之後才加，Chromium 早就照預設啟動完了。
測試裡有一條專門檢查 `main.js` 裡的呼叫位置，排在 `app.whenReady()` 前面。

這半邊我要老實講：程式註解記的是「實測多出約 2 秒」，但當時的 commit 也註明了 unverified in a packaged build，打包版還沒驗證。
辨識那一半有前後對照的數字，這一半還沒有。

## 兩個善意疊在一起

回頭看，這個 bug 沒有任何人寫錯。

Windows 想省電，合理。
Chromium 想讓看不到的視窗少吃資源，也合理。

只是它們都在猜「使用者現在在不在意這個程式」，而常駐工具剛好是猜錯的那一種：
平常完全隱形，但每次被叫到的那一刻，使用者正盯著它等。

其實還能再挖。

Electron 那半邊要在打包版上量出前後對照，才算真的結案。
更根本一點，是把「按下去當下要瞬間反應」的那一小段，拆成一個極小的常駐程式，Electron 整個 app 就不用一直醒著等。

**一個平常看不見的工具，最容易被當成沒人在等。**

這篇是語音辨識系列的一篇，其他篇在：[所有你應該知道的語音辨識，都在這](/EverNote/posts/speech-recognition-series-index)

GitHub Repo: [Jeffrey0117/SpeakSlow](https://github.com/Jeffrey0117/SpeakSlow)
