# AI-assisted development

## Evidence policy

The repository already contains `AGENTS.md`, `CLAUDE.md`, `CHATGPT.md`, `HANDOFF.md`, `DECISIONS.md`, `ROADMAP.md` and `ASSET_WORKFLOW.md`. Together they are the source of truth for agents and preserve context across handoffs.

The owner reports using Codex, Claude Code and ChatGPT. This audit records only repository-visible evidence and current command results. Historical prompts, human reviews and measurements are not reconstructed when they are not present in the files.

## Working loop

1. Read the handoff and relevant decision.
2. Inspect the real scene, script and tests.
3. Make one incremental change with an acceptance criterion.
4. Run the Godot suite that exercises the affected system.
5. Capture visual evidence when appearance changes.
6. Update handoff, changelog, TODO and decisions when applicable.

## Human responsibility

The owner decides scope, approves assets, validates gameplay feel and accepts publication claims. A test is considered evidence only when its command result is recorded.
