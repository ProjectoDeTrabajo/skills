# AN-2026-14 — Mixed lines in the pricing simulator

> **Worked example** of the expected output. Illustrative only: names, rules and impacts must be checked against the real application.

**App:** pricing-simulator · **Analyst:** <name> · **Business owner:** <name>, Corporate credit products
**Status:** In review

## 1. Why
Corporate clients want one credit envelope they can spread across several products as their needs change. Account managers must be able to simulate the price of such a mixed line, and of each product inside it.
**Out of scope:** granting or booking the line; new products (sub-lines use existing products); modifying an existing mixed line (see ML-05).

## 2. Rules
| ID | Rule | Change | Status |
|---|---|---|---|
| ML-01 | Each sub-line amount is ≤ the mixed line amount | New | To implement |
| ML-02 | The sum of sub-line **utilisations** cannot exceed the mixed line amount (sub-line limits may overlap) | New | Open question (Q1) |
| ML-03 | A sub-line uses an existing product from the allowed list: straight loan, cash credit, <…> | New | To implement |
| ML-04 | A mixed line has one level of sub-lines only | New | To implement |
| ML-05 | An existing mixed line cannot be modified; a new simulation must be created | New | To implement (business: "never happens" → the system blocks it) |
| ML-06 | Commitment fee applies to the unused part of the envelope | New | Open question (Q2) |

## 3. Examples
### ML-01
| ID | Given | When | Then |
|---|---|---|---|
| ML-01-E1 | Mixed line 2M | Add cash credit 2M | Accepted (boundary) |
| ML-01-E2 | Mixed line 2M | Add straight loan 2.000.001 | Rejected `SUBLINE_EXCEEDS_LINE` |

### ML-04
| ID | Given | When | Then |
|---|---|---|---|
| ML-04-E1 | Mixed line with a straight loan sub-line | Add a sub-line under the straight loan | Rejected `MAX_DEPTH` |
| ML-04-E2 | Mixed line | Add 3 sub-lines directly under it | Accepted |

### ML-05
| ID | Given | When | Then |
|---|---|---|---|
| ML-05-E1 | Saved mixed line simulation | Change the line amount | Refused; user offered to create a new simulation |

## 4. Open questions
| # | Question | Why it matters | Proposed default | Ask whom | Answer |
|---|---|---|---|---|---|
| Q1 | Do we simulate limits or utilisations? Is 2M + 2M of sub-lines valid in a 2M line? | Defines ML-02; wrong choice = wrong price on every mixed line | Limits may overlap, utilisation capped at 2M | Credit product expert | |
| Q2 | Commitment fee on the line or per sub-line? | Price difference on every deal | On the line's unused envelope | Pricing team | |
| Q3 | Can a sub-line mature after its line? | Exposure after line maturity | No | Credit risk | |
| Q4 | Do risk/reporting systems receive simulations? Will they count 2M or 4M? | Exposure double counting | Count once, at line level | Analyst checks downstream | |
| Q5 | Can line and sub-lines have different currencies? | FX in pricing | Same currency only | Business owner | |

## 5. Impacts
| Component | What changes | Existing doc | Rules |
|---|---|---|---|
| pricing-sp | Simulation screen can build a mixed line, add sub-lines, show price per sub-line and total | — | ML-01, 03, 04 |
| pricing-fa | Simulation orchestrates one pricing call per sub-line + the line fee | — | ML-06 |
| pricing-ta | A credit can belong to a parent mixed line; ML-01, 03, 04 checked on creation; modification refused | technical/pricing-ta/post-simulations.md | ML-01, 03, 04, 05 |
| DB | A credit gets an optional link to its parent line | technical/data-model.md | — |
| Jobs | Expiry job must expire a line and its sub-lines together | technical/_inventory.md | — |
| Other systems / consumers | Pricing engine called N times per simulation; risk/reporting see Q4; ❓ other TA consumers | — | — |

**Ready for development:** no — Q1 and Q2 block ML-02 and ML-06. **Can start now:** ML-01, ML-03, ML-04, ML-05.
