# Capacity Planning Tool

Capacity Planning Tool is a JSON-in / JSON-out planning CLI. The current version supports both the legacy single-pool planner shape and the shipped v2 `rd_org` modes, evaluates whether a roadmap fits within available capacity, keeps optional business-goal and bounded deterministic replanning support for `capacity_check`, and runs deterministic dependency-aware feasibility for `planning_schedule`.

The living product overview now lives in [`docs/product.md`](docs/product.md). Use that file as the source of truth for current scope, constraints, and next steps.

## Web UI

The project includes a thin web interface for interactive planning. It wraps the existing planner with no duplicated logic.

```bash
# Start the UI server
PYTHONPATH=src python3 -m capacity_planning_tool.server
# or: make serve

# Open http://127.0.0.1:8000 in your browser
```

The UI lets you:
- Paste, upload, or drag-drop planning input JSON
- Edit key planning fields in a structured form
- Run the planner and inspect results (feasibility, utilization, scope decisions, function bottlenecks, business goals, dependency checks)
- Compare the original roadmap against the selected plan to see how demand, utilization, buffer, and scope changed in `capacity_check`
- Copy or download raw output JSON

### Architecture

- **Backend**: A minimal Flask server (`server.py`) with two API endpoints: `POST /api/plan` (runs the planner) and `GET /api/examples` (loads example inputs). All calculations stay in the Python planner.
- **Frontend**: A single `ui/index.html` file with embedded CSS and vanilla JavaScript. No build step, no npm, no framework dependencies.
- **Dependency**: Flask is the only new runtime dependency.

## Quick Start

```bash
PYTHONPATH=src python3 -m capacity_planning_tool --input examples/feasible_plan.json
PYTHONPATH=src python3 -m capacity_planning_tool --input examples/goal_driven_plan.json
PYTHONPATH=src python3 -m capacity_planning_tool --input examples/infeasible_plan.json --log-level INFO
```

Normal CLI runs default to warning-level logging so stdout stays clean JSON. Use `--log-level INFO` when you want runtime trace output, or `--quiet` to suppress everything except errors.

Additional v2 schema examples live in `examples/v2_rd_org_capacity_check.json` and
`examples/v2_rd_org_planning_schedule.json`. A month-focused automatic derivation example also lives
in `examples/v2_rd_org_month_auto_capacity_check.json`, a function-estimate example lives in
`examples/v2_function_estimates_capacity_check.json`, and a dependency-pressure planning example
lives in `examples/v2_rd_org_planning_schedule_dependency_only.json`. They are useful for contract
and validation work while the planner is still transitioning from the legacy input shape, and they
now demonstrate both v2 output modes, automatic working-day, holiday, vacation, and sick-day
derivation from `rd_org.country_profiles`, plus deterministic planning-schedule dependency
evaluation.

The shipped v2 output contract is mode-specific:

- `capacity_check` returns shared top-level context plus nested `baseline_plan` and `selected_plan`
- `planning_schedule` returns the evaluated plan directly, including dependency-rule status and violations
- business-goal assessment and bounded replanning remain part of shipped `capacity_check` during the v2 transition

## Shortcuts

```bash
make bootstrap
make test
make check
make ci
make run-feasible
make run-infeasible
```

`make check` is the closest local equivalent of CI. Run `make bootstrap` once to create
`.venv` and install the Python dev dependencies used by the checks. The UI test also requires a
local `node` installation.

## Development

```bash
make test
make ui-test
make lint
make typecheck
make check
```

## Documentation

- [`docs/product.md`](docs/product.md)
  Living product overview: goal, current shape, constraints, and next steps.
- [`docs/assumptions.md`](docs/assumptions.md)
  Current formulas, assumptions, and behavior notes.
- [`docs/ui_json_spec.md`](docs/ui_json_spec.md)
  The human-readable guide for the future JSON-first UI contract.
- [`.codex/skills/github-shipping/SKILL.md`](.codex/skills/github-shipping/SKILL.md)
  Shared shipping workflow skill for collaborators using Codex-style tooling.
- [`.codex/skills/repo-review/SKILL.md`](.codex/skills/repo-review/SKILL.md)
  Findings-first repo review skill for PRs and code changes.
- [`.codex/skills/ui-handoff/SKILL.md`](.codex/skills/ui-handoff/SKILL.md)
  UI implementation skill aligned to the repo's JSON UI handoff spec.
- [`AGENTS.md`](AGENTS.md)
  Minimal repository instructions for agents working in this codebase.
- [`specs/ui_handoff_v1.json`](specs/ui_handoff_v1.json)
  Machine-readable UI handoff spec for agent-built and human-facing interfaces.

Repo-local skills are the supported Codex workflow surface for this repo. Legacy prompt shortcuts are intentionally removed so shipping, review, and UI delegation guidance live in one place.

## Project Rules

- Runtime defaults live in `config/defaults.json`.
- Logging defaults and replanning policy defaults also live in `config/defaults.json`.
- Machine-readable inputs and outputs stay in JSON.
- Formulas and planning assumptions live in Markdown docs.
- Example JSON inputs live in `examples/`.

## License

Apache-2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
