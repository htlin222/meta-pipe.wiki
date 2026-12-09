# Technical debt

[繁體中文](Tech-Debt)

## Resolved issues and how to verify them

| Previous issue | Maintenance practice |
| --- | --- |
| Full-text screening used abstracts, downloads returned HTML, or reviewer 2 overwrote reviewer 1 | Check retrieved content and retrieval failures. Preserve each reviewer’s output and each shard, then reconcile PRISMA counts after merging. [#44](https://github.com/htlin222/meta-pipe/pull/44) |
| League-table direction was easy to misread, and multi-arm contrasts or combination labels broke NMA | Verify the table’s direction. Run nmakit’s multi-arm tests and check that `gemtc` outputs restore the original treatment names. [#43](https://github.com/htlin222/meta-pipe/pull/43) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| Screening scripts depended on the Claude CLI | The shared LLM adapter supports multiple backends. Repeat the screening pilot when changing models. The live web mode still uses the Claude CLI. [#55](https://github.com/htlin222/meta-pipe/pull/55) · [Web modes](https://github.com/htlin222/meta-pipe/blob/main/web/README.md) |

## Ongoing maintenance

![File handoffs: verify full texts and reconcile PRISMA counts during screening, check contrast direction and R script/package parity during analysis, and inspect rendered figures and table values in the manuscript.](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/checks-en.png)

| Area | Risk and maintenance |
| --- | --- |
| File handoffs across Python, R, and Quarto | Changes to columns, contrast direction, or filenames can yield plausible-looking errors. When a schema changes, check the fixtures, validators, and rendered tables. [#44](https://github.com/htlin222/meta-pipe/pull/44) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| NMA scripts and the optional R package | Fixes need to reach both copies. Run `make metapipe-test` after changes to check parity. [#59](https://github.com/htlin222/meta-pipe/pull/59) · [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| External search APIs and registries | Connection failures, truncation, and query-format errors affect coverage. Resolve and rerun `UNKNOWN` scans, and keep the query log. [Topic intake](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md) |
| Documentation and examples | A new method can change commands, outputs, and manuscript text together. Validate the module registry and update affected skills and runnable examples. [Module registry](https://github.com/htlin222/meta-pipe/tree/main/ma-end-to-end) |

See [Maintenance](Maintenance-EN) and [Software architecture](Head-First-Software-Architecture-EN).
