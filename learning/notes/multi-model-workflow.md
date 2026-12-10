# 多模型協作 — 讓不同 AI 互相審查

> 狀態：已定型，持續補充
> 起點：2026-07-07（探索）→ 2026-08-15（在真實專案跑過四輪後收斂成筆記）→ 2026-12-10（補上第二種用法：開源模型動手、Claude 審）

原本的問題很單純：**能不能讓不同的 model 一起工作，而不是每次只問一個？** 具體想試兩件事——同時開多個 Claude subagent 分別用不同 model，以及把 OpenAI 的 Codex 串進同一個流程。

後來在一個私人的 Go + SQLite 專案上實際跑了四輪（schema 設計一輪、程式碼三輪），所以下面不只是設置教學，也包含真的跑過之後才知道的事。

## 結論先講

**價值不在「多一個 model 幫你寫」，在「多一個不同家族的 model 幫你挑錯」。**

同一個問題丟給同家族的兩個 model，盲點高度重疊；丟給不同家族（Claude vs OpenAI）才會出現真正獨立的第二意見。而最有說服力的訊號是——**兩邊各自獨立跑，卻抓到高度重疊的問題**。當 Codex 跟 Claude 互不知情地都指向同一個地方，那個地方幾乎確定有問題，這比任何一邊單獨的信心分數都可靠。

四輪下來抓到的，都是那種「能跑、測起來也正常，但邏輯上有洞」的問題：連線池後面的 pragma 作用範圍、狀態機的競態、錯誤分類 fail-open。這類問題單靠自己讀或跑測試很難發現。

**2026-12 補上第二種用法：角色反過來，讓便宜的開源模型動手寫、Claude 負責審**（見下面「[開源模型動手、Claude 審](#開源模型動手claude-審)」）。這種用法的目的不是第二意見，而是省 Claude 的 token。結論是可行，但審查一定不能省。省下的是打字的成本，不是思考的成本。

## 怎麼串起來

### 多個 Claude model 平行工作

**不需要裝任何東西。** Claude 的 Agent tool 本身就能指定 model，把同一個任務丟給不同 model 的 subagent 平行跑，各自回報結果直接比較。

### 串 OpenAI Codex

1. 裝 Codex CLI：`npm install -g @openai/codex`（需要夠新的 Node，v22 可以）
2. `codex login` 用 ChatGPT 帳號登入，`codex login status` 確認
3. 官方有出 Claude Code 的 plugin：[openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc)，提供 `/codex:review`、`/codex:rescue`（直接委派任務動手做）、`/codex:transfer`（把目前 session 轉成 Codex thread）等指令

**不靠 plugin 也行**，CLI 本身就有非互動模式，可以直接用 Bash 呼叫，不依賴 slash command 有沒有被載入：

```bash
codex exec -m <model> "prompt"      # 非互動執行
codex review --uncommitted          # 審查目前未提交的變更
codex review --base main            # 跟 base branch 比較
```

### 環境落差：plugin 指令不是到處都能用

Plugin 的 slash command 在 VSCode extension 裡會顯示「no matching commands」，**只有 standalone `claude` CLI 認得**。而且在 VSCode 裡跑 `/plugin marketplace add ...` 會說「isn't available in this environment」，但檢查 `~/.claude/plugins/installed_plugins.json` 會發現 plugin **其實已經裝好而且 enabled** ——訊息會騙人，要去看實際狀態。

影響不大：開一個 terminal 跑 `claude` 就有完整指令，或者乾脆直接請 Claude 用 Bash 呼叫 `codex exec`，效果等價，只是少了背景任務追蹤的 UX。

## 真的跑過才知道的事

### Codex 的沙盒可能寫不了檔案，要有取件的替代路徑

在我這台 Windows 機器上，即使明確指定 `--sandbox workspace-write`，實際還是會被**強制降級成 read-only**（用 `codex doctor` 和直接測試都確認過，不是設定寫錯）。結果就是 Codex 每次都沒辦法自己把 review 寫成檔案。

解法是**直接查詢原始輸出再手動轉存**（`codex-companion.mjs result <job-id>`）。曾經試過另一條路——請 Codex 自己把全文口述一遍讓我抄——結果被 Codex 自己的安全判斷擋下來了。所以取原始輸出這條路徑更可靠。

Claude 這邊因為在自己的 session 裡有寫入權限，可以直接產出 review 檔案，不需要這個步驟。**跨工具協作時，「產出物怎麼落地」要單獨想過，不要假設對方跟你有一樣的權限。**

### 讓別的 session 做實測前，先確認 port 沒被佔用

有一次審查方為了驗證結論，真的打了 HTTP request 去測——結果撞上我當時還開著的本機 dev server，把裡面的測試資料弄亂了。那個資料庫本來就是拋棄式的，刪掉重建就沒事，沒有實質損失，但這是個很好的提醒：

**「唯讀審查」跟「會動手實測的審查」是兩件事。** 放手讓另一個 session 做實測之前，先確認它要用的 port／資料庫／檔案不會跟你手上正在跑的東西撞到，或者直接要求它換一個 port。

### review gate 不要隨便開

plugin 有個 `review gate` 選項（`/codex:setup --enable-review-gate`），會在 Claude 每次要結束回應前先跑一次 Codex review。官方自己就警告可能造成 Claude/Codex 互相 review 的循環，很燒 usage。想清楚再開。

### 什麼時候值得動用

不是每件事都需要兩個 model。實際用下來的分界：

- **值得**：schema／架構這種一次性、之後改起來很痛的決策；剛寫完一大片還沒有測試覆蓋的程式碼
- **不值得**：日常小改、UI 調整、已經有測試守著的重構——多一輪審查的成本高過收穫

## 開源模型動手、Claude 審

2026-12-08～10 做 [GTNH 伺服器備份還原 mod](../../projects/mc-backup-restore/)（Forge 1.7.10，Java）時試的分工：

- **Claude**：寫規格、讀產出、修 bug、編譯、跑測試、開伺服器實測。
- **開源模型**：照規格寫程式碼、測試、文件、翻譯。用到的有本機 Ollama 的 Qwen 3.8 27B、Qwen4 35B，以及外部主機上的 Qwen4-35B-A3B（OpenAI 相容 API）。

### 怎麼串起來

中間只有一支交辦腳本 `delegate.py`（約 500 行，本身也是交給本機 27B 寫的）：

```powershell
python -I delegate.py task.md --tag 004-restore-core --file DESIGN.md --file A.java          # 先試外部主機
python -I delegate.py task.md --tag 004-restore-core --backend ollama --model qwen4-35b ...   # 外部失敗就改本機
python -I delegate.py --stats                                                                 # 看累計 token
```

- **單次呼叫、不給工具**。模型只看得到規格和附檔，只能回一段文字。
- 回答存成 `response.md`，不會整段進 Claude 的上下文。規格裡要求用 `=== FILE: 路徑 ===` 加程式碼區塊的格式回答，腳本會自動把檔案抽出來。
- 每次呼叫都記一行 JSONL：輸入、輸出、快取 token、秒數、`finish_reason`。省了多少 token 是從這裡算出來的，不是用估的。
- 外部主機有時會暫停（HTTP 503），腳本會記成失敗、不花 token，再改用本機跑。

### 數字（11 次交辦）

| | token |
|---|---|
| 模型讀入 | 約 63K |
| 模型產出 | 約 36K |
| Claude 寫規格 | 約 11K |
| Claude 讀回檢查 | 約 38K |

- **輸出淨省約 60%**：36K 的產出，換成約 11K 的規格加上約 3K 的修正。輸出 token 的單價約是輸入的 5 倍，所以這部分最值錢。
- **輸入大致打平**：省下的是不用自己讀 23K 的原始碼；多出來的是模型寫的東西全部要讀一遍。
- **整個 session 只省 5～8%**：架環境、除錯、跑測試、寫紀錄才是大宗，這些交辦不出去。

### 真的跑過才知道的事

**規格要寫到 API 名稱那麼細。** 老版本框架（Minecraft 1.7.10 的 MCP 名稱）如果不在規格裡列出「只能用這些方法」，模型就會用它比較熟的新版 API。列出來之後，5 個 Forge 類別一次就編譯過了。

**審查真的會抓到東西，而且抓到的都在邊角。** 大量樣板和正常流程都寫得又快又對，錯的是：
- **1 個嚴重 bug**：還原失敗回滾時，`mkdirs` 會順便建出上層資料夾，導致舊世界搬不回去。伺服器會開在一個空世界上。
- 5 個實際會出錯的 bug，例如：倒數訊息每個 tick 都廣播一次；Windows 的 `timeout` 在 stdin 被導向時不能用；log 的位元組偏移跟字元數混在一起；cmd 區塊裡的 `::` 註解會出問題。
- 約 8 個小問題。

這跟上面那四輪的結論一樣：都是「能跑，但在某個條件下會壞」的那種錯。

**模型寫的測試全過，不代表有測到。** 11 個單元測試第一次就全部通過，但最關鍵的回滾測試其實沒有觸發那個 bug。是把修正拿掉、測試卻仍然通過，才發現這件事。之後補上會觸發 bug 的案例（先安裝一個較深的路徑），拿掉修正就會失敗。**模型寫的測試要做一次這種「拿掉修正再跑」的檢查，才知道它有沒有守住。**

**沒有工具，就沒辦法謊報「跑過了」。** 同期測的 Hermes Agent 讓同一個模型帶整套 harness 自己跑，它把預期結果寫成實際輸出（見 [hermes-agent.md](../repos/hermes-agent.md)）。這裡模型手上沒有工具，凡是「跑過」的都是 Claude 實際執行的，結構上就排除了這種不實。剩下的不實是**編造範例**：README 裡的指令輸出是它想像的，要換成真的跑出來的結果。

**整份改寫的任務，用 diff 檢查最省。** 像「README 只改這五個地方，其他照抄」這種任務，只讀 diff 就好。但還是會有多改的地方：它在一個沒要求動的中文句子裡多加了「使用」兩個字，要改回來。

**翻譯和用語要另外掃一次。** 本機 27B 翻成繁中的品質很好；外部 Qwen4 寫的中文會冒出「服務端、您、臨時資料夾」這種大陸用語，還把 claimed chunks 翻成「已宣稱方塊」。用 grep 掃一遍常見的詞就抓得到。

**審查者不是乾淨的上下文。** 實作者和審查者是不同家族的模型，符合上面「不同家族才有獨立意見」的原則。但規格是 Claude 自己寫的，它審的時候會帶著自己的預設。真正獨立的一關，還是測試和實機執行。

### 什麼適合交出去

| 適合 | 不適合 |
|---|---|
| 範圍明確、能用編譯或測試驗收的程式碼 | 架環境、查奇怪的錯誤（例如 Java 在這個 shell 開不了 socket） |
| 依照設計文件寫的類別、單元測試 | 需要讀很多檔案才能判斷的設計決策 |
| README、release notes、翻譯 | 最後的驗收（實機測試、mutation check） |
| 讀長原始碼後做摘要（Qwen4 35B 讀 23K 的程式碼，大方向對，但有一個關鍵事實答錯，要回頭查證） | 要對外送出的東西，在人看過之前 |

### 外部專案可能有規定

GTNH 從 2026-06 起有 [AI 使用政策](https://github.com/GTNewHorizons/GTNH-Dev-Doc/blob/master/AI_POLICY.md)：
- 送出貢獻的人必須自己完全看懂程式碼。
- 不能有 AI 署名的 commit。
- PR 裡要寫出用了多少 AI。

所以這種分工做出來的東西，如果要送給別的專案，「Claude 審過」不等於可以送出。最後一關還是人。

## 順手整理的：官方 plugin 清單

Anthropic 官方作者的 plugin 相對安全穩定，跟這個主題比較相關的：

- `code-review` / `pr-review-toolkit` — 多 agent code review，有信心分數過濾誤報
- `learning-output-style` — 互動學習模式，關鍵決策點會要求你自己貢獻程式碼，不會整段幫你寫完
- `frontend-design` — 做有質感、不落俗套的前端 UI
- `security-guidance` — 對產出的程式碼做安全掃描（injection／XSS／寫死密鑰等）
- `commit-commands` — commit / push / PR 標準化流程
- `session-report` — 產生本機 session 使用狀況的 HTML 報告
- `pyright-lsp`（Python）、`typescript-lsp`（JS/TS）
- `mcp-server-dev` / `plugin-dev` — 想深入這整個主題可以看

完整清單在 `~/.claude/plugins/marketplaces/claude-plugins-official/.claude-plugin/marketplace.json`，搜尋 `"name": "Anthropic"` 可以撈出全部。

## 之後可以再看的

- 目前的交叉驗證都是**人在中間轉手**（我把 A 的結論貼給 B）。有沒有辦法讓兩邊直接對話、自己收斂到共識，而不是每輪都要我轉述？
- 三個以上的 model 一起審會不會出現「多數決」的錯覺——兩個同家族的 model 犯同樣的錯，看起來卻像是互相佐證
- 「開源模型動手、Claude 審」目前只有一個專案的樣本，而且沒有對照組。下一步是拿同一個任務，比較 Claude 單獨做和交辦出去，在 Claude token、總耗時、找到的 bug 數上差多少
- 把兩種用法疊起來：開源模型動手、Claude 審，最後再請 Codex 用乾淨的上下文審一次，補上「審查者自己寫了規格」的盲點
