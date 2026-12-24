FUMÉE YAKITORI 酒單網站
========================

檔案
- index.html：公開酒單首頁
- style.css：網站樣式
- app.js：分類、搜尋與酒款顯示
- data.json：20 款酒的酒單資料
- admin.html：簡易管理頁
- admin.js：管理頁功能

GitHub Pages 發布
1. 將以上所有檔案（不是外層資料夾）上傳到 Repository 根目錄。
2. Commit changes。
3. Repository > Settings > Pages。
4. Source 選 Deploy from a branch。
5. Branch 選 main，資料夾選 /(root)，按 Save。
6. 等待發布後開啟：
   https://wukewen1211-del.github.io/fumee-yakitori/

修改酒單
1. 在公開網站點「酒單管理」或直接開 admin.html。
2. 修改資料後按「下載更新後的 data.json」。
3. 回 GitHub Repository，Upload files，上傳新 data.json 並覆蓋舊檔。
4. Commit changes，等 Pages 更新。

重要限制
- 這是靜態網站，管理頁修改不會直接寫入 GitHub。
- 管理頁的修改先存在目前瀏覽器；下載 data.json 後仍需手動上傳並 Commit。
- 價格欄位為課堂規劃用參考估價，非酒商正式報價；實際採購成本、年份、容量及供貨情況請再向供應商確認。
- 網站需連網載入 Google Fonts 與 Unsplash 首頁背景圖；若無網路仍可讀取主要文字內容。

圖片版更新：data.json 已加入 20 款酒的瓶身圖片網址；admin.html 可編輯酒瓶圖片網址。圖片由各酒商／酒莊公開產品頁面提供，外部圖片若日後更換或限制連結，可能需在後台更新網址。
