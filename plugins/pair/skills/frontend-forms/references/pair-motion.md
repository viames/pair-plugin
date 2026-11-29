# PairMotion

PairMotion is an optional, dependency-free enhancement for semantic, server-rendered controls. Use it when the task calls for motion or changes an existing integration. Match the application’s installed and served assets to the effect being used.

## Version and assets

| Pair release | Capability to check |
| --- | --- |
| 4.2.0 | `PairMotion.js` and `pair-motion.css` for counters, selection, progress, keyed lists, disclosures, region and feedback effects. |
| 4.3.0 | Page entrances and optional Chart.js 4 series reveal. |
| 4.4.0 | `counter.enter()`, inherited tempo, keyed exits, related elements, action confirmation and chart data transitions. |
| 4.4.1 | `page.ready()`, staged card contents, lift and flip entrances. |
| 4.4.3 | Optional `PairMotionBoot.js` and `page.ready(..., { phase: 'reveal' })`. |
| 4.4.4 | Refined selection motion and counter width/alignment across shorter values and fragments. |

Use the app's existing asset pipeline. The standard helper `php vendor/viames/pair/scripts/copy-assets.php public/assets` copies Pair assets from the installed package and can overwrite files with the same names. Inspect its destination and the app's custom assets first. Load `pair-motion.css` and the deferred `PairMotion.js` on participating pages, before the page initializer uses `window.PairMotion` or `window.Pair.Motion`. Both names expose the same API. The markup opts into effects and the app calls the relevant helpers.

Before diagnosing a missing feature, compare the requested API, Composer metadata, installed assets and browser responses. If the deployed assets are older, use the supported effect or static rendering and surface the mismatch. Treat a Pair dependency upgrade as a separate change unless the request includes it.

## Pick the effect

| UI need | Contract to preserve |
| --- | --- |
| Rolling values and progress | `counter.set(root, formattedValue)` uses the full formatted string. Keep the server value in the direct `data-pair-motion-value` child. `progress.set(root, value, max)` updates a native `<progress>` immediately. Preserve accessible names and reserve enough width for large values if needed. |
| Sliding selection | `selection.mount/sync/unmount` enhances direct marked items. Keep radio or existing ARIA selection semantics, maintain a single selected item, and call `sync` after programmatic changes. |
| Disclosure | `disclosure.mount/set/unmount` enhances native `details` and `summary` with a direct marked body. Preserve native disclosure and keyboard behavior. |
| Keyed lists | `layout.update(root, apply, options)` measures stable, unique keys on direct children. Reuse nodes when the application can and restore focus when a row disappears. |
| Page composition | `page.enter(root, options)` acts on marked blocks after attachment. Use it for opening a page. Use local effects on filters and data refreshes. |
| Chart.js 4 | `chart.reveal()` returns an optional chart-local plugin. `chart.capture()` and `chart.transition()` support replacing chart data. Compare series keys, labels and the linear Y scale before choosing to morph. Destroy the chart before replacing its canvas. |
| Confirmation | `effect.confirm()` runs after a successful action. Keep status text, the button label and existing error behavior. Dispose pending icon feedback with `effect.clearConfirmation()`. |

## Page composition

- Mark the root with `data-pair-motion-page` and non-overlapping blocks with `data-pair-motion-enter`. Staged contents use `contents: true` and `data-pair-motion-content-enter` on sections within a block.
- In viewport mode, use `page.ready(page, element)` to time a dependent effect to its card. The page promise can wait for offscreen blocks unless `waitFor` names a particular marked block. When supported, `page.ready(page, counter, { phase: 'reveal' })` starts the counter as its card contents appear. Use normal completion to reveal a chart after the card settles. A cancelled run resolves to `false`.
- For a verified first-paint flash on an opted-in page, load `PairMotionBoot.js` synchronously in the head and add `data-pair-motion-prepaint` to its page root. The guard expires after 650 ms. Keep the static layout usable if the boot script or initializer fails, and use the inherited `--pair-motion-duration-factor` when tuning timing.

In Pair 4.4.3 or later, use the card's reveal promise to start its counter during a viewport-triggered entrance with staged contents.

```js
const motion = window.PairMotion;
motion.page.enter(dashboard, { trigger: 'viewport', contents: true });
motion.counter.enter(counter, {
  after: motion.page.ready(dashboard, counter, { phase: 'reveal' }),
});
```

## Progressive fragments

- PairUI fetches and can replace a whole `data-pair-region` node. PairMotion's `region.replace(root, apply)` measures a persistent `data-pair-motion-region` wrapper around one direct `data-pair-motion-content` child. Fetch and resolve stale responses first. Pass a synchronous DOM update to `region.replace()` or `layout.update()`.
- When replacing a whole region, capture counter/progress/layout state while old nodes are attached if visual continuity is needed. Apply `counter.set`, `progress.set` or `layout.play` with the snapshot after inserting the new server-rendered values. Use snapshots for equivalent controls and scales. The PairUI replaced event is suitable for mounting new controls. Use an actual pre-replacement boundary if geometry is needed.
- Release mounted selections and disclosures before removing their roots and cancel any affected page entrance with `page.cancel()`. Keep requests, stale response handling, URL/history, focus recovery, and busy/error behavior with the existing application or PairUI.

## Verification and sources

Check the actual assets in the browser, static values and controls without JavaScript, keyboard focus, reduced motion, and the affected layout at the relevant sizes. For partial navigation, exercise repeat updates and teardown. For new values or feedback, ensure the semantic value or status updates independently of animation.

For signatures, markup and options, consult the [PairMotion wiki](https://github.com/viames/pair/wiki/PairMotion.js) and confirm against the matching release. The [4.4.4 runtime](https://github.com/viames/pair/blob/4.4.4/assets/PairMotion.js), [examples](https://github.com/viames/pair/tree/4.4.4/docs/examples), and [JavaScript tests](https://github.com/viames/pair/blob/4.4.4/tests/js/pair-motion.test.cjs) are in the framework checkout. Run `node --test tests/js/pair-motion.test.cjs` there when validating framework behavior.
