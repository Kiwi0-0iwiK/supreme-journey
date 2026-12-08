# 技術筆記：在 Windows 上自己編譯 Ardour 與插件

> 2026-12-02。Windows 11、Ryzen 7 9800X3D、MSYS2 UCRT64（GCC 16.2）。

## 為什麼要自己編、為什麼用 MSYS2

- Ardour 原始碼是 GPL，但官方 Windows 安裝檔要付費；試用版會定時靜音。
- Ardour FAQ 說得很直接：Windows 原生編譯理論上可行，但約 89 個依賴函式庫要用同一套編譯器編，沒人維護這條路。官方是在 Linux 上用 MinGW 交叉編譯。
- 官方交叉編譯用的依賴腳本 `ardour-build-tools/win/x-mingw.sh` 沒有公開：git.ardour.org 的 Ardour 組織只有 ardour、livetrax、manual、tutorial 四個 repo，舊版腳本頁面要登入，Ardour 主 repo 的歷史裡也沒有這個檔。repo 裡只剩 `tools/x-win/compile.sh` 和 `package.sh`。
- 所以改用 MSYS2：Ardour 的依賴幾乎都有現成的 pacman 套件。Ardour 8 之後把 GTK2 收進原始碼（ytk），不需要另外裝 GTK2。
- 中途為了交叉編譯裝了 WSL2 + Debian，最後沒用到。

### 交叉編譯 vs 原生編譯（筆記）

- host 是跑編譯器的系統，target 是程式要跑的系統；兩者不同就是交叉編譯。
- 產出物一樣是 Windows 原生 `.exe`，差別在編譯環境。Ardour 的建置流程（waf、pkg-config、shell）是 Linux 生態，在 Linux 上用 `x86_64-w64-mingw32-gcc` 產出 Windows 程式最順。
- MSVC 和 MinGW 編出來的 C++ 函式庫 ABI 不相容，所以所有依賴要用同一套工具重編。
- 交叉編譯的代價：不能直接在編譯機上執行測試，除錯比較麻煩。

## Ardour 9.10

### 環境

```
MSYS2 解壓到 D:\msys64（msys2-base-x86_64-20261120.sfx.exe，checksum 驗證過）
pacman -Syuu（跑兩次）
pacman -S git make mingw-w64-ucrt-x86_64-{toolchain,pkgconf,python,gdb,drmingw}
pacman -S mingw-w64-ucrt-x86_64-{glib2,glibmm,libsigc++,cairo,cairomm,pango,pangomm,libsndfile,curl,
  libarchive,liblo,taglib,vamp-plugin-sdk,rubberband,libusb,cppunit,fftw,flac,libogg,fontconfig,aubio,
  libxml2,lrdf,libsamplerate,lv2,serd,sord,sratom,lilv,soundtouch,libpng,libwebsockets,portaudio,
  fluidsynth,boost,hidapi,gettext-tools}
```

依賴清單是從 Ardour 各 `wscript` 裡的 `check_pkg(conf, ...)` 整理出來的。MSYS2 沒有 libltc、libaaf，Ardour 原始碼自帶。

### configure 與編譯

```
cd /d/src/ardour        # git checkout 9.10
python3 waf configure --dist-target=mingw --with-backends=portaudio,dummy --optimize --cxx17 \
  --also-include=D:/msys64/ucrt64/include/raptor2 --prefix=/d/ardour-inst
python3 waf -j16
python3 waf install
```

### 編譯階段的問題

| 症狀 | 原因 | 解法 |
|------|------|------|
| `triggerbox.cc`：`u8"\u25a1"` 沒有對應的 `basic_string` 建構子 | GCC 16 預設 C++20，`u8` 字串變成 `char8_t` | configure 加 `--cxx17`（Ardour 內建選項） |
| `lrdf.h`：找不到 `raptor.h` | MSYS2 的 `lrdf.pc` 寫死 `-I/ucrt64/include/raptor2`，Windows 版 gcc 看不懂 MSYS 路徑 | `--also-include=D:/msys64/ucrt64/include/raptor2` |
| 連結 portaudio 後端：`cannot find -ljack64` | 原生 Windows 分支假設 portaudio 帶 JACK | patch：wscript 拿掉 `jack64` |
| configure 停在 `exchndl.h` | 需要 Dr. MinGW | `pacman -S mingw-w64-ucrt-x86_64-drmingw` |

### 執行階段的問題

**1. 啟動就關掉，crash log 指向 libxml2（假線索）**

- crash log：midnam 載入執行緒在 `XMLTree::read_internal` → `libxml2` → `RtlEnterCriticalSection` 寫入 0x24。
- 先猜是 libxml2 2.15 的初始化競爭，在 `PBD::init()` 加 `xmlInitParser()`，沒用（已還原）。
- 用 gdb 看主執行緒，發現主執行緒當時已經在 `ARDOUR::cleanup()`。真正的錯誤更早：`audio-midi engine setup failed`，程式在關閉，背景執行緒還在讀 XML，所以才當在 libxml2。
- 教訓：當掉的位置不一定是錯誤的位置，要先看其他執行緒在做什麼。

**2. `audio-midi engine setup failed`：中文裝置名稱**

- 先確認後端找得到：用 `ardour9-lua.exe` 跑 `AudioEngine:available_backends()`，有列出 PortAudio。
- 在 catch 加印例外類型，抓到 `Glib::Error: Invalid byte sequence in conversion input`。
- 原因：PortAudio 19.7 在 Windows 已經回傳 UTF-8 的裝置名稱，Ardour 又用 `Glib::locale_to_utf8()` 當成系統字碼頁再轉一次。系統的非 Unicode 語言是繁中（CP950），裝置名稱有「麥克風」「喇叭」就轉換失敗。
- patch：新增 `pa_name_to_utf8()`，已經是合法 UTF-8 就直接用，否則才轉換，且不丟例外。WinMME MIDI 的名稱真的是 ANSI，保留原本的轉換。

**3. 找不到設定檔、主題、快捷鍵**

設定檔裝在 `etc\ardour9`，資料在 `share\ardour9`，Windows 版不會自己找。用啟動腳本設環境變數（見下面）。

**4. 插件介面打不開**

- log：`suil error: Failed to open module ...\lib\ardour9\suil/suil_win_in_gtk2.dll`。
- Ardour 在 Windows 會把 `SUIL_MODULE_DIR` 強制設成 `<dll 目錄>\suil`，安裝時檔案放在上一層。
- 解法：複製到 `lib\ardour9\suil\`。官方打包腳本本來就這樣放。

**5. 插件視窗只會變大不會變小（LSP UI Scaling）**

- `libs/tk/suil/win_in_gtk2.cpp` 的 `wrapper_resize` 只用 `gtk_drawing_area_size` 設最小尺寸。GTK2 視窗會撐大但不會自己縮小。
- 用除錯輸出確認順序後修改：插件要求的大小有變時，呼叫 `gtk_window_resize` 縮到剛好容納；重複的相同要求不處理，以免使用者手動拉大的視窗被彈回去。
- 順帶釐清：在同一個 session 裡，Ardour 會記住每個插件實例的視窗大小。

**6. Dragonfly Reverb 介面一片空白**

- DPF 框架做的介面會自己建固定大小的視窗，但不呼叫 `ui:resize`，嵌入區塊停在 0×0。
- patch：`wrapper_wrap` 在插件還沒回報大小時，用 `GetWindowRect` 量它建立的子視窗，直接採用。

**7. LV2 插件只看得到 Ardour 內建的 9 個**

MSYS2 的 lilv 預設 LV2 路徑是 Linux 寫法，不會去 `C:\Program Files\Common Files\LV2`。啟動腳本設 `LV2_PATH`。VST3 Ardour 自己會去 `Common Files\VST3` 找，沒有這個問題。

### 安裝後要手動做的事

1. 把 `ardour-vst-scanner.exe`、`ardour-vst3-scanner.exe` 複製到 `lib\ardour9\fst\`
2. `lib\ardour9\engines\clearlooks.dll` 複製一份成 `libclearlooks.dll`（glib 在 Windows 會加 `lib` 前綴；官方 package.sh 也有改名）
3. `suil_win_in_gtk2.dll` 複製到 `lib\ardour9\suil\`

### 啟動腳本 `D:\ardour-inst\run-ardour.ps1`

```powershell
$root = 'D:\ardour-inst'
$env:PATH = "$root\lib\ardour9;D:\msys64\ucrt64\bin;" + $env:PATH
$env:ARDOUR_CONFIG_PATH = "$root\etc\ardour9"
$env:ARDOUR_DATA_PATH   = "$root\share\ardour9"
$env:ARDOUR_DLL_PATH    = "$root\lib\ardour9"
$env:GTK_PATH           = "$root\lib\ardour9"
$env:LV2_PATH           = "$env:APPDATA\LV2;$env:CommonProgramFiles\LV2"
& "$root\lib\ardour9\ardour-9.10.0.exe" @args 2>&1 | ForEach-Object { "$_" } | Tee-Object -FilePath "$root\last-run.log"
```

- 桌面捷徑：`conhost.exe --headless powershell.exe -NoProfile -ExecutionPolicy Bypass -File "D:\ardour-inst\run-ardour.ps1"`。Windows 11 預設用 Windows Terminal 開 PowerShell，會忽略 `-WindowStyle Hidden`，要用 `conhost --headless` 才真的沒有視窗。
- 輸出都在 `D:\ardour-inst\last-run.log`。第一行的 `Crash Log: ...` 只是告訴你萬一當機會寫在哪裡，不代表有當機。

### 已知限制

- 沒有 ASIO：MSYS2 的 portaudio 沒有 `pa_asio.h`，只有 WASAPI、MME、DirectSound、WDM-KS。
- `ardour9-lua.exe` 呼叫 `ARDOUR.LuaAPI.list_plugins()` 會當掉（沒追）。檢查插件改用 `lv2ls`／`lv2info` 和 `fst\ardour-vst3-scanner.exe`。
- 字型警告 `couldn't load font "bold ArdourMono..."`：只影響某個小字的粗體，沒處理。

## 插件

所有插件都裝在 Windows 標準位置：`C:\Program Files\Common Files\LV2`、`...\VST3`。在 Ardour 裡同一個插件有 LV2 和 VST3 時選 LV2。

### LSP Plugins 1.2.37（自己編）

- 官方 Windows 版要在 lsp-builds.com 註冊付費下載（賣的是編譯和簽章服務），原始碼 LGPL 免費。
- 官方說明要 PHP，但 MSYS2 已經沒有 PHP 套件；不編說明文件（不開 `doc` feature）就不需要。

```
cd /d/src/lsp-plugins      # git clone --branch 1.2.37 --depth 1
make config FEATURES='lv2 vst3 ui'
make fetch
make -j16
make install               # 產出在 INSTALL\lib\{lv2,vst3}
```

- 安裝：複製 `lsp-plugins.lv2`、`lsp-plugins.vst3`，再把 `lsp-r3d-wgl-lib*.dll` 放到插件執行檔旁邊。
- 執行期依賴 `libwinpthread-1.dll`（啟動腳本的 PATH 有），拿到別的軟體用可能找不到。

**讓 Windows 版也顯示 mixer 預覽圖（inline display）**

- Ardour 的 inline display 是 LV2 擴充功能，插件在 mixer 欄位畫縮圖。
- LSP 畫縮圖只能透過 Cairo（`USE_LIBCAIRO`），而 Windows 版的依賴清單沒有 Cairo（介面用 Direct2D），所以 Windows 版宣稱支援卻畫不出來。依編譯設定推論，官方 Windows 版應該也沒有（沒實測）。
- patch：`dependencies.mk` 的 `WINDOWS_DEPENDENCIES` 和 `modules/lsp-plugin-fw/dependencies.mk` 的 `WINDOWS_DEPENDENCIES_LV2` 各加一行 `LIBCAIRO`。重新 `make config` 後 `CairoCanvas.cpp` 會被編進去，`lsp-plugins-lv2.dll` 會連結 `libcairo-2.dll`。

**LSP 介面縮放**

設定檔 `%LOCALAPPDATA%\lsp-plugins\lsp-plugins.cfg`：

| 設定 | 意思 |
|------|------|
| `ui_scaling` | 全域縮放，所有 LSP 插件 |
| `<插件家族>_ui_scaling`（例：`para_equalizer_ui_scaling`） | 這一類插件自己的縮放；0 = 跟隨全域，其他值會蓋過全域 |
| `ui_scaling_host` | 是否跟隨宿主回報的縮放 |
| `font_scaling` | 只改文字大小；調小時 LSP 不會要求縮小視窗 |

### x42 plugins（自己編）

- 官方 Windows 安裝檔是試用版：沒有授權檔時介面會鎖住、最後變黑（聲音照常）。授權在 Harrison（Mixbus）商店買；捐款不給授權。
- 原始碼 GPL。授權檢查只在 `WITH_SIGNATURE` 編譯旗標下才會編進去，公開的 Makefile 預設不開，所以從原始碼編出來就是完整版，沒有修改任何程式碼。
- 每個插件是獨立 repo，Makefile 支援 `XWIN` 交叉編譯模式，MSYS2 裡就有帶前綴的 `x86_64-w64-mingw32-gcc`：

```
git clone --recursive https://github.com/x42/<name>.lv2.git
make XWIN=x86_64-w64-mingw32 STRIP=$(command -v strip) BUILDJACKAPP=no -j16
# 把 build/*.dll build/*.ttl 放進 Common Files\LV2\x42-<name>.lv2\
```

| 插件 | repo | 結果 |
|------|------|------|
| x42-eq | fil4.lv2 | ✓ |
| x42-comp | darc.lv2 | ✓ |
| x42-dpl（限幅器） | dpl.lv2 | ✓ |
| x42-Autotune | fat1.lv2 | ✓ |
| x42 Tuner | tuna.lv2 | ✓ |
| x42-meters | meters.lv2 | ✗ 一定要 JACK 標頭，跳過 |

- 只有 LV2。插件介面需要 MSYS2 的 cairo／pango／glib／fftw DLL。
- LV2 的 URI 是 `http://gareus.org/oss/lv2/...`，用 `lv2ls | grep x42` 找不到，要 grep `gareus`。

### RNNoise（noise-suppression-for-voice v1.22，官方二進位）

`win-rnnoise.zip`，裝 LV2 mono／stereo 和 VST3。沒有數位簽章。

### Dragonfly Reverb 3.2.10（官方二進位）

`dragonfly-reverb-3.2.10-win64.zip`，Hall／Plate／Room／Early Reflections 都有 LV2、VST3、VST2、CLAP、獨立程式。四種都裝了 LV2 和 VST3。沒有數位簽章，也不依賴外部 DLL。

### 驗證工具

```
LV2_PATH='C:\Program Files\Common Files\LV2' lv2ls     # MSYS2 lilv 附的
lv2info <URI>                                           # 看 UI 類型、需要的功能
D:\ardour-inst\lib\ardour9\fst\ardour-vst3-scanner.exe -v <bundle>.vst3
objdump -p <dll> | grep "DLL Name"                      # 看依賴哪些 DLL
```

## Windows 這邊改過的東西

| 項目 | 內容 |
|------|------|
| WSL | 為了交叉編譯裝過 WSL 3.0.5 與 Debian，最後沒用到，同一天已全部移除（Debian 取消註冊、WSL 解除安裝、兩個 Windows 功能關回去） |
| PowerShell 執行原則 | CurrentUser 設成 RemoteSigned |
| 麥克風 | 音訊增強（Voice Clarity）關閉 |
| 插件 | `C:\Program Files\Common Files\LV2`、`VST3` |
| 桌面 | Ardour 捷徑 |

- 這台的 Claude 桌面版跑在 MSIX 沙盒裡，從那裡的 shell 寫 `%APPDATA%`、`%LOCALAPPDATA%`、`HKCU` 會寫進沙盒副本。執行原則、LSP 設定檔都要用排程工作以使用者身分寫入。
- 同理，從那個 shell 啟動的 Ardour，設定會存進沙盒副本，自己啟動時看不到，要重設一次 Audio/MIDI Setup。

## 用官方版驗證：哪些是 Ardour 本身的 bug

2026-12-02 裝了官方 Ardour 9.10 Windows 試用版（`Ardour-9.10.0-w64-Setup.exe`，裝在 `C:\Program Files\Ardour9`）比對：

| 問題 | 官方版 | 結論 |
|------|--------|------|
| 插件視窗只會變大不會變小 | 一樣 | Ardour 的 bug（`libs/tk/suil/win_in_gtk2.cpp`，只有 Windows 會用到） |
| DPF 插件（Dragonfly）介面空白 | 一樣 | 同上 |
| 中文裝置名稱讓 Ardour 啟動失敗 | MME 下「麥克風」正常 | 官方版不受影響：它的 PortAudio 只開 MME 和 ASIO，名稱是系統字碼頁，跟 Ardour 的轉換假設一致。只有新版 PortAudio＋WASAPI（回傳 UTF-8）才會出問題 |
| 其他（jack64、路徑、模組位置、LV2_PATH） | 不適用 | 只因為自己編譯、自己安裝才有，不是 bug |

- 官方版的 PortAudio 驅動只有 MME 和 ASIO，沒有 WASAPI、WDM-KS（我們自己編的反而有 WASAPI，沒有 ASIO）。
- 官方版也把 `suil_win_in_gtk2.dll` 放在 `lib\ardour9\suil\`，跟我們後來的修正一致。
- 官方版自帶 libwinpthread、cairo、pango 等 DLL，所以我們自己編的 LSP、Dragonfly 在官方版也載入得了。
- 查 GitHub：`win_in_gtk2.cpp` 在 master（2026-12-02）最後一次修改是 2025-02-01 的標頭路徑更名，這兩個問題還沒有人修。
- 兩個版本共用 `%LOCALAPPDATA%\Ardour9` 的設定，測試時要開新的 session。

## 升級時怎麼重做

1. Ardour：`git checkout <新版>` → `git apply patches/ardour-9.10-msys2-local.patch`（衝突就手動對照）→ 同樣的 configure 參數 → 編譯 → 安裝 → 三個手動步驟 → 啟動腳本的 exe 檔名改版本號。
2. LSP：clone 新版 → 套 `patches/lsp-plugins-1.2.37-windows-cairo.patch` → 重新 `make config`／`fetch`／`make`／`install` → 覆蓋 Common Files 的兩個 bundle（Ardour 要先關，DLL 會被鎖）。
3. x42：各 repo `git pull` 後用同樣的 make 指令。

## Patch 內容

| 檔案 | 改動 |
|------|------|
| `libs/backends/portaudio/wscript` | 拿掉 `jack64` 連結 |
| `libs/backends/portaudio/portaudio_io.h`／`.cc`、`portaudio_backend.cc` | `pa_name_to_utf8()`：UTF-8 裝置名稱不重複轉換 |
| `gtk2_ardour/ardour_ui_startup.cc` | 啟動失敗時印出例外類型（除錯用，留著無害） |
| `libs/tk/suil/win_in_gtk2.cpp` | 插件要求變小時縮小視窗；插件沒回報大小時採用子視窗大小 |
| LSP `dependencies.mk` ×2 | Windows 版加入 `LIBCAIRO` |
