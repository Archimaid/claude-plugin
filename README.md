# Archimaid plugin for Claude Code

Write ArchiMate® 3.2 diagrams and maintain shared architecture repositories with Claude. This plugin teaches Claude Code the [Archimaid](https://archimaid.org) language and repository workflow, including canonical reuse, curated/dynamic views, typed properties, queries and impact analysis. It validates changes with the Archimaid CLI.

## Install

```text
/plugin marketplace add Archimaid/claude-plugin
/plugin install archimaid@archimaid
```

You need Node.js 22.12 or later and Archimaid 0.3.2 or later for these language and repository instructions. Claude uses your project's installed Archimaid version and lockfile. Standalone diagrams use `archimaid validate`; shared models and views use `archimaid repository validate`. All three source headers remain experimental during 0.x releases.

## What you get

| Component | What it does |
| --- | --- |
| `archimaid-syntax` skill | Language and modelling rules, all 60 element types and 11 relationship types, typed properties, layouts, nesting, notes, links, validation and rendering. |
| `archimaid-repository` skill | Repository structure, canonical reuse, lifecycle conventions, integrity checks, dependency/impact analysis and Git collaboration. It explicitly reads the syntax skill before model/view changes. |
| `/archimaid:diagram <description> [path]` | Drafts a diagram from a description, using names from your codebase, and validates it. |
| `/archimaid:validate [paths]` | Validates standalone diagrams or whole architecture repositories, then fixes the errors. |

## Example

```text
/archimaid:diagram how the checkout service supports order fulfilment, from the customer to the database
```

Try the syntax in your browser at [try.archimaid.org](https://try.archimaid.org).

## Other agents

Both folders under `skills/` follow the [Agent Skills](https://agentskills.io) format. Copy `archimaid-syntax/` and `archimaid-repository/` together into another agent's skills directory, such as `.codex/skills/` or `.cursor/skills/`, preserving their sibling names and reference folders. The repository skill explicitly requires reading the syntax skill; naming that dependency does not load it automatically.

## Maintaining

Both skills follow the [Archimaid 0.3.2 package](https://github.com/Archimaid/archimaid/tree/v0.3.2/skills). Their modelling and repository instructions match the packaged skills; only reference links are adapted for this plugin. The syntax reference and example diagrams live under `skills/archimaid-syntax/references/`; the complete repository/CLI reference lives under `skills/archimaid-repository/references/`. Images and the executable shared-model example link to the pinned upstream release.

The plugin ships Markdown, JSON and PNG files only, because the Claude directory accepts other file types only from Verified organizations. When synchronizing a release, update both skills, their references and pinned upstream links, then bump `version` in `.claude-plugin/plugin.json`. Validate examples using that Archimaid version and check local reference links after adapting them.

## Privacy

The plugin collects no data and has no hooks, MCP servers or telemetry. See the [privacy policy](https://archimaid.org/privacy).

## Licence

MIT. ArchiMate® is a registered trademark of The Open Group. Archimaid is an independent project, not affiliated with or endorsed by The Open Group.
