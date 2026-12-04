# 方程式交通燈 PWA 部署檔案

## 上載到 GitHub Pages
將以下檔案及資料夾放到 GitHub repository 的網站根目錄（與 index.html 同一層）：
- index.html
- manifest.webmanifest
- service-worker.js
- icons/（整個資料夾）

GitHub Pages 網址應維持：
https://katherynechow.github.io/equation-traffic-light/

## iPhone 安裝
1. 用 Safari 開啟網站。
2. 點分享按鈕。
3. 選「加入主畫面」。
4. 如有「以網頁 App 方式開啟」選項，保持啟用。
5. 點「加入」。

## 重要限制
PWA 可將網站介面及必要檔案快取，並以獨立視窗啟動；但此遊戲的多人同步及 Supabase 功能仍需要網絡連線。離線時只能載入已快取的頁面外殼，不能建立／加入房間或同步遊戲。

每次更新網站程式後，如 Service Worker 已安裝，瀏覽器可能需要重新載入一次以取得新版本。日後更新快取檔案時，請將 service-worker.js 內 CACHE_NAME 的版本號加一。
