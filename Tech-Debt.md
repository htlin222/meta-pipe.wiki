# 技術債

[English](Tech-Debt-EN)

## 已處理的問題與驗證方式

| 曾出現的問題 | 現行維護方式 |
| --- | --- |
| 全文篩選實際使用摘要、下載結果其實是 HTML、或第二位審查者覆蓋初審 | 核對全文內容與取用失敗紀錄，並保留各審查者與分片的輸出。合併後核對 PRISMA 筆數。[#44](https://github.com/htlin222/meta-pipe/pull/44) |
| League table 方向容易讀反，多臂對比或組合療法名稱造成 NMA 出錯 | 核對表格方向。使用 nmakit 的多臂測試，並驗證 `gemtc` 結果已還原原始治療名稱。[#43](https://github.com/htlin222/meta-pipe/pull/43) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| 篩選腳本綁定 Claude CLI | 共用 LLM adapter 支援多個後端。更換模型時重做篩選先導測試。即時網頁模式仍使用 Claude CLI。[#55](https://github.com/htlin222/meta-pipe/pull/55) · [網頁模式](https://github.com/htlin222/meta-pipe/blob/main/web/README.md) |

## 仍需維護的環節

![檔案交接檢查：篩選核對全文與 PRISMA 筆數，分析核對對比方向及 R 腳本和套件一致性，稿件核對輸出圖表及數值。](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/checks-zh.png)

| 環節 | 風險與維護方式 |
| --- | --- |
| Python、R 與 Quarto 間的檔案交接 | 欄位、對比方向或檔名變更可能產生看似合理的數字。更新 schema 時一併核對 fixtures、驗證工具與渲染後的表格。[#44](https://github.com/htlin222/meta-pipe/pull/44) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| NMA 腳本與選用 R 套件 | 兩處程式碼須同步修正。變更後跑 `make metapipe-test` 核對結果。[#59](https://github.com/htlin222/meta-pipe/pull/59) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| 外部檢索與註冊平台 | 連線失敗、截斷或檢索格式錯誤都會影響覆蓋率。查核報告的 `UNKNOWN` 應修正後重跑，並保留查詢紀錄。[選題流程](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md) |
| 文件與範例更新 | 新方法會同時影響指令、輸出與稿件。驗證模組註冊表，並更新所影響的 SKILL 和可執行範例。[模組註冊表](https://github.com/htlin222/meta-pipe/tree/main/ma-end-to-end) |

詳見[維護指南](Maintenance)與[軟體架構](Head-First-Software-Architecture)。
