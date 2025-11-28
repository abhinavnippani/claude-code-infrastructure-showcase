# Repository Guidelines

## Project Structure & Module Organization
- `.claude/skills/` holds each skill folder with `SKILL.md` plus resource files kept under 500 lines (see README’s modular skill table).
- `.claude/hooks/` is the only executable code; it contains the TypeScript hook logic, shell wrappers, `package.json`, and the hook README that explains which lifecycle event each script serves.
- `.claude/agents/` and `.claude/commands/` are self-contained Markdown agents/commands that you copy verbatim into another project’s `.claude` directory.
- `dev/active/` demonstrates the dev-docs pattern referenced by `/dev-docs` slash commands, while the root README and `CLAUDE_INTEGRATION_GUIDE.md` explain how to wire up skills, hooks, and agents together.

## Build, Test, and Development Commands
- `cd .claude/hooks && npm install` installs the dependencies required by the TypeScript hooks before running any checks or copying scripts.
- `npm run check` runs `tsc --noEmit`, keeping the hook code in sync with the declared interfaces.
- `npm run test` feeds `skill-activation-prompt.ts` a `test-input.json` payload; create that fixture to mimic Claude’s `HookInput` before validating changes.
- Copying assets into another project follows the examples in `CLAUDE_INTEGRATION_GUIDE.md` (e.g., `cp .claude/skills/<skill> target/.claude/skills/`, then update `settings.json` with the new hook/agent entries).

## Coding Style & Naming Conventions
- Hook TypeScript uses 4-space indentation, descriptive interfaces (`HookInput`, `SkillRule`), and helper functions that keep the logic readable; follow that pattern for new `.ts` files.
- Shell scripts begin with `#!/usr/bin/env` and are named for their hook type (`skill-activation-prompt.sh`, `post-tool-use-tracker.sh`) so the hook registration is obvious.
- Markdown assets and directories use kebab-case, and each skill keeps its overview in `SKILL.md` and deeper dives in `resources/` to respect the 500-line rule.

## Testing Guidelines
- Run `npm run check` every time you edit `.ts` files and `npm run test` once you supply a representative `test-input.json`.
- Markdown assets (skills, agents, commands) have no automated suite—stream copy them into a `.claude` deployment and invoke Claude to confirm the new content loads.
- When adding new validation steps, document them here so future contributors know what to run.

## Commit & Pull Request Guidelines
- Keep commits short and sentence-cased, mirroring the existing history (“Enhance CLAUDE_INTEGRATION_GUIDE and add backend resources”).
- PRs should state what changed, why, and how you verified it (hook check, manual agent test, skill copy), and they should link to related issues or README sections.
- Attach screenshots only for UI assets and note which hook/agent consumes them so reviewers know where to look.
