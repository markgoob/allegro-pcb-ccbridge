# axl 函式參考：選取、尋找與高亮

[← 全部類別](README.md)

共 51 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlAddSelectAll

把目前看得見、又符合 Find Filter 的物件全部加進選取集，隱藏層上的選不到（25.1 實測）。有加到東西回傳 t，否則 nil。

`axlAddSelectAll()`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("noall" "text") ?onButtons '("noall" "text"))
when(axlAddSelectAll() printf("%d text items\n" length(axlGetSelSet())))
```

### axlAddSelectBox

把看得見、與矩形框相交且符合 Find Filter 的物件累加到選取集；框的角點不足兩個時，會請使用者補點。有選到回傳 t。

`axlAddSelectBox([角點清單] [是否放寬 t/nil])，第二個引數預設 t`（17.2、17.4、25.1）

```skill
axlAddSelectBox(list(500:500 1800:1200))
foreach(obj axlGetSelSet() println(obj->objType))
```

### axlAddSelectName

依名稱把物件累加到選取集，\* 與 ? 一律當萬用字元，物件種類要先在 Find Filter 啟用。有加到回傳 t。

`axlAddSelectName("名稱類型" 名稱或名稱清單)，類型為 "NET" "COMPONENT" "SYMBOL" "FUNCTION" "DEVTYPE" "SYMTYPE" "REFDES" "DEVSYM" "GROUP" "PROPERTY"`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("noall" "symbols") ?onButtons '("all"))
axlAddSelectName("REFDES" '("C1*" "L2"))
```

### axlAddSelectObject

直接用 dbid 把物件加進選取集，原有選取保留；物件種類要在 Find Filter 啟用。有加到回傳 t。

`axlAddSelectObject(dbid 或 dbid 清單)`（17.2、17.4、25.1）

```skill
part = car(axlSelectByName("REFDES" "U14"))
axlSetFindFilter(?enabled '("noall" "symbols") ?onButtons '("symbols"))
when(part axlAddSelectObject(part))
```

### axlAddSelectPoint

在座標附近找一個符合 Find Filter 的物件加進選取集，搜尋範圍隨畫面縮放改變；沒給座標就請使用者點。有選到回傳 t。

`axlAddSelectPoint([座標])`（17.2、17.4、25.1）

```skill
when(axlAddSelectPoint(2350:1475)
  println(car(axlGetSelSet())->objType))
```

### axlClearDynamics

清空跟著游標的預覽圖形，準備新的橡皮筋或移動圖形前先呼叫一次。一律回傳 t。

`axlClearDynamics()`（17.2、17.4、25.1）

```skill
axlClearDynamics()
axlAddSimpleRbandDynamics(0:0 "directline" ?var_point 50:50)
target = axlEnterPoint()
```

### axlClearObjectCustomColor

取消物件的自訂顏色。至少清掉一個物件的顏色就回傳 t，否則 nil。

`axlClearObjectCustomColor(dbid 清單)`（17.2、17.4、25.1）

```skill
buses = axlSelectByName("NET" '("I2C_SDA" "I2C_SCL"))
axlClearObjectCustomColor(buses)
```

### axlClearSelSet

清空選取集，開始新的選取前先呼叫可避免混到舊物件。原本有內容回傳 t，本來就空的回傳 nil。

`axlClearSelSet()`（17.2、17.4、25.1）

```skill
when(axlClearSelSet()
  printf("previous selection dropped\n"))
```

### axlColorGet

讀色盤。給色號得到 (紅 綠 藍)，各為 0 到 255；'count、'pattern 是顏色數與圖樣數，'all 是背景以外的整組。

`axlColorGet(色號/'background) 或 axlColorGet('count) 或 axlColorGet('all) 或 axlColorGet('pattern)`（17.2、17.4、25.1）

```skill
for(i 1 axlColorGet('count)
  when(axlColorGet(i) == '(0 0 0) printf("color %d is black\n" i))
)
```

### axlColorLoad

從 .col 檔載入色盤，nil 代表預設的 lallegro.col。成功回傳 t，接著呼叫 axlVisibleUpdate 才會重畫。

`axlColorLoad(色盤檔名/nil)`（17.2、17.4、25.1）

```skill
if(axlColorLoad("team_dark.col")
  then axlVisibleUpdate(nil)
  else printf("color file not found\n"))
```

### axlColorOnGet

已廢止。現在的 Allegro 不能單獨關掉某個顏色，所以不管傳什麼都回傳 t。

`axlColorOnGet(任意值)`（17.2、17.4、25.1）

```skill
axlColorOnGet(12)  ; always t, nothing is checked
```

### axlColorOnSet

已廢止，參數不起作用，固定回傳 t。想藏東西請改成關閉圖層的顯示。

`axlColorOnSet(任意值 任意值)`（17.2、17.4、25.1）

```skill
axlColorOnSet(12 nil)  ; no effect
axlVisibleLayer("REF DES/ASSEMBLY_TOP" nil)
axlVisibleUpdate(nil)
```

### axlColorPriorityGet

已廢止，固定回傳 nil。要查圖層的繪製優先序，請改用 axlLayerPriorityGet。

`axlColorPriorityGet(任意值 [整數])`（17.2、17.4、25.1）

```skill
axlColorPriorityGet(12)  ; always nil
prio = axlLayerPriorityGet("MANUFACTURING/PHOTOPLOT_OUTLINE")
```

### axlColorPrioritySet

已廢止，呼叫後只會回傳 t，不會改任何東西。調整繪製順序請改用 axlLayerPrioritySet。

`axlColorPrioritySet(任意值 [整數])`（17.2、17.4、25.1）

```skill
axlColorPrioritySet(12)  ; no effect
axlLayerPrioritySet("MANUFACTURING/PHOTOPLOT_OUTLINE" 1)
```

### axlColorSave

把目前設計的色盤存檔，沒寫副檔名會補 .col，給 nil 則存成使用者 pcbenv 下的 lallegro.col。成功回傳 t。

`axlColorSave(檔名/nil)`（17.2、17.4、25.1）

```skill
unless(axlColorSave("before_review")
  printf("cannot write color file\n")
)
```

### axlColorSet

改色盤的 RGB 值，'all 會從 1 號色起依序寫入。成功回傳 t，畫面要等 axlVisibleUpdate 才更新。

`axlColorSet(色號/'background (紅 綠 藍)) 或 axlColorSet('all ((紅 綠 藍) ...))`（17.2、17.4、25.1）

```skill
oldBg = axlColorGet('background)
axlColorSet('background '(25 25 35))
axlVisibleUpdate(t)
```

### axlColorShadowGet

讀 shadow 模式的各項設定。'percent 得到 0 到 100 的亮度，其他選項得到 t 或 nil。

`axlColorShadowGet('mode/'activeLayer/'highlight/'percent/'custom)`（17.2、17.4、25.1）

```skill
when(axlColorShadowGet('mode)
  printf("shadow brightness: %L\n" axlColorShadowGet('percent))
)
```

### axlColorShadowSet

調整 shadow 模式的開關與亮度，百分比越低越暗。設完要 axlVisibleUpdate；環境變數 display_noshadow 會讓它失效。

`axlColorShadowSet('mode/'activeLayer/'highlighted t/nil) 或 axlColorShadowSet('percent 亮度)`（17.2、17.4、25.1）

```skill
when(axlColorShadowGet('percent) < 50
  axlColorShadowSet('percent 65)
  axlVisibleUpdate(nil))
```

### axlCustomColorObject

替網路、symbol、pin 或外部 DRC 指定自訂顏色，色號為 nil 時用永久 highlight 色。至少一個物件有效就回傳 t。

`axlCustomColorObject(物件 dbid/清單 [色號/nil])`（17.2、17.4、25.1）

```skill
rails = axlSelectByName("NET" "VDD*" t)
axlDBDisplayControl('customColorEnabled t)
axlCustomColorObject(rails 11)
```

### axlDehighlightObject

取消高亮；'all 為整個設計，'nets 為所有網路。第二引數 t 對應永久色，預設為暫時色。有作用就回傳 t。

`axlDehighlightObject(dbid 清單或 'all 或 'nets [永久 t/nil])`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "SPI_CLK")
axlHighlightObject(list(net) t)
axlDehighlightObject(list(net) t)
```

### axlFindPath

找出同一網路上兩個物件之間的走線，依序回傳 dbid 清單；沒完全接通回傳 nil。第三個引數給 t 會多附一條替代路徑。

`axlFindPath(起點 dbid 終點 dbid [t/nil])`（17.2、17.4、25.1）

```skill
pins = axlPinsOfNet("SPI_CLK" 'pin)
route = axlFindPath(car(pins) cadr(pins))
printf("%d objects on the way\n" length(route))
```

### axlGetFindFilter

讀出 Find Filter 設定，傳回關鍵字清單。預設列出可用的物件類型，給 t 則列出已勾選的；清單是空的就傳回 nil。

`axlGetFindFilter([查勾選項目])`（17.2、17.4、25.1）

```skill
savedTypes = axlGetFindFilter()
savedOn = axlGetFindFilter(t)
```

### axlGetSelSet

傳回目前選取集裡的物件 dbid 清單，什麼都沒選到就是 nil。通常接在選取函式後面取結果。

`axlGetSelSet()`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("noall" "clines") ?onButtons '("clines"))
axlSingleSelectPoint(850:420)
picked = car(axlGetSelSet())
```

### axlGetSelSetCount

傳回選取集目前有幾個物件，可能是 0；選取集還沒初始化時為 nil。

`axlGetSelSetCount()`（17.2、17.4、25.1）

```skill
n = axlGetSelSetCount()
printf("%L object(s) selected\n" n)
```

### axlHighlightObject

把清單裡的物件標亮，預設是暫時標示，第二個參數給 t 改為永久標示，但支援的物件較少。沒有物件改變，或只給單一 dbid 而不是清單時傳回 nil（25.1 實測）。

`axlHighlightObject(dbid 清單 [永久 t/nil])`（17.2、17.4、25.1）

```skill
nets = axlSelectByName("NET" "DDR_DQ*" t)
when(nets axlHighlightObject(nets t))
```

### axlIsHighlighted

查物件是否被永久標亮，有就傳回顏色編號，否則 nil；暫時標亮查不到，用 axlCustomColorObject 上色的也會傳回編號（17.4 實測）。適用符號、網路、接腳與 DRC。

`axlIsHighlighted(物件 dbid)`（17.2、17.4、25.1）

```skill
marked = setof(s axlDBGetDesign()->symbols axlIsHighlighted(s))
printf("%L\n" mapcar(lambda((s) s->refdes) marked))
```

### axlOK2Void

查這一層的 shape 能不能挖 void，可以回傳 t，不行則為 nil。只給類別名也行。

`axlOK2Void(層) 或 axlOK2Void(類別)`（17.2、17.4、25.1）

```skill
foreach(n '("ETCH/TOP" "ROUTE KEEPOUT/ALL")
  printf("%s %L\n" n axlOK2Void(n)))
```

### axlSelect

讓使用者用點選、框選或群組方式挑物件，要先設好 find filter；結果用 axlGetSelSet 取。有選到回傳 t，否則 nil。

`axlSelect([?firstEventCallback '函式] [?groupMode t|nil] [?prompt 提示文字])`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "VIAS") ?onButtons '("VIAS"))
when(axlSelect(?prompt "Pick vias to count")
  printf("%d vias\n" length(axlGetSelSet())))
```

### axlSelectByName

依類型和名稱找物件，免設 find filter，回傳 dbid 清單或 nil，並清掉目前選取集；第三個引數給 t 可用 \* 和 ?。用 REFDES 給名稱清單時，遇到未擺放的元件就停，後面的全漏掉（17.4 實測）。

`axlSelectByName("NET"|"PIN"|"REFDES"|"COMPREFDES"|"SYMTYPE"|"XNET"|"REGION" 等類型 名稱|名稱清單 [是否用萬用字元])`（17.2、17.4、25.1）

```skill
caps = axlSelectByName("REFDES" "C1?" t)
foreach(c caps printf("%s at %L\n" c->refdes c->xy))
```

### axlSelectByProperty

找出帶有某屬性的物件，可再限定屬性值；屬性名要大寫，用萬用字元時值會分大小寫。回傳 dbid 清單或 nil。

`axlSelectByProperty("net"|"component"|"symbol"|"symdef"|"compdef"|"drc"|"group" 屬性名 [屬性值] [是否用萬用字元])`（17.2、17.4、25.1）

```skill
rails = axlSelectByProperty("net" "VOLTAGE")
foreach(n rails printf("%s\n" n->name))
```

### axlSetFindFilter

決定 Find 面板列出哪些物件類型、哪些預設勾選；關鍵字前加 NO 代表關閉，設定會累加。有改動傳回 t。

`axlSetFindFilter([?enabled "NOALL"/"NETS"/"PINS"/"VIAS"/"CLINES"/"SHAPES"/"SYMBOLS" 等關鍵字清單] [?onButtons 關鍵字清單])`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "SHAPES" "NOBOUNDARY_SHAPES" "INVISIBLE")
    ?onButtons '("NOALL" "SHAPES"))
```

### axlSingleSelectBox

清空選取後，選進外框與這個框相交、又符合 Find 設定的物件（17.4 實測）；框沒給齊就請使用者點選。有選到傳回 t。

`axlSingleSelectBox([list(角點 1 [角點 2])] [是否放寬 t/nil])，第二個引數預設 t，給 nil 為精確框選`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "VIAS") ?onButtons '("VIAS"))
when(axlSingleSelectBox(list(0:0 1000:800))
    println(length(axlGetSelSet())))
```

### axlSingleSelectName

清空選取後依名稱選物件，該類型要先在 Find 設定開啟；第三引數給 t 才認 \* 與 ?。有選到傳回 t。

`axlSingleSelectName("NET"/"COMPONENT"/"SYMBOL"/"FUNCTION"/"DEVTYPE"/"SYMTYPE"/"REFDES"/"DEVSYM"/"GROUP"/"PROPERTY" 名稱或清單 [萬用字元旗標])`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "NETS") ?onButtons '("NETS"))
axlSingleSelectName("NET" "DDR_DQ*" t)
println(axlGetSelSet()~>name)
```

### axlSingleSelectObject

清空選取後，把指定 dbid 對應的整個物件放進選取集；有加入任何物件就傳回 t。

`axlSingleSelectObject(dbid 或清單)`（17.2、17.4、25.1）

```skill
conn = axlDBFindByName('refdes "J5")
axlSetFindFilter(?enabled '("NOALL" "SYMBOLS") ?onButtons '("SYMBOLS"))
axlSingleSelectObject(conn->symbol)
```

### axlSingleSelectPoint

清空選取後，選進該點附近一個符合 Find 設定的物件，有選到傳回 t；沒給點就請使用者點。抓取框會隨畫面縮放變動，第二個參數給 nil 可停用。

`axlSingleSelectPoint([點] [是否使用抓取框 t/nil])`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "CLINES") ?onButtons '("CLINES"))
when(axlSingleSelectPoint(250.0:410.0)
    println(car(axlGetSelSet())->layer))
```

### axlSubSelectAll

把選取集裡符合目前 Find 設定的物件全部剔除，適合先多選再扣掉某一類；有剔除才傳回 t。

`axlSubSelectAll()`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "TEXT") ?onButtons '("TEXT"))
axlSubSelectAll()
printf("%d objects left\n" length(axlGetSelSet()))
```

### axlSubSelectBox

從選取集移除碰到框且符合 Find 設定的物件，框沒給齊就請使用者補點；有移除傳回 t。

`axlSubSelectBox([list(角點 1 [角點 2])])`（17.2、17.4、25.1）

```skill
axlAddSelectAll()
axlSubSelectBox(list(100.0:100.0 180.0:160.0))
```

### axlSubSelectName

依名稱從選取集移除物件，名稱裡的 \* 與 ? 一律當萬用字元；有移除傳回 t。

`axlSubSelectName("NET"/"COMPONENT"/"SYMBOL"/"FUNCTION"/"DEVTYPE"/"SYMTYPE"/"REFDES"/"DEVSYM"/"GROUP"/"PROPERTY" 名稱或清單)`（17.2、17.4、25.1）

```skill
axlAddSelectName("NET" "USB_*")
axlSubSelectName("NET" "USB_ID")
```

### axlSubSelectObject

把指定 dbid 對應的整個物件移出選取集，有移除任何一個就傳回 t，否則傳回 nil。

`axlSubSelectObject(dbid 或清單)`（17.2、17.4、25.1）

```skill
first = car(axlGetSelSet())
when(first axlSubSelectObject(first))
```

### axlSubSelectPoint

移除選取集中靠近該點、符合 Find 設定的一個物件，不給點就由使用者點選；有移除傳回 t。

`axlSubSelectPoint([點])`（17.2、17.4、25.1）

```skill
unless(axlSubSelectPoint(75.0:220.0)
    println("nothing selected there"))
```

### axlWindowBoxGet

取得畫面目前顯示的範圍，回傳以設計單位表示的方框（兩個角點）。

`axlWindowBoxGet()`（17.2、17.4、25.1）

```skill
view = axlWindowBoxGet()
printf("Visible area: %L to %L\n" car(view) cadr(view))
```

### axlWindowBoxSet

把畫面縮放到指定方框，省略參數則請使用者框選。回傳配合視窗長寬比調整後的實際範圍。

`axlWindowBoxSet([範圍])`（17.2、17.4、25.1）

```skill
saved = axlWindowBoxGet()
axlWindowBoxSet(list(1000:1000 2500:2000))
axlWindowBoxSet(saved)
```

### axlWindowFit

縮放到剛好看見整個設計：電路板以板框為準，符號編輯器以可見物件為準。回傳縮放後的範圍。

`axlWindowFit()`（17.2、17.4、25.1）

```skill
whole = axlWindowFit()
printf("View is now %L\n" whole)
```

### axlZoomBbox

取得某個畫布的顯示範圍，0 為主畫布、1 為第二畫布、nil 為作用中的畫布。回傳以設計單位表示的兩個角點。

`axlZoomBbox(畫布編號/nil)`（17.2、17.4、25.1）

```skill
area = axlZoomBbox(0)
printf("Main canvas shows %L\n" area)
```

### axlZoomCenter

把畫面中心移到指定座標，太靠近設計邊界時會自動修正位置。成功回傳 t，失敗為 nil。

`axlZoomCenter(畫布編號/nil 座標)`（17.2、17.4、25.1）

```skill
pin = car(axlGetSelSet())
when(pin axlZoomCenter(nil pin->xy))
```

### axlZoomControl

管理第二個繪圖畫布的建立、移除、對調與查詢，需啟用 OpenGL，目前只能多開一個。回傳值依選項而定。

`axlZoomControl('create/'supported/'list/'active/'swap) 或 axlZoomControl('remove 畫布編號)`（17.2、17.4、25.1）

```skill
when(axlZoomControl('supported)
  printf("Open canvases: %L\n" axlZoomControl('list)))
```

### axlZoomFit

把畫布縮放到容納整個設計，電路板看板框與 keepin；給 'visible 則改以可見物件為準。成功回傳 t，失敗為 nil。

`axlZoomFit(畫布編號/nil ['visible])`（17.2、17.4、25.1）

```skill
axlVisibleLayer("ROUTE KEEPIN" nil)
axlZoomFit(nil 'visible)
```

### axlZoomInOut

級數為正放大、為負縮小，每一級差 2 倍，沒給座標就以畫面中央為準。成功回傳 t，失敗為 nil。

`axlZoomInOut(畫布編號/nil 縮放級數 [中心座標])`（17.2、17.4、25.1）

```skill
axlZoomInOut(nil 2 1500:800)
axlZoomInOut(nil -2)
```

### axlZoomPoints

把畫面縮放到兩個對角點圍出的區域，不會變形。成功回傳 t，失敗為 nil。

`axlZoomPoints(畫布編號/nil 左上角 右下角)`（17.2、17.4、25.1）

```skill
axlZoomPoints(nil 250:1800 1400:600)
```

### axlZoomToDbid

把畫面帶到指定物件，使其約占畫面兩成，超過約 20 個就不縮放。第二個參數給 t 可無視 NO_ZOOM_TO_OBJECT。有動作回傳 t。

`axlZoomToDbid(物件或物件清單 是否強制 [畫布編號])`（17.2、17.4、25.1）

```skill
hits = axlGetSelSet()
when(hits axlZoomToDbid(hits nil))
```

### axlZoomWorld

把畫布縮放到整張圖面的範圍，nil 為作用中的畫布。成功回傳 t，失敗為 nil。

`axlZoomWorld(畫布編號/nil)`（17.2、17.4、25.1）

```skill
unless(axlZoomWorld(0) axlMsgPut("Zoom failed"))
```
