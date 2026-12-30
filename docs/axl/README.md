# axl 函式參考

873 個 `axl*` 函式的呼叫形式、簡短用途與範例。

這份參考是本專案依 17.2、17.4、25.1 安裝內附的說明自己整理、自己寫的，不是 Cadence 的文件，也沒有收錄它的原文。本專案的實測結果和官方說明不同時，以實測為準，並在條目裡註明。每個函式標的版本，是指哪幾版的安裝附有說明。

核對到什麼程度：

- 名稱：841 個在 17.4 S024 的 PCB Editor 裡確認存在。29 個只有 25.1 才有，只確認過 25.1 的程式檔裡有這些名稱。另外 3 個在 17.4 查不到，條目裡有註明。
- 參數：全部對照過安裝內附的說明，其中 769 個還比對過 17.4 回報的參數清單。
- 範例：814 個通過 17.4 的 SKILL 語法解析，其餘 59 個是之後才寫或改過的，只檢查過括號與參數數量。全部都沒有執行過。

有 8 個說明頁的標題，在 17.4 與 25.1 的程式檔裡都找不到同名的函式，所以沒有收錄：`axlBondFingerDelete`、`axlBondWireDelete`、`axlcreate`、`axlFormGridOption`、`axlIgnoreFixed`、`axlMXYMultAdd`、`axlNetsSched`、`axlPathSetLineLock`。執行中的 Allegro 還有一些官方沒有說明的 `axl*` 函式，也不在這裡。

要看完整的限制與注意事項，用 `allegro_doc` 讀你安裝的官方說明；要確認你那一版真的有這個函式，用 `allegro_api`（先照[安裝](../install.md)第 5 步建索引）。

| 類別 | 數量 |
|---|---|
| [設計、存檔與批次程式](design.md) | 45 |
| [選取、尋找與高亮](select.md) | 51 |
| [約束與規則（cset、class、region）](constraint.md) | 96 |
| [表單、視窗與 Qt 介面](form.md) | 148 |
| [形狀、多邊形與路徑](shape.md) | 52 |
| [焊墊、padstack 與零件符號](library.md) | 36 |
| [疊構、層與顏色顯示](layer.md) | 44 |
| [幾何、單位與座標](geometry.md) | 43 |
| [資料庫物件、屬性與群組](database.md) | 102 |
| [命令、互動輸入與訊息](interact.md) | 52 |
| [檔案、變數與外部程式](files.md) | 49 |
| [其他](system.md) | 155 |
