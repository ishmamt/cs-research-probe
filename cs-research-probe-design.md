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

## Investigation Workflow

The investigation proceeds in flexible iterations. Each iteration helps the researcher develop a better understanding of the input.

1. **Understand.** Examine the input and its relevant context. Identify what happened, what was expected, and what appears unusual or interesting.
2. **Explore.** Identify possible explanations, implications, research questions, and avenues of investigation.
3. **Prioritize.** Select avenues according to their relevance, scientific importance, uncertainty, and expected information gain. Consider the cost of further investigation.
4. **Investigate.** Examine available data, code, logs, calculations, and other evidence. Follow useful leads and revise earlier interpretations when necessary.
5. **Discuss.** Present emerging findings and their implications to the researcher. Identify unresolved questions and discuss possible directions for further investigation.

The researcher can refine the scope, challenge an interpretation, or select a new direction at any point.

## Dynamic Investigation Queue

Maintain a lightweight queue of research questions and investigation avenues. Update the queue as the investigation develops.

| Priority | Avenue | Status |
| --- | --- | --- |
| High | Explain an unexpected latency increase | In progress |
| Medium | Examine the measurement method | Pending |
| Medium | Compare behavior across workloads | Pending |
| Low | Explore implications for the system architecture | Pending |

New evidence can change the relative importance of these avenues. For example, a flaw in the measurement method can affect the interpretation of all other results. The agent can give this flaw a higher priority.

Add new avenues, reorder existing ones, merge related questions, or close questions that no longer warrant investigation. Show the queue to the researcher when it helps guide the discussion.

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

Use `$cs-lit-review` when the researcher needs a deeper examination of prior work, novelty, or existing scientific evidence. The need for a literature review depends on the research question and the researcher's preferences.

## Research Checkpoints

The unit of work is a productive research iteration. Reach a checkpoint when one or more of these conditions apply.

- Available evidence explains the immediate observation sufficiently.
- The investigation produces meaningful new insights for discussion.
- A promising question requires the researcher's scientific judgment.
- Further progress requires new data or an experiment.
- The remaining avenues offer little additional information relative to their cost.

At the checkpoint, present the current findings, remaining uncertainty, and promising directions. The researcher can question the findings, refine the direction, or continue the investigation. An iteration can conclude with unresolved questions.

## Optional Multi-Agent Collaboration

Use a single agent for investigations that one agent can handle. A coordinated group of agents can examine complex problems from independent perspectives.

| Role | Responsibility |
| --- | --- |
| Coordinator | Maintains context, coordinates investigations, and combines findings. |
| Investigator | Examines evidence and explores specific questions. |
| Critical reviewer | Examines interpretations, assumptions, and competing explanations. |
| Idea explorer | Develops hypotheses and explores implications. |

Assign roles according to the nature and complexity of the problem. The coordinator presents a coherent account of the findings to the researcher.

## Expected Output

Adapt the depth and format to the researcher's needs. An informal discussion can use a conversational response. A detailed investigation can use the following structure.

- **Key observations.** What stands out in the supplied material.
- **Interpretation.** What the evidence suggests and why.
- **Alternative explanations.** Other plausible interpretations and relevant evidence.
- **Open questions.** What remains uncertain or scientifically interesting.
- **Potential next investigations.** Concrete ideas for further discussion or experiments.
