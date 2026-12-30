# axl 函式參考：命令、互動輸入與訊息

[← 全部類別](README.md)

共 52 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlAddSimpleMoveDynamics

加入一個跟著游標整體移動、不會變形的預覽圖形，可多次呼叫疊加。成功回傳 t。

`axlAddSimpleMoveDynamics(游標原點 路徑 "path"|"box" [?ref_point 旋轉參考點] [?color "CLASS/SUBCLASS"|'ratsnestColor|'activeLayerColor])`（17.2、17.4、25.1）

```skill
axlClearDynamics()
frame = axlPathStart(list(0:0 120:0 120:60 0:60 0:0))
axlAddSimpleMoveDynamics(0:0 frame "path" ?color 'activeLayerColor)
```

### axlAddSimpleRbandDynamics

加入一端固定、另一端跟著游標伸縮的橡皮筋預覽，要搭配 axlEnterPoint 這類輸入函式使用。成功回傳 t。

`axlAddSimpleRbandDynamics(固定點 "類型" [?origin 旋轉中心] [?var_point 可變點] [?lastPath 前一段路徑] [?width 線寬] [?color 顏色])，類型為 "directline" "horizline" "vertline" "arc" "circle" "box" "path" "fixedline"`（17.2、17.4、25.1）

```skill
axlClearDynamics()
axlAddSimpleRbandDynamics(1000:1000 "box" ?var_point 1200:1100)
corner = axlEnterPoint(?prompts '("Pick the opposite corner"))
```

### axlBuildClassPopup

把 Allegro 全部的 class 填進表單欄位的下拉選單，不必自己維護清單。參數沒錯就回傳 t。

`axlBuildClassPopup(表單 "欄位名")`（17.2、17.4、25.1）

```skill
procedure(FillClassField(form)
  axlBuildClassPopup(form "layerClass"))
```

### axlBuildSubclassPopup

把指定 class 底下的 subclass 填進表單欄位的下拉選單。參數沒錯就回傳 t。

`axlBuildSubclassPopup(表單 "欄位名" "class 名")`（17.2、17.4、25.1）

```skill
procedure(ShowGeomLayers(form)
  axlBuildSubclassPopup(form "silkLayer" "PACKAGE GEOMETRY"))
```

### axlCancelEnterFun

中斷正在等使用者點選的輸入函式，且不交回座標，多半掛在取消選單的 callback。成功回傳 t。

`axlCancelEnterFun()`（17.2、17.4、25.1）

```skill
axlCmdRegister("quit_pick" 'axlCancelEnterFun ?cmdType "sub_cmd")
```

### axlCancelOff

停止偵測使用者中斷，每次 axlCancelOn 都要在同一個函式裡配一次。回傳 t。

`axlCancelOff()`（17.2、17.4、25.1）

```skill
axlCancelOn()
foreach(n axlDBGetDesign()->nets unless(axlCancelTest() println(n->name)))
axlCancelOff()
```

### axlCancelOn

開始偵測使用者中斷，讓長迴圈可以提早結束；啟用期間不能向使用者要輸入，否則會卡死。回傳 t。

`axlCancelOn()`（17.2、17.4、25.1）

```skill
axlCancelOn()
hit = exists(n axlDBGetDesign()->nets axlCancelTest() || n->name == "VBUS")
axlCancelOff()
```

### axlCancelTest

在 axlCancelOn 之後查使用者是否按了取消，按過回傳 t，否則 nil。呼叫太頻繁會拖慢程式。

`axlCancelTest()`（17.2、17.4、25.1）

```skill
axlCancelOn()
exists(s axlDBGetDesign()->symbols progn(println(s->name) axlCancelTest()))
axlCancelOff()
```

### axlCmdList

列出目前用 axlCmdRegister 登錄的指令，回傳 ((指令名 函式名) ...)，都沒有則為 nil。

`axlCmdList()`（17.2、17.4、25.1）

```skill
foreach(c axlCmdList()
  printf("%s calls %s\n" car(c) cadr(c)))
```

### axlCmdRegister

把 SKILL 函式變成 Allegro 指令，預設為互動型；同名內建指令會被遮住，指令後面的字以字串參數傳入。?undo t 讓指令可復原，只對互動型有效。成功回傳 t。

`axlCmdRegister("指令名" 'callback [?cmdType "interactive"|"general"|"sub_cmd"] [?doneCmd 函式] [?cancelCmd 函式] [?undo t|nil])`（17.2、17.4、25.1）

```skill
procedure(CountNets() printf("%d nets\n" length(axlDBGetDesign()->nets)))
axlCmdRegister("count_nets" 'CountNets ?cmdType "general")
```

### axlCmdUnregister

移除用 axlCmdRegister 登錄的指令，若曾遮住內建指令，內建的會恢復可用。成功回傳 t。

`axlCmdUnregister("指令名")`（17.2、17.4、25.1）

```skill
when(assoc("count_nets" axlCmdList())
  axlCmdUnregister("count_nets"))
```

### axlCursorGet

讀游標目前位置，t 得到螢幕像素（整數），nil 得到設計座標（浮點數）。無圖形介面執行時結果沒有意義。

`axlCursorGet(t/nil)`（17.2、17.4、25.1）

```skill
pt = axlCursorGet(nil)
printf("cursor at X=%L Y=%L\n" car(pt) cadr(pt))
```

### axlCursorWarp

把游標移到指定點，t 表示座標是像素，nil 表示設計單位。設計座標必須落在目前視窗範圍內，否則回傳 nil。

`axlCursorWarp(t/nil 座標)`（17.2、17.4、25.1）

```skill
ll = car(axlWindowBoxGet())
axlCursorWarp(nil list(car(ll) + 100.0 cadr(ll) + 100.0))
```

### axlDrawObject

把被 axlEraseObject 從畫面擦掉的物件畫回來。有畫出東西回傳 t，dbid 無效或本來就顯示則 nil。

`axlDrawObject(dbid 或 dbid 清單)`（17.2、17.4、25.1）

```skill
syms = axlDBGetDesign()->symbols
axlEraseObject(syms)
axlDrawObject(syms)
```

### axlDynamicsObject

讓物件黏在游標上跟著移動，搬移或放置指令用，有加入回傳 t，數量多會拖慢畫面。axlLoadSymbol 載入的定義若沒放置，日後會從設計中移除。

`axlDynamicsObject(物件或 symbol 定義的 dbid/清單 [參考點])，沒給參考點就以游標位置為準`（17.2、17.4、25.1）

```skill
axlClearDynamics()
axlDynamicsObject(axlGetSelSet() 1000:1000)
```

### axlEnterAngle

以頂點到參考點為基準線，請使用者點選另一邊，回傳夾角度數；沒點選回傳 nil。已給 ?angle 就不再詢問。

`axlEnterAngle(頂點 [?prompts 提示清單] [?refPoint 參考點] [?angle 角度] [?lockAngle 起始鎖定角])`（17.2、17.4、25.1）

```skill
ang = axlEnterAngle(500:500 ?prompts list("Pick direction")
  ?refPoint 900:500)
when(ang printf("angle = %g\n" ang))
```

### axlEnterBox

請使用者拉一個矩形，回傳左下與右上兩點的清單。?points 可先給一點或兩點，兩點都給就不詢問。

`axlEnterBox([?prompts 提示清單] [?points 點清單])`（17.2、17.4、25.1）

```skill
box = axlEnterBox(?prompts list("Window corner 1" "Window corner 2"))
when(box printf("LL %L  UR %L\n" car(box) cadr(box)))
```

### axlEnterEvent

等待下一個滑鼠或選單事件並回傳事件結構，看 ->type 與 ->xySnap。DONE、CANCEL 一定會送來，收到 CANCEL 須結束程式；用右鍵 snap 選單點選時，xy 也是 snap 後的點。

`axlEnterEvent(事件清單/nil 提示字串/nil 是否鎖格點)`（17.2、17.4、25.1）

```skill
ev = axlEnterEvent(list('PICK 'STARTDRAG) "Pick a pad" t)
when(ev->type == 'PICK println(ev->xySnap))
```

### axlEnterPath

請使用者點出一段路徑，回傳 path 結構，結束時回傳 nil。把上次結果交給 ?lastPath 可以一段段接下去。

`axlEnterPath([?prompts 提示清單] [?points 點清單] [?lastPath 既有路徑] [?gridSnap t/nil])`（17.2、17.4、25.1）

```skill
p = axlEnterPath(?prompts list("Next vertex") ?gridSnap t)
when(p printf("%d segments\n" length(axlPathGetPathSegs(p))))
```

### axlEnterPoint

請使用者點一個位置並回傳座標，沒點選回傳 nil。改給 ?points 加 ?gridSnap t，可單純把座標對齊格點。

`axlEnterPoint([?prompts 提示清單] [?points 點清單] [?gridSnap t/nil])`（17.2、17.4、25.1）

```skill
ctr = axlEnterPoint(?prompts list("Pick via center") ?gridSnap t)
if(ctr println(ctr) println("no pick"))
```

### axlEnterPolar

預留給極座標角度輸入的介面，目前尚未實作；要向使用者取角度請用 axlEnterAngle。

`axlEnterPolar(原點 [?prompts 提示清單] [?refPoint 參考點] [?angle 角度] [?lockAngle 鎖定角])`（17.2、17.4、25.1）

```skill
; axlEnterPolar is not implemented, ask with axlEnterAngle
deg = axlEnterAngle(0:0 ?refPoint 250:0)
```

### axlEnterString

跳出小視窗讓使用者輸入一行文字並回傳字串，取消則回傳 nil。視窗關掉前使用者不能做其他操作，但計時器用 axlShellPost 送的命令照樣會執行（17.4 實測）。

`axlEnterString([?prompts 提示清單])`（17.2、17.4、25.1）

```skill
rev = axlEnterString(?prompts list("Board revision?"))
when(rev printf("revision %s\n" rev))
```

### axlEraseObject

暫時把物件從畫面上擦掉，資料庫不變，程式結束後會再顯示；常在物件掛上游標前先呼叫。有變動回傳 t。

`axlEraseObject(dbid 或清單)`（17.2、17.4、25.1）

```skill
picked = axlGetSelSet()
when(axlEraseObject(picked)
  axlDynamicsObject(picked))
```

### axlEventSetStartPopup

登記右鍵選單彈出前要先跑的函式，方便依游標位置換選單，需搭配 axlEnterEvent。不帶引數則取消登記；回傳 t。

`axlEventSetStartPopup([回呼函式符號])`（17.2、17.4、25.1）

```skill
procedure(abBeforeMenu(ev) printf("menu at %L\n" ev->xy))
axlEventSetStartPopup('abBeforeMenu)
```

### axlFinishEnterFun

讓正在等使用者點選的 axlEnter 系列函式立即結束等待，通常放在右鍵選單的 Done 回呼裡。成功回傳 t。

`axlFinishEnterFun()`（17.2、17.4、25.1）

```skill
procedure(abStopPicking() axlFinishEnterFun())
menu = axlUIPopupDefine(nil list(list("Finish" 'abStopPicking)))
axlUIPopupSet(menu)
```

### axlFlushDisplay

立刻把累積的畫面更新、高亮與訊息顯示出來，視窗引數目前沒作用。固定回傳 t；平常不必呼叫，用多了會變慢。

`axlFlushDisplay([視窗])`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "CLK_25M")
when(net axlHighlightObject(list(net)))
axlFlushDisplay()
```

### axlMiniStatusLoad

在自訂互動命令中把 Options 面板換成自己的表單，回傳表單物件，失敗為 nil。層限制可用 "ETCH"、"TEXT" 等。

`axlMiniStatusLoad(表單代號 表單檔/(表單名 內容) 回呼函式 [字串模式] [層限制] [不快取])`（17.2、17.4、25.1）

```skill
procedure(viaOptCB(form) println(form->curField))
form = axlMiniStatusLoad('viaOptForm "via_opts.form" 'viaOptCB t "ETCH")
```

### axlMiniStatusReset

把 Options 面板與 Find Filter 還原成新設計的預設值，有命令在執行時回傳 nil。屬技術支援用途，平常別用。

`axlMiniStatusReset()`（17.2、17.4、25.1）

```skill
unless(axlMiniStatusReset() println("finish the active command first"))
```

### axlMsgCancelPrint

使用者中途取消時，送出系統制式的取消訊息並記入訊息緩衝區。只在等待輸入的程式裡用，固定回傳 t。

`axlMsgCancelPrint()`（17.2、17.4、25.1）

```skill
pt = axlEnterPoint(?prompts list("Pick pad"))
unless(pt axlMsgCancelPrint())
```

### axlMsgCancelSeen

查緩衝區裡有沒有 axlMsgCancelPrint 留下的訊息，有則回傳 t。它不會去偵測鍵盤。

`axlMsgCancelSeen()`（17.2、17.4、25.1）

```skill
stop = axlMsgCancelSeen()
when(stop println("cancelled by user"))
```

### axlMsgClear

把目前的訊息嚴重度清掉，固定回傳 t。之後還要用到舊值的話，先以 axlMsgTest 記下來。

`axlMsgClear()`（17.2、17.4、25.1）

```skill
axlMsgClear()
printf("level now %L\n" axlMsgTest())
```

### axlMsgContextClear

丟棄區段內還沒印出的訊息，nil 表示所有區段。使用者看不到這些訊息，所以少用。固定回傳 t。

`axlMsgContextClear(訊息區段/nil)`（17.2、17.4、25.1）

```skill
ctx = axlMsgContextStart("Dry run")
axlMsgPut(list("skip %s" 2) "R12")
axlMsgContextClear(ctx)
```

### axlMsgContextFinish

結束訊息區段，把還在緩衝的訊息印出後清空，固定回傳 t。與 axlMsgContextStart 成對使用。

`axlMsgContextFinish(訊息區段)`（17.2、17.4、25.1）

```skill
ctx = axlMsgContextStart("Pad check")
axlMsgPut(list("%d pads skipped" 2) 4)
axlMsgContextFinish(ctx)
```

### axlMsgContextGet

列出緩衝訊息的格式字串，%s 還沒代入，訊息也不會移除。nil 查所有區段，沒有訊息則為 nil。

`axlMsgContextGet(訊息區段/nil)`（17.2、17.4、25.1）

```skill
fmts = axlMsgContextGet(nil)
printf("%d pending\n" length(fmts))
```

### axlMsgContextGetString

以清單取出代入後的訊息文字，取出就從緩衝區移除，沒有訊息為 nil。字串不帶 W-、E- 嚴重度前綴，訊息裡有換行會拆成兩個字串（17.4 實測）。

`axlMsgContextGetString(訊息區段/nil)`（17.2、17.4、25.1）

```skill
port = outfile("./route_msgs.txt" "w")
foreach(m axlMsgContextGetString(nil) fprintf(port "%s\n" m))
close(port)
```

### axlMsgContextInBuf

查某則訊息是否在緩衝區，要拿未代入的格式字串來比。有則回傳 t，沒有則為 nil。

`axlMsgContextInBuf(訊息區段/nil 格式字串)`（17.2、17.4、25.1）

```skill
when(axlMsgContextInBuf(nil "no padstack %s")
  println("load the pads first"))
```

### axlMsgContextPrint

馬上印出緩衝中的訊息並清掉，不必等區段結束。nil 表示所有區段，固定回傳 t。

`axlMsgContextPrint(訊息區段/nil)`（17.2、17.4、25.1）

```skill
axlMsgPut(list("grid is %s" 2) "off")
axlMsgContextPrint(nil)
```

### axlMsgContextRemove

從緩衝區拿掉不想顯示的訊息，只比對格式字串，不管代入什麼值。固定回傳 t。

`axlMsgContextRemove(訊息區段/nil 格式字串)`（17.2、17.4、25.1）

```skill
axlMsgPut(list("thin line on %s" 2) "GND")
axlMsgContextRemove(nil "thin line on %s")
```

### axlMsgContextStart

開一個訊息區段，回傳的代號交給其他 axlMsgContext 函式，之後可統一檢查或印出警告與錯誤。

`axlMsgContextStart(格式字串 [代入值 ...])`（17.2、17.4、25.1）

```skill
ctx = axlMsgContextStart("Checking %s" "U7")
axlMsgContextFinish(ctx)
```

### axlMsgContextTest

回傳緩衝訊息中最高的嚴重度：2 是警告、3 是錯誤、4 是嚴重錯誤。nil 查所有區段。

`axlMsgContextTest(訊息區段/nil)`（17.2、17.4、25.1）

```skill
when(axlMsgContextTest(nil) >= 3 println("errors found"))
```

### axlMsgPut

送出一則訊息並寫進 journal，固定回傳 t。嚴重度 0、1 或不帶嚴重度會立刻印出，2、3 在 axlMsgContextStart 開的區段裡才先暫存。第一個參數一律當格式字串，含 % 的文字要用 "%s" 代入。

`axlMsgPut(格式字串 [代入值 ...]) 或 axlMsgPut(list(格式字串 嚴重度) [代入值 ...])`（17.2、17.4、25.1）

```skill
axlMsgPut(list("%s has no net" 2) "J3.14")
```

### axlMsgSet

把嚴重度改回先前記下的值，只用在 axlMsgClear 之後的復原。固定回傳 t。

`axlMsgSet(嚴重度)`（17.2、17.4、25.1）

```skill
before = axlMsgTest()
axlMsgClear()
axlMsgSet(before)
```

### axlMsgTest

回傳上次清除以來最嚴重的訊息等級，數字越大越嚴重。適合在呼叫別的函式後檢查有沒有出錯。

`axlMsgTest()`（17.2、17.4、25.1）

```skill
axlMsgClear()
pad = axlLoadPadstack("NO_SUCH_PAD")
when(axlMsgTest() >= 3 println("load failed"))
```

### axlRefreshSymbol

從 PSMPATH 重新載入一個符號定義，可選擇重設文字、重設 fanout 或保留改過的 padstack。回傳新的 symdef 或 nil。

`axlRefreshSymbol(符號名|symdef dbid ['text|'fanout|'keepPadstack 或其清單])`（17.2、17.4、25.1）

```skill
unless(axlRefreshSymbol("SOIC8" '(text keepPadstack))
  printf("SOIC8 not refreshed\n"))
```

### axlRegexpIs

判斷字串是否含 Allegro 選取名稱用的萬用字元，與 SKILL 的 rex 函式規則不同。回傳 t 或 nil。

`axlRegexpIs(名稱樣式)`（17.2、17.4、25.1）

```skill
pat = "DDR_DQ*"
nets = axlSelectByName("NET" pat axlRegexpIs(pat))
```

### axlShell

在編輯器裡直接執行 Allegro 指令，可用分號串接多個；做完才往下走，固定傳回 t。

`axlShell(指令字串)`（17.2、17.4、25.1）

```skill
axlShell("setwindow pcb; zoom fit")
```

### axlShellPost

等 SKILL 程式跑完才執行 Allegro 指令，適合收尾時留一個互動指令給使用者操作。固定傳回 t，看不出指令有沒有成功；送 skill 運算式時若帶雙引號字串引數，就不會執行（17.4 實測）。

`axlShellPost(指令字串)`（17.2、17.4、25.1）

```skill
defun(my_start_route ()
    axlClearSelSet()
    axlShellPost("add connect"))
```

### axlShowObject

開啟 Show Element 視窗列出物件資料，跟手動查物件一樣；有顯示出來傳回 t。

`axlShowObject(dbid 或清單)`（17.2、17.4、25.1）

```skill
rail = axlDBFindByName('net "VDD_IO")
when(rail axlShowObject(rail))
```

### axlShowObjectToFile

把 Show Element 的內容寫成文字檔，沒給檔名就用暫存檔；傳回（檔名 最寬字數 行數），失敗傳回 nil。

`axlShowObjectToFile(dbid 或清單 [檔名])`（17.2、17.4、25.1）

```skill
rpt = axlShowObjectToFile(axlDBFindByName('refdes "J1") "j1_info.txt")
printf("%s has %d lines\n" car(rpt) caddr(rpt))
```

### axlSnapDisableAtRMB

讓右鍵選單不再出現 Snap To 子選單，一律回傳 t。預設是有的，互動結束後要用 axlSnapEnableAtRMB 開回來。

`axlSnapDisableAtRMB()`（17.2、17.4、25.1）

```skill
axlSnapDisableAtRMB()
pt = axlEnterPoint(?prompts list("Pick the label position"))
axlSnapEnableAtRMB()
printf("picked %L\n" pt)
```

### axlSnapEnableAtRMB

讓互動指令的右鍵選單出現 snap to 子選單，一律傳回 t。有右鍵選單的 axlEvent 系列本來就預設開啟，通常是先用 axlSnapDisableAtRMB 關掉後才要它。

`axlSnapEnableAtRMB()，不帶引數`（17.2、17.4、25.1）

```skill
axlUIPopupSet(axlUIPopupDefine(nil list(list("Cancel" 'axlCancelEnterFun))))
axlSnapDisableAtRMB()
a = axlEnterPoint(?prompts '("Pick a free position"))
axlSnapEnableAtRMB()
when(a b = axlEnterPoint(?prompts '("Pick a pad, snap menu is back")))
```

### axlSnapToObject

把座標吸附到附近走線端點、導通孔或接腳的連接點，傳回吸附後座標；nil 只看選取集，t 看可見層。

`axlSnapToObject(nil/t 點)`（17.2、17.4、25.1）

```skill
pt = axlSnapToObject(t 1250.0:840.0)
when(pt printf("connect point %L\n" pt))
```
