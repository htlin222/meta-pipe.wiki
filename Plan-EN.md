# Current plan

[繁體中文](Plan)

Snapshot as of December 10, 2026 (Taipei time). The merge summary covers the latest changes to `main`. [Current PRs](https://github.com/htlin222/meta-pipe/pulls) · [Latest release](https://github.com/htlin222/meta-pipe/releases/latest)

## December 8–9 merge highlights

| Area | Changes for users | Sources |
| --- | --- | --- |
| Setup and distribution | The bilingual web frontend has a demo replay and a live mode that uses the Claude API. Agents and manual workflows share instructions, Codespaces can inject secrets, and GitHub Actions publishes skill bundles. | [#41](https://github.com/htlin222/meta-pipe/pull/41), [#48](https://github.com/htlin222/meta-pipe/pull/48), [#54](https://github.com/htlin222/meta-pipe/pull/54), [#55](https://github.com/htlin222/meta-pipe/pull/55) |
| Maintenance and credentials | LLM steps can run concurrently, and R dependencies have a dedicated installer. Local runs support 1Password references, and cloud sessions can import a key sheet. | [#51](https://github.com/htlin222/meta-pipe/pull/51), [#58](https://github.com/htlin222/meta-pipe/pull/58), [#64](https://github.com/htlin222/meta-pipe/pull/64) |
| Analysis and figures | nmakit provides Lancet and BMJ figure styles. The pipeline adds robustness, dose–response, exchangeability, and diagnostic accuracy analyses, plus an optional `metapipe` R package. Multi-arm contrasts, combination treatment labels, and convergence diagnostics were updated. | [#45](https://github.com/htlin222/meta-pipe/pull/45), [#53](https://github.com/htlin222/meta-pipe/pull/53), [#56](https://github.com/htlin222/meta-pipe/pull/56), [#59](https://github.com/htlin222/meta-pipe/pull/59), [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| Topic intake and protocol | Topic intake searches PROSPERO and PubMed and returns `UNKNOWN` if a search fails or is truncated. The protocol records prospective registration, and NMA feasibility checks when randomization occurred. | [#63](https://github.com/htlin222/meta-pipe/pull/63), [a780ca9](https://github.com/htlin222/meta-pipe/commit/a780ca9) |
| Manuscripts and examples | The neoadjuvant T-DXd NMA example accompanies Quarto and Typst fixes, manuscript length checks, and RAISE disclosure improvements. The pipeline prompts users to share completed work. | [#50](https://github.com/htlin222/meta-pipe/pull/50), [#52](https://github.com/htlin222/meta-pipe/pull/52), [#53](https://github.com/htlin222/meta-pipe/pull/53), [#56](https://github.com/htlin222/meta-pipe/pull/56), [#57](https://github.com/htlin222/meta-pipe/pull/57), [#63](https://github.com/htlin222/meta-pipe/pull/63) |
| README | The README adds an arXiv citation, light and dark showcases, a package logo wall, and an updated project logo. | [#46](https://github.com/htlin222/meta-pipe/pull/46), [#47](https://github.com/htlin222/meta-pipe/pull/47), [#60](https://github.com/htlin222/meta-pipe/pull/60), [#61](https://github.com/htlin222/meta-pipe/pull/61), [#62](https://github.com/htlin222/meta-pipe/pull/62), [#65](https://github.com/htlin222/meta-pipe/pull/65) |

### Stage 00 competitor scan

![The competitor scan verifies PROSPERO and PubMed coverage, evaluates flagged records for overlap, and checks novelty and feasibility. Failed, truncated, or unverified searches return UNKNOWN.](https://raw.githubusercontent.com/wiki/htlin222/meta-pipe/figures/topic-en.png)

When the scan flags possible overlap, review the records before proceeding or changing the question. An equivalent published review can lead to `REJECT`. [Decision rules](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md)

## PRs under review

| PR | Scope |
| --- | --- |
| [#68](https://github.com/htlin222/meta-pipe/pull/68) | Publication readiness and reproducibility checks |
| [#67](https://github.com/htlin222/meta-pipe/pull/67) | Proposed INPLASY and OSF searches and cross-registry deduplication |
| [#66](https://github.com/htlin222/meta-pipe/pull/66) | Phillippo decision threshold, MID template, and QA refinements |
| [#49](https://github.com/htlin222/meta-pipe/pull/49) | Alternate skill release PR. The current workflow landed in [#48](https://github.com/htlin222/meta-pipe/pull/48) |
| [#8](https://github.com/htlin222/meta-pipe/pull/8) | Earlier GUI PR. The optional web frontend landed in [#41](https://github.com/htlin222/meta-pipe/pull/41) |

## Open issues

The initial GUI and R package are available, with follow-up discussion in [#7](https://github.com/htlin222/meta-pipe/issues/7) and [#18](https://github.com/htlin222/meta-pipe/issues/18). See [#6](https://github.com/htlin222/meta-pipe/issues/6) for usage examples, [#37](https://github.com/htlin222/meta-pipe/issues/37) for a validation video, and [#5](https://github.com/htlin222/meta-pipe/issues/5) for AI writing quality. The screening-model evaluation and conditions for a future pilot are in [#42](https://github.com/htlin222/meta-pipe/issues/42). [Roadmap](Roadmap-EN)
