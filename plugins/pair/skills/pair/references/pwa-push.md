# PWA and push

Use for Pair installability, service workers, browser push, or browser-helper lifecycle work. For form/region behavior use [`frontend-forms`](../../frontend-forms/SKILL.md); do not add a second navigation or enhancement owner.

## PWA and browser assets

In Pair 4, inspect `Helpers/PwaConfig.php` and `PwaManifest.php` if used. In Pair 5, the app owns the manifest and worker configuration. The full edition retains browser assets and both editions retain server-side push. Inspect `Core/Application.php` and the relevant `assets/PairPWA.js`, `PairSW.js`, `PairDevice.js`, `PairRouter.js`, or `PairSkeleton.js`. Follow the application's copy and versioning pipeline; PHP package installation does not establish which browser assets are served. The presence of `PairRouter.js` does not authorize introducing a global client router.

Verify manifest URLs, service-worker URL/scope, cache version/update behavior, offline fallback, and the application's public path. Preserve cache exclusions for authenticated/private data, APIs, and mutations as appropriate to the actual worker strategy. Check installed-worker updates and fresh installations separately when changing lifecycle behavior. A manifest response alone does not prove installability or offline operation.

In current Pair 4, `PairSW.js` can redirect an expired document navigation to the application's same-origin login while preserving the 401 payload for fetch/XHR. Verify both with the worker actually controlling the page and check the matching server response.

## Browser push

Inspect `Push/Notification.php`, `SubscriptionRepository.php`, `PushDispatcher.php`, `WebPushSender.php`, `DeliveryResult.php`, `VapidConfig.php`, the subscription model/API, and `assets/PairPush.js` as relevant. Retain permission handling, endpoint validation, subscription ownership, VAPID configuration, payload limits, and revocation on expired subscriptions. Never expose a private VAPID key to browser code or fixtures.

Pair 4.1.16 and later recognize Microsoft Edge WNS endpoints through `PushEndpoint::isSupported()`. For WNS delivery, check the installed `minishlink/web-push` version against `UPGRADE_V4.md` and preserve the library's WNS-specific sender handling.

Browser Web Push, a provider such as OneSignal, and native APNs/FCM flows have different transports. Identify the real delivery path before applying Web Push assumptions. Test subscription changes with fixtures or a fake sender, without prompting real users or sending notifications unless requested.

For runtime verification, separate subscription persistence, provider acceptance, browser receipt, service-worker display, and notification-click behavior. Report the actual browser/device tested; desktop success does not prove mobile support or a native app release.
