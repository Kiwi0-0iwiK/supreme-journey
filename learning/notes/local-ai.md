# 本機 AI 總覽 — 這台電腦上跑了哪些模型、怎麼開關、誰跟誰衝突

> 狀態：使用中（2026-11-27 起；12-08 寫成總覽）
> 這篇只講「整體」：裝了什麼、放在哪、怎麼開關、資源怎麼分。細節在各篇：
> - 文字模型（量化、測試、Ollama、Qwen4、Basalt）：[local-llm.md](local-llm.md)
> - 手機遠端與 Open WebUI（Tailscale、家人帳號、隱私、外掛）：[local-webui.md](local-webui.md)
> - 生圖（ComfyUI、SDXL）：[local-image-gen.md](local-image-gen.md)
> - 語音轉字幕（FireRedASR2、Parakeet、合併、微調）：[local-asr.md](local-asr.md)

---

## 一、硬體和它的限制

| 零件 | 規格 | 對本機 AI 的意思 |
|---|---|---|
| 顯示卡 | RTX 5070 Ti 16 GB GDDR7（896 GB/s，Blackwell sm_120） | 模型能不能「整個」放進來決定快慢。能直接算 NVFP4 |
| 處理器 | Ryzen 7 9800X3D | 放在記憶體的 MoE 專家由它算 |
| 記憶體 | 32 GB DDR5 | **目前最大的瓶頸**：MoE 模型的專家要放這裡 |
| 硬碟 | D 槽 Kingston KC3000 2 TB NVMe | Qwen4 的 20B 詞組表可以直接從 SSD 讀 |

三個要記住的限制：
1. **顯示卡同時負責畫面**，桌面就先吃掉約 1.2～2 GB，模型實際可用約 14 GB。顯存快滿時，Windows 還會拒絕把系統記憶體映射給顯示卡（Basalt 的 27B 就是因此跑不起來）
2. **密集模型一定要整個放進顯示卡**，溢出一點點速度就剩三分之一。MoE 比較不怕溢出，但會吃系統記憶體
3. **同一時間只能有一個「大東西」用顯示卡**：Ollama 的模型、Basalt、ComfyUI、語音辨識、遊戲，五選一

原理（容量、頻寬、運算各管什麼，HBM、統一記憶體、多 GPU）在 [local-llm.md](local-llm.md) 第九節。

---

## 二、目前裝了什麼（12-08）

| 用途 | 用什麼 | 怎麼開 | 細節 |
|---|---|---|---|
| **中文聊天（主力）** | Ollama `qwen3.8-27b`（unsloth UD-Q3_K_XL＋MTP），24K | 手機或網頁開 Open WebUI 選模型 | [local-llm.md](local-llm.md) |
| 長文件（2 萬 token 以上） | Ollama `qwen4-35b`（Qwen4-35B-A3B Q4_K_M），64K | 同上，選「Qwen4 35B（長文件）」 | [local-llm.md](local-llm.md) 第十一節 |
| 無審查 | Ollama `qwen3.8-27b-heretic`，20K | 同上 | |
| 多語言、看圖 | Ollama `gemma4-26b` | 同上 | |
| 快、輕量 | Ollama `qwen3.5-9b`，32K | 同上 | |
| 交辦英文小任務（本機子 agent） | Basalt＋Qwen4 NVFP4，`local_agent.py` | `D:\LocalAI\basalt\start-basalt.ps1` | [local-llm.md](local-llm.md) 第十一節 |
| 生圖 | ComfyUI＋SDXL | `D:\LocalAI\comfyui\start-comfyui.ps1` | [local-image-gen.md](local-image-gen.md) |
| 影片／錄音轉字幕 | FireRedASR2（中）、Parakeet v2（英）、Qwen3-ASR | `D:\LocalAI\asr\make-subs.ps1 <檔案>` | [local-asr.md](local-asr.md) |
| 手機遠端、家人 | Open WebUI 0.13.5＋Tailscale | 桌面 `Start Open WebUI.bat` | [local-webui.md](local-webui.md) |

不在用的：LM Studio（只留著逛 Hugging Face 挑模型，模型檔是指向 Ollama 的符號連結）。

---

## 三、架構和連接埠

```
iPhone／家人 ──Tailscale──► Open WebUI :8080（防火牆只放 Tailscale 網段）
                               │
                               ▼
                         Ollama :11434（只聽本機）── 5 個模型，閒置 5 分鐘卸載
                               ▲
          make-subs -Proofread、fuse.py（27B 校對／合併字幕）

Claude 等主 agent ──► local_agent.py ──► Basalt :8090（只聽本機，Qwen4 NVFP4）

瀏覽器 ──► ComfyUI :8188（只聽本機）
```

| 連接埠 | 服務 | 對外 |
|---|---|---|
| 8080 | Open WebUI | 只開放給 Tailscale |
| 11434 | Ollama | 只聽 127.0.0.1 |
| 8090 | Basalt | 只聽 127.0.0.1 |
| 8188 | ComfyUI | 只聽 127.0.0.1 |
| 1234 | LM Studio（停用） | — |

---

## 四、資料夾地圖

| 位置 | 內容 | 大小（12-08） |
|---|---|---|
| `D:\LocalAI\ollama-models\` | Ollama 的模型（blobs，唯一的一份）；`lmstudio\` 是給 LM Studio 的符號連結 | 85 GB |
| `D:\LocalAI\ollama\` | `start-ollama.ps1`、`stop-ollama.ps1`、`modelfiles\`、伺服器記錄 | — |
| `D:\LocalAI\open-webui\` | Open WebUI（venv、`data\webui.db`）、外掛、維護腳本 | 2 GB |
| `D:\LocalAI\basalt\` | Basalt 引擎、Qwen4 模型檔、子 agent、測試腳本、結果 | 33 GB |
| `D:\LocalAI\comfyui\` | ComfyUI portable＋SDXL | 11 GB |
| `D:\LocalAI\asr\` | 語音辨識的模型、環境、腳本、測試資料、微調資料 | 48 GB |
| `D:\LocalAI\tools\gguf\` | 改 GGUF 聊天範本用的工具 | — |
| `D:\AIWorkplace\An_Cl\local-ai\` | 文字模型測試腳本（`run-benchmark.ps1`、`long_context_qa.py`）和結果 | — |
| `D:\AIWorkplace\An_Cl\local-ai\LOCAL-MODELS-GUIDE.md` | **給其他 Claude session 看的操作說明**（怎麼呼叫本機模型、注意事項） | — |

---

## 五、開關和共存規則

**開機什麼都不會自動啟動。** 要用的時候：
- 聊天：雙擊桌面 `Start Open WebUI.bat`（檢查 Tailscale → 開 Ollama → 系統匣圖示帶起 Open WebUI）。不用時系統匣圖示選「結束」
- 子 agent：`start-basalt.ps1`（會先卸載 Ollama 的模型），用完 `stop-basalt.ps1`
- 生圖：`start-comfyui.ps1`，用完 `stop-comfyui.ps1`（ComfyUI 不會自己卸載，佔約 10.5 GB）
- 字幕：直接跑 `make-subs.ps1`，跑完就放掉顯存

**資源大約：**

| 正在跑的 | 顯示卡 | 系統記憶體還剩 | 會自己放掉嗎 |
|---|---|---|---|
| Ollama 27B | 約 14.4～15.7 GB | 幾乎不受影響 | 閒置 5 分鐘 |
| Ollama Qwen4 35B（64K） | 約 12 GB（31% 在顯示卡） | **約 3.7 GB** | 閒置 5 分鐘 |
| Basalt Qwen4 | 約 15.2 GB | **約 2 GB** | 不會，要手動停 |
| ComfyUI SDXL | 約 10.5 GB | 正常 | 不會，要手動停或按 Unload |
| 語音辨識 | 10 GB 以內 | 正常 | 跑完就放 |

**打遊戲前：** 系統匣圖示「卸載模型」（或等 5 分鐘）、`stop-basalt.ps1`、`stop-comfyui.ps1`。家人用手機傳訊息會把模型載回來，要完全避免就從系統匣圖示關掉 Ollama 伺服器。

**已知的偶發錯誤：** Ollama 從一個大模型換到另一個時，第一次偶爾 `CUDA error: shared object initialization failed`，等幾秒重送就好。Basalt 在系統可用記憶體低於 2 GB 時會中斷請求（`RAM low`），用省記憶體設定或少開同時請求。

---

## 六、想做某件事該用哪個

| 想做的事 | 用 |
|---|---|
| 一般中文問答、寫作 | 27B，開思考 |
| 要快、問題簡單 | 27B＋「快速模式」開關（自動換成不思考參數），或 9B |
| 丟一份很長的文件問問題 | Qwen4 35B（長文件） |
| 日文、韓文等其他語言，看圖 | Gemma 4 |
| 查網路上的即時資料 | 任一模型，Open WebUI 的網路搜尋（Tavily）預設開著 |
| 請 Claude 把小型寫程式工作交給本機做 | Basalt 子 agent（英文） |
| 影片、錄音轉字幕 | `make-subs.ps1`；要最準就三模型合併 |
| 畫圖 | ComfyUI |
| 複雜、多步、重要的事 | 雲端的 Claude，本機模型的實力差一截 |

---

## 七、跨主題的坑

- **Claude 桌面版（MSIX）的 shell 寫 `%LOCALAPPDATA%`／HKCU 會被導向套件私人資料夾**，自己的程式看不到。安裝、改使用者設定、啟動長期執行的程式都要用 `D:\PC-Setting-Scripts\records\run-real.ps1`（排程工作以使用者身分跑）。uv、Python、Hugging Face 快取一律指到 D 槽
- **PowerShell 5.1 用 ANSI（Big5）讀沒有 BOM 的檔案**：`.ps1` 的中文註解會吃掉後面的程式碼。腳本註解用英文，或存成 UTF-8 BOM；`.vbs` 只能寫英文
- PowerShell 5.1 用 `python -c` 傳程式碼會吃掉雙引號，先寫成 `.py` 檔再執行；`-File` 模式傳陣列參數會變成一個字串
- 讀 Open WebUI 資料庫一律先篩管理員自己的 `user_id`；金鑰類設定只讀欄位、不整份印出

---

## 八、之後可以做

- **記憶體 32 → 64 GB**：最划算的升級。Basalt 和 agent 工具才有空間共存，也能跑 Qwen3.8-Flash-Next（125B MoE，社群 5070 Ti 約 140～170 tok/s）
- 螢幕改接主機板內顯（要先裝內顯驅動），讓 5070 Ti 整張給模型用
- 各主題的待辦：[local-llm.md](local-llm.md) 第十二節、[local-webui.md](local-webui.md) 最後、[local-image-gen.md](local-image-gen.md) 第七節、[local-asr.md](local-asr.md) 第八節
