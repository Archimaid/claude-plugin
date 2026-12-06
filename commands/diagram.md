---
description: Draft an ArchiMate diagram from a description and validate it
argument-hint: <what the diagram should show> [output path]
---

Read the archimaid-syntax skill and use it to create an ArchiMate 3.2 diagram for this request:

$ARGUMENTS

For a shared model or view request in an architecture repository, also read the archimaid-repository skill. Follow its manifest, canonical reuse and view rules; do not copy existing concepts into independent declarations.

1. If the request names an output path, write there. For shared repository work, follow its selected model/view paths and conventions. Otherwise, write a new `.mmd` file with a kebab-case name derived from the subject, in the project's existing diagrams or docs folder if there is one.
2. If the request refers to code, services or documents in this project, read them first so the elements match real names.
3. Pick a layout: use the default `auto` layout, `layout framework` for fixed layer rows and aspect columns, or `layout custom` for pinned positions.
4. For a standalone diagram, validate with `npx --yes archimaid validate <file>`. For shared model/view changes, validate the entire manifest repository with `npx --yes archimaid repository validate <root|manifest>`. Fix every error until the appropriate validation passes. Compile shared views before rendering them.
5. Report the file path and the elements and relationships you modelled. List any relationship you're unsure ArchiMate 3.2 permits so the user can check it.
