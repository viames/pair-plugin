# Updating the Pair dependency

Read this for a requested Pair dependency update or major-version migration. Database migrations alone belong to [`migration-review`](../../migration-review/SKILL.md).

## Updates within the same major

Confirm the target release using [Pair releases](https://github.com/viames/pair/releases) and Composer metadata. Read `UPGRADE_V4.md` or the upgrade notes for the source and target releases. Inspect Composer scripts and path repositories before updating. Target the installed edition, `viames/pair` or `viames/pair-api`, and review any transitive lockfile changes. Verify the installed reference, affected behavior and any asset copies the app actually serves. PairMotion is opt-in and its asset requirements are described in [the frontend reference](../../frontend-forms/references/pair-motion.md).

## Pair 4 to Pair 5 preview

Use the [Pair 5 preview reference](pair-5.md) and the target checkout’s `UPGRADE_V5.md`. Prepare a separate copy of the app with its code, lock and vendor available for rollback. Review explicit controller actions, JSON envelopes, OAuth replacements, mobile Bearer behavior, optional PSR-3 integration and the selected package’s service and asset coverage. Pair 5 uses manual application migration. The historic upgrader does not complete the transition to Pair 5.

Test login and refresh, error paths, affected page routes and API payload consumers before switching. Verify the edition installed through Composer and keep optional MySQL index changes in a separate reviewed migration. For apps older than Pair 4, reach Pair 4 first with the historical tools below.

## Historical migrations to Pair 4

Determine the installed starting version and review the target checkout's `UPGRADE_V4.md`, scripts, and application instructions. For Pair 4, the tool sequence is v1 -> v2 -> v3 -> v4; start at the application's actual major. Preserve local changes and use a clean working tree or verified backup for automated rewrites.

From the application root, use an available reviewed script and an explicit preview flag, for example:

```sh
php vendor/viames/pair/scripts/upgrade-to-v4.php --dry-run
```

Use a separate Pair 4 checkout such as `4.5.1` when the installed package lacks the required upgrader. The v2 and v3 scripts are absent from Pair 5. Use the historical checkout’s script with its supported `--path=/absolute/app/path` option. Verify that option in the actual script and point it at the protected application workspace, not at the framework checkout.

Review the proposed changes and manual-work report before the authorized write phase. Use explicit `--dry-run` and `--write` flags for the v2 and v3 scripts too: their legacy default can write. Do not invoke an upgrader for an ordinary feature or patch.

The v4 tool only switches controller bases when it can establish an explicit response flow. Controllers relying on implicit models, views, `setView()`, `assign()`, `assignState()`, or view-owned page metadata require application-specific migration. A `Payload` adapter or generated page-state skeleton is a bridge, not proof that explicit application contracts are complete. Inspect exit status and partial write failures.

Check affected login/session behavior, API payloads, layouts, asset copies, and schema prerequisites described in the installed upgrade guide. Validate application behavior and remaining legacy paths after each applicable stage. Report automated changes, manual work still required, and runtime evidence separately. An updater's success message is not a completed application migration.
