# Project Pulse Implementation Plan

## Summary

Build a lightweight static Project Pulse dashboard that helps contributors see project ownership, status, recent activity, and priority at a glance. The result is a responsive frontend in `app/index.html`, `app/styles.css`, and `app/project-data.json`, plus a VS Code launch entry named **Run Project Pulse Dashboard** in `.vscode/launch.json`.

Project data must be loaded over the local server and rendered as visible cards. Do not implement a framework or build step.

## Ordered implementation steps

1. **Approve the data contract and UI structure.** Planner confirms the top-level JSON shape, required fields, card hierarchy, and launch behavior.
2. **Create the data model.** Coder owns `app/project-data.json` and creates a valid object containing a top-level `projects` array. Each item must include `name`, `owner`, `status`, `recentActivity`, and `priority`; `summary` may be included as an optional contributor-friendly description.
3. **Define the visual direction.** Designer specifies semantic card structure, status/priority treatments, responsive behavior, accessibility, and deterministic hooks (`.dashboard`, `.project-card`) for Coder.
4. **Implement the markup and rendering.** Coder owns `app/index.html`: use the exact title **Project Pulse**, load `styles.css` and `project-data.json`, render project cards with class `project-card`, and display name, owner, status, recent activity, priority, and summary text.
5. **Implement the polished responsive styling.** Designer owns the visual design and Coder applies it in `app/styles.css`, or Designer provides the CSS direction while Coder implements only if file ownership is delegated unchanged.
6. **Create launch support.** Coder owns `.vscode/launch.json` and adds strict JSON configuration for **Run Project Pulse Dashboard** that runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app` and uses `serverReadyAction` to open `http://localhost:%s/index.html`.
7. **Integrate and validate.** Orchestrator reviews all four files, starts the launch, confirms the dashboard—not a directory listing—is visible, and checks the final result for responsiveness and data correctness.

## Exact file assignments

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Static page shell, exact Project Pulse title, stylesheet and data references, semantic containers, and deterministic project-card rendering. |
| `app/styles.css` | Designer responsibilities; Coder implementation unless the Orchestrator assigns CSS edits to Designer | `.dashboard` and `.project-card` selectors, rounded cards, shadows, readable spacing, status/priority affordances, and responsive layout. |
| `app/project-data.json` | Coder | Strict JSON with top-level `"projects"` array and project records using the required fields. |
| `.vscode/launch.json` | Coder | Strict launch JSON with the exact name **Run Project Pulse Dashboard**, app working directory, port 5500 server command, and index.html browser action. |

## Designer responsibilities

- Define information hierarchy and card content order.
- Use clear status badges and distinct, accessible priority treatment.
- Preserve readable typography and spacing across desktop and narrow screens.
- Provide visible focus states and semantic HTML guidance.
- Keep visual affordances polished but restrained: border-radius, box-shadow, contrast, and consistent layout.
- Report design decisions and validation risks without changing files outside the assigned CSS scope.

## Coder responsibilities

- Implement `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` within assigned scopes.
- Use plain HTML/CSS/JavaScript; avoid dependencies and build tooling.
- Parse JSON and render project cards safely using text content rather than interpolated HTML.
- Keep status, recent activity, priority, owner, and any summary visible.
- Provide explicit fetch/JSON failure feedback where practical.
- Run the smallest available JSON, markup, launch, and browser checks.

## Dependencies

- Step 2 defines the JSON contract required by step 4.
- Step 3 must establish semantic hooks and card hierarchy before final styling in step 5.
- Steps 4 and 5 can proceed together only if both use the agreed markup/hooks and have non-overlapping ownership: Coder owns HTML and Designer/Coder implements CSS.
- Step 6 can proceed independently once the `app/` directory exists, but it must be sequenced after step 4's exact index filename is established.
- Step 7 depends on all app files and launch configuration being present.

## Parallel work decisions

- Create `app/project-data.json` and begin CSS/visual planning concurrently after the data contract is approved.
- Designer may prepare visual and accessibility guidance while Coder completes markup and data rendering.
- Launch configuration work may proceed in parallel with HTML/CSS implementation because it changes a separate file and only assumes `app/index.html` will exist.

## Sequential work decisions

- Coder must finish the agreed JSON shape before card rendering is connected to live data.
- HTML markup and CSS styling should be checked together because class names and `.dashboard`/`.project-card` hooks must match.
- Launch configuration must follow creation of `app/index.html`; validation must be last.
- No commit or push should occur until the Orchestrator verifies integration unless the learner explicitly controls a separate exercise phase.

## Edge cases

- No projects: show an explicit empty state rather than a blank dashboard.
- Fetch failure or malformed JSON: show a concise, visible error and do not render partial cards.
- Missing optional `summary`: fall back to a concise value based on status and recent activity.
- Missing required fields: preserve explicit fallback labels such as `Unknown` or `Not provided`.
- Status/priority values vary: badge styling must avoid assuming a fixed three-value enum.
- Small screens: cards stack and text remains readable without horizontal scrolling.
- Remote or local file opening: dashboard behavior must be validated through HTTP because `fetch()` may be restricted under `file://`.

## Validation expectations

- JSON parses and `projects` is an array.
- Every project record includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `app/index.html` contains the exact title **Project Pulse**, references `styles.css`, loads `project-data.json`, and renders elements using `project-card`.
- `app/styles.css` contains `.dashboard` and `.project-card`, plus `border-radius`, `box-shadow`, and responsive rules.
- Launch JSON parses with no comments and contains one configuration named **Run Project Pulse Dashboard**.
- The launch runs `python3 -m http.server 5500`, uses `cwd: "${workspaceFolder}/app"`, and opens `http://localhost:%s/index.html`.
- Browser validation confirms cards, status badges, owner, recent activity, priority, readable layout, and the launch opens `/index.html` rather than the app directory listing.

## Open questions

- Should `summary` be an official required field, or remain optional and use `recentActivity` as the fallback copy?
- Should status and priority use a fixed vocabulary (for example, active/at risk/on hold and high/medium/low), or allow repository-provided free-form values with neutral fallback styling?
- Is the expected launch surface VS Code **Run and Debug**, and should port 5500 remain fixed or become configurable? The brief specifies port 5500 for this exercise.
