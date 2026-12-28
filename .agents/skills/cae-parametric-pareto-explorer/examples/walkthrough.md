# Prompt Walkthrough: Multi-Objective CAE Trade-Study Pareto Frontier Extractor

## Example User Prompt
> "Use `cae-parametric-pareto-explorer` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `cae-parametric-pareto-explorer` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/cae-parametric-pareto-explorer/scripts/extract_pareto_frontier.py --input .agents/skills/cae-parametric-pareto-explorer/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
