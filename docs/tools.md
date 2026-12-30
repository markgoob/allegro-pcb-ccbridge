# 工具與命令列

## 八個 MCP 工具

| 工具 | 用途 |
|---|---|
| `allegro_eval` | 在 live session 執行 SKILL，回傳值加 `printf` 輸出 |
| `allegro_command` | 送一條 Allegro console 命令。盡力而為：經 `allegro_sendcmd.exe` 送出，不確認有沒有執行，17.4 上實測沒有效果。改用 `allegro_eval` 送 `axlShellPost("<命令>")` 會走輪詢的通道，Allegro 閒置時執行，但仍然只回 t、命令錯誤只進 journal，事後要確認結果 |
| `allegro_status` | Allegro 是否執行中、版本、bridge 是否回應、輪詢器狀態 |
| `allegro_doc` | 官方逐函式參考，取自偵測到的安裝目錄的 `DOC/FUNCS`，不一定是執行中 session 的版本；有 QIR 的 CHANGE、NEW 頁也一併列出，那是增量版本累積的變更紀錄，不代表這一版才新增或變更 |
| `allegro_api` | 查 `axl*` 函式。內建 873 個函式的呼叫形式、用途與範例（見 [axl 函式參考](axl/README.md)），不必先建索引；再依本機產生的 `api_index.json` 查這一版是否真的有，附執行中 session 的真實 arglist，以及你自己 library 裡的呼叫點（需要 `usage_index.json`）；索引不存在時說明怎麼產生 |
| `allegro_lib` | 依本機產生的 `usage_index.json`，搜尋你自己的 SKILL library 與 Cadence 官方範例裡既有的 helper |
| `allegro_cookbook` | `basics` 加 44 個主題的配方與陷阱（非權威） |
| `allegro_guide` | 選用。查你自己放進 `CCBRIDGE_GUIDE_DIR`（預設 `docs/local/`）的 Cadence 手冊，以及 `batchdoc.py` 從本機安裝整理出的批次程式參考；沒有手冊時說明怎麼提供 |

寫任何動到資料庫的 SKILL 之前，先跑 `allegro_cookbook(topic="basics")`。查證的順序是 `allegro_doc`、`allegro_api`、`allegro_lib`、`allegro_cookbook`，來源與理由見 [knowledge.md](knowledge.md)。

## 命令列

不透過 MCP、直接用命令列也可以，以下都從 repo 根目錄執行：

```bash
python allegro_eval.py --raw "list(axlGetDrawingName() axlGetVariable(\"computername\"))"
python allegro_eval.py --design "C:/work/demo.brd" --file my_edit.il
python sendcmd.py "zoom fit"
```

`--file` 對 database 的寫入會持久化，記得包 transaction，並用 `--design` 指定設計，開著的不是那一塊就不會執行。Windows PowerShell 5.1 會吃掉傳給原生 exe 的雙引號，含雙引號的 SKILL 請用 Bash、`--file` 或 stdin。

## 實機輸出

環境是 Allegro 17.4，開著 Cadence 隨附的示範板 `demo.brd` 的複本。命令從 Claude Code 這一側送出，下面是收到的結果。

```
$ python allegro_eval.py --raw "length(axlDBGetDesign()->nets)"
status: ok
53
```

請求裡的 SKILL 出錯時，錯誤訊息會被擷取回來，通道不會卡住，下一個請求照常執行：

```
$ python allegro_eval.py --raw "axlZoomFit()"
status: error
--- output ---
*Error* axlZoomFit: too few arguments (at least 1 expected, 0 given) - nil
--- result ---
see OUTPUT section
```

會讓通道卡死的寫法，在送出前就被 [`req_check`](req-check.md) 擋下，`req.il` 不會寫入（以下省略最後兩行說明）：

```
$ python allegro_eval.py --raw "list(1 (if(t 1 2)))"
ERROR: req_check rejected the request; nothing was written or sent.
  line 3: '(if(' - SKILL calls the inner result as a function
```

## 寫 SKILL 前先知道的五件事

1. **dbid 不跨呼叫存活。** 上一次呼叫回傳的 dbid，下一次會印成 `dbid:removed`，那只表示 handle 失效，不代表物件被刪除，物件在不在要用鍵值重查。要跨呼叫指涉物件，存 net 名稱或座標這類可重查的鍵值。
2. DB 寫入要包 transaction：`axlDBTransactionStart()` 與 `axlDBTransactionCommit(mark)`。
3. 一次一個請求。Allegro 正在執行互動命令時，請求可能等到命令結束才處理，也可能立刻執行（例如 SKILL 停在 `axlEnterPoint` 時）；卡在 `shilite` 這類命令時，寫入可能被拒絕而且不報錯。寫入後要檢查回傳值並讀回確認，見 `allegro_cookbook(topic="shellpost")`。
4. `.il` 檔保持純 ASCII。
5. 請求裡要開子行程（包括 Qt 表單），改送 `axlShellPost`，不要在請求裡直接開。

完整清單與原因見 [limits.md](limits.md)。
