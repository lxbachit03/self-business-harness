# Business Plans

Keep durable business plans concise and in English. Chat with the user in their language.

## Active maps

Store current decision maps in `active/` and link them from `docs-harness/INDEX.md`. Start each map from [the plan template](../templates/plan.md). If the user designates a dedicated business folder, keep that effort's canonical map and supporting artifacts there, link it from the index, and do not keep a duplicate map under `active/`.

This repository is public. Keep business-specific plans off the public remote unless the user explicitly asks to publish them. Local commits are allowed when requested. Do not use a public issue tracker for private business decisions.

## Work through a map

- Each ticket resolves one decision or records a prerequisite task. Use `grilling`, `research`, `prototype`, or `task` as its type.
- Keep the question, type, status, and any `Blocked by` dependencies with the ticket.
- Work the lowest-numbered open, unblocked ticket first. For a `grilling` ticket, ask the user one question at a time and record their answers; do not answer for them.
- Resolve no more than one ticket per session. Add its answer and a short pointer under `Decisions so far`.
- Add newly visible decisions only when their question is precise. Leave coarser unknowns in `Not yet specified`.
- Keep external actions, purchases, publishing, and ad spend outside the plan unless separately authorized.

When every ticket is resolved or explicitly out of scope, move the map to `completed/` and update the index link. Preserve the resolved ticket history.
