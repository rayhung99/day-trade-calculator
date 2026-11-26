# 股票當沖計算機 v2

複製自 NAS 上的當沖計算機（day-trade-ca），功能完全相同，單一 `index.html`（CSS、JS 都包在裡面），方便直接丟上 GitHub Pages。

## 和舊版的差別

- 橫向（手機橫拿）版面修正：舊版在寬度超過 820px 就切成左右兩欄，手機橫拿時高度不夠，表格會被擠得很窄；新版改成只有「寬又高」時才用兩欄，手機橫拿時改成表單三欄並排、表格全寬顯示，表頭固定方便捲動。
- 加入 SEO：標題、描述、關鍵字、Open Graph、JSON-LD 結構化資料，以及一段計算方式說明，方便搜尋引擎理解這個頁面。
- 舊版檔案沒有動到。

## 放上 GitHub Pages

1. 在 GitHub 開一個新的公開 repo（例如 `day-trade-calculator`）。
2. 把 `index.html` 上傳到 repo 根目錄。
3. repo → Settings → Pages → Build and deployment → Source 選「Deploy from a branch」→ Branch 選 `main`、資料夾選 `/ (root)` → Save。
4. 等幾分鐘，網址會是 `https://rayhung99.github.io/day-trade-calculator/`。
5. `canonical` 與 `og:url` 已經填好（`https://rayhung99.github.io/day-trade-calculator/`），不用再改。
6. （可選）到 Google Search Console 提交網址，加快被搜尋到。

## 注意

- 計算邏輯與舊版完全相同：手續費 0.1425%、單筆最低 20 元；當沖證交稅 0.15%，一般 0.3%；預設張數 1、折扣 5.5。
- 結果僅供試算參考，不是投資建議。
