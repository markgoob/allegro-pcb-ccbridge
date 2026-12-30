# 配套工具

三件工具都不依賴 bridge，可以單獨使用。

## 不開 GUI 的批次執行

bridge 需要一個開著的 Allegro。要一次對很多塊板子跑 SKILL、螢幕鎖著或 bridge 不通時，改用命令列，完全不經過 ccbridge：

| 設計 | 命令列 |
|---|---|
| PCB（`.brd`） | `allegro.exe -designer -nographic -readonly -s <script.scr> <board.brd>` |
| APD（`.mcm`） | `allegro.exe -apd -product adv_package_designer_expert -nographic -readonly -s <script.scr> <design.mcm>` |

`-nographic` 也可以寫成 `-nograph`，兩種寫法本專案都實測用過。

產品參數都不能省：PCB 少了 `-designer` 會停在「Product Choices」對話框，APD 少了 `-product` 會印 `No licenses available, exiting program.` 就結束。APD 可用的產品名稱與怎麼試，見 [headless.md 的 1.1 節](headless.md#11-apdmcm)。不要經過開始功能表捷徑用的 `apd.exe`，它會拿掉路徑的引號，而且不等 Allegro 結束。

照抄命令列之前先讀 [headless.md](headless.md)。平常用的 `allegro.ilinit` 在 headless 啟動時照樣會跑，它若會載入或同步程式碼（例如載入 ccbridge），批次都會受影響；有 `enable` 標記時，先啟動的 headless 行程還會佔住 `owner.lock`，讓之後開的 GUI 不能武裝。文件說明怎麼用 `HOME` 隔離，並附 PowerShell launcher（`.brd` 與 `.mcm` 都能跑）、SKILL harness 骨架、網路磁碟防護（防護的磁碟機要明確指定）與 extracta 的用法。

## 啟動對話框自動處理

用腳本開 Allegro GUI 時，開板前可能被殘留的鎖檔、舊版板子升級提示或產品等級提示（SPMHDB-212）擋住。`tools/allegro_dialog_watch.ps1` 在 `allegro.exe` 啟動後立刻執行：鎖檔只在確定是本機殘留鎖、而且沒有別的 Allegro 在跑時才覆寫，升級提示按 Yes，SPMHDB-212 只在讀到的按鈕剛好只有一個 OK 時才按（Qt 對話框靠 OCR 讀到的字判斷，只排除 Cancel、Yes、No 這類已知的按鈕字），其他對話框只回報。按了沒關的對話框最多按 3 次，之後印 `STUCK`、不再按。Allegro 17.4 的對話框是 Qt 畫的，讀不到文字，所以腳本改用 OCR；17.2 的 SPMHDB-212 是 Win32 MessageBox（`#32770`），腳本直接讀控制項。MessageBox 的按鈕文字跟著 Windows 介面語言走，腳本只認 `OK` 與繁體中文 Windows 的 `確定`。規則與限制見 [dialog-watch.md](dialog-watch.md)。

## Qt 表單

SKILL 程式的表單除了傳統的 `axlForm`，還可以用 `qtform/`，以 Qt Designer 畫 `.ui`，由 SKILL 用 `ipcBeginProcess` 啟動 Python／PySide6 行程顯示，事件照樣回到 SKILL 的 callback。附一個即時過濾 net 的示範（`qtnets`）。這是唯一需要 PySide6 的部分，用法與陷阱見 [qtform.md](qtform.md)。為什麼 `ipc*` 可以這樣用、卻不能當 bridge 的通道，見 [why-not-ipc.md](why-not-ipc.md)。

![Qt 表單示範：Net Browser 視窗，過濾欄是 ADDR*，清單顯示 53 條 net 中的 11 條](img/qt-net-browser.png)

上圖只截了 Net Browser 視窗本身，取自在 Allegro 17.4 上以 Cadence 隨附的示範板 `demo.brd` 複本拍的畫面。當時 Net Browser 由 bridge 送出的請求（`axlShellPost("qtnets")`）開啟，過濾欄設成 `ADDR*`；直接在 Allegro 命令列輸入 `qtnets` 也一樣。
