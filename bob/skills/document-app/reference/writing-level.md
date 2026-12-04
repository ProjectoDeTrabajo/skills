# Writing level — what to write, at which level of detail

**Reader:** a functional analyst, a tester or a product owner who knows the business but does not read Java or React.
**Test:** could they use this sentence in a meeting with a business expert, or to write a test case? If not, rewrite it or move it to "Technical anchors".

## The rule of thumb
1. **Say what happens in business terms.**
2. **Give the precise values** (amounts, limits, codes, dates, cron schedules) — precision is what makes it useful, not jargon.
3. **Put the code reference at the end**, as a source, never as the explanation.

## Keep / translate / leave out

| Keep (with business meaning) | Translate into business language | Leave out |
|---|---|---|
| Inputs and their accepted values | Enum and code values → their meaning (`3` → cash credit) | Class hierarchies, interfaces, dependency injection |
| Every business rule, with exact thresholds | Exceptions → what the caller experiences | DTO ↔ entity mappers, getters/setters |
| What is read, created, updated, deleted | Table/column names → business entity/field (keep the technical name in brackets) | Framework annotations with no business effect |
| Calls to other components/systems and why | Cron expressions → "every working day at 02:00" | Logging, metrics, boilerplate |
| What the user/caller gets back, incl. refusals | HTTP status → outcome ("refused: envelope exceeded") | Technical IDs and audit columns (group them in one line) |
| Technical behaviour **that changes business outcomes**: caching (prices may be stale), async (result arrives later), retries (risk of duplicates), timeouts, transactions (partial save possible) | | Performance tuning, internals with no visible effect |

## Examples

**Rule**
- ❌ `CreditLineServiceImpl.validate()` throws `InvalidAmountException` when `dto.getAmount().compareTo(parent.getAmount()) > 0`.
- ✅ Refuses a sub-line whose amount is higher than its line amount. Error shown: "sub-line exceeds line". _Source: `pricing-ta01` `service/CreditLineServiceImpl#validate`_

**Field**
- ❌ `prdCd` (String, `@Size(max=4)`)
- ✅ **Product** — code from the product reference table: `SL` straight loan, `CC` cash credit, `❓ RV` meaning unknown. _(`prdCd`)_

**Rule hidden in data**
- ❌ Reads `MAX_TENOR` from `PARAM_TABLE`.
- ✅ Maximum duration depends on the product and is stored in the parameter table: straight loan 120 months, cash credit 12 months (values in `V12__insert_params.sql`). Changing it requires a data change, not a release.

**Technical detail that matters**
- ❌ Uses `@Cacheable` on `getRates()`.
- ✅ Rates are cached for 1 hour: a simulation can use a rate up to 1 hour old.

**Status logic**
- ❌ `useClusterStatus` reduces `targets.map(t => t.status)`.
- ✅ The cluster status is computed in the screen from its targets' statuses (completed if all are completed or validated). ⚠️ The facade also computes it: same rule in two places. _Source: `src/…/clusterStatus.ts`_

## Diagrams
- **Sequence diagrams:** only when a flow crosses 2+ components or systems. Participants = components and systems (not classes). Messages = business actions ("ask the price of each sub-line"), not method names. Max ~8 messages.
- **Data model (ER diagram):** business entities and their relations, named in business words ("line *contains* sub-lines"). Show meaningful fields; list technical columns in one line under the table.
- **Flowchart of components:** who calls whom, plus databases and external systems.

## When unsure
Write what you observed, plainly, with `❓` and the source. A precise "I don't know" beats a vague guess.
