---
description: Validate Archimaid diagrams or architecture repositories and fix the errors
argument-hint: "[files, directories or archimaid.json, default .]"
---

Inspect `$ARGUMENTS`, using `.` when no arguments are supplied. Read the archimaid-syntax skill for language and modelling rules.

- When the target is an `archimaid.json` manifest or a directory containing one, also read the archimaid-repository skill and run `npx --yes archimaid repository validate <root|manifest>`.
- When a selected file uses `archimate-model-beta` or `archimate-view-beta`, locate its owning manifest and validate that whole repository. Do not validate a shared source as a standalone diagram or infer missing declarations from one file. If its repository cannot be identified, report the missing context before changing it.
- Otherwise, run `npx --yes archimaid validate $ARGUMENTS`, substituting `.` for no arguments. The standalone CLI searches `.mmd`, `.mermaid`, `.md` and `.markdown` files and skips non-ArchiMate Mermaid diagrams.

For each error, open the reported `file:line:column`, fix it using the appropriate skill, and validate again until the run passes. Report warnings without changing them unless the fix is unambiguous. Summarise what you changed per file. Repository validation checks every selected model and view; it is not limited to the requested file.
