# Backup Restore（GTNH 伺服器備份還原 mod）開發紀錄

> mod 本身的對外說明在 `mod\README.md`（英文）和 `mod\README.zh-TW.md`（中文）。
> 開始：2026-12-08。程式碼：`D:\AIWorkplace\An_Cl\mc-backup-restore\`。

## 目標

多人伺服器上有權限的人（OP）可以用指令：
1. 列出最近幾次的 ServerUtilities 備份；
2. 選一份直接還原。要做到解壓縮、換掉世界資料夾，玩家這邊只需要打指令。

只做伺服器端，以輕量為目標。

## 結論：做法

**換世界一定要在關服的狀態下做**。伺服器開著時，區塊都在記憶體裡，存檔時會把舊資料寫回去。解法分成兩半：

- 指令只負責「預約」：寫一個標記檔 `backuprestore-pending.properties`，倒數、踢掉玩家，然後關服。
- 下次啟動時，Forge 有一個時間點（`FMLServerAboutToStartEvent`），mod 已經載入了，但世界還沒讀進來。在這個時間點換世界資料夾是安全的。

查原始碼後發現兩件事，影響了設計：

- ServerUtilities 本來就有 `/backup list`，也有還原的程式碼。但還原只在單人模式的「選擇世界」畫面能用，而且解壓縮的類別是 package-private，路徑寫死成單人的 `saves/<世界>/`。
- 伺服器端的備份 zip 格式很單純：`World/...`、世界專屬的附加檔（例如 `visualprospecting/server/World_<id>/`），以及全域檔（`serverutilities/server/ranks.txt`）。2.1.61（我們 2.8 用的）和 2.5.4（2.9.2 用的）都一樣。

所以 mod 自己用 `java.util.zip` 讀 zip，**完全不依賴 ServerUtilities 的程式碼**，換版本也不會壞。

指令是 `/restorebackup list | <編號或檔名> | confirm | cancel | status`。關服後不會自己開回來；要自動重開，可以設定 `restart_command`，或交給啟動腳本／管理程式。2.8 當時是 `main.py`（Flask 網頁）負責重開，bat 檔本身沒有迴圈。

只備份圈地區塊的備份（2.8 設了 `only_backup_claimed_chunks=true`），還原後整個世界就只剩那些區塊，其他的會重新生成。使用者確認可以接受，這也跟 ServerUtilities 單人還原的行為一樣。

## 檔案位置

| 位置 | 內容 |
|---|---|
| `mc-backup-restore\mod\` | mod 原始碼（GTNH ExampleMod 範本）、`docs\DESIGN.md`、對外 `README.md`、單元測試 |
| `mc-backup-restore\test-server\` | 官方 2.9.2 伺服器包解壓（已同意 EULA），裝了測試版 mod |
| `mc-backup-restore\reference-2.8\` | 從舊電腦複製的 2.8 啟動檔、ServerUtilities 設定、兩份備份 |
| `mc-backup-restore\reference-su-2.5.4\` | ServerUtilities 2.5.4 相關原始碼 |
| `mc-backup-restore\tools\delegate.py` | 交辦工具：把任務送給外部的 Qwen4-35B-A3B（OpenAI 相容 API）或本機 Ollama，回答存檔、自動抽出檔案、記錄 token |
| `mc-backup-restore\tools\server_runner.py` | 背景開伺服器、送主控台指令、等待某行 log |
| `mc-backup-restore\delegations\NNN-*\` | 每次交辦的任務說明、回答、產生的檔案 |
| `mc-backup-restore\delegation-log.jsonl` | 每次交辦的 token 與時間紀錄（`python -I tools\delegate.py --stats`） |
| `D:\Dev\jdk-21`、`D:\Dev\gradle-home`、`D:\Dev\tmp` | Temurin JDK 21、Gradle 快取、短路徑暫存資料夾 |


## 測試結果（2026-12-08）

| 測試 | 結果 |
|---|---|
| 單元測試 11 個（列表排序、格式檢查、完整還原、全域檔開關、不保留舊世界、危險路徑、**世界搬走後失敗要回滾**、備份檔不見、取消） | 全過 |
| 突變測試：拿掉回滾修正 → 回滾測試要失敗 | 一開始沒失敗（測試沒打到 bug），補上 `World/DIM-1/...` 後確認會失敗 |
| 實機情境 1：2.9.2 備份、手動重開。備份時 `keepInventory=true`，之後改成 false，還原後再查詢 | 還原 523＋2 個檔、269 ms，查詢結果是 `true` ✅ |
| 實機情境 2：2.8 的真實備份（舊格式、只有圈地區塊）、`restart_command` 自動重開 | 自動重開成功，還原 7,468＋53 個檔、2.3 秒；世界在 2.9.2 能載入 ✅ |

2.8 的世界拿到 2.9.2 開，Forge 會停下來問缺少的方塊要不要確認。這是 Forge 本身的行為，跟這個 mod 無關。從主控台送 `fml confirm` 沒有反應，最後改用 `-Dfml.queryResult=confirm` 啟動。

## 自動重開的啟動腳本（2026-12-09）

repo 的 `server-scripts/` 附了 `startserver-restore.bat`（Windows）和 `startserver-restore.sh`（macOS／Linux）。它們跑的是官方的啟動指令，外面包一層迴圈：

- 伺服器結束後，如果 `backuprestore-pending.properties` 還在，就等幾秒再啟動，還原會在那次啟動時進行。
- 檔案不在的話，就代表是正常的 `/stop`，直接結束。
- 這樣就不需要 `restart_command`。用腳本的話，`restart_command` 一定要留空，不然伺服器會被開兩次。
- 防呆：伺服器 30 秒內就結束、而且標記還在，就停下來不再重開（通常是沒裝 mod）。
- `RESTART_ON_CRASH=1` 時，當機也會重開，最多連續 3 次。

**實測**：bat 在測試伺服器上跑過兩個流程。「還原 → 自動重開 → 還原完成」，以及「`stop` → 不重開、結束」。sh 用 Git Bash 跑過同樣兩個流程，**沒在真的 Mac 上測過**。

檢查時修了兩個問題：
- bat 在 `( )` 區塊裡用 `::` 當註解，這是 cmd 的老問題，會讓區塊解析出錯，改成 `rem`。
- sh 的 `$JAVA` 沒加引號，Java 路徑有空格就會壞。

同一天也把名稱改成「GTNH Server Backup Restore」（README、遊戲內顯示的 mod 名稱），因為目前只針對 GTNH 做。中英 README 的安裝說明也改成以啟動腳本為主。

## 公開 repo（2026-12-09）

https://github.com/Kiwi0-0iwiK/gtnh-server-backup-restore ，第一版 tag 是 `0.1.0`。

- **授權 LGPL-3.0**：跟 ServerUtilities 和很多 GTNH mod 一樣。`LICENSE` 放 LGPL 全文，`COPYING` 放 GPL-3.0 全文（LGPL 是建立在 GPL 之上的附加條款，所以兩份都要附）。
- **上傳前清掉的範本殘留**：
  - `CODEOWNERS`（指向 GTNH 官方的 admin 團隊）、`LICENSE-template`、範本的三份說明文件。
  - jar 裡附的 MIT 占位授權。
  - 單元測試產生的 `logs/`，裡面有本機路徑。
  - `ModConfig` 註解裡的個人啟動檔名。
- **GitHub Actions 只留「建置＋測試」**。範本的 `release-packages.yml` 是發佈範本本身用的；`release-tags.yml` 會呼叫 GTNH 的發佈流程，需要我們沒有的 secrets。兩個都刪了。
- **坑 1：範本的 `.gitignore` 會擋掉所有 `*.bat`、`*.sh`**，`server-scripts/` 一開始根本沒被加進去。要另外加上 `!server-scripts/*.bat` 這種例外規則。
- **坑 2：CI 會跑 spotless 格式檢查**。上傳前要先在本機跑一次 `gradlew spotlessApply`。
- 2026-12-09 發了 GitHub Release 0.1.0（jar＋兩個啟動腳本，中英 release notes 交給外部 Qwen4-35B-A3B 寫，Claude 修了中文用語）。發布前用這個 jar 在測試伺服器跑過一次，也下載回來比對過 SHA-256。
- 版本號從 git tag 來。打了 `0.1.0` 之後，jar 名稱就是 `backuprestore-0.1.0.jar`。

## GTNH 的 AI 使用政策（2026-12-10 查）

想把這個 mod 給 GTNH 開發者看之前查的。

**政策在哪裡**：[GTNH-Dev-Doc/AI_POLICY.md](https://github.com/GTNewHorizons/GTNH-Dev-Doc/blob/master/AI_POLICY.md)，2026-06-24 加入，改寫自 ghostty 的政策。CONTRIBUTING 第 7 行有連結過去（只是一個連結，內文沒有展開，所以讀 CONTRIBUTING 時容易漏掉）。PR 範本也有一個勾選項：「This PR is in compliance with the GTNH AI Policy」。

政策適用於程式碼、文字內容、issue、討論、PR 和媒體。重點如下：
- 人必須完全看懂所有程式碼：不靠 AI 也要能解釋改了什麼、怎麼跟整個系統互動，做不到就不要送。
- 不能有 AI 寫或 AI 共同署名的 commit，也不能有 Co-authored-by AI 的標記。commit 訊息和 PR 說明要是自己的口吻。
- issue 和討論可以用 AI 輔助，但送出前必須由人看過並且改過。
- 只修自己在遊戲裡實際遇過的 bug。
- 文件（尤其是任務書）的語氣和重點要是自己的，AI 只能幫忙潤飾。
- 不准用 AI 生成的媒體（貼圖、影片、音訊）。
- 明顯是 AI 爛貨（slop）的貢獻，作者可能會被封鎖。
- CONTRIBUTING 另外要求：PR 範本裡要寫出用了多少 AI。

**實際案例**：
- ServerUtilities #343（備份與還原安全性，2026-09 合併）：作者在說明裡直接寫「a bunch of (AI generated) regression tests」，也勾了政策。→ 有揭露、作者看得懂，就會被接受。
- AE2-NH #44（2026-11 關閉）：維護者引用政策拒絕，作者回覆說自己不會寫程式。

**跟這個 mod 有關的背景**：
- 2024 年有人提過 #18068「Add in-game menu to restore backups」，結果是在 ServerUtilities 裡加了單人還原畫面（SU #142）。也就是說，GTNH 處理備份還原的方式，是把功能加進 ServerUtilities，而不是另外加一個 mod。
- 「建議新增 mod」的 issue 範本要求開源授權（LGPL-3.0 符合），還要勾選很多項目。

**結論**：
- 比較可能被接受的路線，是把「伺服器端 `/backup restore`」當成 ServerUtilities 的新功能提出來，而不是當成一個新的 mod 加進模組包。
- 但不管走哪條路，要先做到三件事：
  1. 自己能解釋全部程式碼。
  2. 用自己的話重寫 commit 訊息和說明。
  3. 誠實寫出 AI 的參與程度（這個 mod 的程式碼大多是本機和外部的 Qwen 模型寫的，Claude 負責檢查）。

## 交辦給非 Claude 模型：分工與省下的 token

> 整理成通用做法的版本（不限這個專案）在 [多模型協作筆記](../../learning/notes/multi-model-workflow.md) 的「開源模型動手、Claude 審」。

**分工**：Claude 寫任務說明（英文、規格很細，包含要用哪些 1.7.10 API），再讀過產出、修 bug、編譯、測試。程式碼和分析交給模型寫。

外部的 Qwen4-35B-A3B 主機這次大部分時間都是暫停狀態（HTTP 503），所以主力其實是本機的 Ollama。`delegate.py` 的用法是先試外部主機，失敗就改用本機。

| 交辦 | 模型 | 模型讀入 | 模型產出 | 秒 | Claude 寫的說明（估） | Claude 讀回檢查（估） |
|---|---|---|---|---|---|---|
| 001 交辦工具 | Ollama qwen3.8-27b | 1,304 | 4,441 | 58 | 1,257 | 5,064 |
| 002 伺服器 runner | Ollama qwen3.8-27b | 746 | 1,501 | 16 | 749 | 1,538 |
| 003 讀 ServerUtilities 原始碼 | Ollama qwen4-35b | 22,831 | 1,599 | 102 | 598 | 5,756（含自己讀的一個核心類別） |
| 004 還原核心 | Ollama qwen4-35b | 2,542 | 8,102 | 121 | 1,761 | 10,460 |
| 005 Forge 指令層 | Ollama qwen4-35b | 11,420 | 4,949 | 89 | 2,348 | 6,112 |
| 006 單元測試 | 外部 Qwen4-35B-A3B | 10,635 | 3,973 | 11 | 1,219 | 611 |
| 007 對外 README | 外部 Qwen4-35B-A3B | 4,787 | 2,077 | 7 | 999 | 2,203 |
| 008 中文 README（翻譯） | Ollama qwen3.8-27b | 2,523 | 2,464 | 37 | 267 | 2,371 |
| 009 自動重開啟動腳本（bat＋sh） | 外部 Qwen4-35B-A3B | 950 | 1,686 | 5 | 986 | 2,022 |
| 010 README 改名＋安裝說明（中英） | 外部 Qwen4-35B-A3B | 5,566 | 5,559 | 16 | 902 | 1,800（只讀 diff） |
| **合計** | | **63,304** | **36,351** | 462 | **11,086** | **37,937** |

另外有 5 次外部主機回 503 的失敗紀錄，沒有花到 token。「估」的欄位是用字元數 ÷ 3.6 換算的。

**實際省了多少**：
- **輸出 token**（最貴的部分，單價約是輸入的 5 倍）：模型寫了 36.4K。Claude 改成寫說明約 11.1K，再加上修 bug、潤稿約 3.3K，**淨省約 22K 輸出 token，大約省了 60%**。像 010 這種「整份改寫，只改指定段落」的任務，用 diff 檢查最省：只要讀改動的地方。
- **輸入 token**：大致打平。省下的是：不用自己讀 ServerUtilities 那 23K 的原始碼，只讀了摘要和一個核心類別。多花的是：模型寫的東西全部要讀一遍來檢查（31.7K），如果是自己寫的就不用讀。
- **放到整個 session 來看，比例很小**。到寫完程式時，對話的上下文約有 283K。大部分 token 花在架環境（JDK、Gradle、伺服器）、除錯、跑測試和寫紀錄，這些都沒辦法外包。估計整體省了約 5～8%。當時用量是 5 小時額度的 23%（Pro 方案）。

**品質**：交出來的東西幾乎都能用，但檢查時抓到這些問題：
- **嚴重 1 個**：還原失敗回滾時，會留下一個空的 `World/` 資料夾，舊世界因此搬不回去。伺服器會開在一個空世界上。
- 實際會出錯的 5 個：倒數訊息每個 tick 都廣播一次；重啟用的 `timeout` 在 stdin 被導向時不能用；log 的偏移量把位元組數跟字元數混在一起；兩處沒處理的 `IOException`（編譯不過）。
- 小問題約 8 個：`:` 的檢查不完整、版本號字串錯、README 編造範例輸出、設定鍵打錯字等。
- 單元測試全過，但其中一個沒有真的打到 bug，要靠突變測試才發現。

→ **規格寫細、產出全部讀過，這兩件事一定要做**。省下的主要是「打字」的成本，不是「想」的成本。

**各模型觀察**：
- qwen4-35b：讀長原始碼（23K）做摘要，大方向對，但有一個關鍵事實答錯（說伺服器備份不帶世界名稱前綴）。實際打開 zip 檢查才發現。
- qwen3.8-27b：小工具寫得很乾淨。遇到刻意設計的巢狀 ``` 測試，它直接拒絕，說「這個格式辦不到」。
- 外部 Qwen4-35B-A3B（256K 上下文）：最快（10 秒內完成 4K 輸出），但有一次漏掉要求的 `=== FILE:` 標頭。

## 踩到的坑

- **Java 在 Claude 桌面版的 shell 裡開 Netty 或 Gradle 會失敗**，錯誤是 `Unable to establish loopback connection`。原因：JDK 16 以後，Windows 上的 NIO 用 `%TEMP%` 下的 Unix domain socket，而這個 session 的 TEMP 路徑太長。解法是把 `TEMP`／`TMP` 設成 `D:\Dev\tmp`，或加上 `-Djdk.net.unixdomain.tmpdir=D:/Dev/tmp`。
- Prism 附的 `java-runtime-*` 是 JRE，沒有 `javac`，要另外裝 JDK。
- PowerShell 的 `[IO.File]::ReadAllText('相對路徑')` 是相對於「程序」的目前資料夾，不是 `Set-Location` 的位置。第一次突變測試就因為這樣根本沒改到檔案。
- Git Bash 會把 `/fml` 這種參數轉成 `C:/Program Files/Git/fml`。
- 1.7.10 的 `/gamerule` 不能自己新增規則；沒有玩家在線時，區塊沒載入，`setblock` 也不能用。驗證還原改用 `keepInventory`。

## 還沒做／待決定

- 公開 repo：mod 資料夾裡的 `LICENSE` 還是範本作者的 MIT（2021 Johann Bernhardt），要換成我們自己的授權。我們沒有複製 ServerUtilities（LGPL）的程式碼，授權可以自由選。版本號要等 repo 建好、打了 git tag 之後才會正確，目前是 `NO-GIT-TAG-SET`。
- 正式伺服器上還沒裝過。
- 主控台送 `fml confirm` 為什麼沒反應，沒查（是 Forge 的行為，不影響 mod）。
