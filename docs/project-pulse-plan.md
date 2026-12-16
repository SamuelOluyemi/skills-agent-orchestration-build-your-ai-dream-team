# Project Pulse Implementation Plan

## Summary

Project Pulse is a lightweight, static dashboard that gives Mona's contributors a quick view of active team projects. It will present a clear "Project Pulse" title, multiple project cards, project ownership, status, recent activity, and priority/risk information in a polished, accessible, responsive interface.

The implementation has four deliverables:

- `app/index.html`: dashboard structure and client-side rendering of project data
- `app/styles.css`: visual hierarchy, card and badge styling, responsiveness, and accessibility support
- `app/project-data.json`: the top-level `projects` data source
- `.vscode/launch.json`: a strict-JSON VS Code launch configuration that serves `app/` and opens `/index.html`

The app must be dependency-free and run under a static HTTP server. No build system or framework is required.

## Ordered implementation phases

### Phase 1: Confirm requirements and ownership

1. The Orchestrator reviews `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, `.github/copilot-instructions.md`, and this plan.
2. The Orchestrator confirms the four-file scope and keeps the implementation static and dependency-free.
3. The Planner's completed plan is treated as the source for sequencing and file ownership.

**File assignments:** Read-only review of brief, step, repository conventions, and existing agent definitions. No implementation files are changed in this phase.

**Outcome:** A shared requirement boundary and explicit work ownership.

### Phase 2: Define the dashboard design

1. The Designer determines the visual hierarchy, card layout, status/priority affordances, color contrast, spacing, typography, and responsive behavior.
2. The Designer specifies the required hooks: `.dashboard`, `.project-card`, status badges, and any supporting card sections.
3. The Designer defines accessible markup conventions to guide the Coder, including semantic headings, readable text, keyboard-safe links or controls, and meaningful status text.
4. The Designer provides responsive and empty/error-state decisions without changing files owned by the Coder.

**File assignments:** The Designer owns design decisions for `app/index.html` and `app/styles.css`, but does not need to write implementation files if work remains delegated to the Coder. The final implementation remains owned by the Coder.

**Outcome:** A concrete design direction that the Coder can implement consistently.

### Phase 3: Create the project data contract

1. The Coder creates `app/project-data.json`.
2. The Coder defines a top-level `projects` array.
3. Every entry includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
4. The Coder includes several plausible representative projects so the dashboard demonstrates the full card layout.

**File assignments:**

- `app/project-data.json`: Coder only

**Outcome:** Valid JSON that establishes the exact data shape consumed by `app/index.html`.

### Phase 4: Implement the static markup and rendering

1. The Coder creates `app/index.html` with the exact visible title `Project Pulse`.
2. The Coder links `app/index.html` to `styles.css`.
3. The Coder loads or fetches `project-data.json` and renders the projects.
4. The Coder renders one element with the `project-card` class for each project.
5. Each card exposes project name, owner, status, `recentActivity`, and `priority`.
6. The Coder uses semantic, readable markup and markup that supports the Designer's responsive hierarchy.

**File assignments:**

- `app/index.html`: Coder only
- `app/project-data.json`: Coder-created data dependency

**Outcome:** A working dashboard document that visibly renders project cards from JSON.

### Phase 5: Implement polished responsive styling

1. The Coder creates `app/styles.css` based on the Designer's decisions.
2. The Coder includes the `.dashboard` and `.project-card` selectors.
3. The Coder applies `border-radius`, `box-shadow`, clear typography, readable spacing, contrast-conscious colors, status and priority treatments, and a responsive layout.
4. The Coder includes graceful behavior for narrow screens and longer project names or activity text.

**File assignments:**

- `app/styles.css`: Coder only
- `app/index.html`: read as a layout contract; no overlapping edit by the Designer

**Outcome:** A polished dashboard matching the intended card-based visual direction.

### Phase 6: Add the VS Code launch configuration

1. The Coder creates `.vscode/launch.json` as strict JSON with no comments or trailing features outside the launch schema.
2. The Coder adds a configuration named `Run Project Pulse Dashboard`.
3. The configuration uses `python3 -m http.server 5500`, sets `cwd` to `${workspaceFolder}/app`, and uses `serverReadyAction` to open `http://localhost:%s/index.html`.
4. The Coder verifies that VS Code resolves the launch as an actual app URL rather than a directory listing.

**File assignments:**

- `.vscode/launch.json`: Coder only

**Outcome:** A one-command preview that opens the dashboard frontend at `index.html`.

### Phase 7: Integrate and validate

1. The Orchestrator reviews the integrated result for cross-file consistency.
2. The Coder runs JSON, HTML linkage, launch, and static preview checks.
3. The Designer or Coder verifies visual hierarchy, accessibility, card rendering, and responsive behavior.
4. The learner reviews the result and controls all Git staging, committing, and pushing.

**File assignments:** Validation reads all four implementation files. No agent stages, commits, or pushes.

**Outcome:** A complete dashboard with an independently verifiable preview.

## File assignments

| File | Primary owner | Responsibilities | Input dependencies |
|---|---|---|---|
| `app/index.html` | Coder | Exact title, stylesheet link, JSON reference/loading, semantic structure, and `project-card` rendering | Designer decisions; `project-data.json` schema |
| `app/styles.css` | Coder | `.dashboard`, `.project-card`, status/priority styling, border radius, shadows, responsive layout, contrast | `app/index.html` structure |
| `app/project-data.json` | Coder | Top-level `projects` array and complete project objects | Brief and agreed field names |
| `.vscode/launch.json` | Coder | Strict JSON preview configuration for port 5500, app working directory, and `/index.html` browser URL | Working static app layout |

The Orchestrator owns coordination only and does not modify implementation files. The Planner owns the plan only. The Designer owns design decisions and guidance, not final file writes unless later explicitly assigned. The Coder owns final implementation for the assigned files.

## Designer responsibilities

- Establish a clear title-and-card information hierarchy.
- Define the layout for project name, owner, status, recent activity, and priority.
- Define visually distinct and textually explicit status and priority treatments.
- Define `.dashboard` and `.project-card` visual behavior.
- Specify rounded corners, shadows, spacing, readable typography, and a consistent color palette.
- Make the layout responsive for desktop, tablet, and mobile widths.
- Prioritize accessible contrast and avoid conveying status with color alone.
- Prefer semantic structure and labels that remain clear to assistive technologies.
- Preserve deterministic hooks required by the brief and validation checks.
- Report design decisions and validation recommendations to the Orchestrator.

## Coder responsibilities

- Implement only the files assigned in the file table.
- Create the JSON data contract before rendering code depends on it.
- Implement visible project cards using the exact `project-card` class.
- Use `fetch` or another static-app-compatible approach to reference `project-data.json`.
- Include the exact title `Project Pulse`.
- Include `.dashboard` and `.project-card` styling with polished, responsive CSS.
- Create `.vscode/launch.json` with strict JSON and the required launch name, command, working directory, and URL.
- Validate syntax and behavior before reporting completion.
- Do not stage, commit, or push work; leave Git operations to the learner.

## Dependencies

- `app/index.html` depends on the final JSON field names and file location.
- `app/styles.css` depends on the markup structure and required CSS hooks.
- `.vscode/launch.json` depends on `app/index.html` existing and should serve from `app/`.
- The launch URL depends on the static server port and working directory being correct.
- Integration validation depends on all four files being present.
- The repository-level validator depends on the final exercise state; it should be run only as instructed for the current lesson state.

## Parallel work decisions

The following work may run in parallel once the Orchestrator provides the same requirements to each agent:

- Designer: determine layout, accessibility, and responsive styling guidance.
- Coder: define a representative `app/project-data.json` data set after the field contract is confirmed.
- Coder: draft the launch configuration only after the target directory and URL conventions are confirmed.

No file is assigned to multiple agents simultaneously. Data and markup may be developed together only if the Coder owns both files; CSS work may proceed alongside JSON work because the CSS contract does not depend on specific project values.

## Sequential work decisions

- Requirements review must precede design and implementation.
- The Designer's visual decisions should precede CSS implementation.
- The JSON schema must be established before index rendering logic is finalized.
- `app/index.html` and `app/styles.css` should be implemented in coordinated sequence or as a single Coder-owned phase, because CSS hooks depend on the markup structure.
- `.vscode/launch.json` should be created after confirming the app directory and entry file.
- Integration review must follow creation of all four files.
- Preview and JSON validation must follow file creation.
- Repository validation and Git operations remain last and are controlled by the learner.

## Validation expectations

The implementation should satisfy these checks:

### Structural checks

- `app/index.html` exists and contains the exact title `Project Pulse`.
- `app/index.html` links to `styles.css`.
- `app/index.html` loads or references `project-data.json`.
- Each rendered project card has the exact class `project-card`.
- Rendered UI text includes status, `recentActivity`, and `priority` values.
- `app/styles.css` exists and includes `.dashboard` and `.project-card`.
- `app/styles.css` includes `border-radius`, `box-shadow`, and responsive layout rules.
- `app/project-data.json` parses successfully and contains a top-level `projects` array.
- Every project object contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` is strict valid JSON with no comments and includes a configuration named `Run Project Pulse Dashboard`.
- The launch configuration uses `python3 -m http.server 5500`, sets `cwd` to `${workspaceFolder}/app`, and opens `http://localhost:%s/index.html`.

### Runtime checks

- `python3 -m json.tool app/project-data.json >/dev/null` succeeds.
- `python3 -m json.tool .vscode/launch.json >/dev/null` succeeds.
- Starting `python3 -m http.server 5500 --directory app` serves the dashboard.
- Opening `http://localhost:5500/index.html` shows cards rather than a server directory listing.
- The VS Code launch also opens `http://localhost:%s/index.html`, with port 5500 selected as the server becomes ready.
- The dashboard renders correctly at desktop and narrow viewport widths.
- All card text remains readable and the layout does not overflow the viewport.

### Repository checks

- Run `bash scripts/validate-exercise.sh` from the repository root after implementation, as the repository's instructions require.
- The user should stage and commit only `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` for this dashboard task before pushing.
- Stop the preview server after visual verification.

## Edge cases

- Missing or malformed `project-data.json`: show an explicit user-facing loading or data error rather than silently empty UI.
- Empty `projects` array: show a clear empty state with no assumption that cards exist.
- A project with missing optional display text: keep the card structure intact and render a meaningful fallback such as "Not provided" or omit only the unavailable value, consistently.
- Status or priority values with unknown strings: avoid mapping every string to one fixed display style; provide a neutral fallback style and retain the original text.
- Long project names, owner names, or activity text: use wrapping and avoid fixed heights that truncate content.
- Narrow viewports: use a responsive column layout and ensure badges and card metadata wrap rather than overlap.
- Multiple projects: use a repeatable card loop and avoid hard-coding only one project.
- Reduced-motion or forced-colors preferences: keep focus and state information readable without relying on animation or color alone.
- JSON loading over `file://`: the app should be expected to run through the HTTP server, because browser file restrictions may prevent reliable JSON fetch behavior.
- Launch configuration parsing: omit comments and use valid launch schema fields only.
- Port conflict: report port 5500 as unavailable and stop for resolution; do not silently change the required launch port unless explicitly revised.
- Directory vs. entry URL: the server must use `app/` as its root and open `/index.html`, never `/app/` or a directory listing.

## Open questions

- What exact sample project names and status values should the initial dataset use?
- Should the dashboard include a separate summary count or heading, or only the project card grid described in the brief?
- Which status vocabulary should be treated as standard (for example Active, At Risk, On Hold, Complete)?
- Should priority values be categorical (`High`, `Medium`, `Low`) or numeric/risk-oriented values?
- Does `recentActivity` remain a free-form string in the initial implementation, or could it need a date/time structure later?
- Should the first view include filtering or sorting controls, or should this remain a read-only static card dashboard?
- Is any project data in addition to the required fields desired for visual display, such as summary text or progress indicators?
- Does the Designer need to make a handoff document, or is design guidance sufficient for the Coder in this exercise?
- If port 5500 is occupied, should the configuration be changed or should the learner stop the conflicting server?

The open questions do not block the baseline implementation. The Coder should use representative data and only the required fields unless the Orchestrator provides a resolved set of choices.
