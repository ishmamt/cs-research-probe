# Repository Guidelines

## Project Structure & Module Organization

This repository develops a research skill that helps researchers explore ideas, interpret evidence, and plan investigations.

- `README.md` introduces the project.
- `cs-research-probe-design.md` describes the research principles, investigation workflow, prioritization, collaboration, and expected outputs.

The project is currently at the design stage. There are no source, test, or asset directories.

## Development Commands

No build system, package manager, or runtime is configured. Use these Git commands when contributing:

- `git status --short` identifies modified and untracked files.
- `git diff` reviews changes to tracked files.
- `git diff --check` checks tracked changes for whitespace errors.
- `git diff --cached --check` checks staged changes before committing.

## Writing Style & Naming Conventions

Use Markdown with descriptive headings, concise paragraphs, and parallel list items. Prefer lowercase, hyphen-separated names for design documents, such as `cs-research-probe-design.md`. Keep standard repository filenames uppercase where applicable.

Use consistent research terminology throughout the documents. Distinguish observations, interpretations, and hypotheses. State uncertainties explicitly and keep examples grounded in plausible research scenarios.

## Testing Guidelines

There is no automated test framework or coverage requirement. Review changes for Markdown rendering, internal consistency, and broken references. Walk through representative research inputs, including hypotheses, experiment results, and logs, to verify that proposed workflow changes support evidence-driven investigation and researcher control.

## Commit & Pull Request Guidelines

Git history currently contains an initial commit only. Use short, descriptive commit subjects in the imperative mood, such as “Clarify investigation priorities.” Keep changes focused.

For pull requests, summarize the change, explain its rationale, describe how the revised workflow was reviewed, and link related issues when available. Include examples when they clarify changes in research behavior.

## Research Design

Preserve the researcher's authority over scientific decisions. Keep investigations adaptive, consider competing explanations, and prioritize avenues by relevance, uncertainty, and expected information gain. Propose and conduct experiments in accordance with the researcher's authorization. Use literature review when the research question warrants it.
