# axl 函式參考：其他

[← 全部類別](README.md)

共 155 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axl3DXGetDesignOption

讀取存在設計裡的 3DX 畫布選項目前值，例如哪幾類孔要當成封孔電鍍，值為 t 或 nil。要改用 axl3DXSetDesignOption。

`axl3DXGetDesignOption('選項名稱)`（25.1）

```skill
foreach(opt '(plateClosedAllVias plateClosedBBVias plateClosedDualDrills)
  printf("%L = %L\n" opt axl3DXGetDesignOption(opt)))
```

### axl3DXSetDesignOption

決定 3DX 畫布建模時哪些 via 當成封口填實（plate closed），設定跟著設計檔走，成功傳回 t，否則 nil。一旦打開 'plateClosedAllVias，盲埋孔與微孔那兩項怎麼設都沒差。

`axl3DXSetDesignOption('選項名 t/nil)，選項名有 'plateClosedAllVias、'plateClosedBBVias、'plateClosedMicroVias，以及 'plateClosedLaserDrills、'plateClosedPlasmaDrills、'plateClosedPunchDrills、'plateClosedEtchDrills、'plateClosedPhotoDrills、'plateClosedConductiveInkDrills、'plateClosedDualDrills、'plateClosedOtherDrills`（25.1）

```skill
foreach(opt '(plateClosedLaserDrills plateClosedPlasmaDrills)
  unless(axl3DXSetDesignOption(opt t)
    printf("not set: %L\n" opt)))
```

### axlAddAutoAssignNetAlgorithm

在 APD／SiP 的自動指派網路選單加入自訂演算法，該函式收來源與目的接腳清單、回傳未配到的來源接腳。登錄成功回傳 t。

`axlAddAutoAssignNetAlgorithm("函式名" "選單顯示名稱")`（17.2、17.4、25.1）

```skill
procedure(MyLeaveAll(srcPins dstPins) srcPins)
axlAddAutoAssignNetAlgorithm("MyLeaveAll" "Leave Unassigned")
```

### axlAddTaper

替走線加上漸縮段，尺寸依 Gloss 的 Pad and T 參數。成功回傳 t，失敗回傳 nil。

`axlAddTaper(cline|線段 dbid 或清單)`（17.2、17.4、25.1）

```skill
trk = car(axlGetSelSet())
when(trk axlAddTaper(trk))
```

### axlAltSymbolList

列出元件在指定層面可以替換的 symbol 名稱。沒有設定替代 symbol 或出錯時回傳 nil。

`axlAltSymbolList(元件名稱或 dbid 'top|'bottom|'internal)`（17.2、17.4、25.1）

```skill
foreach(s axlAltSymbolList("Q7" 'bottom)
  printf("%s\n" s))
```

### axlAltSymbolOK

確認某個 symbol 是否列在元件該層面的 ALT_SYMBOL 裡，可以用就回傳 t。

`axlAltSymbolOK(元件名稱或 dbid 'top|'bottom|'internal "symbol 名")`（17.2、17.4、25.1）

```skill
unless(axlAltSymbolOK("C12" 'bottom "CAP0402")
  printf("CAP0402 is not an option for C12\n"))
```

### axlAltSymbolReplace

把已擺放的元件換成 ALT_SYMBOL 允許的另一個 symbol，原本的文字屬性與位置會留著。成功回傳 t。

`axlAltSymbolReplace(元件名稱或 dbid "新 symbol 名")`（17.2、17.4、25.1）

```skill
when(axlAltSymbolReplace("L2" "IND_4040")
  printf("L2 swapped\n"))
```

### axlAppendDBDiary

在設計檔的日誌加一筆紀錄，登入者與時間由系統帶入，文字不可為空。成功回傳 t。25.1 才有。

`axlAppendDBDiary("紀錄文字")`（25.1）

```skill
rev = "B2"
axlAppendDBDiary(sprintf(nil "Stackup rev %s applied" rev))
```

### axlBackdrillGet

查單一孔的背鑽尺寸、深度與殘樁，沒背鑽為 nil。給 'status 則回傳整板狀態：'notStarted、t 或 'odd（已過期）。

`axlBackdrillGet(接腳或 via dbid) 或 axlBackdrillGet('status)`（17.2、17.4、25.1）

```skill
when(axlBackdrillGet('status) == t
  bd = axlBackdrillGet(car(axlGetSelSet()))
  printf("%L %L\n" bd->backdrillSize bd->botDrillDepth))
```

### axlBGATextIn

從文字檔匯入 BGA，不必操作匯入精靈。成功回傳 t，選項有誤回傳錯誤訊息，其他失敗回傳 nil。

`axlBGATextIn("檔名" [?delim "分隔字元"] [?delimConsec t|nil] [?delimTrail t|nil] [?header 欄名清單] [?unMirrorY t|nil] [?symName "symbol 名"] [?refDes "元件編號"] [?origin 原點] [?extents 範圍] [?rotation 角度] [?layer "焊墊層"])`（17.4、25.1）

```skill
res = axlBGATextIn("pkg_ballmap.csv" ?delim "," ?refDes "BGA1" ?layer "TOP")
unless(res == t printf("import failed: %L\n" res))
```

### axlCheckString

檢查名稱是否合法，回傳去空白、轉大寫後的字串，不合法為 nil。另兩種寫法分別查可用類型與上次錯誤訊息。

`axlCheckString("資料類型" "字串") 或 axlCheckString(nil nil) 或 axlCheckString('error nil)`（17.2、17.4、25.1）

```skill
name = axlCheckString("NET" " usb_dp ")
unless(name printf("%L\n" axlCheckString('error nil)))
```

### axlConductorBottomLayer

取得最底層導體的 subclass 名稱字串，一般 PCB 會得到 "BOTTOM"。

`axlConductorBottomLayer()`（17.2、17.4、25.1）

```skill
lay = strcat("PIN/" axlConductorBottomLayer())
axlIsVisibleLayer(lay)
```

### axlConductorTopLayer

取得最上層導體的 subclass 名稱字串，程式裡就不必把 "TOP" 寫死。

`axlConductorTopLayer()`（17.2、17.4、25.1）

```skill
axlCNSGetPhysical("" axlConductorTopLayer() 'width_min)
```

### axlCreateAttachment

把字串或檔案內容存進設計資料庫當附件，名稱和密碼上限都是 31 字元。回傳可用 -> 查詢的附件物件，失敗為 nil。

`axlCreateAttachment(附件名稱 密碼/nil 版次整數 'string/'file/'binary 內容/檔名)，不需要版次時給 0`（17.2、17.4、25.1）

```skill
note = sprintf(nil "checked=%s rev=%d" "yes" 3)
axlCreateAttachment("LAB42_REVIEW_NOTE" nil 1 'string note)
```

### axlCreateBondFinger

建立 bond finger 並歸到指定晶粒，之後可用 wirebond 工具編輯。回傳新 finger 的 dbid，出錯為 nil。

`axlCreateBondFinger(晶粒 symbol dbid/nil 名稱 list(位置 角度 padstack dbid) list(擺放方式 線長 吸附點 對齊方式))`（17.2、17.4、25.1）

```skill
die = car(axlSelectByName("REFDES" "DIE1"))
axlCreateBondFinger(die "BF_27" list(1450:-300 90.0 axlLoadPadstack("BF90X200"))
  list("Free Placement" 0.0 "Center of Finger" "Constant Angle"))
```

### axlCreateBondWire

在兩個物件間拉一條 bond wire，回傳其 dbid 或 nil。接在 pin、finger 上會自動取原點，接在 shape 上才必須給座標。

`axlCreateBondWire(晶粒 symbol dbid/nil list(起點物件 dbid 起點座標) list(終點物件 dbid 終點座標) list(線徑 profile 名稱))`（17.2、17.4、25.1）

```skill
ends = axlGetSelSet()  ; one die pin and one bond finger
axlCreateBondWire(nil list(car(ends) car(ends)->xy)
  list(cadr(ends) cadr(ends)->xy) list(25.4 "LOW_LOOP"))
```

### axlCreateDeviceFileTemplate

在 symbol 編輯器裡依 pin 清單產生 device 檔範本，清單可放 pin dbid 或腳號。成功回傳 t。

`axlCreateDeviceFileTemplate(device 名稱 類別 pin 清單)`（17.2、17.4、25.1）

```skill
axlCreateDeviceFileTemplate("LDO_SOT23_5" "IC" '("1" "2" "3" "4" "5"))
```

### axlCreateWirebondGuide

把 axlPath 系列函式做好的路徑變成 wirebond guide，讓 finger 能吸附上去。回傳 guide 的 dbid 或 nil。

`axlCreateWirebondGuide(r_path)`（17.2、17.4、25.1）

```skill
rail = axlPathStart(list(-900:1200 900:1200))
axlCreateWirebondGuide(rail)
```

### axlDebug

開關 AXL 除錯模式，回傳先前設定。開啟後讀取 dbid 不存在的屬性會報錯，方便抓拼字錯誤，但速度略慢。

`axlDebug(t 或 nil)`（17.2、17.4、25.1）

```skill
prev = axlDebug(t)
println(car(axlDBGetDesign()->nets)->name)
axlDebug(prev)
```

### axldo

仿 Common Lisp do 的迴圈，每圈更新變數，條件成立時回傳最後一個結果式的值。axldoStar 用法相同，但初值逐一綁定。

`axldo(((變數 [初值 [步進式]]) ...) (結束條件 [結果式 ...]) [主體 ...])`（17.2、17.4、25.1）

```skill
total = axldo(((i 1 (plus i 1)) (sum 0 (plus sum i)))
  ((greaterp i 10) sum))
println(total)  ; 55
```

### axlfcreate

早期建立底片記錄的函式，成功回傳底片名稱，失敗回傳 nil。已淘汰，請改用 axlFilmCreate。

`axlfcreate(…)（引數格式未公開）`（17.2、17.4、25.1）

```skill
; use the current API in place of axlfcreate
axlFilmCreate("ASSY_TOP" ?layers list("PACKAGE GEOMETRY/ASSEMBLY_TOP"))
```

### axlFillet

替走線與 pin、via 及 T 接點的交界補淚滴，舊的會重做；只收網路、cline 或線段，多個一次傳較快。有補上回傳 t，一個都沒補或出錯為 nil。

`axlFillet(dbid 或清單)`（17.2、17.4、25.1）

```skill
net = axlDBFindByName('net "CLK_25M")
when(net axlFillet(net))
```

### axlFilletConvert

把淚滴或漸縮線變成普通靜態銅面，適合拼板這類不再改線的輸出用途。成功回傳 t，物件不是淚滴回傳 nil。

`axlFilletConvert(淚滴 dbid)`（17.2、17.4、25.1）

```skill
tear = car(axlGetSelSet())
unless(axlFilletConvert(tear)
  println("selection is not a fillet"))
```

### axlFixFillet

鎖住一個淚滴或漸縮線，之後不會再被改動；解除用 axlUnfixFillet。成功回傳 t，否則 nil。

`axlFixFillet(淚滴 dbid)`（25.1）

```skill
foreach(shp axlGetSelSet()
  unless(axlFixFillet(shp) printf("skipped %L\n" shp)))
```

### axlGetActiveTextBlock

取得目前使用的文字區塊編號。這是舊函式，新程式請改用 axlDBControl('activeTextBlock)。

`axlGetActiveTextBlock()`（17.2、17.4、25.1）

```skill
blk = axlGetActiveTextBlock()
printf("new text uses block %L\n" blk)
```

### axlGetAllAttachmentNames

列出設計檔裡所有附件的名稱，內容再用 axlGetAttachment 逐一取出。沒有附件時傳回 nil。

`axlGetAllAttachmentNames()`（17.2、17.4、25.1）

```skill
ids = axlGetAllAttachmentNames()
printf("%d attachment(s): %L\n" length(ids) ids)
```

### axlGetAllViaList

彙整所有約束集 via 清單裡的 padstack，傳回 dbid 清單；給 t 連網路屬性指定的也算。執行時會把缺的 padstack 載進設計。

`axlGetAllViaList([含網路 VIA_LIST 屬性])`（17.2、17.4、25.1）

```skill
names = mapcar(lambda((ps) ps->name) axlGetAllViaList(t))
println(sort(names 'alphalessp))
```

### axlGetAllVisibleProfiles

封裝設計用：傳回目前有顯示的焊線 profile 名稱清單，全部隱藏或出錯時為 nil。

`axlGetAllVisibleProfiles()`（17.2、17.4、25.1）

```skill
foreach(prof axlGetAllVisibleProfiles()
    printf("%s color %L\n" prof axlGetWireProfileColor(prof)))
```

### axlGetAttachment

依名稱取出設計檔內的附件物件，找不到為 nil。data 欄位在 'string 時是內容，在 'file 時是暫存檔路徑；省略格式可能讀不到內容。

`axlGetAttachment(附件名 ['string|'file])`（17.2、17.4、25.1）

```skill
att = axlGetAttachment("reviewNotes" 'string)
when(att printf("rev %L\n%s\n" att->revision att->data))
```

### axlGetBondWireToBondWireDist

計算兩條焊線的 3D 最短距離，傳回（距離 點一 點二），點為三維座標。物件不是焊線或沒有 3D 引擎時為 nil。

`axlGetBondWireToBondWireDist(焊線一 dbid 焊線二 dbid)`（25.1）

```skill
gap = axlGetBondWireToBondWireDist(wireA wireB)
when(gap && car(gap) < 50.0 printf("wires too close: %L\n" gap))
```

### axlGetBumpGeometryData

封裝版專用：取得 bump 或 pillar 的類型、材質與尺寸，傳回 defstruct，沒定義為 nil。接腳若有個別覆寫，要直接查該接腳。

`axlGetBumpGeometryData(符號、元件或接腳 dbid)`（25.1）

```skill
bump = axlGetBumpGeometryData(diePin)
when(bump printf("%L is %L tall\n" bump->type bump->height))
```

### axlGetCmdSupplementalData

在預選或應用模式的指令中，取得觸發當下的附帶資料，例如 command、point、elem_type。沒有資料傳回 nil。

`axlGetCmdSupplementalData()`（17.2、17.4、25.1）

```skill
supp = axlGetCmdSupplementalData()
startPt = if(supp supp->point axlEnterPoint())
```

### axlGetDieData

SiP 專用：查一顆晶粒在堆疊中的位置、厚度、高度範圍、貼裝方式與 bump 尺寸，傳回 defstruct，查不到為 nil。

`axlGetDieData(晶粒 refdes 或 dbid)`（17.2、17.4、25.1）

```skill
die = axlGetDieData("U_CPU")
when(die printf("%L sits from %L to %L\n" die->refId die->stackHeightMin die->stackHeightMax))
```

### axlGetDieStackData

SiP 專用：查整個晶粒堆疊的放置面、高度範圍、旋轉角、外框與腔體參數，傳回 defstruct，查不到為 nil。

`axlGetDieStackData(堆疊名稱或 dbid)`（17.2、17.4、25.1）

```skill
stk = axlGetDieStackData("STACK_MEM")
when(stk println(difference(stk->stackHeightMax stk->stackHeightMin)))
```

### axlGetDieStackMemberSet

SiP 專用：列出堆疊裡的晶粒、墊片與中介層，每個成員一筆 defstruct，含名稱、類型、順序與所在層。出錯傳回 nil。

`axlGetDieStackMemberSet(堆疊名稱或 dbid)`（17.2、17.4、25.1）

```skill
parts = axlGetDieStackMemberSet("STACK_MEM")
dies = setof(m parts m->memberType == 'DSA_DIE)
```

### axlGetDieStackNames

封裝版專用：傳回設計中所有晶粒堆疊的名稱清單，一個都沒有時為 nil。

`axlGetDieStackNames()`（17.2、17.4、25.1）

```skill
foreach(s axlGetDieStackNames()
    printf("%s: %d members\n" s length(axlGetDieStackMemberSet(s))))
```

### axlGetDieType

封裝工具專用：查 IC 類元件的接合方式，傳回 "WIREBOND" 或 "FLIP CHIP"。不是晶粒或非封裝產品則為 nil。

`axlGetDieType(晶粒元件 dbid)`（17.2、17.4、25.1）

```skill
flips = setof(c axlDBGetDesign()->components
    axlGetDieType(c) == "FLIP CHIP")
```

### axlGetDynamicsSegs

互動拉線時，依目前的線段鎖定設定算出兩次點選之間該畫的線段，並保持與前段路徑相切。傳回點清單，失敗為 nil。

`axlGetDynamicsSegs(第一點 第二點 前一段路徑或 nil)`（17.2、17.4、25.1）

```skill
axlSetLineLock(?lockAngle 45)
segs = axlGetDynamicsSegs(200:150 480:310 nil)
```

### axlGetImpedance

取得走線或網路的阻抗範圍，傳回（最小值 最大值），預設單位為歐姆；無法計算時為 nil。

`axlGetImpedance(cline、線段、net 或 xnet 的 dbid)`（17.2、17.4、25.1）

```skill
z = axlGetImpedance(clk)
when(z printf("spread %.1f ohm\n" difference(cadr(z) car(z))))
```

### axlGetIposerData

SiP 專用：查中介層的堆疊位置、總厚度，以及介質與導體的材料和厚度，傳回 defstruct，查不到為 nil。

`axlGetIposerData(中介層名稱或 dbid)`（17.2、17.4、25.1）

```skill
ip = axlGetIposerData("INTP_A")
when(ip printf("%L / %L\n" ip->dielMatl ip->condMatl))
```

### axlGetLastEnterPoint

傳回使用者最近一次在 axlEnterPoint 點選的座標，沒有紀錄則為 nil。

`axlGetLastEnterPoint()`（17.2、17.4、25.1）

```skill
axlEnterPoint(?prompts list("Pick the anchor"))
anchor = axlGetLastEnterPoint()
```

### axlGetLineLock

讀取拉線時的線段鎖定選項，例如角度、圓弧模式、最小半徑。給 nil 傳回所有選項名稱。

`axlGetLineLock('arcEnable|'lockAngle|'minRadius|'length45|'fixed45|'lengthRadius|'fixedRadius|'lockTangent) 或 axlGetLineLock(nil)`（17.2、17.4、25.1）

```skill
foreach(opt axlGetLineLock(nil)
    printf("%L = %L\n" opt axlGetLineLock(opt)))
```

### axlGetMaxSpacingCNS

查兩個物件之間適用的間距規則，取數值最大者，同網路時採同網間距。傳回（數值 規則名 來源），查不到為 nil。

`axlGetMaxSpacingCNS(物件一 dbid 物件二 dbid)`（25.1）

```skill
rule = axlGetMaxSpacingCNS(viaA clineB)
when(rule printf("keep %L, set by %L\n" car(rule) caddr(rule)))
```

### axlGetMetalUsageForLayer

計算一層或多層合併後的覆銅率，不給範圍就用板框，負片層最後一項給 nil。傳回含面積與百分比的 defstruct。

`axlGetMetalUsageForLayer(層或層清單 [範圍框] [正片])`（17.2、17.4、25.1）

```skill
cu = axlGetMetalUsageForLayer(list("ETCH/BOTTOM" "VIA CLASS/BOTTOM") list(0:0 2000:1500))
when(cu printf("%.1f%% copper\n" cu->percentMetalCoverage))
```

### axlGetSNSTolerance

讀取同網間距規則的容許誤差，以設計單位傳回；沒有設定時為 0。

`axlGetSNSTolerance()`（25.1）

```skill
printf("same-net tolerance: %L\n" axlGetSNSTolerance())
```

### axlGetSpacerData

SiP 專用：查堆疊中墊片的位置、高度範圍、厚度與介質材料，傳回 defstruct，查不到為 nil。

`axlGetSpacerData(墊片名稱或 dbid)`（17.2、17.4、25.1）

```skill
sp = axlGetSpacerData("SPC_TOP")
when(sp printf("%L thick, stack %L\n" sp->dielThickness sp->stackName))
```

### axlGetSPCTolerance

讀取間距規則的容許誤差（設計單位），不足量小於此值的間距不會報 DRC。失敗傳回 nil。

`axlGetSPCTolerance()`（25.1）

```skill
tol = axlGetSPCTolerance()
when(tol && tol > 0 printf("spacing DRC relaxed by %L\n" tol))
```

### axlGetThievingSpacing

讀取全域的 thieving（平衡銅點）間距設定，以設計單位傳回，讀不到為 nil。

`axlGetThievingSpacing()`（25.1）

```skill
sp = axlGetThievingSpacing()
printf("thieving spacing is %L\n" sp)
```

### axlGetTrapBox

以某點為準，算出點選時的搜尋框，傳回（左下 右上）兩個角座標。點的格式不對則為 nil。

`axlGetTrapBox(點)`（17.2、17.4、25.1）

```skill
box = axlGetTrapBox(640:480)
when(box printf("pick window %L to %L\n" car(box) cadr(box)))
```

### axlGetWireProfileColor

查焊線 profile 指定的顏色編號，設計裡沒有這個 profile 時傳回 nil。

`axlGetWireProfileColor(焊線 profile 名)`（17.2、17.4、25.1）

```skill
c = axlGetWireProfileColor("LOOP_LOW")
unless(c printf("LOOP_LOW is not defined\n"))
```

### axlGetWireProfileDefinition

取得焊線 profile 的材質、3D 點位等定義資料，給 nil 會一次取回全部。失敗時傳回的是錯誤訊息字串，不是 nil。

`axlGetWireProfileDefinition(焊線 profile 名) 或 axlGetWireProfileDefinition(nil)`（17.2、17.4、25.1）

```skill
def1 = axlGetWireProfileDefinition("LOOP_LOW")
if(stringp(def1) printf("failed: %s\n" def1) println(def1))
```

### axlGetWireProfileDirection

查焊線 profile 是正打還是反打，傳回 "FORWARD" 或 "REVERSE"，沒有這個 profile 則為 nil。

`axlGetWireProfileDirection(焊線 profile 名)`（17.2、17.4、25.1）

```skill
when(axlGetWireProfileDirection("LOOP_HIGH") == "REVERSE"
    printf("LOOP_HIGH is a reverse bond\n"))
```

### axlGetWireProfileVisible

查焊線 profile 目前是否顯示，有顯示傳回 t。nil 可能是隱藏，也可能是名稱不存在。

`axlGetWireProfileVisible(焊線 profile 名)`（17.2、17.4、25.1）

```skill
shown = setof(p '("LOOP_LOW" "LOOP_HIGH") axlGetWireProfileVisible(p))
printf("visible: %L\n" shown)
```

### axlGetXSection

舊版的疊構查詢，依疊構順序傳回每層一筆清單，前四項為名稱、類型、材料、厚度。新程式請改用 axlXSectionGet。

`axlGetXSection()`（17.2、17.4、25.1）

```skill
foreach(row axlGetXSection()
    printf("%L %L %L\n" nth(0 row) nth(2 row) nth(3 row)))
```

### axlHistory

SKILL 指令視窗的歷史紀錄：列出最近幾筆，或從檔案讀入、寫出。只供開發時手動使用，不要寫進程式。

`axlHistory([筆數]) 或 axlHistory('read|'write 檔名)`（17.2、17.4、25.1）

```skill
axlHistory(15)
axlHistory('write "today_cmds")
```

### axlImpdedanceGetLayerBroadsideDPImp

計算上下層耦合差動對在指定線寬下的差動阻抗，傳回歐姆值，出錯為 nil。層編號從 0（頂層）起算；函式名的拼法就是如此。

`axlImpdedanceGetLayerBroadsideDPImp(層一名稱或編號 層二名稱或編號 線寬)`（17.2、17.4、25.1）

```skill
zd = axlImpdedanceGetLayerBroadsideDPImp("SIG3" "SIG4" 4.5)
when(zd printf("Zdiff %.1f ohm\n" zd))
```

### axlImpdedanceGetLayerBroadsideDPWidth

上下層耦合差動對：由目標差動阻抗（歐姆）反推線寬，以設計單位傳回，出錯為 nil。

`axlImpdedanceGetLayerBroadsideDPWidth(層一名稱或編號 層二名稱或編號 目標差動阻抗)`（17.2、17.4、25.1）

```skill
w = axlImpdedanceGetLayerBroadsideDPWidth(2 3 90.0)
printf("use width %L\n" w)
```

### axlImpdedanceGetLayerEdgeDPImp

計算同層並行差動對的差動阻抗，傳回歐姆值，出錯為 nil。注意間距在前、線寬在後。

`axlImpdedanceGetLayerEdgeDPImp(層名稱或編號 間距 線寬)`（17.2、17.4、25.1）

```skill
foreach(gap '(5.0 6.0 7.0)
    printf("%L -> %L\n" gap axlImpdedanceGetLayerEdgeDPImp("TOP" gap 4.0)))
```

### axlImpdedanceGetLayerEdgeDPSpacing

同層差動對線寬已定時，求最接近目標差動阻抗的線距，以設計單位傳回，出錯為 nil。

`axlImpdedanceGetLayerEdgeDPSpacing(層名稱或編號 線寬 目標差動阻抗)`（17.2、17.4、25.1）

```skill
gap = axlImpdedanceGetLayerEdgeDPSpacing("ETCH/BOTTOM" 4.2 100.0)
when(gap printf("route with gap %s\n" axlGeo2Str(gap)))
```

### axlImpdedanceGetLayerEdgeDPWidth

同層差動對線距已定時，求最接近目標差動阻抗的線寬，傳回浮點數，出錯為 nil。

`axlImpdedanceGetLayerEdgeDPWidth(層名稱或編號 間距 目標差動阻抗)`（17.2、17.4、25.1）

```skill
usbWidth = axlImpdedanceGetLayerEdgeDPWidth(0 6.5 90.0)
unless(usbWidth printf("no solution on this layer\n"))
```

### axlImpedance2Width

把單端目標阻抗（歐姆）換算成該層的線寬，以設計單位傳回，換算失敗為 nil。Allegro PCB L 等級沒有這組阻抗函式。

`axlImpedance2Width(層名稱或編號 阻抗)`（17.2、17.4、25.1）

```skill
foreach(lay '("TOP" "BOTTOM")
    printf("%s 50 ohm width: %L\n" lay axlImpedance2Width(lay 50.0)))
```

### axlInTrigger

判斷程式是不是正由 axlTriggerSet 登記的事件回呼執行，是就傳回 t。共用函式需要避開某些動作時才用得到。

`axlInTrigger()`（17.2、17.4、25.1）

```skill
procedure(refreshReport()
    if(axlInTrigger() printf("skip prompt\n") axlOKToProceed()))
```

### axlInTriggerFunc

在事件回呼中傳回目前執行的回呼函式符號，不在回呼裡則為 nil。除錯時可用來看是誰觸發的。

`axlInTriggerFunc()`（17.2、17.4、25.1）

```skill
who = axlInTriggerFunc()
when(who printf("called from trigger %L\n" who))
```

### axlIsAttachment

檢查變數是不是 axlGetAttachment 取得的附件物件，是傳回 t，否則 nil。

`axlIsAttachment(物件)`（17.2、17.4、25.1）

```skill
item = axlGetAttachment("bomSnapshot")
when(axlIsAttachment(item) printf("id %s\n" item->id))
```

### axlIsBetween

檢查點是否位於兩點之間，剛好落在端點上也算，是傳回 t，否則 nil。

`axlIsBetween(測試點 端點一 端點二)`（17.2、17.4、25.1）

```skill
ends = seg->startEnd
between = axlIsBetween(via->xy car(ends) cadr(ends))
```

### axlIsCustomColored

查物件有沒有設自訂顏色，有就傳回顏色編號，沒有或物件不支援時為 nil。

`axlIsCustomColored(物件 dbid)`（17.2、17.4、25.1）

```skill
tinted = setof(n axlDBGetDesign()->nets axlIsCustomColored(n))
printf("%d nets have a custom color\n" length(tinted))
```

### axlIsDBIDType

檢查變數的型別是不是 Allegro 資料庫物件的 dbid，是傳回 t，r_path 這類暫時結構不算。已失效的 dbid 也回 t（17.4 實測），要判斷物件還在不在，改看 ->objType 是不是 nil。

`axlIsDBIDType(任意值)`（17.2、17.4、25.1）

```skill
procedure(objLayer(x)
    if(axlIsDBIDType(x) x->layer error("need a dbid, got %L\n" x)))
```

### axlIsDegassingHole

判斷形狀上的挖空是不是由 Shape Degassing 產生的，是傳回 t，否則 nil。動態銅也能辨識。

`axlIsDegassingHole(挖空 dbid)`（25.1）

```skill
total = 0
foreach(hole plane->voids
    unless(axlIsDegassingHole(hole) total = total + 1))
```

### axlIsDummyNet

判斷網路是不是空網路，也就是名稱為空字串、沒有指定網路的物件所屬的 net。是傳回 t，否則 nil。

`axlIsDummyNet(網路 dbid)`（17.2、17.4、25.1）

```skill
realNets = setof(n axlDBGetDesign()->nets !axlIsDummyNet(n))
printf("%d named nets\n" length(realNets))
```

### axlIsEtchLayer

判斷層或類別是否跟著走線層走，除了 ETCH，PIN、VIA、DRC、keepout、BOUNDARY 等也算。是傳回 t，否則 nil。

`axlIsEtchLayer(層或類別名)`（17.2、17.4、25.1）

```skill
foreach(lay '("ETCH/TOP" "BOARD GEOMETRY/DIMENSION")
    printf("%s: %L\n" lay axlIsEtchLayer(lay)))
```

### axlIsFormType

判斷一個值的型別是不是表單，是傳回 t，否則 nil。表單關閉後仍回 t，不能用來確認表單還開著；關閉後要自己把變數設回 nil（17.4 實測）。

`axlIsFormType(任意值)`（17.2、17.4、25.1）

```skill
fw = axlFormCreate(gensym() "layer_list.form" nil 'abPanelCB t)
unless(axlIsFormType(fw) println("form was not created"))
```

### axlIsGridCellType

檢查變數是不是表單格線（grid）的儲存格物件，是傳回 t，否則 nil。

`axlIsGridCellType(任意值)`（17.2、17.4、25.1）

```skill
hdr = axlFormGridNewCell()
unless(axlIsGridCellType(hdr) error("grid cell expected\n"))
```

### axlIsitFill

查某一層允不允許放填滿的形狀，可以傳回 t，不行為 nil。建立形狀前可先用它檢查目標層。

`axlIsitFill(層)`（17.2、17.4、25.1）

```skill
lay = "MANUFACTURING/NCLEGEND-1-2"
unless(axlIsitFill(lay) printf("no filled shapes on %s\n" lay))
```

### axlIsPinUnused

接腳只掛在 dummy net 時視為沒用到，回傳 t；已接到正式網路則為 nil。

`axlIsPinUnused(接腳 dbid)`（17.2、17.4、25.1）

```skill
sym = car(axlSelectByName("REFDES" "J3"))
spare = setof(p sym->pins axlIsPinUnused(p))
printf("J3 has %d spare pins\n" length(spare))
```

### axlIsPointInsideBox

純座標判斷：點在矩形框裡或壓在框邊上回傳 t，跑到框外則為 nil。

`axlIsPointInsideBox(點 矩形框)`（17.2、17.4、25.1）

```skill
box = list(0:0 2000:1500)
axlIsPointInsideBox(350.5:90 box)
```

### axlIsPointOnLine

看一個點是否壓在線上，給了容許距離就放寬判定；是則回傳 t，否則 nil。

`axlIsPointOnLine(點 (端點1 端點2) [容許距離])`（17.2、17.4、25.1）

```skill
seg = list(0:0 800:0)
axlIsPointOnLine(400:3 seg 5.0)
```

### axlIsPolyType

檢查變數裡裝的是不是多邊形物件（o_polygon），是則回傳 t。dbid 或其他型別都是 nil。

`axlIsPolyType(任意值)`（17.2、17.4、25.1）

```skill
polys = axlPolyFromDB(shp)  ; shp: a shape dbid
when(axlIsPolyType(car(polys)) println(car(polys)->area))
```

### axlIsSymbolEditor

目前開的是符號編輯器就回傳 t，其他編輯器為 nil。適合在腳本開頭先擋掉用錯的環境。

`axlIsSymbolEditor()`（17.2、17.4、25.1）

```skill
when(axlIsSymbolEditor() error("open a board first\n"))
```

### axlIsViewFileType

判斷一個值是不是 axlUIViewFileCreate 開出的文字檢視視窗，是則回傳 t。

`axlIsViewFileType(任意值)`（17.2、17.4、25.1）

```skill
win = axlUIViewFileCreate("./etch_len.txt" "Etch length" nil)
when(axlIsViewFileType(win) axlUIWClose(win))
```

### axlJournal

查詢、關閉或更換 journal 紀錄檔，前兩種回傳檔名，換檔成功回傳 t，失敗時舊檔也已關閉。Windows 上要先關閉，才讀得到檔案內容。

`axlJournal('name) 或 axlJournal('close) 或 axlJournal(新檔名)`（17.2、17.4、25.1）

```skill
jrl = axlJournal('name)
printf("journal: %L\n" jrl)
```

### axlLastPick

取回最近一次點選的座標，t 給對齊格點後的位置，nil 給原始位置。還沒點過就是 (0 0)。

`axlLastPick(是否對齊格點)`（17.2、17.4、25.1）

```skill
raw = axlLastPick(nil)
snap = axlLastPick(t)
printf("offset %L\n" axlMXYSub(snap raw))
```

### axlLastPickIsSnapped

取點之後呼叫，看剛才那一點有沒有對齊格點，有則回傳 t，沒有則為 nil。

`axlLastPickIsSnapped()`（17.2、17.4、25.1）

```skill
pt = if(axlLastPickIsSnapped() axlLastPick(t) axlLastPick(nil))
```

### axlLicDefaultVersion

回傳這套軟體取用授權時預設帶的版本號，型別是浮點數。

`axlLicDefaultVersion()`（17.2、17.4、25.1）

```skill
printf("license version: %L\n" axlLicDefaultVersion())
```

### axlLicFeatureExists

查有沒有這項授權，有則回傳 t，但不保證當下借得到。省略版本號時採用工具的預設版本。

`axlLicFeatureExists(授權名稱 [版本號])`（17.2、17.4、25.1）

```skill
lic = car(axlLicIsProductEnabled('all))
axlLicFeatureExists(lic axlLicDefaultVersion())
```

### axlLicIsProductEnabled

查執行中的程式有沒有取用某項授權，名稱分大小寫，回傳 t 或 nil。給 'all 則列出全部已取用的授權。

`axlLicIsProductEnabled(授權名稱) 或 axlLicIsProductEnabled('all)`（17.2、17.4、25.1）

```skill
used = axlLicIsProductEnabled('all)
printf("%d licenses in use\n" length(used))
```

### axlLoadPadstack

依名稱取得 padstack，設計裡沒有就到磁碟上的焊墊庫載入。回傳 dbid，找不到為 nil。

`axlLoadPadstack(焊墊堆疊名稱)`（17.2、17.4、25.1）

```skill
pad = axlLoadPadstack("C35D20")
unless(pad println("C35D20 not found"))
```

### axlLoadSymbol

取得符號定義的 dbid，設計裡沒有就從 PSMPATH 載入，失敗為 nil。沒被用到的定義存檔時會被清掉。

`axlLoadSymbol("PACKAGE"/"MECHANICAL"/"FORMAT"/"SHAPE"/"FLASH" 符號名稱)`（17.2、17.4、25.1）

```skill
sym = axlLoadSymbol("FLASH" "tr80x60")
when(sym println(sym->name))
```

### axlMakeDynamicsPath

把逐段座標清單組成 r_path，給建立圖元或多邊形的函式使用。弧線要同時給圓心與半徑，失敗為 nil。

`axlMakeDynamicsPath(((起點 終點 [線寬] [圓心] [半徑]) ...))`（17.2、17.4、25.1）

```skill
segs = list(list(0:0 500:0 8.0) list(500:0 500:300 8.0))
path = axlMakeDynamicsPath(segs)
```

### axlMapClassName

依目前產品換成對應的類別名，例如 ETCH 在 APD 是 CONDUCTOR，讓一支程式兩邊通用。回傳名稱或清單。

`axlMapClassName(類別名/清單 [反向轉成 PCB 名稱])`（17.2、17.4、25.1）

```skill
cls = axlMapClassName("PACKAGE GEOMETRY")
axlIsLayer(strcat(cls "/ASSEMBLY_TOP"))
```

### axlMaterialGet

讀材料檔：nil 列出名稱，材料名取單筆屬性，'all 取全部，'file 與 'path 查檔名與位置。出錯為 nil。

`axlMaterialGet(nil) 或 axlMaterialGet(材料名) 或 axlMaterialGet('all) 或 axlMaterialGet('file) 或 axlMaterialGet('path)`（17.2、17.4、25.1）

```skill
foreach(m axlMaterialGet('all)
  printf("%s er=%L\n" m->name m->dielectric))
```

### axlMemoryUsage

以屬性清單回傳程式占用的記憶體，單位 MB。預設只列實體與虛擬記憶體，'DETAIL 會再依用途細分。

`axlMemoryUsage(['SUMMARY/'DETAIL])`（25.1）

```skill
mem = axlMemoryUsage('DETAIL)
printf("undo: %L MB\n" cadr(memq('undo mem)))
```

### axlMemSize

估算程式目前向作業系統索取的記憶體，回傳位元組數。跟實際用量不一定相同。

`axlMemSize()`（17.2、17.4、25.1）

```skill
printf("%L MB\n" axlMemSize() / 1048576)
```

### axlMPythag

回傳兩點間的直線距離，比自己用 SKILL 開根號快。傳入的不是座標則為 nil。

`axlMPythag(點1 點2)`（17.2、17.4、25.1）

```skill
axlMPythag(0:0 300:400)  ; 500.0
```

### axlMXYAdd

兩個座標的 x、y 各自相加，回傳新座標。引數不是座標則為 nil。

`axlMXYAdd(點1 點2)`（17.2、17.4、25.1）

```skill
shifted = axlMXYAdd(axlLastPick(t) 50:0)
```

### axlMXYMult

向量乘上倍數，有給起點再加上去，回傳座標。搭配 axlMUniVector 可沿同一方向連續取點。

`axlMXYMult(向量 倍數 [起點])`（17.2、17.4、25.1）

```skill
dir = axlMUniVector(0:0 30:40)
foreach(d '(10.0 20.0 30.0) println(axlMXYMult(dir d 0:0)))
```

### axlMXYSub

用第一個座標減第二個，回傳 x、y 的差值，常用來求位移量。引數不是座標則為 nil。

`axlMXYSub(點1 點2)`（17.2、17.4、25.1）

```skill
delta = axlMXYSub(500:320 200:120)
printf("dx %L dy %L\n" car(delta) cadr(delta))
```

### axlOKToProceed

動手改設計或要使用者點選前，先確認 Allegro 沒有卡在別的命令。可以執行回傳 t，否則 nil。

`axlOKToProceed([不顯示錯誤訊息])`（17.2、17.4、25.1）

```skill
if(axlOKToProceed(t) println("idle") println("busy"))
```

### axlPackageDesignCheckAddCategory

在 IC 封裝工具的封裝完整性檢查樹裡加一個類別，要先有類別才能掛檢查項。回傳類別結構或 nil，同名不會覆寫。

`axlPackageDesignCheckAddCategory(類別名 點陣圖檔 說明)`（17.2、17.4、25.1）

```skill
axlPackageDesignCheckAddCategory("Team Checks" "team.bmp" "General substrate rules")
```

### axlPackageDesignCheckAddCheck

在既有類別下登錄自訂檢查。檢查函式收一個「是否修正」引數，並回傳錯誤數。本函式回傳檢查結構或 nil。

`axlPackageDesignCheckAddCheck(類別名 檢查名 點陣圖檔 說明 '檢查函式 可否自動修正)`（17.2、17.4、25.1）

```skill
procedure(teamViaCheck(fix) 0) ; stub, returns the error count
axlPackageDesignCheckAddCheck("Team Checks" "Via stack" "team.bmp" "Limit stacked vias" 'teamViaCheck nil)
```

### axlPackageDesignCheckDrcError

在自訂封裝檢查函式裡呼叫，於指定座標放一個外部 DRC 標記，規則名自動帶入目前的檢查。固定回傳 nil。

`axlPackageDesignCheckDrcError(座標 物件 dbid 清單|nil)`（17.2、17.4、25.1）

```skill
via = car(axlGetSelSet())
axlPackageDesignCheckDrcError(via->xy list(via))
```

### axlPackageDesignCheckLogError

在自訂封裝檢查函式裡把一筆錯誤寫進記錄檔，附上座標就能從報告跳過去看。固定回傳 nil。

`axlPackageDesignCheckLogError(錯誤文字 是否已修正 座標|nil)`（17.2、17.4、25.1）

```skill
msg = sprintf(nil "Finger %s too short" "BF12")
axlPackageDesignCheckLogError(msg nil list(1520.0 340.5))
```

### axlPdfView

用外部閱讀器開 PDF；只給檔名時會到 PDFPATH 找。開啟成功回傳 t，找不到閱讀器等情況回傳 nil。

`axlPdfView(PDF 檔)`（17.2、17.4、25.1）

```skill
unless(axlPdfView("stackup_8L.pdf")
  axlUIConfirm("Cannot open the PDF"))
```

### axlPinExport

在符號編輯器把所有 pin 匯出成 csv，不給檔名就用符號名。成功回傳 t，失敗 nil。

`axlPinExport(是否含腳號文字位置 [csv 檔名])`（17.2、17.4、25.1）

```skill
when(axlPinExport(t "qfn48_pins")
  printf("qfn48_pins.csv ready\n"))
```

### axlPinImport

在符號編輯器依 csv 的腳號、padstack、座標、角度批次放 pin。回傳 (成功數 失敗數)，沒放進任何 pin 則為 nil。

`axlPinImport(csv 檔名)`（17.2、17.4、25.1）

```skill
cnt = axlPinImport("bga256_map")
when(cnt printf("ok %d, failed %d\n" car(cnt) cadr(cnt)))
```

### axlPinsOfNet

列出網路上的 pin 與 ratT，nil 表示兩者都要；用名稱查只支援 net，不支援 xnet。查不到回傳 nil。

`axlPinsOfNet(網路名|net 或 xnet dbid 'pin|'ratT|nil)`（17.2、17.4、25.1）

```skill
pins = axlPinsOfNet("VDD_1V8" 'pin)
printf("VDD_1V8 has %d pins\n" length(pins))
```

### axlPPrint

把全大寫的層名等文字改成字首大寫、其餘小寫，空白、底線和斜線後面都算字首。回傳新字串。

`axlPPrint(字串)`（17.2、17.4、25.1）

```skill
label = axlPPrint("BOARD GEOMETRY/SOLDERMASK_TOP")
; "Board Geometry/Soldermask_Top"
```

### axlPrintDbid

除錯用，把物件的主要屬性與所屬群組逐行印出，格式方便程式解析；給檔案埠就寫進檔案。回傳 t。

`axlPrintDbid(dbid|清單 [輸出埠])`（17.2、17.4、25.1）

```skill
port = outfile("u5_dump.txt" "w")
axlPrintDbid(axlSelectByName("REFDES" "U5") port)
close(port)
```

### axlPushConnectivity

把 pin 的網路往外推給相連或重疊的物件，三個選項預設都關閉。有執行回傳 t，沒執行則 nil。

`axlPushConnectivity(pin|清單 [?ignoreFixedNets t|nil] [?purgeUnusedNets t|nil] [?pushPGNets t|nil])`（25.1）

```skill
sym = car(axlSelectByName("REFDES" "J2"))
axlPushConnectivity(sym->pins ?purgeUnusedNets t)
```

### axlRecursiveDelete

連同子資料夾與檔案整個刪除，無法復原，路徑務必先確認。全部刪完回傳 t，失敗或只刪一部分回傳 nil。

`axlRecursiveDelete(資料夾|檔案)`（17.2、17.4、25.1）

```skill
tmp = strcat(getWorkingDir() "/ccb_export_tmp")
when(isDir(tmp) axlRecursiveDelete(tmp))
```

### axlRenameDesign

只改目前開啟圖面的名稱，也就是之後存檔的預設檔名，磁碟上的舊檔不動。回傳新名稱或 nil。

`axlRenameDesign(新設計名)`（17.2、17.4、25.1）

```skill
base = axlCurrentDesign()
axlRenameDesign(strcat(base "_review"))
```

### axlRenameNet

網路改名，新名稱已存在就會失敗；已取得的 dbid 與屬性裡的舊名不會跟著更新。成功回傳 t，否則 nil。

`axlRenameNet(舊網路名|網路上的 dbid 新網路名)`（17.2、17.4、25.1）

```skill
unless(axlRenameNet("N17342" "I2C_SDA")
  printf("rename failed\n"))
```

### axlRenameRefdes

改元件位號；兩個位號都存在時會互換。成功回傳 t，否則 nil。

`axlRenameRefdes(舊位號|元件 dbid 新位號|元件 dbid)`（17.2、17.4、25.1）

```skill
when(axlRenameRefdes("R105" "R9")
  printf("R105 -> R9 done\n"))
```

### axlReportGenerate

產生 reports 指令裡的報表，可存檔；給 'list 會把可用名稱寫進 reports_list.txt。t 只代表引數沒問題，不保證報表真的產生。

`axlReportGenerate(報表名稱 是否顯示 [輸出檔]) 或 axlReportGenerate('list nil)`（17.2、17.4、25.1）

```skill
out = "open_pins.rpt"
axlReportGenerate("Unconnected Pins Report" nil out)
unless(isFile(out) printf("report file was not written\n"))
```

### axlReportList

列出已登錄到報告對話框的 SKILL 報告，內建的也算在內。每筆是 (回呼函式 名稱 標題)，沒有則 nil。

`axlReportList()`（17.2、17.4、25.1）

```skill
foreach(r axlReportList()
  printf("%L : %L\n" car(r) cadr(r)))
```

### axlReportRegister

把自訂報告加進報告對話框；回呼函式收輸出檔名，寫完檔回傳 t。報告名給 nil 就取消登錄。引數有誤回傳 nil。

`axlReportRegister('回呼函式 報告名|nil 視窗標題)`（17.2、17.4、25.1）

```skill
procedure(layerRpt(file) let((p) p = outfile(file "w") fprintf(p "%s\n" axlCurrentDesign()) close(p) t))
axlReportRegister('layerRpt "Team: design name" "Design name")
```

### axlReratNet

重算一條網路的鼠線；Allegro 平常會自動更新，很少需要手動呼叫。成功回傳 t，否則 nil。

`axlReratNet(網路名|網路上的 dbid)`（17.2、17.4、25.1）

```skill
unless(axlReratNet("CLK_25M") printf("CLK_25M not found\n"))
```

### axlSchedule

說明內容與 axlScheduleNet 相同，用來設定或清除網路的走線順序；建議直接用 axlScheduleNet。

`axlSchedule(網路名|dbid 排程字串|nil)`（17.2、17.4、25.1）

```skill
when(isCallable('axlSchedule)
  axlSchedule("SPI_CLK" nil))
```

### axlScheduleNet

為網路指定全部或部分的 pin 連接順序，字串用 netin 的 $SCHEDULE 語法；nil 則還原成預設排程。成功回傳 t，否則 nil。

`axlScheduleNet(網路名|dbid 排程字串|nil)`（17.2、17.4、25.1）

```skill
net = car(axlSelectByName("NET" "SDRAM_CKE"))
when(net axlScheduleNet(net nil))
```

### axlSegDelayAndZ0

查一段 cline 的延遲與特性阻抗，回傳 (延遲 阻抗)，單位通常是 ns 與歐姆；不是 cline 線段則 nil。兩層板的 BOTTOM 若是 CONDUCTOR 就不當參考面，阻抗會明顯偏高（17.2 實測）。

`axlSegDelayAndZ0(cline 線段 dbid)`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "CLINESEGS") ?onButtons '("CLINESEGS"))
res = when(axlSelect() axlSegDelayAndZ0(car(axlGetSelSet())))
when(res printf("Td=%g Z0=%g\n" car(res) cadr(res)))
```

### axlSetActiveLayer

切換目前作用中的類別與子類別，成功回傳 t，否則 nil。已淘汰，新程式改用 axlDBControl('activeLayer ...)。

`axlSetActiveLayer("類別/子類別")`（17.2、17.4、25.1）

```skill
axlSetActiveLayer("ETCH/BOTTOM")
; preferred: axlDBControl('activeLayer "ETCH/BOTTOM")
```

### axlSetAllProfilesVisible

一次顯示或隱藏設計裡所有打線（wire bond）profile。成功回傳 t，否則 nil。

`axlSetAllProfilesVisible(t|nil)`（17.2、17.4、25.1）

```skill
axlSetAllProfilesVisible(nil)
```

### axlSetAttachment

把改過版次、格式或內容的附件寫回資料庫，有設密碼的附件要一併給密碼；傳回附件 id，失敗傳回 nil。

`axlSetAttachment(附件 dbid [密碼])`（17.2、17.4、25.1）

```skill
memo = axlGetAttachment("stackup_memo" 'string)
memo->data = "rev B: core 0.1 mm"
axlSetAttachment(memo)
```

### axlSetBondWireProfile

把一條或多條打線改用設計裡已有的線弧 profile；有改到任何一條就傳回 t。

`axlSetBondWireProfile(打線 dbid 或清單 線弧名稱)`（17.2、17.4、25.1）

```skill
axlSetFindFilter(?enabled '("NOALL" "BONDWIRES") ?onButtons '("BONDWIRES"))
axlAddSelectAll()
axlSetBondWireProfile(axlGetSelSet() "LOOP_LOW")
```

### axlSetDefaultDieInformation

封裝設計放好 IC 類元件後呼叫，依元件資料把它標成打線或覆晶晶粒；成功傳回 t。

`axlSetDefaultDieInformation(元件或符號 dbid)`（17.2、17.4、25.1）

```skill
die = axlDBFindByName('refdes "U3")
when(die axlSetDefaultDieInformation(die))
```

### axlSetDieData

修改一顆晶粒的凸塊、厚度或層資料（\* 填 DBREP 或 STRING），成功傳回 t；只有 SIP 產品可用。

`axlSetDieData(晶粒名稱或 dbid 'DSA_LAYER/'DSA_BUMP_ECOND_STRING/'DSA_DIE_THICKNESS_*/'DSA_BUMP_HEIGHT_*/'DSA_BUMP_PACKAGE_DIAM_*/'DSA_BUMP_DIE_DIAM_*/'DSA_BUMP_MAX_DIAM_* 新值)`（17.2、17.4、25.1）

```skill
info = axlGetDieData("DIE_A")
printf("thickness now %L\n" info->dieThickness)
axlSetDieData("DIE_A" 'DSA_DIE_THICKNESS_STRING "0.1")
```

### axlSetDieStackData

設定晶粒堆疊所在凹槽的深度、層或尺寸，成功傳回 t，失敗傳回 nil；只有 SIP 產品可用。

`axlSetDieStackData(晶粒堆疊名稱或 dbid 'DSA_CAVITY_DEPTH/'DSA_CAVITY_LAYER/'DSA_CAVITY_DIMENSIONS 新值)`（17.2、17.4、25.1）

```skill
stk = car(axlGetDieStackNames())
axlSetDieStackData(stk 'DSA_CAVITY_DEPTH 2)
```

### axlSetDieType

指定晶粒元件採打線還是覆晶接合，成功傳回 t；對象不是晶粒或不在封裝產品裡時傳回 nil。

`axlSetDieType(晶粒元件 dbid "WIREBOND"/"FLIP CHIP")`（17.2、17.4、25.1）

```skill
chip = axlDBFindByName('refdes "U7")
when(axlGetDieType(chip) == "WIREBOND"
    axlSetDieType(chip "FLIP CHIP"))
```

### axlSetDynamicsMirror

設定游標拖曳物件時怎麼鏡射：完整鏡射、不鏡射、只翻圖形或只換層；傳回先前的設定。

`axlSetDynamicsMirror(t/nil/'GEOMETRY/'LAYERS)`（17.2、17.4、25.1）

```skill
prev = axlSetDynamicsMirror('LAYERS)
println(prev)
axlSetDynamicsMirror(prev)
```

### axlSetDynamicsRotation

設定拖曳物件時附帶的旋轉角度，傳回先前角度；給 nil 只查詢、不改動。

`axlSetDynamicsRotation(角度或 nil)`（17.2、17.4、25.1）

```skill
now = axlSetDynamicsRotation(nil)
axlSetDynamicsRotation(now + 90.0)
```

### axlSetIposerData

修改中介層（interposer）的導體、介質或料號（\* 填 DBREP 或 STRING），成功傳回 t；限 SIP 產品。

`axlSetIposerData(中介層名稱或 dbid 'DSA_PART_NUMBER/'DSA_CONDUCTOR_MATERIAL/'DSA_CONDUCTOR_THICKNESS_*/'DSA_DIELECTRIC_MATERIAL/'DSA_DIELECTRIC_THICKNESS_* 新值)`（17.2、17.4、25.1）

```skill
axlSetIposerData("INTP1" 'DSA_PART_NUMBER "IP-2040-A")
```

### axlSetLineLock

設定拉線時的鎖角、直線或圓弧、固定長度與半徑等選項，沒給的項目維持原值；成功傳回 t。

`axlSetLineLock([?arcEnable t/nil] [?lockAngle 0/45/90] [?minRadius 最小半徑] [?length45 45 度段長度] [?fixed45 t/nil] [?lengthRadius 固定半徑值] [?fixedRadius t/nil] [?lockTangent t/nil])`（17.2、17.4、25.1）

```skill
axlSetLineLock(?arcEnable nil ?lockAngle 45
    ?fixed45 t ?length45 12.0)
```

### axlSetPlaneType

把導體層或平面層設成正片或負片出圖，改成功傳回 t；改完記得重做鋪銅挖空並重跑 DRC。

`axlSetPlaneType(次類別名稱 "Positive"/"Negative")`（17.2、17.4、25.1）

```skill
unless(axlSetPlaneType("L3_GND" "Negative")
    println("plane type not changed"))
```

### axlSetRotateIncrement

設定拖曳物件時每次旋轉的步進量，?angular 用度、?radial 用弧度；成功傳回 t。

`axlSetRotateIncrement([?angular 角度] [?radial 弧度])`（17.2、17.4、25.1）

```skill
axlSetRotateIncrement(?angular 22.5)
```

### axlSetSNSTolerance

設定同網路間距規則的容許誤差，差距小於此值就不報 DRC；值用字串、依設計單位，成功傳回 t。

`axlSetSNSTolerance("容許值")`（25.1）

```skill
ok = axlSetSNSTolerance("0.002")
printf("same net tolerance set: %L\n" ok)
```

### axlSetSpacerData

更新晶粒堆疊中隔片（spacer）的介質材料、厚度或料號，成功傳回 t；SIP 產品才有。

`axlSetSpacerData(隔片名稱或 dbid 'DSA_DIELECTRIC_MATERIAL/'DSA_DIELECTRIC_THICKNESS_DBREP/'DSA_DIELECTRIC_THICKNESS_STRING/'DSA_PART_NUMBER 新值)`（17.2、17.4、25.1）

```skill
when(axlGetSpacerData("SPC2")
    axlSetSpacerData("SPC2" 'DSA_DIELECTRIC_MATERIAL "FR-4"))
```

### axlSetSPCTolerance

設定一般間距規則的容許誤差，超出規則的量比它小就不列 DRC；值用字串、依設計單位，成功傳回 t。

`axlSetSPCTolerance("容許值")`（25.1）

```skill
unless(axlSetSPCTolerance("0.0015")
    println("spacing tolerance rejected"))
```

### axlSetSymbolType

在符號編輯器裡切換目前 .dra 的符號種類，出錯傳回 nil；查詢現況可用 axlDesignType。

`axlSetSymbolType("package"/"mechanical"/"format"/"shape"/"flash")`（17.2、17.4、25.1）

```skill
when(axlDesignType(t) != "MECHANICAL"
    axlSetSymbolType("mechanical"))
```

### axlSetThievingSpacing

設定同一個 thieving 群組內導通孔之間的全板間距，導通孔自己另有設定時以個別值為準；成功傳回 t。

`axlSetThievingSpacing(間距數值或字串)`（25.1）

```skill
printf("before: %L\n" axlGetThievingSpacing())
axlSetThievingSpacing(0.25)
```

### axlSetWireProfileColor

指定某個打線 profile 的顯示顏色編號；成功傳回 t，找不到該 profile 傳回 nil。

`axlSetWireProfileColor(線弧名稱 色號)`（17.2、17.4、25.1）

```skill
foreach(p '("LOOP_A" "LOOP_B")
    axlSetWireProfileColor(p 7))
```

### axlSetWireProfileVisible

切換某個打線 profile 要不要顯示，成功傳回 t；名稱不存在則傳回 nil。

`axlSetWireProfileVisible(線弧名稱 t/nil)`（17.2、17.4、25.1）

```skill
shown = axlGetWireProfileVisible("LOOP_A")
axlSetWireProfileVisible("LOOP_A" !shown)
```

### axlShoveItems

依 axlShoveSetParams 的設定推擠走線以消除 DRC；給接腳或導通孔時，動的是旁邊的走線。成功傳回 t。

`axlShoveItems(走線、接腳或導通孔 dbid 清單)`（17.2、17.4、25.1）

```skill
clk = axlDBFindByName('net "CLK_A")
runs = setof(c car(clk->branches)->children c->objType == "path")
when(runs axlShoveItems(runs))
```

### axlShoveSetParams

設定 axlShoveItems 怎麼推線：模式 0 盡量貼著繞、1 優先推開對方，沒寫的項目用預設值。成功傳回 t。

`axlShoveSetParams(list(模式 0/1 [轉角 90/45/0] [對齊格點 0/1] [平滑程度 0～4] [剩 DRC 就放棄 0/1] [查同網路 0/1]))`（17.2、17.4、25.1）

```skill
axlShoveSetParams(list(0 45 0 2 1))
```

### axlSleep

讓程式停住指定秒數，時間到傳回 t；有用 IPC 函式的程式應以它取代內建的 sleep。

`axlSleep(整數秒數)`（17.2、17.4、25.1）

```skill
for(i 1 3
    printf("poll %d\n" i)
    axlSleep(2))
```

### axlSmoothDesign

對整個設計的走線做平滑，次數越多整理得越徹底、也越花時間；傳回被改動的項目數。

`axlSmoothDesign(list(次數))`（17.2、17.4、25.1）

```skill
moved = axlSmoothDesign(list(2))
printf("%d items changed\n" moved)
```

### axlSmoothItems

只平滑指定的走線或線段，傳回（改動數 改動物件清單）；使用者中斷時改動數為 -1，出錯傳回 nil。

`axlSmoothItems(走線或線段 dbid 清單)`（17.2、17.4、25.1）

```skill
sck = axlDBFindByName('net "SPI_SCK")
wires = setof(c car(sck->branches)->children c->objType == "path")
println(car(axlSmoothItems(wires)))
```

### axlSmoothSetAdvancedParams

設定走線平滑能處理的凸折長度上限（負值為不限）與走線處理順序，沒給的維持原設定；成功傳回 t。

`axlSmoothSetAdvancedParams(list(凸折最大長度 ['none/'north/'northeast/'east/'southeast/'south/'southwest/'west/'northwest]))`（25.1）

```skill
axlSmoothSetAdvancedParams(list(250.0 'west))
```

### axlSmoothSetParams

設定走線平滑的轉角、長度、進焊墊限制與排序，給 nil 的項目不變。25.1 已淘汰，改用 customSmooth 參數記錄。

`axlSmoothSetParams(list("90"/"45"/"0"/"-1" 凸折最大長度 "2"/"1"/"0" 進焊墊段最短長度 排序 0～8))`（17.2、17.4、25.1）

```skill
axlSmoothSetParams(list("0" nil "1" 8.0 nil))
```

### axlSort

排序文字檔並另存新檔，可指定各欄升降冪（A/D）與型別（文字 A、整數 I、浮點 F），U 去除重複行；成功傳回 t。

`axlSort(輸入檔 輸出檔 ["欄號 A/D A/I/F,..."] ["分隔字元,U,D"])`（17.2、17.4、25.1）

```skill
axlSort("lengths.txt" "lengths_sorted.txt" "3 D F,1 A A" ":,U")
```

### axlStrcmpAlpNum

比較兩個字串，字串 1 排在前面回傳 t，其他情況（含相等）為 nil（17.4 實測，與官方說明不同）。結尾的數字按數值比，所以 R9 排在 R10 前面；可直接交給 sort 當比較函式。

`axlStrcmpAlpNum(字串 1 字串 2)`（17.2、17.4、25.1）

```skill
refs = axlDBGetDesign()->components~>name
println(sort(refs 'axlStrcmpAlpNum))
```

### axlStringCSVParse

拆解一行 CSV，能正確處理空欄與引號內的分隔字元，傳回字串清單；旗標給 t 會去掉各欄前後空白。分隔字元預設是逗號，也可指定 "|" 等其他字元。

`axlStringCSVParse(CSV 字串 [去空白旗標] [分隔字元])`（17.2、17.4、25.1）

```skill
row = axlStringCSVParse("R15, 10K ,,0402" t)
printf("value=%s pkg=%s\n" cadr(row) nth(3 row))
```

### axlStringRemoveSpaces

去掉字串前後的空白後傳回；給清單就逐一處理，其中不是字串的項目會被丟掉。

`axlStringRemoveSpaces(字串) 或 axlStringRemoveSpaces(字串清單)`（17.2、17.4、25.1）

```skill
raw = "  U21  "
println(strcat("<" axlStringRemoveSpaces(raw) ">"))
```

### axlUnfixAll

拿掉整個設計裡所有的 FIXED 屬性，影響範圍大，執行前先確認。回傳移除的數量。

`axlUnfixAll()`（17.2、17.4、25.1）

```skill
when(axlUIYesNo("Unfix everything?" nil 'no)
  printf("Removed FIXED from %d items\n" axlUnfixAll()))
```

### axlUnfixFillet

解除單一淚滴（fillet）或漸縮線（taper）的固定狀態。成功回傳 t，否則為 nil。

`axlUnfixFillet(淚滴形狀)`（25.1）

```skill
foreach(s axlGetSelSet()
  when(s->objType == "shape" axlUnfixFillet(s)))
```

### axlWFMAnyExported

檢查設計是否還有分割區（partition）匯出在外。有則回傳 t，沒有為 nil。

`axlWFMAnyExported()`（17.2、17.4、25.1）

```skill
when(axlWFMAnyExported()
  axlUIWPrint(nil 'warn "Some partitions are still exported."))
```

### axlWidth2Impedance

用場求解器（field solver）算出某層某線寬的阻抗，層序號從 TOP 的 0 起算，算不出來為 nil。兩層板的 BOTTOM 是 CONDUCTOR 時不會當成參考面，數值偏高，要先改成 PLANE（17.2 實測）。

`axlWidth2Impedance(層/層序號 線寬)`（17.2、17.4、25.1）

```skill
foreach(w '(4.0 5.0 6.0)
  printf("%g -> %L ohm\n" w axlWidth2Impedance("TOP" w)))
```
