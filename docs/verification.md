# 驗證範圍

| 元件 | 驗證過的環境 |
|---|---|
| 讀寫通道 v1 | SPB 23.1／Allegro X APD，SPB 17.4／APD+（live `.mcm` session） |
| 讀寫通道 v2 | SPB 17.4：headless 與 live session，包含使用者資料夾、單一擁有者與 `design` |
| 讀寫通道 v2，25.1 | 只在 25.1 S050 headless 確認過能載入、武裝並回應一次請求，沒有做其他驗證 |
| 讀寫通道 v2，17.2 | 使用者資料夾、單一擁有者與 `design` 的改版沒有在 17.2 上重測 |
| qtform | SPB 17.4 |
| 啟動對話框偵測 | SPB 17.4-2019 S024（Qt 對話框，用 OCR）；SPB 17.2-2016 S083（`#32770` 對話框，讀控制項，只處理 SPMHDB-212） |
| v2 在 23.1，qtform 在 23.1、25.1 | 未驗證 |

只要兩邊用的是同一個 IO 目錄，新舊版可以交叉使用：新的 Python 配 v1 SKILL、舊的 Python 配 v2 SKILL 都能運作。預設的 IO 目錄換過位置，從 IO 目錄還在 `C:\SPB_Data\ccbridge` 的舊版升級時，兩邊要一起換。細節見 [bridge-v2.md](bridge-v2.md) 的「新舊交叉」。
