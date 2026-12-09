# 維護指南

[English](Maintenance-EN)

## 環境與執行方式

從 repo 根目錄執行 `bash setup.sh` 與 `bash verify_environment.sh`。Python 依賴由 `tooling/python/` 的 uv 專案管理。R 套件可用 `make r-deps` 安裝，`CHECK=1` 只檢查，`GROUPS=core,nma` 可指定套件群組。Bayesian NMA 需要 JAGS，稿件渲染需要 Quarto。[環境指南](https://github.com/htlin222/meta-pipe/blob/main/ENVIRONMENT_QUICK_START.md) · [安裝工具提速 PR #58](https://github.com/htlin222/meta-pipe/pull/58)

`AGENTS.md` 是代理共用指引。支援 skills 的代理可用 `make skills`，也可直接開啟各階段的 `SKILL.md`。四個 LLM 腳本共用 `MA_LLM_BACKEND`，可選 `claude`、`codex`、`gemini`、`openai` 或 `cmd`，預設為 `auto`。用 `make llm-check` 測試。平行執行預設為六個請求，以 `MA_LLM_CONCURRENCY` 或 `--workers` 調整，輸出維持輸入順序。[代理相容性指南](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md)

## API 金鑰

- 本機可在 `.env` 使用 1Password 的 `op://` 參照，再用 `op run --env-file=.env -- <command>` 執行。Codespaces 也可使用已設定的 Codespaces secrets。[金鑰設定指南](https://github.com/htlin222/meta-pipe/blob/main/ma-search-bibliography/references/api-setup.md) · [PR #51](https://github.com/htlin222/meta-pipe/pull/51) · [PR #54](https://github.com/htlin222/meta-pipe/pull/54)
- 雲端工作階段若無法編輯 `.env`，先跑 `make keys`，依指引填寫並上傳金鑰範本，建議用 ZIP。收到 `metapipe_api_keys.csv` 或 `metapipe_api_keys.zip` 時，只執行 `uv run tooling/python/import_keys_csv.py import [path]`，其中 `[path]` 是選填路徑。上傳檔由匯入工具處理，代理僅回報金鑰名稱與狀態。[雲端上傳步驟](https://github.com/htlin222/meta-pipe/blob/main/README.md#api-keys-in-a-cloud-session) · [PR #64](https://github.com/htlin222/meta-pipe/pull/64)

![雲端金鑰設定：執行 make keys 取得範本，填妥後以指定檔名上傳 ZIP，匯入工具寫入 .env 並僅回報名稱與狀態。](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/cloud-zh.png)

## 測試與續作

```bash
make verify
make r-deps CHECK=1
make test
make metapipe-test
make status PROJECT=my-meta-analysis
make progress PROJECT=my-meta-analysis
make check-stage STAGE=03 PROJECT=my-meta-analysis
make lint-length PROJECT=my-meta-analysis
```

`make test` 執行 Python 單元測試。`make metapipe-test` 安裝選用的 R 套件並測試套件與分析腳本的結果一致性。續作時可查 `projects/<name>/` 下最新的 `NEXT_STEPS_*.md`，並保留各輪 `round-XX` 資料。[測試指南](https://github.com/htlin222/meta-pipe/blob/main/tests/README.md) · [R 套件說明](https://github.com/htlin222/meta-pipe/blob/main/packages/metapipe/README.md)

需查看上一輪的工作摘要時，從 repo 根目錄執行 `uv run --project tooling/python tooling/python/session_log.py --project my-meta-analysis resume`。專案以 `init_project.py --mode strict` 初始化時，未通過的品質要求會使驗證失敗。`draft` 用於快速原型，專案會產生 `DRAFT_MODE.md` 標記投稿限制。[續作與驗證指南](https://github.com/htlin222/meta-pipe/blob/main/ma-end-to-end/SKILL.md)

投稿前應檢查圖檔解析度與版面，跑稿件篇幅檢查、宣稱稽核與投稿就緒度檢查。腳本化 LLM 步驟會記錄至 `00_overview/ai_use_log.jsonl`，可用 `ai_disclosure.py` 產出 RAISE 揭露表，依實際情況填寫人工審查狀態。[圖表審查流程](https://github.com/htlin222/meta-pipe/blob/main/ma-publication-quality/references/figure-review-protocol.md) · [稿件流程](https://github.com/htlin222/meta-pipe/blob/main/ma-manuscript-quarto/SKILL.md)

## 發版

合格的 `main` 更新會由 GitHub Actions 建置 `meta-pipe.skill` 和 SHA-256 校驗檔。可安裝套件與版本見 Releases，功能變更見 CHANGELOG。[發版工作流程](https://github.com/htlin222/meta-pipe/blob/main/.github/workflows/release-skill.yml) · [Releases](https://github.com/htlin222/meta-pipe/releases) · [CHANGELOG](https://github.com/htlin222/meta-pipe/blob/main/CHANGELOG.md)
