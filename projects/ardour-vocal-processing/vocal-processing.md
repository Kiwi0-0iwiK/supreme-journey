# 人聲處理：效果鏈與設定

> 2026-12-02 第一版。設定值是從 Ardour session 存檔直接讀出來的。

## 設備與音訊設定

| 項目 | 設定 | 備註 |
|------|------|------|
| 麥克風 | Razer Kiyo X（攝影機內建） | 全指向、離嘴遠，底噪和房間聲多 |
| 耳機 | Sony MDR-EX255 入耳式 | 阻抗低、很好推，平常音量只要開很小；隔音好，監聽聲不會漏回麥克風 |
| Ardour 音訊後端 | PortAudio → Windows WASAPI | 沒有 ASIO（MSYS2 的 portaudio 沒編進去） |
| 取樣率 / Buffer | 48 kHz / 64 samples | 64 samples 單向約 1.3 ms；Ardour 回報整體 I/O 延遲約 46 ms，多出來的在 WASAPI 與驅動 |
| Record Monitoring | Ardour | 沒有硬體監聽，要靠軟體才聽得到處理過的聲音 |
| MIDI | None | |
| Windows 麥克風 | 音訊增強（Voice Clarity）關閉、輸入音量 100、48000 Hz | 見下面「Voice Clarity」一節 |

## 效果鏈總覽

```
KiwiVocal（mono）
  Low Cut(LSP EQ) → Gate → 高頻 Gate(LSP 多頻段) → x42-eq → LSP Compressor → 去齒音(LSP 多頻段壓縮) → 推桿
                                                                                   ├→ send -22.8 dB → Reverb Bus（Dragonfly Hall）
                                                                                   └→ send -18.2 dB → Delay Bus（LSP Slapback Delay）
Master：x42-dpl 限幅器（-1 dB）→ 推桿（-20 dB，拿來當監聽音量）
```

訊號由上往下處理。順序的原則：先清理（切低頻、擋底噪），再調音色（EQ），再控制動態（壓縮），最後修細節（去齒音）；空間效果（殘響、延遲）用 send 放在另外的 bus。

## 各插件設定與用途

### 1. Low Cut（LSP Parametric Equalizer x8 Mono）

切掉人聲用不到的低頻：桌子震動、冷氣風扇的嗡嗡聲、噴麥的悶聲。

| 參數 | 值 |
|------|----|
| 濾波模式 | IIR（不增加延遲；FIR／FFT 是線性相位但有延遲，不適合即時監聽） |
| 第 1 段 | Hi-pass，73.8 Hz |
| Input 增益 | +16 dB（Kiyo 收音小聲，在這裡拉大） |

- 用 EQ 的一段當 Low Cut，跟獨立的 High/Low Pass 插件在聲音上沒有差別，差在功能多寡和使用方式。
- 在 Windows 上，LSP 原本不會在 mixer 顯示預覽圖，自己改了編譯設定才有（見 build-notes.md）。

### 2. Gate（LSP Gate Mono）

不出聲時把底噪壓低。它只看音量大小，分不出人聲、鍵盤聲還是摩擦滑鼠墊的聲音。

| 參數 | 值 | 說明 |
|------|----|------|
| Threshold / Zone | -28 dB / -3 dB | 開門門檻 |
| Hysteresis | 開，-3 dB / -3 dB | 關門點比開門點低，避免來回開關 |
| Reduction | -20 dB | 門關上時壓多少（建議可以改成 -12～-15 比較自然） |
| Attack / Hold / Release | 3 / 60 / 75 ms | 開門速度 / 停止後維持開門多久 / 關門要花多久 |
| Sidechain | RMS、10 ms | |

Hold 和 Release 的關係：聲音停止 → Hold 時間內保持全開 → Release 時間內慢慢關上 → 壓到 Reduction 的量。

### 3. 高頻 Gate（LSP Multiband Gate Mono x8）

只在 5000 Hz 以上作用：高頻沒有聲音時，把 webcam 的嘶嘶聲壓掉，平常不損失亮度。

| 參數 | 值 |
|------|----|
| 分頻點 | 5000 Hz（只開這一個） |
| 低頻段 | 不處理 |
| 高頻段 | Threshold -40 dB、Reduction -6 dB、Attack 3 ms、Release 100 ms、Hysteresis -3 dB、Zone -6 dB |

- 分頻點原本設 3388 Hz：唱長母音時高頻能量少，門會關上，聲音突然變悶，所以往上移到 5000 Hz。
- Attack 原本 20 ms：子音（ㄙ、ㄊ、ㄘ）的開頭都是高頻，太慢會吃掉字頭，改成 3 ms。

### 4. EQ（x42-eq，Parametric Equalizer Mono）

| 頻段 | 設定 | 用途 |
|------|------|------|
| Low Shelf | 290 Hz 以下 -2 dB | 減少悶、混濁 |
| High Shelf | 3 kHz 以上 +3 dB | 增加清晰度 |

原本是 -6 / +6 dB：低頻減太多聲音會變薄，高頻加太多會同時放大齒音和底噪。原則是少量多次，開關比較，確認是變好不是只有變大聲。

### 5. 壓縮器（LSP Compressor Mono）

人聲的峰值和一般音量差 15～25 dB 很正常。壓縮器把太大聲的壓下來、再整體拉大，讓聲音比較穩、比較貼近。

| 參數 | 值 |
|------|----|
| Threshold | -24 dB |
| Ratio | 3.6:1 |
| Attack / Release | 20 / 100 ms |
| Knee | -6 dB（軟拐點） |
| Makeup | +6 dB |

- Threshold 原本 -44 dB：正常講話大約 -10～-30 dB，等於每個字都被壓十幾 dB，聲音很扁，停頓時底噪還會被拉起來。
- 調法：講話時增益衰減大多在 3～6 dB；Makeup 調到開關壓縮器時音量差不多。

### 6. 去齒音（LSP Multiband Compressor Mono x8，改名 de-esser）

| 參數 | 值 |
|------|----|
| 分頻點 | 5500 Hz |
| 低頻段 | Ratio 1:1（不壓） |
| 高頻段 | Threshold -20 dB、Ratio 4:1、Attack 2 ms、Release 80 ms |
| SC boost | None |

踩過的坑：

- 一開始整體聲音變悶：說「二」（沒有齒音）時高頻段就被壓了 20 dB。原因是 SC boost 設成 Pink BT。
- SC boost 只影響「判斷音量」的側鏈：在側鏈上加一個高頻越高加越多的傾斜 EQ（Pink 約 +3 dB／八度、Brown 約 +6 dB／八度），用來讓整首音樂的各頻段觸發程度平均。用在只壓最高一段的去齒音上，等於把高頻的判斷音量灌大，平常講話也一直超過門檻。去齒音要設 None。
- 前面壓縮器的 Makeup 改了，送進去齒音的音量就會變，去齒音要最後調。
- 驗收：說「二」時幾乎不壓；說「四十四隻石獅子」時只有齒音壓 3～8 dB。

### 7. 殘響（Dragonfly Hall Reverb，放在 Reverb Bus）

用 send 而不是直接掛在人聲軌上：人聲軌保持乾淨原聲，殘響量可以分開調，之後多軌可以共用同一個空間。

| 參數 | 值 | 說明 |
|------|----|------|
| Dry Level | 0% | bus 上只要殘響聲 |
| Early / Late | 50% / 100% | |
| Size / Width | 24 m / 100% | 小廳 |
| Predelay | 19.5 ms | 殘響晚一點才進來，咬字比較清楚（原本 4 ms） |
| Decay | 1.3 s | |
| Low Cut / Low Mult | 100 Hz / 1.0 | Low Mult 原本 1.3，低頻殘響比其他頻率久會更糊 |
| High Cut / High Mult | 7600 Hz / 0.5（5500 Hz 以上衰減較快） | 殘響比較溫暖 |
| Send | -22.8 dB | |

### 8. Slapback Delay（LSP Slapback Delay Stereo，放在 Delay Bus）

| 參數 | 值 |
|------|----|
| Tap 1 | 約 150 ms、置中 |
| 濾波 | Low Cut 250 Hz、High Cut 6500 Hz（回聲不跟人聲搶） |
| 乾聲 | 靜音（bus 上只要回聲） |
| Send | -18.2 dB（原本 -14.3，太明顯） |

### 9. 限幅器（x42-dpl Digital Peak Limiter Stereo，放在 Master）

最後的保險，不是拿來把聲音變大。

| 參數 | 值 |
|------|----|
| Threshold | -1 dB |
| Release | 10 ms |
| True Peak | 關（輸出成檔案上傳時建議打開） |

Master 上的順序是「限幅器 → 推桿」。推桿目前拉到 -20 dB 當監聽音量；之後要輸出檔案時推桿要回到 0 dB，監聽音量改用 Windows 音量調。

## 觀念整理

### 增益分配（gain staging）

- 插件分兩類：EQ、殘響這類線性的，音量大小不影響效果；Gate、壓縮器、限幅器看音量決定動作，都有 Threshold。
- 前面的音量改了幾 dB，後面所有 Threshold 就要跟著改幾 dB；Ratio、Attack、Release 不用動。
- 先決定輸入音量（正常唱歌峰值約 -12～-6 dBFS）之後就不要再動。想聽大聲一點，調 Master 推桿或 Windows 音量，不要動 Input 或 Trim。
- Ardour 內部是 32 位元浮點數，中間過程超過 0 dB 不會爆音，只有最後輸出才會。

### 音量表

- 人聲軌的音量表是 dBFS。Master 的音量表是 K-14 刻度：Master 顯示的數字減 14 才是 dBFS，所以 Master 顯示超過 0 還沒有爆音。
- Mono 軌送進立體聲 Master，每一邊大約小 3 dB（聲像規則）。
- 調 Gate 要看人聲軌自己的表，或 Gate 視窗裡的輸入表。

### Gate 的 Hysteresis 陷阱（這次最花時間的地方）

- LSP Gate 開門和關門用的不是同一個門檻：關門點 ≈ Threshold + Hysteresis + Zone。
- 原本 Threshold -44、Hysteresis -10、Zone -6，關門點落在 -54～-60 dB，底噪在 -40～-50 dB，門開了就關不上，聽起來像 Gate 沒作用。
- 看 LSP Gate 的時間圖就能判斷：紫線是包絡（Gate 實際看的值），洋紅橫線是開門門檻，青色是關門區間，藍線與 Gain 表是目前壓了多少（-0.00 代表門開著）。
- 解法是把 Hysteresis 和 Zone 縮小到 -3 dB，讓關門點剛好卡在底噪上方。

### Gate 能做和不能做的

- 能做：不出聲時壓掉底噪。
- 不能做：說話當下的背景噪音、鍵盤聲、摩擦聲。它只看音量，分不出種類。
- 這類問題要靠 AI 降噪（RNNoise）或物理方法：不出聲時手離開滑鼠、鍵盤遠一點、麥克風靠近嘴巴。
- Sidechain 濾波（HP 150 Hz、LP 4000 Hz）可以讓 Gate 主要看人聲頻段，減少鍵盤聲誤觸，但沒辦法完全擋。

### 降噪：RNNoise、Windows Voice Clarity、自己處理

| | 優點 | 缺點 |
|---|---|---|
| Windows Voice Clarity | 一鍵開啟，說話當下的噪音也會處理 | 黑盒子、為通話設計；全系統生效；切換時會重置音訊裝置，讓 Ardour 卡死 |
| RNNoise（插件） | 只影響 Ardour、隨時可開關；說話、直播時效果好 | 固定約 10 ms 延遲；為說話訓練，唱歌的長音、氣聲可能被吃掉 |
| 自己用 Gate／EQ 處理 | 每一步看得到、調得動，適合唱歌 | 只能處理不出聲時的噪音 |

目前做法：唱歌時關掉 Windows 的處理，在 Ardour 裡自己處理；講話、直播時再考慮開 RNNoise。

### Voice Clarity 的發現過程

一開始安靜時連波形都沒有，Gate 毫無作用：輸入已經加了 +16 dB，webcam 卻完全沒有嘶聲，這不正常。結果是 Windows 麥克風的音訊增強（Voice Clarity）開著，在 Ardour 之前就降過噪了。關掉之後底噪出現（約 -40～-50 dB），Gate 才有東西可以壓。

注意：在 Ardour 開著時改 Windows 音效設定，會重置音訊裝置，Ardour 會卡死，只能強制結束。改設定前先關 Ardour，或在 Audio/MIDI Setup 按 Stop。

## 還沒做 / 之後想試

- Gate 的 Reduction 從 -20 改成 -12～-15。
- 殘響 Low Cut 可以試 200～300 Hz。
- 試 Dragonfly Plate／Room 的差別（已安裝）。
- 試 WDM-KS 驅動降低延遲。
- 存成 Ardour 範本。
