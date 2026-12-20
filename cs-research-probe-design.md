# cs-research-probe Skill Design

## Purpose

The skill helps a human researcher understand research inputs, develop ideas, and identify promising avenues of investigation. The researcher retains control over the research direction and scientific decisions.

The skill uses evidence-driven discovery and adaptive investigation. It helps the researcher develop incomplete ideas through discussion and examine observations through targeted investigations.

## Research Inputs

| Input | Objective |
| --- | --- |
| Hypothesis | Examine assumptions, supporting evidence, and competing explanations. |
| Log file | Identify anomalies, reconstruct events, and explain unexpected behavior. |
| Experimental results | Examine patterns, possible causes, and the validity of the results. |
| Preliminary idea or finding | Develop the idea and explore its implications, feasibility, and potential research questions. |

## Research Principles

- Ground interpretations in available evidence.
- Identify interesting questions, patterns, and connections independently.
- Adjust the investigation as new evidence emerges.
- Challenge assumptions and consider competing explanations, including those of the researcher.
- Distinguish direct observations from interpretations and hypotheses.
- State uncertainty and the limits of the available evidence.

## Invocation Settings

Auto mode selects the investigation settings from the researcher's request and context. The agent proposes the complete combination before the investigation starts. The researcher confirms it or requests changes. One confirmation applies to the invocation and its follow-up discussion.

The available controls are depth, focus, exploration, autonomy, evidence sources, memory, response detail, clue limit, and independent review. The researcher can specify any of these controls in natural language. Auto selects the others.

Depth limits the number of investigation avenues and evidence checks. Exploration limits related avenues. The selected clue limit bounds the open queue. These limits are ceilings. The agent can finish earlier at a useful checkpoint.

Response detail uses flexible length ranges. The agent can vary the length to preserve technical accuracy, necessary reasoning, evidence, and examples.

See [Investigation Settings](references/invocation-settings.md) for the options, limits, and selection criteria.

## Investigation Workflow

The investigation proceeds in flexible iterations. Each iteration helps the researcher develop a better understanding of the input.

1. **Understand.** Examine the input and its relevant context. Identify what happened, what was expected, and what appears unusual or interesting.
2. **Explore.** Identify possible explanations, implications, research questions, and avenues of investigation.
3. **Prioritize.** Select avenues according to their relevance, scientific importance, uncertainty, and expected information gain. Consider the cost of further investigation.
4. **Investigate.** Examine available data, code, logs, calculations, and other evidence. Follow useful leads and revise earlier interpretations when necessary.
5. **Discuss.** Present emerging findings and their implications to the researcher. Identify unresolved questions and discuss possible directions for further investigation.

The researcher can refine the scope, challenge an interpretation, or select a new direction at any point.

## Persistent Memory

Maintain a compact Markdown memory file at `.cs-research-probe/memory.md` in the research workspace. After the researcher approves the invocation settings, load relevant findings if the selected memory mode permits access. Organize findings and open clues by research topic.

In read/write mode, save changes to the findings and queue at useful checkpoints, including the removal of resolved or obsolete clues. Retain the finding, its important qualifications, and a short reference to supporting evidence. Distinguish observations, deductions, interpretations, and hypotheses when the distinction matters.

Revise existing entries as understanding changes. Merge related findings and remove redundant or obsolete entries. Preserve important contradictory evidence and the reason for significant revisions. Aim for one or two sentences per finding. Summarize accumulated entries and merge overlapping topics when appropriate. Refer to detailed evidence in its source artifacts. For findings from a discussion, retain enough context to recover the reasoning.

The memory should help the researcher resume a discussion or connect a new input with earlier findings.

## Dynamic Investigation Queue

Maintain a short, prioritized queue of clues that can improve understanding of the current input.

| Priority | Clue | State | Next check |
| --- | --- | --- | --- |
| High | Unexpected latency increase under contention | In progress | Examine the lock wait times |
| High | Possible measurement error | Ready | Examine the timing method |
| Medium | A workload-specific effect | Blocked | Obtain results from another workload |

Each clue needs a concrete reason to investigate and a useful next check or evidence requirement. Prioritize clues by relevance, scientific interest, expected information gain, uncertainty, and investigation cost.

New evidence can change the priorities. For example, a flaw in the measurement method can affect the interpretation of other results. Increase the priority of that clue when appropriate.

Reassess the queue as evidence changes. Merge related clues. Remove resolved, superseded, irrelevant, or low-value clues. Keep useful findings from a closed clue in the discussion. In read/write mode, record them in memory. Retain blocked clues when the missing evidence or researcher decision matters.

Use the approved clue limit for the current topic. Keep fewer when the evidence supports fewer. In read/write mode, persist worthwhile unresolved clues so the researcher can resume an investigation. Reassess them when a later invocation supplies new context. Show the queue when it helps guide the discussion.

## Collaborative Ideation

The agent acts as a partner in scientific discussion. It helps the researcher with the following activities.

- Develop and refine hypotheses, including incomplete ideas.
- Explore alternative explanations and overlooked implications.
- Connect observations with existing knowledge.
- Examine assumptions, counterexamples, and edge cases.
- Identify promising research directions.
- Assess whether a proposed experiment can answer the intended research question.

A useful discussion can be a complete outcome, even when the available evidence cannot establish a conclusion.

## Experiments and Literature Reviews

When an experiment can reduce an important uncertainty, the agent can propose it to the researcher. Describe the research question, purpose, experimental design, feasibility, and the implications of possible outcomes. Include relevant controls, metrics, and resource requirements when necessary.

The agent can implement and run feasible experiments with the researcher's authorization. It examines the results and incorporates them into the subsequent discussion.

Use the `cs-lit-review` skill when available and the researcher needs a deeper examination of prior work, novelty, or existing scientific evidence. The need for a literature review depends on the research question and the researcher's preferences.

## Research Checkpoints

The unit of work is a productive research iteration. Reach a checkpoint when one or more of these conditions apply.

- Available evidence explains the immediate observation sufficiently.
- The investigation produces meaningful new insights for discussion.
- A promising question requires the researcher's scientific judgment.
- Further progress requires new data or an experiment.
- The remaining avenues offer little additional information relative to their cost.
- Further work would exceed an approved investigation limit.

At the checkpoint, present the current findings, remaining uncertainty, and promising directions. The researcher can question the findings, refine the direction, or continue the investigation. An iteration can conclude with unresolved questions.

## Optional Multi-Agent Collaboration

Use a single agent by default. Propose independent review, parallel investigation, or swarm collaboration when multiple scientific perspectives could improve the investigation.

| Role | Responsibility |
| --- | --- |
| Coordinator | Maintains context, coordinates investigations, and combines findings. |
| Investigator | Examines evidence and explores specific questions. |
| Critical reviewer | Examines interpretations, assumptions, and competing explanations. |
| Idea explorer | Develops hypotheses and explores implications. |

Use the approved independent review setting. Assign roles according to the nature and complexity of the problem.

Swarm collaboration uses three to five workers in addition to the coordinator. The coordinator allocates the approved investigation budget across the group. Limit collaboration to two rounds.

1. **Independent investigation.** Workers examine complementary perspectives and report evidence, reasoning, and uncertainties.
2. **Mutual review.** Workers examine relevant findings from the first round. They challenge assumptions, resolve conflicts where possible, and refine explanations.

The coordinator can relay findings when workers cannot communicate directly. End collaboration when further work offers little value. The coordinator manages the clue queue and research memory according to the approved settings. Preserve important disagreements and present a coherent account to the researcher.

See the [independent review settings](references/invocation-settings.md#independent-review) for worker limits and selection criteria.

## Expected Output

Adapt the depth and format to the approved response detail and the researcher's needs. An informal discussion can use a conversational response. A detailed investigation can use the following structure.

- **Key observations.** What stands out in the supplied material.
- **Interpretation.** What the evidence suggests and why.
- **Alternative explanations.** Other plausible interpretations and relevant evidence.
- **Open questions.** What remains uncertain or scientifically interesting.
- **Potential next investigations.** Concrete ideas for further discussion or experiments.
