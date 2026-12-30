# 操作範例

MCP server 註冊好、Allegro 開著板子之後，直接用自然語言交代工作。下面四個請求都實際跑過，用的是公開的板子或公開的資料手冊，截圖拍的是執行結果，不是對話畫面。拍攝時，Claude Code 是用 `allegro_eval.py` 把 SKILL 送進 Allegro；它和 MCP 工具 `allegro_eval` 用的是同一個 `evaluate()`。每個範例下方的摘要都經過整理。

## 「幫我檢查 DFM 規則是否符合此 xlsx 的規範」

板子是 [ESP32-PICO-D4 範例板](esp32.md)的複本。它是 17.2 的板，用 17.4 開啟時只在記憶體中升版，沒有存檔。xlsx 是照嘉立創雙層板的公開製程能力（[製程能力頁](https://www.jlc.com/portal/vtechnology.html)，2026-12-02 查閱）做的示範檔。Claude 先讀出 Constraint Manager 裡每個 constraint set 在 TOP、BOTTOM 的最小值，再讀出板上每種 via 的鑽孔與焊墊尺寸，逐條對照：

| 項目 | 嘉立創下限 | 板上的值 | 結果 |
|---|---|---|---|
| 最小線寬 | 4 mil | 4 mil（DEFAULT） | 符合 |
| 最小線距 | 4 mil | 8 mil | 符合 |
| via 鑽孔 | 0.20 mm | 0.20 mm（VIA8_18） | 符合，等於下限 |
| via 焊墊 | 0.45 mm | 0.45 mm（VIA8_18） | 符合，等於下限 |
| via 孔邊到孔邊 | 8 mil | 8 mil | 符合（只比規則值） |
| via 到線 | 8 mil | 6 mil（USBC_GAP 間距集） | 不符合：規則允許比下限更近，實際距離沒有量 |
| PTH 到線 | 11 mil | 14 mil | 符合 |
| 焊墊到線 | 4 mil | 6 mil | 符合 |
| 銅到板邊 | 8 mil | — | 未檢查 |
| 絲印到露銅 | 0.15 mm | — | 未檢查（Gerber 的量測見 [ESP32 範例板](esp32.md)） |

這塊板當初大致照嘉立創的規則設定，所以多數項目符合。比對也找出一個例外：USBC_GAP 間距集的 via 到線是 6 mil，比下限的 8 mil 近。

![Constraint Manager 的 Physical 工作表：DEFAULT、PWR、PWR10、RF50、USB90 五個 physical constraint set 的最小線寬與頸縮寬度](img/examples/dfm-check.png)

## 「協助建立 EFM32G230F128-QFN64 的 dra 封裝」

資料來源是 Silicon Labs 官網的 [EFM32G Data Sheet](https://www.silabs.com/documents/public/data-sheets/efm32g-datasheet.pdf) Rev. 2.20。Claude 從 QFN64 封裝那一章取本體尺寸、建議焊墊、防焊與鋼板開口的數字，再從 EFM32G230 的腳位圖確認腳序：1 腳在左上角，逆時針編到 64 腳，中央的散熱焊墊是 0 腳（VSS）。接著照 cookbook 的 `padstack`、`symbol` 主題寫 SKILL，在 Allegro 17.4 以 headless 模式建立 padstack 與 package symbol，產出 `.dra`、`.psm` 和兩個 `.pad`。

- 訊號焊墊 0.85 × 0.30 mm，腳距 0.50 mm，相對兩排焊墊的中心距 8.90 mm。
- 散熱焊墊 7.20 mm 見方，鋼板開成 4 個 2.70 mm 見方的開口；`PACKAGE_HEIGHT_MAX` 依手冊設為 0.90 mm。
- 第一次建立時，散熱焊墊寫成長寬相等的 `RECTANGLE`，Allegro 回報 `Illegal figure size`，這個 padstack 和 0 腳都沒有建出來。改用 `SQUARE` 重建之後，存檔時 DRC 為 0。
- 建好後以唯讀模式重開，讀回 65 支腳的座標、方向與各層焊墊尺寸，以及本體外框、鋼板開口和高度屬性，和資料手冊的數字逐項比對，全部一致。
- Place bound 的範圍、絲印標記和 REF 的位置是 Claude 自己定的，不是手冊上的數字。

![新建的 EFM32G230F128 QFN64 封裝：四邊各 16 個焊墊，中央散熱焊墊上有 2 × 2 的鋼板開口，左上角是 1 腳標記；0.50 mm 腳距放不下兩位數腳號，畫面隱藏了腳號](img/examples/qfn64-footprint.png)

## 「使用 PowerDC 模擬下圖電源表」

![電源表：3V3 由 U1 DC-DC 輸出，供給 ESP32-PICO-D4 0.5 A 與 CH340C 20 mA，合計 0.52 A，判定 ±5%](img/examples/power-table.png)

這張表整理的是 ESP32 範例那次 PowerDC 批次執行的輸入條件。Claude 照 cookbook 的 `pdn` 主題，用 17.2 附帶的 Sigrity PowerDC 以 `-b -tcl` 批次跑靜態 IR drop，結果是 PowerDC 自己畫的電壓分布。下圖取自那次執行，這次沒有重跑；完整說明見 [ESP32 範例板](esp32.md)的 IR drop。

![VDD33A 上層的電壓分布：R5 到 ESP32 七支電源腳，3.2064 到 3.2639 V](img/esp32/ir-vdd33a.png)

## 「提供 L06 Layer 的佈線建議」

板子是 Cadence 隨附的 `Cadence_Demo.brd` 的複本，共 6 層導體：TOP、GND、INNER1、INNER2、POWER、BOTTOM。這塊板沒有叫 L06 的層，從上往下數第 6 層導體是 BOTTOM，所以實際送出的請求是「提供 BOTTOM 層的佈線建議」。Claude 讀了 BOTTOM 層每段走線的長度與位置，再和其他層的走線量比較，整理出下面幾點。這些建議沒有實際拉線驗證。

- BOTTOM 層有 779 段走線，約 76% 集中在 x 4～62 mm、y 5～120 mm 這一區；同一塊板的 INNER1、INNER2 只有 215、185 段。
- 這一區的長訊號線，例如 `MEMORY.CTRL.RCS3`（在 BOTTOM 上 74.6 mm），可以考慮改走內層，先確認阻抗與參考平面。
- 地網路 `0` 與 `VCC` 在 BOTTOM 上分別走了 364 mm 與 143 mm。這塊板有 GND（第 2 層）與 POWER（第 5 層）兩個平面，電源與地可以多用 via 接到平面。
- 差動對 `STDA_SSRX±` 與 `D±` 走在 BOTTOM，緊鄰的是 POWER 平面。要確認參考平面連續，並在 Constraint Manager 檢查差動對的長度匹配。
