# 本機語音轉字幕筆記 — 在 16 GB 顯示卡上把影片轉成字幕

> 狀態：使用中（2026-11-30 開始，12-01 整理）
> 動機：文字模型之後想看其他類型的模型。語音輸入需求不大，主要是把影片或錄音轉成字幕；既然對硬體要求不高，就挑最好的，順便學怎麼評估、怎麼改進
> 相關筆記：[local-ai.md](local-ai.md)（總覽）、[local-llm.md](local-llm.md)（文字模型，校對和合併用到的 27B 在這裡）、[local-image-gen.md](local-image-gen.md)（生圖）

---

## 零、怎麼用（先看這裡）

所有東西都在 `D:\LocalAI\asr\`。一行指令把影片轉成字幕：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File D:\LocalAI\asr\make-subs.ps1 "D:\影片\xxx.mp4"
```

| 影片是什麼 | 加什麼參數 | 用哪個模型 | 輸出 |
|---|---|---|---|
| 中文、中英夾雜（預設） | 不用加 | FireRedASR2 | `xxx.zh-TW.srt` |
| 英文 | `-English` | Parakeet v2 | `xxx.en.srt` |
| 想換另一個模型比較 | `-Engine qwen`（可以配 `-English`） | Qwen3-ASR | 同上 |
| 專有名詞很多 | `-Proofread -Context "講者、主題、會出現的名字"` | 轉完再用 Ollama 的 27B 校對 | 另存 `xxx.zh-TW.proofread.srt` |

- 影片、音檔都可以，一次可以給好幾個檔案；字幕存在原檔旁邊，MPC-HC 會自動載入
- 中文輸出已經轉成台灣繁體和台灣用語；`-Simplified` 保留簡體
- `-Context` 可以直接寫文字，也可以給一個 .txt 檔的路徑；寫得越具體校對越準
- 速度：一小時的影片 2～5 分鐘，加校對再多 1～2 分鐘
- 顯存：每個辨識模型都在 10 GB 以內，轉完程式就結束、顯存就放掉。校對完 27B 會在 Ollama 多留 5 分鐘
- 旁邊的 `.json` 是原始結果（每個字的時間），之後改切行規則可以重新產生字幕，不用重新辨識

**三模型合併**（目前最準，但還沒包進 make-subs，要手動跑三個模型再跑 `fuse.py`，見第五節）。

### 在 MPC-HC 看字幕

- 影片和字幕放同一個資料夾、字幕檔名以影片檔名開頭，就會自動載入；同名的字幕有好幾份時全部都會載入，右鍵 → 字幕選單切換
- **副字幕軌**：MPC-HC 可以同時顯示兩條字幕（設定 `SecondarySubVerPos=8` 是放在上方）。主字幕放一個模型、副字幕放另一個，對照著看很好用
- **純音訊檔（m4a、mp3）不會顯示字幕**，因為沒有畫面可以疊。要看的話做一個黑畫面加原音軌的 mp4：
  `ffmpeg -f lavfi -i color=c=black:s=1280x720:r=2 -i x.m4a -map 0:v -map 1:a -c:v libx264 -preset ultrafast -tune stillimage -c:a copy -shortest x.mp4`
- MPC-HC 開著的時候，會把同名的 wav／m4a 當成外部音軌一起開著，這時候那些檔案搬不動也刪不掉
- 手動載入：把 .srt 拖進播放視窗，或按 Ctrl+L

---

## 一、結論

**中文（張忠謀台大演講 30:00～33:59，人工校對的標準答案，約 500 個字）**

| 方法 | 錯誤率 | 不算語助詞 |
|---|---|---|
| Whisper large-v3 | 34.8% | 31.5% |
| Qwen3-ASR 1.7B（預設切 180 秒一段） | 15.4% | 14.4% |
| FireRedASR2 | 12.9% | 13.8% |
| Qwen3-ASR 1.7B，切 20 秒一段（現在的預設，12-01 微調實驗時發現） | 11.7% | 11.5% |
| FireRedASR2 → 27B 校對 | 12.7% | 13.5% |
| 三模型合併（FireRed＋180 秒 Qwen＋Whisper） | 11.9%（整場跑 12.3%） | 10.8% |
| **三模型合併（FireRed＋20 秒 Qwen＋Whisper）** | **9.4%** | **8.8%** |

**英文（Apple 2026-09-09 發表會 77 分鐘，Apple 的人工字幕當標準答案，約 10,700 字）**

| 方法 | 錯誤率 | 轉 77 分鐘 |
|---|---|---|
| Parakeet v3 | 6.85% | — |
| Qwen3-ASR 1.7B（預設切 180 秒一段） | 4.54% | 約 3.7 分鐘 |
| Qwen3-ASR 1.7B，切 20 秒一段 | 3.50% | 約 4.7 分鐘 |
| Parakeet v2 | 3.35% | 約 2.2 分鐘 |
| 合併 2 個（Parakeet v2＋Qwen） | 3.50% | 約 4 分鐘 |
| Parakeet v2 → 27B 校對 | 3.06% | 再加 75 秒 |
| 三模型合併（Parakeet v2＋180 秒 Qwen＋Parakeet v3） | 2.59% | 再加約 4 分鐘 |
| **三模型合併（Parakeet v2＋20 秒 Qwen＋Parakeet v3）** | **2.44%** | 再加約 5.5 分鐘 |

學到的事：
1. **中文用 FireRedASR2，英文用 Parakeet v2。** 專精單一語言的模型，在那個語言上贏過什麼都會的模型
2. **FireRed 錯得「誠實」，Qwen 會亂編。** FireRed 聽不清楚就寫成發音接近的字，看的人還猜得到；Qwen 偶爾整段編出不相干的內容（「Michael Jackson」「Benjamin」），字幕最怕這種
3. **27B 校對值得開**，專有名詞明顯變好，但它也會亂猜（把 Gordon Moore 改成「郭台銘」）
4. **合併至少要三個模型。** 兩個意見不同時沒辦法多數決，27B 只能猜，結果沒有比較好
5. **合併時每個模型的時間要對齊**，否則反而變差（中文第一次合併是 19.0%，比任何單一模型都差，見第五節）
6. 中文樣本只有 4 分鐘，差 1% 大約是 5 個字，結論要保守看；英文樣本大，比較可信
7. **Qwen 的切段長度影響很大（12-01 補）。** 要時間戳時 qwen-asr 預設 180 秒一段，改成 20 秒後中文 15.4% → 11.7%（單一模型最好，贏 FireRed）、英文 4.54% → 3.50%，而且 35 分附近的「Michael Jackson／Benjamin」胡編消失。第 2 點「Qwen 會亂編」很可能主要是段太長造成的。`qwen_srt.py` 已改成預設 20 秒（`--chunk=180` 回到原行為）；三模型合併換上新的 Qwen 後，中文 12.3% → 9.4%、英文 2.59% → 2.44%。make-subs 的中文預設引擎還是 FireRed（單一模型 Qwen 11.7% 比 FireRed 12.9% 好，但只差約 6 個字，而且 FireRed 錯得比較誠實，先不換）

---

## 二、名詞

| 名詞 | 意思 |
|---|---|
| ASR／STT（Automatic Speech Recognition／Speech-to-Text） | 語音辨識、語音轉文字，兩個詞同一件事 |
| WER（Word Error Rate） | 單字錯誤率（英文）：(替換＋漏掉＋多出來的字) ÷ 標準答案的字數 |
| CER（Character Error Rate） | 字元錯誤率（中文），一個中文字算一個單位 |
| MER（Mixed Error Rate） | 混合錯誤率：中文以字、英文以單字為單位。中英夾雜時用這個。注意：jiwer 等工具裡的 MER 指的是另一個東西（Match Error Rate），這裡是中英夾雜論文的用法 |
| RTF（Real-Time Factor） | 即時因子：轉檔時間 ÷ 音檔長度。0.05 表示一小時的音檔 3 分鐘轉完 |
| VAD（Voice Activity Detection） | 人聲偵測，找出哪幾段有人在講話，用來把長音檔切成小段 |
| LID（Language Identification） | 語言辨識，判斷這段是中文還是英文。FireRed 那套裡有 |
| AED（Attention-based Encoder-Decoder） | FireRedASR2-AED 的模型架構：編碼器聽音、解碼器逐字寫出文字 |
| TDT（Token-and-Duration Transducer） | Parakeet 的架構：每輸出一個字順便預測它佔多久，所以快而且自帶時間戳 |
| 時間戳 | 每個字或每一句在幾分幾秒。字幕要有時間戳才知道什麼時候顯示 |
| 強制對齊（forced alignment） | 已經有文字，再去算每個字在音檔裡的時間。Qwen3-ASR 要另外配一個對齊模型才有字級時間 |
| 幻覺 | 模型寫出沒有講過的內容。Whisper 最有名 |
| 標準答案（reference） | 人工確認過的正確逐字稿，用來計算錯誤率 |
| 偽標籤 | 用模型產生的結果當作訓練資料的答案（沒有人工字幕時的替代品） |
| OpenCC s2twp | 簡體轉台灣繁體，連用語一起轉（软件 → 軟體） |

中國的模型（FireRed、Qwen）和 Whisper 都輸出簡體，所以都要轉一次。

---

## 三、模型怎麼選（2026 年底）

### 中文

| 模型 | 公布的中文錯誤率（4 個普通話測試集） | 時間戳 | 備註 |
|---|---|---|---|
| **FireRedASR2-AED**（小紅書，2026-02） | 約 3% | 內建字級 | 一套全包：VAD、語言辨識、辨識、標點 |
| Qwen3-ASR 1.7B（阿里，2026-01） | 3.76% | 要另配對齊模型 | 30 種語言＋22 種方言，英文也不錯 |
| Whisper large-v3（OpenAI） | 約 10% | 有，但長音檔很亂 | 99 種語言，最通用；中文明顯較弱 |

公布的數字是各家自己測的，所以才要自己做標準答案實測。社群常用的 faster-whisper-xxl 時間軸最穩，但中文準確度差，沒裝。

### 英文

| 模型 | 英文榜單平均錯誤率 | 備註 |
|---|---|---|
| Canary-Qwen-2.5B（NVIDIA） | 約 5.6% | 第一梯隊，但要 NeMo（主要支援 Linux），沒裝 |
| **Parakeet TDT 0.6B v2**（NVIDIA） | 約 6% | 只有英文，極快，內建字級時間戳 |
| Parakeet v3 | — | 加了 25 種歐洲語言，英文比 v2 差 |
| Qwen3-ASR 1.7B | — | 官方表格上英文全面贏 Whisper large-v3 |
| Whisper large-v3 | 6.5～7.4% | 已經不是第一 |

榜單是 Hugging Face Open ASR Leaderboard，數字來自二手整理文章，彼此有出入。

**NVIDIA 的模型都不支援中文**，中英夾雜的影片只能用 FireRed 或 Qwen。

---

## 四、檔案在哪裡

```
D:\LocalAI\asr\
├── make-subs.ps1          一行轉字幕（第零節）
├── srt_common.py          共用：寫 SRT、轉台灣繁體、切字幕行
├── firered_srt.py         FireRedASR2 → SRT（中文預設）
├── qwen_srt.py            Qwen3-ASR → SRT（--lang=Chinese/English）
├── parakeet_srt.py        Parakeet → SRT（英文預設；--v3）
├── whisper_srt.py         Whisper large-v3 → SRT（要 --vad-from，見第六節）
├── proofread.py           用 27B 校對字幕
├── fuse.py                三模型合併
├── compare_wer.py         英文計分：對人工字幕算 WER
├── compare_cer.py         中文計分：對標準答案算 MER
├── show_span.py           幾份字幕並排看同一段時間
├── make_reference_draft.py 從字幕產生標準答案的草稿
│
├── firered\               FireRedASR2S 原始碼（git clone）＋ 它的 Python 環境
├── qwen\.venv\            Qwen3-ASR 的環境（Whisper 也借用這個）
├── parakeet\.venv\        Parakeet 的環境（onnx-asr）
├── .uv-python\            uv 裝的 Python 3.12
├── .uv-cache\             uv 的下載快取（可以用 uv cache clean 清掉）
│
├── models\                約 24 GB
│   ├── FireRedASR2-AED\        4.4 GB  辨識
│   ├── FireRedLID\             3.3 GB  語言辨識
│   ├── FireRedPunc\            1.2 GB  加標點
│   ├── FireRedVAD\             人聲偵測
│   ├── Qwen3-ASR-1.7B\         4.4 GB
│   ├── Qwen3-ForcedAligner-0.6B\ 1.7 GB  給 Qwen 算字級時間
│   ├── parakeet-tdt-0.6b-v2-onnx\ 3.0 GB
│   ├── parakeet-tdt-0.6b-v3-onnx\ 3.0 GB  只有歐洲語言才用得到
│   ├── silero-vad-onnx\        Parakeet 用的人聲偵測
│   └── whisper-large-v3\       2.9 GB（只留 fp16）
│
├── eval\                  標準答案
│   ├── morris-30-40.reference.txt          草稿（從校對版產生）
│   ├── morris-30-40.reference changed.txt  人工改過的原檔（改到 33:59）
│   └── morris-30-34.reference.txt          整理後的標準答案（計分用，★ 是推測待確認）
│
└── test\                  測試影片和各種結果
    ├── morris-ntu\        張忠謀台大演講
    ├── apple-2026-09\     Apple 發表會（含人工字幕 .en.vtt）
    └── _sample\           Qwen 官方 4 秒範例
```

每個測試資料夾裡，檔名的意思：

| 檔名 | 是什麼 |
|---|---|
| `x.m4a` | 從 YouTube 下載的音軌 |
| `x.mp4` | 黑畫面＋原音，給 MPC-HC 看字幕用 |
| `x.context.txt` | 影片標題和簡介，給 27B 當背景資料 |
| `x.firered.srt`、`x.qwen.srt`、`x.whisper.srt`、`x.parakeet.srt`、`x.parakeet-v3.srt` | 各模型單獨的結果 |
| `x.zh-TW.srt`、`x.en.srt` | make-subs 的輸出（內容等於預設模型那份） |
| `x.proofread.srt` | 27B 校對版，改了哪些在 `.changes.json` |
| `x.fused3.srt` | 三模型合併版（張忠謀那場是整場；`fused3b-3034` 是只跑 30～34 分的版本） |
| `x.fused2.srt` | 兩模型合併（Apple） |
| `x.en.vtt` | Apple 上傳的人工字幕（標準答案） |
| `.json` | 每份字幕的原始結果，可以用 `--from-json` 或 `--rerender` 重新切行 |

16 kHz 的 wav 已經刪掉，要重跑模型時用 `ffmpeg -i x.m4a -ar 16000 -ac 1 -c:a pcm_s16le x.wav` 再轉。

---

## 五、實驗經過

### 1. 中文：FireRed vs Qwen（11-30，張忠謀台大演講）

挑 2024-12-16〈半導體生涯的教訓〉（59 分鐘）是因為難：講者 93 歲、口音重、中英夾雜很多半導體術語，前面還有主持人。

| | FireRedASR2 | Qwen3-ASR |
|---|---|---|
| 轉 59 分鐘 | 5 分鐘 | 2.4 分鐘（顯存峰值 8.4 GB） |
| 語助詞（啊、呃） | 照實記 | 照實記 |
| 英文大小寫 | 差（Ibm、tsmc） | 好（IBM、TSMC） |
| 英文術語 | 比較接近（waiver fabrication ≈ wafer、pervasiveness） | 有時對（self-reliant），有時亂編 |
| 亂編 | 少 | 35 分附近整段亂編（Benjamin、Michael Jackson） |

兩個都沒聽出 Sylvania（他早年的公司），Qwen 還把 Detroit 聽成「的確」。

### 2. 英文：Parakeet vs Qwen（12-01，Apple 發表會）

錄音乾淨、講者都是母語者，比張忠謀那場簡單很多，所以三個都在 7% 以內。Apple 在 YouTube 上傳了人工字幕，可以精確算錯誤率。共同的錯是產品名（Duo 聽成 dual、A20 寫成 twenty），背景音樂的歌詞也都硬轉成亂七八糟的文字。

### 3. 用 27B 校對（12-01）

讓 Ollama 的 Qwen3.8 27B 讀整份字幕，只修聽錯的字。

- 每批 30 行字幕送過去，附前 6 行當上下文；思考關閉、temperature 0.2
- 用 Ollama 的 `format`（JSON schema）要它只回傳「有改的行的編號＋新內容」，所以字幕的行數和時間完全不會動
- 提示詞要它不改寫、不刪語助詞、不合併拆行、沒把握就不改
- 保護機制：新舊內容差太多（相似度低於 0.5）或長度暴增的修改一律退回

改對的例子：
- 中文：c口電機系 → MIT 電機系、工餘院 → 工研院、太極殿 → 台積電、新組 → 新竹、jackeylobe → Jack Kilby、tax instruments → Texas Instruments、waiver fabrication → wafer fabrication、birthday → Berkeley、experienced curve → experience curve
- 英文：iPhone Dual → Duo、A twenty Pro → A20 Pro、A and C → ANC、facial audio → spatial audio、secure exclave → enclave、$7.99 → $799

改錯的例子：
- **Gordon Moore 被改成「郭台銘」**（原本 FireRed 寫「郭沫若」），有標準答案才抓到
- 主持人 Joz 被猜成 Jony
- 跨兩行的「sh / ips」（chips）被改成 semiconductor

保護機制也擋掉了改對的（「澳門啊steve澳門」→ Sam Altman），這是取捨。

### 4. 多模型合併（12-01）

想法：每個模型錯的地方不一樣，讓 27B 看幾個版本、選出最合理的。研究上叫系統結合，以前用投票（ROVER），現在用 LLM。

`fuse.py` 的做法：
1. 第一個模型當「錨」，用它的停頓把時間軸切成 15～40 秒一段（時間窗）
2. 其他模型的每個字，用文字比對對到錨模型的時間軸上
3. 每個時間窗把「System A／B／C」幾個版本＋前一段的結果＋影片簡介送給 27B，回傳合併後的文字
4. 合併後的文字再對齊一次時間，切成正常長度的字幕行

中文原本只有兩個模型，所以加了 Whisper large-v3 當第三個。

**中文第一次合併反而變差（19.0%）**，原因是時間對不齊：Whisper 是 25 秒一大段，整段的字都算在開頭那個時間窗，內容「跑在前面」、下一個窗變空的，27B 就把同一段話寫了兩次；只剩兩個版本可以比時，又挑到 Qwen 亂編的字。改成用文字比對把每個字對到 FireRed 的時間軸之後，降到 11.9%。英文也用同樣的方法重跑，2.66% → 2.59%，所以這成了預設做法。

剩下的錯主要是 27B 在「IEEE」（Whisper 聽到的）和「Iqbal」（Qwen 聽到的）之間選錯了。在背景資料多寫一句「會提到 IEEE Medal of Honor」應該就能修好。

### 5. 做中文標準答案（12-01）

- 用 `make_reference_draft.py` 從校對版產生 30:00～40:00 的草稿，人工邊聽邊改，實際改完 30:00～33:59
- 很多地方人耳也聽不懂。**主字幕放校對版、副字幕放 Qwen**，對照著聽很有幫助：很多中英夾雜是看 Qwen 才聽懂的（chemist、physicist、flip-flops、general manager）
- 聽不出的英文靠演講內容推：這段在講 IEEE Medal of Honor（張忠謀 2011、Gordon Moore 2008 得獎；獎金從 5 萬美元提高到 200 萬），所以「medal ??」= Medal of Honor、「gorden mall」= Gordon Moore、「i 開頭的字」= IEEE。後來 Whisper 的結果也印證了（它聽到「Gordon Moore」「IEEE 忽然宣佈」）
- 草稿從校對版產生，改的人沒注意到的錯會讓校對版佔便宜，這是這份標準答案的偏差
- 推測的行標了 ★，之後重聽確認

---

## 六、踩過的坑

### 安裝

| 坑 | 解法 |
|---|---|
| uv 把 Python 裝進 AppData 失敗（Claude 桌面版 shell 的 MSIX 導向） | 設 `UV_PYTHON_INSTALL_DIR`、`UV_CACHE_DIR`、`HF_HOME` 到 D 槽 |
| `uv pip install -U qwen-asr` 把 CUDA 版 torch 換成 CPU 版 | `--reinstall-package torch` 指定 `+cu128` 裝回來，檢查 `torch.cuda.is_available()` |
| FireRed 的 requirements.txt 鎖 torch 2.1＋cu118，不支援 50 系；pyproject 還有 `[tool.uv.pip]` 指向 cu118 | 加 `--no-config`，照 pyproject 的版本（torch 2.10、transformers 5.1）裝 cu128 版 |
| FireRed 是 git clone 的第三方程式碼，Claude 的自動權限檢查擋下執行 | 使用者同意後才執行（官方只在 Linux 測過，Windows 實際能跑） |
| onnxruntime 1.32 不載入外部權重檔在模型資料夾外面的模型；Hugging Face 快取在 Windows 上會把 `.onnx` 和 `.onnx.data` 放到不同資料夾 | `hf download --local-dir` 下載到固定資料夾，從本機路徑載入 |
| Whisper 下載時連 fp32 檔也抓了（多 5.75 GB） | 只留 `model.safetensors`（fp16） |

### 模型的行為

| 坑 | 解法 |
|---|---|
| Qwen 長音檔顯存不足（自動切成 3 分鐘一段，一次處理 8 段） | `max_inference_batch_size=2`，峰值 8.4 GB |
| Qwen 的對齊模型會吃掉標點、把英文字黏在一起（resilience OK → resilienceOK） | 以轉出來的文字為準，兩邊只留字母數字用 `SequenceMatcher` 比對，讓原文每個字拿到時間 |
| FireRed 一個逗號一句，有的只有「啊。」，有的 83 字 | 太短的合併、太長的依字數比例切時間 |
| Whisper 用 transformers 的 `chunk_length_s` 轉長音檔：冒出「请不吝点赞 订阅 转发 打赏支持明镜与点点栏目」（訓練資料裡的 YouTube 片尾）、重複、一段標成 5 分鐘、把英文翻成中文 | 先用 FireRed 的人聲段落切成 25 秒以內，一段一段轉，`condition_on_prev_tokens=False` |
| Whisper 會自動省略語助詞 | 中文評分分「全部」和「不算語助詞」兩種 |

### 切字幕行（會讓錯誤率變高，雖然字一樣）

- 強制斷行時切在英文單字中間（compute / r）、撇號前（you / 'd）
- 小數點和千分位被當成句尾（2. / 5、300, / 000）
- 句點被擠到下一行開頭

`srt_common.group_chars` 改寫成先判斷「兩個字之間能不能斷」：單字和數字內部不行、標點永遠跟著前面、句尾標點要看到下一個字元才決定。改完之後發現**舊規則一直在冤枉 Parakeet**：3.50% → 3.35%。

### 計分

- `compare_wer.py` 原本把「整行只有數字」的字幕當成字幕編號丟掉（字幕切短後會有一行只有「18」），改成照字幕區塊解析
- 合併版的一個時間窗如果跨過評分範圍的邊界，會被整段算進或排除；`fuse.py --force-cuts` 強制在邊界切開

### 其他

- `make-subs.ps1` 不能用 `$ErrorActionPreference = 'Stop'`：PowerShell 5.1 會把 Python 寫到 stderr 的一般訊息當成錯誤而中止
- `make-subs.ps1` 參數要關掉自動位置綁定，否則檔案路徑會被當成 `-Engine` 的值
- YouTube 字幕下載太頻繁會被擋（HTTP 429），音軌不受影響

---

## 七、微調（2026-12-01，兩輪）

> 先看「第二輪」：第一輪張忠謀和 Apple 的數字是用 180 秒切段量的，微調模型在長段會整段漏掉，那兩欄不公平。

目標：讓模型更會聽台灣口音、中英夾雜的演講。做法：Qwen3-ASR-1.7B＋LoRA，用 NTUML2021 訓練。

### 結果一句話

**同一門課的測試集錯誤率減半（8.35% → 4.29%），但換成張忠謀那場反而變差（15.4% → 22.9%），英文不受影響（4.54% → 4.40%）。** 主要學到的是這份資料的「寫法」，不只是「聽力」。

| 測試 | 原版 Qwen | 練 1 輪 | 練 2 輪 |
|---|---|---|---|
| NTUML test（同課程、沒看過的週次，抽 400 段 2.07 小時） | 8.35% | 4.58% | **4.29%** |
| 同上，不算語助詞 | 7.32% | 4.32% | 4.09% |
| 張忠謀 30:00–33:59（不同講者，我們自己的標準答案） | **15.43%** | — | 22.85% |
| 同上，不算語助詞 | **14.37%** | — | 18.75% |
| Apple 發表會英文（WER，人工字幕） | 4.54% | — | 4.40% |

### 錯誤拆開看（NTUML test，原版 → 練 2 輪）

- **學到寫法（大宗）**：多出來的語助詞「啊、呃、呢、哦」約 350 → 60 個（這份逐字稿大多不寫語助詞）；「它→他」81 → 26；數字寫阿拉伯數字；數學變數寫成 `st`、`a1`；台灣用字「蒐集」
- **真的聽得更準**：train 被聽成「勸」、network 聽成「nevo」、autoencoder 只寫 encoder、classifier 寫成 classify，這些幾乎消失
- **副作用**：漏字 180 → 384，「那、好、個、就」也被省掉

張忠謀那場變差的原因（逐句對照 30:00–31:30）：
- 標準答案是**逐字稿**（保留「啊」「我我」「只只」這種重複），微調後的模型學會把它們省掉 → 漏字 25 → 65
- 「integrated circuit」原版聽成 integration（接近），微調後變成「industrial engineer」——課堂裡常出現的詞把它拉走了
- 也有變好的：「electrical engineer」原版聽成「有人說過engineer」，微調後是「electric engineer」
- 英文全變小寫（ti、rl），因為訓練資料就是小寫

**學到的事**：微調會連「標註的寫法」一起學走。同一份資料切出來的測試集一定會大幅進步，不能拿來當「模型變好了」的證據。一定要有一份**不同來源、不同寫法**的測試。

### 第二輪：只改音訊編碼器＋找出「整段漏掉」的原因

想法：口音是「聽」的問題，寫法是「寫」的問題。只在音訊編碼器加 LoRA（可訓練 708 萬、0.35%），文字解碼器不動，也許能學到口音又不學寫法。9.6 分鐘、峰值 7.9 GB。

結果一開始更差，查下去發現**兩個微調模型在長音檔上都會整段沒輸出**：張忠謀那場出現 166 秒、179 秒的空白（`gaps.py` 找出來的）。原因是訓練資料每段只有 20 秒，但 `qwen_srt.py` 要時間戳時 qwen-asr 把長音檔切成 **180 秒**一段丟進去，模型沒看過這麼長的輸入就提早結束。

所以加了 `--chunk=20`（改模組常數 `MAX_FORCE_ALIGN_INPUT_SECONDS`），三個模型都用 20 秒切段重比：

| 模型 | NTUML test | 張忠謀（全部／寫法無關） | Apple 英文 |
|---|---|---|---|
| 原版，180 秒段（之前的做法） | 8.34% | 15.43%／13.68% | 4.54% |
| **原版，20 秒段** | — | **11.72%／11.16%** | 3.50% |
| 全模型 LoRA，20 秒段 | 4.29% | 19.53%／13.89% | 3.48% |
| 只改音訊編碼器，20 秒段 | 5.97% | 22.27%／18.74% | **3.17%** |

（NTUML test 本身就是約 20 秒一段，不受切段影響。「寫法無關」＝去語助詞、連續重複字只算一次、他它她同字，見 `compare_cer.py` 和 `eval_ntuml.py`。）

**學到的事：**
1. **最大的進步不是微調，是把切段改成 20 秒。** 原版 Qwen 不用任何訓練，張忠謀那場就從 15.4% 降到 11.7%，變成單一模型最好
2. **用 NTUML 微調對張忠謀那場沒有幫助。** 公平比較下全模型 LoRA 13.89%、原版 11.16%（寫法無關）。逐句看，微調模型會把口吃、重講、語助詞清掉（「我我剛剛開我在TI」→「我剛剛我在ti」），這是 NTUML 逐字稿的風格，對字幕來說可能反而好讀，但標準答案是一字不漏的逐字稿
3. **只改音訊編碼器沒有避開寫法問題，反而更差。** 編碼器也能學會「不把語助詞的聲音交給解碼器」；而且少了解碼器的配合，替換錯誤變多。英文倒是最好（3.17%），可能是聽力對 Apple 的清楚錄音有幫助，樣本大但只有一場，先記下
4. **微調前要先確認推論時的輸入長度跟訓練時一樣**，否則模型的行為會在訓練沒涵蓋的地方崩掉

### 怎麼做的

檔案在 `D:\LocalAI\asr\finetune\`，資料在 `D:\LocalAI\asr\data\`。

| 步驟 | 腳本 | 說明 |
|---|---|---|
| 1. 下載 | `hf download ky552/ML2021_ASR_ST --repo-type dataset` | 8.2 GB parquet，24 個分片 |
| 2. 接長段 | `prepare_ntuml.py <split>` | 原始片段中位數只有 2 秒，同一堂課編號連續的接成最長 20 秒（中間塞 0.15 秒靜音），平均 18.6 秒 |
| 3. 補標點 | `add_punc.py <split>`（firered 環境） | 原始文字沒有標點、字之間有空格。用 FireRedPunc 補，不然模型會學到「不加標點」 |
| 4. 訓練 | `train_lora.py` | LoRA r=16、alpha 32，掛在音訊編碼器和文字解碼器的所有線性層（可訓練 2,450 萬，1.19%）；batch 4 × 累積 8、學習率 1e-4、cosine、2 輪 = 138 步；開 gradient checkpointing。**峰值 8.1 GB、11.5 分鐘** |
| 5. 評分 | `eval_ntuml.py`、`error_types.py` | 每堂課平均抽樣；MER 規則和 `compare_cer.py` 相同 |
| 6. 實際使用 | `qwen_srt.py ... --lora=<資料夾>` | 載入原模型後把 LoRA 合併進去 |

實際時數（用 `prepare_ntuml.py` 量的）：train 11.40 小時（2,207 段）、dev 1.95 小時（379 段）、test 9.47 小時（1,830 段）。之前用檔案大小估的 55／35 小時是錯的（parquet 裡不是 16-bit PCM）。

### 官方微調腳本的坑（2026-12 主分支都還在）

| 問題 | 症狀 | 解法 |
|---|---|---|
| processor 實際上在**左邊**補 padding，`tokenizer.padding_side` 卻說 right；官方用 `labels[i, :prefix_len]` 遮前綴（上游 #70、#216） | batch > 1 時，比較短的句子會把 `<\|audio_pad\|>` 等前綴當答案練。起始 loss 9.5（正常應 < 1） | 從每行第一個非 padding 位置開始算：`start = mask[i].nonzero()[0]`，遮 `start : start+prefix_len` |
| forward 有 `**kwargs`，Trainer 以為模型會自己依 token 數平均，就不除 grad_acc（#216） | loss 和梯度放大 grad_acc 倍，訓練記錄的數字不能比 | `model.accepts_loss_kwargs = False` |
| 推論時長短不一的音訊放同一批，短的可能壞掉（#207） | 輸出只剩「!」之類 | NTUML 片段長度相近，實測 batch 16 和 batch 1 一樣（10.54% vs 10.55%），所以沒影響；長短差很多時要注意 |
| 官方是全參數微調 | 16 GB 放不下 | 改 LoRA |
| `enable_input_require_grads()` 報 NotImplementedError | 這個模型沒實作 `get_input_embeddings` | gradient checkpointing 用 `use_reentrant=False` 就不需要這行 |

### 下一步可以試

- ~~先把 20 秒切段用起來~~（12-01 已改預設、合併已重跑：中文 9.4%、英文 2.44%）；中文預設引擎要不要換成 Qwen，等多做幾段標準答案再決定
- 微調資料改成長短混合（20 秒到 3 分鐘），推論時就不用受限於短段
- ~~只改音訊編碼器~~（第二輪做了，沒有比較好）
- **混資料**：NTUML 加上沒有寫法偏差的資料（例如原版 Qwen／三模型合併結果當偽標籤的其他講者演講），避免只學一位講者。相關研究：arXiv 2506.11130（合成語音＋偽標籤改善台灣華語中英夾雜的 Whisper）
- **評分去掉寫法差異**：兩邊都去掉語助詞和重複字再比，才看得出純聽力的差別
- Common Voice 台灣華語（要註冊 Mozilla Data Collective，CC0，約 80 小時已驗證，念稿）

## 八、之後可以做

- 把三模型合併包進 make-subs（例如 `-Fuse`）
- 校對和合併加手寫術語表（`--terms=`），或在 `-Context` 寫更多會出現的名字
- 合併之後再校對一次
- 標準答案的 ★ 行重聽確認，並多做幾段（樣本越大結論越可信）
- 講者分離（誰說了哪句），WhisperX 之類的工具有
- 英文試 Canary-Qwen-2.5B（要 NeMo）
