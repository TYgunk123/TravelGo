# TravelGo 台灣旅遊景點推薦網

以繁體中文介紹台灣景點的靜態網站，提供首頁推薦、依地區瀏覽與景點詳細資訊。網站使用 HTML、CSS 與原生 JavaScript，不需要安裝套件或建置流程。

## 功能

- 首頁隨機展示景點，並連結至各地區頁面。
- 提供北部、中部、南部、東部與離島景點列表。
- 景點詳細頁包含介紹、地址、Google 地圖連結及 YouTube 搜尋連結。
- 景點資料放在本機的 `spots.js`，不需要向 TDX API 請求授權或設定後端。
- 支援桌面與行動裝置版面。

## 專案檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 首頁與隨機景點推薦 |
| `north.html`、`central.html`、`south.html`、`east.html`、`islands.html` | 各地區景點列表 |
| `spot-detail.html` | 景點介紹、地圖連結與評論介面 |
| `spots.js` | 景點資料及共用篩選、查找、隨機排序函式 |
| `無圖片.png` | 景點圖片預設佔位圖 |

## 在本機預覽

建議使用本機 HTTP 伺服器預覽，避免瀏覽器對本機檔案模組或資源的限制。

1. 安裝 [Python](https://www.python.org/downloads/)（若尚未安裝）。
2. 在終端機切換至本專案資料夾，執行：

   ```powershell
   py -m http.server 8000
   ```

3. 開啟 <http://localhost:8000>。
4. 按 `Ctrl+C` 停止伺服器。

也可以直接用瀏覽器開啟 `index.html`。

## 新增或修改景點

編輯 `spots.js` 中的 `window.TRAVEL_SPOTS` 陣列。每筆資料需包含唯一的 `id`，並提供以下欄位：

```js
{
  id: "example-spot",
  region: "central",
  name: "景點名稱",
  city: "縣市",
  address: "景點地址",
  description: "列表上顯示的簡介",
  detail: "詳細介紹",
  image: "無圖片.png",
}
```

`region` 請使用 `north`、`central`、`south`、`east` 或 `islands`。圖片路徑以網站中的相對路徑指定。景點清單是精選的靜態資料，不會自動更新；出發前請向景點或主管機關確認開放時間、交通及管制資訊。

## 部署到 GitHub Pages

此專案是靜態網站，可使用 GitHub Pages 免費託管：

1. 將專案推送至 GitHub 儲存庫。
2. 開啟儲存庫的 **Settings → Pages**。
3. 在 **Build and deployment** 選擇 **Deploy from a branch**。
4. 選擇 `main` 分支及 `/(root)` 資料夾，然後按 **Save**。
5. 等待部署完成後，從 Pages 設定頁取得網站網址。

儲存庫首頁：[github.com/TYgunk123/TravelGo](https://github.com/TYgunk123/TravelGo)

## 評論功能注意事項

景點詳細頁的評論介面使用 Firebase Realtime Database。資料庫必須保持啟用，且 Firebase Authentication／Realtime Database 規則需正確設定，評論讀寫才能運作。若評論無法載入或送出，請至 Firebase Console 檢查專案狀態、資料庫及規則；不要將管理用密鑰或服務帳戶憑證提交至公開儲存庫。
