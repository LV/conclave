# Architecture decision records

These records cover decisions that constrain future work: what was decided, why, and which alternatives were rejected.

| ADR | Status |
| --- | --- |
| [0001 — Use a command-line interface](0001-command-line-interface.md) | Accepted |
| [0002 — Combine answers with an aggregator model](0002-aggregate-answers.md) | Accepted |

## Writing an ADR

Write an ADR only for a choice that could reasonably have gone another way. Product facts, such as who Conclave is for, go in the Context of the ADRs that depend on them.

Save it as `NNNN-slug.md` in this folder, and add it to the table above. Update its status in the table whenever it changes.

The title is "ADR NNNN: " followed by the decision as an instruction, such as "Use a command-line interface". A draft can use a placeholder title until the decision is settled.

Use these sections, in this order:

- **Status:** a bold line under the title: Proposed, Accepted, or Superseded by ADR NNNN.
- **Context:** the problem and its constraints. It doesn't state or presuppose the decision, and doesn't repeat [the root `README.md`](../../README.md).
- **Decision:** what is decided, in plain sentences. A short reason can go in the same sentence as the point it explains. Fuller reasoning belongs in the Why section.
- **Why:** the reasons, and for each viable alternative considered, what it does well and the main reason it still lost. Only count an alternative as considered if the project owner weighed it; if you think of a viable one yourself, raise it with them first. If a viable alternative wasn't considered, say so and why; if you don't know why, ask the project owner rather than guess. Leave out alternatives nobody would seriously choose, and don't invent any to fill the section. End with the cost (something definitely given up) or the risk (something that might happen).
- **Open questions:** details of this decision that can wait, because the decision stands whichever way they go. Leave the section out if there are none.

While drafting, write the settled parts first. List the points the decision depends on under "To be decided" in the Decision section, and resolve them all before accepting. Points that can wait, or are better decided later, go in the Open questions section.

An accepted ADR records what was decided at the time. Fix typos and wording in place, as long as the edit doesn't change what was decided or why. To change a decision, write a new ADR, and set the old one's status to "Superseded by ADR NNNN".

ADRs are mainly context for coding agents, but must be easy for a person to read. Keep them short ([ADR 0001](0001-command-line-interface.md) is about 280 words), use plain language, and explain any jargon. Cite only the earlier ADRs that constrain this one, and only the parts that do, without changing what they say. Cut any sentence the reader wouldn't miss.
