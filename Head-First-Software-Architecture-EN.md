# Reading meta-pipe through Head First Software Architecture

[繁體中文](Head-First-Software-Architecture)

A team can resume the same review from a terminal or with a different agent because stage outputs live in the project folder. In the terms of *Head First Software Architecture*, changing those file handoffs is an architectural decision because it affects the entire pipeline. Changing a figure’s colors is usually a local design decision.

## Architectural characteristics

Architectural characteristics describe the qualities a system needs to preserve. Three drive meta-pipe’s module boundaries and tooling.

| Characteristic | How meta-pipe supports it |
| --- | --- |
| Reproducibility | Preserve each round, record analysis settings, and lock Python and R dependencies. |
| Auditability | Trace manuscript results to screening decisions, extraction sources, and analysis outputs. Check stage artifacts and record scripted AI use for RAISE disclosure. |
| Portability | Use `AGENTS.md` and stage skills as shared instructions. Swap LLM backends and run stage checks directly from a terminal. |

## Logical components and architectural style

Cohesion keeps a stage’s instructions, commands, and templates together. Stages pass BibTeX, CSV, YAML, and analysis outputs to reduce direct dependencies on each other. The resulting style is a file-based pipeline. Python handles search, screening, and extraction. R runs analyses, and Quarto assembles the methods and results into a manuscript.

```mermaid
flowchart TB
    UI["Terminal or coding agent"] --> S["Stage instructions and orchestration"]
    S --> P["Python search, screening, and extraction"]
    P --> F["Project stage files"]
    F --> R["R analyses and figures"]
    R --> Q["Quarto manuscript"]
    P --> L["Configurable LLM backend"]
    F --> G["Shared stage checks"]
```

## Architectural decisions and trade-offs

An architectural decision record keeps the context, choice, and consequences together so maintainers can revisit them. The linked pull requests also preserve the reasons behind changes.

| Context | Decision | Trade-off |
| --- | --- | --- |
| Reviews need to be handed off and resumed | Save stage outputs under `projects/<name>/` and check them with `make status` and `make check-stage` | Outputs are easy to inspect. Handoffs depend on consistent filenames and schemas. |
| Teams use different agents or models | Route scripted LLM steps through `llm_backend.py` and have Claude Code hooks call shared checks | Backends are replaceable. Changing models calls for a new screening pilot because compatible backends can produce different decisions. |
| R users need a direct NMA interface | Offer an optional `metapipe` R package alongside the stage scripts | Both entry points can reuse the methods. Fixes must reach both and pass parity tests. |

Two principles follow from these decisions. Every choice has a cost, such as the schema maintenance that comes with resumable file handoffs. And preserving why a change was made helps later maintainers keep important conventions, such as the league-table orientation that was corrected after readers could easily invert the comparisons. [Agent portability](https://github.com/htlin222/meta-pipe/blob/main/docs/AGENT_PORTABILITY.md) · [R package](https://github.com/htlin222/meta-pipe/blob/main/packages/metapipe/README.md) · [Technical debt](Tech-Debt-EN)
