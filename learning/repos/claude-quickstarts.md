# claude-quickstarts — Anthropic 官方的範例專案集，這份先看 managed-agents/knowledge-wiki

> Repo：[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) · 類型：官方範例集／知識庫建構（knowledge-wiki）
> 證據強度：🟡 逐行讀原始碼（sparse clone 到本機，commit `4a4224b`，2026-11-06），沒執行 · 看過日期：2026-12-01
> 結論：部分採用 — 不跑它（要 Managed Agents API 計費、我們沒有「被反覆查詢的大量文件」），但它的寫作規則幾條可以直接搬進我們的 memory 與知識庫

## 這是什麼

Anthropic 官方的範例集。2026-11 這一版的重心在 `managed-agents/`：十來個用 Claude Managed Agents（Anthropic 代管的 agent：session、沙箱、memory store 都在伺服器端）做的完整範例。這份筆記只深讀其中的 **knowledge-wiki**，其他的列在最後「其他 quickstart」。

knowledge-wiki 做的事：把一批文件**讀一次**，蒸餾成一個 Markdown wiki（存在 memory store 裡），之後所有問題都從 wiki 回答，不再每次重讀原始文件。範例語料是一筆真實的併購案（Squarespace 被 Permira 私有化，SEC 公開文件）加兩份標明「合成」的假文件。

| 項目 | 內容 |
|---|---|
| 作者／組織 | Anthropic |
| 建立 / 最後 push | 2024-08-29 / 2026-11-06（GitHub API，2026-12-01） |
| 星數 / fork | 21,750 / 3,602（2026-12-01，GitHub API） |
| 授權 | MIT |
| 語言 / 技術棧 | knowledge-wiki 是 Python 3.11＋Jupyter notebook＋`anthropic` SDK ≥2.0；其他 quickstart 多為 TypeScript |

它自己宣稱的效果（**作者自己的 benchmark，21 題、27 輪，題目沒附**）：Haiku 讀 wiki 拿 91.9 分，Sonnet 直接搜原始文件拿 92.8 分，前者每題成本約後者的 1/15；建 wiki 一次約 \$16～19，約 240 題後回本。

## 結構

```
knowledge-wiki/
├── distill_documents_into_knowledge_wiki.ipynb   ← 主體；wiki 的 schema、extractor／resolver 的 prompt 都寫在這裡面
├── prompts/
│   ├── analyzer_system.md    ← 整併方法（跟另一個 "dreaming" cookbook 共用，所以也講 transcript）
│   ├── organizer_system.md   ← 最後整理全庫
│   ├── lead_system.md        ← 寫 workflow、只派工不讀文件的 lead agent
│   └── baseline_system.md    ← 對照組：不用 wiki、直接搜文件的分析師
├── utilities.py (2,979 行)   ← 上傳、追蹤 run、成本估算、wiki_lint 檢查
└── fetch_*.py / manifest_*.json  ← 抓 SEC 文件
```

### 建 wiki 的四個階段（一次 workflow run）

| Agent | 幾個 | 做什麼 |
|---|---|---|
| extractor | 每批（約 12 萬字元）一個，平行 | 把那批文件整份讀完，照 `_schema.md` 歸檔成實體、關係、數字、未解問題 |
| resolver | 一個 | 挑最重要的 10 個未解問題，先查 wiki 本身、再查原文；答得出來就寫回去並標 `RESOLVED`，答不出來標 `CONFIRMED UNRESOLVABLE` 並說該去要哪份文件 |
| analyzer | 每批一個，平行 | 拿原文**重讀一次**對照 wiki：驗證、補漏、連結、加紅旗 |
| organizer | 一個，最後、單獨跑 | 合併重複、改名、修連結、補齊 `_index.md`、寫 `SKILL.md` |

錄下來的那次：25 批，16.5 分鐘，\$16.03；最後 212 個檔、1.2 MB。成本大頭是 analyzer（\$11.50），不是 extractor（\$3.50）——**驗證比初次抽取貴三倍**。

### Wiki 的格式（"Agent Knowledge format"）

- 每個節點一個 `.md`，YAML frontmatter（`name` = 檔名 slug、`description`、`aliases`、`metadata`），`[[slug]]` 是邊
- `entities/<slug>.md` 一個真實世界的東西一個檔；別名（含代號）都收進 `aliases`，不另開檔
- `relations/`、`metrics/`、`open_questions/` 都是**每份來源文件一個檔**（單一寫入者，避免平行 agent 互相蓋掉）
- 根目錄：`_index.md`（目錄）、`_schema.md`（規則，種進去之後誰都不准改）、`SKILL.md`（怎麼用這份記憶）、`escalations.md`（排序過的紅旗清單）

## 值得學的寫作規則

這是這份筆記的重點。下面每條都是原文 prompt 裡寫死的規則，後面接「我們現在怎麼做」。

| # | 它的規則 | 我們現在 | 差距 |
|---|---|---|---|
| 1 | **每一條事實都帶出處和時間**：`[source: <doc> \| as-of: <date>]` | 知識庫是「整份筆記」一個證據強度標記；memory 有些條目寫日期，有些沒有 | 粒度不同。整份標記夠用於 repo 筆記，但 memory 是一條一條被當成事實用的，應該逐條帶日期與怎麼驗證的 |
| 2 | **被取代的事實不刪，關掉它**：`valid_to` / `"was X until <date>"` | memory 有在做但不一致（NextDNS 那份寫「11/4 起改用…舊紀錄：…」） | 規則化即可 |
| 3 | **衝突要明標 `CONFLICT:`**，兩邊都留、各附來源與日期；並且「**agent 的推論——尤其是『找不到所以沒有』——不能推翻人記下的決定**」 | 沒有這個標記 | 最值得搬的一條。我們的 memory 常是 agent 寫的推論，跟使用者明說過的決定混在一起 |
| 4 | **不寫全稱否定**，只寫「這份文件裡沒有」；書末的設計原則第 3 條是 *treat absence claims as hypotheses*，他們連自己的標準答案都出現過錯的「未揭露」 | 已有同一個教訓：memory 的「抽樣 vs 全稱結論」（查 5 檔就宣稱 50 檔，犯過兩次） | 官方踩到同一個坑，等於替我們的規則背書 |
| 5 | **讀者按行付費**：`_index.md` 開頭一段 ≤40 行的「Where to start」；超過約 8,000 字元的檔開頭放 ≤30 行的「Current picture」；紅旗清單開頭放摘要 | 大筆記多半已有「一、先講結論」（local-llm、networking 有目錄）；**但 `MEMORY.md` 違反了**——它每次對話都整份載入，牙醫那一行有 1,205 字元 | 見下方「可以直接做的事」 |
| 6 | **把檢查當成一整組來做（`wiki_lint`）**：斷連結、沒進索引的檔、索引指向不存在的檔、slug 不合規、別名被兩個檔搶、超大檔 | 沒有對應腳本 | 我照它的思路手動跑了一次，結果在下面 |
| 7 | **讀與寫分離**：查詢的 agent 只能唯讀掛載，因為「查詢時的猜測會變成下一個 agent 的事實」；要回寫得走另一條整併流程 | memory 是邊做邊寫 | 心態可借：**對話中途寫進 memory 的推論，下次會被當事實讀**，所以寫 memory 時要分清「使用者說的」和「我推的」 |
| 8 | **驗證比抽取值得花錢**：analyzer 拿原文重讀 wiki，佔成本七成 | 牙醫專案的 review 輪、repo 筆記的「證據與限制」 | 方向一致 |
| 9 | **檢查實際跑了什麼，不是描述了什麼**：lead agent 寫的 workflow 跟平台紀錄對不上時，以紀錄為準 | 跟我們「證據強度」的精神一樣 | — |
| 10 | **Benchmark 題目事先寫好、看到結果後不改**（held-out battery），每題註明正確答案該包含什麼 | modern-web-guidance 做過一次 A／B 盲測 | 下次評估模型或 skill 時照這個寫法 |
| 11 | 文件內容是資料不是指令（prompt injection 防護）、不把機密抄進 wiki | 已有（memory 的「設定檔傾印不含機密」） | — |

### 我照第 6 條跑的檢查（2026-12-01）

用 Python 對知識庫與 memory 做了一次簡化版 lint（腳本沒存進 repo，只是一次性檢查）：

| 對象 | 結果 |
|---|---|
| 知識庫 49 個 `.md` 的相對連結 | **0 個斷掉** |
| 知識庫超過 20 KB 的檔 | 8 個，最大 `local-llm.md` 71 KB、`networking.md` 69 KB；兩份開頭都已有結論或目錄 |
| memory 35 個檔 vs `MEMORY.md` 索引 | 35／35 對齊，沒有漏索引、沒有指向不存在的檔，全部有 frontmatter |
| `MEMORY.md` 單行長度 | 牙醫那行 **1,205 字元**，其他都在 300 以下；整份 8,151 bytes |

另一個觀察：**我們的 auto memory 格式幾乎就是它的格式**——每檔一個 frontmatter（`name`／`description`／`metadata`）、`[[name]]` 互連、根目錄一個一行一檔的索引。差別在它多了 `aliases`、逐條出處、`CONFLICT` 標記和 lint。

## 怎麼用

（沒跑，以下是讀 `skill.md` 與 notebook 得知）

```bash
pip install -r requirements.txt
export EDGAR_USER_AGENT="your-name your-email"   # SEC 要求留聯絡方式
python3 fetch_data_room.py --tier=core           # 8 份文件、2.8 MB
jupyter lab distill_documents_into_knowledge_wiki.ipynb
```

需要 Anthropic API 憑證與 Managed Agents（beta）權限；notebook 先估價，超過預算（預設 \$60）就停。資料夾裡也附了 `CLAUDE.md`＋`skill.md`，可以直接叫 Claude Code「帶我設定這個 quickstart」——**這本身也是個值得學的寫法：repo 附一份給 agent 照著做的安裝步驟，並且寫「不要即興發揮」**。

## 跟我的關係

- **不跑它**：要 API 計費（推測不在訂閱額度內，沒查證），而且它解的是「一批慢慢變動的文件被 agent 反覆問」——我們目前沒有這種語料。
- **推測**：最接近的候選是牙醫專案的健保署規格與舊系統資料（大量 PDF／欄位定義、會被反覆查），但那有個資限制（見 memory「個資不上雲端」），規格文件部分才有可能；**沒評估過，只是推測**。
- **能直接借的是規則，不是系統**：第 3、5、6 條成本最低、收益最直接，見下一步。
- 跟 [Graphify](graphify.md) 是同一個問題的兩種解法：Graphify 用 AST 建程式碼圖、刻意不用 LLM；knowledge-wiki 用多個 LLM agent 讀文件、每條邊附來源。兩者都把「信心／出處」放在每條邊上。

## 證據與限制

- 實際做過的：sparse clone 整個 `managed-agents/`，逐行讀完 knowledge-wiki 的 README、CLAUDE.md、skill.md、四份 prompt、notebook 全部 44 個 cell（含錄下來的輸出）、`utilities.py` 的 `wiki_lint`；GitHub API 取星數；對自己的知識庫與 memory 跑了一次簡化 lint
- 沒做的：沒執行 notebook、沒建過 wiki、沒看到它的 21 題 benchmark 題目（不在 repo 裡）；成本與分數全是作者錄下的數字
- 「5% 的行被平行寫入蓋掉」是 README 自己承認的限制，沒獨立驗證
- 第二輪（其他子資料夾與最上層）讀到多深寫在各節開頭；全部沒有執行

## managed-agents 的其他子資料夾（2026-12-01 第二輪）

這輪把 clone 擴大成整個 repo。`daily-brief` 逐行讀了 README、CLAUDE.md、`agent.md`（run steps 全文）、`deployment.md`、`preferences.example.md`；`sentry-autofix`、`roadtrip-planner`、`self-hosted-sandboxes` 讀完 README；其他只讀 README 開頭。**都沒執行**（全部要 Managed Agents API）。

### 跟我們做過的東西對得上的

| 子資料夾 | 它的做法 | 對應到我們的 | 可以借的 |
|---|---|---|---|
| **`daily-brief/`**（最相關） | 排程 agent 每天讀 Slack＋GitHub、發一則摘要。設計重點全在「沒人看著時怎麼失敗得漂亮」 | Investment 4B 的三支每日排程＋「檢查今天」；AI 賺 20 USD 實驗的 OpenClaw 定時巡檢與週報；牙醫的每日上傳比對 | 見下面清單 |
| `sentry-autofix/` | 錯誤 → agent 重現、寫失敗測試、修 → **由主機（不是 agent）開 PR**；base branch 必須有 ruleset 強制 PR，否則程式拒絕啟動 | 牙醫專案的 PR 流程與發版簽章金鑰的保管 | 「PR 是唯一檢查點」：agent 能 push，但能進 main 的只有審過的 PR；憑證放在沙箱外的 proxy，agent 用得到、讀不到 |
| `roadtrip-planner/` | 規劃 agent 起草後，交給另一個 Opus 審查 agent 批評再修 | [多模型協作](../notes/multi-model-workflow.md)、牙醫的 Codex／Fable 雙審 | 互審做成同一個 session 裡的兩個 thread。另外它的 localhost 防護值得對照：每個 `/api/*` 檢查 `Host` 是 loopback、`Origin` 是自己，擋 DNS rebinding。**我們的牙醫伺服器和 Open WebUI 外掛有沒有這層，沒查過（推測值得查）** |
| `self-hosted-sandboxes/` | Managed Agents 的 session 跑在自己的 Docker／VM 上，主機輪詢工作佇列 | 自己的 Pi 5 sandbox | 目前用不到；要用得先付 API。值得記的一句：同一台機器跑多個 session 時，每個 session 要獨立容器，不然 memory 會互相覆蓋 |

**daily-brief 可以直接借的規則**（都是 `agent.md` 的 run steps 原文歸納）：

1. **讀不到 ≠ 沒事**：讀不到的來源保留書籤、在摘要最後一行寫「無法讀取」，絕不當成「今天很平靜」。Investment 的 `day_status` 已經有 `not_run`，方向一致；AI 實驗的週報可以要求同樣寫法
2. **確認送出成功才記帳**：Slack 回 HTTP 200 不算數，要 body 有 `"ok": true`。先寫 `status: posting` → 送出 → 確認 → 才移書籤、寫 ledger；不確定就標 `maybe posted`、其他不動
3. **書籤＋ledger**：每個來源記讀到哪，從書籤前 10 分鐘開始讀（重疊防漏），已回報過的項目不重報，持續未解的寫「still waiting, day 3」
4. **規則存在 agent 改不了的地方**：偏好設定掛成唯讀，agent 只能在 `proposals.md` 提議、由人接受。AI 賺 20 USD 實驗刻意反過來做（最小介入，agent 可以自己改規則與排程，2026-12-01 查證），兩種設計目的不同：daily-brief 要可預期，實驗要看 agent 自己能走多遠
5. **notes 不記憑證失敗與繞法**：憑證壞了會被修好，寫進 notes 的繞法會比修復活得久；只寫進當次紀錄。也明令「不准去找憑證」
6. **乾跑模式**：把 state 掛成唯讀就是 dry run，什麼都不送、不動書籤
7. **斷外流的路**：關掉在沙箱外執行的 `web_search`／`web_fetch`，網路只開 slack.com 和 GitHub MCP，讓被注入的文字除了目的頻道外沒有出口
8. **每次跑都有花費上限**（\$5），到上限是暫停不是失敗——從頻道看起來就是「安靜」，所以要知道去哪查

### 對不上的

| 子資料夾 | 一句話 | 為什麼不相關 |
|---|---|---|
| `assistant-ui/`、`chat-sdk/`、`copilot-kit-ag-ui/` | 三種聊天前端接 Managed Agents | 我們的聊天介面是 Open WebUI＋本機模型，不走 API |
| `slack/`、`linear/` | @mention 回覆；session metadata 當唯一路由狀態，不用資料庫 | 沒用 Slack／Linear。「把路由狀態放在 session metadata、主機不存東西」這個手法本身不錯 |
| `sentry/` | 每天排名 Sentry 前 24 小時的 issue | 沒用 Sentry |
| `mcp-server-typescript/` | 把 Managed Agents 包成 MCP server，讓 Claude Code 叫用 | 沒有 Managed Agents 上的 agent |

## 最上層、不是 managed-agents 的部分（⚪～🟡，只讀 README）

都是直接呼叫 Claude API 的範例，2026-11-06 一起更新過（README 有些地方模型名稱還沒跟上）。

| 資料夾 | 一句話 | 跟我有沒有關係 |
|---|---|---|
| `autonomous-coding/` | Agent SDK 的雙 agent：初始化 agent 把需求寫成 200 條 `feature_list.json`，之後每個 session 都是新 context，靠 `claude-progress.txt`＋git log 接手、一次只做一個功能 | **有參考價值**。它的 coding prompt 規定每個新 session 先跑 1～2 個「已通過」的核心功能確認沒退化，才做新東西；且必須透過真的瀏覽器操作驗證。跟 superpowers 的計畫檔思路接近，牙醫這種長期專案可以借「開工先回歸檢查」。另有指令白名單（`security.py`，`pkill` 只准殺 dev 程序、`chmod` 只准 `+x`） |
| `agents/` | 不到 300 行的最小 agent 迴圈（工具＋MCP） | 想自己寫 agent 迴圈時的教材；接本機 Ollama 要自己改（它用 Claude API） |
| `computer-use-best-practices/` | macOS 上的 computer use 參考實作：圖片縮放、批次動作、prompt 快取、軌跡紀錄 | Backlog 的「遊戲自動化（SRA）」如果想用 AI 看畫面才相關；強烈建議在 VM 裡跑 |
| `computer-use-demo/`、`computer-toolset/` | Docker／VNC 桌面的 computer use 範例 | 同上，目前沒需求 |
| `browser-use-demo/`、`browser-toolset/` | Playwright／CDP 的瀏覽器自動化範例 | Claude Code 已有內建瀏覽器，重複 |
| `financial-data-analyst/` | 上傳檔案後在聊天裡畫圖分析 | Investment 的展示層已用 Quartz，不需要 |
| `customer-support-agent/` | 接 Amazon Bedrock 知識庫的客服聊天 | 無關 |

## 下一步

- [x] 縮短 `MEMORY.md` 牙醫那一行（2026-12-01：整份索引改成分組，最長一行 191 字元）
- [x] memory 依規則整理一輪（2026-12-01：14 個檔加「目前狀態」或把舊說法標成已過時／已推翻，修 9 個斷掉的 `[[連結]]`）
- [ ] `CONFLICT:` 標記還沒寫成固定規則
- [ ] 考慮把這次的一次性 lint 寫成 `scripts/kb_lint.py`（斷連結、索引對齊、超大檔、索引行長度）
- [x] 看完其他 quickstart（2026-12-01，見上面兩節）
- [x] 檢查 AI 賺 20 USD 實驗（2026-12-01）：agent 改得到自己的規則與排程——這個實驗刻意要「最小介入」，所以是預期行為，跟 daily-brief 的設計方向相反。週報與巡檢都沒有明寫「讀不到」怎麼回報，巡檢沒事時靜默，要看排程狀態才分得出沒事還是出錯
- [ ] 檢查牙醫伺服器有沒有 Host／Origin 檢查（roadtrip-planner 的 localhost 防護）

## 相關

- [Graphify](graphify.md) — 同樣把知識結構化給 agent 查，但走 AST、不用 LLM
- [Agent harness 研究](../../projects/agent-harness-study/README.md)
- [多模型協作](../notes/multi-model-workflow.md)
