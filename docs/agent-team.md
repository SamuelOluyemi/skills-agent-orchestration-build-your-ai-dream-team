# Project Pulse agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a specialist agent team for the Project Pulse dashboard.

## Orchestrator

- **Model:** Opus 5.5
- **Source:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Coordinates the work, involves the Planner, splits work into phases, gives each specialist a clear file scope, and verifies the integrated result. The Orchestrator does not implement files itself.
- **Git control:** The learner controls staging, commits, and pushes through Copilot CLI.

## Planner

- **Model:** Opus 5.5
- **Source:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the repository and Project Pulse requirements, then creates an ordered implementation plan with file assignments, dependencies, parallel and sequential work, edge cases, and validation expectations.
- **Git control:** The learner controls staging, commits, and pushes through Copilot CLI.

## Designer

- **Model:** Gemini 3.7 Flash
- **Source:** `.github/agents/designer.agent.md`
- **Responsibility:** Defines the dashboard's visual hierarchy, usability, accessibility, responsive behavior, project cards, status badges, priority treatment, and polished styling.
- **Git control:** The learner controls staging, commits, and pushes through Copilot CLI.

## Coder

- **Model:** GPT-5.5
- **Source:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements the static dashboard and support files assigned by the Orchestrator, including `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` when assigned.
- **Git control:** The learner controls staging, commits, and pushes through Copilot CLI.

## Team workflow

The team will build Project Pulse by using the Orchestrator to ask the Planner for a practical implementation plan. The Orchestrator will then separate design decisions for the Designer from implementation work for the Coder, while keeping file scopes and dependencies explicit. The final result will be a polished static dashboard that contributors can preview from VS Code.
