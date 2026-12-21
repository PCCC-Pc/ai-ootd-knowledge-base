# AI OOTD Knowledge Base

以可追溯研究來源整理個人化穿搭知識，並提供 HTML Wiki、12 頁 Lookbook 教學簡報，以及課程專案互動原型。

## 目前可直接使用
- **HTML Wiki：** [開啟穿搭研究所](https://pccc-pc.github.io/ai-ootd-knowledge-base/wiki/index.html)。八個主題均可展開閱讀完整原始 Markdown 內容。
- **HTML 教學簡報：** [開啟 AI OOTD Lookbook](https://pccc-pc.github.io/ai-ootd-knowledge-base/slides/index.html)
- **AI OOTD 互動原型：** [開啟智慧個人穿搭推薦系統](https://pccc-pc.github.io/ai-ootd-knowledge-base/app/)。提供數位衣櫃、穿搭條件設定、文字／圖像 Prompt 建立及穿搭收藏。模型生成需在外部 AI 服務操作；衣櫃與收藏資料保存在目前瀏覽器。

## 專案內容
- `AGENTS.md`：AI 專案總規則、來源、隱私及工作流程原則。
- `raw/`：原始來源資料與書目資訊。
- `cards/`：S01–S09 來源證據卡。
- `wiki/`：八大穿搭知識主題 Markdown，以及提供搜尋、收藏與閱讀切換的 HTML Wiki。
- `workflow/`：Graph、Loop 與檢查流程。
- `slides/`：12 頁 HTML 教學簡報、逐頁草稿與大綱。
- `reports/`：來源查證、Wiki 覆蓋率、簡報內容忠實度及更新紀錄。
- `assets/`：專案視覺素材。
- `app/`：AI OOTD 課程專案的靜態互動原型。
- `.agents/workflows/`：可重複執行的工作流程規格。

## 視覺方向
採用 **Korean/Japanese Lookbook × Fashion Editorial**：暖米白、深橄欖綠、乾燥玫瑰與中性色調；穿搭照片作視覺示例，研究主張仍以 Wiki 和 Evidence Cards 為依據。照片來源及攝影者請見各 HTML 頁面的 Photo Credits。

## Wiki 互動
八大主題索引、搜尋、收藏（儲存在目前瀏覽器的 localStorage）、深色／淺色閱讀模式、證據狀態提示、Evidence Card 連結、DOI／原始來源、原始 Markdown 外連及可展開的完整 Markdown 內文。

## 簡報操作
12 頁、側邊頁碼導覽、上一頁／下一頁、進度條、滑鼠滾輪、鍵盤方向鍵／PageUp／PageDown、觸控滑動及行動裝置響應式版面。

## 研究與內容邊界
- 重要主張需能追溯到 `cards/` 的來源證據卡。
- 證據不足、摘要層級或仍待全文查證的內容會保留標示。
- S03 不代表四季個人色彩系統已被研究驗證。
- S04 身形推薦與 S05 服裝尺寸／合身度研究不可混為一談。
- Calendar Memory、即時天氣、Daily Outfit Push、衣櫃辨識與照片分析仍是知識庫／教學簡報的未來研究方向，尚未在該部分實作。
- Wiki 的 HTML 閱讀介面是現有 Markdown 的導覽與摘要層；逐篇原始內容仍保留在 `wiki/*.md`。

## AI OOTD 互動原型範圍
- 原型使用 HTML、CSS 與原生 JavaScript。
- 文字推薦及圖片生成由使用者複製 Prompt 至外部生成式 AI 服務執行，尚未串接模型 API。
- 衣物及收藏內容使用瀏覽器 LocalStorage 保存，不會自動跨裝置同步；原型不需 API Key。

## 驗證狀態
知識庫與簡報程式碼結構、12 頁數量、八主題資料、HTML／JavaScript 語法及本地檔案存在性由 GitHub Actions 靜態檢查。靜態檢查不等同真實瀏覽器互動與多裝置渲染驗收；未實際執行的測試會標記為待檢查。AI OOTD 互動原型已在本機瀏覽器完成衣櫃、Prompt 建立、收藏及重新整理後資料保留的操作測試；公開頁面仍需在部署完成後再檢查。

## 隱私與著作權
請勿提交 API Keys、Access Tokens、私人行程或其他敏感資料。公開 Repository 不存放未獲授權散布的完整論文或其他受著作權保護內容。