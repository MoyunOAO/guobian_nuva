# 鍋邊｜GitHub Pages 公開展示版

本套件用於競賽作品展示，非川魚堂官方活動。只含公開首頁、互動示範與企劃PDF，沒有後端、管理金鑰或真實API金鑰。

## 第一次使用 GitHub Pages

1. 登入GitHub，建立新的repository，名稱建議guobian，選Public，勾選Add README，建立。
2. 將上傳包解壓縮。進入解壓縮資料夾，全選「裡面的檔案與demo資料夾」，不要只上傳ZIP，也不要再多包一層外層資料夾。
3. GitHub的Code頁面選Add file → Upload files，拖入上述內容，保留demo裡的三個檔案路徑，提交至main。
4. 上傳完成後，Code頁最外層應直接看到index.html、cover.png、proposal.pdf、demo、.nojekyll、README.md。README可以覆蓋建立儲存庫時的初始版本。若系統沒有上傳.nojekyll，可用Add file → Create new file新增同名檔案，內容留一個換行再提交。
5. 開啟Settings → Pages。在Build and deployment設定Source為Deploy from a branch，Branch為main，Folder為/(root)，按Save。
6. 等待發布。通常在Pages頁看到網站網址，按Visit site。官方說明變更發布可能最多約10分鐘；尚未完成時可查看Actions中的pages build and deployment。
7. 用手機或無痕視窗打開公開網址，測試「免登入，開始體驗」和「閱讀15頁完整企劃」。
8. 里程碑文章貼Pages的網站網址，而非GitHub的原始檔案頁網址。

範例：帳號為yourname、儲存庫為guobian時，網站網址通常是 https://yourname.github.io/guobian/ 。這是格式範例，不是已建立的網站。

## 注意檔案位置

正確：儲存庫最外層就是index.html，旁邊有demo資料夾。
錯誤：最外層只有ZIP，或最外層只有guobian-github-pages資料夾、index.html還藏在裡面。

## 展示範圍

- 每個訪客的資料保留在自己的瀏覽器，彼此互不影響。
- 可操作固定範本、人工確認、活動頁、領卡、核銷與成本試算。
- 示範領卡和核銷在同一瀏覽器完成，不能跨手機與電腦共用小卡。
- 公開首頁與PDF可以直接觀看；即時AI與共用資料庫需要另行部署後端。
- GitHub Pages不能執行這個專案的Python後端。不要把真實API金鑰放到公開檔案。

## 官方參考

- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository

本機套件已整理，不代表已上傳到你的GitHub帳號。部署後的實際公開網址仍需再檢查。
