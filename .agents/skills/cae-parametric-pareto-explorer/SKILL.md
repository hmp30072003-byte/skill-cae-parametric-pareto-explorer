---
name: cae-parametric-pareto-explorer
description: "Multi-Objective CAE Trade-Study Pareto Frontier Extractor. Use when the user asks to automate multi-objective cae trade-study pareto frontier extractor, run cross ide agents workflows (csv, json, pareto-sort), or generate validated engineering outputs (pareto_candidates.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# Multi-Objective CAE Trade-Study Pareto Frontier Extractor

## Purpose
Selecting optimal designs from hundreds of coupled EM/thermal/structural sweep rows manually misses non-dominated Pareto candidates.

## Engineering Context
Computes exact non-dominated Pareto fronts across arbitrary minimize/maximize objectives with constraint filtering and knee-point ranking.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `extract_pareto_frontier.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/extract_pareto_frontier.py`

| Flag | Description |
| --- | --- |
| `--sweep-csv` | CLI parameter for `extract_pareto_frontier.py` |
| `--objectives-json` | CLI parameter for `extract_pareto_frontier.py` |
| `--dry-run` | CLI parameter for `extract_pareto_frontier.py` |
| `--output` | CLI parameter for `extract_pareto_frontier.py` |

Example invocation:
```bash
python .agents/skills/cae-parametric-pareto-explorer/scripts/extract_pareto_frontier.py --input .agents/skills/cae-parametric-pareto-explorer/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `pareto_candidates.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
