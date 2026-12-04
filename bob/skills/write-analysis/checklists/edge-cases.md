# Edge-case checklist

Walk every line. Produce concrete questions with real values, not generic advice.

1. **Values** — 0, negative, max, max + 1, empty; rounding and decimals; units (%, bp, annual/monthly).
2. **Hierarchy** — child without parent? several levels? limit on each child, on the sum, or both? what happens to children when the parent changes?
3. **Life cycle** — every state and transition; increase, decrease, cancel, expire. "It never happens" → must the system block it?
4. **Time** — start, end, maturity, validity; child longer than parent; back-dated changes; end of month/year; batch vs real-time on the same data.
5. **Money** — currencies and FX; fees on used / unused amount; floors, caps, overrides and who may override.
6. **Risk and downstream** — is exposure counted once or several times? which systems consume this data (risk, reporting, accounting)? regulation.
7. **Permissions** — who creates, modifies, approves; four-eyes; what a user without rights sees.
8. **Concurrency** — two users on the same object; two actions on the same limit at once; partial failure between FA and TA; same request sent twice.
9. **Existing data** — records that don't fit the new rule: migrate, keep as is, block?
10. **Consumers** — other callers of TA; external systems down or slow; validations done only in SP.
11. **Errors** — message shown for each rejection; is it actionable?
12. **Audit** — what must be traceable, for whom, how long.
13. **Volumes** — expected volumes, peaks, largest realistic case.
14. **Derived and duplicated logic** — is the same status or eligibility computed in several places (front, facade, back end)? what is the single source of truth? what happens when two disagree?
15. **Scope of evaluation** — is the rule judged per borrower, per group, per project? can one borrower trigger it for all? what if the trigger comes from the last one handled?
16. **Regression of status** — what must happen when an item goes back to an earlier status while its parent is already further? is there a case where the return is blocked on purpose?
