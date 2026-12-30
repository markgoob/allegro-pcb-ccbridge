# 運作方式

Claude Code 透過 MCP 呼叫 `allegro_eval`，SKILL 就在你開著的那個 Allegro session、那塊板子上執行，回傳值與 `printf` 輸出原路送回來。角色等同 Claude in Chrome 對 Chrome。

下圖是一次請求從送出到收回的順序，四個編號和 README 首圖相同。

![一次請求的時序：client 寫入 req.il，Allegro 改名取得並執行，先寫 resp.txt 再寫 resp.done，client 核對 seq 後收下](img/request-sequence.svg)

1. client 把 SKILL 包成請求，先過 [`req_check`](req-check.md) 檢查，再原子寫入 `req.il`。
2. Allegro 裡的 `ccbridge.il` 每 700 ms 輪詢一次。同一時間只有持有 `owner.lock` 的那個 Allegro 會輪詢，它看到 `req.il` 就改名成 `run-<session>-<n>.il` 取得，然後用 `load()` 執行，外面包一層 `errset`。
3. 結果寫進 `resp.txt`，最後才寫 `resp.done`。
4. client 看到 `resp.done`，而且 seq 完全相符，才收下回應。

整條管道只用官方提供的東西：隨 SPB 出貨的 `allegro_sendcmd.exe`、console 的 SKILL 環境與 `load()`、一般檔案。其中 `allegro_sendcmd.exe` 也會被呼叫，但只用來加速。它不管 Allegro 有沒有處理都 exit 0，所以送達靠的是輪詢器：它不依賴 sendcmd，前提是輪詢器已武裝、Allegro 正在處理視窗訊息、busy 沒有卡住，而且 client 逾時前沒有撤回請求，見 [deploy.md](deploy.md) 的「傳輸契約」。

先改名取得、再執行，是 v2（2026-09-19 起）的核心。請求執行途中出錯或檔案刪不掉，輪詢都不會停。v1 會，所以那時一個出錯的請求就能讓之後所有請求逾時。協定與判定的完整說明見 [bridge-v2.md](bridge-v2.md)。
