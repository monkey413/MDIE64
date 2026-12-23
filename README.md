# MDIE64

輕量、高速、零外部執行期依賴的原生 **64 位元 Win32 C++20** 多窗格分頁檔案總管。

---

## 核心特色

| 模組 | 功能亮點 |
| :--- | :--- |
| **多窗格與分頁** | 支援單窗格／左右雙窗格／上下雙窗格／2×2 四分割；分頁支援拖曳排序、跨窗格拖放、鎖定、還原關閉分頁與工作區快照（Workspaces）。 |
| **極速瀏覽與非同步 I/O** | 虛擬清單（`LVS_OWNERDATA`）、獨立私有圖示快取（`PrivateIconStore`）、遠端 SMB/UNC 資料夾與網址列自動完成非同步載入、狀態列磁碟空間非同步快取與輕量 UIA 防卡頓保護。 |
| **內嵌 ConPTY 終端機（`Ctrl+G`）** | 真正的 Windows ConPTY 互動式終端，內建 `VtScreen` VT100/xterm 引擎（16/256/24-bit TrueColor、CJK 全形、可自訂 500–100,000 行捲動回溯、Alternate Screen、中文 IME 跟隨、輸出純文字 Log 記錄），支援獨立設定 `cmd` / `pwsh` / `powershell` / `Git Bash`；支援**窗格 ↔ 終端機雙向目錄同步（OSC 9;9 / OSC 7）**與 **`Ctrl+點擊`** 畫布路徑／URL 跳轉（`Ctrl+單擊` 開啟網址、切換資料夾或定位檔案；`Ctrl+雙擊` 以預設程式開啟檔案）。 |
| **宣告式外部工具（`[[tools]]`）** | 透過「**工具 → 外部工具設定...**」介面或直接編輯 `MDIE64.toml` 定義外部工具與跨窗格指令範本（支援 `{file}`、`{files}`、`{dir}`、`{other_dir}`、`{other_file}`、`{pane1..4}` 等安全跳脫變數與 `run_in_terminal`），自動擷取高解析圖示並整合至**頂部工具列**、「**工具**」下拉選單與 **`Ctrl+P` 指令面板**。 |
| **空白鍵快速預覽（QuickLook）** | 選取圖片（PNG/JPG/BMP/GIF/TIFF/ICO/WebP）、文字／程式碼檔或**資料夾**按 `Space` 即時浮動預覽，零檔案鎖定；開啟時焦點停留於預覽外層視窗不搶文字框游標（可直接方向鍵連續切檔、點選文字區後移動游標／選取複製、點選主清單即時跟隨切換），支援圖片滾輪縮放與拖曳平移、資料夾內容列表（`Enter` 直接進入）與 UTF-8/UTF-16/ANSI 自動偵測。 |
| **內建遞迴搜尋與最近歷史** | 按 `Ctrl+F` 開啟背景非同步遞迴搜尋（支援萬用字元 `*.cpp;*.h`、檔案內容搜尋、即時串流結果與跳轉定位）；透過側邊欄「最近」分頁或按 `Ctrl+Shift+H` 模糊跳轉最近存取的 50 個資料夾（同步整合於 `Ctrl+P`）。 |
| **實用工具與系統整合** | 原生 Shell 右鍵選單（含遠端 Simple PIDL 加速與 `.exe` 快速通用選單）、指令面板（`Ctrl+P`）、`/` 模糊篩選、階層式我的最愛、工具列資源回收筒鈕（左鍵開啟／右鍵清理）、工作管理員快捷鈕與「執行中程式（`mdie://processes`）」分頁（即時 CPU %／記憶體監控、可調自動更新頻率、新增工作 `Ctrl+Shift+N` 與結束處理程序）。 |
| **外觀、多語系與可攜設定** | 完整深色／淺色／跟隨系統主題；內建繁體中文／英文並支援透過 `lang/<code>.toml` 擴充多語系；採用純 UTF-8 **TOML（`MDIE64.toml`）** 原子存檔設定。 |

---

## 下載與使用

- **系統需求**：Windows 10 1809+ / Windows 11（64-bit）
- **免安裝可攜**：請直接至 [Releases](https://github.com/monkey413/MDIE64/releases/latest) 下載 `MDIE64.exe` 即可執行，設定檔會自動儲存在同目錄的 `MDIE64.toml`。

---

## 常用命令列參數

```bat
MDIE64.exe [路徑...] [--config <檔名.toml>] [-p|--pane <1..4>] [--lang <代碼>]
           [--view <details|list|icons|tiles>] [--sidebar|--no-sidebar]
           [--hidden|--no-hidden] [--maximized] [--theme <system|light|dark>]
           [--layout <single|vertical|horizontal|quad>] [--workspace <名稱>]
```

---

## 常用快捷鍵

| 快捷鍵 | 功能 |
| :--- | :--- |
| `Ctrl+P` | 開啟指令面板 / 快速跳轉（整合最近資料夾、分頁、最愛與指令） |
| `Ctrl+F` | 開啟內建遞迴檔案與內容搜尋視窗 |
| `Ctrl+Shift+H` | 開啟最近存取資料夾歷史（50 筆 MRU 模糊跳轉） |
| `Ctrl+G` | 開啟／收合內嵌 ConPTY 終端機 |
| `Space` | 空白鍵快速預覽圖片、文字檔與資料夾內容（`↑`/`↓` 切檔、`Enter` 開啟、`Space`/`Esc` 關閉） |
| `/` | 開啟目前窗格即時模糊篩選 |
| `Ctrl+T` / `Ctrl+W` / `Ctrl+Shift+T` | 新增分頁／關閉分頁／還原剛關閉的分頁 |
| `F9` | 顯示／隱藏左側側邊欄 |

---

## 授權

本軟體以二進位執行檔形式發佈於 [Releases](https://github.com/monkey413/MDIE64/releases)。
