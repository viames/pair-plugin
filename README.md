<img src="docs/assets/pair.svg" alt="" width="44">

# Pair for coding agents

[Install](#install) · [Six skills](#skills) · [Updates](#updates) · [Italiano](README.it.md) · [Support](https://github.com/viames/pair-plugin/issues)

**Build and review PHP applications against the Pair version you actually run.** The same six skills work across agents. They check the installed source, distinguish legacy modules from explicit Pair 4 and Pair 5 controllers and load the references needed for the task.

By **Viames Marino** · **MIT** · **0.5.1**

[Website](https://viames.github.io/pair-plugin/) · [skills.sh](https://skills.sh/viames/pair-plugin/pair) · [Releases](https://github.com/viames/pair-plugin/releases) · [Pair framework](https://github.com/viames/pair)

## Install

Choose one method per agent. Start a new session in your Pair project and try asking:

> Use Pair to check the installed version and review the orders API for missing ownership checks. Show the relevant files without changing them.

### Codex

```sh
codex plugin marketplace add viames/pair-plugin
codex plugin add pair@viames-pair
```

Invoke `@Pair`. To pin a version, append `--ref v0.5.1` to the first command. If you already use `pair@local`, disable that copy after switching.

### Claude Code

```sh
claude plugin marketplace add viames/pair-plugin
claude plugin install pair@viames-pair
```

Try `/pair:pair` or `/pair:api-safety`. The [Claude Code marketplace](.claude-plugin/marketplace.json) also works in Copilot CLI.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add viames/pair-plugin
copilot plugin install pair@viames-pair
```

Check `copilot plugin list`. [Copilot CLI](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) uses the portable manifest in `plugins/pair`.

### Gemini CLI

```sh
gemini extensions install https://github.com/viames/pair-plugin
gemini skills list
```

Use the [GitHub release](https://github.com/viames/pair-plugin/releases/latest) or run `gemini extensions install ./plugins/pair` inside a checkout. The [extension manifest](plugins/pair/gemini-extension.json) is at the root of the standalone ZIP.

### Grok Build

```sh
grok plugin install 'viames/pair-plugin#plugins/pair'
grok plugin details pair
```

Use `/skills` in the [terminal](https://docs.grok.com/build/features/skills-plugins-marketplaces). For the editor, follow the Cursor instructions below.

### Cursor and Grok Build editor

Extract the [standalone plugin ZIP](https://github.com/viames/pair-plugin/releases/latest) into `~/.cursor/plugins/local/pair/`, including hidden folders. Check that `plugin.json`, `.cursor-plugin/plugin.json` and `skills/` sit directly inside `pair/`. Reload the editor and check the Plugins panel. [Local imports](https://cursor.com/docs/plugins) must be enabled. Teams can use the [Cursor marketplace](.cursor-plugin/marketplace.json).

### Google Antigravity

From a checkout of this repository, run the following commands. For an extracted standalone ZIP, replace `./plugins/pair` with its directory.

```sh
agy plugin install ./plugins/pair
agy plugin list --json
```

### OpenCode, JetBrains AI Assistant and other Agent Skills clients

From the target project, install all six skills together to preserve the links between them. Check for existing skills with the same names first.

```sh
npx skills add viames/pair-plugin --agent universal --skill '*' --copy
```

This writes project files in `.agents/skills/` using the [skills CLI](https://github.com/vercel-labs/skills). [OpenCode](https://opencode.ai/docs/skills/) and [compatible JetBrains agents](https://www.jetbrains.com/help/ai-assistant/agent-skills.html) can read them directly. Check with `opencode debug skill` or your IDE's skills panel. Skip this step if your agent already loads the plugin.

## Skills

| Skill | Purpose |
| --- | --- |
| [pair](plugins/pair/skills/pair/SKILL.md) | Identify the installed version and select the right workflow |
| [module-workflow](plugins/pair/skills/module-workflow/SKILL.md) | Build modules with explicit responses or preserve a legacy flow |
| [api-safety](plugins/pair/skills/api-safety/SKILL.md) | Review input, authorization, writes, serialization and API contracts |
| [frontend-forms](plugins/pair/skills/frontend-forms/SKILL.md) | Work on forms, shared controls, PairUI and PairMotion |
| [migration-review](plugins/pair/skills/migration-review/SKILL.md) | Plan schema changes, backfills and deployment order |
| [crud-review](plugins/pair/skills/crud-review/SKILL.md) | Complete and verify generated CRUD operations |

Some clients prefix skill names with `pair:`. Use the [Pair 5 preview reference](plugins/pair/skills/pair/references/pair-5.md) for edition selection and upgrades from stable Pair 4. See the [capability map](plugins/pair/skills/pair/references/capabilities.md) for authentication, mobile, ORM, services, PWA, push and upgrades, and [PairMotion](plugins/pair/skills/frontend-forms/references/pair-motion.md) for animation.

## Updates

- In Codex, run `codex plugin marketplace upgrade viames-pair` and then `codex plugin add pair@viames-pair`.
- For other clients, refresh the marketplace or extension through the host. For local imports, replace just the Pair directory with the extracted standalone ZIP. Start a fresh session.
- The [release](https://github.com/viames/pair-plugin/releases/latest) includes the marketplace ZIP, standalone plugin ZIP and `SHA256SUMS`. The `darwin.`, `linux.` and `win32.` files are identical copies of the plugin ZIP for [Gemini CLI discovery](https://geminicli.com/docs/extensions/releasing/#custom-pre-built-archives). For offline Codex installation, extract the marketplace ZIP and pass its directory to `codex plugin marketplace add`.

## Requirements and boundaries

The plugin ships instructions, references and assets. It uses the host's model, tools and permissions. It has no server, hooks, telemetry, runtime dependencies or API keys. Your application still needs its PHP and Composer environment. Installation leaves Pair and the model configuration unchanged.

The independent GitHub distribution is free. Agent and model providers have their own terms. Availability here does not imply a listing or endorsement in any provider's directory.

## Verification and development

```sh
python3 -m venv .venv
# Activate the virtual environment for your shell, then run
python -m pip install -r requirements-dev.txt
python scripts/validate.py
python scripts/package.py
```

CI checks metadata, shared skills, references and reproducible archives on Linux, macOS and Windows. Use the [behavioral scenarios](plugins/pair/validation/scenarios.md) to evaluate actual project outcomes separately.

See [publishing](PUBLISHING.md), [privacy](plugins/pair/PRIVACY.md) and [license](LICENSE). Report issues without credentials or private application data.
