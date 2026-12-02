Training 5.0 部署說明
1. 解壓縮，將所有檔案（含隱藏 .github 資料夾）放入 GitHub repository 根目錄。先備份原 index.html。
2. Settings → Secrets and variables → Actions → New repository secret，名稱 OPENAI_API_KEY，值為自己的 OpenAI API key（API 另計費，不含在 ChatGPT 訂閱）。不要將 key 寫入 HTML。
3. Settings → Actions → General，允許 workflow 寫入 repository。Actions → Daily news exercises → Run workflow，首次手動執行並確認成功。
4. Settings → Pages，選擇 Deploy from a branch、main、/(root)。注意：由 GITHUB_TOKEN 推送的 commit 不一定觸發 Pages 重新部署，因此另附 Pages 部署 workflow，請改用 Settings → Pages → Source: GitHub Actions，並執行 Deploy website。
5. 每日台灣時間 06:00 排程（GitHub 可能延遲），擷取 Google News RSS 最近兩天英文新聞標題，AI 依標題生成題目，保留來源連結及日期。只讀標題，非全文；文法及新聞語意仍需人工抽查。若失敗保留前次題庫，不偽造當日題目。
6. 手機用網站網址開啟。字體可切換小中大。原本 localStorage 紀錄僅在相同網站來源及瀏覽器保留。
