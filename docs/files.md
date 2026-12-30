# 檔案一覽

| 檔案 | 內容 |
|---|---|
| `skill/ccbridge.il` | SKILL 端，註冊 5 個 Allegro 命令 |
| `mcp_server.py` | MCP stdio server（純 Python 標準函式庫，無相依） |
| `allegro_eval.py` | CLI 與核心 transport |
| `bridge_io.py` | client 端的檔案 I/O：原子寫入、`client.lock`、讀 SKILL 寫的檔案 |
| `req_check.py` | 請求檔守門，`allegro_eval` 送出前自動呼叫，也可單獨當 CLI 用 |
| `sendcmd.py` | 送單一 Allegro console 命令 |
| `cadence.py` | 安裝路徑偵測，唯一知道 Cadence 裝在哪的地方；`allegro_eval`、`indexer`、`mcp_server`、`cookbook` 都向它問路 |
| `docs/axl/` | 873 個 `axl*` 函式的簡短參考，`allegro_api` 直接讀這些頁面，請保留標題與程式碼區塊的格式 |
| `cookbook.py` | 配方庫（`allegro_cookbook` 工具的內容） |
| `indexer.py` | 索引產生器：掃描你自己的 SKILL library 資料夾與 Cadence 官方範例（唯讀）產生 `usage_index.json`；加 `--api-index` 時透過 bridge 從執行中的 Allegro 產生 `api_index.json`。兩個檔都不入庫 |
| `batchdoc.py` | 從本機安裝的 `share/pcb/batchhelp` 產生批次程式參考，放進 `CCBRIDGE_GUIDE_DIR`（預設 `docs/local/`，不入庫）給 `allegro_guide` 讀 |
| `qtform/` | Qt 表單：SKILL 端、Python host、示範與測試 |
| `tools/allegro_dialog_watch.ps1` | 啟動對話框自動處理，附離線測試 |
| `tests/` | 離線測試與 17.4 真實回應的位元組（`tests/fixtures/real17_4/`；探測用的 IO 目錄路徑換成了 `<TEMP>`，其餘原樣保留） |
| `docs/` | README 列出的文件與插圖；`docs/local/` 是放你自己手冊的地方，不入庫 |

`cookbook.py` 與本機產生的 `api_index.json`、`usage_index.json` 是知識資產，`qtform/` 與 `tools/` 是獨立的配套工具，其餘是管道本身。
