---
name: write-analysis
description: Use when the analyst writes or challenges a functional analysis for a change request or new feature (e.g. "new cluster", "change a status rule", "challenge this analysis", "find edge cases"). Drafts rules, examples, open questions and impacts.
---

# Write or challenge a functional analysis

An analysis tells business (validate), the developer and their agent (build) and the tester (verify): **why**, **which rules**, **which examples**, **what is still open**, **where it lands**.

If the user only asks to **challenge** an existing analysis or idea, do step 4 only.

## Steps

1. **Context.** Read `docs/technical/_inventory.md`, `_feature-map.md`, `_rules-map.md`, `_flows.md`, and when the change touches them `_lifecycle.md`, `_decision-tables.md`, `_clusters/`, `_glossary-roles.md` and `_gaps.md`, then only the endpoint/screen/data-model docs of the features concerned. If these files are missing, tell the user to run `document-app` then `consolidate-docs` first. Follow `../document-app/reference/writing-level.md` for the level of detail. Restate the request in 3 lines; if you can't, ask the analyst before going further.

2. **Rules.** Draft the new or changed rules in business language, with IDs. Reuse the IDs of existing rules from the rules map (provisional `R-NNN` or validated domain IDs). One rule = one thing that can be true or false. Mark each: `To implement` or `Open question`. When several conditions combine (eligibility, thresholds, mandatory data), write a **decision table** (`../consolidate-docs/templates/decision-table.md`) instead of prose. When a status is involved, state the current status, the trigger and the resulting status of every transition, **and the cases where nothing must happen** (blocked transitions).

3. **Examples.** At least 2 per rule, with concrete values and one boundary case (Given / When / Then table).

4. **Challenge.** Walk every category of `checklists/edge-cases.md`; for each, produce concrete questions or write "nothing found". Check the draft against existing behaviour in `docs/technical/`. Keep the **top 10** questions by impact (money, regulation, client, data) × likelihood. For each: why it matters, a proposed default, whom to ask. **Never answer them yourself.**

5. **Impacts.** Per component (as listed in `docs/technical/_inventory.md`), plus databases, jobs and other systems/consumers, say **what concept changes**, citing existing docs or code. Use `docs/technical/_rules-map.md` and `_lifecycle.md` to find **every** place where a changed rule is applied today (components, screens, parameter tables) — a rule changed in one place and forgotten in another is a classic bug. Do not prescribe column names, classes or algorithms — the developer decides the how.

6. **Ready?** End with one line: ready for development, or not ready + which rules can already start.

Use `templates/analysis.md`. Save as `docs/analyses/AN-<YYYY>-<NN>-<short-title>.md`.
`examples/AN-2026-01-validation-lock.md` shows the expected judgement and level of detail.

## Style
Short. The core (rules, examples, questions) must be readable in 10 minutes. Link to technical docs instead of copying them.
