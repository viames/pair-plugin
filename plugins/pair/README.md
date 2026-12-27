# Pair for coding agents

Six skills for Pair PHP applications and framework development. The agent checks the installed version and consults the references needed for the task.

By **Viames Marino** · **MIT** · **0.5.1**

## Install

Choose one method from the [installation guide](https://github.com/viames/pair-plugin#install). This directory is the standalone package. Keep its hidden folders and `skills/` together. The separate marketplace ZIP includes the catalogs.

- **Codex** — `codex plugin marketplace add viames/pair-plugin`, then `codex plugin add pair@viames-pair`.
- **Claude Code** — `/plugin install pair --marketplace viames/pair-plugin`.
- **GitHub Copilot CLI** — `copilot plugin marketplace add viames/pair-plugin`, then `copilot plugin install pair@viames-pair`.
- **Gemini CLI**, **Grok Build** or **Antigravity** — pass the absolute path of this extracted directory to `gemini extensions install`, `grok plugin install` or `agy plugin install`.
- **Cursor** — extract this package to `~/.cursor/plugins/local/pair/` and reload the editor.
- **OpenCode** and compatible **JetBrains** agents — install the six folders under `skills/` together in the project's `.agents/skills/` after checking for name conflicts.

Start a new chat in the project. Try asking “Use Pair to identify the installed framework version and explain the response contract of the orders module.”

## Included skills

| Skill | When to use it |
| --- | --- |
| [pair](skills/pair/SKILL.md) | Identify the installed version, select a workflow or plan a requested upgrade |
| [module-workflow](skills/module-workflow/SKILL.md) | Work on application modules, explicit responses, typed state and legacy fixes |
| [api-safety](skills/api-safety/SKILL.md) | Review endpoint validation, access, write boundaries, read contracts and OpenAPI |
| [frontend-forms](skills/frontend-forms/SKILL.md) | Work on forms, shared controls, PairUI and PairMotion |
| [migration-review](skills/migration-review/SKILL.md) | Review database schema changes and data backfills |
| [crud-review](skills/crud-review/SKILL.md) | Complete generated CRUD and verify exposed operations |

Hosts may prefix skill names with `pair:`. The former `project-conventions` skill is part of `pair`. Keep one active copy per agent.

The [Pair 5 preview reference](skills/pair/references/pair-5.md) covers edition selection and migration from stable Pair 4. Each specialist links to the references it needs, including [PairMotion](skills/frontend-forms/references/pair-motion.md). The [capability map](skills/pair/references/capabilities.md) locates components in Composer distributions and framework checkouts.

## Scope and verification

The host supplies the model, reasoning controls, tools and execution permissions. The plugin leaves the agent's model and the application's AI client settings unchanged. It needs no credentials, hooks, MCP server or runtime dependencies. The PHP application needs its usual development environment.

After an update, check the installed version and start a fresh chat. Use the [regression scenarios](validation/scenarios.md) in a disposable application to assess routing and behavior separately from installation. Preserve other plugins and settings when switching versions.

See [privacy](PRIVACY.md) and the [MIT license](LICENSE). This is an independent GitHub distribution.
