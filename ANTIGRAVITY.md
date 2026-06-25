# AntiGravity Project - A Midsummer Night's Dream Web App

台南海事學校專案 - 整合《仲夏夜之夢》文字 RAG 及網頁端 PDF 手動載入功能。

## 人物設定 (Personas)
- **AI 導航/大副**: 莎士比亞 (Shakespeare)
- **學生/水手**: 雅涵 (Yahan)
- **指導老師/大副**: 陳文舟 涵涵 (Chen Wenzhou Hanhan)

## 專案功能
1. **主要分頁 1 (💬 A Midsummer Night's Dream)**:
   - 全域問答，讓「莎士比亞」以大副身分親切、白話解答文學與劇本相關問題。
2. **主要分頁 2 (💰 智慧收支簿)**:
   - 語意記帳，利用 Groq API 提取收支項目、金額及分類，並將資料保存在瀏覽器 LocalStorage 中。
3. **主要分頁 3 (📝 隨堂測驗挑戰)**:
   - 互動測驗，根據左側文本內容，一鍵由 AI 生成 3 題單選隨堂測驗，包含即時回饋、綠色煙火特效與得分統計。
4. **主要分頁 4 (📡 避碰雷達模擬)**:
   - RAG 檢索，點擊左側「仲夏夜之夢劇本」或手動上傳 PDF 後，以此文字為背景進行深入問答。
5. **左側控制板**:
   - 金鑰配置 (Groq / Gemini) 與狀態燈號顯示。
   - 知識庫載入（包含預設《仲夏夜之夢》劇本與《航海法規》範本，以及手動上傳 PDF/EPUB 檔案解析）。

## 部署連結 (Deploy Link)
- **Netlify 生產網址**: [cool-jelly-628bc0.netlify.app](https://cool-jelly-628bc0.netlify.app)

