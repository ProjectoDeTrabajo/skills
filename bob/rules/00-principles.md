# Principles (always on — keep this file short)

- Write documentation in: **French** (keep technical names, status codes and file names as they are in the code).
- **Audience: functional analysts, testers, product owners.** Business language first; code references only as sources. Details: `skills/document-app/reference/writing-level.md`.
- An application is made of several **components** (repos). Common suffixes: `-sp` front end (React), `-fa` facade/orchestrator, `-taNN` task APIs, `-enNN` entity APIs (CRUD-like). For EasyTag: React front end, Java facade, Java back end that is purely CRUD on the DB (adapt names after the inventory). **Tendencies, not guarantees: check the code.** Business rules can live in any component, sometimes duplicated or split.
- **Never invent a business reason.** If the code shows *what* but not *why*, write `❓ reason unknown`.
- Distinguish **Observed** (seen in code — give the path), **Documented** (stated in a file of `docs/context/` — give file and section) and **Inferred** (your interpretation, say so). Code and context documents can disagree: never pick one silently, list the gap.
- **Business context** (written by process engineers, risk, product) lives in `docs/context/`. It is the only source for *why* a rule exists.
- **Never answer a business question yourself.** List it as an open question.
- **Long work = batches.** If `docs/technical/_progress.md` exists and the user says "continue", read it first and follow it. Memory lives in files, not in the conversation.
- Be short. A human reviews everything you write.
