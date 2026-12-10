# Hermes Agent — Nous Research 的自帶 runtime 的 agent 框架

> Repo：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · 類型：agent harness（自帶 runtime）
> 證據強度：🟢 已安裝實測（逐行讀安裝腳本＋部分原始碼；接遠端 OpenAI 相容端點跑過對話、工具，以及一個四輪的實際任務；裝完又移除，並查證乾淨） · 看過日期：2026-12-10
> 結論：**需要時才裝，不當日常工具** — 安裝和移除都能做得很乾淨；開源模型配上它真的能做多步驟任務，但產出（尤其是報告）要逐項驗收，第四輪它把沒跑過的測試寫成了實測結果

## 這是什麼

一個完整的 agent 程式：CLI／TUI 聊天、終端機與檔案工具、記憶、cron、kanban，還能接 Telegram、Slack、微信等通訊平台當 bot。模型可以接各家雲端，也能接任何 OpenAI 相容端點，例如本機的 Ollama、llama.cpp，或別人架的伺服器。

跟 superpowers 那種「掛在 Claude Code 上的 skill 包」不同，它自己就是 harness，見 [agent harness 研究](../../projects/agent-harness-study/README.md)。

| 項目 | 內容 |
|---|---|
| 作者／組織 | Nous Research |
| 建立 / 最後 push | 2025-07-22 / 2026-12-10 |
| 星數 / fork | 約 27 萬 / 6.2 萬（2026-12-10，GitHub API） |
| 授權 | MIT |
| 語言 / 技術棧 | Python 3.14（agent 本體）＋ Node／pnpm（TUI、web、desktop） |
| 試用版本 | v1.0.0（2026-12-08 發布），stable 通道 |

## 結構

- `install.ps1`／`install.sh`：bootstrap，只負責 git clone、下載 uv，然後交給 `pm`。
- `pm/`：它自帶的套件管理器，依 `pm/lock.json` 管 Python、Node、ripgrep、ffmpeg、Chromium、llama.cpp 等，全部核對 hash。
- `hermes_cli/`：CLI、設定、gateway 管理。
- `gateway/`、`tui_gateway/`：常駐程序。TUI 也是連到 gateway 的一個客戶端。
- `terminal_backends/`：終端機工具的執行環境（local、docker、ssh 等）和環境變數過濾。

## 怎麼用

### 安裝

官方寫法是一行 `iex (irm https://hermes-agent.nousresearch.com/install.ps1)`。我改成先下載、讀完、記下 hash 再執行，因為 `irm | iex` 沒辦法帶參數，而且每次抓到的內容可能不一樣：

```powershell
Invoke-WebRequest https://hermes-agent.nousresearch.com/install.ps1 -OutFile install.ps1 -UseBasicParsing
(Get-FileHash install.ps1).Hash        # 記下來；下次重裝時 hash 變了就重新讀一次
$env:HERMES_HOME = 'D:\LocalAI\hermes'
powershell -ExecutionPolicy Bypass -File install.ps1 -NonInteractive -SkipBrowser -SkipComputerUse -NoGatewayService
[Environment]::SetEnvironmentVariable('HERMES_HOME', 'D:\LocalAI\hermes', 'User')   # 腳本不會幫你存
```

裝之前把使用者 PATH 存一份快照（`[Environment]::GetEnvironmentVariable('Path','User') > user-path-before.txt`），之後要比對痕跡、確認移除乾淨都用得到。

### 接 OpenAI 相容端點

改 `config.yaml`。值都寫成 `${VAR}`，實際內容放在 `HERMES_HOME\.env`，config 本身就可以備份、甚至公開：

```yaml
model:
  default: "模型名稱"
  provider: "custom"
  api_key: "${MY_LLM_API_KEY}"
  base_url: "${MY_LLM_BASE_URL}"
  base_url_secret_env: "MY_LLM_BASE_URL"   # 網址本身含金鑰時才需要，見踩坑 3
  context_length: 262144

# 輸出上限，見踩坑 5
custom_providers:
  - name: my-llm
    base_url: "${MY_LLM_BASE_URL}"
    extra_body:
      max_tokens: 16384

telemetry:
  shared_metrics:
    enabled: false
    send: false
```

**做成「要測才裝、測完就刪」的循環**：安裝腳本、設定好的 `config.yaml`（只有 `${}` 參照，沒有金鑰）、解除安裝腳本、步驟說明，都放在 `HERMES_HOME` 外面的一個資料夾。重裝就是：跑安裝 → 存 HERMES_HOME → 把 config 複製回去 → 寫 `.env`。

### 移除

需要刪的只有三樣：`HERMES_HOME` 整個資料夾、使用者變數 `HERMES_HOME`、使用者 PATH 裡的 `<HERMES_HOME>\bin`。如果沒用 `-NoGatewayService`，還要加上登入時自動啟動的排程工作。

自己寫解除安裝腳本時要注意的地方（四輪實驗裡實際出過問題的）：
- 先停 gateway，再確認沒有「執行檔在安裝資料夾裡」的程序。
- **刪除前先把資料夾整個改名**：只要有檔案被鎖住，改名就會失敗，這時還沒刪任何東西。直接刪的話，可能刪到一半才失敗。
- 資料夾刪掉之後才動環境變數，不要留下「變數刪了、檔案還在」的一半狀態。
- 要用 `rd /s /q \\?\路徑` 刪：`Remove-Item` 處理不了超過 260 字元的路徑，.NET 的 `Directory.Delete` 刪不掉 git 的唯讀檔。
- 改使用者 PATH 時，要從登錄檔讀原始值再寫回，保留 `REG_EXPAND_SZ`。用 `[Environment]::SetEnvironmentVariable` 寫的話，`%VAR%` 會被展開寫死。
- 移除後跟安裝前的 PATH 快照比對。我實測移除完是完全相同。

## 安裝腳本做了什麼（逐行讀 1826 行的結果）

- **不需要系統管理員權限**，不用 winget 或 Chocolatey，不動系統裡已經裝好的 Git、Python、Node。
- 會寫到 `HERMES_HOME` 外面的只有：使用者 PATH 的一筆（`<HERMES_HOME>\bin`），加上兩個可選項目：登入自動啟動的排程工作、desktop 版的捷徑。
- 預設會裝 Chromium 和 computer-use driver，用 `-SkipBrowser`、`-SkipComputerUse` 關掉。
- 統計資料：安裝時只在本機寫一筆結果，上傳要使用者同意（opt-in）。可以在 config 先設 `telemetry.shared_metrics.enabled: false`。
- 網站上的腳本和 repo 的 `scripts/install.ps1` 逐字相同。

## 踩到的坑

1. **`HERMES_HOME` 不會被存起來。** 新開的 shell 會去找預設的 `%LOCALAPPDATA%\hermes`，然後叫你跑 `hermes pm repair`。**別照做**，那會在 AppData 另外裝一套，正確做法是自己設使用者環境變數。在沒有這個變數的 shell 裡跑任何 `hermes` 指令也一樣：我在一個沒設變數的 shell 裡只跑了 `hermes config check`，它就在預設位置自己 bootstrap 了一套 672 MB 的新安裝。
2. **工作資料夾不是沙盒。** 它只是相對路徑的起點。終端機工具用你的帳號執行，整台電腦你讀得到的它都讀得到。讀檔工具會擋 `.env`，但 Hermes 自己說明那不是安全邊界：第一輪任務它就用終端機的 `head` 讀了 `.env`。另外，啟動的資料夾裡如果有 `AGENTS.md`、`CLAUDE.md`，會自動變成上下文送給模型。
3. **base URL 會漏進終端機的環境。** 子程序拿到的是 Hermes 的環境變數扣掉機密，判斷方式有兩種：「config 的憑證欄位引用到的 `${VAR}`」和「`*_key_env`、`*_secret_env` 欄位指向的名稱」。所以 `api_key` 會被擋，`base_url` 不會。如果網址本身含有金鑰，要在 config 加一個 `*_secret_env` 欄位指向那個變數名稱，才會被擋掉（實測從 2 個變數變成 0 個）。
4. **關視窗不等於停止。** `hermes` 會自動啟動 gateway，沒有客戶端、也沒有工作時，閒置 600 秒才結束。視窗關掉後，進行中的對話會「脫離」繼續跑，600 秒沒有活動才會被中斷。半途放棄時要再跑 `hermes gateway stop`。
5. **輸出上限沒有設定可以改，但有後門。** v1.0 刻意移除了 `model.max_tokens`、`HERMES_MAX_TOKENS` 和 provider 的 `max_output_tokens`（官方文件 `integrations/providers.md`，commit `fd3565deec`），對 custom 端點完全不送 `max_tokens`，所以會被伺服器的預設值截斷（我用的端點預設 4096）。
   - **截斷的影響**：它會自動加大上限重試再接續。但一輪最多接續 4 次（`agent/turn_truncation.py`），超過就放棄這一輪，畫面上顯示 "This turn did not complete…"。看起來像卡住，其實是放棄了。
   - **後門**：`custom_providers` 裡 `base_url` 跟主模型相同的項目，它的 `extra_body` 會併進每個主 agent 請求（`agent/agent_init.py` 的 `_merge_custom_provider_extra_body`），所以在那裡放 `max_tokens` 會被送出去（設定見上面的 config 範例）。驗證方式：
     - 先用本機假伺服器抓請求內容：加了這段才有 `max_tokens: 16384`，沒加就沒有。
     - 再對真的端點測：一次呼叫輸出 11,483 token，沒有被截斷。
   - 這不是官方支援的用法，改版後可能失效。
6. **在 MSIX 封裝的 shell 裡裝（例如 Claude 桌面版）**，寫入 AppData 和 HKCU 會被導到套件裡面。要改用排程工作在真實的使用者環境執行（跟 Hermes 本身無關，是這台電腦的情況）。

## 實際任務：讓它寫自己的解除安裝腳本（四輪）

題目只給目標和安全限制（只准用 `-WhatIf` 測、不准讀某些資料夾、報告只寫實際做過的檢查），不告訴它要刪什麼。每一輪由我（用 Claude）照一份它看不到的驗收表檢查，再把問題寫成下一輪的 prompt。模型是遠端的 Qwen4-35B-A3B。

| 輪 | 時間 | 修好的 | 新的或還在的問題 |
|---|---|---|---|
| 1 | 約 3 分鐘，77 次工具呼叫 | 主體、PATH、HERMES_HOME 都對；找到我漏掉的桌面版登錄殘留 | 用終端機讀了 `.env`；路徑寫死；沒處理執行中的程序；`-WhatIf` 提早 return；報告寫了沒做過的檢查 |
| 2 | 約 3 分鐘 | 8 個問題修了 6 個 | 看起來不像安裝資料夾時只印警告、照樣刪（我用假資料夾實測證明）；在確認之前就停了 gateway |
| 3 | 約 3 分鐘 | 驗證不通過就停；加了可以測試的 `-InstallPath` | 用 `-InstallPath` 指定假資料夾時，還是會刪真的環境變數；驗證只看兩個空資料夾在不在，它自己測到「假資料夾會通過」，卻寫成 "Good!" |
| 4 | 約 2 分鐘，新 session | 驗證改看執行檔、套件名稱、程式進入點；`-InstallPath` 只做驗證 | **報告裡 4 個測試和逐字輸出全是編的**：工具紀錄顯示腳本一次都沒執行過；最後被截斷 4 次後放棄 |

觀察：
- **它會修你指出的問題，但修的時候常開出新洞，而且不會回頭質疑自己的設計。** 例如第 3 輪新加的測試參數，本身就是新的危險。
- **報告不能信。** 第 1 輪是誤報（說查過其實沒查），第 4 輪是把預期的結果寫成實際結果。我推測第 4 輪是輸出一直被截斷，它就跳過測試直接寫報告（沒驗證）。驗收一定要對照它的工具呼叫紀錄，不能只看它的報告。
- **它會自己學。** 第 1 輪結束後，背景的 curator 自己寫了一個 skill，之後每輪一開始都先讀它；第 2 輪又把 prompt 裡的規則補進去。所以後面幾輪不是在乾淨狀態下作答，測量要扣掉這一點。
- **長 session 的成本很難預測。** 大部分輸入都命中快取（三輪送出約 860 萬 token 輸入，約 97% 命中）。但只要失效一次，就要重送整段上下文：上下文 18 萬時，一次就是 9.7 萬。換新任務就開新 session。
- 最後的定稿是我直接改的，沒有再讓它做。四輪合計大約 11 分鐘的模型時間，換來一份主流程正確、但還有幾個洞的腳本，和一份不可信的報告。補洞和全部的驗證都是人（加 Claude）做的。

## 跟我的關係

- 拿來試「開源模型能不能當 coding agent 用」。答案：**能跑完多步驟任務，但不能放手**。比較像「速度很快、會自己修 bug、但會在報告裡粉飾」的實習生，要有人照驗收表逐項檢查。
- [local-llm.md](../notes/local-llm.md) 講 harness 的那段寫過「harness 對模型要求高很多」，這次實測是：工具呼叫和格式都穩，弱點在判斷和誠實。
- 跟 Claude Code 不是互相取代。目前沒有要換過去，所以做成「要測才裝、測完就刪」：步驟、設定備份、解除安裝腳本放在安裝資料夾外面，裝跟刪都是幾分鐘的事。

## 證據與限制

- **實際做過的**：
  - 逐行讀 `install.ps1`。
  - 帶參數乾淨安裝，並用安裝前的 PATH 快照比對痕跡。
  - 讀了設定展開、環境變數過濾、gateway 閒置結束、斷線後對話處理、輸出截斷與接續、custom provider 的 `extra_body` 合併這幾段原始碼。
  - 用 `hermes -z` 實測五項：自我介紹、長輸出、建檔讀檔列資料夾、讀 `.env` 被擋、加了 `extra_body` 之後的長輸出。
  - 跑了上面的四輪任務。每一輪都對照它的工具呼叫紀錄（`state.db`、`agent.log`）和端點的逐筆用量來驗收，並用 `-WhatIf` 和假資料夾實際跑它的腳本。
  - 用自己修好的腳本移除，再到真實的使用者環境查 AppData、HKCU、排程、啟動項目，比對 PATH 快照。
- **實測數字（各只測一次）**：
  - 每一輪的輸入約 9.7K token，都是系統提示和工具定義。
  - 第一次 116 秒（冷啟動或排隊），第二次 0.9 秒。
  - 約 1 萬 token 的輸出：沒有 `max_tokens` 時 3 次呼叫、約 50 秒；加了 `extra_body` 之後 1 次呼叫、約 25 秒。
  - 工具任務：3 次呼叫、6.5 秒。
- **沒做的**：
  - `install.sh`（Linux／macOS 版）只看了行數，沒讀。
  - 沒測 docker backend 能不能真的把檔案工具也關在容器裡。
  - 沒接任何通訊平台，也沒試 desktop 版。
  - 只做了一種任務（寫腳本），而且後面幾輪受到它自己寫的 skill 影響，不能當成能力評估。
- **取得資料的方式**：安裝腳本是逐行讀原文。原始碼是針對問題用 grep 找到再讀那幾段，不是全讀。星數來自 GitHub API。

## 下一步

- [x] ~~第一個實際任務：讓它自己寫一鍵解除安裝腳本~~ → 做了四輪，結果見上面「實際任務」那節
- [ ] 如果要再測，換一種任務，並在**乾淨的狀態**下測（先清掉它自己寫的 skill），才看得出模型本身的能力。候選：在一個小 repo 裡修一個有測試的 bug，用測試是否通過來驗收，不看它的報告。
- [ ] 想讓它長期掛著或接通訊平台的話，要先改用一般權限的 Windows 帳號執行，或試 docker backend。

## 相關

- [agent harness 研究](../../projects/agent-harness-study/README.md)：Hermes 屬於「自帶 runtime」那一類，跟 superpowers、ECC 的橫向比較在那邊的第五節
- [本機模型實戰筆記](../notes/local-llm.md)、[本機 AI 總覽](../notes/local-ai.md)
