# Repository overview

This is a GitHub Skills exercise repository for a Copilot CLI multi-agent workflow. The repository is a template: before learners build the exercise, it should contain the setup, custom agents, step instructions, and grading workflows, but not the learner-generated output files listed below.

The main flow is:

- `.github/agents/*.agent.md` defines the prebuilt Orchestrator, Planner, Designer, and Coder agents used through Copilot CLI.
- `.github/steps/1-step.md` through `4-step.md` are the learner-facing exercise stages.
- `.github/workflows/*-step.yml` advance and grade each stage after pushes to `main`.
- `.github/project-pulse-brief.md` is the source of truth for the Project Pulse dashboard requirements.
- `.devcontainer/` creates the Codespace environment and starts Copilot CLI.
- `scripts/validate-exercise.sh` checks the repository template and exercise text.

# Build and run commands

No package manifest or application build system is used. The dashboard is a static app served from `app/`.

Run the repository's full local validation from the repository root:

```bash
bash scripts/validate-exercise.sh
```

Useful targeted checks:

```bash
python3 -m json.tool .devcontainer/devcontainer.json >/dev/null
python3 -m json.tool .vscode/tasks.json >/dev/null
bash -n .devcontainer/postCreate.sh
bash -n .devcontainer/postStart.sh
```

After `app/project-data.json` and `.vscode/launch.json` exist, validate them with:

```bash
python3 -m json.tool app/project-data.json >/dev/null
python3 -m json.tool .vscode/launch.json >/dev/null
```

To validate the YAML workflows individually:

```bash
ruby -e "require 'yaml'; YAML.load_file(ARGV.fetch(0))" .github/workflows/1-step.yml
```

To preview the completed dashboard:

```bash
python3 -m http.server 5500 --directory app
```

Then open `http://localhost:5500/index.html`. This matches the intended VS Code launch configuration.

# Architecture and generated files

The exercise progresses through four generated learner artifacts:

1. `docs/agent-team.md` summarizes the custom agent team and model assignments.
2. `docs/project-pulse-plan.md` records the Planner's implementation phases and file ownership.
3. `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` implement and launch the dashboard.
4. `docs/final-handoff.md` records the agents, validation, and final result.

These learner files are intentionally not tracked in the template. Do not add or leave them in normal template changes unless that is the exercise's current lesson state. The step workflows watch only their expected paths.

# Project Pulse conventions

- Use a static, dependency-free implementation.
- `app/index.html` must visibly represent Project Pulse and link to `app/styles.css` and `app/project-data.json`.
- Render project cards with the exact `project-card` class.
- `app/styles.css` must include `.dashboard` and `.project-card`, with responsive styling, `border-radius`, and `box-shadow`.
- `app/project-data.json` must use a top-level `projects` array. Every project needs `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` must use strict JSON, name the configuration `Run Project Pulse Dashboard`, run `python3 -m http.server 5500`, set `cwd` to `${workspaceFolder}/app`, and open `http://localhost:%s/index.html`.

# Agent workflow conventions

- Keep the specialist definitions in `.github/agents/` prebuilt; learners orchestrate them rather than authoring them.
- The Orchestrator coordinates and reports but does not implement.
- The Planner writes plans only and must include file assignments, dependencies, parallel/sequential work, validation, and edge cases.
- The Designer owns visual and accessibility direction.
- The Coder implements assigned files and may create the launch configuration when explicitly assigned.
- Preserve non-overlapping file scopes for parallel work. Serialize work that depends on another agent's output.
- Custom agents must not stage, commit, or push; Git operations remain learner-controlled through Copilot CLI.

# Exercise validation conventions

- `.github/workflows/1-step.yml` through `4-step.yml` use path filters and exercise-toolkit/keyphrase checks. Update their generated step content when requirements change.
- Workflow keyphrase checks must use `skills/action-keyphrase-checker@v2` with `case-sensitive: false`.
- Workflow file-existence checks must use `skills/exercise-toolkit/actions/file-exists@v0.9.3`.
- Keep step instructions free of raw `git add`, `git commit`, and `git push` commands; direct learners to perform Git operations in Copilot CLI interactive mode instead.
- Keep prompt lines in `.github/steps/*.md` wrapped reasonably to avoid horizontal scrolling.
- `scripts/validate-exercise.sh` is the authoritative local consistency check. Run it after changing agent definitions, step content, dev-container setup, or workflows.
