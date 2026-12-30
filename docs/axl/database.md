# axl 函式參考：資料庫物件、屬性與群組

[← 全部類別](README.md)

共 102 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlChangeLayer

把線、cline、線段、shape 或文字搬到另一層；搬走線時可指定補上的 via，不合用會由系統另選。成功回傳 t。

`axlChangeLayer(dbid 或清單 "新層" [padstack dbid 或名稱])`（17.2、17.4、25.1）

```skill
parts = axlGetSelSet()
when(parts axlChangeLayer(parts "ETCH/L3_SIG" "V10D5"))
```

### axlChangeLine2Cline

把蝕刻層上的 line 轉成 cline，不在蝕刻層的會略過。成功回傳轉換數量，失敗回傳 nil。

`axlChangeLine2Cline(line dbid 或清單)`（17.2、17.4、25.1）

```skill
n = axlChangeLine2Cline(axlGetSelSet())
printf("converted: %L\n" n)
```

### axlChangeLineFont

改變 line、cline 或線段的線型，nil 等於實線。成功回傳更新後的 dbid，失敗回傳 nil。

`axlChangeLineFont(線條 dbid 'SOLID|'HIDDEN|'PHANTOM|'DOTTED|'CENTER|nil)`（17.2、17.4、25.1）

```skill
seg = car(axlGetSelSet())
when(seg axlChangeLineFont(seg 'PHANTOM))
```

### axlChangeNet

把 shape、填滿矩形、接腳或 via 換到另一個網路，不會拆線；via 要碰得到新網路才換得成。成功回傳 t。

`axlChangeNet(物件 dbid "網路名"|net dbid)`（17.2、17.4、25.1）

```skill
shp = car(axlGetSelSet())
unless(axlChangeNet(shp "VDD_CORE") printf("net unchanged\n"))
```

### axlChangeWidth

改變 line、cline 或線段的寬度，預設只處理畫面上看得到的。回傳改過的物件清單，失敗為 nil；零件裡的線直接改會回 nil，要先用 axlSymbolDetach 拆下（17.2 實測）。

`axlChangeWidth(dbid 或清單 浮點數線寬 [含不可見物件 t|nil] [起訖點清單])，第 4 個參數 25.1 起，限單一物件`（17.2、17.4、25.1）

```skill
wide = axlChangeWidth(axlGetSelSet() 6.5 t)
printf("%d objects resized\n" length(wide))
```

### axlCopyObject

複製物件，可順便位移、鏡射、旋轉，屬性與附掛文字也會帶過去。回傳結果物件清單或 nil；電路板上不能複製 pin。

`axlCopyObject(物件 dbid/清單 [?move 位移] [?mirror t/nil] [?angle 角度] [?origin 旋轉中心] [?allOrNone t/nil] [?retainNet t/nil])，至少給一個選項`（17.2、17.4、25.1）

```skill
picked = axlGetSelSet()
when(picked axlCopyObject(picked ?move 50.0:0.0 ?retainNet t))
```

### axlCopyProperties

把來源物件的屬性抄到目的物件，注意目的在前。FIXED 等少數屬性不會抄，同名屬性可能被蓋掉。回傳 t 或 nil。

`axlCopyProperties(目的 dbid 來源 dbid)`（17.2、17.4、25.1）

```skill
nets = axlSelectByName("NET" '("USB_DP" "USB_DM"))
when(length(nets) == 2 axlCopyProperties(cadr(nets) car(nets)))
```

### axlDB2Path

把 cline、線段、shape 或 void 轉成 r_path，方便拿同一個輪廓再畫一次。物件不支援時回傳 nil。

`axlDB2Path(物件 dbid)`（17.2、17.4、25.1）

```skill
rim = axlDB2Path(car(axlGetSelSet()))
when(rim axlDBCreatePath(rim "BOARD GEOMETRY/DIMENSION"))
```

### axlDBAddGroupObjects

把物件加入既有群組，原本就在裡面的會略過，仍算成功。成員類型不合或會造成群組循環時回傳 nil。

`axlDBAddGroupObjects(群組 dbid 成員 dbid/清單)`（17.2、17.4、25.1）

```skill
grp = car(axlSelectByName("GROUP" "RF_FRONTEND"))
axlDBAddGroupObjects(grp axlSelectByName("REFDES" '("L5" "C41")))
```

### axlDBAddProp

替物件掛屬性，已有的就改值，list(nil) 代表設計本身。回傳 (有更動的物件清單 nil)，完全沒動到則 nil。

`axlDBAddProp(物件 dbid 或清單 (屬性名 值)) 或 axlDBAddProp(物件 dbid 或清單 ((屬性名 值) ...))`（17.2、17.4、25.1）

```skill
clk = axlSelectByName("NET" "SYSCLK_100M")
axlDBAddProp(clk '(("MIN_LINE_WIDTH" 6) ("NO_TEST" t)))
```

### axlDBAssignNet

把 pin、via 或 shape 改到另一條網路，給 nil 則移到 dummy net。至少改到一個物件就回傳 t。

`axlDBAssignNet(物件 dbid/清單 網路 dbid/名稱/nil [拆除相連走線 t/nil] [忽略 FIXED t/nil])`（17.2、17.4、25.1）

```skill
pads = axlSelectByName("PIN" '("TP3.1" "TP4.1"))
axlDBAssignNet(pads "AGND" nil nil)
```

### axlDBChangeDesignExtents

重設圖紙範圍，成功回傳 t。有物件會落到框外，或範圍超過資料庫座標上限時，回傳 nil。

`axlDBChangeDesignExtents((左下 右上))`（17.2、17.4、25.1）

```skill
axlDBChangeDesignExtents(list(-1000:-1000 15000:9000))
```

### axlDBChangeDesignOrigin

平移整份設計的座標，正值往右、往上，負值往左、往下。超出座標上限會失敗並回傳 nil，大板要等一陣子。

`axlDBChangeDesignOrigin(X:Y 位移)`（17.2、17.4、25.1）

```skill
shift = -250.0:125.0
unless(axlDBChangeDesignOrigin(shift) printf("origin not changed\n"))
```

### axlDBChangeDesignUnits

更改設計單位與精度，nil 表示維持原設定。DRC 開著就會重跑，成功回傳 DRC 數量，失敗為 nil。

`axlDBChangeDesignUnits("mils"/"inches"/"microns"/"millimeters"/"centimeters"/nil 小數位數/nil)`（17.2、17.4、25.1）

```skill
drcs = axlDBChangeDesignUnits("microns" 1)
printf("DRC count after change: %L\n" drcs)
```

### axlDBChangeText

修改既有文字的內容、字級或對齊方向，內容給 nil 就不動，字串不能有換行。回傳 (文字 dbid 清單 有無 DRC) 或 nil。

`axlDBChangeText(文字 dbid 新文字/nil [文字方向設定/字級編號])`（17.2、17.4、25.1）

```skill
note = car(axlGetSelSet())
res = axlDBChangeText(note "REV C" 3)
```

### axlDBConnectItem

把 cline 懸空的端點接到附近的 pin 或 via，必要時延長、加段或縮短，回傳新增連接數，引數不合法為 nil。它不看網路，可能接到別的 net。

`axlDBConnectItem(cline 的 dbid [搜尋框大小])`（17.2、17.4、25.1）

```skill
clines = setof(x axlGetSelSet() x->objType == "path")
foreach(p clines
  printf("%L: %L new connection(s)\n" p axlDBConnectItem(p)))
```

### axlDBCopyPadstack

由現有 padstack 衍生新的一份，可只留指定的起迄層，名稱自動加字尾。回傳新 dbid 或 nil，沒用到的會被 dbdoctor 清掉。

`axlDBCopyPadstack(padstack dbid/名稱 (起始層 結束層) [已無作用的旗標])`（17.2、17.4、25.1）

```skill
micro = axlDBCopyPadstack("VIA10-22" '("TOP" "L2"))
when(micro printf("new padstack %s\n" micro->name))
```

### axlDBCreateBoundingShape

沿一群 pin、via、finger 或 cline 線段的最外圍產生凸多邊形 shape，至少要兩個物件。回傳 (dbid 有無 DRC) 或 nil。23.1 實測沒有這個函式，換版本先用 getd 確認。

`axlDBCreateBoundingShape(物件清單 pad 層 外擴量 目的層 [網路名] [刪除重疊舊 shape t/nil])`（17.4、25.1）

```skill
pins = axlSelectByName("PIN" "BT1.*" t)
res = axlDBCreateBoundingShape(pins "ETCH/BOTTOM" 8.0 "ETCH/BOTTOM" "VBAT")
```

### axlDBCreateComponent

依 device 檔新增元件並回傳 dbid，已有相同定義就直接沿用。後三項有給的話，優先於 device 檔裡的設定。

`axlDBCreateComponent(零件編號 device 名稱 [封裝/nil] [值/nil] [容差/nil])`（17.2、17.4、25.1）

```skill
conn = axlDBCreateComponent("J7" "HDR_2X5")
when(conn printf("%s added\n" conn->name))
```

### axlDBCreateConceptComponent

用 Concept 元件庫的 chips 檔建立元件，需要時可指定實體零件表（PPT）的某一列。回傳元件 dbid 或 nil。

`axlDBCreateConceptComponent(零件編號 chips 檔路徑 邏輯零件名 primitive 名 [PPT 列名])`（17.2、17.4、25.1；17.4 S024 的 PCB Editor 查無，25.1 的程式檔裡也找不到）

```skill
u21 = axlDBCreateConceptComponent("U21" "lib/lm75/chips/chips.prt"
  "LM75" "LM75_SOIC8")
```

### axlDBCreateExternalDRC

把自訂檢查的結果標成 DRC 記號，相關物件最多兩個，不能在 symbol 編輯器使用。回傳 (dbid t) 或 nil。

`axlDBCreateExternalDRC(違規說明/(違規名稱 要求值 [類型]) 位置 層 [相關 dbid 清單] [第二點] [實際值])`（17.2、17.4、25.1）

```skill
v = car(axlGetSelSet())
axlDBCreateExternalDRC('("Via too close to fiducial" "40") v->xy "BOTTOM"
  list(v) nil "31.5")
```

### axlDBCreateFillet

用自訂外框替 via、pin 或 T 點補一塊淚滴 shape，傳回 (shape dbid 有無 DRC) 或 nil。外框沒蓋到連接點就做不出來；日後改動該物件，淚滴會消失，要重加。

`axlDBCreateFillet(外框 r_path/多邊形 蝕刻層 via/pin/T 點的 dbid)`（17.2、17.4、25.1）

```skill
via = car(axlGetSelSet())
x = xCoord(via->xy)
y = yCoord(via->xy)
pts = list(list(x y - 8) list(x + 24 y - 2) list(x + 24 y + 2) list(x y + 8) list(x y - 8))
res = axlDBCreateFillet(axlPathStart(pts) "ETCH/TOP" via)  ; cadr(res) 為 t 表示產生了 DRC
```

### axlDBCreateFilmRec

已廢止的底片設定函式，留著只是讓舊程式能繼續跑。要新增底片請改用 axlFilmCreate。

`axlDBCreateFilmRec(...)（已廢止，參數未公開）`（17.2、17.4、25.1）

```skill
; replacement for axlDBCreateFilmRec
axlFilmCreate("ASM_TOP" ?layers '("REF DES/ASSEMBLY_TOP" "BOARD GEOMETRY/OUTLINE"))
```

### axlDBCreateGroup

用指定成員建立新群組並回傳群組 dbid；各類型只收特定成員，例如 "bus" 只收 net 與 xnet。名稱已被使用、成員類型不合或群組互相包含時回傳 nil。

`axlDBCreateGroup(名稱 "generic"/"bus"/"net_group"/"nets_rko"/"ratbundle"/"die_stack"/"wire_profile" 成員 dbid/清單)，最後兩種類型僅 SIP 與 APD 可用`（17.2、17.4、25.1）

```skill
parts = axlSelectByName("REFDES" '("U3" "C10" "C11"))
grp = axlDBCreateGroup("BUCK_1V8" "generic" parts)
```

### axlDBCreateManyModuleInstances

以固定間距連放多份相同 module，編號自動遞增。邏輯來源 0 為無、1 為線路圖、2 為 module。回傳物件清單或 nil。

`axlDBCreateManyModuleInstances(名稱字首 module 定義名 起始編號 第一個原點 間距 數量 旋轉角 邏輯來源 0/1/2 [例外網路清單] [鏡射 t/nil])`（17.2、17.4、25.1）

```skill
axlDBCreateManyModuleInstances("CH" "adc_channel" 1 500:500 '(0 750) 8 0 1
  '("GND" "AVDD"))
```

### axlDBCreateModuleDef

把一組物件存成 module 定義檔（名稱.mdd），原點是日後擺放時的對位基準。成功回傳 t，否則 nil。

`axlDBCreateModuleDef(名稱 原點 物件清單)`（17.2、17.4、25.1）

```skill
objs = axlSelectByName("COMPONENT" "U5*" t)
axlDBCreateModuleDef("phy_block" 1200:900 objs)
```

### axlDBCreateModuleInstance

依 .mdd 定義放一份 module，邏輯來源 0 為無、1 為線路圖、2 為 module。回傳代表它的群組物件，失敗為 nil。

`axlDBCreateModuleInstance(實例名稱 module 定義名 原點 旋轉角 邏輯來源 0/1/2 [例外網路清單] [鏡射 t/nil])`（17.2、17.4、25.1）

```skill
inst = axlDBCreateModuleInstance("PHY_B" "phy_block" 4200:900 90.0 1)
unless(inst printf("module placement failed\n"))
```

### axlDBCreateModuleInstances

25.1 新增。一次放多份同款 module，每份各有名稱、位置、角度與鏡射，.mdd 不必重讀。回傳 dbid 清單或 nil。

`axlDBCreateModuleInstances(module 定義名 邏輯來源 0/1/2 ((實例名稱 原點 旋轉角 鏡射) ...) [例外網路清單])`（25.1）

```skill
spots = list(list("LDO_A" 0:0 0.0 nil) list("LDO_B" 900:0 180.0 nil))
axlDBCreateModuleInstances("ldo_cell" 1 spots)
```

### axlDBCreateNet

依名稱取得網路的 dbid，設計裡沒有這條就順便建立。無法建立時回傳 nil。

`axlDBCreateNet(網路名)`（17.2、17.4、25.1）

```skill
net = axlDBCreateNet("SPARE_IO_7")
when(net printf("%s is ready\n" net->name))
```

### axlDBCreatePropDictEntry

定義自訂屬性，有了定義才能掛到物件上。回傳定義的 dbid 或 nil；只傳 nil 則列出可用的物件類型。

`axlDBCreatePropDictEntry(屬性名 資料型別 物件類型/清單/t [(下限 上限)] [單位] [隱藏 t/nil]) 或 axlDBCreatePropDictEntry(nil)`（17.2、17.4、25.1）

```skill
unless(axlDBGetPropDictEntry("BURNIN_HOURS")
  axlDBCreatePropDictEntry("BURNIN_HOURS" "INTEGER" '("symbols") '(0 168) "hr")
)
```

### axlDBCreateText

在指定位置加文字，字級、角度、對齊由第三個參數決定，有換行會拆成多筆。回傳 (dbid 清單 有無 DRC) 或 nil。

`axlDBCreateText(文字 位置 文字方向設定 [層] [附著物件 dbid])`（17.2、17.4、25.1）

```skill
style = make_axlTextOrientation(?textBlock "5" ?rotation 0.0 ?mirrored t ?justify "left")
axlDBCreateText("LOT NO:" 320:140 style "BOARD GEOMETRY/SILKSCREEN_BOTTOM")
```

### axlDBDeleteProp

從物件拿掉一個或多個屬性，物件給 nil 代表設計本身。回傳 (有刪到的物件清單 nil)，什麼都沒刪則為 nil。

`axlDBDeleteProp(物件 dbid/清單/nil 屬性名/清單)`（17.2、17.4、25.1）

```skill
conn = axlSelectByName("REFDES" '("J1" "J2"))
axlDBDeleteProp(conn '("FIXED" "HARD_LOCATION"))
```

### axlDBDeletePropAll

清掉整份設計中某個屬性的所有設定值，連 symdef、compdef 上的也算。回傳刪除數量，屬性未定義則為 nil。

`axlDBDeletePropAll(屬性名)`（17.2、17.4、25.1）

```skill
n = axlDBDeletePropAll("NO_RAT")
printf("%L instances removed\n" n)
```

### axlDBDeletePropDictEntry

刪除自訂屬性的定義，前提是已經沒有物件在用。內建屬性不能刪，刪不掉時回傳 nil。

`axlDBDeletePropDictEntry(屬性名)`（17.2、17.4、25.1）

```skill
axlDBDeletePropAll("BURNIN_HOURS")
axlDBDeletePropDictEntry("BURNIN_HOURS")
```

### axlDBDelLock

解除設計檔的鎖定，上鎖時設過密碼就得一起給。本來沒鎖也回傳 t，密碼不對為 nil；view 等級的鎖解不開。

`axlDBDelLock([密碼])`（17.2、17.4、25.1）

```skill
info = axlDBGetLock()
when(info && nth(3 info) != "view" axlDBDelLock())
```

### axlDBDisbandGroup

解散一個資料庫群組，群組消失但成員物件仍留在設計裡。成功回傳 t，否則 nil。

`axlDBDisbandGroup(群組 dbid)`（17.2、17.4、25.1）

```skill
grp = car(setof(g axlDBGetDesign()->groups g->name == "TMP_GRP"))
when(grp axlDBDisbandGroup(grp))
```

### axlDBDisplayControl

查詢或設定格點、飛線、鑽孔、DRC 標記等顯示選項，設定時回傳舊值；傳 nil 列出項目名。改完用 axlVisibleUpdate 重畫。

`axlDBDisplayControl('項目 [新值]) 或 axlDBDisplayControl(nil)`（17.2、17.4、25.1）

```skill
old = axlDBDisplayControl('drcMarkerSize)
axlDBDisplayControl('drcMarkerSize 40.0)
axlVisibleUpdate(t)
```

### axlDBDummyNet

找出沒有指定網路名稱的 dummy net。nil 回傳網路清單，'pin 或 'shape 則回傳各網路的第一個接腳或形狀。

`axlDBDummyNet(nil 或 'pin 或 'shape)`（17.2、17.4、25.1）

```skill
pins = axlDBDummyNet('pin)
printf("%d pins have no real net\n" length(pins))
```

### axlDBDynamicShapes

t 會重鋪所有過期的動態鋪銅，nil 只計數；兩者都回傳過期數量（重鋪時為重鋪前的數量）。symbol 編輯器不適用。

`axlDBDynamicShapes(t 或 nil)`（17.2、17.4、25.1）

```skill
when(axlDBDynamicShapes(nil) > 0
  axlDBDynamicShapes(t))
```

### axlDBFindByName

用名稱直接取得一條網路、一顆零件或一個 padstack 的 dbid，不影響選取集。名稱不分大小寫，找不到回傳 nil。

`axlDBFindByName('net 或 'refdes 或 'padstack 名稱)`（17.2、17.4、25.1）

```skill
cmp = axlDBFindByName('refdes "J12")
when(cmp printf("%s has %d pins\n" cmp->name length(cmp->pins)))
```

### axlDBGetAttachedText

列出附掛在物件上的文字 dbid，沒有就回傳 nil。給設計根 dbid 時，得到直接掛在設計下的文字。

`axlDBGetAttachedText(物件 dbid)`（17.2、17.4、25.1）

```skill
sym = car(axlDBGetDesign()->symbols)
foreach(txt axlDBGetAttachedText(sym) println(txt->text))
```

### axlDBGetConnect

查與物件相接的東西。接腳、via 預設只列走線，加 t 才含 via、形狀與其他接腳；走線或線段回傳兩端各一份清單。

`axlDBGetConnect(物件 dbid [完整連接 t/nil])`（17.2、17.4、25.1）

```skill
pin = car(axlDBFindByName('refdes "R7")->pins)
foreach(obj axlDBGetConnect(pin t) println(obj->objType))
```

### axlDBGetDrillPlating

查 padstack 的鑽孔有沒有鍍銅，回傳 "PLATED" 或 "NON PLATED"；名稱不存在等錯誤回傳 nil。

`axlDBGetDrillPlating(padstack 名稱)`（17.2、17.4、25.1）

```skill
foreach(ps axlDBGetDesign()->padstacks
  printf("%s: %L\n" ps->name axlDBGetDrillPlating(ps->name)))
```

### axlDBGetExtents

計算物件的外框範圍 bBox，給清單則取聯集。t 只計入目前可見的部分，nil 計入整個物件；引數錯誤回傳 nil。

`axlDBGetExtents(物件 dbid 或 dbid 清單 只算可見 t/nil)`（17.2、17.4、25.1）

```skill
box = axlDBGetExtents(axlDBGetDesign()->symbols nil)
printf("placed area: %L\n" box)
```

### axlDBGetGroupFromItem

查物件屬於哪些指定類型（如 "BUS"）的群組，沒有則 nil。t 改以所屬 net/xnet 去查，'all 連間接隸屬也算。

`axlDBGetGroupFromItem(物件 dbid 群組類型 [t 或 'all])`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "DDR_DQ4")
groups = axlDBGetGroupFromItem(net "MATCH_GROUP" 'all)
println(groups~>name)
```

### axlDBGetLayerType

查某層在疊構表中的類型，回傳 "CONDUCTOR"、"PLANE"、"DIELECTRIC" 等字串，出錯回傳 nil。

`axlDBGetLayerType("CLASS/SUBCLASS")`（17.2、17.4、25.1）

```skill
when(axlDBGetLayerType("ETCH/GND") == "PLANE"
  println("GND is a plane layer"))
```

### axlDBGetLength

計算網路、走線、線段或飛線的長度，未佈通處以曼哈頓長度計入；不含 via 深度與接腳延遲。

`axlDBGetLength(物件 dbid)`（17.2、17.4、25.1）

```skill
foreach(name '("CLK_P" "CLK_N")
  net = axlDBFindByName('net name)
  when(net printf("%s %L\n" name axlDBGetLength(net))))
```

### axlDBGetLonelyBranches

列出設計中不屬於任何網路的 branch dbid，適合用來找殘留的走線或 via；沒有則 nil。

`axlDBGetLonelyBranches()`（17.2、17.4、25.1）

```skill
strays = axlDBGetLonelyBranches()
printf("%d branches without a net\n" length(strays))
```

### axlDBGetManhattan

回傳網路的 (已佈長度 路徑長度 曼哈頓長度)，路徑長度是已佈加上剩餘估計。不是網路、資料過期或沒有飛線時回傳 nil。

`axlDBGetManhattan(網路 dbid)`（17.2、17.4、25.1）

```skill
lens = axlDBGetManhattan(axlDBFindByName('net "DDR_A3"))
when(lens printf("routed %L of %L\n" car(lens) cadr(lens)))
```

### axlDBGetPropDict

列出設計中有定義的屬性名稱。nil 包含看得見的內建與自訂屬性，其他值只列該類；沒有則 nil。

`axlDBGetPropDict(nil 或 'user 或 'allegro 或 'invisible)`（17.2、17.4、25.1）

```skill
foreach(p axlDBGetPropDict("user") println(p))
```

### axlDBGetPropDictEntry

查一個屬性的定義（資料型別、單位、範圍、使用次數），查不到回傳 nil。傳 nil 則列出可掛屬性的物件類型。

`axlDBGetPropDictEntry(屬性名稱) 或 axlDBGetPropDictEntry(nil)`（17.2、17.4、25.1）

```skill
entry = axlDBGetPropDictEntry("ROOM")
when(entry printf("%s used %d times\n" entry->name entry->useCount))
```

### axlDBGetProperties

以 (名稱 值) 清單回傳物件上的屬性，可配合 assoc 取值，沒有則 nil。只要看得見的屬性就傳 '("user" "allegro")。

`axlDBGetProperties(物件 dbid [類型清單])`（17.2、17.4、25.1）

```skill
cmp = axlDBFindByName('refdes "C101")
foreach(pr axlDBGetProperties(cmp '("user" "allegro"))
  printf("%L = %L\n" car(pr) cadr(pr)))
```

### axlDBGetShapes

直接取出某層或某 class 的形狀，nil 為整個設計；不受可見性與 Find 篩選影響，沒有則 nil。只寫 "BOUNDARY" 拿不到動態形狀的邊界，要逐層寫 "BOUNDARY/TOP"（17.2 實測）。

`axlDBGetShapes("CLASS/SUBCLASS" 或 "CLASS" 或 nil)`（17.2、17.4、25.1）

```skill
areas = axlDBGetShapes("VIA KEEPOUT/ALL")
foreach(s areas printf("%L\n" s->bBox))
```

### axlDBGetSymbolBodyExtent

取得零件本體的 bBox，依 place bound 與 DFA bound 形狀計算，或採整個 symbol 的範圍。傳入其他物件回傳 nil。

`axlDBGetSymbolBodyExtent(symbol 或 symdef dbid)`（17.2、17.4、25.1）

```skill
cmp = axlDBFindByName('refdes "U3")
body = axlDBGetSymbolBodyExtent(cmp->symbol)
printf("U3 body: %L\n" body)
```

### axlDBGetTextBlockCount

回傳設計目前定義了幾個 text block（整數）。

`axlDBGetTextBlockCount()`（17.2、17.4、25.1）

```skill
when(axlDBGetTextBlockCount() < 16
  println("fewer than 16 text blocks"))
```

### axlDBGridGet

nil 列出所有格點名稱；給 "non-etch" 或走線層名稱，則回傳該格點的原點與 X、Y 間距屬性清單。

`axlDBGridGet(nil) 或 axlDBGridGet(格點名稱)`（17.2、17.4、25.1）

```skill
g = axlDBGridGet("non-etch")
printf("origin %L %L, spacing %L\n" g->xOrigin g->yOrigin g->xGrids)
```

### axlDBGridSet

把 axlDBGridGet 取得並改過的設定寫回設計，成功回傳 t。name 設 'all 或 'etch 可套用多層；無法 undo。

`axlDBGridSet(格點設定)`（17.2、17.4、25.1）

```skill
g = axlDBGridGet("non-etch")
g->xGrids = 25.0
axlDBGridSet(g)
```

### axlDBGroupRename

替群組改名，可用於一般群組、BUS、差動對、net class、net group 與 match group。同類型中名稱重複會失敗並回傳 nil。

`axlDBGroupRename(群組 dbid 新名稱)`（17.2、17.4、25.1）

```skill
grp = car(axlDBGetDesign()->matchgroup)
when(grp axlDBGroupRename(grp "MG_DDR_BYTE0"))
```

### axlDbidName

回傳 Allegro 報表慣用的物件名稱，接腳、走線這類沒有合用 name 欄位的物件也適用。設計根、pad 等回傳 nil。

`axlDbidName(物件 dbid)`（17.2、17.4、25.1）

```skill
pins = axlDBFindByName('refdes "U3")->pins
println(mapcar('axlDbidName pins))
```

### axlDBIgnoreFixed

t 暫時略過 FIXED 檢查，nil 恢復，不帶引數則查詢狀態；回傳先前設定。唯讀物件仍改不了，一般建議用 axlDBCloak。

`axlDBIgnoreFixed([t/nil])`（17.2、17.4、25.1）

```skill
old = axlDBIgnoreFixed(t)
; edit the fixed objects here
axlDBIgnoreFixed(old)
```

### axlDBIsBondingWireLayer

已過時，請改用 axlDBIsDieStackLayer。原本在 APD 中判斷某層是不是打線層，回傳 t 或 nil。

`axlDBIsBondingWireLayer("CONDUCTOR/SUBCLASS")`（17.2、17.4、25.1）

```skill
when(axlDBIsBondingWireLayer("CONDUCTOR/BW_1")
  println("BW_1 is a wire layer"))
```

### axlDBIsBondpad

判斷物件是不是 bond finger，也就是帶有 BOND_PAD 屬性的 via。是回傳 t，不是回傳 nil。

`axlDBIsBondpad(物件 dbid)`（17.2、17.4、25.1）

```skill
fingers = setof(v axlGetSelSet() axlDBIsBondpad(v))
printf("%d bond fingers selected\n" length(fingers))
```

### axlDBIsBondwire

判斷物件是不是封裝裡的打線，即從 die pad 拉到 finger、ring 或另一個 die pad 的立體導線。回傳 t 或 nil。

`axlDBIsBondwire(物件 dbid)`（17.2、17.4、25.1）

```skill
foreach(obj axlGetSelSet()
  when(axlDBIsBondwire(obj) println(axlDbidName(obj))))
```

### axlDBIsDiePad

判斷接腳是不是 die pad，依據是所屬零件的 class 為 IC。回傳 t 或 nil。

`axlDBIsDiePad(物件 dbid)`（17.2、17.4、25.1）

```skill
cmp = axlDBFindByName('refdes "DIE1")
diePads = setof(p cmp->pins axlDBIsDiePad(p))
printf("%d die pads\n" length(diePads))
```

### axlDBIsDieStackLayer

判斷某層在疊構中的類型是不是 DIESTACK，主要用於 APD 封裝設計。回傳 t 或 nil。

`axlDBIsDieStackLayer("CONDUCTOR/SUBCLASS")`（17.2、17.4、25.1）

```skill
unless(axlDBIsDieStackLayer("CONDUCTOR/DIE_TOP")
  println("DIE_TOP is not a die stack layer"))
```

### axlDBIsFixed

檢查物件是否被固定，父物件、子物件、唯讀與測試點設定都會算進去。回傳第一個造成固定的 dbid，沒有則 nil。

`axlDBIsFixed(物件 dbid [顯示訊息 t/nil])`（17.2、17.4、25.1）

```skill
sym = axlDBFindByName('refdes "J1")->symbol
holder = axlDBIsFixed(sym nil)
when(holder printf("held by a %s\n" holder->objType))
```

### axlDBIsPackagePin

判斷接腳是不是封裝的對外接腳，依據是所屬零件的 class 為 IO。回傳 t 或 nil。

`axlDBIsPackagePin(物件 dbid)`（17.2、17.4、25.1）

```skill
bga = axlDBFindByName('refdes "BGA1")
when(axlDBIsPackagePin(car(bga->pins)) println("BGA1 is the package"))
```

### axlDBIsPlatingbarPin

判斷接腳是不是電鍍用 plating bar 的接腳，依據是零件 class 為 DISCRETE 或 PLATING_BAR。回傳 t 或 nil。

`axlDBIsPlatingbarPin(物件 dbid)`（17.2、17.4、25.1）

```skill
bar = setof(p axlGetSelSet() axlDBIsPlatingbarPin(p))
println(mapcar('axlDbidName bar))
```

### axlDBIsReadOnly

判斷物件是不是唯讀，常見於啟用設計分割（partition）時。唯讀回傳 t，可修改或不是 dbid 回傳 nil。

`axlDBIsReadOnly(物件 dbid)`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "VCC_3V3")
if(axlDBIsReadOnly(net) println("read-only") println("editable"))
```

### axlDBMemoryReclaim

立刻回收已刪物件的資料庫記憶體，回傳位元組數。只有反覆試建再刪除的程式才需要，且應在交易與 cloak 之外呼叫。

`axlDBMemoryReclaim()`（17.2、17.4、25.1）

```skill
freed = axlDBMemoryReclaim()
printf("reclaimed %d KB\n" freed/1024)
```

### axlDBOpenShape

開啟既有形狀，以便換外框或修改內部挖空。外框可用 polygon 或 r_path；回傳形狀 dbid，失敗回傳 nil。

`axlDBOpenShape(形狀 dbid 或 nil [新外框或 nil] [順便關閉 t/nil])`（17.2、17.4、25.1）

```skill
shp = car(axlDBGetShapes("ETCH/BOTTOM"))
edge = axlPathStart(list(0:0 500:0 500:300 0:300 0:0))
axlDBOpenShape(shp edge t)
```

### axlDBPinPairLength

求同一 xnet 上兩個接腳、via 或 T 點間的最短長度，未佈的部分以曼哈頓距離估計。不在同一 xnet 時回傳 nil。

`axlDBPinPairLength(起點 終點)`（17.2、17.4、25.1）

```skill
pair = car(axlDBFindByName('net "MDIO")->pinpair)
ends = pair->groupMembers
when(ends println(axlDBPinPairLength(car(ends) cadr(ends))))
```

### axlDBRemoveGroupObjects

把物件移出群組，物件不會被刪。至少移出一個就回傳 t，否則 nil；成員全數移出的群組之後會被系統刪除。

`axlDBRemoveGroupObjects(群組 dbid 成員 dbid 或清單)`（17.2、17.4、25.1）

```skill
grp = car(axlDBGetDesign()->groups)
axlDBRemoveGroupObjects(grp list(car(grp->groupMembers)))
```

### axlDBSectorSize

已過時，只為相容舊程式而保留，內部改呼叫 axlDBTuneSectorSize，回傳 nil。

`axlDBSectorSize([大小])`（17.2、17.4、25.1）

```skill
axlDBSectorSize()  ; new code: axlDBTuneSectorSize()
```

### axlDBSetLock

鎖定設計以防再被修改，要存檔後鎖定才會留在檔案裡。預設等級為 write；成功回傳 t，已鎖定或引數有誤回傳 nil。

`axlDBSetLock(['password 密碼] ['locklevel "view" 或 "export" 或 "write"] ['expiration 天數] ['comments 註解] ['useNtp t/nil] ['ntpServer 主機])`（17.2、17.4、25.1）

```skill
unless(axlDBGetLock()
  axlDBSetLock('comments "Released to fab" 'expiration 30))
```

### axlDBTextBlockCompact

回傳沒用到的 text block 數量；傳 t 會真的清掉並重新編號，既有的文字 dbid 要再用 axlDBRefreshId 更新。

`axlDBTextBlockCompact(t 或 nil)`（17.2、17.4、25.1）

```skill
when(axlDBTextBlockCompact(nil) > 0
  axlDBTextBlockCompact(t)
  axlDBRefreshId(nil))
```

### axlDBTextBlockCreate

以既有 text block 為範本新增一個，只覆寫有給的尺寸。回傳新編號；編號用盡或資料型別不對時回傳 nil。

`axlDBTextBlockCreate(範本編號 [?width 字寬] [?height 字高] [?lineSpace 行距] [?charSpace 字距] [?photoWidth 筆畫線寬])`（17.2、17.4、25.1）

```skill
num = axlDBTextBlockCreate(4 ?charSpace 8.0 ?photoWidth 6.0)
println(num)
```

### axlDBTextBlockFindName

用名稱反查 text block 編號，沒有這個名稱則回傳 nil。

`axlDBTextBlockFindName(text block 名稱)`（17.2、17.4、25.1）

```skill
unless(axlDBTextBlockFindName("SILK_SMALL")
  println("text block SILK_SMALL is missing"))
```

### axlDBTextBlockGetName

用編號（從 1 起算）查 text block 的名稱，沒有命名則回傳 nil。

`axlDBTextBlockGetName(text block 編號)`（17.2、17.4、25.1）

```skill
for(i 1 axlDBGetTextBlockCount()
  printf("%d %L\n" i axlDBTextBlockGetName(i)))
```

### axlDBTextBlockSetName

替指定編號（從 1 起算）的 text block 命名，名稱給 nil 表示不命名。成功回傳 t，錯誤回傳 nil。

`axlDBTextBlockSetName(text block 編號 名稱或 nil)`（17.2、17.4、25.1）

```skill
axlDBTextBlockSetName(7 "TITLE_BIG")
```

### axlDBViaStack

查一顆 via 所在的疊孔，回傳從頂層排到底層的 via 清單；傳入的那顆也在裡面，但不一定排第一。不是疊孔或不是 via 時為 nil。

`axlDBViaStack(via 的 dbid)`（17.2、17.4、25.1）

```skill
v = car(axlGetSelSet())
foreach(x axlDBViaStack(v)
  printf("%L at %L\n" x->definition->name x->xy))
```

### axlDeleteAttachment

刪除存在設計裡的附件，有密碼保護就要一併提供。成功回傳 t，否則 nil。只刪自己建立的，別動 Allegro 內建附件。

`axlDeleteAttachment(附件名稱 [密碼])`（17.2、17.4、25.1）

```skill
when(axlGetAttachment("REV_NOTES")
  axlDeleteAttachment("REV_NOTES"))
```

### axlDeleteByLayer

清空一層或多層的資料，回傳刪除數量，出錯則 nil。接腳與 via 不會刪；加 'fixed 連固定物件也刪。

`axlDeleteByLayer("CLASS/SUBCLASS" 或層清單 ['fixed])`（17.2、17.4、25.1）

```skill
cnt = axlDeleteByLayer("MANUFACTURING/TEMP_NOTES")
printf("removed %L items\n" cnt)
```

### axlDeleteFillet

刪除接腳、via、T 點或走線上的淚滴，給淚滴形狀則只刪那一個；給走線時只處理走線所在層。回傳 t 或 nil。

`axlDeleteFillet(物件 dbid)`（17.2、17.4、25.1）

```skill
foreach(p axlDBFindByName('refdes "U5")->pins
  axlDeleteFillet(p))
```

### axlDeleteObject

刪除物件（也可刪底片設定），成功回傳 t；symbol 有 FIXED 屬性時回 nil、不動作。給 symbol 只會變回未擺放，元件還在（17.4／25.1 實測）；給線段會刪掉整條走線（17.2 實測）。給元件（component）或網路會刪到邏輯資料；'ripup 會連相關走線一起拆。

`axlDeleteObject(dbid 或 dbid 清單 ['ripup])`（17.2、17.4、25.1）

```skill
junk = axlDBGetShapes("MANUFACTURING/SCRATCH")
when(junk axlDeleteObject(junk))
```

### axlDeleteTaper

刪除走線或形狀上的 taper（線寬漸變段），回傳 t 或 nil。

`axlDeleteTaper(走線或形狀 dbid)`（17.2、17.4、25.1）

```skill
foreach(obj axlGetSelSet() axlDeleteTaper(obj))
```

### axlDetailLoad

把 IPF 圖檔的內容畫到目前作用層，可縮放（須大於 0.1）、以整數角度旋轉或鏡像。成功回傳 t，否則 nil。

`axlDetailLoad(檔名 位置 縮放倍率 旋轉角度 鏡像 t/nil)`（17.2、17.4、25.1）

```skill
axlDBControl('activeLayer "BOARD GEOMETRY/ASSEMBLY_DETAIL")
axlDetailLoad("conn_view.plt" 2500:1800 4.0 90 nil)
```

### axlDetailSave

把物件落在範圍內的圖形與附掛文字存成 IPF 檔，供 axlDetailLoad 載入；網路等邏輯物件會略過。成功回傳 t。

`axlDetailSave(檔名 範圍框 dbid 清單 [焊墊填滿 t/nil] [銅面與填滿矩形填滿 t/nil])，單一物件也要包成清單，第 5 個參數 25.1 起`（17.2、17.4、25.1）

```skill
syms = axlDBGetDesign()->symbols
axlDetailSave("corner.plt" list(0:0 1000:800) syms nil)
```

### axlGetModuleInstanceDefinition

查模組實例是用哪個模組定義建立的，傳回定義名稱字串，查不到為 nil。

`axlGetModuleInstanceDefinition(模組實例 dbid)`（17.2、17.4、25.1）

```skill
foreach(m axlSelectByName("MODULE" "*" t)
    printf("%s from %L\n" m->name axlGetModuleInstanceDefinition(m)))
```

### axlGetModuleInstanceLocation

查模組實例的擺放位置，傳回（原點 角度 [鏡像]）。角度是度數乘以 1000 的整數，有鏡像時才多一個 t。

`axlGetModuleInstanceLocation(模組實例 dbid)`（17.2、17.4、25.1）

```skill
loc = axlGetModuleInstanceLocation(modInst)
when(loc printf("origin %L, %.1f deg\n" car(loc) cadr(loc) / 1000.0))
```

### axlGetModuleInstanceLogicMethod

查模組實例的邏輯來源：0 是無邏輯，1 來自線路圖，2 來自模組定義。讀不到傳回 nil。

`axlGetModuleInstanceLogicMethod(模組實例 dbid)`（17.2、17.4、25.1）

```skill
when(axlGetModuleInstanceLogicMethod(modInst) == 1
    printf("nets come from the schematic\n"))
```

### axlGetModuleInstanceNetExceptions

查模組實例把哪些網路當成例外處理，傳回網路名稱清單，讀不到為 nil。

`axlGetModuleInstanceNetExceptions(模組實例 dbid)`（17.2、17.4、25.1）

```skill
skipped = axlGetModuleInstanceNetExceptions(modInst)
unless(member("AGND" skipped) printf("AGND is not an exception\n"))
```

### axlGetParam

依名稱取得設計、層、底片、shape 等參數的 dbid，再用 -> 讀欄位；給 nil 列出支援的名稱。名稱無效為 nil，但超出數量的文字區塊編號、已刪除的底片仍回非 nil（17.4 實測）。疊構層請改用 axlXSectionGet。

`axlGetParam("paramDesign"|"paramDisplay"|"paramTextBlock:編號"|"paramLayerGroup:類別"|"paramLayerGroup:類別/paramLayer:子類別"|"paramLayerGroup:ETCH/includeNonLayers"|"artwork"|"artwork:底片名"|"testprep"|"fillet"|"shapeDynamic"|"shapeStatic") 或 axlGetParam(nil)，25.1 另有 "customSmooth"`（17.2、17.4、25.1）

```skill
tb = axlGetParam("paramTextBlock:3")
printf("%L\n" tb->??)
```

### axlIsParamType

檢查傳入的是不是 axlGetParam 取得的參數 dbid，是則回傳 t，否則 nil。

`axlIsParamType(物件)`（17.2、17.4、25.1）

```skill
p = axlGetParam("paramDesign")
if(axlIsParamType(p)
  printf("%L\n" p->?)
  printf("not a parameter record\n"))
```

### axlRatsnestBlank

隱藏一條網路的所有鼠線。成功回傳 t，否則 nil。

`axlRatsnestBlank(網路 dbid)`（17.2、17.4、25.1）

```skill
foreach(n axlSelectByName("NET" '("GND" "VCC_3V3"))
  axlRatsnestBlank(n))
```

### axlRatsnestDisplay

顯示一條網路的所有鼠線，與 axlRatsnestBlank 相反。成功回傳 t，否則 nil。

`axlRatsnestDisplay(網路 dbid)`（17.2、17.4、25.1）

```skill
net = car(axlSelectByName("NET" "USB_DP"))
when(net axlRatsnestDisplay(net))
```

### axlSetParam

把 axlGetParam 取得並改過欄位的參數記錄寫回設計；成功傳回該記錄，失敗傳回 nil。

`axlSetParam(參數記錄 dbid)`（17.2、17.4、25.1）

```skill
tb = axlGetParam("paramTextBlock:5")
tb->photoWidth = 5.0
unless(axlSetParam(tb) println("text block not updated"))
```

### axlSetVariable

設定 Allegro 環境變數，只影響這次執行、不寫進 env 檔；唯讀或型別不合傳回 nil。傳回 t 不代表生效：執行中改 ads_sdlog、MISCPATH，檔案仍寫到原位置（17.4 實測）。

`axlSetVariable(變數名稱 字串/整數/t/nil/字串清單)`（17.2、17.4、25.1）

```skill
before = axlGetVariable("autosave_time")
axlSetVariable("autosave_time" 20)
printf("autosave was %L\n" before)
```

### axlSetVariableFile

設定環境變數並存進使用者自己的 env 檔，下次開啟仍有效；成功傳回 t。

`axlSetVariableFile(變數名稱 字串/整數/t/nil)`（17.2、17.4、25.1）

```skill
when(axlGetVariable("pcb_cursor") != "infinite"
    axlSetVariableFile("pcb_cursor" "infinite"))
```

### axlTestPoint

在接腳或貫孔上設測試點，nil 為取消。成功回傳 t；不符 testprep 設定時回傳原因符號，例如 'PAD_TOO_SMALL；其他錯誤為 nil。

`axlTestPoint(接腳或貫孔 'top/'bottom/nil)`（17.2、17.4、25.1）

```skill
st = axlTestPoint(car(axlGetSelSet()) 'bottom)
unless(st == t printf("Test point rejected: %L\n" st))
```

### axlText2Lines

把文字拆成筆畫，回傳依字元分組的 r_path 清單，可再畫成線或轉多邊形。不是文字或內容為空時回傳 nil。

`axlText2Lines(文字物件)`（17.2、17.4、25.1）

```skill
glyphs = axlText2Lines(car(axlGetSelSet()))
printf("%d characters, first one has %d strokes\n" length(glyphs) length(car(glyphs)))
```

### axlTextOrientationCopy

抄下現有文字的方向設定，回傳 axlDBCreateText 可直接用的結構，方便新文字沿用同一格式。參數有誤回傳 nil。

`axlTextOrientationCopy(文字物件 [文字方向結構])`（17.2、17.4、25.1）

```skill
style = axlTextOrientationCopy(car(axlGetSelSet()))
when(style axlDBCreateText("REV C" 500:250 style "BOARD GEOMETRY/SILKSCREEN_TOP"))
```
