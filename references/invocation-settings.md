# Investigation Settings

## Automatic Selection and Confirmation

Auto selects the settings for each invocation from the supplied request and conversation. Honor settings the researcher states explicitly. Infer the others from the question, complexity, available evidence, and need for exploration.

Before reading the research memory or starting the investigation, show one concise proposal with all selected settings. Give a short reason for the combination. Ask the researcher to accept it or change individual settings. Wait for explicit acceptance of the proposed combination. If the researcher requests changes, show the revised combination and wait for acceptance. If the researcher also authorizes the changes, start the investigation.

Use the accepted settings throughout the invocation and its follow-up discussion. A new invocation requires a new proposal. Apply explicit changes from the researcher during the investigation. If the agent needs to exceed an accepted limit, reach a checkpoint and request approval for the change.

For example, an unexpected experimental result might warrant this combination.

- Depth: Focused
- Focus: Investigate
- Exploration: Balanced
- Autonomy: Investigate
- Evidence: Workspace
- Memory: Read/write
- Response detail: Normal
- Clue limit: 5
- Independent review: Off

The requested settings govern the whole investigation, including any delegated work. Select a combination that the available tools support. If explicit preferences conflict, explain the conflict and propose compatible settings. Acceptance of the settings gives scope for the investigation. Obtain the researcher's authorization for proposed experiments separately.

## Depth

| Level | Investigation avenues (maximum) | Evidence checks (maximum) | Expected outcome |
| --- | ---: | ---: | --- |
| Quick | 1 | 2 | Explain the central question and relevant uncertainty. |
| Focused | 3 | 6 | Develop the explanation, examine assumptions, and consider plausible alternatives. |
| Deep | 5 | 12 | Examine important mechanisms, alternatives, boundary conditions, and implications. Identify unresolved uncertainties. |

An avenue is a distinct line of investigation. An evidence check is a targeted attempt to answer a specific question. Examples include tracing a code path, testing a worked example, and checking a claim against a paper. Count related tool calls for one check together.

Track avenues and checks across the invocation, including follow-up discussion and delegated work. Use the limits as ceilings. Stop earlier when the investigation reaches a useful checkpoint. For a simple conceptual explanation, evidence checks can be unnecessary.

Choose quick for a specific, readily explainable question. Choose focused when the question needs several checks or plausible explanations. Choose deep when its complexity or uncertainty warrants a more extensive investigation.

## Focus

| Mode | Expected outcome |
| --- | --- |
| Explain | Explain the mechanism, underlying principles, and applicable conditions. |
| Ideate | Refine the idea, explore meaningful variations, and identify potential research contributions. |
| Investigate | Examine evidence, identify plausible causes, and distinguish competing explanations. |
| Critique | Examine important assumptions, counterexamples, limitations, and feasibility. |
| General | Combine the relevant reasoning approaches. |

Select the focus that best matches the request. Use general when the request benefits from several approaches.

## Exploration

| Level | Limit |
| --- | --- |
| Narrow | Stay within the central research question. |
| Balanced | Explore up to two related avenues beyond the central question. |
| Broad | Explore up to four related avenues, including unexpected findings or connections to other research problems. |

Count all central and related investigation avenues toward the depth limit. Exploration limits avenues beyond the central question. Apply both limits. Each additional avenue must contribute to understanding the input.

Choose narrow for a specific explanation. Choose balanced for typical investigations. Choose broad when the researcher wants to explore an idea or its implications.

## Autonomy

| Mode | Permitted behavior |
| --- | --- |
| Discussion | Reason from supplied inputs and permitted memory. Use conceptual examples and thought experiments. |
| Investigate | Examine permitted evidence sources and use relevant investigation tools. |

In discussion mode, examine artifacts explicitly supplied by the researcher. Additional evidence collection requires investigate mode. Apply the evidence settings when gathering evidence. If the researcher authorizes independent review, apply the same autonomy and evidence restrictions to those agents.

Choose discussion when conceptual reasoning can answer the question. Choose investigate when examining evidence could materially improve the explanation.

## Evidence

| Mode | Available evidence |
| --- | --- |
| Supplied | Researcher-supplied inputs and the discussion context. |
| Workspace | Supplied inputs and relevant local files. |
| Literature | Supplied inputs and external scientific sources. |
| Mixed | All these sources. |

Select the smallest set of sources that can answer the question. Memory access follows its separate setting. A reference in memory can suggest a useful check. Gathering the referenced evidence still requires the applicable evidence setting.

Use targeted literature checks within the depth budget. If a broad literature review is necessary, discuss its scope with the researcher and use the literature review skill when available.

## Memory

| Mode | Behavior |
| --- | --- |
| Read/write | Read relevant findings. Save significant findings and queue changes at checkpoints. |
| Read-only | Read relevant findings. Maintain any queue changes only in the current discussion. |
| Off | Leave the memory file unread and unchanged. Maintain the queue only in the current discussion. |

Use read/write by default for research that benefits from continuity. Choose read-only if earlier findings are useful but the current discussion is exploratory and does not warrant persistent changes. Choose off when earlier research state is irrelevant or the researcher wants an independent investigation.

In off mode, leave the memory file unread and unchanged. In read-only mode, leave it unchanged.

## Response Detail

| Level | Approximate length | Expected content |
| --- | --- | --- |
| Concise | 150–300 words | Main explanation, reasoning, and important uncertainty. |
| Normal | 300–700 words | Explanation, relevant evidence, reasoning, and implications. |
| Detailed | 700–1,500 words | More extensive reasoning, examples, alternatives, and important uncertainties. |

These ranges are flexible guidance. Use fewer words when the explanation is complete. Exceed the range when technical accuracy, evidence, equations, or examples require more space. Preserve the reasoning and qualifications that affect the findings.

Choose detail independently of investigation depth. A deep investigation can have a concise summary. A direct conceptual question can need a detailed explanation.

## Clue Limit

Choose a maximum number of open clues for the current research topic.

| Size | Maximum open clues |
| --- | ---: |
| Compact | 2 |
| Standard | 5 |
| Extended | 8 |

The limit includes ready, in-progress, and blocked clues. Reassess and merge existing clues when necessary. Keep the most valuable clues and retain any significant findings from removed clues. Each retained clue must meet the admission criteria in the skill.

Choose compact for a narrow question. Choose standard for typical investigations. Choose extended when several distinct, useful clues need attention. A queue can contain fewer clues than its limit, including zero.

## Independent Review

| Mode | Delegation limit | Purpose |
| --- | ---: | --- |
| Off | 0 | A single agent handles the investigation. |
| Reviewer | 1 | One independent reviewer examines interpretations, assumptions, and competing explanations. |
| Parallel | 2–3 | Independent investigators examine distinct avenues. |
| Swarm | 3–5 | Workers refine findings through independent investigation and mutual review. |

Choose off by default. Propose a reviewer when independent scrutiny could materially improve a difficult interpretation. Propose parallel investigation when distinct avenues can benefit from separate perspectives. Propose swarm when a complex question benefits from interactions between different scientific perspectives.

For parallel or swarm mode, include the specific worker limit in the proposal. The coordinating agent is separate from the workers. Select a mode and worker limit that the host supports. If delegation is unavailable or insufficient, propose a compatible mode.

Use delegation only after the researcher accepts the settings. The depth, evidence, autonomy, and exploration limits apply to the combined work. Allocate investigation avenues and evidence checks among the coordinator and workers within the approved limits. Track their combined use. Each worker reports its findings, evidence, uncertainties, and checks used. Workers send proposed clues and findings to the coordinator. Only the coordinator updates the shared queue and persistent research state, according to the approved memory mode.

### Swarm

Use the host agent's delegation tools to coordinate up to two rounds of work with the approved worker limit of three to five. Include all workers started during the invocation in this limit. Workers receive the relevant context, their assigned question, and their investigation limits. Keep delegation under the coordinator's control.

1. **Independent investigation.** Assign complementary perspectives, such as conceptual reasoning, examination of evidence, alternative explanations, and critical review. Request independent findings.
2. **Mutual review.** If it would improve understanding, share relevant findings among workers. Ask them to examine conflicts, refine explanations, or assess new clues. Use peer communication if available. Otherwise, relay summaries through the coordinator.

Reuse workers when the host permits further assignments. If this is unavailable, allocate worker slots for mutual review before starting the first round. Use only the remaining investigation budget in the second round. End collaboration earlier if the findings suffice or further work offers little value.

Evaluate the findings according to the evidence and reasoning. Preserve important disagreements and uncertainty. Merge redundant clues and retain only those that satisfy the approved clue limit and admission criteria. Present one coherent explanation or discussion to the researcher.
