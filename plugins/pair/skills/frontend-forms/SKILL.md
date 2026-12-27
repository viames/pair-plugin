---
name: frontend-forms
description: Edit Pair web layouts, forms, shared controls, module JavaScript, and progressive HTML regions. Use for PairUI and PairMotion work, including animation, asset wiring, and browser lifecycle.
---

# Pair frontend and forms

Read the affected controller/state or legacy view, layout, module JavaScript, and applicable UI instructions. Resolve the installed Pair package and compare its relevant assets with those actually served by the application, including cache or versioning when copies differ.

## Presentation and forms

- Prepare values in typed state or the existing view/model layer. Keep layouts focused on rendering and output escaping; do not add queries, business calculations, or runtime dependencies on comments/docblocks.
- Reuse the application's shared controls, styling, modal helpers, and select conventions. `Toggle`, Select2, NiceSelect2, Tom Select, and SweetAlert2 are choices established by individual applications, not universal Pair requirements.
- Put behavior in the existing module asset and follow its build/copy pipeline. Prefer PairUI or vanilla JavaScript for new behavior; preserve a tightly coupled legacy integration when replacing it would expand the task.
- Keep semantic form actions, field names, server validation, applicable CSRF protection, labels, and keyboard focus. Review user-facing wording in the project's language.

## Progressive behavior

For new partial-page interactions in Pair 4 or the full Pair 5 edition, use existing server-rendered regions where supported; read [progressive regions](references/progressive.md) for the PHP/JavaScript contract. Keep full-page navigation or form behavior available where the flow supports it. Do not introduce a global client router or a new frontend framework for a local change.

Reuse application-specific enhancement layers already owning a screen instead of introducing a second PairUI binding alongside them. Check error and loading states, duplicate submissions, and handler lifecycle after content replacement.

## Motion

Use [PairMotion](references/pair-motion.md) for requested animation or changes to an existing PairMotion integration. Keep PairUI or the application responsible for requests, navigation, and DOM ownership. PairMotion enhances the resulting semantic HTML.

## Verify

Verify the affected desktop/mobile layout and keyboard interaction when the change warrants it. For asynchronous changes, also check the full-page path, replaced region, URL/history behavior where used, and actual loaded assets. Report browser checks separately from static inspection.
