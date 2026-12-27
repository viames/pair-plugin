# Pair 5 preview

Use this reference after identifying Pair 5 from the checked-out branch or Composer's installed metadata. Pair 4 remains the stable line. Read the matching checkout's `UPGRADE_V5.md`, or use the [v5 branch guide](https://github.com/viames/pair/blob/v5/UPGRADE_V5.md) and [distribution notes](https://github.com/viames/pair/blob/v5/docs/COMPOSER_DIST_CONTENTS.md). A preview checkout can be newer than the installed artifact.

## Choose the installed edition

| Package | Use |
| --- | --- |
| `viames/pair` | Full framework, browser assets, web page helpers and optional service clients. Verify the app's copied assets separately. |
| `viames/pair-api` | API, middleware, auth, ORM and CLI. Browser assets, standalone view helpers and selected service clients belong to the full edition. PHP source in the artifact is compacted. Use the matching Git source for PHPDoc, readable stack trace context and static analysis. |

Both packages use `Pair\`. Install one edition per application. The preview guide describes the local Composer path and artifact repositories. The stable starter still requires Pair 4. In a separate app copy, use the documented installation commands, confirm `composer show` and try `vendor/bin/pair db:indexes --help`. Use the framework checkout's `composer test:install` to verify both Composer archives. Add a starter checkout only if it accepts the test's Pair `5.0.0` fixture.

## Runtime boundaries

- Web modules return explicit responses from `Pair\Web\Controller`. Missing actions return 404. The classic `Pair\Core\Controller` and `Pair\Core\View` are removed. `Pair\Core\Model` remains.
- Check the migration guide for removed `pairJson*` response helpers, OAuth aliases, Bulma, PHP PWA helpers and service/ORM shortcuts. Migration requires checking actual callers, hooks, stored settings and response consumers.
- Both editions support built-in mobile Bearer requests. Review the [auth reference](auth-mobile.md) before changing locale initialization, session selection or token metadata access.
- Both editions include `Uuid::v4()`, `Base64Url`, `Escape`, `Router::matchesPrefix()` and `MigrationFile`. Inspect the installed signatures and tests. The migration file parser reads ordered statements without applying them.
- Use [read-only index diagnostics](runtime.md#pair-5-mysql-index-diagnostics) for proposed index changes and the [upgrade workflow](upgrade.md#pair-4-to-pair-5-preview) for version changes. Keep application changes within the requested scope.
