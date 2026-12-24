# ADR 0002: Combine answers with an aggregator model

**Status:** Accepted

## Context

Conclave sends one prompt to several LLMs in parallel and returns one result. That result must use the same format every time, and say which models answered, even when some fail, time out, or return nothing useful.

## Decision

Another LLM, the aggregator, combines the answers into a single response that represents each perspective faithfully, including where the models disagree.

The aggregator only combines. It doesn't add its own recommendation or pick a winner, since recommending is the job of the models on the panel. It runs in a fresh session and receives the answers. It may be the same model as one on the panel, but it shares nothing with that model's session.

Conclave hides where each answer came from. It labels the answers "Answer A", "Answer B", and so on, shuffles their order, and doesn't tell the aggregator which models were on the panel. The model names are restored in the result.

The aggregator's role comes from its system prompt, which tells it to preserve the signal from every answer, including agreements and disagreements. Conclave includes a default prompt, and the user can replace it with their own.

If fewer than two models answer, or the aggregator fails, there is no combined answer. The run then fails and returns whatever answers arrived. A panel with fewer than two models is rejected before the run starts.

## Why

Combining answers was the project's premise, so no alternatives to an aggregator were considered.

If the aggregator is also on the panel, a fresh session means it doesn't remember which answer it wrote. Without model names, it can't favor a model by reputation, and a random order doesn't suggest a ranking. Code, not a model, removes the names and shuffles the answers, so they reach the aggregator unchanged.

With fewer than two answers there's nothing to combine, so the run fails rather than returning one model's answer as a combined result.

The remaining risk is that the aggregator, being a model, may smooth over disagreements or favor answers it agrees with. Hiding model names also doesn't hide clues in the text itself, such as a model naming itself or a recognizable style.

## Open questions

- Whether the aggregator also receives the original prompt, which tells it what the answers respond to but may tempt it to answer the question itself
