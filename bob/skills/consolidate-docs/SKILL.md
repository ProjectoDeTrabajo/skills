---
name: consolidate-docs
description: Use after document-app has documented all components — "consolidate docs", "continue consolidate-docs". Works on the generated docs (not the code) and on the business context in docs/context/ to link components together and produce the rules map, flows, life cycle of statuses, decision tables, cluster cards, glossary and roles, a code-vs-context gap list, and a draft feature map for the analyst to validate.
---

# Consolidate the documentation of an application

You work **on the documents in `docs/technical/`**, not on the code. Open code only to settle a specific doubt, and say so.
Mode B (components documented in separate repos): the user first copies each component's `docs/technical/` into one `docs/technical/<component>/` tree.

## Session discipline
Same as document-app: one step per session if the application is large. Progress is tracked in `docs/technical/_consolidation-progress.md` (same structure as `_progress.md`). Start every session by reading it and `../document-app/reference/writing-level.md`. End every session by updating it and telling the user: "Open a new session and say: *Continue consolidate-docs*."

## Steps
Do the steps in order. One step = one session if the application is large.

1. **Check completeness.** Read `_progress.md`: list components not fully documented. Ask the user whether to continue anyway. List the files present in `docs/context/` (business documents from process engineers, risk, product). If the folder is empty, say so: reasons (`Why`) will stay `❓`.

2. **Link the calls.** For every "calls `<component>` `<endpoint>`" in the docs, find the target endpoint doc. Produce `_links.md`: caller → target, and a list of **unresolved** calls (target not documented, or unknown consumer).

3. **End-to-end flows** → `_flows.md` with `templates/flows.md`. One section per main user action (taken from the screens): a sequence diagram across components and systems, in business actions, plus the rules applied at each step.

4. **Rules map** → `_rules-map.md` with `templates/rules-map.md`.
   - Collect every rule from the endpoint, screen and data model docs.
   - **Merge** the same rule found in several places into one line, listing every place.
   - Compare the versions: same thresholds and conditions? If not → ⚠️ **differs**, quote both.
   - Flag ⚠️ **front only**, ⚠️ **split** (part in one component, part in another), ⚠️ **in data** (parameter table/config).
   - Same business outcome computed or decided in **two moments or two places** (e.g. created early for some cases, flagged then recomputed later for others) → ⚠️ **split**, describe both paths.
   - Give each rule a **provisional ID** `R-001`, `R-002`… The analyst replaces them with domain IDs (`ML-01`) when validating.

5. **Life cycle** → `_lifecycle.md` with `templates/lifecycle.md`. One section per object that has a status. Find every place where a status is stored, derived, or recomputed (front included). Make explicit: stored vs derived, who triggers each transition, automatic vs manual, **blocked transitions** (a condition that has no effect in a given status), cascade order. Any status logic implemented in more than one component → ⚠️.

6. **Decision tables** → `_decision-tables.md` with `templates/decision-table.md`. For every decision made of several combined conditions (eligibility, thresholds, mandatory data), turn the scattered `if`s and parameter values into one table. State the **scope of evaluation** (whole project vs one borrower). Check completeness and overlaps. Do not fill a cell you did not observe: write `❓`.

7. **Cluster cards** → `_clusters/<name>.md` with `templates/cluster-card.md`, one per cluster (or per equivalent grouping of data to collect). Link to the decision table and the rules.

8. **Glossary and roles** → `_glossary-roles.md` with `templates/glossary-roles.md`. Roles and permissions come from screens, facade and back end; flag permissions checked in the front only.

9. **Compare with business context** → `_gaps.md`. For every file in `docs/context/`, list: (a) statements confirmed by the code, (b) statements **contradicted** by the code (quote both), (c) statements **absent** from the code (not implemented?), (d) code behaviour **absent** from the documents (undocumented rule or bug?). Never decide which side is right: each line goes to the analyst with the likely expert. When a context document explains the reason for a rule, copy the reason into the rules map as `Documented` with file and section.

10. **Draft feature map** → `_feature-map.md` with `templates/feature-map.md`. Group screens, endpoints, jobs and rules into features as a business user would name them (by user goal, not by component). For each feature give a **confidence** (high / medium / low) and **why** you grouped it that way. Everything you can't place goes to "Unmapped".

11. **Report**: unresolved calls, top 10 rules needing a human (⚠️ differs, front only, split, unknown reason on money or limits), top 10 gaps between code and context, features with low confidence, and the list of `❓` grouped by likely expert (product, process, risk, IT).

## Never
- Rename or rewrite rules beyond merging duplicates — keep the wording traceable to its source.
- Present the feature map as final: it is a draft until the analyst validates it.
