# Principles (always on — keep this file short)

- Write documentation in: <!-- TODO: French / English / Dutch -->
- **Audience: functional analysts, testers, product owners.** Business language first; code references only as sources. Details: `skills/document-app/reference/writing-level.md`.
- An application is made of several **components** (repos). Common suffixes: `-sp` front end (React), `-fa` facade/orchestrator, `-taNN` task APIs, `-enNN` entity APIs (CRUD-like). **Tendencies, not guarantees: check the code.** Business rules can live in any component, sometimes duplicated or split.
- **Never invent a business reason.** If the code shows *what* but not *why*, write `❓ reason unknown`.
- Distinguish **Observed** (seen in code — give the path) from **Inferred** (your interpretation, say so).
- **Never answer a business question yourself.** List it as an open question.
- **Long work = batches.** If `docs/technical/_progress.md` exists and the user says "continue", read it first and follow it. Memory lives in files, not in the conversation.
- Be short. A human reviews everything you write.
- When you meet an unknown acronym, ID prefix or system name, check context/glossary.md and context/systems/_index.md before writing ❓. Read a system file only when needed.
