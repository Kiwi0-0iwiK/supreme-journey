# Ardour 人聲處理（Windows 自己編譯）

> 狀態：🟡 進行中
> 開始日期：2026-12-02

## 目標

用免費、跨平台的 Ardour 做人聲處理，包含即時監聽（邊唱邊聽到處理過的聲音）。
設備刻意從最陽春的開始：Razer Kiyo X 攝影機的麥克風、Sony MDR-EX255 入耳式耳機，沒有錄音介面。

Ardour 的官方 Windows 版要付費，試用版會定時靜音，所以整套（Ardour 和插件）都從原始碼自己編譯。

## 進度

- [x] 在 Windows 上用 MSYS2 編譯 Ardour 9.10，修掉 6 個 Windows／中文環境的問題
- [x] 編譯 LSP Plugins 1.2.37（並讓 Windows 版也能在 mixer 顯示預覽圖）
- [x] 編譯 x42 插件（EQ、壓縮、限幅、修音、調音）
- [x] 安裝 RNNoise 降噪、Dragonfly Reverb
- [x] 完成第一版人聲效果鏈：Low Cut → Gate → 高頻 Gate → EQ → 壓縮 → 去齒音，加上殘響與 Slapback Delay 兩個 send
- [ ] 實際唱一首歌錄下來，從頭聽過再微調
- [ ] 把設定存成 Ardour 範本（Session → Save Template）
- [ ] 改善收音：麥克風靠近嘴巴，或之後換有直接監聽的 USB 動圈麥克風

## 文件

| 檔案 | 內容 |
|------|------|
| [vocal-processing.md](vocal-processing.md) | 人聲效果鏈：每個插件在做什麼、我的設定值、調整時踩過的坑 |
| [build-notes.md](build-notes.md) | 技術面：Ardour 與插件的編譯、修過的 bug、安裝位置、升級時怎麼重做 |
| [bug-report-drafts.md](bug-report-drafts.md) | 兩個 Ardour 本身的 Windows bug（已用官方版確認），已回報為 [#10576](https://tracker.ardour.org/view.php?id=10576)、[#10577](https://tracker.ardour.org/view.php?id=10577)。依 Ardour 的 LLM 政策只寫文字分析、不附 patch |
| [patches/](patches/) | 對 Ardour 與 LSP 原始碼的本機修改。Ardour 那份可以直接 `git apply`；LSP 那份是兩個 repo（主 repo 與 `modules/lsp-plugin-fw`）的 diff 接在一起，要分開套用 |

## 筆記 / 想法

- 最大的限制不是軟體，是收音：Kiyo 離嘴太遠，人聲和底噪只差 10～20 dB，Gate 很難調得乾淨。
- WASAPI 共享模式加上 webcam 驅動，Ardour 回報的 I/O 延遲約 46 ms；之後可以試 WDM-KS。

## 相關資源

- [Ardour](https://ardour.org/) · [Ardour FAQ：為什麼沒有 Windows 原生編譯說明](https://ardour.org/faq.html#windowsbuild)
- [LSP Plugins](https://github.com/lsp-plugins/lsp-plugins) · [LSP 控制項說明](https://lsp-plug.in/?page=manuals&section=controls)
- [x42 plugins](https://x42-plugins.com/x42/)
- [noise-suppression-for-voice（RNNoise）](https://github.com/werman/noise-suppression-for-voice)
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb)
