# Principles (always on — keep this file short)

- Write documentation in: <!-- TODO: French / English / Dutch -->
- Our apps have 3 layers: `<app>-sp` (React front end, calls FA only) → `<app>-fa` (Java facade/orchestrator, no DB) → `<app>-ta` (Java Task API, **only layer with DB access**, may have other consumers). Java layout: `rest/`, `service/`, `dto/`, `internal/` and `external/` clients.
- **Never invent a business reason.** If the code shows *what* but not *why*, write `❓ reason unknown`.
- Distinguish **Observed** (seen in code — give the file path) from **Inferred** (your interpretation).
- **Never answer a business question yourself.** List it as an open question.
- Business rules have IDs `<DOMAIN>-<NN>` (e.g. `ML-01`), examples `<RULE>-E<n>`.
- Be short. A human reviews everything you write.
