# 手機遠端與 Open WebUI — 在 iPhone 上用桌機的模型，也分享給家人

> 狀態：使用中（2026-11-27 起；11-29 後端從 LM Studio 換成 Ollama；12-08 從 local-llm.md 拆出來）
> 總覽：[local-ai.md](local-ai.md)　模型本身：[local-llm.md](local-llm.md)

目標：在 iPhone 上選桌機的模型、自動載入、聊天，還能遠端開關伺服器。不經過任何第三方通訊軟體，也不用另外註冊帳號。

**現況（12-08）：** Open WebUI 0.13.5（`D:\LocalAI\open-webui`）只接 Ollama（`127.0.0.1:11434`），OpenAI 相容連線關閉。家人 2 個帳號。模型清單：Qwen3.8 27B（主力）、Qwen4 35B（長文件）、Qwen3.5 9B、Gemma 4 26B、Qwen3.8 27B Heretic，前四個有繁中系統提示。網路搜尋用 Tavily。下面 11-27～11-29 寫到 LM Studio 的地方是當時的做法，保留當紀錄。


目標：在 iPhone 上選桌機的模型、自動載入、聊天，還能遠端開關伺服器。不經過任何第三方通訊軟體，也不用另外註冊帳號。

## 架構

```
iPhone Safari
   │  Tailscale（加密、點對點）
   ▼
桌機 Open WebUI（0.0.0.0:8080，防火牆只放行 Tailscale 網段）
   │  本機
   ▼
Ollama 伺服器（只聽 127.0.0.1:11434）
   │  有請求就自動載入，閒置 5 分鐘自動卸載
   ▼
顯示卡（＋系統記憶體）上的模型
```

**模型伺服器本身不對外開放**，只有 Open WebUI 對外，而且有帳號登入。（11-27～11-29 中間那層是 LM Studio Model Server，127.0.0.1:1234，閒置 60 分鐘卸載。）

## 日常操作

- Open WebUI 由右下角系統匣圖示管理：綠＝都在跑，黃＝Ollama 伺服器沒開，紅＝網頁沒跑。右鍵可以開關 Ollama 伺服器、卸載模型、重新啟動。開機不會自動啟動，要用時雙擊桌面的 `Start Open WebUI.bat`（先確認 Tailscale 連線，再開 Ollama 伺服器和系統匣圖示，全程不跳視窗）；不用時從圖示選「結束」。LM Studio 跟這套無關，想開就自己開
- **Windows 版 Tailscale 的服務開著不代表有連線**：介面程式 `tailscale-ipn.exe` 沒在跑時，`tailscale status` 的 `BackendState` 是 `NoState`、離線，手機連不進來（沒開「無人值守模式」時就是這樣）。bat 會先跑一支檢查腳本：服務沒開就啟動 → 介面程式沒開就開 → 等 `BackendState` 變成 `Running` **而且** `tailscale ip -4` 拿得到位址（剛啟動的一瞬間狀態會先是 Running，但還沒有 IP）；如果是使用者按過中斷連線（`Stopped`）就執行一次 `tailscale up`；`NeedsLogin` 則提示去登入
- **從 PowerShell 用 `Start-Process` 開 `tailscale-ipn.exe` 會跳出主控台視窗**，裡面是它的運作紀錄。那個視窗就是介面程式本身，關掉 Tailscale 就斷線。改成 `Start-Process explorer.exe -ArgumentList '"...\tailscale-ipn.exe"'`，讓檔案總管去開，跟從開始功能表點開一樣，上層程序是 `explorer.exe`，沒有主控台
- 紀錄裡的「the tray icon is hidden by the system settings」只是圖示被收進右下角的「^」，不是錯誤
- 從 Ollama 的一個大模型切到另一個（尤其 27B → Qwen4），第一次偶爾會出錯（`CUDA error: shared object initialization failed`），再送一次就好

## 三種做法的比較

| 做法 | 優點 | 缺點 |
|---|---|---|
| LM Link＋官方 Locally App | 介面最整合，可遠端載入和卸載 | 要 LM Studio 帳號，預覽版要申請 |
| Tailscale＋手機聊天 App | 桌機不用多裝東西 | LM Studio 要對外開放，App 功能看各家 |
| **Tailscale＋Open WebUI（採用）** | 有帳號登入、功能最多、可寫外掛 | 桌機多一個 3.5 GB 的程式 |

LM Link 是 LM Studio 和 Tailscale 合作做的，已經有 Tailscale 的話，自己架就能做到大部分功能。

## 安裝（Windows、Claude 桌面版的 shell）

- 全部放在 D 槽：`uv venv --python 3.11` 建虛擬環境，再 `uv pip install open-webui`。用 `UV_PYTHON_INSTALL_DIR`、`UV_CACHE_DIR` 把 Python 和快取也指到 D 槽，避開 MSIX 對 AppData 的導向問題
- 啟動腳本（`start-openwebui.ps1`）設定的環境變數：`DATA_DIR`（資料放 D 槽）、`OLLAMA_BASE_URL=http://127.0.0.1:11434`、`ENABLE_OPENAI_API=false`、`HF_HOME`（它附帶的小模型下載到 D 槽）、關掉使用統計的 `ANONYMIZED_TELEMETRY=false`、`DO_NOT_TRACK=true`，以及管理員看不看得到別人對話的兩個開關（見下面「帳號與隱私」）。LM Studio 時期是 `OPENAI_API_BASE_URL=http://127.0.0.1:1234/v1`＋`ENABLE_OLLAMA_API=false`，那兩行還留在腳本裡註解掉
- **連線設定第一次啟動後就存進資料庫**（`config` 表的 `ollama.*`、`openai.*`），之後改環境變數不一定有用，要改資料庫
- **0.13.5 的 bug**：`utils\machines\managed.py` 寫死了 `dir='/tmp'`，Windows 會解讀成「目前磁碟根目錄\tmp」，資料夾不存在就啟動失敗。解法是啟動腳本先 `Set-Location` 到 D 槽並建立 `D:\tmp`，不去改它的程式碼，以免更新時被蓋掉
  - 每次啟動會在 `D:\tmp` 留一個空的 `open-webui-xxxx`（強制結束時不會清掉），不佔空間
  - 上游已知（open-webui/open-webui#35075、#35078），修正 PR #35077 於 11-25 併進 dev 分支：`/tmp` 存在才用，否則用系統暫存資料夾。12-01 時還沒發布
  - **升級到修正版之後，要拿掉啟動腳本建 `D:\tmp` 的那幾行並刪掉 `D:\tmp`**，否則它看到 `D:\tmp` 存在還是會繼續用
- 不要從 Claude 的 shell 直接啟動長期執行的程式（會跑在套件裡），改用排程工作

## 系統設定（都可以還原）

| 項目 | 設定 |
|---|---|
| 防火牆 | 新增輸入規則：TCP 8080，遠端位址只限 `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48`（Tailscale 的 IPv4 和 IPv6 網段） |
| Tailscale 服務 | 從手動改成自動，重開機才連得進來 |
| ~~排程工作 1、2~~ | 11-27 一度設成登入時自動啟動伺服器和 Open WebUI，後來改成手動：先 `Export-ScheduledTask` 匯出成 XML（放在 `D:\LocalAI\open-webui\scheduled-tasks\`，附 README 寫怎麼用 `Register-ScheduledTask -Xml` 匯回）再刪掉 |

**現在的啟動方式**：雙擊桌面的 bat，依序 Tailscale 檢查 → `start-ollama.ps1`（不開視窗） → `wscript tray.vbs`（系統匣圖示，由它帶起 Open WebUI）。從檔案總管雙擊的 bat 本來就跑在使用者環境，不需要排程工作。LM Studio 啟動流程那段曲折，寫在[local-llm.md](local-llm.md) 第十節。

**系統匣圖示**：一開始排程工作直接跑 `powershell -WindowStyle Hidden`，但 Windows 11 預設用 Windows 終端機開 PowerShell，會忽略隱藏設定，視窗跑出來，一不小心關掉就等於關掉 Open WebUI。改成一支 PowerShell 的 NotifyIcon 小程式：

- 用 `ProcessStartInfo` 的 `CreateNoWindow` 在背景啟動 Open WebUI，結束時用 `taskkill /T` 連子程序一起停
- 圖示顏色：綠＝兩個都在跑，黃＝網頁在但模型伺服器沒開，紅＝網頁沒在跑；每 10 秒檢查一次連接埠（11-29 起檢查的是 Ollama 的 11434）
- 右鍵選單：開啟網頁、重新啟動、Ollama 伺服器開／關、卸載模型、結束
- 由一個 `.vbs` 啟動，才不會閃出主控台視窗。**`.vbs` 只能寫英文**：wscript 會用系統的 ANSI 編碼（繁中是 Big5）讀檔，UTF-8 的中文註解會把下一行吃掉，整支腳本靜靜地失敗

手機要用完整的 MagicDNS 名稱 `http://<電腦名>.<tailnet>.ts.net:8080`。短名稱在桌機上測試時會逾時，可能是先選到了沒開放的 IPv6 位址。

## 遠端開關伺服器：用外掛偽裝成一個模型

Model Server 關掉之後，手機就叫不醒它。但 Open WebUI 本身一直開著，而且跑在桌機上，所以可以讓它代替我們執行 `lms` 指令。

Open WebUI 的 Function（Pipe 類型）是一段 Python，可以偽裝成模型出現在選單裡。寫了一個「⚙️ LM Studio 控制」，在對話框輸入指令：

| 指令 | 執行 |
|---|---|
| 開 | `lms server start --bind 127.0.0.1 -p 1234` |
| 關 | `lms unload --all`，再 `lms server stop`（打遊戲前用） |
| 卸載 | `lms unload --all` |
| 狀態 | `lms server status`＋`lms ps` |

設計原則：只接受固定的幾個字，其他輸入只回說明，不執行任意指令；`__user__["role"] != "admin"` 就拒絕。

（11-29 起改名「⚙️ 伺服器控制」，改成控制 Ollama：開／關交給 `start-ollama.ps1`、`stop-ollama.ps1 -StopServer`，卸載是對每個載入的模型送 `keep_alive: 0`，狀態直接問 `/api/ps`。上表是 LM Studio 時期的版本。）

安裝方式有兩種：

- 管理員控制台 → Functions → ＋ 貼上程式碼，再把開關打開
- **不用登入，直接寫進資料庫**：停掉 Open WebUI，用它自己的 Python 模組照「新增外掛」的流程做（`replace_imports` → `load_function_module_by_id` → `Functions.insert_new_function` → `update_function_by_id` 設 `is_active`／`is_global`）。坑：不是用 `open-webui serve` 啟動時，要自己給 `WEBUI_SECRET_KEY`（讀 `.webui_secret_key` 檔，別印出來）和 `FRONTEND_BUILD_DIR`（指到 `site-packages\open_webui\frontend`），否則會報錯。重建資料後重裝外掛就靠這支腳本

實測：狀態 → 卸載 → 關 → 狀態 → 開，五個指令都正確，Open WebUI 的執行紀錄在「關」和「開」之間出現了三次連不到 1234 埠，可以交叉證明伺服器真的有關。

## 一鍵關閉思考：Filter 外掛

Open WebUI 沒有像 Claude、ChatGPT 那樣的思考開關。社群找得到的外掛不適用：有的改 `chat_template_kwargs`（實測 LM Studio 不吃），有的是給 GPT-5 用的。

自己寫了一個約 30 行的 Filter：`self.toggle = True` 讓輸入框的 ＋ 選單出現開關，開關打開時 Open WebUI 才會呼叫 `inlet()`，在請求裡加上 `reasoning_effort: "none"`。Open WebUI 會把這個參數原樣轉給 LM Studio。要在 Functions 列表把它設成 Global，或在模型設定裡個別勾選，開關才會出現。

實測：同一句「台北天氣如何」，開關關著時回答帶思考區塊，打開時沒有。LM Studio 的紀錄裡，打開那次的請求確實帶了 `"reasoning_effort": "none"`。背景任務（標題、建議問題）不會套用這個開關。改接 Ollama 後要多設 `think: false`，見 [local-llm.md](local-llm.md) 第十節。

**0.3.0（12-08）：思考關時順便換取樣參數。** 實測 Qwen3.8 27B 繁中 30 題，思考關＋Modelfile 參數（溫度 1.0）有 15/30 夾簡體或英文，換成 Qwen 建議的不思考參數（溫度 0.7、top_p 0.8、top_k 20）變 0/30。開思考時三種參數都是 5～8/30（差異在雜訊內），所以只在開關打開時改：`inlet()` 把三個值寫進 `options`（Open WebUI 轉 Ollama 時 `options` 原樣帶過去，看 `utils/payload.py` 確認過），三個值是 Valves，可以在介面上改。presence_penalty 不動，維持各模型 Modelfile 的值（Qwen4 開到 1.5 會冒出整句英文）。程式在 `D:\LocalAI\open-webui\functions\fast_mode_toggle.py`，用 `run-db-script.ps1 install-functions.py --update` 更新進資料庫（見最後一節）。

## 背景任務

Open WebUI 每次回答完，會在背景再叫模型做幾件事。預設值（管理員控制台 → 設定 → 介面可以各自開關）：

| 背景任務 | 預設 |
|---|---|
| 建議的後續問題（Follow-up） | 開，最花時間 |
| 標題（Title） | 開 |
| 標籤（Tags） | 開 |
| 自動補完（Autocomplete） | 關 |
| 搜尋或文件問答的查詢產生 | 開，用到那兩個功能時才觸發 |

不會拖慢當下這次的回答，但會佔住顯示卡：開著思考的 9B 光是「預測 3～5 個後續問題」就想了將近 2000 token、20 幾秒，這段時間送下一句就會互相分速度。快速模式開關也不會套用到背景任務。

可以另外指定「任務模型」，但 **16 GB 顯示卡不要指定另一個模型**：兩個模型放不下，伺服器會在聊天模型和任務模型之間來回卸載、載入（LM Studio、Ollama 都一樣），每次都要等 10 秒以上，反而更慢。在這台電腦上，比較好的做法是關掉用不到的背景任務。

## 帳號與隱私

- 第一個註冊的帳號自動成為管理員，**新版會自動關閉開放註冊**，以後加人要由管理員手動新增
- email 只是登入名稱，不會寄驗證信，可以用假的
- 每個人的聊天列表**只顯示自己的對話**，管理員也一樣，不會混在一起
- 但管理員預設可以從後台看別人的聊天。用 `ENABLE_ADMIN_CHAT_ACCESS=false`、`ENABLE_ADMIN_EXPORT=false` 關掉（目前採用，不另開管理員帳號，自己的帳號就是管理員）。這兩個只吃環境變數，Open WebUI 啟動時才讀。11-30 改成用 `set-admin-access.ps1 -Chat on|off -Export on|off` 切換：值存在 `admin-access.json`，啟動腳本從這裡讀，切換後自動重開 Open WebUI；檔案不見時一律當成關閉
- **不要設 `BYPASS_ADMIN_ACCESS_CONTROL=false`**：它跟聊天隱私無關，而是讓管理員也要通過「模型存取權限」檢查。LM Studio 的模型和外掛偽裝的模型都沒有在模型清單登錄，檢查會失敗，結果管理員選什麼模型都是「Model not found」（紀錄裡是 `reason=model_unregistered`）
- 網頁擋不住有電腦權限的人：資料在 `data\webui.db`，是**沒加密的 SQLite**（對話在 `chat_message` 資料表）。LM Studio 時期它的伺服器紀錄也會記下對話內容；Ollama 不會（12-08 驗證，見下一節最後）。開放給家人時要跟他們說清楚
- Claude 幫忙查資料庫時，一律先篩管理員自己的 `user_id`，家人的對話連標題都不列
- 備份就是複製整個 `data` 資料夾；忘記密碼只能刪掉 `webui.db` 重來

## 臨時對話和刪除，到底留下什麼

實測方法：傳一句特定的話，再到各處搜尋。

**臨時對話**（Temporary Chat）：

| 位置 | 有沒有留下 |
|---|---|
| `webui.db` 所有資料表 | 沒有。前端用 `local:` 開頭的 ID，不送去存檔；伺服器只在記憶體記「這個臨時對話屬於誰」，24 小時後清掉 |
| `open-webui.log` | 沒有，只記「幾點有一個請求」 |
| LM Studio 伺服器紀錄 | **有**，請求和回答的內容都在 |

而且 Open WebUI 每次回答完，會在背景再叫模型產生建議問題、標題、標籤，這些背景請求也帶著對話內容。所以臨時對話的一句話，在 LM Studio 紀錄裡出現了 3 次。

**在網頁上刪除對話**：

| 位置 | 有沒有留下 |
|---|---|
| 資料表（正常查詢） | 沒有，真的刪了 |
| `webui.db` 主檔的原始位元組 | 沒有 |
| `webui.db-wal` | **有**（那句話出現 26 次） |
| LM Studio 伺服器紀錄 | **有** |

原因：SQLite 的 WAL 模式寫入時先記在 `-wal` 檔，修改前的舊版本頁面會留在裡面，等 checkpoint 把 WAL 整理回主檔、再被覆寫才會消失。整理回主檔後，刪掉的資料所在的頁面也只是標成「可重複使用」（freelist），不一定立刻清空。要真的清乾淨：停掉 Open WebUI → 對資料庫 `VACUUM` → 刪 LM Studio 的 `server-logs` → 重新啟動。

給家人的說法：網頁上刪掉的對話任何人登入都看不到，但電腦上的檔案可能還會殘留一段時間，要完全清掉需要另外清理。

11-30 實際做了一次：刪掉 6 段測試對話後，資料表裡已經查不到，但直接搜尋檔案的位元組，`webui.db` 還找得到 9 次、`webui.db-wal` 11 次。停掉 Open WebUI，執行 `PRAGMA wal_checkpoint(TRUNCATE)` 再 `VACUUM`，主檔變成 0 次、WAL 檔消失。換成 Ollama 之後沒有 LM Studio 的 `server-logs` 要清；Ollama 的記錄檔不會寫對話內容（`OLLAMA_DEBUG_LOG_REQUESTS:false`），向量資料庫裡也沒有。**最容易漏掉的是自己做的備份**：刪除之前備份的檔案還完整保留著那些對話。

（以上是 LM Studio 時期測的。**12-08 驗證 Ollama**：12-06～12-08 送過很多次含「奇異果飛船 4127」的請求，在 12 MB 的 `D:\LocalAI\ollama\ollama-serve.log` 裡搜「奇異果飛船」0 筆，「4127」的 3 筆都是 MTP 統計數字；啟動參數也寫著 `OLLAMA_DEBUG_LOG_REQUESTS:false`。所以改用 Ollama 後，模型伺服器的紀錄不含對話內容，要清的只剩資料庫和自己的備份。）

## 分享給家人：Tailscale 只分享一台、只開一個連接埠

- 用 Tailscale 的「分享裝置」（Machines → 桌機 → Share），只把桌機分享給家人自己的 Tailscale 帳號。他們看不到你其他的裝置。不要用「Edit ACL tags」，加 tag 會改變裝置的擁有者，這裡用不到
- **預設規則是 `{"src": ["*"], "dst": ["*"], "ip": ["*"]}`，`*` 包含被分享的人**，所以他們能連到桌機所有對 Tailscale 開放的連接埠。實際檢查發現桌機的 139 埠（NetBIOS）有在監聽 Tailscale 位址
- 改成新版的 `grants` 寫法：

```jsonc
{
	"hosts": {
		"desktop":    "100.x.x.x",                  // 桌機的 Tailscale IPv4
		"desktop-v6": "fd7a:115c:a1e0::xxxx:xxxx",  // IPv6 也要加，不然手機走 IPv6 會被擋
	},
	"grants": [
		// 自己的裝置維持全部互通
		{"src": ["autogroup:member"], "dst": ["*"], "ip": ["*"]},
		// 被分享的人只能連 Open WebUI
		{"src": ["autogroup:shared"], "dst": ["desktop", "desktop-v6"], "ip": ["tcp:8080"]},
	],
}
```

- 改之前把原本的規則另存一份，改壞了整份貼回去就能還原
- **模型預設只有管理員看得到**：家人用一般使用者帳號登入後，模型選單是空的。資料庫裡沒有任何模型存取設定（`access_grant` 是 0 筆）時就是這樣。要在 Admin Panel → Settings → Models → 編輯模型 → Visibility 選 Public（等於加一筆 `user:* read` 的權限），或用 Open WebUI 自己的 `Models.insert_new_model` 寫進去。LM Studio 控制外掛維持私人
- Open WebUI 帳號由管理員手動建立；系統提示詞要設在**管理員控制台 → 設定 → 模型**（模型層級，全家套用），個人設定裡的系統提示詞只對自己有效。LM Studio 介面上的系統提示詞對 API 請求沒有作用
- iOS「加入主畫面」時可以直接改名稱，不用動 Open WebUI 的檔案。圖示要換就得改它的靜態檔案，授權允許（50 人以下），但每次更新都會被蓋掉

## 內建工具會吃掉上下文（11-30）

問模型「what tools and permission do you have」，三個模型都列出一長串：知識庫、記憶、筆記、行事曆、排程、Skill、自訂工具……這些**不是模型的能力，是 Open WebUI 的內建工具**，每次送出時把工具說明一起附上，模型照著唸而已。Gemma 還多說了「可以執行 Python」，清單上其實沒有。

代價：一句短短的問題，實際送進去的是 **Qwen 約 7,400 token、Gemma 約 6,400**（分詞方式不同），幾乎都是工具說明。上下文設 12,288，等於開口就用掉一半以上。

Open WebUI 的設定沒有接任何 MCP、沒有自訂工具和 Skill，全是內建的。內建工具分 20 多類，每個模型都可以單獨開關（Admin Panel > Settings > Models > 編輯 > Builtin Tools，存在 `model.meta.builtinTools`），程式裡沒設定的類別都**預設開啟**。做法：用 `D:\LocalAI\open-webui\set-builtin-tools.py` 直接改資料庫（Open WebUI 要先停），每個模型都只留：

| 留下 | 原因 |
|---|---|
| 時間 | 兩個小工具，模型不知道今天幾號 |
| 附加檔案 | 只有對話裡附了檔案才出現，平常不佔 |
| 網路搜尋 | 結果 3 筆，避免把上下文塞滿。一開始接 DuckDuckGo（不用帳號、金鑰），11-30 起改 Tavily（見下面） |

其他（記憶、筆記、知識庫、對話紀錄、使用者、行事曆、排程、Skill、自訂工具、任務清單、程式執行、`ask_user`…）全關，要用再打開。

結果：同一句短問題，送進去的從 **約 7,400 token 降到 582**。

**注意：`set-builtin-tools.py` 不能隨便重跑。** 它會把**所有**模型的工具設定重寫，還會把搜尋引擎設回 DuckDuckGo，蓋掉 Tavily。新增單一模型要用只改那個模型的腳本（例如 `add-qwen4.py`，見最後一節）。

坑：改完問「今天台北天氣如何」，模型說「沒有查詢天氣的工具」。原因是網路搜尋工具要同時符合五個條件才會給模型：這一類工具開著、全域搜尋開著、模型的能力允許、**這段對話的 Web Search 按鈕是打開的**、使用者有權限。第四個預設是關的，要每段對話手動打開。解法是在模型設定加 `defaultFeatureIds: ["web_search"]`（介面上叫 Default Features），讓新對話預設就打開。

改完重問（Qwen3.8 27B），它自己跑了一輪 9 次工具呼叫，很像小型 agent：
1. `search_web` 搜了 3 次。DuckDuckGo 回傳的多半是新聞、YouTube、別的縣市，日期也混在一起，它自己判斷「結果不好」
2. `fetch_url` 猜了兩個中央氣象署的網址，**都是自己編的，兩個都 404**；weather.com 抓回空白
3. 想到 Open-Meteo 的免費 API，自己組好經緯度和參數去抓，成功拿到當天最高 25.6°C、最低 14.2°C、降雨機率 0%、天氣代碼 1（大致晴朗）
4. `get_current_timestamp` 確認今天是 11/30

最後的回答數字跟 API 回傳一致，引用的 [3] 也確實指向 Open-Meteo。小瑕疵：降雨機率是 0%，它卻寫成「沒有降雨機率的預報」，意思不對。最後一次送進去的是 3,416 token，因為工具抓回的內容（包括兩個 404 網頁）都累積在上下文裡。

**換成 Tavily 重問同一題**（11-30，金鑰用 `set-tavily-key.ps1` 讓使用者自己貼，不經過對話；PowerShell 5.1 用 `python -c` 傳程式碼會吃掉雙引號，要先寫成暫存檔再執行）：

| | DuckDuckGo | Tavily |
|---|---|---|
| 工具呼叫 | 9 次（搜 3 次、亂猜網址 4 次） | **2 次**（搜 1 次、查時間 1 次） |
| 一次搜尋回傳 | 約 500～700 字（只有摘要） | 約 5,200 字（3 筆網頁的內容重點） |
| 最後送進去的 token | 3,416 | 4,529 |
| 答案 | 只有 Open-Meteo 一個來源的數字 | 溫度、濕度、空氣品質都有，但沒有附引用 |

Tavily 一次就拿到可以用的內容，不用再猜網址，但每次搜尋帶回的內容比較長。它的答案把不同來源的數字合併成範圍（最高「25～26°C」、最低「14～19°C」），可是其中一個來源寫的是今天最高 20.9°C，跟它說的對不上，而且這次沒有標引用。**多來源的數字它會自己混在一起**，重要的數字還是要點來源確認。

觀察：DuckDuckGo 對「台北今天天氣」這種即時查詢品質普通，最後是靠模型自己知道 Open-Meteo 才救回來。模型會亂猜網址，所以網頁內容要看它最後引用的是哪個來源。

另外兩個沒開的設定：`chat.tool_permissions`（呼叫工具前先問使用者，類似 LM Studio 的確認視窗）、`chat.tool_search`（不給完整工具清單，讓模型需要時再搜尋，跟 Claude Code 的 ToolSearch 同一個概念，但本機小模型不一定會用）。

搜尋服務的選擇：DuckDuckGo 不用帳號但會被限流；Tavily、Brave 要金鑰、有免費額度、品質較好；SearXNG 自架最私密但要 Docker／WSL。不管哪家，**查詢字串都會送到那家搜尋服務**，模型本身還是在本機。

踩到的坑：Open WebUI 跑著的時候，最近的變更還在 `webui.db-wal` 裡，直接複製 `webui.db` 會得到**不完整的備份**。要用 SQLite 的備份功能（Python 的 `sqlite3` 的 `backup()`）才完整。

## 上下文長度按模型設定（11-30）

全域的 `OLLAMA_CONTEXT_LENGTH=12288` 套用到所有模型，但 Modelfile 可以用 `PARAMETER num_ctx` 個別覆蓋。Open WebUI 沒有自己指定 `num_ctx`，所以 Modelfile 的值會直接生效（請求裡如果有帶 `options.num_ctx`，會再蓋過 Modelfile）。

從 Ollama 記錄檔讀出 12K 時的 KV 快取：Qwen 27B／Heretic 768 MB（每 1K 約 64 MB）、9B 384 MB、Gemma 只有 300 MB（大部分層用滑動視窗，不太跟著上下文變大）。Qwen3.8 的架構大多是線性注意力層，另外還有一塊固定大小的狀態（RS buffer，約 150 MB），所以 KV 快取比同尺寸的傳統模型小很多。

| 模型 | 上下文 | 顯示卡（nvidia-smi 全機） | 生成速度 | 塞滿測試 |
|---|---|---|---|---|
| Qwen3.5 9B | 12K → **32K** | 10.8 / 16.3 GB | 82～84 tok/s | 25,506 token，讀入 3.7 秒，記得開頭的密語 |
| Qwen3.8 27B | 12K → **24K** | **15.7** / 16.3 GB（12K 時 14.4） | 61 tok/s | 18,226 token，讀入 10 秒，記得開頭的密語 |
| Gemma 4 | 維持 12K | 15.75 / 16.3 GB | 192 tok/s | — |
| Heretic | 12K → **20K**（12-02） | **15.6** / 16.3 GB（`/api/ps` 14.06 GB，100% 在顯示卡） | 48 tok/s | 17,523 token，記得開頭的密語 |
| Qwen4 35B（`qwen4-35b`） | **64K**（12-08） | 31% 在顯示卡、其餘在記憶體；系統記憶體剩約 3.7 GB | 45～80 tok/s | 5.7 萬 token 文件問答 9/10（讀入 84 秒） |

27B 開到 24K 之後只剩約 0.6 GB 的餘裕，因為除了 KV 快取，計算用的暫存空間也跟著變大了。顯示卡被別的程式佔走時會**載入失敗**（`num_gpu 999`），不會變慢。已經載入之後就不會再出問題，因為空間是載入時就先配置好的。

超過上下文時，Ollama 一般會默默丟掉最舊的內容，模型就像「忘記」前面的對話，不會出錯。

**生成到一半撞到上限則是直接停住**（12-02）：Heretic 還是 12K 時，用網路搜尋問一個問題，它搜了 3 次、抓了一次 Hugging Face 頁面，工具回傳約 2.4 萬字，prompt 到 11,190 token，再生成 1,098 token 就剛好 12,288，回答講到一半斷掉，Open WebUI 沒有任何提示。判斷方法：對話訊息的 `usage` 裡 `prompt_eval_count + eval_count` 等於上下文長度。開網路搜尋的模型上下文要留大一點，Heretic 因此調到 20K。

## 遊戲衝突

伺服器開著、沒有模型時幾乎不佔資源。但有人從手機送訊息時，模型就會被載入、佔滿顯示卡。打遊戲前用系統匣圖示或外掛關掉模型伺服器。Ollama 預設閒置 5 分鐘就卸載（LM Studio 是 60 分鐘），對打遊戲比較友善。還有一個接 Ollama 才有的好處：Open WebUI 的模型清單會在已載入的模型旁邊顯示「幾分鐘後卸載」（它讀的是 Ollama `/api/ps` 的 `expires_at`），打遊戲前看一眼就知道要不要手動卸載。接 LM Studio 時走的是 OpenAI 相容 API，沒有這個資訊，清單看不出模型有沒有載入。

11-29 起 LM Studio 完全不參與：程式與伺服器都停掉、沒有開機啟動項，`start-openwebui.ps1` 也設 `ENABLE_OPENAI_API=false`（資料庫裡的 `openai.enable` 本來就是關的）。LM Studio 只留著逛模型、測速度用，要用時自己開。

Qwen4 35B 比較特別：它有三分之二放在系統記憶體，有人選它的那 5 分鐘，電腦只剩約 3.7 GB 記憶體，開遊戲或大型程式會很卡。Basalt（本機子 agent 用）不接 Open WebUI，但它跟 Ollama 搶同一張顯示卡，要用時 `start-basalt.ps1` 會先卸載 Ollama 的模型（見 [local-llm.md](local-llm.md) 第十一節）。

## 模型清單與維護腳本（12-08）

Open WebUI 的模型設定（誰看得到、系統提示詞、內建工具）存在資料庫的 `model` 表，用它自己的 Python 模組改最安全，Open WebUI 要先停（`run-real stop-openwebui`，改完 `run-real start-tray`）。

| 腳本（`D:\LocalAI\open-webui\`） | 做什麼 | 注意 |
|---|---|---|
| `run-db-script.ps1 <腳本> [參數]` | 用跟伺服器一樣的 `DATA_DIR`、密鑰、`FRONTEND_BUILD_DIR` 執行下面這些腳本，並自動查管理員 ID 當第一個參數 | 密鑰只讀進環境變數，不印出來 |
| `install-functions.py [--update]` | 安裝／更新 `functions\` 裡的外掛（伺服器控制、快速模式） | |
| `add-qwen4.py` | 只新增／更新 `qwen4-35b:latest` 一個模型：public、繁中提示、工具從 27B 複製 | 新增其他單一模型可以照抄改 ID |
| `set-model-access.py` | 把清單上**所有**模型設成 public＋系統提示 | **會把每個模型的 meta（工具設定）清掉**，跑完要再設工具；不要隨便重跑 |
| `set-builtin-tools.py` | 所有模型的內建工具＋搜尋設定 | **會把搜尋引擎改回 DuckDuckGo** |
| `set-tavily-key.ps1` | 讓使用者自己貼 Tavily 金鑰，切換搜尋引擎 | 金鑰不經過對話 |
| `set-admin-access.ps1` | 切換管理員能不能看別人的對話／匯出 | 會自動重開 Open WebUI |

坑：自己 `import open_webui.config` 時（不是 `open-webui serve` 啟動）會報「Static asset source directory not found」，因為 `serve` 會設 `FROM_INIT_PY`，前端資料夾才會指到套件裡的 `frontend`；手動跑要設 `FRONTEND_BUILD_DIR`。`run-db-script.ps1` 已經處理。

Heretic 在網路搜尋後回答失敗（`No user query found in messages`）是模型檔內建的聊天範本太舊，修法在 [local-llm.md](local-llm.md) 第十節。

## 還沒做

- 確認被分享的家人只連得到 8080、其他埠連不到（ACL 已改成 `grants`，還沒從家人的裝置實測）
- Open WebUI 釋出含 PR #35077 的版本後：升級，拿掉啟動腳本建 `D:\tmp` 的那幾行，刪掉 `D:\tmp`
- 背景任務（後續問題、標題、標籤）要不要關掉一部分，省顯示卡時間
