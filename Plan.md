# 近期計畫（Plan）

本頁追蹤目前進行中的工作。長期方向見 [發展藍圖](Roadmap)。

> 狀態快照：擷取自 GitHub 的 open issues／PRs 與 `CHANGELOG.md` 的 `[Unreleased]`。實際最新狀態以 [GitHub issues](https://github.com/htlin222/meta-pipe/issues) 為準。

---

## 進行中的 PR

| PR | 標題 | 備註 |
| --- | --- | --- |
| #41 | Add an optional web frontend（demo replay + live mode） | 對應 GUI 需求（#7），降低 CLI 門檻 |
| #40 | Game-based Teaching in Nursing Education — 自動化 SR/MA | 社群貢獻的範例／應用 |
| #8 | Fix #7: GUI | GUI 的早期實作 |

---

## 開放中的 issue

| Issue | 主題 | 分類 |
| --- | --- | --- |
| #37 | 加入影片示範以利驗證 | 文件／推廣 |
| #35 | 檢視某參考 repo | 調研 |
| #18 | 封裝為 R 套件 | 打包／散布（中期） |
| #7 | GUI | 使用門檻（PR #41/#8 處理中） |
| #6 | 以使用範例更新 README | 文件 |
| #5 | 如何處理 AI slop writing | 品質治理 |

（#36 為 webhook 測試，非功能項目。）

---

## Unreleased（已合併、尚未發版）

摘自 `CHANGELOG.md`：

- **Fixed**：移除 `datetime.utcnow()` 棄用警告（13 檔、29 處）；修 `test_project_status.py` fixture 對齊現行 `04_fulltext/manifest.csv` schema。
- **Added（#38 Sprint 3）**：`session_log.py append` provenance 蓋章；`artifact-stamping.md`；各階段 SKILL 的 stage-exit 蓋章片段。
- **Added（#38 Sprint 2）**：`init_project.py --mode {strict,draft}`；`project_meta.py` 共用讀取器；`validate_pipeline.py` 品質模式 + `--json`；`prognostic_factor.yaml/.md` 萃取模板。
- **Added（#38 Sprint 1）**：`enrich_abstracts.py` 摘要補齊；`CLAUDE_CLI_FLAGS.md`；`scopus_fetch.py` 截斷警告 + `--strict-cap`；`ai_screen.py` 啟動檢查。
- **Changed**：`ai_screen.py` 改用 `--bare` 降 token；`META_PIPE_ROOT` 改為可組態解析。

---

## 建議的下一步優先序

1. 收斂 GUI 方向：整併 #41 與 #8，避免重複實作。
2. 補 README 使用範例（#6）與影片（#37），這是新使用者採用的最大阻力。
3. 把 Unreleased 內容切版釋出，讓 `[Unreleased]` 清空、對外有明確版本節點。
4. 規劃 R 套件化（#18）的最小可行範圍（先包 forest/network 圖產生器）。
