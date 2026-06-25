# Project Notes - A Midsummer Night's Dream Web App

## 完成事項 (Completed Items)
1. **主要分頁更新**:
   - 將 Tab 1 `💬 智慧法規問答` 重命名為 `💬 A Midsummer Night's Dream`。
   - 將 Tab 1 的系統 Prompt 改為莎士比亞文學與劇本解答導師，並使用「陳文舟 涵涵」老師指導開發及「莎士比亞」大副口氣。
   - 移除了在 Tab 1 詢問劇本時發出的「換頁警告紅點提示」，讓使用者能在 Tab 1 自由聊劇本。
   - 更新了 Tab 1 的熱門問答推薦標籤 (Chips)，替換為《仲夏夜之夢》的故事大綱、角色介紹、以及精靈糾葛。
2. **網頁 PDF 閱讀器優化**:
   - 改進了 client-side PDF.js 解析演算法：先依據 Y 軸高度及 X 軸坐標對文字塊進行排序，再行串接。
   - 解決了原先中文字元間串接時會插入空格（如「版 權 信 息」）導致 RAG 無法精準檢索及視覺凌亂的問題。
3. **智慧收支簿功能**:
   - 新增 `💰 智慧收支簿` Tab 分頁。
   - 使用 Groq API Llama 3.3 模型將自然語言記帳句（例如：「今天收班費 3000 元」）解析為統一的 JSON 記帳結構。
   - 支援本地 `localStorage` 持久化儲存與 onload 自動渲染。
   - 具有自動餘額累加功能，並將收入（綠色，帶 `+` 前綴）與支出（紅色，帶 `-` 前綴）進行美化樣式區分。
4. **隨堂測驗挑戰**:
   - 新增 `📝 隨堂測驗挑戰` Tab 分頁。
   - 採用橘黃色顯眼按鈕，一鍵呼叫 Groq/Gemini API，以嚴格的 JSON 陣列模式自動為學生生成 3 題單選測驗。
   - 提供互動式卡片作答系統：答錯即時給予紅色邊框反饋並揭曉正確答案與大副解析；答對即時給予綠色邊框反饋並發射酷炫的綠色煙火粒子特效。
   - 答完 3 題後顯示精美圓形儀表板得分卡、答對/錯統計以及重新挑戰機制。
   - 內置 offline 離線模擬出題機制，方便無 Key 或測試時無縫驗證。

## 國內外《仲夏夜之夢》相關遊戲 (A Midsummer Night's Dream Games)
經上網檢索，共有以下著名相關遊戲：
1. **桌上遊戲 (Board Games)**:
   - **《仲夏夜之夢》(A Midsummer Night's Dream - Icerain Games)**: 台灣冰雨遊戲設計的卡牌攀爬遊戲（爬梯機制），適合 2-5 人，時間 15-30 分鐘，模擬劇中戀人們變幻莫測的心意。
   - **《TIME Stories Revolution - A Midsummer Night》**: 知名科幻時空旅行解謎桌遊的分支獨立劇本，扮演時空探員解決異世界衝突。
   - **《Ars Magica - A Midsummer Night's Dream》**: 1992 年經典奇幻跑團 RPG 劇本模組。
2. **電子遊戲 (Video Games)**:
   - **《A Midsummer Night's Dream - Replayed》**: Crowded Room Studio 開發的 JRPG 風格互動戲劇遊戲，使用莎翁原版對白，含多分支劇情與戰鬥。
   - **《Taipei Midsummer Night's Dream》(台北仲夏夜之夢)**: Steam 上的現代台灣都市互動戀愛遊戲。

## 踩坑/注意事項 (Tips & Pitfalls)
- 瀏覽器的安全性（CORS）會阻擋從 `file:///` 本地載入同目錄 `.txt`/`.pdf`/`.epub` 的 `fetch` 動作。因此在 `index.html` 中採用手動「上傳本地 PDF/EPUB」並利用 PDF.js / JSZip Client-side 將其讀為 `ArrayBuffer` 的方式來完美規避。此外，EPUB 解析器利用 DOMParser 自動過濾掉文件中的 Script 與 Style 標籤，保留乾淨的戲劇劇本文字供 AI 出題。
- 為了讓網頁加載時即刻以《仲夏夜之夢》為預設檢索底稿，已將 `loadDreamText()` 預設載入對象更改為 `仲夏夜之梦（莎士比亚戏剧中文版）.txt`；若本機 fetch 因跨域限制失敗，則自動以劇本範本 `presetGame` 覆蓋文字區，避免產生法規題目的「文不對題」錯誤。
- **Netlify 雲端部署成功**：專案已成功自動生成新網頁並部署至 [cool-jelly-628bc0.netlify.app](https://cool-jelly-628bc0.netlify.app)，可在線上與移動端無縫存取，所有功能（PDF/EPUB 手動載入、AI 智慧記帳、隨堂測驗）均已於該站點運行上線。
