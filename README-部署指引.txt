PWA 修正版部署指引（以你今次上傳的 GitHub index.html 為基礎）

請將 ZIP 內檔案放到 GitHub repository 對應位置：

Root:
- index.html       （取代 root 原有 index.html）
- manifest.webmanifest（取代 root 原有 manifest.webmanifest）
- service-worker.js（取代 root 原有 service-worker.js）

icons/:
- apple-touch-icon-v2.png（新增到 icons folder）

注意：
- 保留 icons/ 內原有 icon-192.png、icon-512.png、icon-512-maskable.png。
- 不要刪除或覆蓋原有遊戲功能；此 index.html 由你本次上傳的 index(8).html 加入 PWA metadata 和 Service Worker 註冊而成。
- Supabase 多人連線及遊戲功能仍然需要網絡。
- Commit 後，等 GitHub Pages 更新，再用 iPhone Safari 開啟網站測試。
