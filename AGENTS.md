# 給 AI 的專案說明（H5P × p5.js 萬用專案）

> 這個檔案是寫給 AI 看的（Copilot、Claude、ChatGPT…）。學生把它和提示一起貼給 AI，或讓 VS Code 裡的 AI 代理自動讀取。

## 專案結構

```
index.html        網頁入口；H5P 載入（老師寫好，載入流程不要改）
bridge.js         任何 H5P 題型 ⇄ p5.js 的橋樑（H5PBridge）
sketch.js         p5.js 畫布
style.css         外層版面
h5p-fix.css       H5P iframe 裡的樣式（customCss）
h5p-check.js      瀏覽器端函數庫檢查（不要改）
tools/h5p.mjs     Node 函數庫小幫手：check / fix / import / list（不要改）
h5p-player/       h5p-standalone 3.x 播放器（不要改）
lib/p5.min.js     p5.js（本機檔）
h5p/libraries/    Game Map 與地圖節點題型需要的 H5P 函數庫（不要改裡面的程式碼）
h5p/main/         目前唯一的 H5P 內容：Game Map 的 h5p.json + content/content.json + 圖片
```

## H5P 函數庫規則（最重要）

1. **函數庫只能從 .h5p 匯出檔取得**：用 Lumi 或 H5P 網站把內容「匯出 / 下載 .h5p」，裡面就含有需要的函數庫。不要自己寫、不要猜、不要從 CDN 抓函數庫程式碼。
2. **匯入方式**：`node tools/h5p.mjs import 檔名.h5p`（內容放到 h5p/main，新函數庫放到 h5p/libraries，已存在的略過，並自動修正 h5p.json）。沒有 Node 時：把 .h5p 改副檔名為 .zip 解壓縮，`h5p.json` 和 `content/` 放進 h5p/main，其他 `名稱-版本` 資料夾放進 h5p/libraries。
3. **資料夾名稱 = `機器名稱-主版本.次版本`**，例如 `H5P.MultiChoice-1.16`，必須和 h5p.json／content.json 寫的版本一模一樣。
4. **h5p.json 的 preloadedDependencies 必須列出 content.json 裡每一個 `"library": "X a.b"`**（包含題目裡面的子題目），否則出現 `Unable to find constructor for: X a.b`。`node tools/h5p.mjs fix` 會自動補。
5. **版本不同**：同一個主版本號可以改用已有的較新次版本（例如 1.27 → 1.28），`fix` 會同時修改 h5p.json 與 content.json；主版本號不同（1.x → 2.x）不能直接換，要重新匯入。
6. **librariesPath 一定是 `h5p/libraries`**（index.html 已設定）；h5pJsonPath 用完整網址，否則影片路徑會變成 `http://主機h5p/...`。
7. **影片、圖片、聲音放在 `h5p/main/content/` 裡，用相對路徑**（例如 `videos/lesson.mp4`），不要用外部網址。

## 錯誤訊息對照

| 錯誤訊息 | 原因 | 處理 |
|---|---|---|
| `Unexpected token '<'` | 讀 JSON 時拿到 404 網頁：路徑錯或檔案不存在 | 看檢查報告哪個檔案找不到 |
| `Unable to find constructor for: X a.b` | h5p.json 沒列 X，或 libraries 缺 X | `node tools/h5p.mjs fix`；還缺就匯入含 X 的 .h5p |
| `404 .../libraries/X-a.b/library.json` | 缺函數庫，或資料夾版本號不同 | `check` 會說是哪一種 |
| `Cannot read properties of undefined (reading 'getMaxScore')` | 子題目沒有建立成功（通常是上一列） | 先解決 Unable to find constructor |
| `Video format not supported` | 影片網址失效、路徑錯或格式不支援 | 影片放進 content/videos，提供 mp4 與 webm |

## bridge.js 的用法（p5.js 只用這些）

```js
H5PBridge.on("ready", info => {})   // { library, kind, title, pages }
H5PBridge.on("page",  p => {})      // { index, total, label }：換頁／章節／書籤／分支節點
H5PBridge.on("answer", r => {})     // { question, response, correct, score, max, type, id }
H5PBridge.on("time",  t => {})      // 互動影片 { now, duration }
H5PBridge.on("xapi",  st => {})     // 原始 xAPI
H5PBridge.goTo(i); H5PBridge.reset(); H5PBridge.showSolutions();
H5PBridge.score(); H5PBridge.records; H5PBridge.toCSV();
```

已支援換頁的題型：互動簡報（cp）、互動書（ib）、互動影片（iv）、分支情境（bs）、題組（qs）。其他題型 kind = "other"，只有作答事件。新增題型時，在 bridge.js 的 `attach()` 加一段，**不要改 index.html 的載入流程**。

## 回覆方式

- 先判斷問題屬於上面哪一種，再給修改。
- 只修改提示裡允許的檔案，給**完整檔案內容並註明檔名**。
- 需要學生執行指令時，寫出完整指令，並說明執行後要把什麼結果貼回來。
