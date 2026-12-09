# Maintenance

[繁體中文](Maintenance)

## Environment and execution

Run `bash setup.sh` and `bash verify_environment.sh` from the repository root. Python dependencies are managed by the uv project in `tooling/python/`. Use `make r-deps` to install R dependencies, `CHECK=1` to report missing packages, and `GROUPS=core,nma` to select package groups. Bayesian NMA requires JAGS, and manuscript rendering requires Quarto. [Environment guide](https://github.com/htlin222/meta-pipe/blob/main/ENVIRONMENT_QUICK_START.md) · [Faster setup in PR #58](https://github.com/htlin222/meta-pipe/pull/58)

`AGENTS.md` provides shared instructions for coding agents. Run `make skills` for agents that discover skills, or open each stage’s `SKILL.md` directly. Four scripted LLM steps share `MA_LLM_BACKEND`, which accepts `claude`, `codex`, `gemini`, `openai`, or `cmd` and defaults to `auto`. Use `make llm-check` to test it. Set `MA_LLM_CONCURRENCY` or `--workers` to adjust the six-request default. Scripts apply results in input order. [Agent portability guide](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md)

## API keys

- For local runs, use 1Password `op://` references in `.env` and run `op run --env-file=.env -- <command>`. GitHub Codespaces can also inject configured Codespaces secrets. [API setup guide](https://github.com/htlin222/meta-pipe/blob/main/ma-search-bibliography/references/api-setup.md) · [PR #51](https://github.com/htlin222/meta-pipe/pull/51) · [PR #54](https://github.com/htlin222/meta-pipe/pull/54)
- In cloud sessions where you cannot edit `.env`, run `make keys` for the template and upload instructions. ZIP is preferred. For an uploaded `metapipe_api_keys.csv` or `metapipe_api_keys.zip`, run only `uv run tooling/python/import_keys_csv.py import [path]`, with an optional path. The importer handles the uploaded file, and the agent reports only key names and status. [Cloud upload steps](https://github.com/htlin222/meta-pipe/blob/main/README.md#api-keys-in-a-cloud-session) · [PR #64](https://github.com/htlin222/meta-pipe/pull/64)

![For cloud API keys, run make keys to get the template, upload the completed ZIP with the specified filename, and let the importer write .env and report only names and status.](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/cloud-en.png)

## Tests and project resumption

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

`make test` runs the Python unit tests. `make metapipe-test` installs the optional R package and checks that its results match the pipeline scripts. When resuming, check the newest `NEXT_STEPS_*.md` under `projects/<name>/` and preserve each `round-XX` folder. [Testing guide](https://github.com/htlin222/meta-pipe/blob/main/tests/README.md) · [R package guide](https://github.com/htlin222/meta-pipe/blob/main/packages/metapipe/README.md)

To see the previous session summary, run `uv run --project tooling/python tooling/python/session_log.py --project my-meta-analysis resume` from the repository root. A project initialized with `init_project.py --mode strict` fails validation when quality requirements fail. Use `draft` for quick prototypes. It creates `DRAFT_MODE.md` to flag submission limits. [Resumption and validation guide](https://github.com/htlin222/meta-pipe/blob/main/ma-end-to-end/SKILL.md)

Before submission, review figure resolution and layout and run the manuscript length, claims, and publication readiness checks. Scripted LLM steps log to `00_overview/ai_use_log.jsonl`. Use `ai_disclosure.py` to produce a RAISE disclosure table that reflects the oversight actually performed. [Figure review protocol](https://github.com/htlin222/meta-pipe/blob/main/ma-publication-quality/references/figure-review-protocol.md) · [Manuscript workflow](https://github.com/htlin222/meta-pipe/blob/main/ma-manuscript-quarto/SKILL.md)

## Releases

GitHub Actions builds `meta-pipe.skill` and a SHA-256 checksum on qualifying updates to `main`. Use Releases for downloadable artifacts and the changelog for project changes. [Release workflow](https://github.com/htlin222/meta-pipe/blob/main/.github/workflows/release-skill.yml) · [Releases](https://github.com/htlin222/meta-pipe/releases) · [Changelog](https://github.com/htlin222/meta-pipe/blob/main/CHANGELOG.md)
