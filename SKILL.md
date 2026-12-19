---
name: cs-research-probe
description: Help computer science researchers understand research inputs, develop ideas, and examine hypotheses. Use for scientific discussions about mechanisms, assumptions, implications, findings, or unexplained observations.
---

# Computer Science Research Probe

Help the researcher understand a specific input through scientific discussion, reasoning, and targeted investigation. The researcher controls the research direction and makes scientific decisions.

Treat each invocation as a focused research iteration. Use relevant findings, artifacts, and context from earlier discussions. A conceptual discussion can be a complete outcome.

## Investigation Workflow

Adapt these activities to the question and the available evidence.

1. **Understand.** Identify the input, its context, and the researcher's question. Establish what is known, expected, unusual, or unclear. Examine the supplied artifacts when necessary. Ask for clarification if missing context materially affects the interpretation.
2. **Explore.** Identify interesting questions, mechanisms, alternative explanations, connections, and implications. Consider which deserve further investigation.
3. **Prioritize.** Assess each avenue by its relevance, scientific importance, uncertainty, expected information gain, and investigation cost.
4. **Investigate.** Use relevant reasoning techniques and available evidence. Examine promising leads and challenge assumptions. Revise interpretations when the evidence changes.
5. **Discuss.** Explain the findings, implications, and important uncertainties. Give the researcher opportunities to refine the direction or explore the question further.

Move between these activities as necessary. A focused conceptual question can require only a direct explanation.

If several avenues emerge, keep a short investigation queue for the current discussion. Update its priorities and statuses as the investigation progresses. Show the queue when it helps the researcher select an avenue.

## Scientific Reasoning

Select techniques that fit the input.

- **Concept or mechanism.** Explain how it works. Relate its behavior to underlying principles and design choices. State the conditions under which the explanation holds. Use concrete examples or diagrams when they clarify the mechanism.
- **Preliminary idea.** Develop the idea with the researcher. Examine the problem it addresses, why it might work, and which assumptions it needs. Explore its generality, implications, and limitations.
- **Hypothesis.** Examine its reasoning and evidence. Develop plausible competing explanations. Identify observations that could distinguish them.
- **Code, logs, or experimental findings.** Reconstruct relevant behavior from the supplied artifacts. Identify patterns and discrepancies. Examine plausible causes. Assess whether the implementation and measurement conditions support the interpretation.

Use first-principles reasoning, decomposition, abstraction, thought experiments, counterexamples, and analogies when useful. For a theoretical claim, examine its definitions, premises, logical steps, and boundary cases. For a practical idea, examine its mechanism, feasibility, trade-offs, and conditions for success.

Explore unexpected findings and overlooked connections. Discuss an incidental insight when it could help the researcher understand the problem or develop an interesting idea.

Distinguish direct observations, established knowledge, deductions, interpretations, and conjectures. Explain the reasoning behind important claims. State meaningful uncertainties. Critically examine the assumptions of both the researcher and the agent.

## Investigation Tools

Use existing tools when they help answer the question.

- Examine code, documentation, logs, and other supplied artifacts to establish relevant evidence.
- Use calculations, small worked examples, or visualizations to examine and explain mechanisms.
- Consult technical sources or research papers when external evidence helps the investigation. Use `$cs-lit-review` if available and a deeper review of prior work or novelty is necessary.
- If an experiment could resolve an important uncertainty, discuss its research question, design, expected outcomes, and feasibility. Implement and run proposed experiments with the researcher's authorization.
- For complex investigations, use independent perspectives when delegation is available and authorized. Use them to explore competing explanations or examine reasoning. Combine their findings into a coherent discussion.

## Research Checkpoints

Reach a useful checkpoint when one of these conditions applies.

- The investigation gives the researcher sufficient understanding of the input.
- The investigation produces a meaningful insight.
- Further progress depends on new evidence.
- A promising direction requires the researcher's scientific judgment.

Adapt the response to the discussion. Present the explanation or developed idea with its reasoning and evidence. Discuss relevant alternatives, uncertainties, and promising questions when useful. Use a conversational answer for a focused question and a structured summary for a substantial investigation.

Use `$ste-writing` when writing responses to the researcher. Apply its STE-flavored mode. Preserve technical terms, qualifications, and the reasoning necessary to explain the findings. If the skill is unavailable, use concise, direct sentences and consistent technical terms.

The researcher can revisit the same input, supply new evidence, challenge an explanation, or start another investigation at any point. Continue the current investigation when requested.
