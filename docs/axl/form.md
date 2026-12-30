# axl 函式參考：表單、視窗與 Qt 介面

[← 全部類別](README.md)

共 148 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlControlRaise

把控制面板的 Options、Find 或 Visibility 分頁切到最前面，成功回傳 t。給 nil 可列出支援的符號。

`axlControlRaise('options/'find/'visibility/nil)`（17.2、17.4、25.1）

```skill
printf("tabs: %L\n" axlControlRaise(nil))
axlControlRaise('find)
```

### axlFormAutoResize

依目前看得到的欄位重算表單大小，隱藏或顯示欄位後呼叫。成功回傳 t，表單無效回傳 nil。

`axlFormAutoResize(表單)`（17.2、17.4、25.1）

```skill
axlFormSetFieldVisible(fw "advanced" 0)
axlFormAutoResize(fw)
```

### axlFormBuildPopup

執行中更換欄位的下拉選項，回傳值可用字串或整數，但整份清單格式要一致。成功回傳 t，失敗回傳 nil。

`axlFormBuildPopup(表單 欄位 ("文字" ...)) 或 axlFormBuildPopup(表單 欄位 (("顯示" 回傳值 [顏色] [bold/underline]) ...))`（17.2、17.4、25.1）

```skill
axlFormBuildPopup(fw "side" list(list("Top copper" 1) list("Bottom copper" 2)))
axlFormSetField(fw "side" 2)
```

### axlFormClearMouseActive

關掉表單的 MouseActive 事件，回呼不再收到滑鼠經過的通知。成功回傳 t，表單無效回傳 nil。

`axlFormClearMouseActive(表單)`（17.2、17.4、25.1）

```skill
unless(axlFormClearMouseActive(fw)
  println("form is gone"))
```

### axlFormClose

關閉表單視窗；有登記回呼的表單必須自己呼叫。成功回傳 t，早已關閉則回傳 nil。

`axlFormClose(表單)`（17.2、17.4、25.1）

```skill
when(fw->doneState != 0
  axlFormClose(fw))
```

### axlFormColorize

改變單一欄位的底色或字色。顏色可用顏色符號或板子的色號，nil 還原系統預設。成功回傳 t。

`axlFormColorize(表單 欄位 'background/'text 顏色/nil)`（17.2、17.4、25.1）

```skill
tone = if(axlDRCGetCount() > 0 then 'yellow else nil)
axlFormColorize(fw "status" 'background tone)
```

### axlFormCreate

載入 .form 檔或內嵌的表單內容，回傳表單代碼，失敗回傳 nil。這時還看不到視窗，要再呼叫 axlFormDisplay。

`axlFormCreate(識別符號 表單檔 位置/nil 回呼/nil 是否非阻塞 [是否全用字串]) 或 axlFormCreate(識別符號 (表單名 (表單內容)) 位置/nil 回呼/nil 是否非阻塞 [是否全用字串])`（17.2、17.4、25.1）

```skill
fw = axlFormCreate(gensym() "via_report.form" nil 'abPanelCB t)
when(axlIsFormType(fw) axlFormDisplay(fw))
```

### axlFormDefaultButton

指定按 Enter 時觸發哪個按鈕，或用 t/nil 開關這項功能。成功回傳 t，找不到欄位回傳 nil。

`axlFormDefaultButton(表單 按鈕欄位) 或 axlFormDefaultButton(表單 t/nil)`（17.2、17.4、25.1）

```skill
axlFormDefaultButton(fw t)
axlFormDefaultButton(fw "apply")
```

### axlFormDisplay

把建立好的表單顯示出來，欄位初值最好先填。阻塞模式會停在這裡直到表單關閉；沒給回呼時，返回前表單就自動關掉，之後讀不到欄位值。成功回傳 t。

`axlFormDisplay(表單)`（17.2、17.4、25.1）

```skill
axlFormSetField(fw "pitch" 0.5)
axlFormDisplay(fw)
```

### axlFormGetActiveField

查游標目前停在表單的哪個欄位，回傳欄位名稱，沒有則回傳 nil。

`axlFormGetActiveField(表單)`（17.2、17.4、25.1）

```skill
here = axlFormGetActiveField(fw)
when(here printf("editing %s\n" here))
```

### axlFormGetField

讀取欄位目前的值，型別依表單檔宣告而定，但 enum 欄位停在分隔列時會回傳整數 0（17.4 實測）。欄位不存在回傳 nil，未勾選的核取方塊也是 nil。

`axlFormGetField(表單 欄位)`（17.2、17.4、25.1）

```skill
gap = axlFormGetField(fw "min_gap")
if(gap printf("gap %L\n" gap) println("gap is empty"))
```

### axlFormGetFieldType

查欄位是哪一種控制項，例如 STRFILLIN、ENUMSET、GRID。欄位不存在回傳 nil。

`axlFormGetFieldType(表單 欄位)`（17.2、17.4、25.1）

```skill
foreach(f fw->fields
  printf("%s : %L\n" f axlFormGetFieldType(fw f)))
```

### axlFormGridBatch

寫入一個格線儲存格，只能在 axlFormGridSetBatch 的回呼裡用，填大量資料時較快。成功回傳 t。

`axlFormGridBatch(儲存格)`（17.2、17.4、25.1）

```skill
procedure(abOneCell(txt)
  let((c) c = axlFormGridNewCell() c->row = 1 c->col = 2
    c->value = txt axlFormGridBatch(c)))
```

### axlFormGridCancelPopup

在回呼收到 'rightpopupPre 或 'leftpopupPre 時呼叫，可取消即將彈出的選單。成功回傳 t，引數有誤回傳 nil。

`axlFormGridCancelPopup(表單 格線欄位)`（17.2、17.4、25.1）

```skill
when(fw->event == 'rightpopupPre && fw->col != 2
  axlFormGridCancelPopup(fw "nets"))
```

### axlFormGridDeleteRows

從起始列往下刪除幾列。列數給 -1 表示刪到最後，起始列給 -1 表示最後一列。成功回傳 t。

`axlFormGridDeleteRows(表單 格線欄位 起始列 列數)`（17.2、17.4、25.1）

```skill
axlFormGridDeleteRows(fw "nets" 3 2)
axlFormGridUpdate(fw "nets")
```

### axlFormGridEvents

設定格線要通知回呼哪些事件，預設只有 'rowselect。每次呼叫都會蓋掉前次設定，要一次列齊。成功回傳 t。

`axlFormGridEvents(表單 格線欄位 'rowselect/'mrowselect/'cellselect/'change/'rightpopup/'rightpopupPre/'leftpopupPre 或其清單)`（17.2、17.4、25.1）

```skill
axlFormGridEvents(fw "nets" list('rowselect 'rightpopup))
```

### axlFormGridGetCell

讀取某一格的內容。先在儲存格結構填 row 與 col，回傳填好資料的結構；格子不存在回傳 nil。

`axlFormGridGetCell(表單 格線欄位 儲存格)`（17.2、17.4、25.1）

```skill
c = axlFormGridNewCell()
progn(c->row = 2 c->col = 1)
when(axlFormGridGetCell(fw "nets" c) println(c->value))
```

### axlFormGridInsertCol

替格線加一欄，欄定義由 make_formGridCol 建立，可設 fieldType、headText、colWidth 等。加過列就不能再加欄。成功回傳 t。

`axlFormGridInsertCol(表單 格線欄位 欄定義)`（17.2、17.4、25.1）

```skill
def = make_formGridCol(?fieldType 'STRING ?fieldLength 32 ?headText "Net")
axlFormGridInsertCol(fw "nets" def)
```

### axlFormGridInsertRows

在指定列號插入幾列空白列，列號給 -1 則加在最後。成功回傳 t。

`axlFormGridInsertRows(表單 格線欄位 列號 列數)`（17.2、17.4、25.1）

```skill
cnt = length(axlDBGetDesign()->nets)
axlFormGridInsertRows(fw "nets" -1 cnt)
```

### axlFormGridNewCell

建立一個空的儲存格結構，填好 row、col、value 等屬性後交給格線函式使用，同一個結構可重複利用。

`axlFormGridNewCell()`（17.2、17.4、25.1）

```skill
c = axlFormGridNewCell()
progn(c->row = 4 c->col = 1 c->value = "VDD_IO")
axlFormSetField(fw "nets" c)
```

### axlFormGridOptions

控制格線的捲動與選取：'goto 捲到位置，'select 反白列或格，'deselectAll 全部取消。成功回傳 t。

`axlFormGridOptions(表單 格線欄位 'goto 列或列:欄) 或 axlFormGridOptions(表單 格線欄位 'select 列或列:欄) 或 axlFormGridOptions(表單 格線欄位 'deselectAll)`（17.2、17.4、25.1）

```skill
axlFormGridOptions(fw "nets" 'deselectAll)
axlFormGridOptions(fw "nets" 'select 4:1)
```

### axlFormGridReset

清空格線，連欄定義一起移除，想改欄數時用。之後要重新插入欄與列並更新顯示；成功回傳 t。

`axlFormGridReset(表單 格線欄位)`（17.2、17.4、25.1）

```skill
when(axlFormGridReset(fw "nets")
  axlFormGridInsertCol(fw "nets" make_formGridCol(?headText "Layer")))
```

### axlFormGridSelected

取得使用者選了哪些列，回傳列號清單。只能用在開啟多列選取的格線，控制項不對則回傳 nil。

`axlFormGridSelected(表單 格線欄位)`（17.2、17.4、25.1）

```skill
foreach(r axlFormGridSelected(fw "nets")
  printf("row %d is picked\n" r))
```

### axlFormGridSelectedCnt

取得多列選取格線目前選了幾列，回傳整數；控制項類型不對回傳 nil。

`axlFormGridSelectedCnt(表單 格線欄位)`（17.2、17.4、25.1）

```skill
n = axlFormGridSelectedCnt(fw "nets")
axlFormSetFieldEditable(fw "delete" n && n > 0)
```

### axlFormGridSetBatch

一次填寫許多儲存格，比逐格設定快。系統只呼叫回呼一次，在裡面用 axlFormGridBatch 寫入；回呼傳回 nil 時結果也是 nil。第四個引數會被求值，請給 nil，資料由回呼自己讀全域變數（17.4 實測）。

`axlFormGridSetBatch(表單 格線欄位 回呼函式符號 nil)，第四個引數會被求值，不要直接傳清單`（17.2、17.4、25.1）

```skill
; abCells is a global list of structures from axlFormGridNewCell
procedure(abPutCells(pvt) foreach(c abCells axlFormGridBatch(c)) t)
axlFormGridSetBatch(fw "nets" 'abPutCells nil)
```

### axlFormGridSetSelectRows

用程式選取（t）、取消（nil）或反轉（'toggle）一段列，格線要在多列選取模式。起訖都給 -1 加 nil 可全部取消；失敗回傳 nil。

`axlFormGridSetSelectRows(表單 格線欄位 起始列 結束列 t/nil/'toggle)`（17.2、17.4、25.1）

```skill
axlFormGridSetSelectRows(fw "nets" -1 -1 nil)
axlFormGridSetSelectRows(fw "nets" 2 6 t)
```

### axlFormGridUpdate

增刪列或改完儲存格後呼叫，畫面才會更新。不要放在 axlFormGridSetBatch 的回呼裡；成功回傳 t。

`axlFormGridUpdate(表單 格線欄位)`（17.2、17.4、25.1）

```skill
axlFormGridInsertRows(fw "nets" 1 1)
axlFormGridUpdate(fw "nets")
```

### axlFormInvalidateField

要求重畫某個欄位，只對自行繪圖的 THUMBNAIL 欄位有意義。成功回傳 t，失敗回傳 nil。

`axlFormInvalidateField(表單 欄位)`（17.2、17.4、25.1）

```skill
axlFormInvalidateField(fw "stackup_view")
```

### axlFormIsFieldEditable

查欄位能不能編輯，可以回傳 t，變灰或查詢失敗回傳 nil。

`axlFormIsFieldEditable(表單 欄位)`（17.2、17.4、25.1）

```skill
unless(axlFormIsFieldEditable(fw "net_name")
  println("net_name is greyed out"))
```

### axlFormIsFieldVisible

查欄位目前是否顯示，看得到回傳 t，隱藏回傳 nil。

`axlFormIsFieldVisible(表單 欄位)`（17.2、17.4、25.1）

```skill
shown = axlFormIsFieldVisible(fw "advanced")
axlFormSetFieldVisible(fw "advanced" if(shown then 0 else 1))
```

### axlFormListAddItem

在清單欄位插入項目，位置 0 是最前、-1 是最後；大量項目用字串清單一次加入較快。首次逐項加入後要再傳一次 nil 才會顯示。成功回傳 t。

`axlFormListAddItem(表單 清單欄位 字串/字串清單/nil 位置)`（17.2、17.4、25.1）

```skill
names = axlDBGetDesign()->nets~>name
axlFormListAddItem(fw "net_list" names -1)
```

### axlFormListDeleteAll

清空清單欄位的所有項目，重新填資料前使用。成功回傳 t，否則 nil。

`axlFormListDeleteAll(表單 清單欄位)`（17.2、17.4、25.1）

```skill
axlFormListDeleteAll(fw "net_list")
axlFormSetField(fw "net_list" '("VCC_CORE" "VDD_IO"))
```

### axlFormListDeleteItem

刪除清單項目，nil 表示刪最後一項。用字串刪除會回傳它原本的索引，用索引刪除回傳 t，失敗回傳 nil。

`axlFormListDeleteItem(表單 清單欄位 字串/索引/字串清單/nil)`（17.2、17.4、25.1）

```skill
idx = axlFormListDeleteItem(fw "net_list" "VDD_IO")
when(idx axlFormListSelect(fw "net_list" idx))
```

### axlFormListGetItem

依索引讀取清單項目的文字，從 0 起算，-1 是最後一項。索引無效回傳 nil。

`axlFormListGetItem(表單 清單欄位 索引)`（17.2、17.4、25.1）

```skill
tailItem = axlFormListGetItem(fw "net_list" -1)
printf("last entry: %L\n" tailItem)
```

### axlFormListGetSelCount

查多選清單選了幾項，回傳整數；欄位不是多選清單則回傳 nil。

`axlFormListGetSelCount(表單 清單欄位)`（17.2、17.4、25.1）

```skill
n = axlFormListGetSelCount(fw "net_list")
when(n printf("%d nets chosen\n" n))
```

### axlFormListGetSelItems

取得多選清單中被選取的項目，回傳字串清單；沒選或欄位類型不對回傳 nil。

`axlFormListGetSelItems(表單 清單欄位)`（17.2、17.4、25.1）

```skill
foreach(netName axlFormListGetSelItems(fw "net_list")
  println(axlDBFindByName('net netName)))
```

### axlFormListOptions

開啟清單的雙擊事件，nil 恢復成單擊。開啟後第二下點擊進回呼時 ->doubleClick 為 t。引數正確回傳 t。

`axlFormListOptions(表單 清單欄位 'doubleClick/nil)`（17.2、17.4、25.1）

```skill
axlFormListOptions(fw "net_list" 'doubleClick)
; inside the form callback:
when(fw->doubleClick axlFormClose(fw))
```

### axlFormListSelAll

把多選清單全部選取（t）或全部取消（nil）。成功回傳 t，欄位不是多選清單回傳 nil。

`axlFormListSelAll(表單 清單欄位 t/nil)`（17.2、17.4、25.1）

```skill
when(fw->curField == "pick_all"
  axlFormListSelAll(fw "net_list" t))
```

### axlFormListSelect

反白單選清單的某一項並捲到看得見的地方；nil 取消選取並回到頂端。沒選到東西回傳 nil。

`axlFormListSelect(表單 清單欄位 字串/位置/nil)`（17.2、17.4、25.1）

```skill
unless(axlFormListSelect(fw "net_list" "VCC_CORE")
  axlFormListSelect(fw "net_list" 0))
```

### axlFormMsg

印出表單檔裡以 MESSAGE 定義的訊息到表單狀態列，可像 printf 一樣代入引數。回傳印出的文字，找不到標籤回傳 nil。

`axlFormMsg(表單 訊息標籤 [格式引數 ...])`（17.2、17.4、25.1）

```skill
; form file: MESSAGE narrow 2 "Width %g is below %g"
axlFormMsg(fw "narrow" 3.5 4.0)
```

### axlFormRestoreField

把欄位退回使用者修改前的值，用在回呼裡擋掉不合理的輸入。成功回傳 t，否則 nil。

`axlFormRestoreField(表單 欄位)`（17.2、17.4、25.1）

```skill
when(fw->curField == "width" && fw->curValue < 4.0
  axlFormRestoreField(fw "width"))
```

### axlFormSetActiveField

把輸入焦點移到指定欄位。成功回傳 t，無法切換回傳 nil。

`axlFormSetActiveField(表單 欄位)`（17.2、17.4、25.1）

```skill
when(axlFormGetField(fw "net_name") == ""
  axlFormSetActiveField(fw "net_name"))
```

### axlFormSetDecimal

設定實數欄位顯示幾位小數，欄位給 nil 則套用到表單內所有實數欄位。成功回傳 t。

`axlFormSetDecimal(表單 欄位/nil 小數位數)`（17.2、17.4、25.1）

```skill
axlFormSetDecimal(fw nil 2)
axlFormSetDecimal(fw "dielectric" 4)
```

### axlFormSetEventAction

登記欄位取得焦點時要執行的函式，補足一般回呼只在值改變後才觸發的限制。回傳 t 或 nil。

`axlFormSetEventAction(表單 回呼函式符號或字串)`（17.2、17.4、25.1）

```skill
procedure(abOnEnter(fw)
  printf("entered %L\n" axlFormGetActiveField(fw)))
axlFormSetEventAction(fw 'abOnEnter)
```

### axlFormSetField

設定欄位的值，型別要符合欄位種類。清單欄位可直接給字串清單，顏色欄位給顏色符號或色號，滑桿給整數。成功回傳 t。

`axlFormSetField(表單 欄位 值/nil)`（17.2、17.4、25.1）

```skill
axlFormSetField(fw "width" 5.0)
axlFormSetField(fw "use_metric" t)
axlFormSetField(fw "lamp" 'yellow)
```

### axlFormSetFieldEditable

讓欄位可以編輯（t）或變灰（nil）。成功回傳 t，失敗回傳 nil。

`axlFormSetFieldEditable(表單 欄位 t/nil)`（17.2、17.4、25.1）

```skill
manual = axlFormGetField(fw "manual_mode")
axlFormSetFieldEditable(fw "via_name" manual)
```

### axlFormSetFieldHelpTip

設定滑鼠停在欄位上時顯示的提示，nil 會清除。表單檔加了 TOOLTIPHELP 時也能用 HTML。成功回傳 t。

`axlFormSetFieldHelpTip(表單 欄位 說明字串/nil)`（17.4、25.1）

```skill
axlFormSetFieldHelpTip(fw "width" "Trace width in mils")
```

### axlFormSetFieldLimits

限制數值欄位可輸入的範圍，給 nil 的那一端維持原設定。用在 TRACKBAR 時兩值改為刻度間隔與總格數。成功回傳 t。

`axlFormSetFieldLimits(表單 欄位 最小值/nil 最大值/nil)`（17.2、17.4、25.1）

```skill
axlFormSetFieldLimits(fw "drill_mil" 8 nil)
axlFormSetFieldLimits(fw "copies" 1 20)
```

### axlFormSetFieldVisible

顯示（1）或隱藏（0）欄位，注意引數是整數而非 t/nil。只是不給編輯的話，變灰比隱藏好。成功回傳 t。

`axlFormSetFieldVisible(表單 欄位 1/0)`（17.2、17.4、25.1）

```skill
foreach(f '("tol_plus" "tol_minus")
  axlFormSetFieldVisible(fw f 0))
```

### axlFormSetInfo

更新唯讀資訊欄位的文字，也可以改用 axlFormSetField。成功回傳 t，否則 nil。

`axlFormSetInfo(表單 資訊欄位 文字)`（17.2、17.4、25.1）

```skill
msg = sprintf(nil "%d DRC left" axlDRCGetCount())
axlFormSetInfo(fw "summary" msg)
```

### axlFormSetMouseActive

讓表單送出 MouseActive 事件，回呼可得知滑鼠移到哪個欄位。只想顯示提示時用 HELPTIP 較簡單；成功回傳 t。

`axlFormSetMouseActive(表單)`（17.2、17.4、25.1）

```skill
when(axlFormSetMouseActive(fw)
  println("hover events on"))
```

### axlFormTest

開發時直接打開 .form 檔看排版，不必寫回呼。成功回傳表單代碼，否則 nil。

`axlFormTest(表單檔名)`（17.2、17.4、25.1）

```skill
preview = axlFormTest("net_panel")
unless(preview println("net_panel.form not found"))
```

### axlFormTitle

執行中更換表單的標題列文字，太長會被截斷。成功回傳 t，失敗回傳 nil。

`axlFormTitle(表單 標題)`（17.2、17.4、25.1）

```skill
axlFormTitle(fw sprintf(nil "Net panel (%d DRC)" axlDRCGetCount()))
```

### axlFormTreeViewAddItem

新增樹狀節點並回傳節點代碼，失敗回傳 nil。父節點給 nil 就是根；代碼要留著，回呼靠 ->curValueInt 辨識節點。

`axlFormTreeViewAddItem(表單 樹狀欄位 標籤 父節點/nil 前一節點/nil [nil/t/'TVSELECT_SINGLE/'TVSELECT_2STATE/'TVSELECT_3STATE] [末端圖示] [展開圖示] [收合圖示])`（17.2、17.4、25.1）

```skill
root = axlFormTreeViewAddItem(fw "tree" "Board" nil nil)
axlFormTreeViewAddItem(fw "tree" "Power nets" root nil 'TVSELECT_2STATE)
```

### axlFormTreeViewChangeImages

更換節點的圖示，省略或 nil 用預設圖；圖示代碼由 axlFormTreeViewLoadBitmaps 取得。成功回傳 t。

`axlFormTreeViewChangeImages(表單 樹狀欄位 節點 [末端圖示] [展開圖示] [收合圖示])`（17.2、17.4、25.1）

```skill
pics = axlFormTreeViewLoadBitmaps(fw "tree" "netleaf")
axlFormTreeViewChangeImages(fw "tree" root car(pics))
```

### axlFormTreeViewChangeLabel

修改樹狀節點顯示的文字。成功回傳 t，失敗回傳 nil。

`axlFormTreeViewChangeLabel(表單 樹狀欄位 節點 新標籤)`（17.2、17.4、25.1）

```skill
axlFormTreeViewChangeLabel(fw "tree" root "Board rev C")
```

### axlFormTreeViewGetImages

取得節點使用的三個圖示代碼，依序是末端、展開、收合；失敗回傳 nil。

`axlFormTreeViewGetImages(表單 樹狀欄位 節點)`（17.2、17.4、25.1）

```skill
pics = axlFormTreeViewGetImages(fw "tree" root)
printf("open icon handle: %L\n" cadr(pics))
```

### axlFormTreeViewGetLabel

讀取樹狀節點的文字並回傳字串，失敗回傳 nil。

`axlFormTreeViewGetLabel(表單 樹狀欄位 節點)`（17.2、17.4、25.1）

```skill
txt = axlFormTreeViewGetLabel(fw "tree" fw->curValueInt)
when(txt axlFormSetInfo(fw "summary" txt))
```

### axlFormTreeViewGetParents

取得節點的所有上層節點，從根開始排成清單，方便定位而不必搜尋整棵樹。失敗回傳 nil。

`axlFormTreeViewGetParents(表單 樹狀欄位 節點)`（17.2、17.4、25.1）

```skill
chain = axlFormTreeViewGetParents(fw "tree" fw->curValueInt)
foreach(h chain println(axlFormTreeViewGetLabel(fw "tree" h)))
```

### axlFormTreeViewGetSelectState

查多選節點的勾選狀態：0 未勾、1 已勾、2 停用。單選模式或失敗都回傳 -1。

`axlFormTreeViewGetSelectState(表單 樹狀欄位 節點)`（17.2、17.4、25.1）

```skill
state = axlFormTreeViewGetSelectState(fw "tree" root)
when(state == 1 println("root is checked"))
```

### axlFormTreeViewLoadBitmaps

把 16x16 的 .bmp 圖示載入樹狀欄位備用，檔案從 BMPPATH 找。傳回圖示代碼清單，任一檔失敗就是 nil。

`axlFormTreeViewLoadBitmaps(表單 欄位名 圖檔名或圖檔名清單)`（17.2、17.4、25.1）

```skill
icons = axlFormTreeViewLoadBitmaps(fw "netTree" list("net_ok" "net_bad"))
when(icons axlFormTreeViewChangeImages(fw "netTree" hNode cadr(icons)))
```

### axlFormTreeViewSet

對樹狀欄位下指令：清空、刪除、展開、收合、選取、排序，或調整標籤編輯與勾選方式。成功傳回 t。

`axlFormTreeViewSet(表單 欄位名 'TV_DELETEITEM|'TV_EXPAND|'TV_COLLAPSE|'TV_SELECTITEM|'TV_ENSUREVISIBLE|'TV_SORTCHILDREN 項目代碼) 或 axlFormTreeViewSet(表單 欄位名 'TV_REMOVEALL|'TV_EXPAND_TOP|'TV_COLLAPSE_TOP|'TV_ENABLEEDITLABEL|'TV_NOEDITLABEL|'TV_NOSELSTATEDISPATCH|'TV_SHOWSELALWAYS|'TV_NOSHOWSELALWAYS nil) 或 axlFormTreeViewSet(表單 欄位名 'TV_MULTISELTYPE 項目代碼 ['TVSELECT_SINGLE|'TVSELECT_2STATE|'TVSELECT_3STATE])`（17.2、17.4、25.1）

```skill
axlFormTreeViewSet(fw "netTree" 'TV_SORTCHILDREN hRoot)
axlFormTreeViewSet(fw "netTree" 'TV_SELECTITEM hRoot)
```

### axlFormTreeViewSetSelectState

樹狀欄位開啟複選時，用程式勾選、取消或停用某個項目的核取方塊。成功傳回 t，失敗為 nil。

`axlFormTreeViewSetSelectState(表單 欄位名 項目代碼 t|nil|'TVSTATE_CHECKED|'TVSTATE_UNCHECKED|'TVSTATE_DISABLED)`（17.2、17.4、25.1）

```skill
foreach(h nodeHandles
    axlFormTreeViewSetSelectState(fw "netTree" h 'TVSTATE_CHECKED))
```

### axlGRPDrwBitmap

在表單繪圖區放一張 .bmp 底圖，檔案從 BMPPATH 找，之後還能往上疊畫。成功傳回 t，失敗為 nil。

`axlGRPDrwBitmap(繪圖代碼 圖檔名)`（17.2、17.4、25.1）

```skill
procedure(drawBoard(g)
    axlGRPDrwBitmap(g "board_bg")
    axlGRPDrwText(g 10:10 "rev B"))
```

### axlGRPDrwCircle

在表單繪圖區畫圓，半徑為整數，顏色與線寬取自繪圖代碼的屬性。成功傳回 t，失敗為 nil。

`axlGRPDrwCircle(繪圖代碼 圓心 半徑)`（17.2、17.4、25.1）

```skill
putprop(g "red" 'color)
axlGRPDrwCircle(g 75:75 30)
```

### axlGRPDrwInit

把表單縮圖欄位設成自訂繪圖區並登記重畫函式，重畫時會以繪圖代碼為參數呼叫它。傳回的代碼要留著，失敗為 nil。

`axlGRPDrwInit(表單 THUMBNAIL 欄位名 回呼函式名)`（17.2、17.4、25.1）

```skill
procedure(drawStack(g) axlGRPDrwRectangle(g 5:5 95:20))
stackGfx = axlGRPDrwInit(fw "stackView" "drawStack")
```

### axlGRPDrwLine

在表單繪圖區依點的順序畫直線或折線，線寬與顏色取自繪圖代碼的屬性。成功傳回 t，失敗為 nil。

`axlGRPDrwLine(繪圖代碼 點清單)`（17.2、17.4、25.1）

```skill
putprop(g 2 'width)
axlGRPDrwLine(g list(0:50 30:50 45:20 90:20))
```

### axlGRPDrwMapWindow

設定繪圖區對應的邏輯座標範圍，長寬比維持 1:1，成功傳回 t。說明頁寫先高後寬，隨附範例 axlform.il 卻像先寬後高，用前先試畫。

`axlGRPDrwMapWindow(繪圖代碼 高 寬)`（17.2、17.4、25.1）

```skill
axlGRPDrwMapWindow(g 400 400)
axlGRPDrwRectangle(g 20:20 380:200)
```

### axlGRPDrwPoly

在表單繪圖區畫多邊形，首尾沒接上會自動用直線封閉，可搭配 fill 屬性填滿。成功傳回 t，失敗為 nil。

`axlGRPDrwPoly(繪圖代碼 點清單)`（17.2、17.4、25.1）

```skill
putprop(g "orange" 'color)
axlGRPDrwPoly(g list(20:80 50:20 80:80))
```

### axlGRPDrwRectangle

在表單繪圖區畫矩形，外框或填滿由 fill 屬性決定。成功傳回 t，失敗為 nil。

`axlGRPDrwRectangle(繪圖代碼 左上點 右下點)`（17.2、17.4、25.1）

```skill
putprop(g "lightblue" 'color)
putprop(g "filled" 'fill)
axlGRPDrwRectangle(g 12:8 64:36)
```

### axlGRPDrwText

在表單繪圖區寫字，對齊方式由 text_align 屬性控制，底色由 text_bkmode 控制。成功傳回 t，失敗為 nil。

`axlGRPDrwText(繪圖代碼 位置 文字)`（17.2、17.4、25.1）

```skill
putprop(g "center" 'text_align)
axlGRPDrwText(g 100:15 sprintf(nil "%d layers" layerCount))
```

### axlGRPDrwUpdate

要求重畫，會立刻呼叫 axlGRPDrwInit 登記的函式。表單資料變動後呼叫一次即可，成功傳回 t。

`axlGRPDrwUpdate(繪圖代碼)`（17.2、17.4、25.1）

```skill
padSize = 45
axlGRPDrwUpdate(gfx)
```

### axlHttp

用外部瀏覽器開啟網址；在 Windows 上也能開已登錄關聯程式的檔案，例如 PDF。成功傳回 t，失敗為 nil。

`axlHttp(網址)`（17.2、17.4、25.1）

```skill
page = getShellEnvVar("TEAM_GUIDE_URL")
unless(page && axlHttp(page)
  printf("no page opened\n"))
```

### axlMeterCreate

開啟進度視窗，成功回傳 t。第三個參數給 t 會啟用停止鈕，有沒有按下要自己用 axlMeterIsCancelled 查；做完一定要呼叫 axlMeterDestroy。

`axlMeterCreate(標題 說明文字 可否取消 [表單檔] [第二行文字] [表單回呼])`（17.2、17.4、25.1）

```skill
axlMeterCreate("Via scan" "starting" t)
axlMeterUpdate(50 "half way")
axlMeterDestroy()
```

### axlMeterDestroy

關閉進度視窗，一併結束取消偵測。有關掉東西就回傳 t，否則 nil。

`axlMeterDestroy()`（17.2、17.4、25.1）

```skill
axlMeterCreate("Pad audit" "reading" nil)
axlMeterDestroy()
```

### axlMeterIsCancelled

在迴圈裡查使用者有沒有按下取消，按了回傳 t。建立進度視窗時要先允許取消才有作用。

`axlMeterIsCancelled()`（17.2、17.4、25.1）

```skill
when(axlMeterIsCancelled()
  axlMeterDestroy() println("stopped by user"))
```

### axlMeterUpdate

更新進度，百分比為 0 到 100 的整數。說明文字給 nil 維持不變，給空字串則清掉。成功回傳 t。

`axlMeterUpdate(百分比 說明文字 [第二行文字])`（17.2、17.4、25.1）

```skill
for(k 1 4 axlMeterUpdate(k * 25 sprintf(nil "pass %d" k)))
```

### axlSpreadsheetClose

釋放記憶體裡的試算表，之後就讀不到它的內容；沒有開啟試算表也可以呼叫，傳回 t。

`axlSpreadsheetClose()`（17.2、17.4、25.1）

```skill
when(axlSpreadsheetRead("old_bom.xml")
    println(axlSpreadsheetGetStyles())
    axlSpreadsheetClose())
```

### axlSpreadsheetDefineCell

一次設好目前工作表某一格的樣式、型別與內容，列與欄從 1 起算；成功傳回 t。

`axlSpreadsheetDefineCell(列 欄 樣式 ID 或 nil "String"/"Number"/"DateTime"/"Boolean"/"Error" 或 nil 內容字串或 nil)`（17.2、17.4、25.1）

```skill
axlSpreadsheetDefineCell(3 2 nil "Number" "47.5")
```

### axlSpreadsheetGetCell

讀取目前工作表某一格，傳回含 data、type、style 等欄位的結構；空格傳回 nil。

`axlSpreadsheetGetCell(列 欄)`（17.2、17.4、25.1）

```skill
cell = axlSpreadsheetGetCell(2 4)
when(cell printf("%s (%s)\n" cell->data cell->type))
```

### axlSpreadsheetGetRGBColorString

把 0～255 的紅綠藍數值轉成試算表樣式用的 "#rrggbb" 字串；數值超出範圍傳回 nil。

`axlSpreadsheetGetRGBColorString(紅 綠 藍)`（17.2、17.4、25.1）

```skill
amber = axlSpreadsheetGetRGBColorString(255 191 0)
axlSpreadsheetSetStyle("Amber" nil)
axlSpreadsheetSetStyleProp("Font" "Color" amber)
```

### axlSpreadsheetGetRGBForNamedColor

查試算表內建顏色名稱對應的 RGB 字串，名稱不在標準色表內就傳回 nil。

`axlSpreadsheetGetRGBForNamedColor(顏色名稱)`（17.2、17.4、25.1）

```skill
foreach(c '("navy" "olive" "teal")
    printf("%s = %L\n" c axlSpreadsheetGetRGBForNamedColor(c)))
```

### axlSpreadsheetGetStyles

列出目前試算表定義的樣式，每項是（ID 名稱）；沒有開啟試算表時傳回 nil。

`axlSpreadsheetGetStyles()`（17.2、17.4、25.1）

```skill
foreach(s axlSpreadsheetGetStyles()
    printf("%L -> %L\n" car(s) cadr(s)))
```

### axlSpreadsheetGetWorksheets

依先後順序傳回試算表裡所有工作表的名稱；一張都沒有時傳回 nil。

`axlSpreadsheetGetWorksheets()`（17.2、17.4、25.1）

```skill
unless(member("Summary" axlSpreadsheetGetWorksheets())
    println("no summary sheet"))
```

### axlSpreadsheetGetWorksheetSize

傳回目前工作表有資料的最大（列號 欄號），適合當迴圈上限；沒有工作表傳回 nil。

`axlSpreadsheetGetWorksheetSize()`（17.2、17.4、25.1）

```skill
size = axlSpreadsheetGetWorksheetSize()
for(r 1 car(size)
    println(axlSpreadsheetGetCell(r 1)->data))
```

### axlSpreadsheetInit

在記憶體建立一份空白試算表，原本開著的那份會被關掉；成功傳回 t，失敗傳回 nil。

`axlSpreadsheetInit()`（17.2、17.4、25.1）

```skill
unless(axlSpreadsheetInit()
    error("cannot start a workbook"))
```

### axlSpreadsheetRead

把磁碟上的 XML 試算表載入記憶體供查詢與修改，成功傳回 t；純文字分隔檔請用 axlSpreadsheetReadDelimited。

`axlSpreadsheetRead(檔名)`（17.2、17.4、25.1）

```skill
when(axlSpreadsheetRead("C:/work/pinmap.xml")
    println(axlSpreadsheetGetWorksheets()))
```

### axlSpreadsheetReadDelimited

把用固定字元分隔的文字檔當成試算表載入，之後一樣用 axlSpreadsheetGetCell 取值；成功傳回 t。

`axlSpreadsheetReadDelimited(檔名 分隔字元)`（17.2、17.4、25.1）

```skill
axlSpreadsheetReadDelimited("netlen.txt" "|")
println(axlSpreadsheetGetCell(1 1)->data)
```

### axlSpreadsheetSetCell

把目前工作表的某一格設為作用中，後續 axlSpreadsheetSetCellProp 都改這格；成功傳回 t。

`axlSpreadsheetSetCell(列 欄)`（17.2、17.4、25.1）

```skill
for(c 1 5
    axlSpreadsheetSetCell(1 c)
    axlSpreadsheetSetCellProp("STYLE" "Header"))
```

### axlSpreadsheetSetCellProp

修改作用中儲存格的樣式、型別、公式或內容，公式寫錯不會被擋下；成功傳回 t。

`axlSpreadsheetSetCellProp("STYLE"/"TYPE"/"FORMULA"/"VALUE" 值)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetCell(12 3)
axlSpreadsheetSetCellProp("TYPE" "Number")
axlSpreadsheetSetCellProp("FORMULA" "=SUM(R[-10]C:R[-1]C)")
```

### axlSpreadsheetSetColumnProp

設定目前工作表某欄的自動欄寬、寬度（點）或樣式，實際效果由開檔的軟體決定；成功傳回 t。

`axlSpreadsheetSetColumnProp(欄號 "AUTO_WIDTH"/"WIDTH"/"STYLE" 值)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetColumnProp(2 "WIDTH" "140")
```

### axlSpreadsheetSetDocProp

填寫試算表檔案本身的作者、日期、版本等屬性，成功傳回 t；沒開試算表或屬性名稱不對傳回 nil。

`axlSpreadsheetSetDocProp("AUTHOR"/"LAST_AUTHOR"/"DATE"/"COMPANY"/"VERSION" 值)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetDocProp("COMPANY" "Example Boards")
axlSpreadsheetSetDocProp("VERSION" "2.1")
```

### axlSpreadsheetSetRowProp

設定目前工作表某列的自動列高、高度（點）或套用樣式，成功傳回 t。

`axlSpreadsheetSetRowProp(列號 "AUTO_HEIGHT"/"HEIGHT"/"STYLE" 值)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetRowProp(1 "HEIGHT" "24")
axlSpreadsheetSetRowProp(1 "STYLE" "Header")
```

### axlSpreadsheetSetStyle

建立樣式，或把已有的樣式設為作用中以便接著改屬性；各工作表共用，成功傳回 t。

`axlSpreadsheetSetStyle(樣式 ID 顯示名稱或 nil)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetStyle("Warn" "Warning row")
axlSpreadsheetSetStyleProp("Font" "Bold" "1")
```

### axlSpreadsheetSetStyleBorder

替作用中樣式設定某一邊的框線顏色、線型與粗細，粗細是正整數（點）、以字串傳入；成功傳回 t。

`axlSpreadsheetSetStyleBorder("Left"/"Top"/"Right"/"Bottom"/"DiagonalLeft"/"DiagonalRight" 顏色或 nil "None"/"Continuous"/"Dash"/"Dot"/"DashDot"/"DashDotDot"/"SlashDashDot"/"Double" 粗細)`（17.2、17.4、25.1）

```skill
foreach(side '("Top" "Bottom")
    axlSpreadsheetSetStyleBorder(side "#336699" "Dash" "1"))
```

### axlSpreadsheetSetStyleParent

讓作用中樣式沿用另一個已定義樣式的設定，之後只寫差異即可；父樣式不存在傳回 nil。

`axlSpreadsheetSetStyleParent(父樣式 ID)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetStyle("HeaderRed" nil)
axlSpreadsheetSetStyleParent("Header")
axlSpreadsheetSetStyleProp("Font" "Color" "#cc0000")
```

### axlSpreadsheetSetStyleProp

修改作用中樣式的對齊、字型、底色、數字格式或保護屬性，值以字串傳入；成功傳回 t。

`axlSpreadsheetSetStyleProp("ALIGNMENT"/"FONT"/"FILL"/"NUMBER_FORMAT"/"PROTECTION" 屬性名稱 值)`（17.2、17.4、25.1）

```skill
axlSpreadsheetSetStyle("Length" nil)
axlSpreadsheetSetStyleProp("NUMBER_FORMAT" "Format" "0.000")
axlSpreadsheetSetStyleProp("ALIGNMENT" "Horizontal" "Right")
```

### axlSpreadsheetSetWorksheet

切換到指定工作表，不存在就加在最後面；保護旗標是 25.1 才有的引數，用來鎖住編輯。成功傳回 t。

`axlSpreadsheetSetWorksheet(工作表名稱 [保護旗標])`（17.2、17.4、25.1）

```skill
foreach(name '("Nets" "Parts" "Drills")
    axlSpreadsheetSetWorksheet(name))
```

### axlSpreadsheetWrite

把記憶體裡的試算表存成 XML 檔，檔名沒帶路徑就寫到目前工作目錄；成功傳回 t。

`axlSpreadsheetWrite(檔名)`（17.2、17.4、25.1）

```skill
when(axlSpreadsheetWrite("reports/via_count.xml")
    axlSpreadsheetClose())
```

### axlUIAppMode

查詢或切換應用模式，閒置時 'mode 為 nil。用 'set 切換會讓手上的 dbid 全部失效，用 'none 回到閒置則不會。

`axlUIAppMode('inAppMode/'mode/'commands/'none) 或 axlUIAppMode('set 模式名稱)`（17.2、17.4、25.1）

```skill
printf("current mode: %L\n" axlUIAppMode('mode))
when(member("etchedit" axlUIAppMode('commands))
  axlUIAppMode('set "etchedit"))
```

### axlUICmdPopupSet

指令一開始先登記全程會用到的右鍵選單項目，之後 axlUIPopupSet 沒列出的項目會變灰。回傳前一個選單。

`axlUICmdPopupSet(快顯選單/nil)`（17.2、17.4、25.1）

```skill
allItems = axlUIPopupDefine(nil '(("Skip layer" skipLayerCB) ("Undo last" undoLastCB) ("Quit" axlCancelEnterFun)))
axlUICmdPopupSet(allItems)
axlUIPopupSet(axlUIPopupDefine(nil '(("Quit" axlCancelEnterFun))))
```

### axlUIColorDialog

開啟選色視窗，顏色以紅綠藍三個 0 到 255 的整數表示。回傳選定的顏色，按取消為 nil。

`axlUIColorDialog(父視窗/nil 初始顏色)`（17.2、17.4、25.1）

```skill
picked = axlUIColorDialog(nil '(0 128 255))
when(picked printf("R=%d G=%d B=%d\n" car(picked) cadr(picked) caddr(picked)))
```

### axlUIConfirm

跳出訊息視窗，使用者按掉才能繼續操作；設了環境變數 noconfirm 就不會出現。固定回傳 t。

`axlUIConfirm(訊息 ['warn/'error])`（17.2、17.4、25.1）

```skill
unless(axlGetVariable("padpath")
  axlUIConfirm("padpath is empty, padstacks may be missing." 'warn))
```

### axlUIConfirmEx

和 axlUIConfirm 相同，另附「不再顯示」勾選框，用識別字串記住使用者的選擇。固定回傳 t。

`axlUIConfirmEx(訊息 識別字串/nil ['warn/'error])`（17.2、17.4、25.1）

```skill
axlUIConfirmEx("Large boards may take several minutes." "acme_report_slow" 'warn)
```

### axlUIControl

查螢幕與畫布資訊，如解析度、螢幕數、一個像素等於多少設計單位，目前各項都只能讀。傳 nil 列出項目名稱。

`axlUIControl('screen/'vscreen/'vedge/'monitors/'pixel2UserUnits [新值]) 或 axlUIControl(nil)`（17.2、17.4、25.1）

```skill
tol = 5 * axlUIControl('pixel2UserUnits)
printf("5 pixels = %g units, %d monitor(s)\n" tol axlUIControl('monitors))
```

### axlUIDataBrowse

列出設計或零件庫裡的物件供使用者單選。回傳 (名稱 dbid)，選項用 RETRIEVE_NAME 時 dbid 為 nil；取消則回傳 nil。

`axlUIDataBrowse('NET/'PADSTACK/'PACKAGE_SYMBOL/'REFDES/... 選項清單 標題 是否排序 [說明標籤] [過濾函式] [過濾參數])`（17.2、17.4、25.1）

```skill
pick = axlUIDataBrowse('REFDES '(EXAMINE_DATABASE RETRIEVE_NAME) "Choose a part" t)
when(pick printf("Chosen: %s\n" car(pick)))
```

### axlUIEditFile

用文字編輯器開檔，可由環境變數 VISUAL 或 EDITOR 換編輯器。等待模式編輯完回傳 t，否則立即回傳視窗代碼；失敗為 nil。

`axlUIEditFile(檔名 標題字串 是否等待)`（17.2、17.4、25.1）

```skill
when(axlUIEditFile("./rules_note.txt" "Rules note" t)
  axlUIWPrint(nil "Editor closed, reading the notes again."))
```

### axlUIGetUserData

取得互動指令共用的資料物件，回呼可從中得知使用者是否取消、目前的右鍵選單等。失敗為 nil。

`axlUIGetUserData()`（17.2、17.4、25.1）

```skill
ud = axlUIGetUserData()
when(ud println(ud->?))
```

### axlUIMenuChange

修改既有選單項目的啟用、勾選、顯示文字或執行指令，一次可改多項。成功回傳 t，失敗為 nil。

`axlUIMenuChange(選單代碼 'enable/'check/'display/'command 值 [選項 值 ...])`（17.2、17.4、25.1）

```skill
item = axlUIMenuFind(nil "status")
when(item axlUIMenuChange(item 'display "Design Status..." 'enable t))
```

### axlUIMenuDebug

檢查 axlUIMenuRegister 用的除錯函式：'list 回傳排隊中的選單，'clear 清空佇列，'trigger 連選單回呼一併清除。

`axlUIMenuDebug(['list/'clear/'trigger])`（17.2、17.4、25.1）

```skill
printf("Queued menus: %L\n" axlUIMenuDebug('list))
```

### axlUIMenuDelete

從主選單拿掉一個項目或整組子選單，代碼先用 axlUIMenuFind 查。成功回傳 t，失敗為 nil。

`axlUIMenuDelete(選單代碼)`（17.2、17.4、25.1）

```skill
old = axlUIMenuFind(nil "my_old_tool")
when(old axlUIMenuDelete(old))
```

### axlUIMenuDump

把主視窗現有選單存成檔案，當作客製選單的底稿；加 'print 只輸出指令。會直接蓋掉舊檔，回傳完整檔名或 nil。

`axlUIMenuDump(選單檔名/nil ['print])`（17.2、17.4、25.1）

```skill
saved = axlUIMenuDump("./menu_backup")
printf("Menu written to %L\n" saved)
```

### axlUIMenuFind

用指令字串或位置找選單項目，位置從 0 起算，負數由尾端倒數；25.1 可加 'displayText 改以顯示文字尋找。回傳供增刪改使用的代碼，找不到為 nil。

`axlUIMenuFind(上層代碼/nil 指令字串/位置 ['top/'bottom/'displayText])`（17.2、17.4、25.1）

```skill
spot = axlUIMenuFind(nil "zoom fit" 'bottom)
unless(spot axlMsgPut("Menu entry not found"))
```

### axlUIMenuInsert

在選單加入指令、分隔線或子選單，也可用清單一次加多項。成功回傳 t，建子選單則回傳新代碼；失敗為 nil。

`axlUIMenuInsert(選單代碼/nil 顯示文字 指令) 或 axlUIMenuInsert(選單代碼/nil 'separator) 或 axlUIMenuInsert(選單代碼/nil 'popup 顯示文字) 或 axlUIMenuInsert(選單代碼/nil 'end) 或 axlUIMenuInsert(選單代碼/nil 項目清單)`（17.2、17.4、25.1）

```skill
toolsEnd = axlUIMenuFind(nil 4 'bottom)
axlUIMenuInsert(toolsEnd '(("Net report" "netrpt") ("Via report" "viarpt")))
```

### axlUIMenuLoad

把主視窗選單換成指定檔案的內容，主要用來測試客製選單，相對檔名依 MENUPATH 尋找。回傳原選單名稱，失敗為 nil。

`axlUIMenuLoad(選單檔名/nil)`（17.2、17.4、25.1）

```skill
prev = axlUIMenuLoad("lab_menu")
when(prev printf("Replaced menu %s\n" prev))
```

### axlUIMenuRegister

登記自訂選單項目，之後 Allegro 每次載入選單都會自動插入；不可在事件回呼裡呼叫。成功回傳 t，失敗為 nil。

`axlUIMenuRegister(指令字串/位置 項目清單 ['top/'bottom])`（17.2、17.4、25.1）

```skill
axlUIMenuRegister(3 '(separator ("Board summary" "labsum")) 'bottom)
```

### axlUIMultipleChoice

跳出清單請使用者從多個答案挑一個，選完才繼續。回傳從 0 起算的序號，出錯為 nil。

`axlUIMultipleChoice(問題 答案清單 [標題])`（17.2、17.4、25.1）

```skill
sides = '("Top only" "Bottom only" "Both")
n = axlUIMultipleChoice("Report which side?" sides "Side")
when(n printf("Side: %s\n" nth(n sides)))
```

### axlUIPopupDefine

建立右鍵選單，或在既有選單後面追加項目；"MENU_SEPARATOR" 配 nil 是分隔線。回傳選單代碼，失敗為 nil。

`axlUIPopupDefine(既有選單/nil ((顯示文字 回呼) ...))`（17.2、17.4、25.1）

```skill
mnu = axlUIPopupDefine(nil '(("Next pad" nextPadCB) ("MENU_SEPARATOR" nil)))
mnu = axlUIPopupDefine(mnu '(("Quit" axlCancelEnterFun)))
```

### axlUIPopupDump

把主視窗目前的選單寫成檔案，傳回完整檔名，沒寫成則為 nil。給 'print 只列出指令，方便比對新舊選單；同名檔會直接覆寫，不會詢問。

`axlUIPopupDump(選單檔名/nil ['print/選單狀態] [選單類型])`（17.2、17.4、25.1）

```skill
full = axlUIPopupDump("pcb_menu_full")
cmds = axlUIPopupDump("pcb_menu_cmds" 'print)
printf("%L\n%L\n" full cmds)
```

### axlUIPopupSet

換掉畫布上的右鍵選單，nil 為取消。回傳換掉前的選單，用完可以拿來還原。

`axlUIPopupSet(快顯選單/nil)`（17.2、17.4、25.1）

```skill
before = axlUIPopupSet(axlUIPopupDefine(nil '(("Stop" axlCancelEnterFun))))
pt = axlEnterPoint()
axlUIPopupSet(before)
```

### axlUIPrompt

跳出輸入框請使用者打一行字，可帶預設值，或用 'password 遮住內容。回傳輸入的字串，取消為 nil。

`axlUIPrompt(訊息 [預設值/'password])`（17.2、17.4、25.1）

```skill
txt = axlUIPrompt("Minimum line width" "0.1")
when(txt minWidth = atof(txt))
```

### axlUIViewFileCreate

開一個視窗顯示檔案內容，預設 24 列 80 欄；檔名給空字串會顯示最近的紀錄檔。回傳視窗代碼，失敗為 nil。

`axlUIViewFileCreate(檔名 標題 關閉時刪檔 [列欄數] [視窗位置] [關閉後顯示的視窗])`（17.2、17.4、25.1）

```skill
rpt = axlUIViewFileCreate("./netlist_check.txt" "Netlist check" nil '(40 100))
```

### axlUIViewFileReuse

讓已開的檔案檢視視窗改顯示另一個檔案，視窗若被關掉會照原位置重開。成功回傳 t，視窗無法使用為 nil。

`axlUIViewFileReuse(檢視視窗 檔名 標題 關閉時刪檔 [關閉後顯示的視窗])`（17.2、17.4、25.1）

```skill
rpt = axlUIViewFileCreate("./pins.txt" "Pins" nil)
unless(axlUIViewFileReuse(rpt "./vias.txt" "Vias" nil)
  axlMsgPut("Viewer is gone"))
```

### axlUIViewFileScrollTo

把檢視視窗捲到某一行：0 是開頭，-1 是結尾，-2 只查行數。回傳視窗內行數，但 HTML 檢視器的數字不可靠。

`axlUIViewFileScrollTo(檢視視窗 行號)`（17.2、17.4、25.1）

```skill
rpt = axlUIViewFileCreate("./pins.txt" "Pins" nil)
printf("Viewer lines: %L\n" axlUIViewFileScrollTo(rpt -2))
```

### axlUIWBeep

發出提示音，引起使用者注意。

`axlUIWBeep()`（17.2、17.4、25.1）

```skill
when(null(axlGetSelSet()) axlUIWBeep())
```

### axlUIWBlock

程式停在這裡等指定視窗關閉，期間其他視窗都不能操作。成功回傳 t，視窗無效或早已關閉為 nil。

`axlUIWBlock(視窗)`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./readme_first.txt" "Read me" nil '(20 60) list('block))
axlUIWBlock(win)
```

### axlUIWClose

用程式關掉視窗，可給代碼，或 script 中 setwindow 所用的名稱。成功回傳 t，已關閉或不是視窗為 nil。

`axlUIWClose(視窗/視窗名稱)`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./pins.txt" "Pins" nil)
unless(axlUIWClose(win) axlMsgPut("Window was already closed"))
```

### axlUIWCloseAll

一次關閉所有非常駐的對話框與文字視窗，正在等使用者回應的視窗關不掉。固定回傳 t。

`axlUIWCloseAll()`（17.2、17.4、25.1）

```skill
axlUIWCloseAll()
axlUIWPrint(nil "Dialogs closed, ready to start.")
```

### axlUIWDisableQuit

停用視窗系統選單的關閉功能，避免使用者中途關掉它。視窗有效回傳 t，無效為 nil。

`axlUIWDisableQuit(視窗)`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./progress.txt" "Progress" nil)
axlUIWDisableQuit(win)
```

### axlUIWExpose

要求把視窗叫到最前面，nil 為主視窗；17.4 實測想把 Allegro 主視窗拉到前景時，被 Windows 前景鎖擋下、上不來（與官方說明不同）。成功回傳 t，不是視窗為 nil。

`axlUIWExpose(視窗/nil)`（17.2、17.4、25.1）

```skill
axlUIWExpose(nil)
axlUIWPrint(nil "Select the next net.")
```

### axlUIWExposeByName

依名稱把視窗還原並拉到最前面，表單名稱不加 form. 前綴；名稱可能隨版本改變。找到回傳 t（25.1 遇到 SKILL 表單改回傳表單代碼），否則為 nil。

`axlUIWExposeByName(視窗名稱)`（17.2、17.4、25.1）

```skill
unless(axlUIWExposeByName("cmgr")
  axlMsgPut("Constraint Manager is not open"))
```

### axlUIWHelpRegister

替自訂指令或表單（form.表單名）登記 txt、html 或 pdf 說明檔。只給名稱是查詢，給空字串是取消，nil 列出所有登記。

`axlUIWHelpRegister(指令名稱 說明檔) 或 axlUIWHelpRegister(指令名稱) 或 axlUIWHelpRegister(指令名稱 "") 或 axlUIWHelpRegister(nil)`（17.2、17.4、25.1）

```skill
axlCmdRegister("labsum" 'labSummary)
axlUIWHelpRegister("labsum" "help/labsum.pdf")
```

### axlUIWIconify

第二個參數給 t 把視窗最小化，給 nil 還原，子視窗會跟著動；第一個參數 nil 為主視窗。成功回傳 t，找不到為 nil。

`axlUIWIconify(視窗/視窗名稱/nil t/nil)`（17.2、17.4、25.1）

```skill
axlUIWIconify(nil t)
axlUIWIconify(nil nil)
```

### axlUIWIsIconic

查視窗是不是最小化狀態，nil 為主視窗，尚不支援 Constraint Manager。是則回傳 t，否則為 nil。

`axlUIWIsIconic(視窗/視窗名稱/nil)`（17.2、17.4、25.1）

```skill
when(axlUIWIsIconic(nil) axlUIWIconify(nil nil))
```

### axlUIWIsWindow

用 script 中 setwindow 的名稱查視窗是否開著。開著回傳 t，沒開為 nil。

`axlUIWIsWindow(視窗名稱)`（17.2、17.4、25.1）

```skill
when(axlUIWIsWindow("cmgr")
  axlUIWPrint(nil 'warn "Close Constraint Manager before running this tool."))
```

### axlUIWMove

把視窗左上角移到指定的螢幕像素座標，nil 為主視窗。成功回傳 t，不是視窗為 nil。

`axlUIWMove(視窗/視窗名稱/nil 左上角座標)`（17.2、17.4、25.1）

```skill
axlUIWMove(nil list(200 120))
```

### axlUIWPerm

決定換開另一個設計時視窗要不要留著，預設會自動關閉；只給視窗則是查詢。回傳原本的設定。

`axlUIWPerm(視窗 [t/nil])`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./checklist.txt" "Checklist" nil)
unless(axlUIWPerm(win) axlUIWPerm(win t))
```

### axlUIWPrint

在視窗的訊息列顯示一行字，格式寫法同 printf，nil 為主視窗。成功回傳 t，不是視窗為 nil。

`axlUIWPrint(視窗/nil ['info0/'info1/'warn/'error/'fatal] 格式字串 [值 ...])`（17.2、17.4、25.1）

```skill
cnt = length(axlDBGetDesign()->nets)
axlUIWPrint(nil 'warn "Design has %d nets" cnt)
```

### axlUIWRedraw

重畫指定視窗，nil 為主視窗。成功回傳 t，視窗無效或已關閉為 nil。

`axlUIWRedraw(視窗/nil)`（17.2、17.4、25.1）

```skill
axlClearSelSet()
axlUIWRedraw(nil)
```

### axlUIWSetHelpTag

在對話框原有的說明標籤後面以句點接上自己的標籤；現在多半改用 axlUIWHelpRegister。成功回傳 t，參數有誤為 nil。

`axlUIWSetHelpTag(視窗 說明標籤)`（17.2、17.4、25.1）

```skill
frm = axlFormCreate('labForm "labsum.form" nil 'labFormCB t)
when(frm axlUIWSetHelpTag(frm "summary"))
```

### axlUIWSetParent

指定子視窗的父視窗，父視窗關閉或最小化時它會跟著，也會一直疊在上面。成功回傳 t，視窗不合法為 nil。

`axlUIWSetParent(子視窗 父視窗/nil)`（17.2、17.4、25.1）

```skill
mainWin = axlUIViewFileCreate("./summary.txt" "Summary" nil)
subWin = axlUIViewFileCreate("./detail.txt" "Detail" nil)
axlUIWSetParent(subWin mainWin)
```

### axlUIWShow

顯示或隱藏視窗，'showna 是顯示但不搶焦點；選項給 nil 可看有哪些值。成功回傳 t，失敗為 nil。

`axlUIWShow(視窗/nil 'show/'showna/'hide/nil)`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./log.txt" "Log" nil)
axlUIWShow(win 'hide)
axlUIWShow(win 'showna)
```

### axlUIWSize

查視窗外框的位置與大小，單位是像素。回傳 ((x y) (寬 高))，不是視窗為 nil。

`axlUIWSize(視窗/nil)`（17.2、17.4、25.1）

```skill
box = axlUIWSize(nil)
when(box printf("Main window: %d x %d\n" car(cadr(box)) cadr(cadr(box))))
```

### axlUIWTimerAdd

設定計時器，到時呼叫 回呼(視窗 計時器 經過毫秒)，時間不精準，介面在處理事件時才會觸發，-nograph 下完全不跑（17.4 實測）。回傳計時器代碼或 nil。

`axlUIWTimerAdd(視窗/nil 毫秒 只觸發一次 回呼)`（17.2、17.4、25.1）

```skill
procedure(remindSave(win tid ms) axlUIWPrint(nil "Time to save your work."))
saveTimer = axlUIWTimerAdd(nil 60000 t 'remindSave)
```

### axlUIWTimerRemove

停掉 axlUIWTimerAdd 建立的計時器。成功回傳 t，計時器無效為 nil。

`axlUIWTimerRemove(計時器)`（17.2、17.4、25.1）

```skill
tid = axlUIWTimerAdd(nil 5000 nil 'pollStatus)
axlUIWTimerRemove(tid)
```

### axlUIWUpdate

程式長時間運算時，強制把視窗的變更先畫出來，nil 為主視窗。成功回傳 t，視窗無效為 nil。

`axlUIWUpdate(視窗/nil)`（17.2、17.4、25.1）

```skill
foreach(net axlDBGetDesign()->nets
  axlUIWPrint(nil "Checking %s" net->name)
  axlUIWUpdate(nil))
```

### axlUIYesNo

跳出是非題視窗，選是回傳 t，選否為 nil，最後一個參數是預設答案。設了 noconfirm 時直接採用預設答案。

`axlUIYesNo(訊息 [標題] ['yes/'no])`（17.2、17.4、25.1）

```skill
when(axlUIYesNo("Delete 12 dangling lines?" "Cleanup" 'no)
  axlMsgPut("Cleanup started"))
```

### axlUIYesNoCancel

跳出是、否、取消三選一的視窗，預設答案為 'yes。回傳 1 是、0 否、2 取消。

`axlUIYesNoCancel(訊息 [標題] ['yes/'no/'cancel])`（17.2、17.4、25.1）

```skill
case(axlUIYesNoCancel("Save report before closing?" "Report" 'cancel)
  (1 axlMsgPut("Saving"))
  (0 axlMsgPut("Discarded")))
```
