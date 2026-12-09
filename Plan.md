# 近期計畫

[English](Plan-EN)

2026 年 12 月 10 日（臺北時間）狀態快照。合併摘要以本次 `main` 更新為準。[最新 PR](https://github.com/htlin222/meta-pipe/pulls) · [最新 Release](https://github.com/htlin222/meta-pipe/releases/latest)

## 12 月 8–9 日合併摘要

| 主題 | 使用者可見變更 | 來源 |
| --- | --- | --- |
| 操作與散布 | 雙語網頁有示範回放與使用 Claude API 的即時模式。代理與手動流程共用指引，Codespaces 可注入 secrets，GitHub Actions 發佈 skill 套件。 | [#41](https://github.com/htlin222/meta-pipe/pull/41)、[#48](https://github.com/htlin222/meta-pipe/pull/48)、[#54](https://github.com/htlin222/meta-pipe/pull/54)、[#55](https://github.com/htlin222/meta-pipe/pull/55) |
| 維護與憑證 | LLM 步驟可平行執行，R 依賴可用專用工具安裝。支援本機 1Password 參照與雲端金鑰檔匯入。 | [#51](https://github.com/htlin222/meta-pipe/pull/51)、[#58](https://github.com/htlin222/meta-pipe/pull/58)、[#64](https://github.com/htlin222/meta-pipe/pull/64) |
| 統合分析方法與呈現 | nmakit 提供 Lancet／BMJ 圖表樣式。新增穩健性、劑量反應、可交換性與診斷準確度分析，以及選用的 `metapipe` R 套件。多臂 NMA 對比、組合治療名稱與收斂診斷均有更新。 | [#45](https://github.com/htlin222/meta-pipe/pull/45)、[#53](https://github.com/htlin222/meta-pipe/pull/53)、[#56](https://github.com/htlin222/meta-pipe/pull/56)、[#59](https://github.com/htlin222/meta-pipe/pull/59)、[#63](https://github.com/htlin222/meta-pipe/pull/63) |
| 選題與研究計畫書 | 選題先查 PROSPERO 與 PubMed，查詢失敗或截斷時回報 `UNKNOWN`。計畫書加入前瞻註冊欄位，並在 NMA 可行性評估檢查隨機分派起點。 | [#63](https://github.com/htlin222/meta-pipe/pull/63), [a780ca9](https://github.com/htlin222/meta-pipe/commit/a780ca9) |
| 稿件與範例 | 加入 T-DXd 術前治療 NMA 範例，補強 Quarto／Typst、篇幅檢查與 RAISE 揭露。流程完成時會提示使用者分享成果。 | [#50](https://github.com/htlin222/meta-pipe/pull/50)、[#52](https://github.com/htlin222/meta-pipe/pull/52)、[#53](https://github.com/htlin222/meta-pipe/pull/53)、[#56](https://github.com/htlin222/meta-pipe/pull/56)、[#57](https://github.com/htlin222/meta-pipe/pull/57)、[#63](https://github.com/htlin222/meta-pipe/pull/63) |
| README | 新增 arXiv 引用、深淺色範例展示、套件標誌牆與新版專案標誌。 | [#46](https://github.com/htlin222/meta-pipe/pull/46)、[#47](https://github.com/htlin222/meta-pipe/pull/47)、[#60](https://github.com/htlin222/meta-pipe/pull/60)、[#61](https://github.com/htlin222/meta-pipe/pull/61)、[#62](https://github.com/htlin222/meta-pipe/pull/62)、[#65](https://github.com/htlin222/meta-pipe/pull/65) |

### Stage 00 選題查核

![選題查核：先確認 PROSPERO 與 PubMed 查詢完整，再審閱標記文獻並判斷重疊，最後檢查新穎性與可分析性。查詢失敗、截斷或未驗證時回報 UNKNOWN。](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/topic-zh.png)

有重疊疑慮時，先判讀原始紀錄再決定調整題目或進入下一步。已發表的等同回顧可能使選題判定為 `REJECT`。[判定規則](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md)

## 審查中的 PR

| PR | 範圍 |
| --- | --- |
| [#68](https://github.com/htlin222/meta-pipe/pull/68) | 加強投稿品質與可重現性檢查 |
| [#67](https://github.com/htlin222/meta-pipe/pull/67) | 擬新增 INPLASY／OSF 檢索及跨註冊平台去重 |
| [#66](https://github.com/htlin222/meta-pipe/pull/66) | Phillippo 決策門檻、MID 範本與 QA 修整 |
| [#49](https://github.com/htlin222/meta-pipe/pull/49) | 另一個 skill 發版 PR。現行發版流程由 [#48](https://github.com/htlin222/meta-pipe/pull/48) 合併 |
| [#8](https://github.com/htlin222/meta-pipe/pull/8) | 早期 GUI PR。選用網頁前端已由 [#41](https://github.com/htlin222/meta-pipe/pull/41) 合併 |

## 仍開放的議題

GUI 與 R 套件化已有初版，後續討論仍在 [#7](https://github.com/htlin222/meta-pipe/issues/7)、[#18](https://github.com/htlin222/meta-pipe/issues/18)。使用範例、驗證影片與 AI 寫作品質分別見 [#6](https://github.com/htlin222/meta-pipe/issues/6)、[#37](https://github.com/htlin222/meta-pipe/issues/37)、[#5](https://github.com/htlin222/meta-pipe/issues/5)。篩選模型的評估與未來試行條件見 [#42](https://github.com/htlin222/meta-pipe/issues/42)。[發展藍圖](Roadmap)
