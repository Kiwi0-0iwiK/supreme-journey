# Ardour bug 回報草稿

> 狀態（2026-12-02）：兩份都已送出。回報 1 為 [#10576](https://tracker.ardour.org/view.php?id=10576)（附截圖）；回報 2 為 [#10577](https://tracker.ardour.org/view.php?id=10577)，送出時碰到 Mantis「每 3600 秒最多 10 個動作」的限制，截圖和兩個標籤沒進去；12-03 00:02 補上截圖（Mantis 的上傳在 Add Note 表單裡，會產生一則只有附件的 note）和 Windows、suil 標籤。
>
> 原始草稿說明：回報到 Ardour 的 Mantis（http://tracker.ardour.org/，送出前確認是否需要帳號）。
>
> 依 Ardour 的 LLM 政策（https://ardour.org/development），LLM 產生的程式碼不能貢獻給 Ardour，所以兩份回報都只有重現步驟和文字分析，不附 patch、不貼程式碼。本機的修正（`patches/`）只自己用。
>
> 送出前建議用自己的話順過一次，並附上截圖（官方版的大視窗、空白視窗）。

---

## 回報 1：Windows 上嵌入的插件介面變小時，插件視窗不會跟著縮小

**Summary:** Windows: embedded LV2 plugin GUI window grows but never shrinks when the plugin UI requests a smaller size

**Version:** Ardour 9.10.0 official Windows x86_64 build (demo), Windows 11 Pro (26200)

**Steps to reproduce:**

1. Add LSP Parametric Equalizer x8 Mono (LV2) to a track and open its GUI.
2. In the plugin's MENU, set UI Scaling to 150%. The window grows to fit. (Expected.)
3. Set UI Scaling back to 100%.

**Expected:** The plugin window shrinks to the new, smaller GUI size.

**Actual:** The plugin content shrinks, but the Ardour window around it stays at the larger size. Closing and reopening the plugin window keeps the large size for the rest of the session. Repeating step 2 with larger values makes the window grow each time; it never gets smaller again.

**Analysis (from reading the source; I used an AI assistant to help explore the code):**

The resize callback in `libs/tk/suil/win_in_gtk2.cpp` (the Windows-only wrapper used to embed `ui:WindowsUI` plugin GUIs) only updates the size request of the embedded drawing area. A GTK2 toplevel window grows when a child's size request increases, but it does not shrink on its own when the request decreases unless the toplevel is explicitly resized. So every increase sticks.

I could confirm this by logging the sizes passed to the resize callback: the plugin does request the smaller size (for example 1296x1016 after 1620x1270), but the window never followed. The file is unchanged on master since February 2025, so this seems to still apply.

I have a local workaround (resizing the toplevel when the requested size changes), but it was written with an LLM, so per your policy I'm not submitting it as a patch.

---

## 回報 2：Windows 上 DPF 插件（如 Dragonfly Reverb）的介面一片空白

**Summary:** Windows: GUI of DPF-based LV2 plugins (e.g. Dragonfly Reverb) shows only Ardour's toolbar, plugin area is empty

**Version:** Ardour 9.10.0 official Windows x86_64 build (demo), Windows 11 Pro (26200); Dragonfly Reverb 3.2.10 official win64 release (LV2)

**Steps to reproduce:**

1. Install Dragonfly Hall Reverb 3.2.10 (LV2) into `C:\Program Files\Common Files\LV2`.
2. Add it to a bus or track and open its GUI.

**Expected:** The Dragonfly GUI appears in the plugin window.

**Actual:** The plugin window shows only Ardour's top toolbar (presets, bypass, etc.). The area where the plugin GUI should be has zero height.

（「其他 Dragonfly 插件也一樣」這句已刪掉：官方版只實測了 Hall。）

**Additional Information（最終版）：** Tested with the official Ardour 9.10.0 Windows x86_64 build (demo), Windows 11 Pro 25H2 (build 26200), PortAudio/MME. Dragonfly Reverb 3.2.10 is the official release from https://github.com/michaelwillis/dragonfly-reverb (dragonfly-reverb-3.2.10-win64.zip). Related: 0010576 (same Windows wrapper; plugin window never shrinks). Screenshot attached: Dragonfly Hall Reverb GUI in the official build, only the toolbar is visible. As a local workaround, using the child window's initial size when no resize request arrives makes the GUI appear correctly. That workaround was written with an LLM, so per your policy on LLM-generated code I'm not submitting it as a patch.

**表單欄位：** bugs／always／minor／normal／Microsoft Windows 11／9.10；Tags：Windows, suil, lv2, GUI（如果怕又碰到動作上限，標籤可以少放或不放）；截圖 `Screenshot 2026-12-02 224620.png`。

**Analysis (from reading the source; I used an AI assistant to help explore the code):**

Dragonfly's LV2 UI is declared as `ui:WindowsUI`, so it goes through the same Windows wrapper as in the previous report (`libs/tk/suil/win_in_gtk2.cpp`). The plugin creates its child window at a fixed size, but the embedded drawing area apparently never gets a size: it seems the UI does not call `ui:resize` on startup, and the Windows wrapper never looks at the size of the child window the plugin created. So the embedded area stays at 0x0.

For comparison, the X11 wrapper (`libs/tk/suil/x11_in_gtk2.c`) reads the plugin window's size hints and attributes (`XGetWMNormalHints`, `XGetWindowAttributes`) to negotiate a size, which may be why the same plugins work on Linux. The Windows wrapper has no equivalent. It's also possible this should be addressed on the DPF side by reporting its size via `ui:resize`; I'm not sure which side you'd consider responsible.

As a local workaround, using the child window's initial size when no resize request arrives makes the GUI appear correctly. That workaround was written with an LLM, so I'm not submitting it as a patch.

### 回報 2 的後續（2026-12-03）

x42（Robin Gareus）回覆可能是 DPF 的問題，並轉貼 falktx（DPF 作者）在 IRC 的說法：可能 DPF 已經修好、只是 Dragonfly 沒更新；DPF 刻意不用 `ui:resize`（LV2 已把它標成 deprecated）。狀態改成 confirmed、指派給 x42。

我們的測試：Dragonfly master（faf0322）＋ DPF develop（c9355d81，2026-12-02）自己編 Hall，搭配**原版**（未修改）的 suil Windows wrapper，介面正常顯示；同一個 session 裡官方 3.2.10 的 Room 仍是空白。3.2.10（2023-04）用的 DPF 是 dc6557a3（2023-04-22）；之後 Dragonfly 除了 DPF 更新只改了 DSP、文件和 Makefile，所以修正在 DPF 那邊。沒有測 Dragonfly master 目前釘的 DPF（4238e1c，2025-10-23）是否就夠。

建置坑：Windows 的 git 把 repo 裡的 symlink（`plugins/*/AbstractUI.*`）存成文字檔，要換成實際檔案；DGL 要用 `USE_FILE_BROWSER=false` 編（Dragonfly 頂層 Makefile 的設定），不然連結時出現 `_fail_to_link_is_mismatch_dgl_use_file_browser_off`。腳本在 `D:\src\build-dragonfly-dpfdev.sh`、`dragonfly-fix-symlinks.sh`、`dragonfly-build-hall.sh`、`build-suil-unpatched.sh`。

**已送出**：2026-12-03 13:09 UTC（台灣 21:09），note ~0030949，附兩張截圖（新版 Hall 正常 `205226.png`、官方 Room 空白 `205230.png`）。

**回覆內容：**

> Following falktx's suggestion, I rebuilt Dragonfly Hall Reverb from current dragonfly-reverb master (faf0322) with the dpf submodule moved to the latest develop (c9355d81, 2026-12-02), and tested it on Windows 11 with Ardour 9.10 using the unmodified upstream libs/tk/suil/win_in_gtk2.cpp.
>
> Result: the GUI now shows up correctly (screenshot attached). In the same session, the official Dragonfly Room Reverb 3.2.10 binary is still empty.
>
> The official 3.2.10 release (April 2023) was built with DPF dc6557a3 (2023-04-22). Since then, apart from DPF updates, Dragonfly master only changed DSP code, docs and build files, so the fix appears to be on the DPF side. I didn't test whether the DPF currently pinned in Dragonfly master (4238e1c, 2025-10-23) is already enough. From Ardour's side this can probably be closed; Dragonfly needs a new release built with a current DPF.
>
> Note: the official demo is no longer installed here, so this test used my own MSYS2 build of Ardour 9.10, with the suil Windows wrapper reverted to the unmodified 9.10 source. The official build showed the same empty window for 3.2.10 before.

**結案（2026-12-03）：** 13:42 x42 附了 `suil_win.diff` 請自己編的人測試；17:55 直接把狀態改成 resolved／fixed，修正在 Ardour 的 `9.11-1-gb38ef9be00`（剛好錯過 9.11，會進下一版）。也就是 Ardour 這邊也讓 suil 的 Windows wrapper 能處理舊版 DPF 插件，不用等 Dragonfly 出新版。

---

## 送出前的檢查清單

- [ ] 在 tracker 搜尋有沒有人回報過（關鍵字：`win_in_gtk2`、`plugin window resize Windows`、`Dragonfly empty`、`DPF`）
- [ ] 附截圖：官方版放大後縮不回去的 LSP 視窗；空白的 Dragonfly 視窗
- [x] 回報 2 的「X11 wrapper 會查子視窗大小」已確認：`x11_in_gtk2.c` 用 `XGetWMNormalHints`、`XGetWindowAttributes` 取得大小，Windows 的 wrapper 沒有對應的做法
- [ ] 也可以考慮同時通知 Dragonfly 或 DPF 的作者（GitHub issue），讓兩邊都知道
