# axl 函式參考：疊構、層與顏色顯示

[← 全部類別](README.md)

共 44 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlCVFColorChooserDlg

跳出色盤視窗讓使用者挑色，回傳含色號的清單，有開勾選框時再多一個勾選值。按取消得到 nil。

`axlCVFColorChooserDlg(初始色號 [顯示 highlight 勾選框 t/nil] [勾選初值 1/0])`（17.2、17.4、25.1）

```skill
pick = axlCVFColorChooserDlg(4 nil)
when(pick printf("user chose color %d\n" car(pick)))
```

### axlFilmCreate

新增一張 artwork 底片，同名則覆蓋。層名寫完整的 CLASS/SUBCLASS，只寫 CLASS 代表底下全部。成功回傳 t。

`axlFilmCreate(底片名 [?layers 層清單] [?negative t/nil] [?mirrored t/nil] [?rotation 0/90/180/270] [?xOffset X] [?yOffset Y] [?undefineLineWidth 線寬] [?drawHolesOnly t/nil] [?suppressUnconnectPads t/nil] [?suppressShapeFill t/nil] [?shapeBoundingBox 值] [?fullContact t/nil] [?vectorBasedPad t/nil] [?useApertureRotation t/nil] [?drawMissingPadApertures t/nil] [?sequence 順序] [?ipc2581 類別清單] [?domains 用途清單] [?polyCutLayer t/nil])，polyCutLayer 表示 poly via 的切割底片`（17.2、17.4、25.1）

```skill
axlFilmCreate("SILK_BOT" ?mirrored t ?undefineLineWidth 5.0
  ?layers list("BOARD GEOMETRY/SILKSCREEN_BOTTOM"
    "PACKAGE GEOMETRY/SILKSCREEN_BOTTOM"))
```

### axlGetExternalLayers

查設計最外側兩層的名稱，傳回 (頂層 底層)。拿到的只有子類別名，要當完整層名用時得自己補上類別。

`axlGetExternalLayers()，不帶引數`（17.2、17.4、25.1）

```skill
foreach(name axlGetExternalLayers()
  axlVisibleLayer(strcat("ETCH/" name) t))
axlVisibleUpdate(t)
```

### axlIsLayer

確認目前設計有沒有這個「類別/子類別」，有就回傳 t，沒有則為 nil。APD 的導體類別是 CONDUCTOR，但寫成 ETCH/子類別 也會回 t（17.4 實測）。

`axlIsLayer(層)`（17.2、17.4、25.1）

```skill
if(axlIsLayer("MANUFACTURING/HOLE_TABLE") println("ready") println("missing"))
```

### axlIsLayerNegative

判斷導體層是不是負片，是就回傳 t。正片與非導體層都回傳 nil。

`axlIsLayerNegative(導體層名)，只寫 subclass 名，例如 "TOP"`（17.2、17.4、25.1）

```skill
foreach(s axlSubclassRoute()
  when(axlIsLayerNegative(s) println(s)))
```

### axlIsVisibleLayer

查這一層現在有沒有打開顯示，有則回傳 t。關著或層名不存在都是 nil。

`axlIsVisibleLayer(層)`（17.2、17.4、25.1）

```skill
unless(axlIsVisibleLayer("ETCH/BOTTOM") println("BOTTOM is off"))
```

### axlLayerCreateCrossSection

已淘汰，請改用 axlXSectionCreate。原本用來在參考層上方插入疊構層，成功或該層已存在都回傳 t。

`axlLayerCreateCrossSection(參考層 層類型 材料 [新層名] ["POSITIVE"/"NEGATIVE"])`（17.2、17.4、25.1）

```skill
axlLayerCreateCrossSection("BOTTOM" "CONDUCTOR" "COPPER" "SIG_5")
```

### axlLayerCreateNonConductor

在 ETCH 以外的類別底下加一個子類別。建好或早已存在都回傳 t，名稱不合法為 nil。

`axlLayerCreateNonConductor(層)`（17.2、17.4、25.1）

```skill
axlLayerCreateNonConductor("MANUFACTURING/HOLE_TABLE")
```

### axlLayerDelete

刪一個疊構層，沒有名字的介電層用序號指定，從 0 起算。層上還有圖元或屬最外層時刪不掉，回傳 nil。

`axlLayerDelete(導體層名) 或 axlLayerDelete(疊構序號)`（17.2、17.4、25.1）

```skill
unless(axlLayerDelete("SIG_5") println("SIG_5 was not removed"))
```

### axlLayerExternal

判斷某層是不是外層，是則傳回 t，否則 nil。用數字時要給子類別編號，不是疊構裡的序號。

`axlLayerExternal(子類別名/子類別編號)`（17.2、17.4、25.1）

```skill
foreach(name '("TOP" "GND02" "BOTTOM")
  printf("%s external: %L\n" name axlLayerExternal(name)))
```

### axlLayerGet

取得一層的參數 dbid，可讀顏色與顯示狀態，沒有這層則為 nil。材料與厚度不在裡面。

`axlLayerGet(層)`（17.2、17.4、25.1）

```skill
lay = axlLayerGet("PACKAGE GEOMETRY/SILKSCREEN_TOP")
when(lay printf("color %L\n" lay->color))
```

### axlLayerPriorityClearAll

取消所有層的繪圖優先設定，回到一般繪圖順序，成功回傳 t。

`axlLayerPriorityClearAll()`（17.2、17.4、25.1）

```skill
axlLayerPriorityClearAll()
axlVisibleUpdate(t)
```

### axlLayerPriorityGet

給完整層名回傳優先值，1 最高、255 最低、0 是沒設定；只給類別則回傳所屬群組的代表類別。

`axlLayerPriorityGet(層) 或 axlLayerPriorityGet(類別)`（17.2、17.4、25.1）

```skill
println(axlLayerPriorityGet("ETCH/TOP"))
println(axlLayerPriorityGet("PIN"))
```

### axlLayerPriorityRestoreAll

套回 axlLayerPrioritySaveAll 存下的繪圖優先順序並回傳 t，沒有存檔可用則為 nil。

`axlLayerPriorityRestoreAll()`（17.2、17.4、25.1）

```skill
when(axlLayerPriorityRestoreAll() axlVisibleUpdate(t))
```

### axlLayerPrioritySaveAll

先存一份繪圖優先順序，方便事後還原。前一份還沒還原就再存，不會覆寫，只回傳 nil。

`axlLayerPrioritySaveAll()`（17.2、17.4、25.1）

```skill
saved = axlLayerPrioritySaveAll()
unless(saved println("restore the earlier copy first"))
```

### axlLayerPrioritySet

設定層的繪圖先後，1 最高、255 最低、0 取消。一級只放一層，而且要從 1 連續往下設。成功回傳 t。

`axlLayerPrioritySet(層 優先值)`（17.2、17.4、25.1）

```skill
axlLayerPrioritySet("ROUTE KEEPOUT/ALL" 1)
axlLayerPrioritySet("VIA KEEPOUT/ALL" 2)
axlVisibleUpdate(t)
```

### axlLayerSet

把改過的顏色或顯示狀態寫回該層，回傳同一個 dbid，失敗為 nil。畫面要另呼叫 axlVisibleUpdate。

`axlLayerSet(層參數 dbid)`（17.2、17.4、25.1）

```skill
silk = axlLayerGet("PACKAGE GEOMETRY/SILKSCREEN_BOTTOM")
silk->visibility = nil
when(axlLayerSet(silk) axlVisibleUpdate(nil))
```

### axlLayerViaLabel

查這一層的 via 標籤，疊構裡沒有自訂時就是層號。出錯回傳 nil。

`axlLayerViaLabel(導體層名) 或 axlLayerViaLabel(疊構序號)`（17.2、17.4、25.1）

```skill
foreach(s axlSubclassRoute()
  printf("%s = %L\n" s axlLayerViaLabel(s)))
```

### axlSubclasses

傳回某個類別底下的次類別名稱清單，可依層屬性篩選；只給 ?field 時挑出該欄位非 nil 的層。

`axlSubclasses(類別 [?field 欄位符號] [?value 值])`（17.2、17.4、25.1）

```skill
foreach(sc axlSubclasses("BOARD GEOMETRY")
    printf("BOARD GEOMETRY/%s\n" sc))
```

### axlSubclassFormPopup

替表單欄位建立次類別下拉選單，可帶各層顏色的色塊；給 nil 就列出整個類別。成功傳回 t。

`axlSubclassFormPopup(表單 欄位名稱 類別 次類別清單或 nil)`（17.2、17.4、25.1）

```skill
axlSubclassFormPopup(myForm "layer_pick" "MANUFACTURING"
    '("PROBE_TOP" "PROBE_BOTTOM"))
```

### axlSubclassRoute

傳回走線類別（PCB 是 ETCH，封裝是 CONDUCTOR）的次類別名稱清單，可依層屬性篩選。

`axlSubclassRoute([?field 欄位符號] [?value 值])`（17.2、17.4、25.1）

```skill
shown = axlSubclassRoute(?field 'visible)
printf("%d routing layers are on\n" length(shown))
```

### axlVisibleDesign

把所有層一次全開或全關，常用來限制選取函式能抓到的物件，畫面不會立刻更新。成功回傳 t，參數錯誤為 nil。

`axlVisibleDesign(t/nil)`（17.2、17.4、25.1）

```skill
keep = axlVisibleGet()
axlVisibleDesign(t)
axlVisibleSet(keep)
```

### axlVisibleGet

取得各 class 與 subclass 的可見狀態清單，t 為可見、nil 為不可見、-1 為部分可見。可交給 axlVisibleSet 還原。

`axlVisibleGet()`（17.2、17.4、25.1）

```skill
foreach(c axlVisibleGet()
  when(c->visible == -1 printf("%s is partly visible\n" c->class)))
```

### axlVisibleLayer

開關一層的可見性，層寫成 "ETCH/TOP" 形式，只寫 class 則整組一起改。成功回傳 t，層不存在為 nil。

`axlVisibleLayer(層 t/nil)`（17.2、17.4、25.1）

```skill
axlVisibleLayer("MANUFACTURING" nil)
axlVisibleLayer("REF DES/ASSEMBLY_TOP" t)
axlVisibleUpdate(nil)
```

### axlVisibleSet

套用 axlVisibleGet 存下的清單，還原整個設計的層可見性；要重畫另呼叫 axlVisibleUpdate。成功回傳 t，格式不對為 nil。

`axlVisibleSet(可見性清單)`（17.2、17.4、25.1）

```skill
snapshot = axlVisibleGet()
axlVisibleLayer("PIN" nil)
when(axlVisibleSet(snapshot) axlVisibleUpdate(nil))
```

### axlVisibleUpdate

改完層的顏色或可見性後，用它更新畫布與相關表單：t 立刻重畫，nil 等程式結束再畫。固定回傳 t。

`axlVisibleUpdate(t/nil)`（17.2、17.4、25.1）

```skill
axlVisibleLayer("DRC ERROR CLASS" t)
axlVisibleUpdate(t)
```

### axlXSectionAssign

把既有的層加進指定疊構，疊構名給 nil 是主疊構，重複加入也算成功；失敗為 nil。層名只認 etch 層，介電層要給 dbid 或序號。

`axlXSectionAssign(疊構名/nil 層 dbid/層名/序號/以上的清單)`（17.2、17.4、25.1）

```skill
stk = "FLEX_2L"
when(axlXSectionCreateStackup(stk)
  ok = axlXSectionAssign(stk list("L3_SIG" "L4_SIG"))
  printf("layers assigned: %L\n" ok))
```

### axlXSectionCopy

把疊構某一層的屬性抄成可修改的結構，拿來當新增層的範本；層名不會抄過來，需要時自己補。失敗為 nil。

`axlXSectionCopy(疊構層物件)`（17.2、17.4、25.1）

```skill
spec = axlXSectionCopy(axlXSectionGet(nil 'bottom))
when(spec printf("Bottom material: %s\n" spec->material))
```

### axlXSectionCreate

在疊構的指定位置上方加一層（'afterBottom 為底層之後），沒給結構就是未命名的 FR-4 介質層。多疊構設計可用名稱指定疊構，序號對應層物件的 number。回傳新層物件，失敗為 nil。

`axlXSectionCreate(疊構名/nil 'top/'bottom/'afterBottom/層名/序號 [疊構結構])`（17.2、17.4、25.1）

```skill
spec = axlXSectionModify(?name "SIG3" ?layerType "CONDUCTOR" ?material "COPPER")
axlXSectionCreate(nil 'bottom spec)
```

### axlXSectionCreateStackup

新增一組空的疊構，成功傳回 t，只該用在軟硬結合板。重名、名稱不合法、數量到上限或在符號編輯器裡執行，都會得到 nil。

`axlXSectionCreateStackup(疊構名稱)，名稱不分大小寫`（17.2、17.4、25.1）

```skill
unless(axlXSectionCreateStackup("FLEX_TAIL")
  printf("not created, existing: %L\n" axlXSectionGet(nil 'stackups)))
```

### axlXSectionDelete

刪除疊構中的一層，對應的走線層也一併刪除，所以該層上不能還有物件。成功回傳 t，失敗為 nil。

`axlXSectionDelete(疊構層物件/層名/序號)`（17.2、17.4、25.1）

```skill
unless(axlXSectionDelete("SIG3")
  axlMsgPut("SIG3 could not be removed"))
```

### axlXSectionDeleteStackup

刪除一組疊構，名稱不分大小寫，成功回傳 t。找不到，或還有 zone 在用它時刪不掉，回傳 nil。

`axlXSectionDeleteStackup(疊構名)`（17.2、17.4、25.1）

```skill
foreach(stk '("FLEX_OLD" "FLEX_TRIAL")
  unless(axlXSectionDeleteStackup(stk)
    printf("%s is still used or does not exist\n" stk)))
```

### axlXSectionGet

讀疊構資料，可取單層或全部層物件、層數、總厚度與鎖定狀態，出錯回傳 nil。只有一組疊構時給 nil；多疊構時 nil 代表全部疊構，序號要用層物件的 number 而非 position。

`axlXSectionGet(疊構名/nil 'all/'top/'bottom/'count/'number/'thickness/'stackups/'locked/層名/序號)，'number 為資料庫支援的疊構數上限`（17.2、17.4、25.1）

```skill
foreach(x axlXSectionGet(nil 'all)
  printf("%L  %s  %g\n" x->name x->layerType x->thickness))
```

### axlXSectionGetDrillDirection

查一組層對從哪一面鑽孔，起始層要在上方，序號 0 為 TOP。回傳 'top 或 'bottom，層對無效為 nil。

`axlXSectionGetDrillDirection(起始層/序號 結束層/序號)`（25.1）

```skill
when(axlXSectionGetDrillDirection("L5" "BOTTOM") == 'bottom
  axlMsgPut("L5-BOTTOM is drilled from below"))
```

### axlXSectionLayerFunctions

列出疊構 layerFunction 屬性能填的值，種類比 layerType 多。回傳字串清單。

`axlXSectionLayerFunctions()`（17.2、17.4、25.1）

```skill
foreach(f axlXSectionLayerFunctions() printf("%s\n" f))
```

### axlXSectionLayerTypes

列出疊構 layerType 屬性能填的值，新增或修改層之前可先查。回傳字串清單。

`axlXSectionLayerTypes()`（17.2、17.4、25.1）

```skill
when(member("PLANE" axlXSectionLayerTypes())
  axlMsgPut("PLANE layers are available"))
```

### axlXSectionModify

做出只含待改屬性的疊構結構，這一步不會動到設計，要再交給 axlXSectionSet 才生效。失敗為 nil。

`axlXSectionModify([?屬性 值 ...])`（17.2、17.4、25.1）

```skill
thin = axlXSectionModify(?thickness 0.035)
when(thin axlXSectionSet("L3" thin))
```

### axlXSectionRemove

把層從某組疊構移出，層本身還在，要刪層請用 axlXSectionDelete。只適用多疊構設計；成功或該層本來就不在其中都傳回 t，違反疊構規則時為 nil。

`axlXSectionRemove(疊構名/nil 層 dbid/層名/序號/以上的清單)，nil 代表 Primary 疊構，序號是在 All Stackups 裡的位置`（17.2、17.4、25.1）

```skill
unless(axlXSectionRemove("FLEX_TAIL" list("SIG03" "SIG04"))
  printf("layers could not be taken out of FLEX_TAIL\n"))
```

### axlXSectionRename

換掉一組疊構的名稱，成功回傳 t，失敗 nil。要改主疊構就傳 nil；改完後要單獨讀它，axlXSectionGet 得給新名稱。

`axlXSectionRename(原疊構名/nil 新名稱)`（17.2、17.4、25.1）

```skill
ok = axlXSectionRename("FLEX_TMP" "FLEX_TAIL")
unless(ok printf("rename failed, stackups: %L\n" axlXSectionGet(nil 'stackups)))
```

### axlXSectionSet

修改疊構中既有的一層，或鎖住介面上的增刪層與改值，改完 DRC 需重跑。成功回傳 t，失敗為 nil；但 ?name 和既有層同名時名稱不會改，也不回 nil，改名後要讀回確認（17.4 實測）。

`axlXSectionSet(疊構層物件/層名/序號 疊構結構) 或 axlXSectionSet('locked nil/'layer/'value/'(layer value))`（17.2、17.4、25.1）

```skill
er = axlXSectionModify(?dielectricConst "3.7")
axlXSectionSet(2 er)
```

### axlZoneAccess

用名稱或座標找區域（zone），或用 'trim 依其他區域與板框修剪它的外框。'name 傳回區域 dbid，'trim 成功為 t，失敗都是 nil。

`axlZoneAccess('name 區域名稱) 或 axlZoneAccess('point 座標) 或 axlZoneAccess('trim 區域名稱/dbid)`（17.2、17.4、25.1）

```skill
foreach(name '("BEND_A" "BEND_B" "RIGID_MAIN")
  unless(axlZoneAccess('trim name)
    printf("%s: outline not trimmed\n" name)))
```

### axlZoneCreate

用 RIGID_FLEX/RIGFLEX_ZONE_OUTLINE 上的 shape 建立 zone，失敗為 nil。建好後外框就不能改也不能刪，DRC 會過期，還要用 axlZoneAccess 修邊。

`axlZoneCreate(區域名稱 外框 shape dbid)`（17.2、17.4、25.1）

```skill
; 先選好 RIGID_FLEX/RIGFLEX_ZONE_OUTLINE 上的 shape
outline = car(axlGetSelSet())
when(axlZoneCreate("BEND_A" outline)
  axlZoneSet("BEND_A" 'stackup "FLEX_2L")
  axlZoneAccess('trim "BEND_A"))
```

### axlZoneDelete

把區域（zone）連同外框整組移除，成功傳回 t。傳回 nil 時先查表面層：只要還有符號放在上面就刪不掉，得先移走。

`axlZoneDelete(區域名稱/dbid)`（17.2、17.4、25.1）

```skill
unless(axlZoneDelete("BEND_AREA")
  printf("zone kept, look for symbols placed on it\n"))
```

### axlZoneSet

改 zone 的名稱、備註、疊構、room 或約束區，可一次給多組。疊構與約束區須先存在，room 則不能重名；備註、room、約束區給 nil 是刪除。

`axlZoneSet(區域名/zone dbid 選項 值 [選項 值 ...])，選項為 'name/'notes/'stackup/'room/'constraint`（17.2、17.4、25.1）

```skill
ok = axlZoneSet("BEND_A" 'stackup "FLEX_2L" 'notes "keep parts away")
unless(ok printf("zone was not updated\n"))
axlZoneSet("BEND_A" 'room nil)
```
