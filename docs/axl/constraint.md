# axl 函式參考：約束與規則（cset、class、region）

[← 全部類別](README.md)

共 96 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlCDLNetlistSetValue

預填或鎖住 APD 輸出 CDL 網表表單上的欄位，成功回傳 t。欄位給 nil 時改為回傳可用的欄位名稱。

`axlCDLNetlistSetValue(欄位|nil [值] [鎖定 t|nil] [padstack 名|nil] [找不到時提示 t|nil])，第 5 個參數 25.1 起`（17.4、25.1）

```skill
println(axlCDLNetlistSetValue(nil))
axlCDLNetlistSetValue('outputFileName "wirebond_sim.cdl")
```

### axlClasses

取得設計裡所有 class 的名稱，回傳字串清單。

`axlClasses()`（17.2、17.4、25.1）

```skill
foreach(c axlClasses()
  printf("%s\n" c))
```

### axlCnsAddVia

在 physical cset 的 via 清單末尾加 padstack，nil 代表全部 cset。成功回傳 t，cset 鎖定時為 nil。

`axlCnsAddVia("physical cset 名"|nil "padstack 名")`（17.2、17.4、25.1）

```skill
foreach(ps '("V8D4" "V12D6")
  axlCnsAddVia("PWR_WIDE" ps))
```

### axlCNSAssemblyModeGet

查組裝類 DRC 的開關，回傳 'on 或 'off；nil 列出所有檢查名，'all 連狀態一起列，'print 取報表用的名稱。

`axlCNSAssemblyModeGet(nil) 或 axlCNSAssemblyModeGet('all) 或 axlCNSAssemblyModeGet(檢查名 ['print])`（17.2、17.4、25.1）

```skill
foreach(m axlCNSAssemblyModeGet('all)
  when(cadr(m) == 'on println(car(m))))
```

### axlCNSAssemblyModeSet

開關組裝類 DRC 檢查，影響整個設計，可一次改一項、多項或全部。成功回傳 t。

`axlCNSAssemblyModeSet(檢查名|檢查名清單|'all 'on|'off) 或 axlCNSAssemblyModeSet('((檢查名 on|off) ...))`（17.2、17.4、25.1）

```skill
axlCNSAssemblyModeSet("via_to_package_edge" "off")
```

### axlCnsAssignPurge

已過時，只為了讓舊程式還能執行而留著，固定回傳 0。

`axlCnsAssignPurge('spacing|'physical)`（17.2、17.4、25.1）

```skill
println(axlCnsAssignPurge('physical))
```

### axlCnsClassTableChange

替既有的 class table 項目換上別的 cset，之後要自己重跑 DRC。回傳更新後的 dbid，失敗為 nil。

`axlCnsClassTableChange(class table dbid 'spacing|'physical|'sameNet "cset 名") 或 axlCnsClassTableChange(class table dbid '((類型 "cset 名") ...))`（17.2、17.4、25.1）

```skill
entry = axlCnsClassTableSeek("DDR_DQ" nil "BGA_AREA")
when(entry axlCnsClassTableChange(entry 'physical "NECK_4MIL"))
```

### axlCnsClassTableCreate

替 class 對 class 或 class 對 region 的組合套上 cset，沒有的 cset 會自動建立。回傳 dbid 或 nil。

`axlCnsClassTableCreate(class1 class2|nil region|nil 'spacing|'physical|'sameNet "cset 名") 或 axlCnsClassTableCreate(class1 class2|nil region|nil '((類型 "cset 名") ...))`（17.2、17.4、25.1）

```skill
axlCnsClassTableCreate("DDR_DQ" "DDR_CLK" nil 'spacing "GAP_12MIL")
```

### axlCnsClassTableDelete

刪除一個或多個 class table 項目，DRC 會變成待更新。成功回傳 t。

`axlCnsClassTableDelete(class table dbid 或清單)`（17.2、17.4、25.1）

```skill
entry = axlCnsClassTableSeek("DDR_DQ" "DDR_CLK" nil)
when(entry axlCnsClassTableDelete(entry))
```

### axlCnsClassTableFind

依類別列出 class table 項目，'match 改找含指定 region 或 class 的項目。回傳 dbid 清單或 nil。

`axlCnsClassTableFind('netclass|'classClass|'classRegion|'classClassRegion|'wireProf|'component) 或 axlCnsClassTableFind('match region|class dbid)`（17.2、17.4、25.1）

```skill
pairs = axlCnsClassTableFind('classClass)
printf("%d class pairs\n" length(pairs))
```

### axlCnsClassTableSeek

精確找出某個 class 與 region 組合的項目，名稱或 dbid 都可以，兩個 class 不分先後。回傳 dbid，找不到為 nil。

`axlCnsClassTableSeek(class1|nil class2|nil region|nil)`（17.2、17.4、25.1）

```skill
if(axlCnsClassTableSeek("USB3" "PWR" nil)
  printf("rule exists\n")
  printf("no rule yet\n"))
```

### axlCNSCreate

以範本複製出新 cset；範本給 nil 時 physical、spacing 複製當下的 DEFAULT，之後改 DEFAULT 不會跟著變，electrical 為空。成功回傳 t，名稱已存在為 nil。

`axlCNSCreate('physical|'spacing|'electrical|'sameNet "新 cset 名" "範本 cset 名"|nil)`（17.2、17.4、25.1）

```skill
axlCNSCreate('spacing "HV_30MIL" "DEFAULT")
```

### axlCNSCsetLock

鎖定（t）或解鎖（nil）單一 cset，常用來暫時解鎖改值再鎖回去；大板更新 DRC 會花時間。成功回傳 t。

`axlCNSCsetLock('physical|'spacing|'sameNet|'electrical "cset 名" t|nil)`（17.2、17.4、25.1）

```skill
axlCNSCsetLock('physical "PWR_WIDE" nil)
axlCNSSetPhysical("PWR_WIDE" "TOP" 'width_min 20.0)
axlCNSCsetLock('physical "PWR_WIDE" t)
```

### axlCNSDelete

刪除 cset 並清掉物件對它的引用，鎖定中的不能刪，physical 與 spacing 的 DEFAULT 也不行。成功回傳 t。

`axlCNSDelete('physical|'spacing|'sameNet|'electrical "cset 名"|ecset dbid)`（17.2、17.4、25.1）

```skill
axlCNSDelete('spacing "HV_30MIL")
```

### axlCnsDeleteClassClassObjects

一次刪光所有 class 對 class 的約束項目，回傳刪除數量。

`axlCnsDeleteClassClassObjects()`（17.2、17.4、25.1）

```skill
printf("%d class-class rules removed\n" axlCnsDeleteClassClassObjects())
```

### axlCnsDeleteRegionClassClassObjects

一次刪光所有 region 內 class 對 class 的約束項目，回傳刪除數量。

`axlCnsDeleteRegionClassClassObjects()`（17.2、17.4、25.1）

```skill
removed = axlCnsDeleteRegionClassClassObjects()
when(removed > 0 printf("run DRC again\n"))
```

### axlCnsDeleteRegionClassObjects

一次刪光所有 region 對單一 class 的約束項目，回傳刪除數量。

`axlCnsDeleteRegionClassObjects()`（17.2、17.4、25.1）

```skill
total = axlCnsDeleteRegionClassObjects() + axlCnsDeleteRegionClassClassObjects()
printf("%d region rules removed\n" total)
```

### axlCnsDeleteVia

從 physical cset 的 via 清單移除 padstack，nil 代表全部 cset。清單裡沒有也回傳 t，鎖定則為 nil。

`axlCnsDeleteVia("physical cset 名"|nil "padstack 名")`（17.2、17.4、25.1）

```skill
when(member("V20D10" axlCnsGetViaList("PWR_WIDE"))
  axlCnsDeleteVia("PWR_WIDE" "V20D10"))
```

### axlCNSDesignModeGet

查設計層級 DRC 的模式：'on、'off 或 'batch。nil 列檢查名，'all 連模式一起列，'editable 問能不能修改。

`axlCNSDesignModeGet(nil) 或 axlCNSDesignModeGet('all) 或 axlCNSDesignModeGet('editable) 或 axlCNSDesignModeGet(檢查名 ['print])`（17.2、17.4、25.1）

```skill
offChecks = setof(m axlCNSDesignModeGet('all) cadr(m) == 'off)
printf("%L\n" mapcar('car offChecks))
```

### axlCNSDesignModeSet

設定設計層級 DRC 檢查要即時跑、關閉或只在批次跑。成功回傳 t，但 DRC 要另外更新。

`axlCNSDesignModeSet(檢查名|檢查名清單|'all 'on|'off|'batch) 或 axlCNSDesignModeSet('((檢查名 on|off|batch) ...))`（17.2、17.4、25.1）

```skill
axlCNSDesignModeSet('((Package_to_Package_Spacing on)
  (Negative_Plane_Islands batch)))
```

### axlCNSDesignValueCheck

寫入前先試值的格式對不對。可用時回傳 (帶單位的字串 nil)，不可用時回傳 (nil 錯誤訊息)，參數不對為 nil。

`axlCNSDesignValueCheck(約束名 值)`（17.2、17.4、25.1）

```skill
chk = axlCNSDesignValueCheck('Pad_Soldermask_Alignment "0.05 mm")
when(cadr(chk) printf("%s\n" cadr(chk)))
```

### axlCNSDesignValueGet

讀設計層級約束的數值，預設為目前單位的數字，加 t 改成帶單位字串。nil 列出約束名，'all 列出名稱與值。

`axlCNSDesignValueGet(nil [名稱用字串 t|nil]) 或 axlCNSDesignValueGet('all [值用字串 t|nil]) 或 axlCNSDesignValueGet(約束名 [值用字串 t|nil])`（17.2、17.4、25.1）

```skill
foreach(kv axlCNSDesignValueGet('all)
  printf("%L = %L\n" car(kv) cadr(kv)))
```

### axlCNSDesignValueSet

設定設計層級約束的數值，數字視為目前單位，也可給帶單位的字串。成功回傳 t，但 DRC 要另外更新。

`axlCNSDesignValueSet(約束名 值) 或 axlCNSDesignValueSet('((約束名 值) ...))`（17.2、17.4、25.1）

```skill
axlCNSDesignValueSet('Pad_Soldermask_Alignment "0.05 mm")
```

### axlCNSDFAExport

把設計目前附掛的 DFA 表另存成檔案，成功回傳 t，失敗為 nil。可先用 axlCNSDFAMode('table) 確認設計裡有表。

`axlCNSDFAExport(檔名)`（17.2、17.4、25.1）

```skill
if(axlCNSDFAMode('table)
  printf("saved: %L\n" axlCNSDFAExport("line2_dfa"))
  printf("no DFA table in this design\n"))
```

### axlCNSDFAImport

把 DFA 表指派給設計，原本已有的會換掉，檔案依 DFACNSPATH 尋找。給 nil 是移除；成功傳回 t，失敗或本來就沒有表可移除時為 nil。

`axlCNSDFAImport(DFA 檔名/nil)，副檔名預設 .dfa`（17.2、17.4、25.1）

```skill
unless(axlCNSDFAImport("assy_rules")
  printf("DFA import failed, check DFACNSPATH\n"))
```

### axlCNSDFAMode

查 DFA 表名稱，或查、設 DFA 的 DRC 模式，只給 'mode 是查詢。表名記在 .dfa 內容裡，檔案改名也不會跟著變；開啟模式後要重跑 DRC。

`axlCNSDFAMode('table) 或 axlCNSDFAMode('mode ['on/'off/'batch])`（17.2、17.4、25.1）

```skill
when(axlCNSDFAMode('table)
  printf("was %L\n" axlCNSDFAMode('mode))
  axlCNSDFAMode('mode 'batch))
```

### axlCNSEcsetCreate

建立電氣 cset，沒給範本就是空的，名稱會轉成大寫。回傳新的 dbid，名稱不合法或已存在為 nil。

`axlCNSEcsetCreate("新 ecset 名" [範本名稱或 ecset dbid])`（17.2、17.4、25.1）

```skill
ec = axlCNSEcsetCreate("DIFF100" "HS_BASE")
when(ec println(ec->name))
```

### axlCNSEcsetDelete

刪除電氣 cset，用到它的網路也會一併解除指定。成功回傳 t，鎖定中或不是 ecset 為 nil。

`axlCNSEcsetDelete("ecset 名"|dbid)`（17.2、17.4、25.1）

```skill
when(axlCNSEcsetGet("OLD_BUS")
  axlCNSEcsetDelete("OLD_BUS"))
```

### axlCNSEcsetGet

用名稱找電氣 cset，找到回傳 dbid，沒有則為 nil。

`axlCNSEcsetGet("ecset 名")`（17.2、17.4、25.1）

```skill
ec = axlCNSEcsetGet("DIFF100")
unless(ec printf("DIFF100 is missing\n"))
```

### axlCNSEcsetModeGet

查電氣類 DRC 的模式：'on、'off 或 'batch。nil 列檢查名，'all 連模式一起列；可用項目隨授權等級不同。

`axlCNSEcsetModeGet(nil) 或 axlCNSEcsetModeGet('all) 或 axlCNSEcsetModeGet(檢查名 ['print])`（17.2、17.4、25.1）

```skill
foreach(chk '(Route_Delay Impedance)
  printf("%L is %L\n" chk axlCNSEcsetModeGet(chk)))
```

### axlCNSEcsetModeSet

設定電氣類 DRC 檢查的模式，對整片板子有效。成功回傳 t，但 DRC 要另外更新。

`axlCNSEcsetModeSet(檢查名|檢查名清單|'all 'on|'off|'batch) 或 axlCNSEcsetModeSet('((檢查名 on|off|batch) ...))`（17.2、17.4、25.1）

```skill
axlCNSEcsetModeSet("Maximum_Stub_Length" "on")
```

### axlCNSEcsetValueCheck

寫入 ecset 前先檢查值的格式。正確回傳 t，格式錯回傳說明文字，不支援的約束名回傳 nil。

`axlCNSEcsetValueCheck(約束名 值)`（17.2、17.4、25.1）

```skill
msg = axlCNSEcsetValueCheck('Maximum_Via_Count "abc")
when(stringp(msg) printf("%s\n" msg))
```

### axlCNSEcsetValueGet

讀某個 ecset 的約束值，加 t 取得帶單位的字串，沒設定為 nil。只給 nil 會列出支援的約束名。

`axlCNSEcsetValueGet(nil [名稱用字串 t|nil]) 或 axlCNSEcsetValueGet(ecset 名或 dbid 'all [值用字串 t|nil]) 或 axlCNSEcsetValueGet(ecset 名或 dbid 約束名 [值用字串 t|nil])`（17.2、17.4、25.1）

```skill
ec = axlCNSEcsetGet("DIFF100")
when(ec println(axlCNSEcsetValueGet(ec 'Impedance t)))
```

### axlCNSEcsetValueSet

設定 ecset 的約束值，值給 nil 或空字串會移除該約束。成功回傳 t，但 DRC 要另外更新。

`axlCNSEcsetValueSet(ecset 名或 dbid 約束名 值) 或 axlCNSEcsetValueSet(ecset 名或 dbid '((約束名 值) ...))`（17.2、17.4、25.1）

```skill
axlCNSEcsetValueSet("DIFF100" 'Maximum_Via_Count 3)
```

### axlCNSGetAssembly

讀組裝 cset 的約束值，"" 代表設計層級。約束名給 nil 會回傳全部 (名稱 值)，三個 nil 則列出支援的約束名。

`axlCNSGetAssembly("cset 名"|"" "層"|nil 約束名|nil [用字串回傳 t|nil]) 或 axlCNSGetAssembly(nil nil nil)`（17.2、17.4、25.1）

```skill
maxLen = axlCNSGetAssembly("QFN_WB" nil 'wire_len_max t)
printf("longest wire: %L\n" maxLen)
```

### axlCNSGetDefaultMinLineWidth

查某個走線層預設的最小線寬，回傳設計單位的數字。

`axlCNSGetDefaultMinLineWidth("subclass 名" [座標])，座標參數 25.1 起`（17.2、17.4、25.1）

```skill
foreach(lay '("TOP" "BOTTOM")
  printf("%s %L\n" lay axlCNSGetDefaultMinLineWidth(lay)))
```

### axlCNSGetPhysical

讀 physical cset 的線寬、via 等約束，"" 代表 DEFAULT。約束名給 nil 回傳全部，三個 nil 列出約束名。

`axlCNSGetPhysical("cset 名"|"" "層"|nil 約束名|nil [用字串回傳 t|nil]) 或 axlCNSGetPhysical(nil nil nil)`（17.2、17.4、25.1）

```skill
w = axlCNSGetPhysical("PWR_WIDE" "BOTTOM" 'width_min)
when(w && w < 15.0 printf("power width too small\n"))
```

### axlCNSGetPinDelayEnabled

查設計是否啟用接腳延遲計算，啟用回傳 t，否則 nil。

`axlCNSGetPinDelayEnabled()`（17.2、17.4、25.1）

```skill
unless(axlCNSGetPinDelayEnabled()
  printf("pin delay is ignored\n"))
```

### axlCNSGetPinDelayPVF

取得接腳延遲用的傳播速度係數，以字串回傳，沒設定時是空白字串。

`axlCNSGetPinDelayPVF()`（17.2、17.4、25.1）

```skill
pvf = axlCNSGetPinDelayPVF()
printf("pin delay factor: [%s]\n" pvf)
```

### axlCNSGetSameNet

讀同網路間距 cset 的約束值，用法與 axlCNSGetSpacing 相同，"" 代表 DEFAULT。出錯回傳 nil。

`axlCNSGetSameNet("cset 名"|"" "層"|nil 約束名|nil [用字串回傳 t|nil]) 或 axlCNSGetSameNet(nil nil nil)`（17.2、17.4、25.1）

```skill
foreach(kv axlCNSGetSameNet("" "TOP" nil)
  printf("%L %L\n" car(kv) cadr(kv)))
```

### axlCNSGetSameNetXtalkEnabled

查同一網路內的串音檢查有沒有打開，有開回傳 t，否則 nil。

`axlCNSGetSameNetXtalkEnabled()`（17.2、17.4、25.1）

```skill
printf("same net xtalk: %L\n" axlCNSGetSameNetXtalkEnabled())
```

### axlCNSGetSpacing

讀 spacing cset 的間距值，"" 代表 DEFAULT。層要給實際層名，指定約束名而層給 nil 時只會得到 nil（25.1 實測）。約束名給 nil 回傳該層全部，三個 nil 列出支援的約束名。

`axlCNSGetSpacing("cset 名"|"" "層" 約束名|nil [用字串回傳 t|nil]) 或 axlCNSGetSpacing(nil nil nil)`（17.2、17.4、25.1）

```skill
sp = axlCNSGetSpacing("HV_30MIL" "BOTTOM" 'line_shape)
printf("line to shape: %L\n" sp)
```

### axlCnsGetViaList

列出 physical cset 可用的 via padstack，順序會影響佈線時挑哪個 via。給 nil 查全部 cset，名稱可能重複。

`axlCnsGetViaList("physical cset 名"|nil)`（17.2、17.4、25.1）

```skill
foreach(v axlCnsGetViaList("PWR_WIDE")
  printf("%s\n" v))
```

### axlCNSGetViaZEnabled

查 via Z 軸的延遲計算是否啟用，有啟用回傳 t，否則 nil。

`axlCNSGetViaZEnabled()`（17.2、17.4、25.1）

```skill
zState = if(axlCNSGetViaZEnabled() "on" "off")
printf("via Z: %s\n" zState)
```

### axlCNSGetViaZPVF

取得 via Z 軸用的傳播速度係數，以字串回傳，沒設定時是空白字串。

`axlCNSGetViaZPVF()`（17.2、17.4、25.1）

```skill
when(axlCNSGetViaZEnabled()
  printf("via Z factor: [%s]\n" axlCNSGetViaZPVF()))
```

### axlCNSIsCsetLocked

查某個 cset 是不是鎖住而不能修改，鎖定回傳 t；沒鎖或名稱不存在都是 nil。鎖住一個只擋它自己，同領域其他 cset 照樣能改（17.4 實測，與官方說明不同）。

`axlCNSIsCsetLocked('physical|'spacing|'sameNet|'electrical "cset 名")`（17.2、17.4、25.1）

```skill
when(axlCNSIsCsetLocked('physical "PWR_WIDE")
  printf("PWR_WIDE is read only\n"))
```

### axlCNSIsLockedDomain

查約束領域有沒有鎖定，有則回傳 t，但不可靠：鎖定只擋被鎖的那個 cset，而且解鎖任何一個就變回 nil，即使還有別的鎖著（17.4 實測，與官方說明不同）。要確認就逐一用 axlCNSIsCsetLocked 查。

`axlCNSIsLockedDomain('physical|'spacing|'sameNet|'electrical)`（17.2、17.4、25.1）

```skill
printf("domain locked: %L\n" axlCNSIsLockedDomain('physical))
foreach(cs axlCnsList('physical)
  when(axlCNSIsCsetLocked('physical cs) printf("%s is locked\n" cs)))
```

### axlCnsList

列出某個約束領域裡所有 cset 的名稱，給 nil 則回傳支援的領域清單。

`axlCnsList('spacing|'physical|'electrical|'sameNet) 或 axlCnsList(nil)`（17.2、17.4、25.1）

```skill
foreach(d axlCnsList(nil)
  printf("%L: %d csets\n" d length(axlCnsList(d))))
```

### axlCNSLockDomain

鎖定（t）或解鎖（nil）整個約束領域，spacing 與 sameNet 會一起變。要更新 DRC，大板較慢；成功回傳 t。

`axlCNSLockDomain('physical|'spacing|'sameNet|'electrical t|nil)`（17.2、17.4、25.1）

```skill
when(axlCNSIsLockedDomain('electrical)
  axlCNSLockDomain('electrical nil))
```

### axlCNSMapClear

開始記錄一批約束變更，最後用 axlCNSMapUpdate 收尾，讓 DRC 只重算一次。不能巢狀，回傳 t。

`axlCNSMapClear()`（17.2、17.4、25.1）

```skill
axlCNSMapClear()
foreach(lay '("TOP" "BOTTOM") axlCNSSetPhysical("PWR_WIDE" lay 'width_min 16.0))
axlCNSMapUpdate()
```

### axlCNSMapUpdate

把 axlCNSMapClear 之後的約束變更一次更新 DRC，回傳 DRC 數；沒先呼叫 axlCNSMapClear 則為 nil。

`axlCNSMapUpdate()`（17.2、17.4、25.1）

```skill
axlCNSMapClear()
axlCNSSetSpacing("HV_30MIL" nil 'shape_shape 30.0)
printf("DRC count: %L\n" axlCNSMapUpdate())
```

### axlCnsNetFlattened

把 pin pair、xnet 等處的電氣約束彙整成網路層級的字串，格式與網表相同。不含 ECSet 給的值，沒設定為 nil。

`axlCnsNetFlattened(net dbid 或名稱 "屬性名"|'檢查名)`（17.2、17.4、25.1）

```skill
viaLimit = axlCnsNetFlattened("PCIE_TX0_P" "MAX_VIAS")
when(viaLimit printf("via limit %s\n" viaLimit))
```

### axlCNSOptions

查看或切換約束選項，傳回該選項的值。目前只收 'holeAlways：設成 t 之後，沒被抑制的 pad 也會做孔檢查。切換後手上的 DRC 結果就不能再信，記得重跑。

`axlCNSOptions(nil/'holeAlways [t/nil])，第一個引數給 nil 會列出所有選項名`（17.2、17.4、25.1）

```skill
printf("options: %L\n" axlCNSOptions(nil))
unless(axlCNSOptions('holeAlways)
  axlCNSOptions('holeAlways t)
  axlDRCUpdate(nil))
```

### axlCNSPhysicalModeGet

查 physical 類 DRC 的開關，回傳 'on 或 'off。nil 列檢查名，'all 連狀態一起列，'print 取報表用的名稱。

`axlCNSPhysicalModeGet(nil) 或 axlCNSPhysicalModeGet('all) 或 axlCNSPhysicalModeGet(檢查名 ['print])`（17.2、17.4、25.1）

```skill
foreach(chk axlCNSPhysicalModeGet(nil)
  printf("%L: %L\n" chk axlCNSPhysicalModeGet(chk 'print)))
```

### axlCNSPhysicalModeSet

開關線寬、T 接點等 physical 類 DRC 檢查，全板生效。成功回傳 t；分多次改時建議包在 axlCNSMapUpdate 流程裡。

`axlCNSPhysicalModeSet(檢查名|檢查名清單|'all 'on|'off) 或 axlCNSPhysicalModeSet('((檢查名 on|off) ...))`（17.2、17.4、25.1）

```skill
axlCNSPhysicalModeSet("allow_ts" "off")
```

### axlCnsPurgeAll

清掉空的 net class 與 region，以及沒人引用的 physical、spacing cset，回傳刪除總數。

`axlCnsPurgeAll()`（17.2、17.4、25.1）

```skill
n = axlCnsPurgeAll()
printf("%d unused items removed\n" n)
```

### axlCnsPurgeCsets

刪除指定領域中沒有任何物件引用的 cset，回傳刪除數量。

`axlCnsPurgeCsets('physical|'spacing)`（17.2、17.4、25.1）

```skill
foreach(d '(physical spacing)
  printf("%L: %d\n" d axlCnsPurgeCsets(d)))
```

### axlCnsPurgeObjects

清掉空的 net class 或空的 region，一次處理一種，回傳刪除數量。

`axlCnsPurgeObjects('netclass|'region)`（17.2、17.4、25.1）

```skill
when(axlCnsPurgeObjects('region) > 0
  printf("empty regions removed\n"))
```

### axlCNSSameNetModeGet

查同網路間距 DRC 的開關，回傳 'on 或 'off。nil 列檢查名，'all 連狀態一起列，'print 取報表用的名稱。

`axlCNSSameNetModeGet(nil) 或 axlCNSSameNetModeGet('all) 或 axlCNSSameNetModeGet(檢查名 ['print])`（17.2、17.4、25.1）

```skill
active = setof(m axlCNSSameNetModeGet('all) cadr(m) == 'on)
printf("%d same net checks active\n" length(active))
```

### axlCNSSameNetModeSet

開關同一網路內的間距 DRC 檢查，可單項、多項或全部一起改。成功回傳 t。

`axlCNSSameNetModeSet(檢查名|檢查名清單|'all 'on|'off) 或 axlCNSSameNetModeSet('((檢查名 on|off) ...))`（17.2、17.4、25.1）

```skill
axlCNSSameNetModeSet("thrupin_line" "on")
```

### axlCNSSetAssembly

設定封裝組裝類的約束，對象可以是 cset、打線 profile 或晶粒；名稱、層給 nil 就全部套用。成功回傳 t。

`axlCNSSetAssembly(名稱/nil 層/nil 約束符號 新值 ['PROFILE/'SYMBOL]) 或 axlCNSSetAssembly(名稱/nil 層/nil ((約束符號 新值) ...) nil ['PROFILE/'SYMBOL])`（17.2、17.4、25.1）

```skill
when(member('min_void_check axlCNSGetAssembly(nil nil nil))
  axlCNSSetAssembly("SIP_RULES" "TOP" 'min_void_check 35)
)
```

### axlCNSSetPhysical

設定 Physical cset 的線寬等約束，成功回傳 t。cset 鎖定時會失敗，網路上另設的 override 也不會跟著變。

`axlCNSSetPhysical(cset 名稱/nil 層/nil 約束符號 新值) 或 axlCNSSetPhysical(cset 名稱/nil 層/nil ((約束符號 新值) ...) nil)`（17.2、17.4、25.1）

```skill
topVals = axlCNSGetPhysical("POWER" "TOP" nil)
axlCNSSetPhysical("POWER" "BOTTOM" topVals nil)
```

### axlCNSSetPinDelayEnabled

約束系統的 Pin Delay 開關，給 t 啟用、給 nil 停用，回傳值固定是 t。

`axlCNSSetPinDelayEnabled(t/nil)`（17.2、17.4、25.1）

```skill
unless(axlCNSGetPinDelayEnabled()
  axlCNSSetPinDelayEnabled(t)
)
```

### axlCNSSetPinDelayPVF

指定 pin delay 換算用的傳播速度係數，必須以字串傳入，nil 則清掉現有設定。順利時回傳 t，否則 nil。

`axlCNSSetPinDelayPVF(速度係數字串/nil)`（17.2、17.4、25.1）

```skill
when(axlCNSGetPinDelayPVF() != ""
  axlCNSSetPinDelayPVF(nil)
)
```

### axlCNSSetSameNet

設定同一條網路內部各物件的間距約束，用法比照 axlCNSSetSpacing，回傳 t 或 nil。

`axlCNSSetSameNet(cset 名稱/nil 層/nil 約束符號 新值) 或 axlCNSSetSameNet(cset 名稱/nil 層/nil ((約束符號 新值) ...) nil)`（17.2、17.4、25.1）

```skill
axlCNSSetSameNet("DDR_SPC" "BOTTOM" '((line_line 4) (line_shape 6)) nil)
```

### axlCNSSetSameNetXtalkEnabled

切換同網路串音（Same Net Xtalk）功能，t 為開、nil 為關，回傳值一律是 t。

`axlCNSSetSameNetXtalkEnabled(t/nil)`（17.2、17.4、25.1）

```skill
wasOn = axlCNSGetSameNetXtalkEnabled()
when(wasOn axlCNSSetSameNetXtalkEnabled(nil))
```

### axlCNSSetSpacing

設定 Spacing cset 的間距，可改單項或一次改多項。數值用字串時，小數位數不能多於設計精度。成功回傳 t。

`axlCNSSetSpacing(cset 名稱/nil 層/nil 約束符號 新值) 或 axlCNSSetSpacing(cset 名稱/nil 層/nil ((約束符號 新值) ...) nil)`（17.2、17.4、25.1）

```skill
rules = '((line_line "0.15 MM") (line_shape "0.20 MM"))
foreach(lay '("TOP" "BOTTOM") axlCNSSetSpacing("HSIO" lay rules nil))
```

### axlCNSSetViaZEnabled

開關 via Z 軸的延遲計算，t 為開、nil 為關，固定回傳 t。

`axlCNSSetViaZEnabled(t/nil)`（17.2、17.4、25.1）

```skill
axlCNSSetViaZEnabled(not(axlCNSGetViaZEnabled()))
```

### axlCNSSetViaZPVF

設定 via Z 軸路徑的傳播速度係數，參數是字串，給 nil 等於移除設定。有問題時回傳 nil。

`axlCNSSetViaZPVF(速度係數字串/nil)`（17.2、17.4、25.1）

```skill
pvf = axlCNSGetPinDelayPVF()
when(pvf != "" axlCNSSetViaZPVF(pvf))
```

### axlCNSSpacingMax

查整份設計最大的間距設定，也能只看某類物件或某一層。關閉中的檢查項目照樣算入，回傳浮點數。

`axlCNSSpacingMax(['line/'shape/'via/'pin/nil] [層/nil])`（17.2、17.4、25.1）

```skill
foreach(kind '(via pin shape)
  printf("%L max spacing: %L\n" kind axlCNSSpacingMax(kind nil))
)
```

### axlCNSSpacingMin

查設計裡最小的間距設定，可用物件類型與層縮小範圍。只看已開啟的檢查項目，回傳浮點數。

`axlCNSSpacingMin(['line/'shape/'via/'pin/nil] [層/nil])`（17.2、17.4、25.1）

```skill
gap = axlCNSSpacingMin('shape "BOTTOM")
printf("tightest shape gap on BOTTOM = %L\n" gap)
```

### axlCNSSpacingModeGet

查各項 spacing DRC 是 'on 還是 'off。nil 只列名稱，'all 連狀態一起列，'print 改給報表上的顯示名稱。

`axlCNSSpacingModeGet(nil) 或 axlCNSSpacingModeGet('all) 或 axlCNSSpacingModeGet(檢查名稱) 或 axlCNSSpacingModeGet(檢查名稱 'print)`（17.2、17.4、25.1）

```skill
foreach(item axlCNSSpacingModeGet('all)
  when(cadr(item) == 'off printf("%L is disabled\n" car(item)))
)
```

### axlCNSSpacingModeSet

開關全板的 spacing DRC，可設單項、多項或全部。名稱和模式用符號、字串都行，成功回傳 t。

`axlCNSSpacingModeSet(檢查名稱 'on/'off) 或 axlCNSSpacingModeSet('all 'on/'off) 或 axlCNSSpacingModeSet((檢查名稱 ...) 'on/'off) 或 axlCNSSpacingModeSet(((檢查名稱 模式) ...))`（17.2、17.4、25.1）

```skill
saved = axlCNSSpacingModeGet('all)
axlCNSSpacingModeSet("line_shape" "off")
axlCNSSpacingModeSet(saved)
```

### axlDiffPair

給兩條網路時新增或修改差動對，回傳其 dbid；只給差動對時為刪除，回傳 t。失敗回傳 nil，由訊號模型產生的不能改。

`axlDiffPair(差動對名稱或 dbid 網路甲 網路乙) 或 axlDiffPair(差動對名稱、dbid 或 dbid 清單)`（17.2、17.4、25.1）

```skill
dp = axlDiffPair("DP_USB" "USB_D_P" "USB_D_N")
when(dp println(dp->groupMembers~>name))
```

### axlDiffPairAuto

依網路名稱的正負字尾成批建立差動對，名稱為前綴加去掉字尾的網路名。回傳數量，加 t 則回傳 (數量 dbid 清單)。

`axlDiffPairAuto(名稱前綴 正端字尾 負端字尾 [回傳清單 t/nil])`（17.2、17.4、25.1）

```skill
res = axlDiffPairAuto("DIFF_" "_DP" "_DN" t)
printf("%L pairs created\n" car(res))
```

### axlDiffPairDBID

用名稱取得差動對的 dbid，設計裡沒有就回傳 nil。

`axlDiffPairDBID(差動對名稱)`（17.2、17.4、25.1）

```skill
unless(axlDiffPairDBID("HDMI_CLK")
  println("pair HDMI_CLK is not defined"))
```

### axlMatchGroupAdd

把 net、xnet 或 pin pair 加進等長群組（match group）。全數加入才回傳 t，有一個失敗就是 nil。

`axlMatchGroupAdd(群組 dbid/名稱 成員 dbid/清單)`（17.2、17.4、25.1）

```skill
clk = axlSelectByName("XNET" "CLK_*" t)
axlMatchGroupAdd("CLK_GROUP" clk)
```

### axlMatchGroupCreate

建立空的 match group 並回傳 dbid，名稱會轉大寫，同名已存在則為 nil。沒加成員的話存檔時會消失。

`axlMatchGroupCreate(名稱)`（17.2、17.4、25.1）

```skill
mg = axlMatchGroupCreate("ddr_byte0")
when(mg axlMatchGroupAdd(mg axlSelectByName("NET" "DDR_DQ*" t)))
```

### axlMatchGroupDelete

刪除一個 match group，成功回傳 t，失敗為 nil。產品等級要支援電氣約束才能用。

`axlMatchGroupDelete(群組 dbid/名稱)`（17.2、17.4、25.1）

```skill
foreach(mg axlDBGetDesign()->matchgroup
  unless(mg->groupMembers axlMatchGroupDelete(mg)))
```

### axlMatchGroupProp

設定群組成員的 RELATIVE_PROPAGATION_DELAY，值裡要帶群組名；給 nil 則移除。成功回傳 t。

`axlMatchGroupProp(群組 dbid/名稱 成員 dbid 屬性值/nil)`（17.2、17.4、25.1）

```skill
mg = car(axlDBGetDesign()->matchgroup)
val = strcat(mg->name ":G:::0 ns:2 %")
axlMatchGroupProp(mg car(mg->groupMembers) val)
```

### axlMatchGroupRemove

把現有成員移出 match group。全部移除才回傳 t，只要有一個失敗就是 nil。

`axlMatchGroupRemove(群組 dbid/名稱 成員 dbid/清單)`（17.2、17.4、25.1）

```skill
mg = car(axlDBGetDesign()->matchgroup)
axlMatchGroupRemove(mg last(mg->groupMembers))
```

### axlNetClassAdd

把 net、xnet、差動對或 bus 加進 net class，有任何一個加不進去就回傳 nil。DRC 要自行更新。

`axlNetClassAdd(群組 dbid/名稱 成員 dbid/清單)`（17.2、17.4、25.1）

```skill
pairs = axlSelectByName("DIFF_PAIR" "USB*" t)
axlNetClassAdd("USB_HS" pairs)
```

### axlNetClassCreate

在指定的約束領域建立 net class，回傳 dbid。名稱會轉大寫，同名已存在則為 nil。

`axlNetClassCreate(名稱 'spacing/'physical/'electrical/'all/領域清單)`（17.2、17.4、25.1）

```skill
axlNetClassCreate("ddr_data" '(physical spacing))
```

### axlNetClassDelete

刪除 net class，可給 dbid、名稱或清單，原本的成員會保留。成功回傳 t，DRC 要自行更新。

`axlNetClassDelete(net class/清單)`（17.2、17.4、25.1）

```skill
axlNetClassDelete('("OLD_PWR" "OLD_CLK"))
axlDRCUpdate(nil)
```

### axlNetClassGet

查物件在某領域屬於哪個 net class，沒有則為 nil。最後給 t 會連它所屬的 bus 等上層一起找。

`axlNetClassGet(物件 dbid 'spacing/'physical/'electrical 是否含上層)`（17.2、17.4、25.1）

```skill
foreach(n axlDBGetDesign()->nets
  nc = axlNetClassGet(n 'spacing t)
  when(nc printf("%s %s\n" n->name nc->name)))
```

### axlNetClassRemove

把直屬成員移出 net class，透過 bus 等上層間接納入的不能移。有失敗就回傳 nil，DRC 要自行更新。

`axlNetClassRemove(群組 dbid/名稱 成員 dbid/清單)`（17.2、17.4、25.1）

```skill
axlNetClassRemove("USB_HS" axlSelectByName("DIFF_PAIR" "USB3_TX"))
```

### axlNetEcsetValueGet

讀網路上某項電氣約束，以字串回傳，沒設定則為 nil。要看攤到 pin pair 的結果用 axlCnsNetFlattened。

`axlNetEcsetValueGet(網路 dbid 約束名/'DRC 檢查名)，只有網路名稱時先用 axlDBFindByName 取得 dbid`（17.2、17.4、25.1）

```skill
foreach(n axlSelectByName("NET" "DQS*" t)
  printf("%s %L\n" n->name axlNetEcsetValueGet(n "STUB_LENGTH")))
```

### axlNetlistTextIn

從文字表格匯入網路，成功回傳 t，選項有誤回傳錯誤訊息。空網路名 0 沿用前一個、1 設 dummy、2 報錯。

`axlNetlistTextIn(檔名 [?delim 分隔字元] [?delimConsec 忽略連續分隔] [?delimTrail 忽略行尾分隔] [?header 欄名清單] [?emptynet 0/1/2] [?shape 更新相連銅面] [?pins 更新鍍通孔接腳] [?pinName 更新接腳名])，?pinName 25.1 起`（17.4、25.1）

```skill
axlNetlistTextIn("./fanout_nets.csv" ?delim "," ?emptynet 2)
```

### axlNetSched

Net Schedule 命令背後的主程式，由命令列觸發，腳本通常不直接呼叫。回傳 t。

`axlNetSched()`（17.2、17.4、25.1）

```skill
when(axlOKToProceed() axlNetSched())
```

### axlPinPair

為同一 xnet 的兩支腳（dbid 或 "U1.3"）建立 pin pair，回傳 dbid；給 pinpair 則刪除並回傳 t。失敗為 nil。

`axlPinPair(腳 1 腳 2) 或 axlPinPair(pinpair dbid|清單)`（17.2、17.4、25.1）

```skill
pp = axlPinPair("U7.A3" "U9.12")
unless(pp printf("pins are not on one xnet\n"))
```

### axlPinPairSeek

查兩支腳（或 ratT）之間是否已有 pin pair，有就回傳它的 dbid，沒有則 nil。

`axlPinPairSeek(腳 1 腳 2)`（17.2、17.4、25.1）

```skill
a = car(axlSelectByName("PIN" "U7.A3"))
b = car(axlSelectByName("PIN" "U9.12"))
unless(axlPinPairSeek(a b) printf("no pin pair yet\n"))
```

### axlRegionAdd

把 CONSTRAINT REGION 層上的形狀或矩形加入約束區域群組；DRC 會過期，需自行更新。全部加入回傳 t，否則 nil。

`axlRegionAdd(區域名|dbid 形狀 dbid|清單)`（17.2、17.4、25.1）

```skill
shps = axlGetSelSet()
unless(axlRegionAdd("DDR_AREA" shps) printf("some shapes were rejected\n"))
```

### axlRegionCreate

建立空的約束區域群組，名稱自動轉大寫，之後用 axlRegionAdd 放形狀。回傳 dbid，已有同名區域則為 nil。

`axlRegionCreate(區域名)`（17.2、17.4、25.1）

```skill
rgn = axlRegionCreate("RF_FRONTEND")
when(rgn printf("created %s\n" rgn->name))
```

### axlRegionDelete

刪除約束區域群組，裡面的形狀會留著。成功回傳 t，否則 nil。

`axlRegionDelete(區域名|dbid|清單)`（17.2、17.4、25.1）

```skill
axlRegionDelete('("DDR_AREA" "RF_FRONTEND"))
```

### axlRegionRemove

把形狀移出約束區域，形狀本身不刪；只能移直屬成員，DRC 會變成過期。成功回傳 t，否則 nil。

`axlRegionRemove(區域名|dbid 形狀 dbid|清單)`（17.2、17.4、25.1）

```skill
shp = car(axlGetSelSet())
when(shp axlRegionRemove("DDR_AREA" shp))
```

### axlRemoveNet

刪除一條網路，第二個引數給 t 會連走線一起拆；屬性裡引用的網路名不會更新。成功回傳 t，否則 nil。

`axlRemoveNet(網路名|網路上的 dbid [是否拆線])`（17.2、17.4、25.1）

```skill
when(axlSelectByName("NET" "TEST_OLD")
  axlRemoveNet("TEST_OLD" t))
```
