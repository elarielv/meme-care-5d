# 咩咩照顧手冊：GitHub Pages 上線步驟

## 檔案
- `index.html`：網頁本體（單一檔案，咩咩的圖片已內嵌）
- `apple-touch-icon.png`：手機「加到主畫面」時的圖示，也是網頁小圖示
- `README.md`：這份說明（不用上傳也可以）

## 上線（在 GitHub 網頁上操作，約 5 分鐘）
1. 登入 GitHub，右上角 **＋ → New repository**。
2. **Repository name** 取一個不容易被猜到的名字，例如 `meme-care-7k2x`。
   選 **Public**（GitHub 免費帳號只有公開倉庫能用 Pages）。不用勾選 README。按 **Create repository**。
3. 進到新倉庫，點 **uploading an existing file**（或 Add file → Upload files），把 `index.html` 和 `apple-touch-icon.png` 拖進去，按 **Commit changes**。
4. 到 **Settings → Pages → Build and deployment**：Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**。
5. 等 1～2 分鐘，Pages 頁面上方會出現網址：
   `https://你的帳號.github.io/倉庫名稱/`
6. 用手機打開確認，再把網址傳給二姊。

## 手機加到主畫面（建議）
- iPhone：Safari → 分享 → 加入主畫面
- Android：Chrome 選單 → 加到主畫面

## 使用說明
- 頁首的日期是真實的今天（台北時間），12/6～12/11 打開會自動跳到當天。
- 12/6 以前打開，下方停在 12/6，並出現「目前看的是…」提示，這是正常的。
- 想預覽某一天的畫面：網址後面加 `?d=2026-12-07`（日期可改）。
- 勾選只存在各自手機的瀏覽器裡，不會同步；清除瀏覽器資料會消失。
- 字體：頁面向 Google Fonts 讀取「粉圓」圓體，沒有網路時會改用手機內建字體，版面不受影響。

## 隱私
- 知道網址的人都看得到。頁面內有動物醫院電話與照顧流程，沒有住址和密碼。
- 已加上 `noindex`，搜尋引擎不會收錄。
- 門鎖密碼等請口頭告知，不要寫進網頁。
- 照顧結束後想關閉：Settings → Pages → Unpublish，或直接刪除倉庫。

## 修改內容
在 GitHub 打開 `index.html` → 右上鉛筆圖示 → 修改 → Commit changes，1～2 分鐘後生效。
待辦文字在檔案下方 `<script>` 裡的 `DAYLIST`（白天）、`NIGHTLIST`（睡前）、`ICE`（小提醒）、`LEAVE`（離開前確認）。
