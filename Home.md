# meta-pipe 專案 Wiki

[English](Home-EN)

<p align="center">
  <img src="https://raw.githubusercontent.com/htlin222/meta-pipe/main/docs/assets/readme/logo.png" width="150" alt="meta-pipe 標誌：鈷藍鋼架上的等角管線、閥門與壓力表。">
</p>

meta-pipe 是一套 AI 輔助的系統性文獻回顧與統合分析流程。研究團隊可用 Claude Code、Codex、Gemini CLI 等代理執行，也可依各階段的 `SKILL.md` 在終端機逐步操作。[代理與手動操作說明](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md)

| 頁面 | 內容 |
| --- | --- |
| [維護指南](Maintenance) | 安裝、API 金鑰、測試、續作與發版 |
| [發展藍圖](Roadmap) | 已合併的里程碑與後續方向 |
| [近期計畫](Plan) | 十二月合併摘要與審查中的 PR |
| [技術債](Tech-Debt) | 已修正的問題與仍需維護的環節 |
| [軟體架構](Head-First-Software-Architecture) | 各階段如何用檔案交接，以及為什麼這樣設計 |

## 流程概覽

![流程：選題與計畫書 → 檢索、篩選與萃取 → 成對、網絡或診斷準確度分析 → 稿件、證據確定性與投稿檢核。](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/pipeline-zh.png)

Stage 00 先查 PROSPERO 與 PubMed 的既有或進行中回顧，再評估可行性。篩選後確認採用成對或網絡統合分析。研究團隊負責資格爭議、資料來源核對與最終 GRADE／CINeMA 判斷。[選題流程](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md) · [完整階段指南](https://github.com/htlin222/meta-pipe/blob/main/ma-end-to-end/SKILL.md)

## 快速上手

在 repo 根目錄執行以下指令，接著編輯 `projects/my-meta-analysis/TOPIC.txt`。用代理時，輸入 `Start project my-meta-analysis`。金鑰設定請見[維護指南](Maintenance)。[逐步操作指南](https://github.com/htlin222/meta-pipe/blob/main/GETTING_STARTED.md)

```bash
bash setup.sh
bash verify_environment.sh
make init PROJECT=my-meta-analysis
```

範例涵蓋 [ICI-TNBC 成對分析](https://github.com/htlin222/meta-pipe/tree/main/projects/ici-breast-cancer)、[DLBCL 網絡分析](https://github.com/htlin222/meta-pipe/tree/main/projects/dlbcl-frontline-nma)與 [T-DXd 術前治療網絡分析](https://github.com/htlin222/meta-pipe/tree/main/projects/tdxd-neoadjuvant-bc)。也可用[雙語網頁示範](https://github.com/htlin222/meta-pipe/blob/main/web/README.md)回放 ICI-TNBC 流程。

## 網絡統合分析圖表範例

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/htlin222/meta-pipe/main/docs/assets/readme/nma-showcase-dark.png">
  <img src="https://raw.githubusercontent.com/htlin222/meta-pipe/main/docs/assets/readme/nma-showcase-light.png" alt="nmakit 四聯圖：網絡圖、聯賽表、森林圖和排名點圖。">
</picture>

*nmakit 的 Lancet 樣式範例，以 netmeta 的多巴胺促效劑資料繪製網絡圖、聯賽表、森林圖和排名點圖。* [產圖方式](https://github.com/htlin222/meta-pipe/blob/main/README.md#network-meta-analysis-figures-in-one-call)

本專案採[學術與非商業使用授權](https://github.com/htlin222/meta-pipe/blob/main/LICENSE)。
