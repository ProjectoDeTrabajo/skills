---
name: consolidate-docs
description: Use after document-app has documented all components — "consolidate docs", "continue consolidate-docs". Works only on the generated docs (not the code) to link components together and produce the cross-component rules map, end-to-end flows and a draft feature map for the analyst to validate.
---

# Consolidate the documentation of an application

You work **on the documents in `docs/technical/`**, not on the code. Open code only to settle a specific doubt, and say so.
Mode B (components documented in separate repos): the user first copies each component's `docs/technical/` into one `docs/technical/<component>/` tree.

## Session discipline
Same as document-app: one step per session if the application is large. Progress is tracked in `docs/technical/_consolidation-progress.md` (same structure as `_progress.md`). Start every session by reading it and `../document-app/reference/writing-level.md`. End every session by updating it and telling the user: "Open a new session and say: *Continue consolidate-docs*."

## Steps

1. **Check completeness.** Read `_progress.md`: list components not fully documented. Ask the user whether to continue anyway.

2. **Link the calls.** For every "calls `<component>` `<endpoint>`" in the docs, find the target endpoint doc. Produce `_links.md`: caller → target, and a list of **unresolved** calls (target not documented, or unknown consumer).

3. **End-to-end flows** → `_flows.md` with `templates/flows.md`. One section per main user action (taken from the screens): a sequence diagram across components and systems, in business actions, plus the rules applied at each step.

4. **Rules map** → `_rules-map.md` with `templates/rules-map.md`.
   - Collect every rule from the endpoint, screen and data model docs.
   - **Merge** the same rule found in several places into one line, listing every place.
   - Compare the versions: same thresholds and conditions? If not → ⚠️ **differs**, quote both.
   - Flag ⚠️ **front only**, ⚠️ **split** (part in one component, part in another), ⚠️ **in data** (parameter table/config).
   - Give each rule a **provisional ID** `R-001`, `R-002`… The analyst replaces them with domain IDs (`ML-01`) when validating.

5. **Draft feature map** → `_feature-map.md` with `templates/feature-map.md`. Group screens, endpoints, jobs and rules into features as a business user would name them (by user goal, not by component). For each feature give a **confidence** (high / medium / low) and **why** you grouped it that way. Everything you can't place goes to "Unmapped".

6. **Report**: unresolved calls, top 10 rules needing a human (⚠️ differs, front only, unknown reason on money or limits), features with low confidence, and the list of `❓` grouped by likely expert (product, process, risk, IT).

## Never
- Rename or rewrite rules beyond merging duplicates — keep the wording traceable to its source.
- Present the feature map as final: it is a draft until the analyst validates it.
