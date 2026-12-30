# axl 函式參考：形狀、多邊形與路徑

[← 全部類別](README.md)

共 52 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlDBActiveShape

取得目前還開著、尚未收尾的 shape，沒有則回傳 nil。開新 shape 之前可先用它確認。

`axlDBActiveShape()`（17.2、17.4、25.1）

```skill
cur = axlDBActiveShape()
when(cur axlDBCreateCloseShape(cur))
```

### axlDBComposeShapesFromLines

把線段圍成的輪廓做成 shape，小缺口會自動接上，內圈可成為挖空。回傳 dbid 或其清單，出錯時是錯誤訊息字串。

`axlDBComposeShapesFromLines(線段 dbid/清單 最大缺口/nil 圓角半徑/nil 目的層 填滿 t/nil [網路名] [刪除原線 t/nil])`（17.4、25.1）

```skill
segs = axlGetSelSet()
res = axlDBComposeShapesFromLines(segs 2.0 nil "ETCH/BOTTOM" t "PGND" nil)
when(stringp(res) printf("compose failed: %s\n" res))
```

### axlDBCreateCircle

畫一個圓，沒指定層就畫在作用中的層。回傳 (圓的 dbid 清單 有無 DRC)，沒畫成則為 nil。

`axlDBCreateCircle((圓心 半徑) [線寬] [層] [所屬 symbol dbid])`（17.2、17.4、25.1）

```skill
axlDBCreateCircle(list(1250:800 40.0) 5.0 "BOARD GEOMETRY/SILKSCREEN_TOP")
```

### axlDBCreateCloseShape

把開啟中的 shape 收尾，此時才填滿並跑 DRC。矩形輪廓預設存成 rectangle，給 t 可避免。回傳 (dbid 有無 DRC) 或 nil。

`axlDBCreateCloseShape(開啟中的 shape dbid [保留為 shape t/nil])`（17.2、17.4、25.1）

```skill
rim = axlPathStart(list(0:0 300:0 300:120 0:120 0:0))
shp = axlDBCreateOpenShape(rim t "ETCH/BOTTOM" "GND")
res = axlDBCreateCloseShape(shp t)
```

### axlDBCreateLine

依點清單畫等寬直線段。在 ETCH 層要碰到帶網路的 pin、via 等物件才會成為有網路的 cline，否則只得到無網路的 path；指定 'line 則是普通線。回傳 (dbid 清單 有無 DRC) 或 nil。

`axlDBCreateLine(點清單 [線寬] [層] [網路名/'line] [所屬 symbol dbid] ['SOLID/'HIDDEN/'PHANTOM/'DOTTED/'CENTER])`（17.2、17.4、25.1）

```skill
axlDBCreateLine(list(200:200 200:650 480:650) 8.0 "ETCH/TOP" "LED_A")
```

### axlDBCreateOpenShape

建立可再加減挖空的 shape，回傳 dbid 或 nil。輪廓要頭尾相接，做完必須關閉；放在 BOUNDARY 類別就是動態 shape。

`axlDBCreateOpenShape(polygon/r_path [t/nil/axlFill 清單] [層] [網路名/dbid] [所屬 symbol dbid])`（17.2、17.4、25.1）

```skill
shp = axlDBCreateOpenShape(axlPathStart(list(0:0 800:0 800:500 0:500 0:0)) t "ETCH/L2" "GND")
axlDBCreateVoidCircle(shp list(400:250 60.0))
axlDBCreateCloseShape(shp)
```

### axlDBCreatePath

把 r_path 畫成線，ETCH 層預設是 cline，歸入先碰到的網路，不一定是指定的那個；沒碰到腳、via 或鋪銅就不掛網路。回傳 (dbid 清單 有無 DRC) 或 nil。

`axlDBCreatePath(r_path [層] [網路名/'line] [所屬 symbol dbid] [屬性清單] ['SOLID/'HIDDEN/'PHANTOM/'DOTTED/'CENTER])`（17.2、17.4、25.1）

```skill
bend = axlPathStart(list(600:600 900:600) 10.0)
axlPathLine(bend 10.0 1100:800)
axlDBCreatePath(bend "ETCH/BOTTOM" "MOTOR_A")
```

### axlDBCreateRectangle

用兩個對角點畫矩形，預設不填滿，此時網路名無效。回傳 (dbid 有無 DRC)，網路不存在或該層不允許則 nil。

`axlDBCreateRectangle((左下 右上) [填滿 t/nil/線型符號] [層] [網路名] [所屬 symbol dbid])`（17.2、17.4、25.1）

```skill
axlDBCreateRectangle(list(50:50 950:650) t "ROUTE KEEPOUT/BOTTOM")
```

### axlDBCreateShape

一步做好 shape 並收尾，不需要挖空時用它最省事。回傳 (dbid 有無 DRC) 或 nil。

`axlDBCreateShape(polygon/r_path [t/nil/axlFill 清單] [層] [網路名] [所屬 symbol dbid])`（17.2、17.4、25.1）

```skill
hatch = list(make_axlFill(?origin 0:0 ?width 6.0 ?spacing 20.0 ?angle 45.0))
rim = axlPathStart(list(0:0 1000:0 500:700 0:0))
axlDBCreateShape(rim hatch "ETCH/TOP" "CHASSIS")
```

### axlDBCreateVoid

在 shape 上挖出任意形狀的空洞並回傳其 dbid，失敗為 nil。給 nil 表示挖目前開啟中的那個 shape。

`axlDBCreateVoid(shape dbid/nil r_path/polygon)`（17.2、17.4、25.1）

```skill
axlDBOpenShape(car(axlGetSelSet()))
axlDBCreateVoid(nil axlPathStart(list(100:100 180:100 180:160 100:160 100:100)))
axlDBCreateCloseShape(axlDBActiveShape())
```

### axlDBCreateVoidCircle

在開啟中的 shape 上挖圓孔，沒有開啟的 shape 就不能用。回傳圓孔的 dbid，失敗為 nil。

`axlDBCreateVoidCircle(開啟中的 shape dbid (圓心 半徑) [邊線寬])`（17.2、17.4、25.1）

```skill
cur = axlDBActiveShape()
when(cur axlDBCreateVoidCircle(cur list(640:410 62.5)))
```

### axlPathArcAngle

從路徑目前的端點接一段圓弧到終點，以弧所張的角度（度）決定形狀。回傳路徑，失敗為 nil。

`axlPathArcAngle(路徑 線寬|nil 終點 是否順時針 張角)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0) 6.0)
axlPathArcAngle(p nil 100:0 t 90.0)
axlDBCreatePath(p "ETCH/BOTTOM")
```

### axlPathArcCenter

從路徑目前的端點接一段圓弧到終點，以圓心的絕對座標決定形狀。回傳路徑，失敗為 nil。

`axlPathArcCenter(路徑 線寬|nil 終點 是否順時針 圓心)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(50:0) 5.0)
axlPathArcCenter(p nil 0:50 nil 0:0)
```

### axlPathArcRadius

從路徑目前的端點接一段圓弧到終點，以半徑決定形狀；大弧旗標給 t 會走 180 度以上那一側。回傳路徑或 nil。

`axlPathArcRadius(路徑 線寬|nil 終點 是否順時針 是否取大弧 半徑)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0) 10.0)
unless(axlPathArcRadius(p nil 40:40 nil nil 40.0) printf("arc not possible\n"))
```

### axlPathGetLastPathSeg

取出路徑最後加上的那一段，再交給 axlPathSegGet 系列查端點或線寬。不是路徑就回傳 nil。

`axlPathGetLastPathSeg(路徑)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0 80:0 80:35) 5.0)
tail = axlPathSegGetEndPoint(axlPathGetLastPathSeg(p))
```

### axlPathGetPathSegs

依畫線順序回傳路徑的線段清單，適合逐段檢查。不是路徑就回傳 nil。

`axlPathGetPathSegs(路徑)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0 60:0 60:60) 4.0)
foreach(s axlPathGetPathSegs(p)
  printf("to %L width %L\n" axlPathSegGetEndPoint(s) axlPathSegGetWidth(s)))
```

### axlPathGetWidth

查建立路徑時設定的預設線寬，不受個別線段自訂線寬影響。路徑是空的或引數不對則回傳 nil。

`axlPathGetWidth(路徑)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(10:10 90:10) 7.5)
printf("default width %g\n" axlPathGetWidth(p))
```

### axlPathLine

從路徑目前的端點接一段直線到終點（絕對座標）；線寬給 nil 就用路徑預設值。回傳路徑，失敗為 nil。

`axlPathLine(路徑 線寬|nil 終點)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(500:500) 6.0)
axlPathLine(p nil 500:750)
axlPathLine(p 10.0 640:750)
```

### axlPathOffset

把整條路徑的每個點平移同樣的 X、Y 量，回傳一條新的路徑。

`axlPathOffset(路徑 位移)`（17.2、17.4、25.1）

```skill
base = axlPathStart(list(0:0 200:0) 5.0)
for(i 1 3 axlDBCreatePath(axlPathOffset(base list(0 i*25)) "ETCH/TOP"))
```

### axlPathSegGetArcCenter

查圓弧線段的圓心座標；直線段回傳 nil，所以也能拿來分辨直線與圓弧。

`axlPathSegGetArcCenter(路徑線段)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(30:0 70:0) 4.0)
axlPathArcAngle(p nil 70:40 nil 180.0)
arcs = setof(s axlPathGetPathSegs(p) axlPathSegGetArcCenter(s))
```

### axlPathSegGetArcClockwise

查圓弧線段的方向：順時針回傳 t，逆時針回傳 nil。

`axlPathSegGetArcClockwise(路徑線段)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:20) 4.0)
axlPathArcCenter(p nil 20:0 t 0:0)
dir = if(axlPathSegGetArcClockwise(axlPathGetLastPathSeg(p)) "CW" "CCW")
```

### axlPathSegGetEndPoint

查一段路徑線段的終點座標；引數不是線段或結構是空的則回傳 nil。

`axlPathSegGetEndPoint(路徑線段)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0 15:0 15:45) 3.0)
pts = mapcar('axlPathSegGetEndPoint axlPathGetPathSegs(p))
```

### axlPathSegGetWidth

查單一線段自己的線寬，與整條路徑的預設線寬分開。引數不是線段則回傳 nil。

`axlPathSegGetWidth(路徑線段)`（17.2、17.4、25.1）

```skill
p = axlPathStart(list(0:0) 5.0)
axlPathLine(p 12.0 0:90)
w = axlPathSegGetWidth(axlPathGetLastPathSeg(p))
```

### axlPathStart

用一串絕對座標建立記憶體中的路徑，一個點只定起點，多個點連成直線；線寬也是後續線段的預設值。回傳路徑或 nil。

`axlPathStart(點清單 [線寬])`（17.2、17.4、25.1）

```skill
trace = axlPathStart(list(120:80 120:200 260:200) 5.0)
axlDBCreatePath(trace "ETCH/TOP" "SPI_CLK")
```

### axlPathStartCircle

建立只含一個整圓的路徑，供後續畫線或鋪銅。線寬必填且要用浮點數，可為 0.0。回傳路徑或 nil。

`axlPathStartCircle(((X Y) 半徑) 線寬)`（17.2、17.4、25.1）

```skill
ring = axlPathStartCircle(list(350:350 45.0) 6.0)
axlDBCreatePath(ring "BOARD GEOMETRY/SILKSCREEN_TOP")
```

### axlPolyErrorGet

多邊形運算回傳 nil 之後，用它取得最近一次的錯誤訊息字串；沒有錯誤則回傳 nil。

`axlPolyErrorGet()`（17.2、17.4、25.1）

```skill
grown = axlPolyExpand(axlPolyFromDB(car(axlGetSelSet())) 6.0 'NONE)
unless(grown printf("%L\n" axlPolyErrorGet()))
```

### axlPolyExpand

把多邊形往外擴，負值則內縮，最後一個引數決定轉角修法；不收洞多邊形。回傳多邊形清單，縮到消失是 (nil)，失敗是 nil。

`axlPolyExpand(多邊形|清單 擴張量 'NONE|'ACU_ARC|'ACU_BLUNT|'ALL_ARC)`（17.2、17.4、25.1）

```skill
polys = axlPolyFromDB(car(axlGetSelSet()))
gap = -20.0
inner = axlPolyExpand(polys gap 'ACU_BLUNT)
```

### axlPolyFromDB

把線、鋪銅、pin、via 或封閉路徑轉成多邊形，供布林運算或算面積。回傳多邊形清單，不能轉則 nil。

`axlPolyFromDB(dbid|路徑 [?endCapType 'SQUARE|'OCTAGON|'ROUND] [?layer "ETCH/TOP"] [?padType 'REGULAR|'ANTI|'THERMAL|'KEEPOUT] [?holes t|nil] [?line2poly t|nil] [?xhatch t|nil])`（17.2、17.4、25.1）

```skill
pin = car(axlSelectByName("PIN" "J1.1"))
pad = car(axlPolyFromDB(pin ?layer "ETCH/TOP"))
when(pad printf("pad area %g\n" pad->area))
```

### axlPolyFromDrillHole

把 pin、via 或 padstack 的成品孔轉成多邊形；多孔 padstack 預設只給整體範圍，第二個引數給 t 才逐孔輸出。沒有孔則回傳 nil。

`axlPolyFromDrillHole(pin、via 或 padstack dbid [是否逐孔])`（25.1；17.4 S024 也查得到這個名稱）

```skill
via = car(axlGetSelSet())
holes = axlPolyFromDrillHole(via t)
printf("%d hole polygon(s)\n" length(holes))
```

### axlPolyFromHole

把鋪銅多邊形的 holes 裡的一個洞轉成一般實心多邊形，才能拿去擴張或布林運算。回傳清單，失敗為 nil。

`axlPolyFromHole(洞多邊形)`（17.2、17.4、25.1）

```skill
poly = car(axlPolyFromDB(car(axlGetSelSet())))
solids = foreach(mapcan h poly->holes axlPolyFromHole(h))
```

### axlPolyMemUse

除錯用，回傳五個整數；第一個是 SKILL 還在用的多邊形數。程式收尾並做過 gc() 後應為 0，否則多半是全域變數沒清成 nil。

`axlPolyMemUse()`（17.2、17.4、25.1）

```skill
live = car(axlPolyMemUse())
when(live > 0 printf("%d polygons still referenced\n" live))
```

### axlPolyOffset

平移多邊形；預設直接改原物件，第三個引數給 t 則移動副本。結果不能超出圖面，給清單就回傳清單。

`axlPolyOffset(多邊形|清單 位移 [是否複製])`（17.2、17.4、25.1）

```skill
src = car(axlPolyFromDB(car(axlGetSelSet())))
moved = axlPolyOffset(src 150.0:0.0 t)
```

### axlPolyOperation

對兩組多邊形做交集、聯集或 A 減 B，不收洞多邊形。回傳多邊形清單；結果是空的為 (nil)，運算失敗為 nil。

`axlPolyOperation(多邊形 A|清單 多邊形 B|清單 'AND|'OR|'ANDNOT)`（17.2、17.4、25.1）

```skill
sel = axlGetSelSet()
hit = axlPolyOperation(axlPolyFromDB(car(sel)) axlPolyFromDB(cadr(sel)) 'AND)
when(car(hit) printf("common area found\n"))
```

### axlPolyTrim

只修轉角、不改外框大小：倒角或圓角，FULL 開頭的模式連直角也修。回傳修好的多邊形，失敗為 nil。

`axlPolyTrim(多邊形|清單 'CHAMFER|'ROUND|'FULL_CHAMFER|'FULL_ROUND [轉角半徑])`（17.4、25.1）

```skill
raw = axlPolyFromDB(car(axlGetSelSet()))
soft = axlPolyTrim(raw 'CHAMFER 4.0)
```

### axlShapeArea

算 shape 的面積，單位是設計單位的平方，挖空部分會扣掉；不是 shape 時為 nil。網格與未填滿的 shape 都當成實心，不等於實際銅面積。

`axlShapeArea(nil shape/矩形/void 的 dbid)，第一個引數固定給 nil`（17.2、17.4、25.1）

```skill
foreach(s axlGetSelSet()
  a = axlShapeArea(nil s)
  when(a printf("%L area %.3f\n" s->layer a)))
```

### axlShapeAutoVoid

替靜態銅面自動避讓挖空，選項可保留原有散熱連接或決定能否裂成多塊；傳回形狀清單，失敗傳回 nil。

`axlShapeAutoVoid(靜態形狀 dbid ['noRipThermals/'fragment/'noFragment 或選項清單])`（17.2、17.4、25.1）

```skill
pour = car(axlDBGetShapes("ETCH/BOTTOM"))
pieces = axlShapeAutoVoid(pour 'noFragment)
printf("%d piece(s)\n" length(pieces))
```

### axlShapeChangeDynamicType

銅面在靜態與動態之間轉換，第二個引數 t 轉動態、nil 轉靜態；傳回新 dbid 或靜態形狀清單，失敗傳回 nil。

`axlShapeChangeDynamicType(形狀 dbid t/nil 顯示訊息旗標)`（17.2、17.4、25.1）

```skill
foreach(s axlDBGetShapes("ETCH/L2")
    unless(axlShapeChangeDynamicType(s t nil)
        println(s->bBox)))
```

### axlShapeDeferDegas

把一批帶除氣孔的形狀標成暫緩更新（t）或取消暫緩（nil），傳回有更動的形狀數。

`axlShapeDeferDegas(形狀 dbid 清單 t/nil)`（25.1）

```skill
metal = axlDBGetShapes("ETCH/L4")
printf("%d shapes put on hold\n" axlShapeDeferDegas(metal t))
```

### axlShapeDeleteVoids

刪除形狀上的挖空區：給形狀就全刪，給挖空 dbid 只刪指定的；自動產生的銅面不適用。成功傳回 t。

`axlShapeDeleteVoids(形狀 dbid) 或 axlShapeDeleteVoids(挖空 dbid 或清單)`（17.2、17.4、25.1）

```skill
sh = car(axlDBGetShapes("ETCH/SIG3"))
busy = setof(v sh->voids v->nSegs > 40)
when(busy axlShapeDeleteVoids(busy))
```

### axlShapeDynamicUpdate

更新一塊動態銅面，給 nil 則更新全部；強制旗標 t 連未過期的也重做。傳回沒更新成功的數量，出錯傳回 nil。

`axlShapeDynamicUpdate(動態形狀 dbid 或 nil 強制旗標)`（17.2、17.4、25.1）

```skill
plane = car(axlDBGetShapes("BOUNDARY/PWR"))
when(axlShapeDynamicUpdate(plane nil) == 1
    println("update failed"))
```

### axlShapeEraseDegassingHole

擦掉形狀上某一點或某個框內的進階除氣孔，成功傳回 t，否則傳回 nil。

`axlShapeEraseDegassingHole(形狀 dbid [?location 點] [?window list(左下點 右上點)])`（25.1）

```skill
sh = car(axlDBGetShapes("ETCH/L6"))
axlShapeEraseDegassingHole(sh ?window list(0.0:0.0 500.0:300.0))
```

### axlShapeExistDegasOutOfDate

查整個設計還有沒有除氣孔已過期、又沒被暫緩的形狀，有就傳回 t。

`axlShapeExistDegasOutOfDate()`（17.4、25.1）

```skill
when(axlShapeExistDegasOutOfDate()
    println("degassing needs a refresh"))
```

### axlShapeFreezeAll

把還沒凍結的動態銅面全部凍結，傳回這次改到的 dbid 清單；沒有可改的傳回 nil。

`axlShapeFreezeAll()`（25.1）

```skill
frozen = axlShapeFreezeAll()
printf("%d shapes frozen\n" length(frozen))
```

### axlShapeGetDegasOutOfDateCount

傳回除氣孔已過期的形狀數量，暫緩更新的不計入。

`axlShapeGetDegasOutOfDateCount()`（17.4、25.1）

```skill
left = axlShapeGetDegasOutOfDateCount()
when(left > 0 printf("%d shapes to refresh\n" left))
```

### axlShapeIsDegasOutOfDate

檢查單一形狀的除氣孔是否該重新產生，過期傳回 t；只適用未暫緩的形狀。

`axlShapeIsDegasOutOfDate(形狀 dbid)`（17.4、25.1）

```skill
stale = setof(s axlDBGetShapes("ETCH") axlShapeIsDegasOutOfDate(s))
println(length(stale))
```

### axlShapeIsDegasOutOfDateCheckDisabled

查除氣孔的過期檢查是不是被關掉了，關掉時傳回 t。

`axlShapeIsDegasOutOfDateCheckDisabled()`（17.4、25.1）

```skill
if(axlShapeIsDegasOutOfDateCheckDisabled()
    then println("check is off")
    else println(axlShapeGetDegasOutOfDateCount()))
```

### axlShapeIsFrozen

判斷動態銅面是否已凍結，給 ETCH 上的銅面會改看它的 BOUNDARY 形狀；靜態或未凍結傳回 nil。

`axlShapeIsFrozen(形狀 dbid)`（25.1）

```skill
foreach(s axlDBGetShapes("BOUNDARY/TOP")
    when(axlShapeIsFrozen(s) println(s->layer)))
```

### axlShapeMerge

把與主形狀重疊的其他形狀併進去，結果沿用主形狀的類型與屬性；'check 只檢查不合併，失敗傳回 nil。

`axlShapeMerge(主形狀 dbid 要併入的形狀 dbid 或清單 'check/'quiet 或選項清單)`（17.2、17.4、25.1）

```skill
tops = axlDBGetShapes("ETCH/TOP")
println(axlShapeMerge(car(tops) cdr(tops) 'check))
```

### axlShapeRaisePriority

把動態銅面的優先權提到該層最高，重疊時由別的銅面退讓；傳回新優先值，已最高為 -1，非動態為 nil。

`axlShapeRaisePriority(動態形狀 dbid)`（17.2、17.4、25.1）

```skill
tops = axlDBGetShapes("BOUNDARY/TOP")
println(axlShapeRaisePriority(cadr(tops)))
```

### axlShapeSetFrozen

凍結（t）或解凍（nil）指定的動態銅面，傳回一串 t/nil，對應每個形狀有沒有改成；靜態形狀為 nil。

`axlShapeSetFrozen(形狀 dbid 或清單 t/nil)`（25.1）

```skill
inner = axlDBGetShapes("BOUNDARY/L2")
printf("results: %L\n" axlShapeSetFrozen(inner t))
```

### axlShapeUnfreezeAll

解除所有動態銅面的凍結，傳回被解凍的 dbid 清單；原本就沒有凍結的則傳回 nil。

`axlShapeUnfreezeAll()`（25.1）

```skill
foreach(s axlShapeUnfreezeAll()
    printf("%s released\n" s->layer))
```

### axlShapeUpdateDegas

重新產生過期的除氣孔，可指定一個形狀，給 nil 則處理全部；傳回更新的形狀數。

`axlShapeUpdateDegas(形狀 dbid 或 nil)`（17.4、25.1）

```skill
when(axlShapeExistDegasOutOfDate()
    printf("%d refreshed\n" axlShapeUpdateDegas(nil)))
```
