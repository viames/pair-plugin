# Pair capability map

Use this map only when locating an unfamiliar capability. Use these source paths with the [Pair 5 edition boundaries](pair-5.md) and the installed Pair 4 or Pair 5 package. The installed code owns method signatures and behavior.

## Locate the authority

For an application, resolve the actual Composer package path; `vendor/viames/pair` and `vendor/viames/pair-api` are the default locations. Check its source and the application's use of it first. Framework checkout instructions and tests apply when working on that checkout.

Composer dist intentionally excludes framework `AGENTS.md`, `SKILL.md`, `tests/`, `docs/`, and `mobile/`. Missing repository-only files in vendor are expected. Use an available matching framework checkout or the [official wiki](https://github.com/viames/pair/wiki) and [framework repository](https://github.com/viames/pair) for task-specific references. Check documentation against the installed version; current wiki examples may target a newer release. Do not download an entire manual or install dependencies merely to inspect an API.

## Source and workflow map

Paths below are relative to the resolved Pair package or framework root. Wiki names are search terms, not invented local filenames.

| Capability | Source | Owning workflow / wiki search |
| --- | --- | --- |
| Request lifecycle, routes, ordering, pagination | `src/Core/Application.php`, `src/Core/Router.php` | [`module-workflow`](../../module-workflow/SKILL.md); Application, Router |
| Explicit pages, fragments, state and read mapping | `src/Web/`, `src/Data/` | [`module-workflow`](../../module-workflow/SKILL.md); PageResponse, ReadModel, MapsFromRecord |
| Input, uploads, JSON/text/empty responses, HTTP cache | `src/Http/`, `src/Web/Controller.php`, classic controller in Pair 4 | Module/API workflow; Input, UploadedFile, HttpCache; inspect legacy file/stream helpers before assuming a response class exists |
| Validation, middleware, auth, CORS, throttling, idempotency, CRUD, OpenAPI | `src/Api/`, `src/Api/OpenApi/` | [`api-safety`](../../api-safety/SKILL.md), [`crud-review`](../../crud-review/SKILL.md); API, CrudController, SpecGenerator |
| Records, queries, relations, collections, transactions | `src/Orm/`, `src/Models/`, `src/Traits/` | [Data and runtime](runtime.md); ActiveRecord, Query, Collection |
| Schema and data upgrades | `migrations/`, application migration runner, `src/Orm/MigrationFile.php` in Pair 5 | [`migration-review`](../../migration-review/SKILL.md); Migration |
| Forms, controls, widgets, menus, templates, themes | `src/Html/`, `src/Html/UiTheme.php`, `assets/pair.css` | [`frontend-forms`](../../frontend-forms/SKILL.md); Form, TemplateRenderer, UiTheme |
| PairUI, validation, maps, device, router and skeleton helpers | `assets/`, related `src/Helpers/` and `src/Html/` classes | [`frontend-forms`](../../frontend-forms/SKILL.md); PairUI.js, PairValidation.js. Preserve the application's navigation owner. |
| PairMotion and optional Chart.js effects | `assets/PairMotion.js`, `assets/pair-motion.css`, optional `assets/PairMotionBoot.js` | [`frontend-forms`](../../frontend-forms/SKILL.md); [PairMotion](../../frontend-forms/references/pair-motion.md) |
| Sessions, users, ACL, OAuth, passkeys, mobile auth | `src/Models/`, `src/Services/`, `src/Api/ApiController.php`, `src/Api/PasskeyController.php` | [Authentication and mobile](auth-mobile.md); User, Acl, ApiToken, SocialAuth, PasskeyAuth |
| iOS and Android companion libraries | Repository-only `mobile/`, `docs/` | [Authentication and mobile](auth-mobile.md); Mobile-auth-app-setup, Mobile-iOS-stack, Mobile-Android-stack |
| PWA, service workers, subscriptions, Web Push | `src/Push/`, `src/Helpers/Pwa*.php`, `assets/PairPWA.js`, `assets/PairSW.js`, `assets/PairPush.js` | [PWA and push](pwa-push.md); PWA, PushDispatcher, VapidConfig |
| File, Redis and schema metadata caches | `src/Cache/`, `src/Orm/Database.php` | [Data and runtime](runtime.md); Cache, SchemaCache |
| Environment, logging, observability, scheduling | `src/Core/`, `src/Helpers/Schedule.php`, `src/Helpers/Log*.php`, `src/Exceptions/` | [Data and runtime](runtime.md); Env, Logger, Observability, Schedule |
| Runtime extensions, adapters, ZIP packages | `src/Core/RuntimeExtensionInterface.php`, `src/Core/AdapterRegistry.php`, `src/Packages/` | [Data and runtime](runtime.md); RuntimeExtensionInterface, InstallablePackage |
| Localization, dates, charts, reports and shared helpers | `translations/`, `src/Helpers/`, `src/Html/`, `src/Models/Locale.php` | [Data and runtime](runtime.md); Translator, Locale, DateRange, ChartJs, Report |
| Provider clients and search read models | `src/Services/`, `src/Search/`, `src/Helpers/Mailer.php` | [Service integrations](integrations.md); Integrations and the selected provider class |
| Module/API/CRUD generation | `src/Console/MakeCommand.php`, `bin/pair` | Choose [`module-workflow`](../../module-workflow/SKILL.md), [`api-safety`](../../api-safety/SKILL.md), or [`crud-review`](../../crud-review/SKILL.md) according to the generated deliverable. |
| Read-only MySQL index and workload diagnostics in Pair 5 | `src/Console/IndexesCommand.php`, `IndexAudit.php`, `QueryWorkload.php` | [Index diagnostics](runtime.md#pair-5-mysql-index-diagnostics) |
| Pair dependency updates and major migrations | `UPGRADE_V5.md`, `UPGRADE_V4.md` and the matching historical scripts | [Upgrade guide](upgrade.md) |

For verification, locate the affected application's tests or the framework's nearby `tests/Unit/<component>` tests. Test infrastructure, installed code, copied assets, deployed PHP, and native client releases are separate evidence sources.
