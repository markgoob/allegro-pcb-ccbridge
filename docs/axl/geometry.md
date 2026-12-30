# axl 函式參考：幾何、單位與座標

[← 全部類別](README.md)

共 43 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axl_ol_ol

算兩條線段的交點，回傳 (線段1上的點 線段2上的點 兩點距離)；沒相交時給最近點，資料有誤為 nil。已淘汰，新程式改用 axl_ol_ol2。

`axl_ol_ol(線段1 線段2)，線段寫成 list(x1:y1 x2:y2)`（17.2、17.4、25.1）

```skill
hit = axl_ol_ol(list(0:0 200:200) list(0:150 300:150))
when(hit printf("gap %L at %L\n" caddr(hit) car(hit)))
```

### axl_ol_ol2

求兩線段的交點，傳回 (線段1上的點 線段2上的點 距離)。沒相交時給的是最近點，要看距離是不是 0；只有輸入有誤才是 nil。

`axl_ol_ol2(線段1 線段2)，線段寫成 list(x1:y1 x2:y2)`（17.2、17.4、25.1）

```skill
r = axl_ol_ol2(list(0:0 100:80) list(0:60 90:10))
when(r
  if(zerop(caddr(r))
    printf("cross at %L\n" car(r))
    printf("gap %L\n" caddr(r))))
```

### axlAirGap

量兩個幾何物件的淨距，第二個也可以給設計範圍內的座標。預設回傳 (起點 終點 距離)，量不到為 nil；'anyLayer 只回距離，重疊或相碰為 0.0（17.4 實測）；'enhanced 回傳含層別的屬性串列。

`axlAirGap(第一物件 第二物件|座標 [層|nil] [模式])，模式為 nil、t、'anyLayer、'enhanced、'overlap（25.1 起）`（17.2、17.4、25.1）

```skill
sel = axlGetSelSet()
gap = axlAirGap(car(sel) cadr(sel) nil 'enhanced)
when(gap printf("gap %L on %L\n" gap->airGap gap->layer1))
```

### axlDegToRad

把角度換成弧度，回傳浮點數，適合搭配 sin、cos 使用。

`axlDegToRad(角度)`（17.2、17.4、25.1）

```skill
rad = axlDegToRad(30)
printf("sin = %.4f\n" sin(rad))
```

### axlDistance

計算兩個座標點之間的直線距離，回傳浮點數。

`axlDistance(起點 終點)`（17.2、17.4、25.1）

```skill
axlDistance(0:0 30:40)  ; 50.0
```

### axlExtentDB

取得板子或零件符號的外框範圍，回傳 bBox。預設 'windowfit 依板框或 keepin 計算，'obstacle 抓到的範圍通常略大。

`axlExtentDB(['windowfit/'obstacle])`（17.2、17.4、25.1）

```skill
bb = axlExtentDB()
wide = xCoord(cadr(bb)) - xCoord(car(bb))
printf("width = %g\n" wide)
```

### axlExtentLayout

舊版的板子範圍查詢，回傳 bBox 或 nil。已淘汰，只為相容舊程式而保留，新程式請用 axlExtentDB。

`axlExtentLayout()`（17.2、17.4、25.1）

```skill
bb = axlExtentLayout()
printf("old %L / new %L\n" bb axlExtentDB())
```

### axlExtentSymbol

舊版的零件符號範圍查詢，回傳 bBox。已淘汰，新程式請用 axlExtentDB。

`axlExtentSymbol()`（17.2、17.4、25.1）

```skill
symBox = axlExtentSymbol()
when(symBox println(cadr(symBox)))
```

### axlGeo2Str

把座標或尺寸轉成字串，進位方式與 Allegro 畫面一致，寫報表時不會差一位。給點會得到「x y」，參數不對傳回 nil。

`axlGeo2Str(數值或點)`（17.2、17.4、25.1）

```skill
foreach(p sym->pins
    printf("%s at %s\n" p->number axlGeo2Str(p->xy)))
```

### axlGeoAngleBetweenLines

求第一條線要轉多少弧度才會對齊第二條，取銳角。正值代表順時針，和一般數學慣例相反；得到 0 只表示平行，看不出兩線是否共線。

`axlGeoAngleBetweenLines(線1 線2)，每條線是兩個點的清單`（17.2、17.4、25.1）

```skill
rad = axlGeoAngleBetweenLines(list(0:0 500:0) list(0:0 300:120))
printf("angle %.2f deg\n" rad * 180.0 / 3.14159265)
```

### axlGeoArcCenterAngle

已知弧的兩端與張角（度），反推圓心座標。第四個參數給 t 走順時針，預設逆時針；算不出來傳回 nil。

`axlGeoArcCenterAngle(起點 終點 夾角 [順時針])`（17.2、17.4、25.1）

```skill
ctr = axlGeoArcCenterAngle(0:0 120:120 90.0)
when(ctr printf("arc center = %L\n" ctr))
```

### axlGeoArcCenterRadius

已知弧的兩端與半徑，求圓心座標。方向與大小弧旗標決定取哪一個解，預設逆時針；無解傳回 nil。

`axlGeoArcCenterRadius(起點 終點 半徑 [順時針] [取大弧])`（17.2、17.4、25.1）

```skill
pair = list(axlGeoArcCenterRadius(0:0 60:0 50.0)
            axlGeoArcCenterRadius(0:0 60:0 50.0 t))
```

### axlGeoArcMidpoint

求圓弧中點的座標。順逆時針旗標決定走哪一側的弧，給反了會得到另一側的中點。

`axlGeoArcMidpoint(起點 終點 圓心 半徑 是否順時針)`（17.2、17.4、25.1）

```skill
; 逆時針的四分之一圓弧，中點在 45 度方向
mid = axlGeoArcMidpoint(80:0 0:80 0:0 80.0 nil)
printf("mid = %L\n" mid)
```

### axlGeoCircleCircleInt

由圓心與半徑求兩圓的交點，不需要 dbid。傳回交點清單，沒有交點時為 nil。

`axlGeoCircleCircleInt(圓心1 半徑1 圓心2 半徑2)`（17.2、17.4、25.1）

```skill
foreach(p axlGeoCircleCircleInt(0:0 50.0 60:0 35.0)
  printf("circles meet at %L\n" p))
```

### axlGeoCircleLineInt

求直線與圓弧 dbid 所在圓的交點，回傳交點清單，沒有交點為 nil。手上只有圓心和半徑時改用 axlGeoCircleLineInt2。

`axlGeoCircleLineInt(線上一點 線上另一點 圓弧 dbid)`（17.2、17.4、25.1）

```skill
arc = car(setof(s axlGetSelSet() s->objType == "arc"))
when(arc
  foreach(p axlGeoCircleLineInt(0:250 1000:250 arc)
    printf("cross at %L\n" p)))
```

### axlGeoCircleLineInt2

求直線與圓的交點，傳回交點清單，沒有則為 nil。圓用圓心加半徑描述；手上是弧的 dbid 時改用 axlGeoCircleLineInt。

`axlGeoCircleLineInt2(線上一點 線上另一點 圓心 半徑)`（17.2、17.4、25.1）

```skill
hits = axlGeoCircleLineInt2(-100:10 100:10 0:0 40.0)
if(hits
  printf("%d hit(s): %L\n" length(hits) hits)
  printf("line misses the circle\n"))
```

### axlGeoClosestPointOnArc

在圓弧上找離指定點最近的位置，回傳該點座標；參數不對時為 nil。

`axlGeoClosestPointOnArc(點 圓弧 dbid)`（17.2、17.4、25.1）

```skill
arc = car(setof(s axlGetSelSet() s->objType == "arc"))
ref = 500:320
near = when(arc axlGeoClosestPointOnArc(ref arc))
when(near printf("distance %L\n" axlDistance(ref near)))
```

### axlGeoEqual

比較兩個浮點數，差距在設計精度以內就算相等並傳回 t。字串轉來的數字要和資料庫數值比對時，用它取代 ==。

`axlGeoEqual(數值一 數值二)`（17.2、17.4、25.1）

```skill
when(axlGeoEqual(atof("5.08") seg->width)
    printf("segment already has the target width\n"))
```

### axlGeoFindAngle

算從原點指向端點的向量角度，單位是弧度，點不合法時為 nil。引數順序是端點在前、原點在後，別寫反。

`axlGeoFindAngle(端點 原點)`（17.2、17.4、25.1）

```skill
a = axlGeoFindAngle(250:400 100:150)
when(a printf("heading %.1f deg\n" a * 180.0 / 3.14159265))
```

### axlGeoGetBBox

算出能包住一組點的最小矩形，回傳 bBox；清單是空的則為 nil。所有點要放在同一個 list 裡傳入。

`axlGeoGetBBox(點清單)`（17.2、17.4、25.1）

```skill
box = axlGeoGetBBox(list(120:40 35:210 300:95))
printf("lower left %L, upper right %L\n" car(box) cadr(box))
```

### axlGeoIsBoxOverlap

判斷兩個外框（bBox）是否重疊，傳回 t 或 nil。第三個引數給 "x" 只比水平範圍，"y" 只比垂直範圍，省略時要真的疊到才算。

`axlGeoIsBoxOverlap(bBox1 bBox2 ["x"/"y"/nil])`（17.2、17.4、25.1）

```skill
sel = axlGetSelSet()
a = car(sel)
b = cadr(sel)
when(axlGeoIsBoxOverlap(a->bBox b->bBox "x")
  printf("the two items share an X range\n"))
```

### axlGeoIsShorterArcClockwise

判斷從起點繞到終點時，順時針走是不是比較短，是則回傳 t，否則 nil。兩邊一樣長（剛好半圓）也回傳 t，不代表順時針真的較短。

`axlGeoIsShorterArcClockwise(起點 終點 圓心)`（17.2、17.4、25.1）

```skill
cw = axlGeoIsShorterArcClockwise(0:50 50:0 0:0)
mid = axlGeoArcMidpoint(0:50 50:0 0:0 50.0 cw)
printf("clockwise %L, middle %L\n" cw mid)
```

### axlGeoLineMidpoint

算兩點連線的中點座標，引數不合法時為 nil。收的是兩個點，不是線段的 dbid。

`axlGeoLineMidpoint(點1 點2)`（17.2、17.4、25.1）

```skill
cline = car(axlGetSelSet())
foreach(seg cline->segments
  mid = axlGeoLineMidpoint(car(seg->startEnd) cadr(seg->startEnd))
  printf("mid %L\n" mid))
```

### axlGeoMirrorLayer

查某一層在指定鏡像方式下會換到哪一層，傳回「類別/子類別」字串。層不存在或參數有誤時為 nil。

`axlGeoMirrorLayer(層 t|nil|'GEOMETRY|'LAYERS)`（17.4、25.1；17.4 S024 的 PCB Editor 查無）

```skill
target = axlGeoMirrorLayer("PACKAGE GEOMETRY/SILKSCREEN_TOP" sym->isMirrored)
printf("draw the label on %L\n" target)
```

### axlGeoPickShorterArc

起點、圓心與方向相同時，從兩個候選終點挑出弧長較短的那個，回傳該點座標。引數有誤為 nil。

`axlGeoPickShorterArc(起點 候選終點1 候選終點2 圓心 半徑 是否順時針)`（17.2、17.4、25.1）

```skill
; 逆時針方向，0:60 比 -60:0 先到
endPt = axlGeoPickShorterArc(60:0 0:60 list(-60 0) 0:0 60.0 nil)
printf("use end point %L\n" endPt)
```

### axlGeoPointInShape

判斷點是否落在形狀或多邊形內，在內傳回 t；多邊形無效時回 (nil) 而不是 nil，要用 eq 和 t 比（實測）。預設把挖空區當成外部，第三個參數給 nil 則忽略挖空。

`axlGeoPointInShape(點 形狀 dbid 或多邊形 [計入挖空])`（17.2、17.4、25.1）

```skill
hits = setof(v viaList eq(axlGeoPointInShape(v->xy gndShape) t))
printf("%d vias land on copper\n" length(hits))
```

### axlGeoPointsEqual

比較兩個座標點，在設計精度內視為同一點就傳回 t。適合檢查走線端點有沒有接上。

`axlGeoPointsEqual(點一 點二)`（17.2、17.4、25.1）

```skill
unless(axlGeoPointsEqual(cadr(segA->startEnd) car(segB->startEnd))
    printf("gap between the two segments\n"))
```

### axlGeoPointShapeInfo

查點與形狀的關係，傳回（狀態 dbid）：狀態為 outside、inside 或 on，dbid 指出相關的挖空或形狀。網狀銅視為實心。

`axlGeoPointShapeInfo(點 形狀 dbid)`（17.2、17.4、25.1）

```skill
info = axlGeoPointShapeInfo(via->xy plane)
when(info printf("state %L, related object %L\n" car(info) cadr(info)))
```

### axlGeoRotatePt

把點繞原點旋轉，角度為度、正值逆時針，原點給 nil 就用 (0 0)；可再加鏡像。傳回新座標，超出圖面範圍為 nil。

`axlGeoRotatePt(角度 點 原點或 nil [t|nil|'GEOMETRY|'LAYERS])，角度要寫成浮點數，例如 90.0`（17.2、17.4、25.1）

```skill
corners = list(0:0 40:0 40:25)
turned = mapcar(lambda((c) axlGeoRotatePt(30.0 c nil)) corners)
```

### axlGeoUnrotatePt

axlGeoRotatePt 的反運算，把旋轉、鏡像後的點還原成轉換前的座標。失敗或超出圖面範圍傳回 nil。

`axlGeoUnrotatePt(角度 點 原點或 nil [t|nil|'GEOMETRY|'LAYERS])`（25.1）

```skill
placed = axlGeoRotatePt(270.0 15:40 0:0 t)
source = axlGeoUnrotatePt(270.0 placed 0:0 t)
```

### axlLineSlope

由兩個端點算出斜率，回傳浮點數。垂直線沒有斜率，回傳 nil。

`axlLineSlope((端點1 端點2))`（17.2、17.4、25.1）

```skill
axlLineSlope(list(0.0:0.0 200.0:50.0))  ; 0.25
```

### axlLineXLine

已淘汰，留著只為相容舊程式。求兩線段交點請改用 axl_ol_ol2。

`axlLineXLine(...)`（17.2、17.4、25.1）

```skill
axl_ol_ol2(list(0:0 100:100) list(0:100 100:0))  ; replacement
```

### axlMathDotProduct

算 (B1-A1) 與 (B2-A2) 兩個向量的內積，回傳浮點數。結果為 0 表示兩者垂直。

`axlMathDotProduct(點A1 點A2 點B1 點B2)`（17.2、17.4、25.1）

```skill
dot = axlMathDotProduct(0:0 0:0 30:0 0:25)
when(dot == 0.0 println("perpendicular"))
```

### axlMathSolveQuadratic

解 ax^2+bx+c=0 的實數根，回傳根的清單。重根只列一個，不能假設一定有兩個；只有複數根時為 nil。

`axlMathSolveQuadratic(a b c)`（17.2、17.4、25.1）

```skill
roots = axlMathSolveQuadratic(2 7 3)
if(roots
  printf("%d real root(s): %L\n" length(roots) roots)
  printf("no real root\n"))
```

### axlMidPointArc

求弧線的中點座標，最後一個參數 t 是順時針、nil 是逆時針。參數有誤回傳 nil。

`axlMidPointArc((端點1 端點2) 圓心 半徑 是否順時針)`（17.2、17.4、25.1）

```skill
mid = axlMidPointArc(list(100:50 150:100) 100:100 50 nil)
printf("%L\n" mid)
```

### axlMidPointLine

求兩端點的中點座標，參數有誤回傳 nil。算出的值可能比設計精度更細。

`axlMidPointLine((端點1 端點2))`（17.2、17.4、25.1）

```skill
mid = axlMidPointLine(list(100:100 400:250))
printf("%L\n" mid)
```

### axlMKS2UU

把帶單位的字串換算成設計單位的數字，四捨五入到設計精度。格式不對或超出範圍為 nil。

`axlMKS2UU(帶單位的字串)`（17.2、17.4、25.1）

```skill
w = axlMKS2UU("0.15 MILLIMETERS")
printf("width %L\n" w)
```

### axlMKSAlias

到單位定義檔 units.dat 查別名對應的單位名稱，只查表、不換算。查不到回傳 nil。

`axlMKSAlias(別名)`（17.2、17.4、25.1）

```skill
foreach(k '("RESISTANCE" "CAPACITANCE")
  printf("%s: %L\n" k axlMKSAlias(k)))
```

### axlMKSConvert

單位換算，失敗為 nil。省略輸出單位就換成設計單位，單位填 nil 代表 MKS 標準單位；第三種是先登記輸入單位。

`axlMKSConvert(數值 輸入單位 [輸出單位]) 或 axlMKSConvert(帶單位的字串 [輸出單位]) 或 axlMKSConvert(nil 輸入單位) 或 axlMKSConvert(數值)`（17.2、17.4、25.1）

```skill
axlMKSConvert(1.6 "MILLIMETERS" "MILS")
axlMKSConvert(250 "design" "MILLIMETERS")
```

### axlMKSStr2UU

把長度字串換成設計單位，回傳附單位的字串。原字串沒寫單位就當作設計單位，無法換算為 nil。

`axlMKSStr2UU(字串)`（17.2、17.4、25.1）

```skill
txt = axlMKSStr2UU("0.8 MILLIMETERS")
println(txt)
```

### axlMUniVector

回傳起點指向方向點的單位向量；給了長度就改回傳沿該方向走這段距離的座標。非座標為 nil。

`axlMUniVector(起點 方向點 [長度])`（17.2、17.4、25.1）

```skill
axlMUniVector(100:100 100:500 25.0)  ; 25 units up from the start
```

### axlRadToDeg

弧度換算成度，回傳浮點數；常用來處理 atan 之類三角函數的結果。

`axlRadToDeg(弧度)`（17.2、17.4、25.1）

```skill
ang = axlRadToDeg(atan(0.5))
printf("%.2f deg\n" ang)
```

### axlTransformObject

搬移、鏡像或旋轉物件，角度為正是逆時針；給清單而沒給 ?origin 時，繞整組的中心轉。?allOrNone 給 t 時，一個失敗就全部不做。回傳處理過的物件清單，失敗為 nil。

`axlTransformObject(物件或物件清單 [?move 位移] [?mirror t/nil/'GEOMETRY/'LAYERS] [?angle 角度] [?origin 旋轉中心] [?allOrNone t/nil])，至少給一個選項`（17.2、17.4、25.1）

```skill
axlTransformObject(axlGetSelSet() ?move list(0.0 -25.4) ?allOrNone t)
```
