# 安全與資料

![兩個資料夾的寫入權限，決定誰能在你的 Allegro 裡執行程式碼](img/trust.svg)

## 誰能在你的 Allegro 裡執行程式碼

ccbridge 沒有帳號或密碼，也不開網路埠，擋住別人的只有 Windows 的資料夾權限。有兩個資料夾要看：

- **IO 目錄**（`%USERPROFILE%\.ccbridge\<電腦名>`）。`ccbridge.il` 開始輪詢之後（文件裡稱為「武裝」，由這個目錄裡的空檔 `enable` 或 `ccbridgewatch` 命令啟動），任何丟進 `req.il` 的 SKILL 都會執行。它放在你自己的使用者資料夾底下，那裡預設只有你、SYSTEM 與系統管理員寫得進去。
- **SKILL 載入路徑**（常見的是 `C:\SPB_Data\pcbenv`）。Allegro 啟動時會執行這裡的 `ccbridge.il` 與 `allegro.ilinit`。`C:\SPB_Data` 常常沿用寬鬆的繼承權限，別的帳號改得了這兩個檔，一樣能在你的 Allegro 裡執行程式碼。這個風險和裝不裝 ccbridge 無關，原本就在，建議請系統管理員收緊。

ccbridge 執行時不會檢查權限，要自己用 `icacls` 看，做法見[安裝](install.md)第 1 步。要把 IO 目錄放到別的地方，得自己收緊權限，見 [deploy.md](deploy.md) 的「IO 目錄放在別的地方時」。

`enable` 不要放進會自動同步到其他機器的目錄。預設路徑裡有電腦名，漫遊的使用者資料夾才不會把它帶到另一台去武裝。使用者資料夾若有雲端硬碟或其他工具在同步，先確認 `.ccbridge` 不在同步範圍內。其他殘留風險，例如擁有寫入權限的帳號可以讓通道停擺，見 [bridge-v2.md](bridge-v2.md) 的「殘留風險與信任邊界」。

## 請求能做到什麼

送進去的 SKILL 用你的 Windows 帳號執行，能改開著的板子，沒有確認步驟。`allegro_command` 送的是 console 命令，也沒有 `design` 檢查。[`req_check`](req-check.md) 只擋會讓通道卡死的寫法，不判斷這段 SKILL 會不會改壞設計。請 Claude 把寫入包進 transaction，重要的板子先備份或用複本。

## 哪些內容會送進模型

MCP 工具的回覆會交給 AI 模型，包含 SKILL 的回傳值與輸出，也就是你查到的設計資料。`allegro_doc`、`allegro_guide` 還會送出本機 Cadence 安裝與手冊裡的文字。建了 `usage_index.json` 之後，`allegro_lib` 與 `allegro_api` 會送出你自己 SKILL library 與 Cadence 官方範例的程式碼片段。使用前先確認 Cadence 的授權條款，以及你所屬單位的 AI 與資料政策。

## 哪些檔案不要提交

`api_index.json`、`usage_index.json` 與 `docs/local/` 裡的手冊都是在你的機器上產生或放進去的，`.gitignore` 已經排除。用 `--out` 或 `CCBRIDGE_GUIDE_DIR` 改了位置的話，請放在 repo 以外，或放在 `docs/local/` 底下。
