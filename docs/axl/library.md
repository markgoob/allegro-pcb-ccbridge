# axl 函式參考：焊墊、padstack 與零件符號

[← 全部類別](README.md)

共 36 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlBackDrill

已過時，請改用 axlBackdrillGet。原本用來分析單一孔的背鑽並回傳屬性串列，結果可能與設計實況不符。

`axlBackDrill(接腳或 via dbid 'top|'bottom)`（17.2、17.4、25.1）

```skill
hole = car(axlGetSelSet())
when(hole println(axlBackDrill(hole 'bottom)))
```

### axlCompAddPin

替元件加 pin，元件與 symbol 定義也一併修改，同型零件全都會變。pin 用 make_axlCompPinRecord 描述，成功回傳 t。

`axlCompAddPin(元件 dbid 絕對座標 t/nil pin 定義/清單)`（17.2、17.4、25.1）

```skill
comp = car(axlSelectByName("COMPONENT" "U7"))
rec = make_axlCompPinRecord(?pinUse 'BI ?swapCode 0 ?location 120:0 ?rotation 0.0)
axlCompAddPin(comp nil list(rec))
```

### axlCompareLayers

對兩組圖層做布林運算（預設 'OR），結果以 shape 放到輸出層，沒有該層就自動建立。成功回傳 t。

`axlCompareLayers(參考層/清單 比較層/清單 輸出層 [?action 'AND/'OR/'ANDNOT/'XOR] [?clearOutputLayer t/nil] [?extents 範圍框] [?shape 範圍 shape dbid])`（17.4、25.1）

```skill
axlCompareLayers("ETCH/L3" "ETCH/L4" "MANUFACTURING/L3_L4_DIFF"
  ?action 'XOR ?extents list(0:0 2000:1500))
```

### axlCompDeletePin

刪除元件的 pin，改的是定義，所以共用該定義的零件都會少掉同一支。pin 有 FIXED 時會失敗並回傳 nil。

`axlCompDeletePin(pin dbid/清單)`（17.2、17.4、25.1）

```skill
pins = axlSelectByName("PIN" '("U7.A1" "U7.A2"))
when(pins axlCompDeletePin(pins))
```

### axlCompMovePin

搬移元件上的 pin，依序做整組鏡射、整組旋轉、平移，中心點預設 0:0。成功回傳 t，超出範圍或 FIXED 則 nil。

`axlCompMovePin(pin dbid/清單 [?move 位移] [?groupMirror t/nil] [?groupRotation 角度] [?rotOrigin 中心點] [?pinRotation 角度])，至少給一個選項`（17.2、17.4、25.1）

```skill
ring = axlSelectByName("PIN" "U7.B*" t)
axlCompMovePin(ring ?move 0:-15.5 ?pinRotation 180.0)
```

### axlComponentChangeClass

把元件定義改成 IC、IO 或 DISCRETE 類別，回傳改之前的類別，失敗為 nil。下次匯入 ECO 會被改回去。

`axlComponentChangeClass(device 名稱/compdef dbid "IC"/"IO"/"DISCRETE")`（17.2、17.4、25.1）

```skill
rn = car(axlSelectByName("COMPONENT" "RN3"))
old = axlComponentChangeClass(rn->compdef "DISCRETE")
printf("class was %L\n" old)
```

### axlCompSetPinAttributes

修改 pin 的腳號、名稱、用途、padstack 等，沒給的就不動。有改到至少一支回傳 t。?connectType 只有 25.1 才有。

`axlCompSetPinAttributes(pin dbid/清單 [?number 腳號] [?name 名稱] [?use 用途] [?padstack 名稱/dbid] [?rotation 角度] [?swapCode 交換群組] [?connectType 連接型式])，至少給一個選項`（17.2、17.4、25.1）

```skill
axlCompSetPinAttributes(axlSelectByName("PIN" "J2.5")
  ?name "VBUS_SENSE" ?swapCode 0)
```

### axlDBAltOrigin

取得搬移零件時常用的基準點：本體中心、原點或 pin 1。回傳座標，物件不支援該模式則為 nil。

`axlDBAltOrigin('center/'origin/'pin1 物件 dbid)`（17.2、17.4、25.1）

```skill
foreach(sym axlSelectByName("REFDES" "U*" t)
  printf("%s body center %L\n" sym->refdes axlDBAltOrigin('center sym))
)
```

### axlDBCreatePadStack

在設計中新增 padstack，回傳 dbid 或 nil。鑽孔與各層 pad 要先用對應的 make_ 函式建好再傳入。

`axlDBCreatePadStack(名稱 鑽孔定義/nil pad 定義清單 [略過檢查 t/nil])`（17.2、17.4、25.1）

```skill
drl = make_axlPadStackDrill(?holeType 'CIRCLE_DRILL ?drillDiameter 12 ?plating 'PLATED)
pads = foreach(mapcar ly '("TOP" "BOTTOM") make_axlPadStackPad(?layer ly ?type 'REGULAR ?figure 'CIRCLE ?figureSize 24:24))
axlDBCreatePadStack("LAB_V12C24" drl pads t)
```

### axlDBCreatePin

在 package 或 mechanical symbol 裡加 pin，腳號給 nil 就是機構 pin。回傳 (dbid 有無 DRC) 或 nil。

`axlDBCreatePin(padstack 名稱/dbid 位置 腳號文字/nil [旋轉角] [bondpad t/nil])`（17.2、17.4、25.1）

```skill
ori = make_axlTextOrientation(?textBlock "3" ?rotation 0.0 ?justify "center")
num = make_axlPinText(?number "A7" ?offset 0:20 ?text ori)
axlDBCreatePin("bga_ball_18" 0:31.5 num)
```

### axlDBCreateSymbol

把未擺放的零件或指定名稱的 symbol 擺到指定位置。回傳 (symbol dbid 有無 DRC)，沒擺成為 nil；已經擺好的零件編號也回 nil，不會被搬動（17.4 實測）。

`axlDBCreateSymbol(零件編號 位置 [鏡射 t/nil/'GEOMETRY/'LAYERS] [旋轉角] [內埋層]) 或 axlDBCreateSymbol((symbol 名稱 [類型] [零件編號]) 位置 [鏡射 t/nil/'GEOMETRY/'LAYERS] [旋轉角] [內埋層])`（17.2、17.4、25.1）

```skill
res = axlDBCreateSymbol("C118" 1640.0:975.0 t 270.0)
when(res printf("placed %s\n" car(res)->refdes))
```

### axlDBCreateSymbolAutosilk

重新產生某個 symbol 的 AUTOSILK 資料，附近受影響的部分也會更新。dbid 確實是 symbol 就回傳 t。

`axlDBCreateSymbolAutosilk(symbol dbid)`（17.2、17.4、25.1）

```skill
foreach(s axlSelectByName("REFDES" "J*" t)
  axlDBCreateSymbolAutosilk(s)
)
```

### axlDBCreateSymbolSkeleton

先放只有 pin 的 symbol，圖形再自行補上，適合寫轉檔程式。腳數與腳號要和零件庫一致，回傳 (dbid 有無 DRC) 或 nil。

`axlDBCreateSymbolSkeleton(零件編號/(symbol 名稱 [類型] [零件編號]) 位置 鏡射 t/nil/'GEOMETRY/'LAYERS 旋轉角/nil pin 資料清單 [內埋層])`（17.2、17.4、25.1）

```skill
p1 = make_axlPinData(?number "1" ?padstack "rect_a" ?origin -35:0 ?rotation 0)
p2 = make_axlPinData(?number "2" ?padstack "rect_a" ?origin 35:0 ?rotation 0)
axlDBCreateSymbolSkeleton('("chip2" "PACKAGE") 2400:1800 nil 0.0 list(p1 p2))
```

### axlDBCreateSymDefSkeleton

直接在設計裡建立 symbol 定義，不必先有零件庫檔案；內容最多只有 pin，圖形要另外加。回傳定義的 dbid 或 nil。

`axlDBCreateSymDefSkeleton((symbol 名稱 ["package"/"mechanical"/"format"/"shape"/"flash"]) (左下 右上) [pin 資料清單])`（17.2、17.4、25.1）

```skill
box = list(-60:-60 60:60)
sd = axlDBCreateSymDefSkeleton('("FIDUCIAL_40" "mechanical") box)
when(sd printf("symdef %s created\n" sd->name))
```

### axlDBCreateVia

在指定座標放一顆 via，設計裡沒有的 padstack 會從 PADPATH 載入。回傳 (via dbid 有無 DRC) 或 nil。

`axlDBCreateVia(padstack 名稱/dbid 位置 [網路名] [鏡射 t/nil/'GEOMETRY/'LAYERS] [旋轉角] [所屬 symbol dbid])`（17.2、17.4、25.1）

```skill
for(i 0 4
  axlDBCreateVia("VIA10-22" list(1000 + i * 40 500) "GND")
)
```

### axlDBGetPad

取得接腳、via 或 padstack 在某層的焊墊 dbid，沒有則 nil。層也可用 'internal、'adjacent 等符號。

`axlDBGetPad(接腳、via 或 padstack dbid 層 "REGULAR" 或 "ANTI" 或 "THERMAL" 或 "KEEPOUT")`（17.2、17.4、25.1）

```skill
ps = axlDBFindByName('padstack "VIA10D5")
pad = axlDBGetPad(ps "ETCH/TOP" "ANTI")
when(pad printf("antipad %s %L\n" pad->figureName pad->bBox))
```

### axlDieTextIn

由文字檔匯入 die，等同用程式跑 Die Text-In 精靈。成功回傳 t，選項有誤回傳錯誤訊息，其他失敗回傳 nil。

`axlDieTextIn(檔名 [?delim 分隔字元] [?delimConsec t/nil] [?delimTrail t/nil] [?header 欄名清單] [?unMirrorY t/nil] [?symName symbol 名稱] [?refDes 零件編號] [?origin 原點] [?extents 範圍] [?rotation 角度] [?layer 焊墊層] [?shrink 縮小比例] [?scribe 切割道清單])`（17.4、25.1）

```skill
res = axlDieTextIn("rf_die.txt" ?delim "," ?refDes "DIE2" ?rotation 90.0)
unless(res == t printf("import failed: %L\n" res))
```

### axlPadFigureTypes

查這個版本認得哪些 pad 圖形名稱，回傳字串清單。個別圖形不一定每種 pad 或每一層都能用。

`axlPadFigureTypes()`（17.2、17.4、25.1）

```skill
foreach(fig axlPadFigureTypes() printf("%s\n" fig))
```

### axlPadOnLayer

判斷 pin、via 在某走線層上有沒有 pad，預設會把 pad 抑制算進去；層號從 0 起算。該層只有 anti 或 thermal pad 也回 t，要確認有 regular pad 得再查 axlDBGetPad（17.4 實測）。

`axlPadOnLayer(pin、via 或 padstack dbid 層名|層號 [忽略 pad 抑制])`（17.2、17.4、25.1）

```skill
pin = car(axlSelectByName("PIN" "U4.12"))
unless(axlPadOnLayer(pin "BOTTOM") printf("U4.12 has no pad on BOTTOM\n"))
```

### axlPadstackEdit

改 padstack 的鑽孔、電鍍、用途等全域屬性（不含各層 pad），板上全部一起變；'pluralVia 只能改還沒被使用的貫孔型。回傳 t 或 nil，兩個引數都給 nil 則列出屬性名。

`axlPadstackEdit(padstack 名|dbid '屬性 新值) 或 axlPadstackEdit(padstack 名|dbid '((屬性 新值) ...)) 或 axlPadstackEdit(nil nil)`（17.2、17.4、25.1）

```skill
axlPadstackEdit("VIA20D10" '((drillDiameter 10.0) (plating "PLATED")))
```

### axlPadstackGetMultiDrillLocations

取得 padstack 內每個鑽孔相對於原點的座標清單；單孔 padstack 也能用，只回一個點。

`axlPadstackGetMultiDrillLocations(padstack dbid)`（17.4、25.1）

```skill
foreach(ps axlDBGetDesign()->padstacks
  printf("%s: %d hole(s)\n" ps->name length(axlPadstackGetMultiDrillLocations(ps))))
```

### axlPadstackSetType

把 via 的 padstack 在盲埋孔與微孔之間切換，改完 DRC 會變成過期。成功回傳 t，否則 nil。

`axlPadstackSetType(padstack 名|dbid 'bbvia|'uvia) 或 axlPadstackSetType(padstack 名|dbid 'type 'bbvia|'uvia)`（17.2、17.4、25.1）

```skill
foreach(name '("BB_L1_L2" "BB_L7_L8")
  unless(axlPadstackSetType(name 'uvia) printf("skip %s\n" name)))
```

### axlPadstackToDisk

把板子裡的 padstack 匯出成 .pad 檔；不給引數就全部匯出，可另取檔名。成功回傳 t，否則 nil。

`axlPadstackToDisk([padstack 名] [輸出檔名])`（17.2、17.4、25.1）

```skill
when(axlPadstackToDisk("SMD0402" "SMD0402_REVB")
  printf("SMD0402_REVB.pad written\n"))
```

### axlPadstackUsageTypes

列出 padstack 可設定的用途類型字串，寫 axlPadstackEdit 的 usage 屬性前可先查。

`axlPadstackUsageTypes()`（17.2、17.4、25.1）

```skill
printf("%d usage types: %L\n" length(axlPadstackUsageTypes()) axlPadstackUsageTypes())
```

### axlPadSuppressGet

查各層對 pin、via 的 pad 抑制設定。單層回傳 (層名 [pin] [via])，給 nil 則由上到下列出全部；層號從 0 起算。

`axlPadSuppressGet(nil | 層名 | 層號)`（17.2、17.4、25.1）

```skill
foreach(row axlPadSuppressGet(nil)
  when(memq('via cdr(row)) printf("via pads suppressed on %s\n" car(row))))
```

### axlPadSuppressOkLayer

判斷某層能不能設 pad 抑制；只有非負片的內層走線或鋪銅層可以。回傳 t 或 nil。

`axlPadSuppressOkLayer(層名|層號)`（17.2、17.4、25.1）

```skill
layers = setof(n '("L2" "L3" "L4") axlPadSuppressOkLayer(n))
```

### axlPadSuppressSet

開關動態 pad 抑制，並設定各層要抑制 pin、via 或都不抑制；第一個引數 nil 表示維持現有開關。回傳 t 或 nil。

`axlPadSuppressSet('on|'off|nil 'all|'none|nil|((層名 pin via) ...)) 或 axlPadSuppressSet('on|'off|nil 層名|層號 (pin via)|nil)`（17.2、17.4、25.1）

```skill
axlPadSuppressSet('on '(("L3" via) ("L6" via pin)))
```

### axlPadUserMaskLayers

列出自訂的 pad mask 層；'max 查上限，'create 新增並回傳 t 或 nil。名稱以 _TOP、_BOTTOM 結尾才會鏡射。

`axlPadUserMaskLayers(['max]) 或 axlPadUserMaskLayers('create 層名)`（17.2、17.4、25.1）

```skill
unless(member("PEELMASK_TOP" axlPadUserMaskLayers())
  axlPadUserMaskLayers('create "PEELMASK_TOP"))
```

### axlReplacePadstack

換掉 pin 或 via 的 padstack，新的必須已在板子裡；可能造成斷線或 DRC。回傳實際換成功的清單，沒有則 nil。

`axlReplacePadstack(pin 或 via dbid|清單 padstack 名|dbid)`（17.2、17.4、25.1）

```skill
picked = axlGetSelSet()
done = axlReplacePadstack(picked "VIA18D8")
printf("%d of %d changed\n" length(done) length(picked))
```

### axlStepDelete

取消定義上掛的 STEP 模型，'primary 與 'alt 要分開刪；成功回傳 t，否則 nil。第二個參數是 symbol 或元件定義的名稱，不是 refdes，在 .dra 裡給 nil。

`axlStepDelete('primary/'alt/nil 定義名稱/dbid/nil)，第一個參數給 nil 等於 'primary`（17.2、17.4、25.1）

```skill
def = "SOT23_5"
when(axlStepGet(nil 'alt def)
  printf("alt model removed: %L\n" axlStepDelete('alt def)))
```

### axlStepGet

讀符號或元件定義的 STEP 對應，傳回含偏移、旋轉、顏色與模型名的屬性清單。第一個引數給 'map 則改傳回已有的對應種類；沒有對應時為 nil。

`axlStepGet(nil/'map 'primary/'alt/nil 定義名稱/symdef 或 compdef 的 dbid/nil)，在 .dra 裡最後一個引數給 nil`（17.2、17.4、25.1）

```skill
foreach(sym axlDBGetDesign()->symbols
  m = axlStepGet(nil 'primary sym->definition)
  when(m
    printf("%L %L z=%L\n" sym->refdes m->step_name m->offset_z)))
```

### axlStepMappedInstance

查某顆零件有沒有對應的 STEP 模型，有則回傳 t。nil 也可能是查詢出錯，例如 refdes 打錯。

`axlStepMappedInstance(refdes/symbol dbid/元件 dbid)`（17.2、17.4、25.1）

```skill
foreach(c axlDBGetDesign()->components
  unless(axlStepMappedInstance(c)
    printf("%s has no STEP model\n" c->name)))
```

### axlStepSet

替符號或元件定義指派 STEP 模型，成功傳回 t，否則 nil。檔名給 nil 是沿用現有模型、只改偏移或旋轉；偏移量用目前的設計單位。

`axlStepSet('primary/'alt/nil 定義名稱/symdef 或 compdef 的 dbid/nil STEP 檔名/nil 對應清單/nil)，對應清單形如 '(offset_z 值 rotation_x 值)，在 .dra 裡第二個引數給 nil`（17.2、17.4、25.1）

```skill
ok = axlStepSet('primary "SOT23-5" "sot23_5" '(offset_z 0.1 rotation_z 90.0))
unless(ok printf("STEP model not assigned\n"))
```

### axlSymbolAttach

把走線、靜態形狀、文字等物件掛到某個已擺放的符號上，例如讓扇出線跟著零件；成功傳回 t。

`axlSymbolAttach(符號 dbid 物件 dbid 或清單)`（17.2、17.4、25.1）

```skill
sym = car(axlSelectByName("REFDES" "U9"))
fan = axlDBCreatePath(axlPathStart(list(12.0:8.0 12.0:9.5) 0.2) "ETCH/TOP")
when(fan axlSymbolAttach(sym car(fan)))
```

### axlSymbolDetach

解除物件與符號的關聯：'allEtch 放掉全部銅箔物件，'allClineVia 則保留形狀；成功傳回 t。

`axlSymbolDetach(符號 dbid 物件 dbid/清單/'allEtch/'allClineVia)`（17.2、17.4、25.1）

```skill
foreach(s axlSelectByName("REFDES" '("U2" "U3"))
    axlSymbolDetach(s 'allEtch))
```

### axlViaZLength

算貫孔從一層到另一層的垂直長度，預設不計起訖兩層的厚度，可用第三個參數加計。回傳值為設計單位。

`axlViaZLength(起始層 結束層 ['first/'second/'both/nil])`（17.2、17.4、25.1）

```skill
inner = axlViaZLength("TOP" "L3")
full = axlViaZLength("ETCH/TOP" "ETCH/BOTTOM" 'both)
```
