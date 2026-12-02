# Principles (always on — keep this file short)

- Write documentation in: <!-- TODO: French / English / Dutch -->
- An application is made of several **components** (repos). Common suffixes: `-sp` front end (React), `-fa` facade/orchestrator, `-taNN` task APIs, `-enNN` entity APIs (CRUD-like). Java layout: `rest/`, `service/`, `dto/`, `internal/` and `external/` clients. **These are tendencies, not guarantees: check the code.** Business rules can live in any component, sometimes split or duplicated across several.
- **Never invent a business reason.** If the code shows *what* but not *why*, write `❓ reason unknown`.
- Distinguish **Observed** (seen in code — give the file path) from **Inferred** (your interpretation).
- **Never answer a business question yourself.** List it as an open question.
- Business rules have IDs `<DOMAIN>-<NN>` (e.g. `ML-01`), examples `<RULE>-E<n>`.
- Be short. A human reviews everything you write.
