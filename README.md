# cs-research-probe

An agent skill for computer science research. It supports Codex and Claude Code. Use it to develop preliminary ideas, examine hypotheses, understand technical mechanisms, and investigate unexpected findings.

Each invocation is a focused research discussion. You supply the input and guide the research direction. The skill helps you reason about it, examine relevant evidence, and identify promising questions.

## What it can help with

- **Understand a mechanism.** Explain how an algorithm or system works and why it behaves in a particular way.
- **Develop an idea.** Explore its assumptions, feasibility, variations, and possible research contributions.
- **Examine a hypothesis.** Consider competing explanations and the evidence that could distinguish them.
- **Investigate an observation.** Examine code, logs, or experimental results to explain unexpected behavior.

## Installation

You need Codex or Claude Code with skill support. This repository contains skill instructions and reference documents. It requires no build step or additional software.

Clone or download this repository. Copy `SKILL.md` and the `references/` directory into a folder named `cs-research-probe` in the skill location for your agent.

| Agent | All projects | One project (relative to the project root) |
| --- | --- | --- |
| Codex | `~/.agents/skills/cs-research-probe/` | `.agents/skills/cs-research-probe/` |
| Claude Code | `~/.claude/skills/cs-research-probe/` | `.claude/skills/cs-research-probe/` |

Run the following commands from the downloaded repository to install the skill for all your projects. Select the destination for your agent.

**macOS or Linux**

```sh
# Codex
skill_dir="$HOME/.agents/skills/cs-research-probe"
# Claude Code: use this destination instead
# skill_dir="$HOME/.claude/skills/cs-research-probe"

mkdir -p "$skill_dir"
cp SKILL.md "$skill_dir/"
cp -R references "$skill_dir/"
```

**Windows (PowerShell)**

```powershell
# Codex
$skillDir = Join-Path $HOME '.agents\skills\cs-research-probe'
# Claude Code: use this destination instead
# $skillDir = Join-Path $HOME '.claude\skills\cs-research-probe'

New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
Copy-Item -LiteralPath 'SKILL.md' -Destination $skillDir
Copy-Item -LiteralPath 'references' -Destination $skillDir -Recurse -Force
```

If the skill does not appear, restart your agent. See the [Codex skill documentation](https://developers.openai.com/codex/skills) or the [Claude Code skill documentation](https://code.claude.com/docs/en/skills).

## Usage

Open your agent in the research workspace. Invoke the skill with your input or question.

**Codex**

```text
$cs-research-probe Explain why this scheduling algorithm might increase tail latency.
```

**Claude Code**

```text
/cs-research-probe Explain why this scheduling algorithm might increase tail latency.
```

The following examples show other research questions. Use the invocation prefix for your agent.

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
| Independent review | Off, reviewer, parallel, swarm |

The [settings reference](references/invocation-settings.md) explains the selection criteria and investigation limits. The response length ranges are flexible to preserve technical accuracy and necessary explanations.

### Multi-agent investigation

The independent review setting controls how many agents take part in an investigation.

| Mode | Workers | Collaboration |
| --- | ---: | --- |
| Off | 0 | The main agent handles the question. |
| Reviewer | 1 | A reviewer examines the reasoning and competing explanations. |
| Parallel | 2–3 | Investigators examine distinct questions independently. |
| Swarm | 3–5 | Workers examine complementary questions and review each other's findings. |

Use swarm for complex questions where interaction between scientific perspectives can improve the explanation. Auto mode can propose swarm when the available delegation tools support it. You can also request it explicitly.

```text
$cs-research-probe Critique this distributed cache design under skewed
workloads. Use deep depth and a swarm of four workers.
```

In Claude Code, use `/cs-research-probe` with the same request. Confirm the proposed settings before the investigation starts.

The coordinator assigns questions and combines the findings. The swarm can use up to two rounds. Workers first investigate independently. If useful, they then review and refine each other's findings. The approved investigation budget applies to the whole group. For example, deep depth allows up to five avenues and twelve evidence checks across the coordinator and workers.

The coordinator retains important disagreements, manages the clue queue, and updates memory according to the approved settings. If the available tools cannot support swarm, the agent proposes a compatible mode.

## Research memory

The skill stores useful findings and unresolved clues in `.cs-research-probe/memory.md` inside your research workspace. It groups entries by topic, updates earlier findings as evidence changes, and removes obsolete clues.

Both agents use the same workspace memory file. The following modes control this skill's research state.

- **Read/write** resumes previous findings and updates the file at research checkpoints.
- **Read-only** retrieves previous findings without modifying the file.
- **Off** leaves the memory file untouched.

The memory can contain unpublished research ideas and results. This repository ignores `.cs-research-probe/`. Add that rule to your own research project's `.gitignore` if you want to keep its memory files out of version control.

## Optional integrations

The skill uses the host agent's capabilities for code inspection, source searches, calculations, and other relevant investigations. Tool availability depends on your agent and its configuration.

- The `cs-lit-review` skill supports deeper literature reviews when it and its research tools are available.
- The `ste-writing` skill supports concise technical writing when available. The base skill includes simple writing guidance for other environments.

## Contributing

See [AGENTS.md](AGENTS.md) for contributor guidelines and the [design document](cs-research-probe-design.md) for the research principles and workflow. Use representative research inputs to test changes to the skill.
