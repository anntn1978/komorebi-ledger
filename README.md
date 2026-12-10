# こもれび｜日常記帳

日式手帳風格的個人收支與存款目標工具。純前端、無付費 API、無伺服器資料庫。

## 專案版本

目前版本：**v1.0.0**（六分頁版）。原始專案 Git 備份包含初始提交與 `v1.0.0` 標籤；本 GitHub 儲存庫保留上傳及部署的提交紀錄。

## 六大分頁

1. 首頁總覽：本月收入、支出、結餘、累積存款進度與最近紀錄。
2. 新增記帳：收入／支出、日期、項目、類別與金額。
3. 帳本紀錄：關鍵字、收支類型、類別、日期區間篩選；修改與刪除。
4. 統計分析：近 6 個月收支長條圖、當月分類圓餅圖、每月結餘趨勢。
5. 存款目標：獨立管理目標金額、累積存款、達成率與差額。
6. 資料管理：JSON 完整備份、CSV 匯出、JSON／CSV 匯入。

## 隱私與資料保存

- 帳本只存放在使用者目前瀏覽器的 `localStorage`，不會傳送到 GitHub 或網站伺服器。
- 不同瀏覽器／裝置的資料互相獨立，不提供雲端同步。
- 清除瀏覽器網站資料可能造成帳本遺失，請定期從「資料管理」匯出 JSON 備份。
- 公開儲存庫只包含前端程式碼封裝，不包含個人帳本資料。

## 本機執行

解壓縮專案 ZIP，在專案資料夾執行：

```bash
py -m http.server 8000
```

再用瀏覽器開啟 `http://localhost:8000`。

## GitHub Pages 首次發布

本儲存庫包含自動部署工作流程：`.github/workflows/deploy-pages.yml`。網站檔案封裝分段保存在 `.github/archive/`，工作流程會先還原網站，再部署到 GitHub Pages。

首次發布請完成：

1. 開啟本儲存庫的 **Settings → Pages**。
2. 在 **Build and deployment → Source** 選擇 **GitHub Actions**。
3. 開啟 **Actions → Deploy Komorebi Ledger to GitHub Pages**。
4. 點選 **Run workflow**，分支選 `main`，再按一次 **Run workflow**。
5. 等待工作流程成功，於 Actions 的部署工作或 Pages 設定頁取得網站網址。

之後推送到 `main` 分支，工作流程會自動重新部署。

## 版本更新

每次功能更新請同步修改 `CHANGELOG.md`，並使用明確的提交訊息，例如 `feat: add recurring transaction`。正式版本請建立對應版本標籤，例如 `v1.0.1`。

## 授權

MIT License，詳見專案原始封裝中的 `LICENSE`。
