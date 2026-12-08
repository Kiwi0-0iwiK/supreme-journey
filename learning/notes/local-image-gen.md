# 本機生圖筆記 — ComfyUI 在 16 GB 顯示卡上

> 狀態：使用中（2026-11-30 起）
> 動機：文字模型（見 [local-llm.md](local-llm.md)）弄得差不多了，接著看其他類型的模型。順序是生圖 → 影片生成 → 語音轉文字
> 總覽（這台電腦上所有本機 AI、誰跟誰搶顯示卡）：[local-ai.md](local-ai.md)

---

## 一、其他類型的模型（11-30 的地圖）

| 類型 | 做什麼 | 代表模型（2026 年中） | 16 GB 跑得動嗎（估計） |
|---|---|---|---|
| 生圖 | 文字產生圖片 | SDXL、Flux、Qwen-Image | SDXL 輕鬆；Flux、Qwen-Image 要量化版 |
| 修圖 | 用文字指示改既有的圖 | Flux Kontext、Qwen-Image-Edit | 量化版可以 |
| 影片生成 | 文字或圖片產生短影片 | Wan 2.x、HunyuanVideo、LTX-Video | 小版本可以，每段幾秒要算好幾分鐘 |
| 語音轉文字 | 聽寫、字幕 | Whisper（faster-whisper） | 輕鬆，遠超即時 |
| 文字轉語音 | 朗讀、聲音複製 | F5-TTS、CosyVoice 等 | 可以 |
| 音樂 | 產生歌曲 | ACE-Step、YuE | 可以，較慢 |
| 放大／修復 | 提高解析度 | Real-ESRGAN 等 | 輕鬆 |
| 去背／分割 | 把物件切出來 | SAM 2、BiRefNet | 輕鬆 |
| 3D | 一張圖產生 3D 模型 | Hunyuan3D、TRELLIS | 可以 |
| 嵌入／重排序 | 文件轉向量，給 RAG 用 | bge-m3、Qwen3-Embedding | 很小，Open WebUI 的知識庫靠它 |

## 二、生圖模型在做什麼

擴散模型的三個部分：

1. **文字編碼器**：提示詞 → 向量（CLIP、T5，新模型直接拿 LLM 當編碼器）
2. **擴散模型**：從純雜訊開始一步一步去雜訊，在壓縮過的「潛空間」（latent）裡做，比直接處理像素省很多
3. **VAE**：潛空間 → 真正的像素

取樣器（KSampler）上常調的參數：

| 參數 | 意思 |
|---|---|
| seed | 隨機種子，同種子同設定 = 同一張圖 |
| steps | 去雜訊步數，越多越細、越慢 |
| CFG | 多聽提示詞的話，太高會過度飽和 |
| sampler／scheduler | 去雜訊的演算法，SDXL 常用 `dpmpp_2m` + `karras` |

**LoRA**：幾十到幾百 MB 的小檔，疊在基礎模型上，加特定畫風、角色或概念。

**負向提示詞**：不想出現的東西（模糊、浮水印、文字），SDXL 這一代有用；Flux 這類新模型通常不用。

## 三、ComfyUI 是什麼

用**節點**拼工作流程的生圖工具，開源，本機開網頁伺服器（port 8188，不跟 Ollama 11434、Open WebUI 8080 衝突）。新模型通常最先支援它，影片生成和部分語音、音樂模型也跑在上面。

最基本的文生圖流程：

```
載入模型 ──┬─ 文字編碼（正向）──┐
           ├─ 文字編碼（負向）──┤
           │    空白潛空間（尺寸）─┼─→ KSampler ─→ VAE 解碼 ─→ 存圖
           └────── 模型、VAE ──────┘
```

| | 節點式（ComfyUI） | 表單式（A1111、Forge） |
|---|---|---|
| 上手 | 一開始亂 | 填欄位按生成 |
| 彈性 | 任意串接：生圖 → 放大 → 修臉 → 換背景 | 只有介面上的功能 |
| 新模型 | 最快 | 慢或不支援 |
| 分享 | 工作流程是 JSON，**產生的 PNG 裡也藏著整個流程**，拖進去就還原 | 只能分享參數 |

不用從零拉線：官方有範本（文生圖、改圖、影片），選範本、下載它要的模型、改提示詞就能跑。

跟文字模型的對照：

| 文字模型 | 生圖 |
|---|---|
| Ollama／llama.cpp（引擎） | ComfyUI 後端（PyTorch） |
| Open WebUI（介面） | ComfyUI 自己的網頁，Open WebUI 也能接過去 |
| GGUF | 主要是 `.safetensors`，加外掛也能讀 GGUF |
| `OLLAMA_MODELS` | `models\checkpoints`、`loras`、`vae`、`text_encoders`… 按種類分資料夾 |
| Modelfile 參數 | 工作流程的節點設定 |

**要注意：自訂節點（custom nodes）就是別人寫的 Python 程式**，裝了就在本機執行，過去發生過惡意節點偷帳號資料的事件。只裝下載量大、知名作者的，不要因為某個工作流程要求就一次裝一堆。

## 四、安裝（11-30）

- 版本：ComfyUI v0.46.0 portable，`ComfyUI_windows_portable_nvidia.7z`（約 2 GB，官方 GitHub release）
- 內建 Python 3.13、PyTorch 2.14.1+cu130，直接認得 5070 Ti（compute capability 12.0），不用自己裝 CUDA 版 PyTorch
- 另有 `nvidia_cu126` 版給舊驅動用；驅動 621 用預設版就好
- **解壓縮不用另外裝 7-Zip**：Windows 11 內建的 `tar.exe` 就能解 `.7z`（`tar -xf xxx.7z -C 目的地`）
- 位置：`D:\LocalAI\comfyui\ComfyUI_windows_portable\`，模型放 `ComfyUI\models\checkpoints\`，產生的圖在 `ComfyUI\output\`
- SDXL base 1.0：`sd_xl_base_1.0.safetensors`（6.46 GB，Stability AI 官方 Hugging Face），SHA256 跟 Hugging Face API 列的一致

### 啟動腳本

`D:\LocalAI\comfyui\start-comfyui.ps1`：背景啟動（不開黑視窗）、輸出寫到 `comfyui.log`、等 8188 起來後開瀏覽器。只聽 127.0.0.1，手機和家人連不到。`stop-comfyui.ps1` 關掉它。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File D:\LocalAI\comfyui\start-comfyui.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File D:\LocalAI\comfyui\stop-comfyui.ps1
```

**踩到的坑：`cmd /c` 的引號。** 命令裡有兩個以上的引號（程式路徑一對、記錄檔路徑一對）時，cmd 會把最前面和最後面的引號拿掉，整串就壞了，而且什麼記錄都沒留下。解法是整串外面再包一層引號：`cmd /c ""程式" 參數 >> "記錄檔" 2>&1"`。

## 五、SDXL 實測（11-30）

1024×1024、25 步、`dpmpp_2m` + `karras`、CFG 7，用 API（`POST /prompt`）送工作流程：

| | 時間 | 顯存（nvidia-smi 全機） |
|---|---|---|
| 第一張（含載入模型） | 26.7 秒 | 約 10.5 GB |
| 之後每張 | 約 7.6 秒（約 3.3 步/秒） | 約 10.5 GB |

提示詞「下雨的台北夜市、燈籠、電影感」出來的圖：氣氛、燈光、濕地面反光都很好；遠處人臉和招牌上的中文字是 SDXL 這一代的老問題（字會亂畫）。要寫得出字、臉更自然，就是換 Flux／Qwen-Image 的理由。

## 六、跟 Ollama 搶顯存

- ComfyUI 生完圖後**模型會一直留在顯存**（約 10.5 GB），不會像 Ollama 那樣 5 分鐘自動卸載
- 這時候 Ollama 要載入 27B（需要約 15.7 GB）會失敗；Gemma 或 9B 也可能放不下
- 用完生圖要嘛跑 `stop-comfyui.ps1`，要嘛在 ComfyUI 介面按「Unload Models」釋放
- 反過來，Ollama 有模型載入時（最多 5 分鐘），ComfyUI 會被擠到顯存不夠、變慢

## 七、接下來

- 熟悉 ComfyUI 介面和範本
- 換 Flux 或 Qwen-Image（量化版）
- 影片生成（Wan）
- ~~語音轉文字（Whisper）~~：11-30～12-01 做完了，最後中文用 FireRedASR2、英文用 Parakeet，Whisper 反而最差，見 [local-asr.md](local-asr.md)
- 視需要讓 Open WebUI 接 ComfyUI，在手機上叫它畫圖（要考慮跟 Ollama 輪流用顯存）
