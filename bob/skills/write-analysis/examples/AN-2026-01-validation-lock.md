# AN-2026-01 — Edit a target while the project is in validation

> **Worked example** of the expected output, on EasyTag. **Illustrative only:** built from a verbal description of the application, not from the code. Status names, role names, rule wording and impacts must be checked against the real application and the context documents before this is used as a model of the facts. What matters here is the level of detail and the judgement.

**App:** EasyTag · **Analyst:** <name> · **Business owner:** <name>, Risk
**Status:** In review

## 1. Why
During validation, Risk sometimes asks the relationship manager to correct a tag. Today the project stays in validation, but the target must be completed and validated again. The behaviour exists but is not written down, and the front end recomputes the cluster status itself. We want it specified, testable, and computed in one place.
**Out of scope:** changing who validates; sending a project back to creation (manual action, see VL-05).

## 2. Rules
| ID | Rule | Change | Status |
|---|---|---|---|
| VL-01 | While the project is in VALIDATION, adding, changing or deleting a tag on a validated target puts that target back to IN_PROGRESS | Changed (documented) | To implement |
| VL-02 | The cluster status is derived from its targets: it is COMPLETED only if all its targets are COMPLETED or VALIDATED | Unchanged | To implement (single place) |
| VL-03 | While the project is in VALIDATION, a target going back to IN_PROGRESS does **not** change the project status | Changed (documented) | To implement |
| VL-04 | The actor who changed the target must complete it, then it must be validated again before the project can leave VALIDATION | Changed | Open question (Q1: same validator?) |
| VL-05 | Only the manual action "send back for review" (role <…>) moves a project from VALIDATION to IN_PROGRESS | New | Open question (Q2: which role?) |
| VL-06 | Every response to a tag or target action returns the new statuses of the target, its cluster and the project | New | To implement |

## 3. Examples
### VL-03
| ID | Given | When | Then |
|---|---|---|---|
| VL-03-E1 | Project VALIDATION; cluster EPC has 2 targets, both VALIDATED | A tag of target 1 is changed | Target 1 IN_PROGRESS; cluster EPC IN_PROGRESS; project **stays** VALIDATION |
| VL-03-E2 | Project IN_PROGRESS; all clusters COMPLETED except EPC (target 1 completed late) | Target 1 is completed | Project moves to COMPLETED (automatic, boundary: last target) |
| VL-03-E3 | Project COMPLETED | A tag of a target is changed | Target IN_PROGRESS; project goes back to IN_PROGRESS |

### VL-06
| ID | Given | When | Then |
|---|---|---|---|
| VL-06-E1 | Any tag creation | Response received | Contains target, cluster and project status; front end shows them without any extra call |
| VL-06-E2 | Tag creation fails halfway (target status not saved) | Response received | Error; ❓ is the tag kept? (Q4) |

## 4. Open questions
| # | Question | Why it matters | Proposed default | Ask whom | Answer |
|---|---|---|---|---|---|
| Q1 | After a correction in validation, must the **same** validator re-validate? | Four-eyes, audit | Any validator of the role | Risk | |
| Q2 | Which role may send a project back for review? | Permissions, VL-05 | Risk validator only | Risk / product owner | |
| Q3 | Are there other statuses where automatic return is blocked (before VALIDATION)? | Same bug can hide there | Only VALIDATION | Process engineer | |
| Q4 | Is the tag save, target status and project status in one transaction? | Partial save leaves an inconsistent status | Yes, or recompute on read | IT (check back end) | |
| Q5 | Must each transition (who, when, automatic or manual) be traceable? | Regulatory audit | Yes, kept as long as the file | Risk / compliance | |
| Q6 | Can a target deleted during validation leave a cluster empty? What is its status? | Cluster derivation | Empty cluster = not applicable | Analyst + Risk | |

## 5. Impacts
| Component | What changes | Existing doc | Rules |
|---|---|---|---|
| React front end | Stops computing cluster and project statuses; shows the ones received | `_lifecycle.md` § Cluster | VL-02, VL-06 |
| Facade | Single place that derives cluster status and applies the project lock; returns statuses with every tag/target action; new read of all statuses for the hub | `_lifecycle.md` | VL-01…06 |
| Back end (CRUD) | Persist target and project status; ❓ transactional write | data-model | VL-04, Q4 |
| Database | ❓ trace of transitions (Q5) | — | — |
| Jobs | none found | `_inventory.md` | — |
| Other systems / consumers | ❓ any consumer reading project status (reporting, Risk tools) | — | — |

**Ready for development:** no — Q1, Q2 and Q5 block VL-04, VL-05 and the audit trail. **Can start now:** VL-01, VL-02, VL-03, VL-06.
