# axl 函式參考：設計、存檔與批次程式

[← 全部類別](README.md)

共 45 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlCompileSymbol

在 symbol 編輯器中檢查並編譯目前圖檔，成功回傳 .psm 的完整路徑（17.2 實測，與官方說明的 symbol 名稱不同），出錯為 nil。做完後先前取得的 dbid 全部作廢。

`axlCompileSymbol([?symbol 名稱/nil] [?type 類型] [?silent t/nil] [?silentOnOverwrite t/nil])`（17.2、17.4、25.1）

```skill
when(axlDesignType(nil) == "SYMBOL"
  axlCompileSymbol(?symbol "qfn48_7x7" ?silent t ?silentOnOverwrite t)
)
```

### axlCurrentDesign

取得目前開啟的設計名稱，和主視窗標題列顯示的相同。尚未命名時也會有字串，例如 "unnamed"。

`axlCurrentDesign()`（17.2、17.4、25.1）

```skill
rpt = strcat(axlCurrentDesign() "_netlist.txt")
printf("report file: %s\n" rpt)
```

### axlDBCheck

不離開編輯器直接跑 DBDoctor，回傳 (錯誤數 警告數)。加 'checkOnly 就只查不修；跑完 undo 紀錄會清空。

`axlDBCheck('general/'drc/'shapes/'xnets/'all/'checkOnly/選項清單 [log port])`（17.2、17.4、25.1）

```skill
res = axlDBCheck('(general checkOnly))
when(res && plusp(car(res)) printf("%d database errors\n" car(res)))
```

### axlDBCloak

大量改線路或零件時包在外層，DRC 與連線更新會集中處理而加快。函式前要有單引號，回傳該函式的結果，舊 dbid 會失效。

`axlDBCloak('函式(參數) ['shape/'ignoreFixed/選項清單])`（17.2、17.4、25.1）

```skill
procedure(LabShift(syms) axlTransformObject(syms ?move 10.0:0.0))
caps = axlSelectByName("REFDES" "C*" t)
axlDBCloak('LabShift(caps) 'shape)
```

### axlDBControl

讀寫設計的內部控制項，例如 'drcEnable、'activeLayer。有給新值時回傳舊值，傳 nil 則列出所有控制項。

`axlDBControl(控制項符號 [新值]) 或 axlDBControl(nil)，'editingTime 給 t 是把編輯時間歸零；25.1 可用 list('dml/'gates/'off 是否重建 xnet [報告名]) 設定 'xnetState`（17.2、17.4、25.1）

```skill
prev = axlDBControl('activeLayer "ETCH/BOTTOM")
printf("was on %s, text block %L\n" prev axlDBControl('activeTextBlock))
```

### axlDBGetDesign

回傳目前設計的根 dbid，可讀 nets、components、symbols 等清單，也可用來讀寫設計層級的屬性。同一個 session 裡增刪零件後，symbols 清單不會跟著變（17.4 實測）。

`axlDBGetDesign()`（17.2、17.4、25.1）

```skill
dsn = axlDBGetDesign()
printf("%d nets, %d symbols\n" length(dsn->nets) length(dsn->symbols))
```

### axlDBGetDesignStats

回傳設計進度統計，包含零件已擺放與未擺放數、連線完成與未完成數、網路總數等；出錯回傳 nil。

`axlDBGetDesignStats()`（17.4、25.1；17.4 S024 的 PCB Editor 查無）

```skill
stats = axlDBGetDesignStats()
when(stats printf("progress: %L\n" stats))
```

### axlDBGetDesignUnits

查設計使用的單位，回傳三個元素的清單 (單位 小數位數 每單位的 dbu 數)，例如 ("mils" 2 100)；沒有開設計時為 nil。

`axlDBGetDesignUnits()`（17.2、17.4、25.1）

```skill
units = axlDBGetDesignUnits()
printf("unit=%s digits=%d\n" car(units) cadr(units))
```

### axlDBGetLock

讀取設計的鎖定資訊。沒鎖回傳 nil，有鎖則依序回傳使用者、日期、主機、等級、期限、註解與 NTP 設定。

`axlDBGetLock()`（17.2、17.4、25.1）

```skill
info = axlDBGetLock()
if(info printf("locked by %s\n" car(info)) println("not locked"))
```

### axlDBRefreshId

物件改動後，重新讀取 SKILL 端快取的屬性，不會改到設計。傳 nil 更新全部；給單一 dbid 時不會連子物件一起更新。

`axlDBRefreshId(物件 dbid 或 nil)`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "RESET_N")
axlDBRefreshId(net)
println(net->unconnected)
```

### axlDBTransactionCommit

確認交易並保留期間的修改，成功回傳 t。巢狀交易要等最外層也確認後才算數。

`axlDBTransactionCommit(交易標記)`（17.2、17.4、25.1）

```skill
txn = axlDBTransactionStart()
axlDBCreateLine(list(0:0 100:0) 5.0 "BOARD GEOMETRY/SILKSCREEN_TOP")
axlDBTransactionCommit(txn)
```

### axlDBTransactionMark

在進行中的交易設一個還原點，之後可用 axlDBTransactionOops 退到這裡；交易一結束，還原點就失效。成功回傳 t。

`axlDBTransactionMark(交易標記)`（17.2、17.4、25.1）

```skill
txn = axlDBTransactionStart()
axlDBTransactionMark(txn)  ; undo point for axlDBTransactionOops(txn)
axlDBTransactionCommit(txn)
```

### axlDBTransactionOops

把修改退到上一個還原點，沒有還原點就退到交易開頭。成功回傳 t，已經沒有東西可退則 nil。

`axlDBTransactionOops(交易標記)`（17.2、17.4、25.1）

```skill
txn = axlDBTransactionStart()
axlDBCreateLine(list(0:0 60:0) 5.0 "BOARD GEOMETRY/SILKSCREEN_TOP")
when(axlDBTransactionOops(txn) axlDBTransactionCommit(txn))  ; the line is gone
```

### axlDBTransactionRollback

放棄該次 axlDBTransactionStart 之後的修改並結束交易，回傳 t 或 nil。已經確認過的交易再呼叫仍回 t，卻什麼都沒還原；單位與精度的變更也撤不回（17.4 實測）。

`axlDBTransactionRollback(交易標記)`（17.2、17.4、25.1）

```skill
txn = axlDBTransactionStart()
axlDBCreateLine(list(0:0 100:50) 5.0 "BOARD GEOMETRY/SILKSCREEN_TOP")
axlDBTransactionRollback(txn)
```

### axlDBTransactionStart

開始一段可還原的資料庫交易，回傳巢狀深度當標記（最外層是 1，17.4 實測），失敗則 nil；存檔、開檔或程式結束會取消未確認的交易。在 ?undo 指令裡給 'undoMark，每段交易各算一步復原。

`axlDBTransactionStart(['undoMark])`（17.2、17.4、25.1）

```skill
txn = axlDBTransactionStart()
seg = axlDBCreateLine(list(0:0 0:400) 5.0 "BOARD GEOMETRY/SILKSCREEN_TOP")
if(seg axlDBTransactionCommit(txn) axlDBTransactionRollback(txn))
```

### axlDBTuneSectorSize

調整資料庫的 sector 大小以改善效能，平時由 dbdoctor 代勞。有調整就回傳新舊 sector 資訊，不需調整則 nil。

`axlDBTuneSectorSize()`（17.2、17.4、25.1）

```skill
res = axlDBTuneSectorSize()
if(res printf("retuned: %L\n" res) println("no change needed"))
```

### axlDesignFlip

傳 t 把畫面沿 Y 軸翻面顯示，傳 nil 恢復正常；只影響顯示，需啟用 OpenGL。回傳翻轉前的狀態。

`axlDesignFlip([t 或 nil])`（17.2、17.4、25.1）

```skill
was = axlDesignFlip(t)
axlDesignFlip(was)
```

### axlDesignType

查目前設計的類型。nil 得到 "LAYOUT" 或 "SYMBOL" 大類，t 得到 "PACKAGE"、"MCM" 等大寫的細類，其他符號列出可能的值。.sip 檔給 t 會得到 "SIP"，官方說明沒有列（17.2 實測）。

`axlDesignType(nil 或 t 或 'domain 或 'members 或 'symbols)`（17.2、17.4、25.1）

```skill
unless(axlDesignType(nil) == "LAYOUT"
  println("open a board first"))
```

### axlDRCGetCount

查目前設計未 waive 的 DRC 數，回傳整數。只讀現有結果，不會重新檢查，數字可能過期；關掉 drcEnable 後只剩外部 DRC，開回來也要 axlDRCUpdate 才補齊（17.4 實測）。

`axlDRCGetCount()`（17.2、17.4、25.1）

```skill
n = axlDRCGetCount()
printf("open DRC markers: %d\n" n)
```

### axlDRCItem

只檢查指定物件的 DRC。第一個引數給 nil 回傳錯誤數，給 t 回傳 DRC dbid 清單；不適合拿來掃整片板子。

`axlDRCItem(t/nil 物件 dbid 或清單)`（17.2、17.4、25.1）

```skill
u7 = axlDBFindByName('refdes "U7")
when(u7 printf("U7 errors: %L\n" axlDRCItem(nil u7->symbol)))
```

### axlDRCUpdate

整片板子重跑 DRC 並回傳錯誤數。nil 只跑即時檢查，t 連批次檢查一起跑；即時 DRC 若關著會被打開。

`axlDRCUpdate(t/nil)`（17.2、17.4、25.1）

```skill
total = axlDRCUpdate(nil)
printf("DRC after update: %L\n" total)
```

### axlDRCWaive

把 DRC 標記設為豁免（t）或取消豁免（nil），豁免時可附註解。成功回傳 t，引數有誤回傳 nil。

`axlDRCWaive(t/nil DRC dbid 或清單 [註解字串])`（17.2、17.4、25.1）

```skill
mark = car(last(axlDBGetDesign()->drcs))
when(mark axlDRCWaive(t mark "Accepted: RF keepout"))
```

### axlDRCWaiveGetCount

查設計裡已豁免的 DRC 有幾個，回傳整數。

`axlDRCWaiveGetCount()`（17.2、17.4、25.1）

```skill
printf("waived %d, active %d\n"
  axlDRCWaiveGetCount() axlDRCGetCount())
```

### axlExportXmlDBRecords

把設計參數匯出成 .prm 檔，群組給 nil 表示全部，成功回傳 t。只傳一個 nil 時改為列出可匯出的群組。

`axlExportXmlDBRecords(檔名 群組清單/nil) 或 axlExportXmlDBRecords(nil)`（17.2、17.4、25.1）

```skill
foreach(grp axlExportXmlDBRecords(nil) println(grp))
axlExportXmlDBRecords("board_setup" nil)
```

### axlGetActiveLayer

取得目前作用層，傳回「類別/子類別」字串。這是舊函式，新程式請改用 axlDBControl('activeLayer)。

`axlGetActiveLayer()`（17.2、17.4、25.1）

```skill
layerNow = axlGetActiveLayer()
unless(axlIsEtchLayer(layerNow) printf("%s is not a routing layer\n" layerNow))
```

### axlGetDrawingName

傳回目前圖檔的完整路徑，含副檔名。板檔沒開成功、停在空白設計時傳回 "unnamed"，批次程式要先核對再往下做（實測）。

`axlGetDrawingName()`（17.2、17.4、25.1）

```skill
brd = axlGetDrawingName()
printf("working file: %s\n" brd)
```

### axlImportDegassingParams

從 Excel 參數檔讀入各層的 degassing 開孔設定與層別指派。成功傳回 t，失敗為 nil。

`axlImportDegassingParams(Excel 檔名)`（25.1）

```skill
unless(axlImportDegassingParams("setup/degas_rules.xml")
    printf("degassing setup not loaded\n"))
```

### axlImportMetalFillParams

從 Excel 參數檔讀入各層的金屬填充設定與層別指派。成功傳回 t，失敗為 nil。

`axlImportMetalFillParams(Excel 檔名)`（25.1）

```skill
fillFile = "setup/fill_rules.xml"
when(isFile(fillFile) axlImportMetalFillParams(fillFile))
```

### axlImportWireProfileDefinitions

從 XML 匯入焊線 profile，同名的會被新定義覆蓋；第二個參數給 t 時把該檔設為設計的主要來源。傳回匯入筆數，出錯為 nil。

`axlImportWireProfileDefinitions(XML 檔名 設為主檔)`（17.2、17.4、25.1）

```skill
cnt = axlImportWireProfileDefinitions("./wire_loops.xml" nil)
printf("%L profile(s) imported\n" cnt)
```

### axlImportXmlDBRecords

把 .prm 參數檔套用到目前設計，沒寫路徑就從 PARAMPATH 找，過程記在 param_read.log。成功傳回 t，出錯為 nil。

`axlImportXmlDBRecords(參數檔名)`（17.2、17.4、25.1）

```skill
if(axlImportXmlDBRecords("company_colors")
    printf("parameters applied\n") printf("check param_read.log\n"))
```

### axlIsDebug

查 AXL 除錯模式是否開啟，開啟傳回 t。對應環境變數 axldebug，用 axlDebug 切換，開發時建議打開以看到較多參數警告。

`axlIsDebug()`（17.2、17.4、25.1）

```skill
dbg = axlIsDebug()
printf("AXL debug is %s\n" if(dbg "on" "off"))
```

### axlIsProductLineActive

查某條產品線目前有沒有取用授權，有就回傳 t。"PACKAGING" 涵蓋 APD 與 SIP。

`axlIsProductLineActive("SI"/"PCB"/"CONCEPT"/"ORCAD"/"APD"/"SIP"/"PACKAGING")`（17.2、17.4、25.1）

```skill
foreach(pl '("PCB" "APD" "SIP")
  printf("%s: %L\n" pl axlIsProductLineActive(pl)))
```

### axlIsProductStarted

不建議再使用，要查授權請改用 axlLicIsProductEnabled。參數與回傳值未能確認。

`axlIsProductStarted(字串)`（17.2、17.4、25.1）

```skill
axlLicIsProductEnabled('all)  ; use this one instead
```

### axlKillDesign

丟掉目前設計，換成未命名的空設計，未存的修改不會再問。成功回傳 t，舊的 dbid 全部失效。

`axlKillDesign()`（17.2、17.4、25.1）

```skill
when(axlKillDesign() println(axlCurrentDesign()))
```

### axlOpenDesign

開檔取代目前設計，回傳檔名或 nil。"wf" 直接捨棄未存修改，模式加 l 不上鎖。舊 dbid 全部失效。

`axlOpenDesign([?design 檔名] [?mode "w"/"wf"] [?noMru 不記入最近檔案] [?ignoreLock 忽略鎖定檔])`（17.2、17.4、25.1）

```skill
axlOpenDesign(?design "./rev_b/io_card.brd" ?mode "w" ?noMru t)
```

### axlOpenDesignForBatch

批次程式用的開檔，不切換選單與命令，模式意義同 axlOpenDesign。回傳檔名或 nil，舊 dbid 失效。

`axlOpenDesignForBatch(檔名 "w"/"wf")`（17.2、17.4、25.1）

```skill
when(axlOpenDesignForBatch("./panel_a.brd" "w")
  println(axlCurrentDesign()))
```

### axlOpenFindFilter

已淘汰，現在不必呼叫，只為相容舊程式保留，回傳 t。設定選取條件用 axlSetFindFilter。

`axlOpenFindFilter()`（17.2、17.4、25.1）

```skill
axlOpenFindFilter()  ; can be dropped from old code
```

### axlPurgePadstacks

清掉沒用到的 padstack（t 只清衍生的），或清掉規則 via 清單中找不到的 via（t 連未載入的也清）。回傳清除數量。

`axlPurgePadstacks('padstacks|'via t|nil)`（17.2、17.4、25.1）

```skill
n = axlPurgePadstacks('padstacks t)
printf("%d derived padstacks removed\n" n)
```

### axlRunBatchDBProgram

把目前設計存成暫存檔後執行外部批次程式，格式裡的 %s 會換成該檔名；會改板子的程式要加 ?reloadDB t。回傳 t 或錯誤碼，但 t 不保證輸出正確（17.4 跑 a2dxf 實測），要再檢查輸出檔。

`axlRunBatchDBProgram(程式名 命令列格式 [?reloadDB t|nil] [?logfile 記錄檔] [?silent t|nil] [?startMsg 訊息] [?noProgress t|nil] [?noExitMsgs t|nil] [?noLogview t|nil] [?warnProgram t|nil] [?noUnload t|nil])`（17.2、17.4、25.1）

```skill
rc = axlRunBatchDBProgram("extracta" "extracta %s parts_view.txt parts.csv" ?logfile "extract")
unless(rc == t printf("extracta failed: %L\n" rc))
```

### axlSaveDesign

存檔後繼續編輯，省略 ?design 用目前名稱，給 nil 則跳出詢問；存完先前取得的 dbid 全部失效。回傳檔名或 nil。

`axlSaveDesign([?design 檔名|nil] [?mode "nocheck"] [?noMru t|nil] [?noConfirm t|nil] [?writeModel t|nil])`（17.2、17.4、25.1）

```skill
saved = axlSaveDesign(?design "ctrl_board_r2" ?noConfirm t)
printf("saved as %L\n" saved)
```

### axlSaveEnable

查詢或切換 File > Save 是否可用。不給引數回傳目前狀態，給值則回傳原本狀態；不建議關閉。

`axlSaveEnable([t|nil])`（17.2、17.4、25.1）

```skill
unless(axlSaveEnable() axlSaveEnable(t))
```

### axlTechnologyType

判斷目前開的是哪一類工具：電路板為 "pcb"，封裝為 "mcm"，晶片 I/O 規劃為 "chipio"。

`axlTechnologyType()`（17.2、17.4、25.1）

```skill
kind = axlTechnologyType()
when(kind == "mcm" axlMsgPut("Package tool: apply die rules"))
```

### axlTriggerClear

取消 axlTriggerSet 掛上的回呼，事件與函式名要和註冊時一致。有移除回傳 t，查無此項回傳 nil。

`axlTriggerClear(事件 函式名)`（17.2、17.4、25.1）

```skill
unless(axlTriggerClear('save 'logSaveName)
  axlMsgPut("logSaveName was not registered"))
```

### axlTriggerPrint

除錯用，印出目前有哪些事件回呼掛著。固定回傳 t。

`axlTriggerPrint()`（17.2、17.4、25.1）

```skill
axlTriggerSet('exit 'cleanupOnExit)
axlTriggerPrint()
```

### axlTriggerSet

讓自己的函式在開檔、存檔、換選單等時機自動執行，函式只能收一個參數。註冊成功回傳 t；給兩個 nil 只回 nil，不會列出支援的事件（17.4 實測，與官方說明不同）。

`axlTriggerSet('open/'save/'close/'exit/'menu/'window/'xprobe/'xsection 函式名)`（17.2、17.4、25.1）

```skill
procedure(logSaveName(names) printf("Saved as %s\n" cadr(names)))
axlTriggerSet('save 'logSaveName)
```
