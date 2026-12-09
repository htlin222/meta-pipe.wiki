# meta-pipe Wiki

[繁體中文](Home)

meta-pipe is an AI-assisted pipeline for systematic reviews and meta-analyses. Research teams can use Claude Code, Codex, Gemini CLI, or another coding agent, or follow each stage’s `SKILL.md` from a terminal. [Agent and manual workflows](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md)

| Page | What you’ll find |
| --- | --- |
| [Maintenance](Maintenance-EN) | Setup, API keys, tests, resuming projects, and releases |
| [Roadmap](Roadmap-EN) | Merged milestones and future directions |
| [Current plan](Plan-EN) | December merge highlights and PRs under review |
| [Technical debt](Tech-Debt-EN) | Resolved problems and remaining maintenance work |
| [Software architecture](Head-First-Software-Architecture-EN) | How stages hand off files and why the pipeline is designed this way |

## Quick start

Run these commands from the repository root, then edit `projects/my-meta-analysis/TOPIC.txt`. If you use an agent, say `Start project my-meta-analysis`. See [Maintenance](Maintenance-EN) for API key setup. [Step-by-step guide](https://github.com/htlin222/meta-pipe/blob/main/GETTING_STARTED.md)

```bash
bash setup.sh
bash verify_environment.sh
make init PROJECT=my-meta-analysis
```

## Pipeline at a glance

```mermaid
flowchart LR
    A["00–01 Topic checks and protocol"] --> B["02–05 Search, screening, and extraction"] --> C["06 Pairwise, network, or diagnostic accuracy analysis"] --> D["07–10 Manuscript, certainty, and submission checks"]
```

Stage 00 scans PROSPERO and PubMed for overlapping reviews before the feasibility assessment. The choice between pairwise and network meta-analysis is confirmed after screening. The research team resolves eligibility disagreements, verifies sources, and makes final GRADE and CINeMA judgments. [Topic intake](https://github.com/htlin222/meta-pipe/blob/main/ma-topic-intake/SKILL.md) · [Full workflow](https://github.com/htlin222/meta-pipe/blob/main/ma-end-to-end/SKILL.md)

Examples include the [ICI-TNBC pairwise analysis](https://github.com/htlin222/meta-pipe/tree/main/projects/ici-breast-cancer), [DLBCL network analysis](https://github.com/htlin222/meta-pipe/tree/main/projects/dlbcl-frontline-nma), and [neoadjuvant T-DXd network analysis](https://github.com/htlin222/meta-pipe/tree/main/projects/tdxd-neoadjuvant-bc). The [bilingual web demo](https://github.com/htlin222/meta-pipe/blob/main/web/README.md) replays the ICI-TNBC example.

The project uses an [academic and non-commercial use license](https://github.com/htlin222/meta-pipe/blob/main/LICENSE).
