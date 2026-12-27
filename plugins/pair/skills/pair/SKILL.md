---
name: pair
description: Identify the installed Pair PHP version and edition, including the Pair 5 preview, navigate the framework source, or choose a workflow for a Pair task that spans subsystems, involves runtime or integrations, or requires a framework upgrade. Use a specialist directly when the task clearly fits it.
---

# Pair

## Establish the actual context

Explicit user instructions take precedence over this skill's guidelines. Read applicable repository instructions. Distinguish an application using `viames/pair` or `viames/pair-api` from the framework package itself (`composer.json` name `viames/pair`, with `src/` and framework tests).

For applications, compare the Pair package name, version and source reference in `composer.lock` with the installed Composer metadata. Inspect the resolved package path, especially with a custom vendor directory or a path repository. If they disagree, describe the mismatch and use the source actually loaded by the relevant runtime. If dependencies are absent, use the locked release as the reference and record that runtime verification is pending. For framework work, use the checked-out code and its repository instructions.

Pair 4 is the stable line. If you find `dev-v5`, a local 5.x artifact, or `viames/pair-api`, use the [Pair 5 preview reference](references/pair-5.md) to check the edition, removed APIs, Composer workflow and versioned docs. Resolve the actual installation before choosing a workflow.

Pair 4 applications can contain legacy modules. Inspect the affected controller's base class and response flow, not just the package major. New Pair 4 work uses explicit response contracts; a local fix to a legacy module does not authorize a migration.

## Choose the owning workflow

Use the skill names below as listed by your host. Some hosts prefix them with the plugin name, for example `pair:api-safety`. If a skill is unavailable by name, follow its relative link in this package.

| Requested work | Skill |
| --- | --- |
| Application module feature, bug, or refactor | [`module-workflow`](../module-workflow/SKILL.md) |
| Endpoint, authorization, validation, or API contract | [`api-safety`](../api-safety/SKILL.md) |
| Layout, form, module JavaScript, progressive UI, or PairMotion | [`frontend-forms`](../frontend-forms/SKILL.md) |
| Read-only Pair 5 MySQL index or workload inspection | [Data and runtime](references/runtime.md#pair-5-mysql-index-diagnostics) |
| Database schema or data migration | [`migration-review`](../migration-review/SKILL.md) |
| Generated CRUD completion or CRUD-specific review | [`crud-review`](../crud-review/SKILL.md) |
| ORM, queries, cache, configuration, jobs, diagnostics, packages, or localization | [Data and runtime](references/runtime.md) |
| Login, sessions, ACL, OAuth, passkeys, or native mobile contracts | [Authentication and mobile](references/auth-mobile.md) |
| Mail, payments, AI, storage, maps, search, anti-bot, or messaging | [Service integrations](references/integrations.md) |
| PWA, service workers, browser push, or copied browser helpers | [PWA and push](references/pwa-push.md) |

Use one primary specialist and only companions needed by changed behavior. For example, a generated CRUD completion starts with [`crud-review`](../crud-review/SKILL.md); a focused fix to a live endpoint starts with [`api-safety`](../api-safety/SKILL.md), even if that endpoint was generated.

Load only the references needed for the task. For an unfamiliar component, use the [capability map](references/capabilities.md) to locate its code and documentation.

For framework development, follow that checkout's `AGENTS.md` and `SKILL.md` and inspect the owning component and nearby tests. For a requested dependency update or major-version migration, use [the upgrade guide](references/upgrade.md).

## Scope and completion

Reuse the project's shared classes, controls, translations, and asset pipeline. Respect the requested edit or read-only scope and existing authorization for commit, push, and release. Verify the changed behavior in its actual entry point and distinguish implementation, release, and production verification when applicable.

The host controls the model and reasoning effort. When asked, report only settings the host exposes. A Pair application's provider configuration is independent.
