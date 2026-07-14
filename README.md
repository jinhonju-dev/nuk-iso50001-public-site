# NUK EnMS 公開介紹頁

本 repository 僅包含「國立高雄大學 ISO 50001 能源管理系統」的純靜態公開介紹頁。

完整 Next.js 管理系統、Supabase Auth、RLS、Storage、API、內部文件、驗證證據、測試帳號及非公開能源資料均不在本 repository 內。

## 公開網址

GitHub Pages：<https://jinhonju-dev.github.io/nuk-iso50001-public-site/>

## 部署範圍

GitHub Actions 只會把 repository 根目錄的 `index.html` 與 `styles.css` 放入 Pages artifact。登入入口目前為預留狀態，尚未連結任何正式管理系統。

## 本機預覽

可使用任一靜態 HTTP server 將 repository 根目錄作為網站根目錄；頁面只依賴相對路徑 `./styles.css`。
