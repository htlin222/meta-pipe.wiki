# 用《Head First Software Architecture》看 meta-pipe

[English](Head-First-Software-Architecture-EN)

同一個研究專案可以由終端機或不同的代理續作，因為階段產物都保存在專案資料夾。依《Head First Software Architecture》的觀點，改動這種檔案交接方式會影響整條流程，屬於架構決策。調整單張圖的配色通常只改一個模組，屬於局部設計。

## 架構特性

架構特性描述系統需要維持的品質。meta-pipe 的模組邊界與工具選擇主要服務以下三項。

| 特性 | 在 meta-pipe 的做法 |
| --- | --- |
| 可重現性 | 保存各輪資料、明確設定分析參數，並鎖定 Python 與 R 依賴。 |
| 可稽核性 | 從篩選決策、萃取來源與分析輸出追溯至稿件。用階段檢核確認產物，用 RAISE 記錄腳本中的 AI 使用。 |
| 可攜性 | `AGENTS.md` 和階段 `SKILL.md` 提供操作指引。可替換 LLM 後端，階段檢核也能直接從終端機執行。 |

## 邏輯元件與架構風格

高內聚讓同一階段的指引、指令和範本放在一起。階段之間以 BibTeX、CSV、YAML 及分析輸出交接，減少對其他模組的直接呼叫。這是以檔案串接的管線。Python 負責檢索、篩選與萃取，R 負責分析，Quarto 將結果與方法組成稿件。

```mermaid
flowchart TB
    UI["終端機或代理"] --> S["階段指引與編排"]
    S --> P["Python 檢索、篩選與萃取"]
    P --> F["專案階段檔案"]
    F --> R["R 分析與圖表"]
    R --> Q["Quarto 稿件"]
    P --> L["可設定的 LLM 後端"]
    F --> G["共用階段檢核"]
```

## 架構決策與取捨

架構決策紀錄把背景、選擇與後果放在一起，方便日後回頭檢查。公開的 PR 也保留了變更原因。

| 背景 | 選擇 | 取捨 |
| --- | --- | --- |
| 研究需要交接與續作 | 把階段產物放在 `projects/<name>/`，以 `make status` 與 `make check-stage` 檢查 | 產物可直接查看，跨階段的欄位和檔名仍須一致。 |
| 團隊使用不同的代理或模型 | 腳本化 LLM 步驟透過 `llm_backend.py`，Claude Code hooks 呼叫共用檢核腳本 | 可替換後端。更換模型後需重做先導篩選，避免把後端相容性當成審查結果可互換。 |
| R 使用者需要直接呼叫 NMA | 提供選用的 `metapipe` R 套件，並保留階段腳本入口 | 兩種入口可重用分析方法，修正須同步並以一致性測試驗證。 |

兩條原則都可用在這些決策上。每個選擇都有成本，例如以檔案交接方便續作，代價是需要維護資料契約。變更原因也應和實作一起保存，例如先前因 league table 方向容易讀反而修正表格，後續改輸出時即可保留這個約定。[代理相容性](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md) · [R 套件](https://github.com/htlin222/meta-pipe/blob/main/packages/metapipe/README.md) · [技術債](Tech-Debt)
