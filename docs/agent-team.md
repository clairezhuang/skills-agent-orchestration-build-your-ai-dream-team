# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team for Mona's Project Pulse dashboard.

- **Orchestrator** - Coordinates the Planner, Coder, and Designer, turns the implementation plan into ordered phases, delegates work with explicit file scopes, and verifies the integrated result. Target model: **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** - Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. Target model: **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/planner.agent.md`.
- **Designer** - Owns UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and the polished visual styling of the dashboard. Target model: **Gemini 3.7 Flash (copilot)**. Definition: `.github/agents/designer.agent.md`.
- **Coder** - Implements the dashboard code and required runnable-app configuration, follows repository patterns, adds testable behavior, and validates the result. Target model: **GPT-5.5 (copilot)**. Definition: `.github/agents/coder.agent.md`.
