[English](README.md) | [繁體中文](README.zh-TW.md)

# AI 參考館員（AI Reference Librarian）

**Design and Evaluation of an AI Librarian Expert System on the Dify Open-Source Platform for Academic Library Consultation Services**
吳滄彬（Tsang-Pin Wu）｜指導教授：謝孫源（Sun-Yuan Hsieh）｜國立成功大學資訊工程學系人工智慧與資訊系統碩士在職專班｜2026

以 RAG（Retrieval-Augmented Generation）建置的圖書館 AI 參考諮詢系統，使用 [Dify](https://dify.ai) 開源低程式碼平台實作，並以 [RAGAS](https://github.com/explodinggradients/ragas) 框架進行 Faithfulness、Answer Relevancy、Context Precision、Context Recall 等指標的自動化評估，輔以十位資深館員的專家評估與涵蓋 64 次真實互動的使用者滿意度調查。本研究為 NCKU 碩士論文之開源釋出。

> 論文本體目前暫不公開。

## 系統實際運作畫面

以下畫面來自 NCKU 圖書館現場測試站台與 Dify 後台，展示系統實際部署與使用情形。站台照片中的正式網域/內部 IP 與背景讀者、部分後台截圖中的非公開文件與無關同事專案，皆已馬賽克處理。

| | |
|---|---|
| ![現場站台](assets/screenshots/kiosk_hardware.jpg) 站台硬體（總圖現場，AI館員測試中） | ![現場使用畫面](assets/screenshots/kiosk_in_use.jpg) 現場實際使用畫面 |
| ![館藏查詢範例](assets/screenshots/demo_book_search.jpg) 館藏查詢範例（"harry potter"） | ![DVD/電子資源查詢範例](assets/screenshots/demo_dvd_search.jpg) AV 館藏與電子資料庫查詢範例 |
| ![開館時間查詢範例](assets/screenshots/demo_opening_hours.png) 開館時間查詢範例 | ![使用量統計](assets/screenshots/usage_analytics.png) 後台使用量統計（過去12個月：440次對話、360位活躍使用者） |
| ![即時資訊查詢範例](assets/screenshots/demo_director_query.png) 即時資訊查詢範例（現任館長，展示知識庫即時更新能力） | ![找不到書指引範例](assets/screenshots/demo_book_not_found.png) 找不到書時的操作指引範例 |
| ![工作流程執行細節](assets/screenshots/workflow_trace.png) Dify 工作流程節點執行細節（知識檢索、LLM、程式碼執行等節點） | ![知識庫collections](assets/screenshots/knowledge_base_collections.png) 知識庫 Collections 設定（Baseline/Variant A/Proposed 三組對照） |
| ![Dify工作區應用列表](assets/screenshots/dify_workspace_apps.png) Dify 工作區應用列表 | |

## 結構地圖

| 資料夾 | 內容 |
|---|---|
| [`dify_workflow/`](dify_workflow/README.zh-TW.md) | 去識別化的 Dify workflow 匯出檔（主版 + 參考台值班變體） |
| [`deployment/`](deployment/README.zh-TW.md) | Dify 自架部署設定檔（`docker-compose.yaml`，官方標準模板） |
| [`data/`](data/README.zh-TW.md) | RAGAS 評估數據、去識別化問卷回覆 |
| [`ragas_evaluation/`](ragas_evaluation/README.zh-TW.md) | RAGAS 評估管線程式碼（Stage 1 生成 + Stage 2 評估，Gemini／OpenAI 兩種評審） |

**`paper/`（論文本體）與 `data/golden_dataset/`（黃金資料集）本次不公開**，原始檔案保留在作者本機。

## 授權

本專案採雙授權：

- **文件、資料集** → [CC BY 4.0](LICENSE-DOCS)
- **程式碼**（Dify workflow、RAGAS 評估程式碼）→ [Apache License 2.0](LICENSE-CODE)

## 致謝

本系統基於開源專案 [Dify](https://github.com/langgenius/dify) 進行建置與營運。Dify 專案採用 Apache License 2.0 授權。我們在此感謝原作者團隊的貢獻。

## 開源前待辦

- [ ] 決定論文是否/何時加回
- [ ] 決定黃金資料集是否/何時加回
- [ ] 旋轉所有明文金鑰（含硬編碼於程式碼中的 Google API Key）
- [ ] 確認正式環境的 Dify 部署未沿用 `docker-compose.yaml` 內顯示的官方預設密碼/金鑰
- [ ] 確認「即時資訊查詢範例」截圖保留真實館長姓名是否可接受
- [ ] 評估是否/如何公開「for 網路」「for 單機版」兩個額外 Dify 變體
- [ ] `git add` 前再跑一次全文 grep 掃描確認無殘留機敏字串
