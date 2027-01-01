# 每日 Chrome 擴充推薦（GitHub Pages 靜態站）

- `index.html`：頁面本體（CSS/JS 內嵌），用 JS 讀 `data.json` 渲染。
- `data.json`：推薦資料。每天新增一筆到 `items` 陣列（依日期由舊到新），並更新 `updatedAt`。
- `covers/`：每支擴充的封面圖（Chrome 商店官方截圖，800px 寬 JPG）。

## 每日新增一筆

`items` 每筆欄位：`date`、`name`、`category`、`stars`（數字）、`ratingsLabel`（如 "5K 則評價"）、`usersLabel`（如 "約 200 萬使用者"）、`description`（一句話）、`detail`（詳細說明，段落間空一行）、`reason`（推薦理由，可為 null）、`storeUrl`、`cover`（如 "covers/2027-01-02-xxx.jpg"）。

封面圖取得方式：抓該擴充 Chrome 商店頁面 HTML，找 `lh3.googleusercontent.com/<id>` 中不帶 `=s60`／`=s275` 後綴的圖片 id，逐一下載 `https://lh3.googleusercontent.com/<id>=s1280`，尺寸 1280x800（或 640x400）者即官方截圖；轉 JPG、寬 800px 存入 `covers/`，檔名 `日期-名稱slug.jpg`。抓不到截圖時改用商店頁 `og:image` 官方圖示。

頁面功能：最新一支置頂、分類篩選、搜尋名稱、依日期/星數排序、詳細說明展開、手機單欄電腦三欄。
