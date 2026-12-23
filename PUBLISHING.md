# Publishing Pair

The canonical source is [viames/pair-plugin](https://github.com/viames/pair-plugin). The marketplace is `viames-pair`, the plugin is `pair` and the author is Viames Marino.

## Release

1. Edit the single skill tree under `plugins/pair/skills/`. Keep the version in the portable `plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` and `gemini-extension.json` under `plugins/pair/` in sync. Update the changelog and installation guides. Leave installed caches alone.
2. Run `python scripts/validate.py` and `python scripts/package.py` with the pinned development requirements. Inspect public files and archive inventories. Test installation in disposable profiles. For changed workflows, record the results of relevant [behavioral scenarios](plugins/pair/validation/scenarios.md) separately.
3. Commit and push to `main`. Once the portable CI matrix passes, tag the tested commit as `v<version>`. Keep published tags and assets immutable.
4. Publish exactly the files listed in `artifacts/SHA256SUMS` plus the checksum file. Include the marketplace ZIP, standalone plugin ZIP and all three platform copies. [Gemini CLI](https://geminicli.com/docs/extensions/releasing/#custom-pre-built-archives) selects a platform prefix when the release has several files. The repository root contains catalogs, so a fallback to the source tarball cannot install the extension.
5. Download the public assets into an empty directory and compare their hashes and contents with the local archives. Repeat the [installation checks](README.md#install) from GitHub in clean profiles. Keep discovery, installation and behavioral results separate.
6. Run **Publish website** from the tested revision with GitHub Pages configured for Actions. Verify the public homepage, privacy and terms.

## Client checks

Validate from the repository root with `claude plugin validate .`, `claude plugin validate ./plugins/pair`, `grok plugin validate ./plugins/pair` and `agy plugin validate ./plugins/pair --strict`. Use the [Cursor template validator](https://github.com/cursor/plugin-template/blob/main/scripts/validate-template.mjs) for the Cursor marketplace. Copilot CLI reads the Claude catalog. After installation, check that each host sees the same six skills and the references remain reachable. Test the fallback for clients reading `.agents/skills/` inside a disposable project.

## Distribution and recovery

GitHub hosts the source, catalogs and release files. Provider directories have separate submission processes. This skills-only package has no MCP server and requires no registry account.

For Codex, pin a known release with `codex plugin marketplace add viames/pair-plugin --ref v<version>`, install `pair@viames-pair` and start a new chat. Other clients can disable Pair or reinstall a compatible standalone ZIP. Releases before 0.5.0 target Codex. Changing the plugin does not undo code or data changes from earlier agent tasks.
