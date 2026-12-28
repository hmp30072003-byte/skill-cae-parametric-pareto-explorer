# Multi-Objective CAE Trade-Study Pareto Frontier Extractor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Selecting optimal designs from hundreds of coupled EM/thermal/structural sweep rows manually misses non-dominated Pareto candidates.

## Engineering Context
Computes exact non-dominated Pareto fronts across arbitrary minimize/maximize objectives with constraint filtering and knee-point ranking.

Key integrated APIs and concepts:
- `csv`
- `json`
- `pareto-sort`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/cae-parametric-pareto-explorer/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/extract_pareto_frontier.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (csv, json)"]
    M --> O["Structured Artifacts (pareto_candidates.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/cae-parametric-pareto-explorer` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/cae-parametric-pareto-explorer ~/.gemini/antigravity/skills/cae-parametric-pareto-explorer
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/cae-parametric-pareto-explorer .claude/skills/cae-parametric-pareto-explorer
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/cae-parametric-pareto-explorer ~/.codex/skills/cae-parametric-pareto-explorer
```

## Usage Example

```bash
python .agents/skills/cae-parametric-pareto-explorer/scripts/extract_pareto_frontier.py --input .agents/skills/cae-parametric-pareto-explorer/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/cae-parametric-pareto-explorer/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/cae-parametric-pareto-explorer/scripts/extract_pareto_frontier.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/cae-parametric-pareto-explorer/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/cae-parametric-pareto-explorer/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
