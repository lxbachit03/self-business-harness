# Business Harness Index

The business harness context lives in docs-harness/. This file is its navigation hub. Start here after [AGENTS.md](../AGENTS.md), then load only the resources needed for the request.

## Session retrieval

For a business request:

1. Follow [AGENTS.md](../AGENTS.md) and this index.
2. Read [BALE.json](BALE.json) before preparing a bounded market experiment. It defines the stages, decision gate, and proposed budget shares.
3. Record the target customer, problem, testable hypothesis, evidence, assumptions, and stop criterion. Proceed only if at least two of five prospects commit. Otherwise revise the audience or offer.
4. For a budgeted experiment, pass proposed spending shares to the finance domain through BALE.

Keep artifacts concise and in English. Keep private inputs local. Do not perform remote actions, scheduling, or publishing.

## Folder Tree

    docs-harness/
    ├── Affiliate Video Commerce/
    │   └── README.md
    ├── BALE.json
    ├── INDEX.md
    ├── plans/
    │   ├── README.md
    └── templates/plan.md

## Routing

| Intent | Resource | Guidance |
| :--- | :--- | :--- |
| Test a business idea | [BALE.json](BALE.json) | Use its customer interviews, manual prototype, paid pilot, and proceed gate. |
| Plan a budgeted experiment | [BALE.json](BALE.json) | Keep budget shares explicit and pass them to the finance domain through BALE. |
| Build the affiliate video business | [Affiliate Video Commerce](Affiliate%20Video%20Commerce/README.md) | Keep its decision map, research, product evaluations, prototypes, and experiment records in this project folder. |
| Check harness rules | [AGENTS.md](../AGENTS.md) | Follow the domain scope, privacy, and output rules. |

## Root resources

- [AGENTS.md](../AGENTS.md) — domain scope and operating rules.
- [BALE.json](BALE.json) — business experiment stages, decision gate, and budget shares.
- [Affiliate Video Commerce](Affiliate%20Video%20Commerce/README.md) — canonical map and workspace for this business.
