# Repository Guidelines

## Project Structure & Module Organization

This repository contains an agent skill for research discussion and targeted investigation. It supports Codex and Claude Code.

- `SKILL.md` is the main skill entrypoint. It defines scientific reasoning, investigation, memory, and researcher control.
- `references/invocation-settings.md` defines the options, selection criteria, and limits for each invocation.
- `cs-research-probe-design.md` describes the research principles and intended behavior.
- `README.md` explains installation and use. `CLAUDE.md` imports these guidelines for Claude Code.

Research state belongs to the user's research workspace in `.cs-research-probe/memory.md`.

## Development & Validation

The skill consists of Markdown instructions and references. There is no build system or automated test suite.

- Run `git status --short` to examine local changes.
- Run `git diff --check` to check whitespace in tracked changes.
- If the skill-creator tools are available, run `python path/to/skill-creator/scripts/quick_validate.py .` to check the skill format.
- For a Claude Code project installation, run `claude plugin validate --strict .claude/skills` to check the skill format.
- If the STE lint tool is available, run `python path/to/ste-writing/ste-lint.py SKILL.md references/invocation-settings.md` to check the prose.

## Writing & Naming Conventions

Use clear Markdown headings, concise sentences, consistent research terms, and lowercase, hyphen-separated reference filenames. Use STE-flavored technical English where possible. Preserve technical qualifications and the distinction between observations, deductions, interpretations, and hypotheses.

Update the settings reference and design document when changes affect the behavior they describe. Keep the README accurate for public users.

Keep the common skill files compatible with both hosts. Use the supported skill format and host-independent instructions.

## Behavioral Checks

Walk through representative prompts for a conceptual explanation, preliminary idea, hypothesis, and experimental finding. Test both hosts when available. Make sure Auto mode proposes all settings and waits for confirmation before investigation. Check that memory modes, evidence scope, investigation limits, and clue limits affect behavior as documented. For swarm mode, check the combined investigation budget, worker and round limits, and coordinator control of persistent state.

Use synthetic or public examples. Keep local research memory, unpublished findings, credentials, and personal configuration out of commits.

## Commits & Pull Requests

Use short, imperative commit subjects. Recent subjects include “Add persistent research memory and clue queue” and “Add automatic investigation settings and limits.”

Keep changes focused. In pull requests, explain the reason for the change, describe the behavioral checks, and link related issues when available.
