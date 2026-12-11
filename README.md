# Christmas Card Studio

互動賀卡工作室。參考中央卡片展示與浮動製作面板的操作概念，獨立實作 JavaScript 賀卡引擎。

## 部署
GitHub Settings → Pages → Deploy from a branch → main → /(root) → Save。
預定網址：https://pocky5923.github.io/christmas-card-studio/

## 使用
開啟製作／載入，上傳純 JS 或本平台 JSON 套件，執行預覽。下載 AI 開發指令可取得完整 API。正式卡片未內建。

## 分享
小型卡片可使用 URL fragment（上限 6000 字元）；大型卡片可匯出獨立 HTML，或將 JSON 提交至 cards/<slug>.json，再使用 ?card=<slug>。固定網址上的內容為公開資料，請勿放入私人資訊。GitHub Pages 沒有伺服器端寫入功能。

## 安全
JS 在 sandbox iframe（allow-scripts，無 allow-same-origin）中執行，CSP 限制資源載入。仍應只執行可信任來源；任意 JS 可能消耗 CPU、記憶體或在框架內嘗試導航。平台不保證對惡意程式完全隔離。套件上限 8 MiB。參考網站原始 JSON 圖層格式不相容。

## 驗證
網站主腳本已完成語法檢查；真實瀏覽器互動及 Pages 部署仍須驗證。
