# 富邦雙十字保障圖產生器｜團隊網站與自動抓新商品套件

## 1. 檔案說明
- `index.html`：雙十字產生器主網頁（含夥伴模式、管理員待審核區、PPTX / PNG 匯出）
- `products.json`：全團隊共用的商品規則庫（網頁打開時自動讀取）
- `scripts/fetch_fubon_products.py`：自動抓取富邦官網商品與 `extra_urls.txt` 停售商品，並透過 Gemini API 解析成雙十字規則（預設標記為 `pending` 待審核）
- `extra_urls.txt`：可貼上想補進來的停售商品或保發中心條款 PDF 網址
- `.github/workflows/sync_fubon_products.yml`：GitHub Actions 每週自動執行腳本

## 2. 上線到 GitHub Pages（免費網域）
1. 在 GitHub 建立一個新 Repository，把本資料夾內**所有檔案**上傳（包含 `.github` 隱藏資料夾）。
2. 到 Repository 的 **Settings → Pages → Source** 選擇 `Deploy from a branch`（`main` / root），儲存後即可取得團隊專屬網址。
3. 若要啟用自動抓取新商品：到 **Settings → Secrets and variables → Actions → New repository secret**，新增名稱為 `GEMINI_API_KEY` 的金鑰。
4. 之後系統每週會自動抓新商品（也可到 **Actions** 頁面手動點擊 `Run workflow` 立即執行）。

## 3. 管理員日常審核流程（確保數字 100% 準確）
1. 打開團隊網址，點右上角 **「管理員登入」**（密碼：`0920301927`）。
2. 若有新抓到的商品，上方會出現黃色 **「新商品待審核區」**（夥伴模式下完全看不到）。
3. 點 **「檢查/編輯」** 核對 AI 換算的倍數無誤後，按 **「核准上線」**。
4. 點管理員列上的 **「匯出 products.json」**，覆蓋上傳回 GitHub 的 `products.json`，所有夥伴重新整理頁面就會同步看到新商品。
