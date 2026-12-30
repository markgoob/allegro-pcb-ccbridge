# axl 函式參考：檔案、變數與外部程式

[← 全部類別](README.md)

共 49 個。`[ ]` 是選填參數。範例只檢查過語法，沒有執行過；用法有疑問時以 `allegro_doc` 與執行中的 Allegro 為準。

### axlClipboardGetText

讀取系統剪貼簿的文字，剪貼簿是空的或內容不是文字時回傳 nil。

`axlClipboardGetText()`（17.2、17.4、25.1）

```skill
txt = axlClipboardGetText()
when(txt foreach(word parseString(txt " ,") println(word)))
```

### axlClipboardSetText

把 ASCII 文字放進系統剪貼簿，給 nil 或空字串等於清空。成功回傳 t。

`axlClipboardSetText("文字"|nil)`（17.2、17.4、25.1）

```skill
axlClipboardSetText(buildString(axlClasses() "\n"))
```

### axlDllCall

呼叫 axlDllSym 取得的外掛函式，引數最多 10 個。外掛傳回 0 時得到輸出清單，非 0 則得到該整數，出錯為 nil。

`axlDllCall(外掛函式 [引數 ...])`（17.2、17.4、25.1）

```skill
plug = axlDllOpen("my_math")
fn = axlDllSym(plug "addNumbers")
println(axlDllCall(fn 3 4.5))
```

### axlDllCallList

axlDllCall 的清單版，引數收在一個清單裡，最多 512 個；回傳規則相同。

`axlDllCallList(外掛函式 引數清單或 nil)`（17.2、17.4、25.1）

```skill
plug = axlDllOpen("my_math")
fn = axlDllSym(plug "sumAll")
println(axlDllCallList(fn list(1.0 2.0 3.5)))
```

### axlDllClose

關閉外掛，從中取得的函式隨之失效。成功回傳 t，handle 無效回傳 nil。為了效能，平常不必主動關閉。

`axlDllClose(外掛 handle)`（17.2、17.4、25.1）

```skill
plug = axlDllOpen("my_math")
when(plug axlDllClose(plug))
```

### axlDllDump

除錯用，列出目前已載入的外掛 handle，一個都沒有時回傳 nil。

`axlDllDump()`（17.2、17.4、25.1）

```skill
foreach(p axlDllDump() println(p->name))
```

### axlDllOpen

載入依 axl 外掛規格編譯的 DLL 並回傳 handle，失敗回傳 nil。名稱不帶路徑時，會到 AXLPLUGINPATH 指定的目錄找。

`axlDllOpen(DLL 名稱)`（17.2、17.4、25.1）

```skill
plug = axlDllOpen("my_tools")
unless(plug println("my_tools is not in AXLPLUGINPATH"))
```

### axlDllSym

從已開啟的外掛取出一個匯出函式，交給 axlDllCall 呼叫；DLL 裡沒有這個函式則回傳 nil。

`axlDllSym(外掛 handle 函式名稱)`（17.2、17.4、25.1）

```skill
plug = axlDllOpen("my_tools")
fn = axlDllSym(plug "checkBoard")
unless(fn println("checkBoard is not exported"))
```

### axlDMBrowsePath

開啟檔案選取視窗，依 Allegro 路徑變數（如 SCRIPTPATH）列檔。回傳完整路徑，取消則 nil；類型名稱見 fileops.txt。

`axlDMBrowsePath(檔案類型 [標題] [說明標籤])`（17.2、17.4、25.1）

```skill
scr = axlDMBrowsePath("ALLEGRO_SCRIPT" "Choose a replay script")
when(scr println(scr))
```

### axlDMClose

關閉以 axlDMOpenFile 或 axlDMOpenLog 開啟的檔案，回傳 t 或 nil。

`axlDMClose(檔案 port)`（17.2、17.4、25.1）

```skill
p = axlDMOpenFile("TEMP" "lengths.csv" "w")
when(p fprintf(p "net,length\n") axlDMClose(p))
```

### axlDMDirectoryBrowse

開啟資料夾選取視窗，等使用者選好才繼續執行。回傳選取的目錄，取消則 nil。

`axlDMDirectoryBrowse(起始目錄 供寫入 t/nil [?helpTag 說明標籤] [?title 標題])`（17.2、17.4、25.1）

```skill
outDir = axlDMDirectoryBrowse("./gerber" t ?title "Output folder")
when(outDir printf("writing to %s\n" outDir))
```

### axlDMFileBrowse

開啟檔案選取視窗，只回傳選到的檔名而不開檔，取消則 nil；-nograph 下不開視窗，直接回 nil（17.4 實測）。類型給 nil 時，用 ?optFilters 自訂篩選。

`axlDMFileBrowse(檔案類型或 nil 供寫入 t/nil [?defaultName 預設檔名] [?helpTag 說明標籤] [?directorySet t/nil] [?noDirectoryButton t/nil] [?mainFile t/nil] [?noSticky t/nil] [?title 標題] [?optFilters "說明|*.txt|"])`（17.2、17.4、25.1）

```skill
csv = axlDMFileBrowse(nil nil ?title "Load pin table" ?optFilters "CSV tables|*.csv|")
when(csv println(csv))
```

### axlDMFileError

取得最近一次 axlDM 函式失敗的原因，沒有則 nil。再呼叫別的 axlDM 函式就會被蓋掉，要馬上讀。

`axlDMFileError()`（17.2、17.4、25.1）

```skill
p = axlDMOpenFile("ALLEGRO_REPORT" "summary" "r")
if(p axlDMClose(p) println(axlDMFileError()))
```

### axlDMFileParts

拆解檔名，回傳 (目錄 主檔名 含副檔名的檔名 副檔名)；沒寫路徑時，目錄為目前工作目錄。

`axlDMFileParts(檔名或完整路徑)`（17.2、17.4、25.1）

```skill
parts = axlDMFileParts("out/rev_b/main.brd")
printf("dir=%s base=%s\n" car(parts) cadr(parts))
```

### axlDMFindFile

依 fileops.txt 的類型補上副檔名並搜尋路徑，回傳完整檔名，找不到則 nil。

`axlDMFindFile(檔案類型 檔名 "r" 或 "w" 或 "wf" [屬性字串])`（17.2、17.4、25.1）

```skill
path = axlDMFindFile("ALLEGRO_SCRIPT" "cleanup" "r")
if(path println(path) println("cleanup.scr not found"))
```

### axlDMGetFile

用法同 axlDMFindFile，差別是找不到檔案時會跳出錯誤訊息。回傳完整檔名或 nil。

`axlDMGetFile(檔案類型 檔名 "r" 或 "w" 或 "wf" [屬性字串])`（17.2、17.4、25.1）

```skill
tech = axlDMGetFile("CONSMGR_TECHNOLOGY_FILE" "stack8" "r")
when(tech printf("using %s\n" tech))
```

### axlDMLibraryFileNames

列出某類型在搜尋路徑上的所有檔案，同名只取最先找到的。例如 "ALLEGRO_PACKAGE_DB" 是 psm，其他類型見 fileops.txt。

`axlDMLibraryFileNames(檔案類型)`（17.2、17.4、25.1）

```skill
pads = axlDMLibraryFileNames("ALLEGRO_PADSTACK_DB")
printf("%d padstacks available\n" length(pads))
```

### axlDMOpenFile

依 Allegro 慣例補副檔名、找路徑並開檔，回傳 port 或 nil。模式可加 f（立即寫出）或 b（二進位）。副檔名自訂時類型用 "TEMP"。

`axlDMOpenFile(檔案類型 檔名 "r" 或 "w" 或 "a")`（17.2、17.4、25.1）

```skill
p = axlDMOpenFile("ALLEGRO_REPORT" "via_count" "w")
fprintf(p "vias: %d\n" 128)
axlDMClose(p)
```

### axlDMOpenLog

開啟寫入用的記錄檔，檔名為程式名稱加上 .log。回傳 port，開檔失敗則 nil。

`axlDMOpenLog(程式名稱)`（17.2、17.4、25.1）

```skill
logPort = axlDMOpenLog("via_audit")
when(logPort fprintf(logPort "check started\n") axlDMClose(logPort))
```

### axlEmail

從 Allegro 寄出一封電子郵件，多個地址用分號隔開。成功回傳 t，失敗回傳 nil。

`axlEmail(收件者 副本/nil 主旨 內文)`（17.2、17.4、25.1）

```skill
to = getShellEnvVar("TEAM_MAIL")
when(to axlEmail(to nil "Rev B status" "Routing is finished."))
```

### axlExtractMap

依 extract 視圖檔的條件篩物件。沒給函式就回傳 dbid 清單；有給則逐一呼叫 (dbid 資料)，函式傳回 nil 會中止。

`axlExtractMap(視圖檔 [處理函式] [使用者資料])`（17.2、17.4、25.1）

```skill
procedure(abTally(id box) box->n = box->n + 1 t)
box = list(nil 'n 0)
axlExtractMap("smd_pins_view" 'abTally box)
```

### axlExtractToFile

在 Allegro 內執行 extract，把目前設計的資料寫成文字檔，最多 24 個。成功回傳 t，失敗回傳 nil，原因看 extract 的 log。

`axlExtractToFile(視圖檔 輸出檔或清單 [選項清單 "crosshatch"/"ok"/"short"/"quiet"/"mcm"])`（17.2、17.4、25.1）

```skill
axlExtractToFile("net_view" list("nets_out")
  list("quiet" "ok"))
```

### axlGetAlias

查指令別名或功能鍵對應的指令字串，沒有設定傳回 nil。參數給 nil 時改為列出所有別名的名稱。

`axlGetAlias(別名) 或 axlGetAlias(nil)`（17.2、17.4、25.1）

```skill
foreach(k axlGetAlias(nil)
    printf("%s -> %L\n" k axlGetAlias(k)))
```

### axlGetFunckey

查某個 funckey 綁定的指令字串，沒綁定傳回 nil。參數給 nil 時列出所有已設定的按鍵。

`axlGetFunckey(按鍵名) 或 axlGetFunckey(nil)`（17.2、17.4、25.1）

```skill
cmd = axlGetFunckey("r")
unless(cmd printf("key r is free\n"))
```

### axlGetVariable

讀取 Allegro 環境變數，傳回字串，未設定為 nil，名稱不分大小寫。給 nil 列出所有已設定的變數。

`axlGetVariable(變數名) 或 axlGetVariable(nil)`（17.2、17.4、25.1）

```skill
ed = axlGetVariable("autosave_time")
printf("autosave every %s min\n" if(ed ed "default"))
```

### axlGetVariableList

讀取環境變數，路徑類變數會拆成字串清單，含空白的資料夾也不會斷錯；單值變數則傳回字串。未設定為 nil。

`axlGetVariableList(變數名) 或 axlGetVariableList(nil)`（17.2、17.4、25.1）

```skill
foreach(dir axlGetVariableList("padpath")
    printf("%s %L\n" dir isDir(dir)))
```

### axlIsProtectAlias

查別名或功能鍵有沒有鎖成唯讀，鎖住回傳 t；沒鎖或根本沒定義則為 nil。

`axlIsProtectAlias(別名)`（17.2、17.4、25.1）

```skill
foreach(k '("F2" "F8" "~N")
  printf("%s %L\n" k axlIsProtectAlias(k)))
```

### axlLogHeader

替已開啟的紀錄檔寫上標準表頭，內容有標題、圖檔名、軟體版本與時間。成功回傳 t。

`axlLogHeader(檔案 port 標題 [行首前綴])`（17.2、17.4、25.1）

```skill
port = outfile("./net_check.log" "w")
axlLogHeader(port "Net check" "#")
close(port)
```

### axlOSBackSlash

把路徑裡的 / 換成 Windows 的 \，給只認反斜線的舊程式用；Linux 上原樣回傳。回傳字串或 nil。

`axlOSBackSlash(路徑)`（17.2、17.4、25.1）

```skill
dir = axlOSBackSlash("jobs/rev_b/gerber")
printf("folder: %s\n" dir)
```

### axlOSControl

查執行環境：CPU 數、是否 64 位元、主機名稱、實體記憶體（MB）等，目前都只能讀。給 nil 則列出可查的項目。

`axlOSControl('cpu|'is64exe|'is64os|'isWindows|'hostname|'physicalMemory [新值]) 或 axlOSControl(nil)`（17.2、17.4、25.1）

```skill
when(axlOSControl('isWindows)
  printf("%s has %d MB RAM\n" axlOSControl('hostname) axlOSControl('physicalMemory)))
```

### axlOSExit

直接結束整個程式，把結束碼交給作業系統，不會再回到 SKILL。設計不會存檔，要保留的修改得先自己存。

`axlOSExit(結束碼)，慣例是 0 成功、1 有警告、2 錯誤`（17.2、17.4、25.1）

```skill
; 批次腳本的最後一步：先存檔再離開
ok = axlSaveDesign(?design "panel_out" ?noConfirm t)
axlOSExit(if(ok 0 2))
```

### axlOSFileCopy

跨平台複製檔案，路徑要寫完整；第三個引數給 t 會接在目的檔後面。成功回傳 t，失敗 nil。

`axlOSFileCopy(來源檔 目的檔 是否附加)`（17.2、17.4、25.1）

```skill
dir = getWorkingDir()
ok = axlOSFileCopy(strcat(dir "/notes.txt") strcat(dir "/all_notes.txt") t)
printf("append: %L\n" ok)
```

### axlOSFileMove

跨平台搬移檔案或改檔名，兩個路徑都要寫完整。成功回傳 t，失敗 nil。

`axlOSFileMove(來源檔 目的檔)`（17.2、17.4、25.1）

```skill
dir = getWorkingDir()
if(axlOSFileMove(strcat(dir "/out.csv") strcat(dir "/out_old.csv"))
  then printf("archived\n")
  else printf("move failed\n"))
```

### axlOSNtp

向 NTP 伺服器問時間：t 回傳本地時區的時間字串，nil 回傳 Unix 秒數，'name 回傳預設伺服器名。連不上時回傳 nil。

`axlOSNtp('name | t | nil 伺服器名|nil)`（17.2、17.4、25.1）

```skill
secs = axlOSNtp(nil "time.example.com")
unless(secs printf("no answer from NTP server\n"))
```

### axlOSSlash

把路徑裡的 \ 換成 /，方便在 SKILL 裡組字串；Linux 上不做更動。回傳字串或 nil。

`axlOSSlash(路徑)`（17.2、17.4、25.1）

```skill
root = axlOSSlash(getShellEnvVar("USERPROFILE"))
cfg = strcat(root "/setup.txt")
```

### axlProtectAlias

把已存在的別名或功能鍵鎖成唯讀，給 nil 則解鎖。成功回傳 t，別名未定義等情況回傳 nil。

`axlProtectAlias(別名 t|nil)`（17.2、17.4、25.1）

```skill
axlSetAlias("F9" "zoom fit")
axlProtectAlias("F9" t)
```

### axlReadOnlyVariable

鎖定或解鎖環境變數，不給第二個引數則查目前是否唯讀；只給 nil 會列出所有唯讀變數。回傳 t 或 nil。

`axlReadOnlyVariable(變數名 [t|nil]) 或 axlReadOnlyVariable(nil)`（17.2、17.4、25.1）

```skill
unless(axlReadOnlyVariable("padpath")
  axlReadOnlyVariable("padpath" t))
```

### axlSetAlias

設定本次執行期間的指令別名或快速鍵，如 F5、SF5（Shift）、~G（Ctrl），nil 則取消。成功回傳 t，別名唯讀等情況為 nil。

`axlSetAlias(別名 指令字串|nil)`（17.2、17.4、25.1）

```skill
axlSetAlias("SF5" "zoom fit")
axlSetAlias("~G" nil)
```

### axlSetFunckey

把英數按鍵綁成不必按 Enter 的快捷鍵，只在這次執行期間有效；給 nil 解除，成功傳回 t。

`axlSetFunckey(按鍵 指令字串或 nil)`（17.2、17.4、25.1）

```skill
axlSetFunckey("w" "add connect")
axlSetFunckey("q" nil)
```

### axlTempDirectory

查暫存檔該放哪個資料夾，可用環境變數 TEMPDIR 改位置。回傳路徑字串，沒有則為 nil。

`axlTempDirectory()`（17.2、17.4、25.1）

```skill
dir = axlTempDirectory()
when(dir rptPath = strcat(dir "/net_report.txt"))
```

### axlTempFile

要一個不會撞名的暫存檔名，預設放系統暫存區，傳 t 改放工作目錄。用完要以 axlTempFileRemove 清掉。

`axlTempFile([是否放工作目錄])`（17.2、17.4、25.1）

```skill
tmp = axlTempFile()
port = outfile(tmp)
when(port fprintf(port "scratch data") close(port) axlTempFileRemove(tmp))
```

### axlTempFileRemove

刪掉暫存檔並釋出檔名。一般檔案也刪得掉，傳入前先確認路徑。固定回傳 t。

`axlTempFileRemove(檔名)`（17.2、17.4、25.1）

```skill
bigFile = axlTempFile(t)
axlTempFileRemove(bigFile)
```

### axlUnsetVariable

清掉一個 Allegro 環境變數，之後用 axlGetVariable 讀到的是 nil。不會寫回 env 檔。

`axlUnsetVariable(變數名稱)`（17.2、17.4、25.1）

```skill
axlUnsetVariable("noconfirm")
unless(axlGetVariable("noconfirm") axlMsgPut("Confirm dialogs are on"))
```

### axlUnsetVariableFile

清掉環境變數，並同時改寫使用者的 env 檔；每次都會寫磁碟，別放在迴圈裡。固定回傳 t。

`axlUnsetVariableFile(變數名稱)`（17.2、17.4、25.1）

```skill
when(axlUIYesNo("Drop the saved padpath setting?" nil 'no)
  axlUnsetVariableFile("padpath"))
```

### axlVersion

查程式版本、名稱、授權產品與作業系統；is 開頭的選項回傳 t 或 nil，'toolbox 則是 'orcad、'allegro 或 nil。不給選項會列出可用選項。

`axlVersion(['version/'fullVersion/'release/'programName/'displayName/'isWindows/'toolbox/'symphony/...])`（17.2、17.4、25.1）

```skill
printf("%s, build %s\n" axlVersion('displayName) axlVersion('fullVersion))
when(axlVersion('version) >= 17.4 axlMsgPut("17.4 or newer"))
```

### axlVersionIdGet

取得以秒計的目前時間（整數），和設計檔的 VERSION_ID 是同一種數值，也可拿來計時。

`axlVersionIdGet()`（17.2、17.4、25.1）

```skill
t0 = axlVersionIdGet()
netCount = length(axlDBGetDesign()->nets)
printf("Elapsed: %d s\n" axlVersionIdGet() - t0)
```

### axlVersionIdPrint

把 VERSION_ID 或 axlVersionIdGet 的秒數換成看得懂的日期時間字串，失敗為 nil。

`axlVersionIdPrint(時間值)`（17.2、17.4、25.1）

```skill
printf("Now: %s\n" axlVersionIdPrint(axlVersionIdGet()))
```

### axlWriteDeviceFile

把元件定義匯出成第三方網表用的 device 檔，檔名是小寫的 device type 加 .txt，會蓋掉舊檔。成功回傳 t，失敗為 nil。

`axlWriteDeviceFile(元件定義 [輸出資料夾])`（17.2、17.4、25.1）

```skill
part = axlDBFindByName('refdes "C14")
when(part axlWriteDeviceFile(part->compdef "./devices"))
```

### axlWritePackageFile

把一個符號定義匯出成 dra、psm 與所用的 padstack 檔，會蓋掉同名檔。成功回傳 t，失敗為 nil。

`axlWritePackageFile(符號定義 [輸出資料夾])`（17.2、17.4、25.1）

```skill
sdef = car(axlDBGetDesign()->symdefs)
unless(axlWritePackageFile(sdef "./symbols_out")
  axlMsgPut("Export failed, check the folder"))
```
