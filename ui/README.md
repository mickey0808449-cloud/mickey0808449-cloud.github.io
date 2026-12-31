# jen-ui v1

在頁面自己的樣式之前加入共用樣式表。

```html
<link rel="stylesheet" href="https://mickey0808449-cloud.github.io/ui/jen-ui.css?v=1">
```

預設不設 data-theme，跟隨系統。強制淺色用 `<html data-theme="light">`，深色用 `<html data-theme="dark">`。切回跟系統時移除屬性。各頁沿用自己的儲存鍵，在 head 內先讀取並套用，避免閃白。信用卡頁使用 ct-theme，展示頁使用 demo-theme。

目前接入七頁：信用卡登錄追蹤（card-tracker/Index.html）、家帳（home-ledger/index.html）、歌單（jen-knowledge/songbook/index.html）、婆婆麻將（mahjong-ledger/Index.html）、機票雷達後台（flight-radar/src/admin.html，內嵌複本）、AI 額度看板（ai-quota-dashboard/index.html）、投資儀表板（price-tracking/儀表板.html，寬 1280、預設深色、芫荽字體為刻意例外）。可在 [展示頁](demo.html) 切換主題核對樣式。

改版時更新檔頭版本、日期與對比表，把網址的 `?v=N` 加一，展示頁與各引用頁同步更新。查詢參數用於更新快取。機票雷達後台受 CSP 限制，每次改版都要把含版本註解的完整 CSS 重新複製進 admin.html 的 style。

## 修正紀錄
- 2026-12-31 v1 小修（不換版號）：`.ju-btn/.ju-chip/.ju-seg button` 補 `display:inline-flex; align-items:center; justify-content:center; text-decoration:none`，修 `<a class="ju-btn">` 破版。機票雷達內嵌複本同步。
