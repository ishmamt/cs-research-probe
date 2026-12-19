# cs-research-probe

A Codex skill for computer science research. Use it to develop preliminary ideas, examine hypotheses, understand technical mechanisms, and investigate unexpected findings.

Each invocation is a focused research discussion. You supply the input and guide the research direction. The skill helps you reason about it, examine relevant evidence, and identify promising questions.

## What it can help with

- **Understand a mechanism.** Explain how an algorithm or system works and why it behaves in a particular way.
- **Develop an idea.** Explore its assumptions, feasibility, variations, and possible research contributions.
- **Examine a hypothesis.** Consider competing explanations and the evidence that could distinguish them.
- **Investigate an observation.** Examine code, logs, or experimental results to explain unexpected behavior.

## Installation

You need Codex with skill support. This repository contains skill instructions and reference documents. It requires no build step or additional software.

Clone or download this repository. Copy `SKILL.md` and the `references/` directory into a folder named `cs-research-probe` in one of the following Codex skill locations.

| Scope | Installation directory |
| --- | --- |
| All projects | `~/.agents/skills/cs-research-probe/` |
| One project | `.agents/skills/cs-research-probe/` in the project root |

For example, run these commands from the downloaded repository to install the skill for all your projects.

**macOS or Linux**

```sh
skill_dir="$HOME/.agents/skills/cs-research-probe"
mkdir -p "$skill_dir"
cp SKILL.md "$skill_dir/"
cp -R references "$skill_dir/"
```

**Windows (PowerShell)**

```powershell
$skillDir = Join-Path $HOME '.agents\skills\cs-research-probe'
New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
Copy-Item -LiteralPath 'SKILL.md' -Destination $skillDir
Copy-Item -LiteralPath 'references' -Destination $skillDir -Recurse -Force
```

If the skill does not appear in Codex, restart Codex. See the [official skill documentation](https://developers.openai.com/codex/skills) for more information.

## Usage

Open Codex in your research workspace and invoke `$cs-research-probe` with your input or question.

```text
$cs-research-probe Explain why this scheduling algorithm might increase tail latency.
```

```text
$cs-research-probe Help me develop this research idea. Explore its potential
contributions and examine its assumptions.
```

```text
$cs-research-probe Investigate the unexpected result in this log.
Use workspace evidence and keep the response concise.
```

The skill proposes investigation settings in Auto mode. Confirm the proposed combination or change individual settings. The agent starts the investigation after your approval.

You can ask follow-up questions, challenge an explanation, or return with new evidence in a later invocation. The agent asks for your authorization before implementing or running proposed experiments.

## Investigation settings

Specify any preferences in natural language. Auto mode selects the remaining settings.

| Setting | Options |
| --- | --- |
| Depth | Quick, focused, deep |
| Focus | Explain, ideate, investigate, critique, general |
| Exploration | Narrow, balanced, broad |
| Autonomy | Discussion, investigate |
| Evidence | Supplied, workspace, literature, mixed |
| Memory | Read/write, read-only, off |
| Response detail | Concise, normal, detailed |
| Clue limit | Compact (2), standard (5), extended (8) |
| Independent review | Off, reviewer, parallel |

The [settings reference](references/invocation-settings.md) explains the selection criteria and investigation limits. The response length ranges are flexible to preserve technical accuracy and necessary explanations.

## Research memory

The skill stores useful findings and unresolved clues in `.cs-research-probe/memory.md` inside your research workspace. It groups entries by topic, updates earlier findings as evidence changes, and removes obsolete clues.

Memory has three modes.

- **Read/write** resumes previous findings and updates the file at research checkpoints.
- **Read-only** retrieves previous findings without modifying the file.
- **Off** leaves the memory file untouched.

The memory can contain unpublished research ideas and results. This repository ignores `.cs-research-probe/`. Add that rule to your own research project's `.gitignore` if you want to keep its memory files out of version control.

## Optional integrations

The skill uses existing Codex capabilities for code inspection, source searches, calculations, and other relevant investigations. Tool availability depends on your Codex environment.

- `$cs-lit-review` supports deeper literature reviews if you install that skill.
- `$ste-writing` supports concise technical writing if you install that skill. The base skill includes simple writing guidance for other environments.

## Contributing

See [AGENTS.md](AGENTS.md) for contributor guidelines and the [design document](cs-research-probe-design.md) for the research principles and workflow. Use representative research inputs to test changes to the skill.
