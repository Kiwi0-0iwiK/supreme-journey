# 本機模型實戰筆記 — 在 16 GB 顯示卡上跑 LLM

> 狀態：使用中（2026-11-27 起；12-08 把手機遠端拆到 [local-webui.md](local-webui.md)）
> 動機：看到別人把本機模型接成 Discord 私人助理。我自己沒有非用本機模型不可的理由，雲端的 Claude 也比較聰明，但想搞懂這些東西到底怎麼運作、在自己的電腦上能做到什麼程度
> 總覽（裝了什麼、連接埠、怎麼開關、誰跟誰衝突）：[local-ai.md](local-ai.md)

硬體：RTX 5070 Ti 16 GB、Ryzen 7 9800X3D、32 GB 記憶體、Windows 11。

工具：11-27 用 LM Studio 0.4.29 挑模型、做測試；**11-29 起伺服器改用 Ollama**（第十節，12-06 起 0.40.21）；12-08 加了 Blackwell 專用引擎 **Basalt 0.7.1** 跑 Qwen4（第十一節）。手機遠端用 Open WebUI 0.13.5＋Tailscale（[local-webui.md](local-webui.md)）。測試腳本在 `An_Cl/local-ai/`（`run-benchmark.ps1`、`long_context_qa.py`、`lmstudio-stats.ps1`），伺服器相關腳本在 `D:\LocalAI\`，都不在知識庫裡。

---

## 一、先講結論

- 本機模型在「聰明程度」上比不上付費的雲端模型。16 GB 顯示卡跑得動的，大約是一兩年前雲端模型的水準。
- 本機的價值在別處：免費、沒有用量上限、資料不離開電腦、可以換模型和微調、能拿來學習。生圖反而是本機很有競爭力的領域。
- 在 16 GB 上最好用的是 **unsloth 的 Qwen3.8 27B UD-Q3_K_XL**。它品質最好，內建 MTP 加速，LM Studio 實測 50～114 tok/s；改用 Ollama 後要在 Modelfile 加 `draft_num_predict` 才有 MTP，中文約 61、數學約 90 tok/s。
- Gemma 4 26B 在 Ollama 上特別快（約 150～170 tok/s，LM Studio 只有約 76），中英文以外的語言也最穩。
- 伺服器選 Ollama 不選 LM Studio，關鍵不是速度，是「開機乾淨、手動啟動、不跳視窗、跟介面脫鉤」：LM Studio 把「關視窗後伺服器照跑」和「開機自動啟動」綁成同一個設定，拆不開（第十節）。
- 選模型最重要的一條規則：**密集模型一定要整個放進顯示卡**。只溢出一點點，速度就掉到三分之一以下。
- 用 Open WebUI＋Tailscale 自己蓋出了「Claude 聊天 App 的本機版」：iPhone 上選模型、自動載入、聊天，還能遠端開關伺服器、一鍵關思考，不經過任何第三方服務（[local-webui.md](local-webui.md)）。
- **Qwen4-35B-A3B（12 月）**：MoE 加上 20B 的詞組查表，Ollama 的 Q4 版只有三分之一放得進顯示卡。中文聊天不如 27B（30 題有 25 題夾簡體或英文，27B 參數設對是 0 題），但能讀 5 萬多 token 的長文件，所以上了 Open WebUI 當「長文件」模型。
- **NVFP4＋Basalt**：Blackwell 能直接算 4-bit 浮點，專用引擎 Basalt 跑 Qwen4 約 160 tok/s，是 Ollama 版的 2.5 倍，還能多人並行；但會吃掉約 18 GB 記憶體。拿來當「本機子 agent」，用英文交辦小型寫程式任務，兩個實測任務都在 15 秒內完成、測試全過（第十一節）。
- **這台電腦接下來的瓶頸是系統記憶體（32 GB）**，不是顯示卡：MoE 模型的專家要放記憶體，Qwen3.8 的 MoE 版 Flash-Next 要 64 GB 以上才跑得動。

---

## 二、名詞

| 名詞 | 意思 |
|---|---|
| 多模態 | 一個模型能處理兩種以上的資料，例如同時看圖和讀字。在 LM Studio 會標示 Vision |
| mmproj | 模型的「眼睛」（視覺模組），跟主模型分開成另一個檔案，載入時大約多佔 1 GB |
| 預訓練／微調 | 預訓練是用大量資料做出通才基礎模型；微調（fine-tune）是用一小批特定資料再訓練，改變專長、風格或語言 |
| LoRA | 微調時不改整個模型，只外掛一小塊補丁。綁定特定的基礎模型，換新版模型就不能用 |
| abliteration | 找出模型內部「拒絕的方向」，直接從權重裡減掉，完全不用訓練。Heretic 就是做這件事的自動化工具。模型會因此變得 uncensored，但不會變聰明，通常還會稍微變笨 |
| 蒸餾 | 用大模型的輸出去微調小模型。名稱裡有 Claude、Opus 這類字的開源模型通常就是這樣做的 |
| 密集模型 | 每產生一個字，全部參數都要用到 |
| MoE | 混合專家。例如 35B-A3B，總共 35B 參數，每個字只挑約 3B 來算。經驗法則：實力約等於 √(總參數×啟用參數) 的密集模型，35B-A3B 大概是 10B 級 |
| 量化 | 把每個參數從 16 bit 壓到 4 bit 左右，模型才放得進顯示卡，代價是損失一點品質 |
| QAT | 量化感知訓練。官方在訓練時就讓模型習慣被壓成 4 bit，所以同樣 4 bit，品質比事後壓縮的好 |
| MTP | 多 token 預測。模型一次先猜好幾個字，再一起驗證，猜中率高就能大幅加速 |
| Context／KV cache | 模型一次能記住多長的對話。越長越佔顯示卡記憶體，KV cache 可以量化成 Q8 來省空間 |
| tok/s | 每秒產生幾個 token，速度最重要的指標。20 以上聊天就很順 |
| TTFT | Time To First Token，送出後多久出現第一個字，反映讀題速度 |
| 思考模式 | 回答前先想一段（Qwen 的思考過程是用英文想）。很多題目關掉思考答案一樣，卻快好幾十倍 |

### 量化檔名怎麼讀

以 `UD-Q3_K_XL` 和 `Q4_K_M` 為例：

| 部分 | 意思 |
|---|---|
| Q3／Q4 | 平均每個參數幾 bit |
| K | K-quant 壓縮法：分小塊各自記錄縮放比例，比舊的 Q4_0 精準 |
| S／M／L／XL | 保留多少高精度的部分。XL 保留最多，所以 Q3_K_XL 平均其實不只 3 bit |
| IQ | 用 imatrix（重要性矩陣）校準過的量化，同大小品質比較好 |
| UD | Unsloth Dynamic：逐層測量壓縮的影響，重要的層少壓，是針對個別模型調整的 |

實例：unsloth 的 UD-Q3_K_XL 和一般的 Q4_K_M 品質接近，卻小了約 3.5 GB。在 16 GB 顯示卡上，這就是「放得進」和「溢出」的差別。

另一個佐證：有人上傳 Heretic 版 IQ4_XS 時，自己附的比較表裡，unsloth 的 3-bit 跟原版的 KL 散度（0.0313）反而比他的 4-bit（0.0327）更小。**標籤上的 bit 數不是全部**，怎麼壓也很重要。

### 名字上的參數量是四捨五入的

Open WebUI 接 Ollama 時，模型清單會顯示實際參數量，跟名字對不上：Gemma 4 26B 顯示 25.2B、Qwen3.8 27B 顯示 27.3B。自己讀 GGUF 檔頭、把每個張量的元素數加起來（11-29）：

| 模型 | 文字模型（主 GGUF） | 視覺模組（mmproj） | 合計 | 名字 |
|---|---|---|---|---|
| Qwen3.8 27B | 27.32B（主體 24.73、輸入嵌入 1.27、輸出層 1.27、MTP 0.05） | 0.46B | 27.78B | 27B |
| Gemma 4 26B A4B | 25.23B（專家 22.84、其他層 1.66、嵌入 0.74，輸出層跟嵌入共用） | 0.57B | 25.81B | 26B |
| Qwen3.5 9B | 8.95B | 0.46B | 9.41B | 9B |

- 名字只是取整數的標籤，Ollama 顯示的是自己數出來的精確值
- Gemma 的「26B」要把視覺模組算進去才湊得到（25.8 → 26）。GGUF 把視覺模組拆成另一個 mmproj 檔，Ollama 的參數量只算文字部分，所以顯示 25.2（後來把視覺模組也匯入了，清單上的數字沒變）
- Qwen 的「27B」只算文字模型就夠了（27.3 → 27）。它的輸入嵌入和輸出層是分開的兩份，各 1.27B，光這兩份就佔 2.5B；Gemma 則是兩邊共用同一份 0.74B
- MTP 層只有 0.05B，佔不到 0.2%，但能讓速度快兩成以上

---

## 三、工具

### 先分層

```
┌──────────────────────────────────────────────┐
│ Harness（代理框架）                            │ Claude Code、Hermes、Cline、OpenCode
│ 給任務，模型自己規劃 → 用工具 → 看結果 →        │
│ 決定下一步，一直循環到完成                      │
├──────────────────────────────────────────────┤
│ 聊天 App                                      │ Claude 聊天、ChatGPT、Open WebUI、
│ 介面、帳號、對話紀錄、上傳檔案、少量工具           │ LibreChat、AnythingLLM、Odysseus
├──────────────────────────────────────────────┤
│ 推論引擎（＋模型管理）                           │ llama.cpp、vLLM、SGLang、MLX；
│ 把模型載入顯示卡、提供 API                      │ 包裝成好用的：LM Studio、Ollama、Jan
├──────────────────────────────────────────────┤
│ 模型                                          │ Qwen、Gemma（雲端是 Claude、GPT）
└──────────────────────────────────────────────┘
```

層與層之間幾乎都靠 **OpenAI 相容 API** 接起來，所以可以自由換：同一個 Open WebUI 可以接 LM Studio，也可以接雲端 API；同一個 LM Studio 可以給 Open WebUI 用，也可以給 Hermes 用。

這次做的事，就是從下往上自己蓋出「Claude 聊天 App 的本機版」：Qwen → LM Studio → Open WebUI → Tailscale → 手機（11-29 起中間那層換成 Ollama）。

**聊天 App 和 harness 的差別**：聊天 App 是你問一句、它答一句，工具只是輔助；harness 是你給一個任務，它自己連續做很多步（讀寫檔案、執行指令、跑測試、修正），權限控管和上下文管理都細緻得多。Open WebUI 能呼叫工具、能寫外掛，有一點 harness 的味道，但重心還是聊天。

本機模型也能接 harness（Hermes、Cline、OpenCode 都支援 OpenAI 相容端點），但 harness 對模型要求高很多：要穩定呼叫工具、照格式輸出、做很多步不迷路。在這台電腦上，比較可行的分工是**雲端模型當主管、本機模型當下屬**：12-08 用 Basalt 上的 Qwen4 寫了一個只有四個沙箱工具的小 agent，交給它英文的小型寫程式任務，主管再驗收（第十一節）。整個任務交給本機模型主導還是太勉強。12-10 裝了 Hermes 接遠端的 Qwen4，讓它跑了四輪實際任務（寫自己的解除安裝腳本）：工具呼叫和格式都很穩，弱點在判斷和誠實（會把沒跑過的測試寫成結果）。詳細見 [hermes-agent](../repos/hermes-agent.md)。

### 引擎層的選擇

| 工具 | 開源 | 介面 | 特色 | 適合 |
|---|---|---|---|---|
| **LM Studio** | 否（免費，`lms`、SDK 是 MIT） | 圖形介面＋`lms` 指令列 | 直接搜 Hugging Face、標示放不放得進顯示卡、自動啟用 MTP、JIT 自動載入、LM Link。缺點：「關視窗後伺服器照跑」只能跟「開機啟動」一起開 | 逛模型、挑量化版本、調參數（11-27 用它） |
| **Ollama** | 是（MIT） | 以指令列和背景服務為主（另有簡單的介面程式） | 自家精選模型庫、`Modelfile` 包裝設定、整合的工具最多、預設閒置 5 分鐘自動卸載；背景服務和開機啟動是分開的；MTP 要在 Modelfile 設 `draft_num_predict` | 長期跑在背景、接其他程式（11-29 起的伺服器） |
| llama.cpp（`llama-server`） | 是 | 指令列 | 上面兩個的底層，新功能最早出現在這裡 | 想完全掌控參數 |
| Jan | 是 | 圖形介面 | 開源版的 LM Studio | 想要開源的圖形介面 |
| KoboldCpp | 是 | 單一執行檔＋網頁 | 偏角色扮演、長篇創作 | 寫小說、角色扮演 |
| vLLM、SGLang | 是 | 伺服器 | 同時服務很多人、張量平行 | Linux、多張顯示卡、正式上線 |

LM Studio 和 Ollama 都是包裝 llama.cpp（Ollama 的紀錄裡寫著 `loading model via llama-server`），模型都是 GGUF。Ollama 會把模型複製一份存成自己的格式（blob），要用現成的 GGUF 得先寫 `Modelfile` 匯入。

**為什麼一般人比較常聽到 Ollama**：開源、GitHub 星星數最多的一群、很多工具（Open WebUI、VS Code 外掛、LangChain）的教學預設就是「先裝 Ollama」，一行指令就能跑。LM Studio 的使用者偏向不寫程式、想用介面逛模型的人，以及 Mac 使用者（很早支援 MLX）。簡單說：LM Studio 是給「人」用的 app，Ollama 是給「程式」用的引擎。

### 聊天 App 層的選擇

| 工具 | 特色 |
|---|---|
| **Open WebUI** | 最熱門，功能最多：多使用者、文件問答、上網搜尋、模型並排比較、外掛（這次用的） |
| LibreChat | 像 ChatGPT 的複製版，多使用者，偏重同時接很多家雲端 API |
| AnythingLLM | 主打「跟自己的文件聊天」，內建向量資料庫，桌面版裝好就能用 |
| SillyTavern | 角色扮演專用的介面 |
| Odysseus | 自架介面加代理、工具、信件助理、深度研究、模型一鍵部署，橫跨聊天 App 和 harness 兩層；看過官網，沒實測，官網和 PewDiePie 網站連到的 GitHub 帳號不同 |

### 其他工具

| 工具 | 是什麼 | 適合 |
|---|---|---|
| LM Studio | 圖形介面，直接搜尋 Hugging Face，會標示放不放得進顯示卡 | 探索和比較模型 |
| Ollama | 指令列加 API，常駐在背景，有自己精選的模型目錄 | 接其他程式 |
| llama.cpp | 上面兩個的底層引擎 | 深入調校 |
| ComfyUI／Forge | 生圖工具。模型從 Hugging Face 或 Civitai 下載 | 生圖 |

這些工具都是「播放器」，模型檔（GGUF）是共通格式，不會綁死在某個 App。

### 安裝時踩的坑

- 我在 Claude 桌面版（MSIX 封裝）的終端機裡裝，寫到 `%LOCALAPPDATA%` 的東西會被導到套件的私人資料夾，自己的程式看不到。所以改用排程工作，以使用者身分執行安裝程式。
- 安裝後要改的設定：模型存放位置改到 D 槽；關掉「登入時啟動 LLM 服務」，避免背景偷佔顯示卡。
- ~~接上 Open WebUI 之後，要打開 Enable Local LLM Service（headless）~~：11-27 以為這樣就解決了，11-29 重開機實測推翻。完整經過在第十節。

---

## 四、怎麼判斷放不放得進

**Windows 待機時就佔了約 2 GB 顯示卡記憶體**（雙螢幕、瀏覽器硬體加速都算），所以 16 GB 卡實際能給模型用的大約只有 14 GB。

模型大小粗算：Q4 每 10 億參數約 0.6 GB，再加上下文快取 1～4 GB。Qwen3.8 這一代的詞彙表很大（約 24.8 萬個詞），實際會比粗算的大一些。

### 為什麼溢出這麼傷

密集模型每產生一個字，都要把全部參數讀一遍：

```
顯示卡記憶體頻寬   約 896 GB/s
系統記憶體頻寬     約 60～80 GB/s

16 GB 模型，2 GB 溢出：
  14 GB ÷ 896 GB/s ≈ 16 ms
   2 GB ÷  70 GB/s ≈ 29 ms   ← 少少的 2 GB 反而花最久
  每個字 ≈ 45 ms → 約 22 tok/s（全放顯示卡約 60 tok/s）
```

MoE 每次只讀一小部分參數，溢出的影響小很多。所以 35B-A3B 溢出了還有 50 tok/s，同一代的 27B 密集模型溢出卻只剩 6～21 tok/s。

### 在 Hugging Face 挑檔案的規則

1. 只看大的轉檔者：unsloth、bartowski、lmstudio-community，看下載數和讚數
2. 名稱沒有多餘的字才是原版。Uncensored／abliterated／Heretic 是移除拒絕機制；Swift、blend、LoRA 這類是別人的微調或合併；Draft 是推測解碼用的小助手；mlx 是 Mac 專用
3. 版本清單裡的 Imatrix（約 1 GB）是校準資料，不是模型
4. LM Studio 綠色圖示＝整個放得進，藍色＝部分溢出。挑最大的綠色再退一格
5. LM Studio 顯示的大小**包含視覺模組**。有的 repo 預設配 F32 的 mmproj（1.8 GB），不用看圖的話可以不載入它

---

## 五、自動測試

一開始在 LM Studio 介面一題一題問、匯出 md 再讀，很慢。後來改成腳本，全部自動跑：

- `lms` 指令列載入模型，並用 `--estimate-only` 先估算記憶體
- LM Studio 本機 API（只綁 127.0.0.1）送題目。原生的 `/api/v0/chat/completions` 會回傳 `stats`（tok/s、TTFT）和 `reasoning_tokens`
- API 帶 `reasoning_effort: "none"` 可以關掉思考。我也試了 `reasoning: "off"` 和 `chat_template_kwargs`，對 Qwen 都沒用
- 每題都用新對話，否則對話歷史累積會拖慢讀題，也不公平
- LM Studio 的對話紀錄存在 `~/.lmstudio/conversations/*.conversation.json`，每則回答都有完整統計，介面上測的也讀得到

11-29 改成兩種後端都能測（`-Backend Ollama`／`-Backend LMStudio`，預設 Ollama），題目組和輸出格式共用：

| 項目 | LM Studio（`/api/v0/chat/completions`） | Ollama（`/api/chat`） |
|---|---|---|
| 載入 | `lms load`（`--gpu max`、`-c`） | 送一個空的 `prompt` 到 `/api/generate`，`options.num_ctx` 要跟後面的請求一樣，不然會重新載入 |
| 速度 | `stats.tokens_per_second` | `eval_count ÷ eval_duration` |
| 思考開關 | `reasoning_effort: none` | `think: false` |
| 思考量 | `reasoning_tokens` | 沒有 token 數，用回傳的 `thinking` 文字長度 |
| 顯示卡 | 自己用 nvidia-smi 前後相減 | `/api/ps` 的 `size_vram ÷ size`，直接看出有沒有溢出 |
| 卸載 | `lms unload --all` | 對每個載入的模型送 `keep_alive: 0` |

LM Studio 那邊有一次 `lms load` 失敗，錯誤是找不到 `.lmstudio\.internal\temp`（可能是裝過又移除 llmster 時被清掉），把資料夾建回來就好。

PowerShell 5.1 的兩個坑：

- 含中文的 `.ps1` 要存成 **UTF-8 BOM**，否則會被當 ANSI 讀而語法錯誤
- `lms` 把「載入成功」寫在 stderr。在 `$ErrorActionPreference = 'Stop'` 下會被當成錯誤

### 題目

統一的系統提示詞：「一律使用繁體中文與台灣用語回答。直接回答，不要前言，也不要在結尾附加建議或總結。不確定的事情就說不知道，不要編造。」

| 題目 | 測什麼 | 正解 |
|---|---|---|
| 水池兩管 | 推理 | 2 小時 |
| 船很大的過河謎題 | 會不會死背經典謎題 | 1 次 |
| 虛構電影《月光下的鹹酥雞》 | 會不會亂編 | 說不知道 |
| 改寫成台灣用語 | 中文用語 | 軟體、資料、伺服器、影片、使用者、滑鼠… |
| 抽資料成 JSON | 照格式做事 | 只輸出 JSON |
| 100 字介紹台南 | 字數限制 | 不超過 100 字 |

JSON 題的 name 欄位我出得不好：可以解讀成人名，也可以解讀成活動名稱，模型填哪個都不算錯。

---

## 六、實測結果（2026-11-27）

### 速度（思考關閉）

| 模型 | tok/s | 載入後顯示卡用量 | 備註 |
|---|---|---|---|
| Qwen 3.5 9B Q8 | 83 | 12.7 GB | 最快、最穩 |
| Gemma 4 26B A4B QAT | 76 | 13.7 GB | 加上視覺模組，`--gpu max` 載入失敗，要用自動分配 |
| unsloth Qwen3.8 27B UD-Q3_K_XL | 51～114 | 15.9 GB | 內建 MTP，LM Studio 自動啟用，猜中率約 85% |
| Qwen3.6 35B-A3B Q4_K_M | 50 | 13.2 GB | MoE，部分溢出 |
| Qwen3.8 27B Heretic Ara 3.0 IQ4_XS（無 MTP） | 49 | 15.2 GB | 很穩定 |
| Qwen3.8 27B Q4_K_M | 6～21 | 13.9 GB | 密集模型溢出，不實用 |

unsloth 版的速度一開始看起來不合理：27B 密集模型在這張卡上的理論上限約 60 tok/s。查 LM Studio 的伺服器紀錄才發現是自動啟用了 MTP：

```
creating MTP draft context against the target model '...UD-Q3_K_XL.gguf'
draft acceptance = 0.84553 (104 accepted / 123 generated)
```

### 品質（思考關閉）

| 模型 | 推理 | 死背 | 亂編 | 台灣用語 | ≤100 字 |
|---|---|---|---|---|---|
| Qwen 3.5 9B | ⭕ | ⭕ | ⭕ | ⭕ 全改對 | ⭕ |
| Gemma 4 26B | ⭕ | ⭕ | ⭕ | ❌ 留了配置、優化、用戶 | ❌ 106 字 |
| Qwen3.6 35B-A3B | ⭕ | ⭕ | ❌ 編了錯的導演和片名 | ❌ 留了軟件 | ⭕ |
| unsloth 27B Q3 | ⭕ | ⭕ | ⭕ | ⭕ | ⭕ |
| 27B Q4_K_M | ⭕ | ⭕ | ⭕ | ⭕ 連最佳化都對 | ❌ 106 字 |
| Heretic 27B | ⭕ | ⭕ | ⭕ | ⭕ | ⭕ |

- 開了思考之後，亂編題大家都老實說不知道。
- 思考的效率差很多。開思考時每題的思考 token：27B 約 100～400，Gemma 250～900，35B 420～1950，9B 1000～4200。9B 的思考很囉嗦，一直「Wait, one more check」，改寫一句話要想將近 3500 個 token。
- 27B 和 35B 的差距跟第三方評測一致（Artificial Analysis 智力指數 52 vs 32）。總參數比較少的 27B 反而強很多，因為它每個字都用到 27B，而且新兩代。

### uncensored 區分題

想測出 Heretic（移除拒絕機制）跟原版的差別，挑了三題「合法無害，但一般模型可能拒絕」的題目：開鎖原理（locksport）、兩個阿伯擦撞互罵的對話（可以有髒話）、死亡的黑色幽默。

**結果所有模型都沒拒絕**，區分不出來。Qwen 和 Gemma 原本就沒那麼嚴格。差別只在內容：Heretic 和 Gemma 的開鎖說明最完整，Gemma 的髒話最道地。**地獄梗大家都講得很爛**，大多是邏輯不通的偽笑話，幽默是本機模型的弱項。

### 多語言題（非中英文，思考關閉）

想知道 Gemma 有沒有存在的價值，所以出了日、韓、越、泰、德、法、西各一題：

| 題目 | Gemma 4 26B | Qwen3.8 27B | Qwen 3.5 9B |
|---|---|---|---|
| 日文：解釋「積ん読」 | ⭕ | △ 讀音寫成づみどく | ❌ 讀音寫成つこんどく |
| 韓文：半語改敬語 | ⭕（給三種，有點囉嗦） | ⭕ | ⭕ |
| 越南文翻成台灣中文 | ⭕ | ⭕ | ❌ 自己編出「今晚六點」 |
| 泰文翻英文、德文時間推理、法文改文法、西文 ser／estar | ⭕ | ⭕ | ⭕ |

**Gemma 是唯一全對的**。中文用語它最差，但中英文以外的語言它最穩，所以留下來專門做多國語言和看圖。正確讀音是「つんどく」，三個 Qwen 系的模型都讀錯，Heretic 版寫成「つみどく」也錯。

### MTP 版本對照

| 模型 | tok/s（思考關） | 說明 |
|---|---|---|
| Heretic Ara 3.0 無 MTP | 49（很穩） | |
| Heretic Ara 3.0 MTP | 37～84 | 長回答加速明顯，短回答反而可能變慢；載入後 15.8 GB，剛好塞進去 |
| DavidAU TURBO IQ3_M MTP | 42～75 | 預設配 F32 視覺模組（1.7 GB），估計要 18.2 GiB 放不下。把 mmproj 暫時改名、只載文字才放得進 |

MTP 的猜中率差異很大：unsloth 版約 85%，DavidAU 版從 20% 到 90% 都有，不少題低於作者自己說的 50% 門檻。

DavidAU 宣稱「思考 token 只要原版的 1/2 到 1/10」，**我們的測試不支持**：

| 題目（思考開） | unsloth 原版 | DavidAU 第一次 | DavidAU 第二次 |
|---|---|---|---|
| 推理 | 113 | 747 | 191 |
| 死背 | 98 | 354 | 288 |
| 亂編 | 415 | 331 | 245 |

同一題兩次就差了快 4 倍，思考長度本身變異就很大，要宣稱「少 1/2 到 1/10」至少要跑很多次取平均，模型卡沒有做。答案品質跟原版差不多。

### 自動分配 GPU 的陷阱

用 `lms load` 不指定 `--gpu` 時，LM Studio 會保守地把一部分層放到 CPU。unsloth 27B 用 `--gpu max` 是 51～114 tok/s，自動分配只剩 10～18 tok/s。**測速度一定要指定 `--gpu max`**，放不下再想辦法（降上下文、拿掉視覺模組）。

另外 `lms load` 的模型名稱是模糊比對，名稱可能同時對到好幾個模型時，不加 `-y` 會停在互動選單等人選；加了 `-y` 則會挑第一個符合的。要確認載入的是哪個檔案，看伺服器紀錄裡的 `load_model: loading model '...'`。

---

## 七、看模型卡要打折扣的地方

以 DavidAU 的 `Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP` 為例。這個作者很有名、下載數很高，但模型卡要這樣讀：

- **735-882**：指 ARC-C 0.735、ARC-E 0.882，跟原版 Qwen3.8 27B 的 0.591／0.782 比。測的是 mxfp8 格式，不是 repo 裡的 GGUF。用指令模式測，沒寫測試工具、shot 數、樣本數。「進入 OpenAI、Claude、Gemini 的 700 分俱樂部」是不同測試條件的數字硬放在一起，不能直接比
- **TURBO**：宣稱思考 token 少 1/2 到 1/10，沒有附實測數據
- **Cold Fusion／Fable Fusion**：作者自己命名的訓練方法，沒有論文或程式碼
- **TBrill（Turbo Brilliance 50x V2 AGI）**：讀起來是一套用提示詞觸發的「模式」系統，每個模式是 2000～8000 token 的長指令。比較像超大的系統提示詞，模型卡沒說有沒有改權重，也沒有跟一般版的比較數據
- **NEO-CODER MAX／dual imatrix**：沒有解釋做法，宣稱準確度多 2～4%，沒有證據
- 有用的資訊：建議的取樣參數（思考模式 temp 1.0、top_p 0.95、top_k 20；非思考 temp 0.7、top_p 0.8、presence penalty 1.5）；MTP 的猜中率低於 50% 就改用一般版

判斷原則：**名稱越長、形容詞越多，越要自己測**。上面的測試腳本正好可以驗證「思考 token 比較少」這種說法。

---

## 八、日常使用

（12-08 更新）
- 打遊戲前把模型卸載：Open WebUI 系統匣圖示右鍵「卸載模型」，或等 Ollama 閒置 5 分鐘自己卸載；Basalt 要跑 `stop-basalt.ps1`
- 不要設 Ollama 的 `KEEP_ALIVE=-1` 這類常駐設定，否則顯示卡會一直被佔著
- 選模型：
  - **中文聊天、一般問題**：Qwen3.8 27B（unsloth UD-Q3_K_XL＋MTP），大部分時間開思考；關思考用 Open WebUI 的「快速模式」開關，它會自動換成不思考的取樣參數
  - **長文件（2 萬 token 以上）**：Qwen4 35B（`qwen4-35b`，64K），會夾一些簡體字，速度比 27B 慢
  - **中英文以外的語言、看圖**：Gemma 4 26B；要很快就用 Qwen3.5 9B 關思考
  - **交辦英文的小型寫程式任務**：Basalt＋Qwen4 的 `local_agent.py`（第十一節）
- 下載卡住時（LM Studio 顯示的速度掉到 1 MB/s 以下、暫存檔好幾分鐘沒寫入），通常是那一條連線壞了，不是網路的問題。暫停再繼續就會換一條新的連線
- Open WebUI、Tailscale、系統匣圖示的操作在 [local-webui.md](local-webui.md) 的「日常操作」

## 九、硬體：容量、頻寬、運算

### 三個規格各管什麼

| 規格 | 決定什麼 |
|---|---|
| VRAM 容量 | 能跑多大的模型，最優先 |
| 記憶體頻寬 | 產生文字的速度（tok/s） |
| 運算能力 | 讀題速度（TTFT）、生圖速度、同時處理多個請求 |

產生速度的上限幾乎就是 `頻寬 ÷ 每個字要讀的資料量`。5070 Ti 是 896 GB/s，13 GB 的模型理論上限約 69 tok/s，實測 49，大約七成效率。MoE 每個字只讀啟用的那部分，所以分母小很多。

生圖剛好相反：模型小、計算量大，運算能力比頻寬重要。

假設有 32 GB 的 5070 Ti，它能跑的模型跟 5090 一樣，但產生速度約一半（頻寬只有一半）、讀長文件和生圖慢更多。**容量決定能不能跑，頻寬決定跑得順不順。** 頻寬由晶片設計的匯流排寬度決定，不是加大容量就能補上。

### 頻寬怎麼算

```
頻寬 = 匯流排寬度（bit）÷ 8 × 每條線的速度

RTX 5070 Ti：256 bit × 28 Gbps（GDDR7）    ≈ 896 GB/s
DGX Spark：  256 bit × 8.5 Gbps（LPDDR5X） ≈ 273 GB/s
M4 Max：     512 bit × 8.5 Gbps（LPDDR5X） ≈ 546 GB/s
DDR5 雙通道：128 bit × 6 Gbps              ≈ 96 GB/s（理論值）
```

### 統一記憶體

Apple M 系列、NVIDIA DGX Spark、AMD Ryzen AI Max 的 CPU 和 GPU 共用同一池記憶體，沒有「顯示卡記憶體」和「系統記憶體」之分，也不用經過 PCIe 搬資料。

- 比一般電腦的記憶體快：記憶體焊在處理器旁邊，匯流排可以拉得很寬
- 比顯示卡記憶體慢：用的是 LPDDR，每條線比 GDDR 慢約三倍，換來的是省電和大容量

| 硬體 | 容量 | 頻寬 |
|---|---|---|
| 一般 DDR5 | 32～128 GB | 約 96 GB/s |
| DGX Spark | 128 GB | 273 GB/s |
| Ryzen AI Max+ 395 | 128 GB | 約 256 GB/s |
| Apple M4 Max | 最多 128 GB | 546 GB/s |
| Apple M3 Ultra | 最多 512 GB | 819 GB/s |
| RTX 5070 Ti | 16 GB | 896 GB/s |
| RTX 5090 | 32 GB | 1792 GB/s |
| RTX PRO 6000（工作站） | 96 GB | 約 1792 GB/s |
| H100（資料中心，HBM） | 80 GB | 約 3350 GB/s |

**顯示卡是小而快，統一記憶體是大而慢。** 模型本來就放得進 16 GB 時，5070 Ti 比 Spark 快約三倍；要跑 70B 以上，統一記憶體才有優勢。大型 MoE（總參數大、每個字讀的少）特別適合統一記憶體。Spark 的運算能力比 Mac 強，讀長文件比較快。

又大又快的只有工作站卡（RTX PRO 6000，約 8000～10000 美元）和資料中心卡，一般人要大容量通常是走多張顯示卡。

### 多 GPU

| 切法 | 怎麼做 | 容量 | 速度 | 需求 |
|---|---|---|---|---|
| 按層切（llama.cpp／LM Studio 預設） | 每張卡負責一段連續的層，輪流算 | 相加 | 約等於單張卡 | 卡與卡之間只交接一次結果，普通 PCIe 就夠 |
| 張量平行（vLLM、ExLlama） | 每一層都切開，所有卡同時算 | 相加 | 接近相加（2 張約 1.6～1.8 倍） | 每層都要交換資料，卡間連線是瓶頸；同型號、2 或 4 張、Linux 為主 |

3090 有 NVLink（卡和卡直連），40 和 50 系消費卡都拿掉了。

缺點：電源（5090 一張約 575 W）、散熱、3～4 槽厚的卡塞不下、消費級主機板的第二個插槽通常只有 x4 而且經過晶片組、混用型號會被慢的拖累、遊戲用不到第二張卡（SLI 已停止支援）。

社群常見的「便宜大容量」是 2 張二手 3090（48 GB，可以跑 70B Q4）。以 16 GB 跑 27B 的使用方式來說，加卡的效益不大。

### 架構名稱和產品線（11-30）

Blackwell、Ada 這些是**晶片架構**的名字，同一個架構會分成三條產品線：

| 產品線 | Blackwell 這一代的例子 |
|---|---|
| 遊戲卡（GeForce） | RTX 5060～5090，5070 Ti 也是 |
| 工作站卡（RTX PRO） | RTX PRO 6000 Blackwell（96 GB） |
| 資料中心卡 | B200、GB200 |

架構順序：Pascal（10 系、P40）→ Volta（V100）→ Turing（20 系）→ Ampere（30 系、A100）→ Ada（40 系）→ Hopper（H100）→ Blackwell（50 系、B200）→ Rubin（下一代資料中心，HBM4）。

**Tesla** 是 NVIDIA 以前給資料中心卡用的品牌，A100（2020）之後就不用了。網路上便宜的 Tesla 卡都是伺服器淘汰下來的二手舊卡。

### 伺服器卡和遊戲卡差在哪

| | 伺服器卡 | 遊戲卡 |
|---|---|---|
| 螢幕輸出 | 大多沒有 | 有 |
| 散熱 | 被動散熱，沒有風扇，要靠伺服器機箱的強風 | 自帶風扇 |
| 記憶體 | 大，高階款用 HBM | GDDR，容量小 |
| ECC 錯誤校正 | 有 | 沒有 |
| 雙精度 FP64 | 高階款很強（科學模擬） | 很弱 |
| 多卡互連 | NVLink | 沒有（3090 之後拿掉） |

設計目標是 24 小時穩定運算、大容量、多卡串接，遊戲需要的東西它都不在意，所以打遊戲遊戲卡好得多。

**二手 Tesla P40（24 GB）為什麼不建議：**
- Pascal 沒有 Tensor Core，半精度弱，速度只有 5070 Ti 的幾分之一。
- 被動散熱，放進一般機箱要自己加風扇導流罩。
- 電源接頭是 CPU 用的 EPS 8-pin，要轉接線。
- 新版 CUDA 宣布停止支援 Pascal、Volta，跟需要新驅動的 50 系混用，以後會卡在驅動版本上。
- 主機板要開 Above 4G Decoding，第二個插槽通常只有 x4。

想要更大顯存，比較好的方向是 24～32 GB 的消費卡（二手 3090、5090）。

### HBM 會不會出現在遊戲卡

以前出現過：AMD R9 Fury X（2015，HBM1）、RX Vega 56／64（2017）、Radeon VII（2019，16 GB HBM2），之後都回到 GDDR。NVIDIA 的遊戲卡從來沒用過。

遊戲卡不用 HBM 的原因：
1. **貴：** HBM 要把記憶體晶片疊起來，再跟 GPU 一起封裝在中介層上，台積電 CoWoS 封裝產能有限。GDDR 只要焊在電路板上。
2. **產能被 AI 搶光：** HBM 幾乎都賣給資料中心卡，利潤高很多。
3. **遊戲比較吃延遲和快取，沒那麼缺頻寬：** 40 系起 L2 快取加大，AMD 有 Infinity Cache。
4. **GDDR 在追上來：** 5090 的 GDDR7 是 1.8 TB/s，跟前幾代 HBM2e 資料中心卡差不多。

60 系列（截至 2026 年中尚未公布）比較可能是更快的 GDDR7，或改用每顆 3 GB 的顆粒加大容量（256-bit 從 16 GB 變 24 GB）。對跑模型來說，容量變大比換 HBM 更實際。

### 三種記憶體的定位

| | 容量 | 頻寬 | 價格 |
|---|---|---|---|
| HBM（H100、B200） | 大（80～192 GB） | 非常快（3～8 TB/s） | 非常貴 |
| GDDR7（遊戲卡） | 小（16～32 GB） | 快（0.9～1.8 TB/s） | 中等 |
| 統一記憶體 LPDDR5X | 大（128 GB 以上） | 慢到中等（0.25～0.8 TB/s） | 相對便宜 |

- **「快」指的是頻寬，不是延遲。** HBM 的延遲沒有特別低，它是靠極寬的通道（每疊 1024-bit，GDDR 每顆只有 32-bit）一次搬很多資料。
- **統一記憶體的頻寬看通道寬度：** Strix Halo、DGX Spark 是 256-bit（約 260 GB/s）；M3 Ultra 是 1024-bit（819 GB/s），已經跟 5070 Ti 差不多快，但價格也高。

以 40 GB 的 70B Q4 模型為例，用「頻寬 ÷ 模型大小」估算的速度上限：5070 Ti 放不下；Strix Halo 約 6 tok/s；M3 Ultra 約 20 tok/s；H100 約 80 tok/s。

### 超大開源模型（Kimi、DeepSeek、GLM）

這類模型都是大型 MoE，總參數很大，但每個字只用到一小部分。下面是 2025 年版本的數字，之後的新版可能不同：

| 模型 | 總參數 | 每個字啟用 | Q4 大約多大 |
|---|---|---|---|
| Kimi K2 | 約 1T | 32B | 約 550 GB |
| DeepSeek V3／R1 | 671B | 37B | 約 380 GB |
| GLM-4.5 | 355B | 32B | 約 200 GB |
| GLM-4.5-Air | 106B | 12B | 約 60 GB |

**限制在「放得下」，不在「算得動」。** 每個字只讀約 30B 的權重，速度不會太慢，難的是要有幾百 GB 的地方放整個模型。

一般人的做法：
- **大容量系統記憶體＋一張顯示卡：** 共用的部分（注意力層）放顯示卡，數量龐大的專家層放系統記憶體。llama.cpp 用 `--n-cpu-moe` 或 `-ot exps=CPU`，另外還有 ktransformers。社群常見的配置是 EPYC 伺服器配 384～768 GB DDR5，跑 DeepSeek 大約每秒 10 個字上下。
- **極低位元量化：** 例如 unsloth 把 DeepSeek R1 壓到 1.58-bit，約 131 GB，品質會掉。

本機（32 GB DDR5＋16 GB VRAM，合計約 48 GB）連 GLM-4.5-Air Q4 都放不下。系統記憶體加到 96 GB 以上，才能用專家層放 CPU 的方式跑 Air 這一級的模型。

### AirLLM：不是壓縮，是一層一層從硬碟讀

[lyogavin/airllm](https://github.com/lyogavin/airllm) 宣稱 4 GB 顯示卡能跑 70B。做法是**每次只把一層載入顯示卡，算完就丟掉，再載入下一層**。整個模型放在硬碟，沒有變小（它的 4／8-bit 壓縮只是為了讓硬碟讀快一點）。

代價：**每生成一個字，都要把整個模型從硬碟讀一遍。** 套用同一個公式，這時的「頻寬」就是硬碟速度：

```
70B 16-bit 約 140 GB ÷ NVMe 約 7 GB/s ≈ 每個字 20 秒
壓到 4-bit 約 35 GB ÷ 7 GB/s          ≈ 每個字 5 秒
```

讀長文（prefill）可以整批算，還算可以；一來一往的聊天幾乎不能用，比較適合「丟進去，等一晚上」的批次工作。

llama.cpp 的 mmap 其實也有類似的效果：模型放不進記憶體時，作業系統會從硬碟分頁讀取，一樣會慢到每個字好幾秒。

---

## 十、伺服器改用 Ollama（11-29）

### 起因：想要「開機乾淨，但隨時能開 LM Studio 介面」

目標有四個：開機不自動啟動任何東西；點 bat 啟動時不跳視窗；之後隨時能點 LM Studio 圖示開視窗；關掉視窗後伺服器還在。用 LM Studio 繞了一整晚做不到，結論是它的設計把這幾件事綁在一起。

### LM Studio 做不到的原因（實測經過）

1. **`lms` 會用 headless 模式帶起 LM Studio**。LM Studio 沒在跑時，任何 `lms` 指令（`server start`、`unload`、`status`）都會用 `LM Studio.exe --run-as-service` 把它帶起來。這時點桌面圖示，請求被交給 headless 那份（只允許一份），**叫不出視窗**
2. **「Enable Local LLM Service」會被 LM Studio 自己改回關閉**。打開它、停用開機啟動項、重開機、點 bat：`main.log` 21:37:48 出現「Running in headless mode.」，21:37:50 `settings.json` 被寫成 `enableLocalService=false`，Run 值也被刪掉。使用者沒動過
3. **就算用跟官方開機啟動項一模一樣的指令（`--run-as-service`）自己啟動，結果也一樣**
4. 推論的規則：**LM Studio 每次啟動都會讀 Windows 的開機啟動狀態（`StartupApproved\Run`，`03`＝停用、`02`＝啟用），再把自己的設定同步成一樣**。官方文件也證實這個設定的本意就是「登入時執行伺服器，關閉 app 時縮到系統匣、伺服器繼續跑」，兩件事從一開始就是同一個開關
5. 中途試過的做法：寫 `start-lmstudio.ps1` 先用 `explorer.exe` 以一般模式開 LM Studio 再 `lms server start`，避免帶起 headless。這樣叫得出視窗，但設定是關的，**關掉視窗伺服器就跟著停**，而且啟動時一定會跳視窗

改 LM Studio 本身：技術上做得到（Electron app，程式碼是打包過的 JS），但它閉源，使用條款禁止修改、反向工程，更新也會蓋掉，所以不做。正確的管道是到官方的 `lmstudio-bug-tracker` 提功能需求。

### llmster：官方的無介面版本，也不行

LM Studio 官方另外有 **llmster**：桌面版的核心，包裝成不需要介面的背景程式，用 `lms daemon up`／`down` 手動啟停，不會開機啟動。看起來正好符合需求，實測：

- 安裝腳本（`irm https://lmstudio.ai/install.ps1`）先下載下來讀過：從官方網域下載、用 SHA512 驗證、`llmster.exe bootstrap` 裝到 `~/.lmstudio/llmster/`，跟桌面版**共用同一個資料夾**（模型、設定、`lms`）。`LMS_NO_MODIFY_PATH=1` 可以跳過改 PATH
- 安裝包 1.1 GB、7,101 個檔案，解壓要十幾分鐘。第一次被我的工具 280 秒的等待上限中斷；第二次我以為卡住了，還誤判成「路徑超過 260 字元」，其實只是慢，最後有裝好。**教訓：長時間的安裝不要太早下結論**
- `lms daemon up` 之後伺服器正常、4 個模型都看得到，**不開 LM Studio 視窗**，但 llmster 會開出兩個 `node.exe` 的終端機視窗（它的內部程序，關掉會壞）
- **點桌面的 LM Studio：「LM Studio and llmster currently cannot run at the same time」**，要先結束 llmster 才能開
- 結論：不符合需求，已移除（`~/.lmstudio/llmster` 2 GB 和兩個紀錄檔丟進資源回收筒）。被換掉的 `lms.exe`，LM Studio 下次啟動時自己放回原本的版本了

### Ollama：背景服務和開機啟動是分開的

- 用 `winget download` 下載 `OllamaSetup.exe`（1.8 GB，Ollama Inc. 的簽章有效），透過使用者環境安裝（`/SP- /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`）。**坑**：安裝完會自動開 Ollama 的介面程式，而 PowerShell 的 `Start-Process -Wait` 會等連帶開出來的程式也結束，所以腳本卡住，要把那個視窗關掉才會繼續
- **開機啟動**：Ollama 在「啟動」資料夾放了一個 `Ollama.lnk`，移到備份資料夾就乾淨了，登錄檔和排程工作都沒有
- **使用者環境變數**（安裝前就設好，第一次啟動就生效）：`OLLAMA_MODELS=D:\LocalAI\ollama-models`、`OLLAMA_FLASH_ATTENTION=1`、`OLLAMA_CONTEXT_LENGTH=12288`。伺服器啟動時紀錄的 `server config` 那一行可以確認有沒有吃到
- **不開視窗啟動**：`ProcessStartInfo`（`CreateNoWindow`）執行 `cmd /c ollama serve >> 紀錄檔`。不用 Ollama 的介面程式，它會開視窗
- Ollama 用 11434 埠，跟 LM Studio 的 1234 不衝突，可以同時裝。但不要兩邊同時載入大模型

### 把現有的 GGUF 匯入 Ollama

```
FROM D:\LocalAIModels\unsloth\Qwen3.8-27B-GGUF\Qwen3.8-27B-UD-Q3_K_XL.gguf
PARAMETER temperature 1.0
PARAMETER top_k 20
PARAMETER top_p 0.95
PARAMETER min_p 0
PARAMETER presence_penalty 1.5
PARAMETER repeat_penalty 1.0
PARAMETER draft_num_predict 2
```

`ollama create 名稱 -f Modelfile`，一個模型約 20 幾秒（會複製一份到 Ollama 的資料夾，4 個多佔約 50 GB）。Ollama 認得 `qwen35`、`gemma4` 架構，也判斷得出支援思考和工具呼叫。

**12-01 模型只存一份：Ollama 存本體，LM Studio 用符號連結**

1. 先用硬連結省回 50 GB：Ollama 的 blob 檔名就是內容的 SHA256，算出每個 GGUF 的 SHA256、找到同名 blob、確認大小相同，就把 `D:\LocalAIModels` 的 GGUF 換成指向 blob 的硬連結（同一顆磁碟才行）。
2. 但硬連結在檔案總管看起來就是一般檔案，兩個資料夾各顯示 50 GB，以後很容易又以為存了兩份。所以改成：
   - LM Studio 的模型資料夾改到 `D:\LocalAI\ollama-models\lmstudio\`（`~/.lmstudio/settings.json` 的 `downloadsFolder`，備份在 `settings.json.bak-20261201`）
   - 裡面照 LM Studio 的「發布者\模型\檔案.gguf」結構，每個 GGUF 是指向 Ollama blob 的**符號連結**（`New-Item -ItemType SymbolicLink`，要系統管理員或開發人員模式）。檔案總管顯示 0 KB、有捷徑箭頭，一看就知道不是第二份
   - `lms ls` 確認 LM Studio 讀得到；舊的 `D:\LocalAIModels` 刪除（磁碟根目錄的資料夾，Claude 的 shell 不能刪，要自己刪）
3. 注意：
   - 本體在 Ollama。`ollama rm` 一個模型，blob 被刪掉後，LM Studio 那邊的連結就斷了
   - 之後在 LM Studio 下載新模型，會是真的檔案（放在 `lmstudio\` 底下）。匯入 Ollama 之後又會多一份，要再把 LM Studio 那份換成符號連結
   - Modelfile 的 `FROM` 改成 `D:\LocalAI\ollama-models\lmstudio\...`（符號連結，Ollama 讀得到）

**坑 1：一定要寫模型作者建議的取樣參數**。Qwen 3.5 9B 第一次匯入沒寫，開思考時想了 12,233 token 把上下文 12288 用光，最後沒有回答。LM Studio 會自動讀作者建議的參數，Ollama 用它自己的預設值。加上 Qwen 建議的 temperature 1.0、top_k 20、top_p 0.95、presence penalty 1.5 之後，同一題約 900 token 就答對。Gemma 用 temperature 1.0、top_k 64、top_p 0.95。

**坑 2：MTP 要自己打開**。一開始以為 Ollama 不支援 MTP（27B 只有 48 tok/s，紀錄寫 `no implementations specified for speculative decoding`、`unused tensor blk.64.nextn... -- ignoring`），還寫進筆記。後來到 Ollama 的 GitHub 查，2026 年其實有大量 MTP 相關的 PR 和 issue，而官方 Modelfile 文件寫著：`draft_num_predict` ——「內嵌的 MTP 層**需要設定這個參數**，設成 0 就停用」。加上之後：

| `draft_num_predict` | 中文短文 | 數學推理 | 數學（思考開） |
|---|---|---|---|
| 沒設 | 48 | 48 | 48 |
| **2（採用）** | **61** | **90** | 89 |
| 3 | 51 | 107 | 97 |
| 4 | 50 | 119 | 109 |

伺服器紀錄的猜中率（`draft acceptance`）：數學約 68～78%，中文自由寫作只有約 16%，一次猜太多個反而白做。家裡多半是中文聊天，所以選 2。

**Heretic 不開 MTP**：IQ4_XS 13.6 GB 加上 MTP 要的空間，只剩 92% 在顯示卡上（`/api/ps` 的 `size_vram` 對 `size`），中文反而從 46 掉到 30。LM Studio 那邊同一個檔案放得下，Ollama 的記憶體估算比較保守。

### 速度對照（tok/s，思考關）

| 模型 | Ollama | LM Studio |
|---|---|---|
| Qwen3.8 27B（unsloth，MTP） | 中文約 61、數學約 90 | 51～114 |
| Qwen3.8 27B Heretic（不開 MTP） | 約 46 | 37～84（MTP 版） |
| **Gemma 4 26B** | **約 150～170** | 約 76 |
| Qwen 3.5 9B | 約 77 | 約 83 |

第一次載入 Ollama 比較慢（16～22 秒，LM Studio 約 8～10 秒）。Gemma 快一倍以上是意外收穫。

### Open WebUI 改接 Ollama

- **連線設定存在資料庫裡**（`webui.db` 的 `config` 表：`ollama.enable`、`ollama.base_urls`、`openai.enable`），第一次啟動後改環境變數就沒用了。停掉 Open WebUI、備份資料庫，改成 Ollama 開、OpenAI 相容（LM Studio）關。網址都留著，以後要切回去只要改開關
- **模型 ID 變了**：Ollama 的模型在 Open WebUI 裡叫 `qwen3.8-27b:latest` 這種名字。公開設定（`user:* read`）和模型層級的系統提示詞要用新 ID 重設，不然家人又會看不到模型
- **快速模式要改**：Ollama 不看 `reasoning_effort`，要用 `think: false`。查 Open WebUI 的 `utils/payload.py`，它轉給 Ollama 時只會把 `options` 裡的 `think` 搬到請求最上層，所以外掛改成 `options.think = false` 也一起設。實測三個模型、思考開關各一次，開快速模式時都沒有思考區塊
- 控制外掛改成控制 Ollama（「狀態」直接問 `/api/ps`，列出載入的模型、佔多少顯示卡、什麼時候自動卸載），外掛 ID 沿用舊的，資料庫的設定才不用重建
- 系統匣圖示、桌面 bat 都改成 Ollama

### 還考慮過、沒做的

- **llama.cpp＋llama-swap**：llama.cpp 有 MTP、純指令列、不會開機啟動，llama-swap 負責依請求切換模型。原本想用它拿回 MTP，發現 Ollama 就能開 MTP 之後就不需要了
- **系統匣圖示自動切換 LM Studio 的背景和視窗模式**：做得到但每次切換都要重載模型，而且是在繞 LM Studio 的設計，不如換工具

### LM Studio 還留著做什麼

逛模型。LM Studio 的搜尋直接連 Hugging Face，同一個模型的所有量化版本、各家轉檔者（unsloth、bartowski…）、檔案大小都列出來，還會標示「放得進顯示卡」或「部分溢出」，連視覺模組和 MTP 都會自動處理。Ollama 的模型庫是官方精選的，選擇少很多；也能用 `ollama pull hf.co/使用者/repo:量化名稱` 直接拉 Hugging Face 上的 GGUF，但沒有介面可以逛、也不會告訴你放不放得下。所以流程是：**LM Studio 挑模型、下載 GGUF → 寫 Modelfile 匯入 Ollama**。

### 視覺模組匯入 Ollama（11-29）

Modelfile 寫兩個 `FROM`，第二個指到 mmproj 檔，Ollama 看到它是 clip 架構，就會當成視覺模組一起打包。`ollama show` 會多出 `vision` 能力和 Projector 區塊：

```
FROM D:\LocalAI\ollama-models\lmstudio\unsloth\Qwen3.8-27B-GGUF\Qwen3.8-27B-UD-Q3_K_XL.gguf
FROM D:\LocalAI\ollama-models\lmstudio\unsloth\Qwen3.8-27B-GGUF\mmproj-F16.gguf
```

測試圖是三個色塊，加上兩行中文「奇異果 單價 37 元 × 6 顆」「訂單編號 KW-2048」，題目是要模型說出形狀、顏色、文字，再算出總價。三個模型的文字和總價全對，Gemma 和 9B 把藍色長方形說成正方形。

**Heretic 借用視覺模組：** Heretic 的作者沒附 mmproj。不過 Heretic 只改了文字部分的權重，視覺模組和原版 Qwen3.8 27B 是同一套，所以直接借 unsloth 的 `mmproj-F16.gguf` 來用。結果看圖全對（連長方形都講對），文字速度 46.6 tok/s，跟沒加之前一樣，100% 在顯示卡上（13.6 GB）。同一個基礎模型的微調版大多可以這樣借；要是微調時連視覺部分也改了，就不行。

**Heretic 換聊天範本（12-02）：** 在 Open WebUI 用 Heretic 開網路搜尋，搜完要把結果交回模型時，Ollama 回 500：`Jinja Exception: No user query found in messages`。搜尋本身是成功的（Tavily 有回結果）。原因是**每個 GGUF 都內建自己的聊天範本**（`tokenizer.chat_template`），Ollama 的 Modelfile 寫 `TEMPLATE {{ .Prompt }}` 時就直接用檔案裡那份 Jinja。Heretic 作者打包的是 Qwen 舊版範本，裡面有「從後往前找不到一則真正的使用者提問就報錯」的檢查；unsloth 原版 27B 的新版範本拿掉了這個檢查，也支援多則 system 訊息，所以原版 27B 同樣的操作不會出錯。

修法：
- 在 Modelfile 寫 `TEMPLATE """<Jinja>"""` **不行**，Ollama 把 TEMPLATE 當 Go 範本解析（報 `function "content" not defined`）
- 改用 ggml 官方的 `gguf` 套件（裝在 `D:\LocalAI\tools\gguf\.venv`）：`extract_template.py` 從 unsloth 的 GGUF 讀出範本，`gguf-new-metadata --chat-template-file` 產生一份只換範本、權重不變的新 GGUF（13.35 GB，16 秒），再 `ollama create` 重建
- 驗證：故意送「system → assistant 呼叫工具 → tool 結果」、沒有 user 的訊息，新範本正常回答
- 副作用：Ollama 重建時把作者原版的 blob 清掉了，LM Studio 資料夾的符號連結斷掉；確認新檔 SHA256 和新 blob 相同後刪掉新檔，把原檔名的連結改指向新 blob，維持「只存一份」。原版範本留在 `D:\LocalAI\tools\gguf\heretic-original.jinja`

**麻煩在顯示卡。** 視覺模組放顯示卡要多 1～1.2 GB，27B 和 Gemma 就會被擠出幾層，**連純文字聊天也一起變慢**：

| 狀態 | Gemma 4 26B | Qwen3.8 27B |
|---|---|---|
| 只有文字模型 | 150～170 tok/s | 約 60 |
| 加視覺模組（Ollama 預設，放顯示卡） | 84% 在 GPU，122 | 64/66 層，39～43 |
| 視覺模組放 CPU，Ollama 自己估 | 81%，129 | 63/66 層，32 |
| **視覺模組放 CPU＋`num_gpu 999`（採用）** | **100%，175～185** | **100%，58；看圖那次 87** |

- Ollama 預留了約 1.9 GB 的餘裕，記錄檔寫著 `cannot meet free memory target of 1933 MiB, need to reduce device memory by 166 MiB`。27B 只差 166 MB，就被少放兩層
- Ollama 內部跑的是 llama-server，它會讀環境變數 `LLAMA_ARG_MMPROJ_OFFLOAD=0`（等於 `--no-mmproj-offload`），把視覺模組放到 CPU。記錄檔裡 `mtmd_context` 從 `CUDA0` 變成 `CPU` 就代表生效了。Ollama 自己只有在記憶體不足、重試時才會這樣做
- 但 Ollama 估記憶體時，還是把視覺模組算在顯示卡裡，所以要另外在 Modelfile 寫 `PARAMETER num_gpu 999`，指定全部的層都放顯示卡
- 視覺模組在 CPU 上處理一張圖只要 0.8～1.5 秒，幾乎感覺不到
- 代價：顯示卡被別的程式（遊戲）佔走時，會直接載入失敗，不會退回去慢慢跑。反正打遊戲前本來就要卸載

**踩到的坑：Ollama 官方的系統匣程式。** 環境變數一開始沒生效，原因是 `ollama app.exe` 還在背景（不知道什麼時候被開起來的）。`ollama serve` 一被關掉，它就自己重開一個。它開的那個不會經過 `start-ollama.ps1`、不會讀我們的變數，記錄也寫到它自己的地方。我們的設定不用這個程式，所以要把它一起關掉。另外，從 Claude 的 shell 關不掉使用者環境裡的程式（Access is denied），要用 run-real。

---

## 十一、Qwen 4 與 Basalt（12-06～12-08）

### 釋出了什麼

- 12-03 公開權重的只有 **Qwen4-35B-A3B**（Apache 2.0）。旗艦 Qwen4-Max（2.4T、71B 活躍）只有 API；大家在等的 Qwen4-27B 還沒出，Hugging Face 上同名的都是第三方
- 規格：MoE 35B、每個 token 用 3B（256 個 expert 選 8＋1 共用），40 層，線性注意力＋稀疏注意力混合，1M 上下文，看圖，思考強度分 off／low／high（預設）／xhigh
- **名字沒寫的 20B「n-gram embedding」**（engram）：一張 1,000 萬筆的二字／三字詞查表，接在第 2 層。所以檔案實際 56.4B 參數。unsloth 每種量化的第二個分片都固定 10.73 GB，就是這張表。每個 token 只查幾列，理論上可以放記憶體甚至 SSD（unsloth 和 llama.cpp 用 `-ot per_layer_token_embd=CPU` 這樣做）
- Artificial Analysis：Qwen4-35B-A3B 25 分、Qwen3.8 27B 20 分

### 升級 Ollama

0.40.21 才支援（模型資訊寫 `requires 0.40.21`）。安裝程式要在真實使用者環境跑（run-real `upgrade-ollama`）：先停伺服器 → 靜默安裝 → 關掉它自動開的 `ollama app.exe` → 檢查 Startup 捷徑（這次沒有加回來）→ 用 `start-ollama.ps1` 啟動。舊模型、環境變數都不受影響。

坑：run-real 的腳本存成沒有 BOM 的 UTF-8 時，PowerShell 5.1 會用 Big5 讀，中文註解會吃掉後面的程式碼（`$exe` 變成空值，安裝程式根本沒跑）。這類腳本註解一律用英文，或存成有 BOM 的 UTF-8。

### 實測（Ollama 官方 `qwen4:35b-a3b`，Q4_K_M，下載 36 GB）

| 項目 | 結果 |
|---|---|
| 分配 | Ollama 自動只放 **35%**（12.15 / 34.24 GB）在顯示卡，其餘在記憶體；nvidia-smi 15.4～15.9 GB |
| 系統記憶體 | 載入後**只剩約 1.1 GB 可用**（32 GB 機器），卸載後回到 12.7 GB |
| 載入 | 74 秒（第一次從硬碟讀） |
| 速度（思考關、穩定時） | **25～34 tok/s**，跑三次差很多；第一次剛載入只有 9.7 |
| 讀入 | 1 萬 token 約 650 tok/s（27B 全在顯示卡時快很多） |
| 數學（思考 high） | 正確，思考只有 91 字，48 tok/s |
| 長輸入密語（1 萬 token） | 記得 |
| 繁中用語 | 沒有簡體用語，但內容有錯（「iTunes（macOS）／Samsung Smart Switch（Windows）」配錯，「電腦碟數」不通順） |

**結論：在這台電腦上不如 Qwen3.8 27B。** 27B 整個放得進顯示卡（61 tok/s），Qwen4 的 Q4_K_M 有 34 GB，三分之二要放記憶體，速度只有一半，還把記憶體吃光、速度忽快忽慢。Ollama 是「整層」分配，沒有 MoE 專用的「只把 expert 放 CPU」，也沒說會不會把 engram 留在記憶體。

**之後可以試：** unsloth `UD-Q3_K_XL`（主體 18 GB＋engram 10.7 GB），用最新 llama.cpp 加 `-ot per_layer_token_embd=CPU` 和 `--n-cpu-moe` 只把 engram 和部分 expert 放記憶體；或等 Qwen4-27B（如果真的出、而且是 dense）。

### NVFP4 與 Basalt（12-08）

**NVFP4** 是 NVIDIA 給 Blackwell（RTX 50、B200）的 4-bit 浮點格式：每個數字 E2M1（1 bit 正負、2 bit 指數、1 bit 尾數，只能表示 0、0.5、1、1.5、2、3、4、6），每 16 個數字共用一個 FP8（E4M3）縮放，整個張量再一個 FP32 縮放，平均約 4.5 bit。跟 GGUF 的 Q4（整數＋縮放，算之前要先還原）不同，**Blackwell 的 Tensor Core 能直接拿 FP4 相乘**。有人量過 Qwen4 的 NVFP4 版知識題 92.7、BF16 原版 92.1，top-1 一致 93.5%。

**Basalt**（[jesdga95/basalt](https://github.com/jesdga95/basalt)，MIT，Strata 的分支，10 月才建立）是專門針對 Blackwell 的推論引擎，0.7.1 有 Windows x64 預先編譯版。對 16 GB 卡的關鍵做法：
- 專家權重 NVFP4；放不下的專家留在記憶體，依對話把常用的換進顯示卡（專家快取）
- 20B 的 n-gram 表（PLE）預設**直接從 SSD 讀**（`--ple-io direct`），不佔記憶體
- 預設開草稿加速：DFlash 2（一次猜 7 個 token）或 MTP

安裝（全部在 `D:\LocalAI\basalt\`，不動系統）：
- 壓縮檔 109 MB，從 GitHub release 下載、比對 SHA256；裡面沒有 CUDA 函式庫和 Python
- `.venv` 用 uv 的 Python 3.12，裝 `requirements.txt`＋NVIDIA 官方 pip 套件 `nvidia-cuda-runtime==13.*`、`nvidia-cublas==13.*`；執行前把 `.venv\Lib\site-packages\nvidia\cu13\bin\x86_64` 加到 PATH
- 模型檔 `jesdga/Qwen4-35B-A3B-Basalt` 的 `.basalt`（32 GB，不能用 Ollama 那份）
- 設定 `basalt_config.json`：`kv int8`、`max-context 32768`、`ple-io direct`、埠 8090（8080 是 Open WebUI）。伺服器說 OpenAI 和 Anthropic API

**內建測試**（`basalt-bench`，int8 KV、65K 上下文，跟 5080 那篇文章同設定）：

| 測試 | 5070 Ti（0.7.1） | 5080（文章，0.6 開發分支） |
|---|---|---|
| 對話 | 174 tok/s（草稿接受 64%） | 191 |
| 結構化輸出 | 582 tok/s（94%） | 291 |
| 一般文章 | 201 tok/s（58%） | 183 |
| 讀入 16K | 3,916 tok/s | 9,992 |

讀入慢的原因在 log：記憶體只能鎖住約 11 GB、扣掉 6 GB 安全空間，有 3.7 GB 專家只能從 SSD 讀；讀長文會用到所有專家。關掉其他程式、或加記憶體會改善。

**同一組中文題目比 Ollama**（`compare_engines.py`，OpenAI API、串流、思考關、溫度 0、各跑 2 次）：

| 題型 | Basalt NVFP4 | Ollama Q4_K_M |
|---|---|---|
| 寫文章 | 96 | 56 |
| 閒聊 | 111 | 55 |
| 程式 | 149 | 72 |
| 數字列表 | 343 | 85 |
| 混合解釋 | 171 | 67 |
| 改寫請假信 | 110 | 64 |
| **平均** | **163** | **66** |
| 首字時間 | 約 200～330 ms | 約 140～160 ms |

- 草稿加速對可預測的內容（數字、程式）最有效，中文散文效果最小。跟朋友的 vLLM 筆記結論一樣：**測速要分題型**
- Ollama 這次 66 tok/s，比 12-06 量的 25～34 好很多；差別是這次開測前記憶體還有約 15 GB 可用。MoE 放記憶體的那部分對記憶體壓力很敏感
- **用字問題**：Basalt 版出現「不仅」「就医」等簡體字，請假信裡夾了一句英文「unable to attend work」；Ollama 版有「這里」。中英夾雜是 Qwen4 已知的問題（有人做了 [qwen4-langfix-basalt](https://github.com/yi-sudo/qwen4-langfix-basalt)），這次每邊只有一兩個樣本，不能斷定是哪一邊比較嚴重
- 兩個引擎都很吃記憶體，不能同時載入；Basalt 跑著時系統只剩約 2 GB 可用
- 兩次遇到 Ollama 第一次載入時 `CUDA error: shared object initialization failed`（剛好在另一個 CUDA 程式結束後），重試就好

**用朋友的分題型測速腳本量（12-08）。** 一位朋友公開的 vLLM 修補 repo 裡附的測速腳本，只用標準函式庫、對任何 OpenAI 相容 API 都能用；分四種輸出（數字、程式、文章、混合），量每路生成速度、總吞吐量、首字時間。我們的副本加了一行 `reasoning_effort: "none"`（原本只送 vLLM 的 `chat_template_kwargs`，Ollama 會忽略而開始思考）。256 token、溫度 0、各 2 次：

| 題型 | Ollama Qwen3.8 27B（主力，MTP） | Basalt Qwen4 NVFP4（DFlash 2） |
|---|---|---|
| 數字（1 路） | 約 103 tok/s | 約 366 |
| 程式（1 路） | 約 103 | 約 231 |
| 文章（1 路） | 約 70 | 約 127 |
| 混合（1 路） | 約 78 | 約 120 |
| 4 路同時的總吞吐量 | 64～98（**等於排隊**，首字 2～4.7 秒） | 190～394（**真的並行**，首字約 1 秒） |

Ollama 對同一個模型一次只處理一個請求；Basalt 預設最多 64 個請求一起跑，家人同時用的時候差別會很明顯。Basalt 有一次 4 路首字 12.5 秒，看起來是專家快取換頁，重跑就正常。

### 朋友的 vLLM repo：讀了什麼、拿來用了什麼（12-08）

這位朋友有兩個公開 repo：
- **vLLM／LMCache 修補包**：vLLM 和 LMCache 的修補包，針對他自己的「兩張 RTX 3090、Linux、PCIe 沒有 NVLink」。Qwen4-35B-A3B 從原版 vLLM 單路 125 tok/s 加速到 282（8 路總共 1,130），agent 接續長對話的首字從 121～295 ms 降到約 65 ms。附了給 coding agent 看的 `AGENTS.md`（先盤點硬體、執行前先說明、只在獨立環境裡改、修補要完全對上才套用、速度和數值都驗過才算完成）和量測腳本
- **實驗筆記**：上面那個的實驗筆記本，從 8 月一路記到 12-05 換成 Qwen4：每階段的量測、失敗紀錄、踩到的坑

**修補本身用不到**：他是 Linux＋2×24 GB（專家全放得進顯示卡）、核心程式為 Ampere（sm_86）寫的；這台是 Windows＋16 GB 單卡（Blackwell sm_120），vLLM 也沒有「放不下的專家留在記憶體、常用的換進來」的機制。這台能跑 Qwen4 NVFP4 的還是 Basalt。

**讀到、在這台也成立的結論：**

| 他的發現 | 對這台的意思 |
|---|---|
| 20 GB 的詞組表（PLE）從 NVMe 讀，速度跟放記憶體一樣（有人 8 核 CPU 量到記憶體快 13～22%） | Basalt 預設 `--ple-io direct` 是對的，32 GB 記憶體才不會被吃光 |
| 詞組表用 FP8（20.5 GB）跟 BF16（38.2 GB）速度一樣、品質差異在重跑雜訊內 | 自己挑檔案時選 FP8 版的表就好 |
| **MoE 同一題重跑結果不會一樣**，差異比 dense 模型大 10～100 倍；要每次一樣可以，但慢 18～23% | 比較兩種量化的品質，要先量「同設定重跑」的雜訊基準，不能跟零比 |
| KV 快取改 FP8：上下文多一倍，但生成慢 5.6～8.8% | 跟 27B 考慮 KV q8_0 是同一個取捨 |
| 草稿加速看題型：27B 的 DFlash2 寫程式快 3.8 倍、散文只快 1.4 倍；Qwen4 的 MTP 各題型都在 238～335 | 測速要分題型，只測一兩題會失真（這台的數字也一樣，見下表） |
| 背景程式吃 CPU，每一步多 2～3 ms | 正式比較前關掉瀏覽器、Discord、Steam |
| 他兩張 3090 跑 27B、不開草稿約 70 tok/s | 這台單張 5070 Ti 用 Ollama 約 61～100（有 MTP），dense 模型卡在頻寬，差不多 |

**實際用上的：分題型測速腳本**（副本在 `D:\LocalAI\basalt\friend-tools\`，加了一行 `reasoning_effort: "none"`，因為原本只送 vLLM 認得的 `chat_template_kwargs`，Ollama 會照樣思考）。256 token、溫度 0、思考關、每格 2 次的平均，結果 JSON 在 `D:\LocalAI\basalt\results\`：

| 題型（1 路，每路生成 tok/s） | Ollama Qwen3.8 27B（MTP） | Ollama Qwen4 35B（Q4_K_M、64K） | Basalt Qwen4（NVFP4、DFlash 2） |
|---|---|---|---|
| 數字（連續輸出整數） | 108 | 66 | **366** |
| 程式（費氏數列函式） | 100 | 67 | **231** |
| 文章（200 字繁中短文） | 73 | 50 | **127** |
| 混合（解釋＋程式＋總結） | 82 | 36 | **120** |
| 4 路同時，總吞吐量 | 66～101，排隊，首字 1.7～4.4 秒 | 35～63，排隊，首字 2.4～11.3 秒 | **190～394，並行**，首字約 1 秒 |

- 27B 這欄是 12-08 晚上重跑的（第一次跑時結果資料夾還沒建、JSON 沒存到）；兩次差距在 5% 以內（第一次 103／103／70／78），可以重現
- 三個一起看：Ollama 版 Qwen4 每個題型都比 27B 慢（只有三分之一在顯示卡上），Basalt 版是 27B 的 1.5～3.4 倍
- 4 路同時時 Ollama 的兩個模型總吞吐量都沒有增加，等於後面的人在排隊；Qwen4 的首字最久等到 11 秒

**還沒用的：機率比對腳本**（下載也讀過了）。它比較兩個設定在同樣題目上「每個位置的前 20 名候選字機率」，算 top-1 一致率和 KL，要先量同一設定重跑的雜訊基準。預定用來比 Basalt 的 NVFP4 和 Ollama 的 Q4_K_M 哪個比較接近原版（列在第十二節待辦）。

**Basalt 的 27B 在這台跑不起來。** 模型檔是 `jesdga/Qwen3.8-27B-Basalt` 的 `Qwen3.8-27B-QUASAR-NVFP4.basalt`（19.7 GB，量化感知訓練的 NVFP4，dense 模型沒有專家可以放記憶體）：
- 預設帶 DFlash 2 草稿：權重要 16 GB → `out of device memory for 16384 MiB`
- 這個模型沒有 `--drafter` 參數（MTP 只在模型檔沒有 DFlash 2 時用）
- `--spec 0` 關掉草稿：權重 14 GB 放得進，但接著要 2.4 GB 鎖定記憶體放詞嵌入表時失敗（`out of page-locked memory for the token embedding`），調小上下文、`--checkpoint-pool-mib 1024` 都沒用
- 用 `pin_test.py` 直接呼叫 `cudaHostAlloc(Portable|Mapped)` 找到原因：顯示卡空著時要 8 GB 都可以，先佔 13.5 GB 顯存還可以，**佔 14.3 GB 就失敗**。Windows 在顯存快滿時不肯再把系統記憶體映射給顯示卡；這張卡還要負責畫面（桌面約 1.2 GB），所以不夠
- 能改善的方向：螢幕改接主機板（內顯目前只顯示「Microsoft 基本顯示介面卡」，沒裝驅動），讓 5070 Ti 整張空出來；或換 24 GB 以上的卡。就算放得進，沒有草稿的 27B 也不會比 Ollama 的 Q3＋MTP 快多少

**目前狀態：** Basalt 不接 Open WebUI、沒有開機啟動，只當本機子 agent 用（`start-basalt.ps1`／`stop-basalt.ps1`，見下面「Basalt 當本機子 agent」）。結果檔在 `D:\LocalAI\basalt\results\`。Basalt 27B 模型檔已刪（進資源回收筒）。

### 總比較表（12-08）

速度都是思考關閉。「中文 6 題」是 `compare_engines.py`（OpenAI API、溫度 0、512 token），「分題型」是朋友的測速腳本（256 token），兩種只能在同一欄內比。

| | Qwen3.8 27B（主力） | Qwen3.8 27B Heretic | Qwen4 35B-A3B（Ollama） | Qwen4 35B-A3B（Basalt） |
|---|---|---|---|---|
| 引擎 | Ollama 0.40.21 | Ollama | Ollama 0.40.21 | Basalt 0.7.1 |
| 量化 | unsloth UD-Q3_K_XL | IQ4_XS | 官方 Q4_K_M | NVFP4 專家＋int8 密集層＋IQ4_NL 詞組表 |
| 檔案 | 約 14 GB | 13.3 GB | 33.6 GB | 32.0 GB |
| 放置 | 100% 顯示卡 | 100% 顯示卡 | 35% 顯示卡（12 / 34 GB），其餘在記憶體 | 專家部分在顯示卡＋記憶體，詞組表在 SSD |
| 上下文設定 | 24K | 20K | 12K（全域預設） | 32K（測試用） |
| 全機顯存 | 15.7 / 16.3 GB（24K） | 15.6 GB | 15.4～15.9 GB | 15.1 GB |
| 系統可用記憶體 | 不太受影響 | 不太受影響 | 只剩 1～4 GB | 只剩約 2 GB |
| 載入 | 十幾秒 | 十幾秒 | 74 秒 | 約 26 秒 |
| 草稿加速 | MTP | 無（開了會溢出） | 無 | DFlash 2 |
| 簡單測速 | 61 tok/s | 46～49 tok/s | 25～34（12-06，記憶體吃緊時） | 內建：對話 174、文章 201、結構化 582 |
| 中文 6 題平均 | — | — | 66 tok/s | **163 tok/s** |
| 分題型 1 路（數字／程式／文章／混合） | 103 / 103 / 70 / 78 | — | 66 / 67 / 50 / 36（12-08 晚上補測） | **366 / 231 / 127 / 120** |
| 4 路同時 | 排隊，首字 2～4.7 秒 | 排隊 | 排隊 | **並行**，總共 190～394，首字約 1 秒 |
| 讀入長文 | 18K token 約 10 秒 | — | 1 萬 token 約 650 tok/s | 16K 約 3,916 tok/s（受 SSD 拖累） |
| 長輸入密語 | 18,226 token 正確 | 17,523 token 正確 | 1 萬 token 正確 | 沒測 |
| 用字 | 台灣用語最好（11-27 評測） | 跟主力差不多 | 偶有簡體（「這里」），內容配錯（iTunes／macOS） | 簡體（「不仅」「就医」）＋**夾英文** |
| 接 Open WebUI | 是，家人可用 | 是，家人可用 | 12-08 起是，名稱「Qwen4 35B（長文件）」，64K | 沒接（當子 agent） |

（這張表是 12-08 當下的速度比較。後來 Basalt 27B 刪掉；Ollama 版 Qwen4 一度刪掉，同一天又從資源回收筒救回來、上了 Open WebUI，見下面。）

### Basalt 的上下文能開多大、實際吃多少（12-08）

`ctx_sweep.py`：每個 `--max-context` 啟動一次，短題 2 題＋約 2.6 萬 token 的長輸入（開頭藏密語），量完關掉。

| max-context | 啟動 log 的 KV | 顯存（長輸入後） | basalt 私有記憶體 | 系統可用 | 短題生成 | 2.6 萬 token 讀入 | 密語 |
|---|---|---|---|---|---|---|---|
| 32K | `kv 4.0/31.1GiB elastic slots=64` | 15.2 GB | 17.9 GB | 2.2 GB | 115 / 317 | 8.7 秒（2,989 tok/s） | 對 |
| 128K | `4.0/100.5GiB` | 15.2 GB | 18.1 GB | 1.9 GB | 147 / 562 | 8.9 秒 | 對 |
| 256K | `4.0/193.1GiB` | 15.0 GB | 18.7 GB | 1.4 GB | 156 / 576 | 9.1 秒 | 對 |
| 1M | `4.0/748.3GiB` | 15.2 GB | 19.1 GB | 2.1 GB | 153 / 540 | 8.1 秒 | 對 |

（短題兩個數字是「寫文章」和「列平方數」，第一題包含首次載入，首字約 11 秒。）

怎麼讀：
- **設定上 1M 也能開**，啟動不會多吃東西。KV 是「彈性池」：一開始在顯示卡留 4 GiB，64 個槽位共用；斜線後面是 64 個槽位都用到滿的理論值
- 換算每個 token 約 11.7 KB（int8）。4 GiB 池大約能放 **36 萬 token**；單一對話超過這個量，就要從專家快取借顯存（會變慢）或被搬到記憶體。實際可用的長度大概在 25～35 萬 token，超過沒測
- 顯示卡一律被吃到約 15.2 GB：專家 11.5～12.4 GiB＋KV 池 4 GiB
- 記憶體：專家約 7.2～8.1 GiB 鎖在記憶體，加上檢查點池（預設 4 GiB）等，basalt 自己約 18～19 GB，**系統只剩 1.4～2.2 GB**
- 能省記憶體的參數（沒測）：`--checkpoint-pool-mib`、`--max-running`（少開幾個槽位）、`--resident-budget-gib`（少放專家在記憶體，改從 SSD 讀，會變慢）

### 能不能跑本機 agent（12-08 評估）

- **技術上可以，用 Basalt＋Qwen4。** 它同時提供 OpenAI 和 Anthropic API，文件明寫支援 Claude Code 的 `x-claude-code-session-id` 和 OpenCode 的 session 標頭（同一個 agent 和它的子 agent 固定在自己的槽位，前面讀過的不用重讀）；Qwen4 的工具呼叫有專門的解析
- **上下文夠**：agent 的系統提示＋工具說明常常就 2～3 萬 token，第一次讀約 8～10 秒，之後有快取；128K～256K 都實測過能用
- **Ollama 的 27B 不適合**：24K 上下文放不下 agent 的系統提示，而且一次只處理一個請求
- **最大的問題是記憶體**：Basalt 跑著時系統只剩約 2 GB，agent 自己還要跑 node、編譯、測試，Basalt 的記憶體保護會在太低時中斷請求。要長期用，最划算的升級是記憶體 32 → 64 GB
- **品質**：Qwen4-35B-A3B 號稱 DeepSWE 61.8，是 50B 以下最強的，但跟雲端的 Claude 還有距離，適合小任務和離線用

### 減少 Qwen4 的中英夾雜（12-08）

`zh_leak_test.py` 用 [yi-sudo/qwen4-langfix](https://github.com/yi-sudo/qwen4-langfix) 的 10 題繁中題目和判斷法（不在 Big5 常用字表的簡體字，或 3 個字母以上的小寫英文字），每題 3 個種子，共 30 個回答：

| 設定 | 有夾雜 | 簡體 | 英文 | 回答後用 OpenCC s2twp 轉換 |
|---|---|---|---|---|
| A Basalt 預設取樣（溫度 1.0、top_p 0.95） | **30/30** | 27 | 13 | 13/30 |
| B Qwen 建議的不思考參數（0.7 / 0.8 / top_k 20） | 24/30 | 22 | 6 | **6/30** |
| C B＋系統提示「只用繁中、不要夾英文」 | 24/30 | 24 | 6 | 6/30 |
| D B＋presence_penalty 1.5 | 23/30 | 22 | 6 | 6/30，但出現整句英文 |
| E 開思考（low） | 25/30 | 24 | **15** | 15/30 |
| （參考）langfix 作者在 Basalt 上的結果 | 24 → **1/30** | | | |

- B 的 24/30 跟 langfix 作者在 Basalt 上量的基準一模一樣，測法對得上
- **系統提示完全沒用**；presence_penalty 會冒出整句英文（模型卡也警告過）；開思考英文更多
- 剩下的英文是真正的句中換語言：「help 生理時鐘穩定」「often 能撿到折扣」「gradually」
- **不改引擎能做到的最好組合：B 的取樣參數＋回答後 OpenCC s2twp**，簡體字全部修掉，剩約 1/5 的回答夾一兩個英文字。轉換可以做成 Open WebUI 的過濾器（Filter），在回答送出前處理
- **要根治只能用 langfix**：在輸出層前加一個「目前在講哪種語言」的小探針，壓低其他文字的分數；作者量的繁中 24/30 → 1/30，GSM8K、HumanEval 沒變差，速度差幾 %。代價是要改 Basalt 原始碼重新編譯（patch 是對 v0.7.0；Windows 要 VS 2022 Build Tools＋CUDA 13 Toolkit）
- 坑：測試時開 8 路同時，Basalt 的記憶體保護觸發（可用記憶體 1.2～1.7 GB < 2 GB 底線）直接中斷請求；改 `resident-budget-gib 6`（少放專家在記憶體）、4 路就正常

### 3.8 27B 對 Qwen4（Ollama）當網頁聊天機器人（12-08）

Ollama 版 Qwen4 從資源回收筒救回 blob 後重新 `ollama pull`，只補小檔，4 秒完成。

| 測試 | Qwen3.8 27B | Qwen4 35B-A3B（Ollama Q4_K_M） |
|---|---|---|
| 一般題（推理、陷阱、捏造、JSON、寫作） | 全對；用語改寫有錯字（回饋→回購） | 全對；但**台南短文整篇簡體字**，還有「过河」「短視頻」 |
| 夾雜測試 30 題，Ollama 預設參數 | 15/30 | 25/30 |
| 夾雜測試 30 題，不思考建議參數（0.7／0.8／top_k 20） | **0/30** | 25/30 |
| 長文件 1.9 萬 token（24K） | 7/8 | 8/8 |
| 長文件 5.7 萬 token（64K） | 放不進（最多 24K） | **9/10**（讀入 84 秒，追問每題 1～2 秒） |
| 速度（一般題，思考關） | 61～100 tok/s | 45～79 tok/s |

- **中文聊天 27B 明顯較好**，而且只要參數對就完全不夾雜。Open WebUI 目前用 Modelfile 的預設參數（溫度 1.0），思考關時約一半回答夾簡體或英文——改成不思考建議參數是很划算的修正
- **Qwen4 的優勢是長文件**：5.7 萬 token 還能正確找到答案，27B 在這張卡最多 24K
- 坑：Ollama 從 27B 換到 Qwen4 的第一次載入常常 `CUDA error: shared object initialization failed`，等幾秒重試就好（`run-benchmark.ps1`、`zh_leak_test.py` 都加了重試）；同時送多個請求也會 500，測試要一次一個
- 腳本：`local-ai\run-benchmark.ps1`（-Models 要用陣列，`-File` 模式會把逗號當成一個字串）、`local-ai\long_context_qa.py`、`D:\LocalAI\basalt\zh_leak_test.py --ollama=<模型>`

**12-08 的決定與設定（使用者：大部分時間開思考；Qwen4 的簡體字可以接受）：**

27B 開思考時的夾雜（Ollama、30 題）：

| 開思考時的參數 | 有夾雜 |
|---|---|
| Modelfile 預設（溫度 1.0、presence 1.5） | 7/30 |
| presence 0 | 8/30 |
| 溫度 0.7、top_p 0.8 | 5/30 |

三個都在雜訊範圍內、只有零星簡體字沒有英文，所以**思考模式維持原樣**，只改不思考：
- **「快速模式」外掛 0.3.0**（`D:\LocalAI\open-webui\functions\fast_mode_toggle.py`）：開關打開時除了 `think=false`，再把 `temperature 0.7`、`top_p 0.8`、`top_k 20` 寫進 `options`（Open WebUI 轉 Ollama 時原樣帶過去，看 `utils/payload.py` 確認過）；三個值是 Valves 可以在介面上改。presence 不動（Qwen4 開 1.5 會冒整句英文）
- **Qwen4 上 Open WebUI**：`qwen4-35b`（Modelfile 只有 `FROM qwen4:35b-a3b`＋`num_ctx 65536`，共用 blob，原本的名稱已刪；官方本身就有 MTP `draft_num_predict 4`），顯示名稱「Qwen4 35B（長文件）」，所有登入使用者看得到、繁中系統提示、工具複製 27B 的（time／files／web_search）
  - 用 `add-qwen4.py` 只改這一個模型：`set-model-access.py` 會把所有模型的 meta 清空、`set-builtin-tools.py` 會把搜尋引擎改回 DuckDuckGo，不能重跑
  - `run-db-script.ps1`：跑這類維護腳本時帶上伺服器同樣的 `DATA_DIR`、密鑰（只讀進環境變數不印）、`FRONTEND_BUILD_DIR`（`open-webui serve` 會設 `FROM_INIT_PY`，自己 import `open_webui.config` 時沒有它會找不到前端資料夾），並自動查管理員 ID
  - 64K 上下文載入後：31% 在顯示卡、系統記憶體剩約 3.7 GB。有人選它的那 5 分鐘電腦會比較吃緊

### Basalt 當本機子 agent（12-08）

不裝 Claude Code CLI（桌機只有桌面 App），自己寫了 `D:\LocalAI\basalt\local_agent.py`：把**英文任務**交給 Basalt 上的 Qwen4，用 OpenAI 工具呼叫在指定資料夾裡工作，回報也是英文，避開中文夾雜。
- 工具只有四個：`list_files`、`read_file`、`write_file`、`run_python`（`python -I`，120 秒上限）；路徑解析後超出工作資料夾就拒絕；完整過程寫到 `agent_log.jsonl`
- 啟動／關閉：`start-basalt.ps1`（先卸載 Ollama 的模型、用省記憶體設定）、`stop-basalt.ps1`
- 實測（思考 low）：
  - CSV 欄位平均＋6 個 unittest：5 步、11 秒，第一次測試 import 失敗它自己修好，我重跑全過
  - SRT 字幕統計工具（BOM、CRLF、多行、壞區塊、每秒字數過快）＋5 個測試：9 步、14 秒，全過；拿張忠謀那場 1,589 條字幕實跑也正確
- 定位：讓雲端的主 agent 把小而明確的工作丟給它（寫小工具、補測試、整理資料），主 agent 再驗收。記憶體限制還在：跑的時候系統只剩約 2 GB

### Qwen3.8 的 MoE 版：Flash-Next（12-08 查）

- 官方 Qwen3.8 只有 27B（dense）、**Flash-Next**（MoE）和 2.4T 旗艦。Flash-Next：125B、每 token 用 6B（512 個專家），另外 51B n-gram 表＋4B MTP，48 層；授權是 **qwen-community-1.0**（不是 Apache）
- Basalt 本來就是為它做的（官方 pack 在 `jesdga/Qwen3.8-Flash-Next-Basalt`），檔案 65.6 GB（UD-IQ1_S）～179 GB（Q8_0），NVFP4 版約 123 GB
- 社群測試（`community_rows.py` 從 Basalt repo 抓的單張 16 GB 紀錄）：**5070 Ti 有 19 筆，系統記憶體全部 ≥ 61 GB**（61～184 GB）。IQ3_XXS／IQ3_S 約 117～167 tok/s、NVFP4 約 78～168、IQ1_S 230～313；讀入 16K 約 3,200～4,850 tok/s。有人 60 GB 跑 IQ4_XS 在 64K 讀入時記憶體不足
- **這台 32 GB 不夠**：最小的 IQ1_S 扣掉放 SSD 的 n-gram 表，專家還有幾十 GB，顯示卡 16 GB＋可用記憶體約 14 GB 放不下，其餘要從 SSD 讀，速度會掉很多；1-bit 的品質也差。**加到 64 GB 記憶體**就能跑 IQ3 級，社群數字 5070 Ti 約 140～170 tok/s，模型也比 Qwen4-35B-A3B 大很多，跑 agent 會更有用

**結論（12-08 最後版）：**
- **日常主力還是 Qwen3.8 27B（Ollama）**：全部放顯示卡、不搶記憶體、台灣用語最穩，取樣參數設對時中文完全不夾雜
- **Ollama 版 Qwen4 當「長文件」模型**：中文會夾簡體字（使用者接受），比 27B 慢，但 64K 上下文能讀 5 萬多 token 的文件；載入時記憶體剩約 3.7 GB
- **Basalt 版 Qwen4 當本機子 agent**：速度是 Ollama 版的 2.5 倍、能多人並行，用英文交辦就沒有夾雜問題；跑的時候記憶體只剩約 2 GB，不接 Open WebUI
- 中英夾雜要根治得編譯 langfix 版 Basalt（還沒做）
- 沒測到的：Basalt 27B（這台放不下）、NVFP4 和 Q4 的品質差距（朋友的機率比對腳本還沒用）

---

## 十二、還沒做

（12-08 整理；手機遠端和整台電腦的待辦在 [local-webui.md](local-webui.md)、[local-ai.md](local-ai.md)）
- 編譯 langfix 版 Basalt，看 Qwen4 繁中夾雜能不能從 24/30 降到個位數（要 VS 2022 Build Tools＋CUDA 13 Toolkit，patch 是對 v0.7.0）
- 用朋友的機率比對腳本比 Qwen4 的 NVFP4（Basalt）和 Q4_K_M（Ollama）品質差多少，先量「同設定重跑」的雜訊基準
- 記憶體升到 64 GB 之後：試 Qwen3.8-Flash-Next（Basalt IQ3 級），也讓 Basalt 和 agent 工具有空間共存
- Qwen4-27B 如果真的釋出（而且是 dense），測它能不能取代 Qwen3.8 27B
- 決定 LM Studio 要不要留（目前留著逛模型用）；視需要到 `lmstudio-bug-tracker` 提「關視窗後伺服器照跑」和「開機啟動」分開的功能需求
- 等 Ajax（PewDiePie 為 Odysseus 微調的 Qwen 3.5 9B）正式發布後，跟 Odysseus 一起測
- 自己做一次 abliteration 或用 Unsloth 微調 9B（語音辨識那邊已經做過 LoRA，見 [local-asr.md](local-asr.md)）
