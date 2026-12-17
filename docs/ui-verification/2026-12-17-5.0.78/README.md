# Denali AI Renamer 5.0.78 offline checks

17 December 2026. The [public plugin](../../../README.md) ran in headless Chromium with an in-memory Obsidian API substitute. The host supplied controls, typography, a synthetic vault, a clipboard sink and a blocked network. Denali supplied the settings, commands, dialogs, handlers and stylesheet. The screenshots show the test host. They cannot establish native appearance or compatibility.

[Wide layout, 760 pixels](wide.webp) | [Narrow layout, 390 pixels](narrow.webp)

Read each sheet left to right, then down. The ten captures show Account, Help, Simple settings, automation and naming, AI request settings, recovery, the queue, a collision preview, a reserved filename and the last result. The zero balance on the successful result reflects a simulated credit decision.

## Checks passed in both layouts

- Open Help, expand its sections, navigate to Account and rename options, switch settings modes and check the version. Exercise all displayed naming styles, case options, dates, separators, length limits, prompts, backup and log settings. Toggle debug logging and copy diagnostics to the test sink.
- Try Connect without an email, use the email recovery controls with blank input and refresh balance offline. Attempt a signed-out rename. No note changed.
- Queue two jobs, clear the waiting one, finish the active one and close the queue.
- Open a note from the file and editor menus and cancel review. Run folder and overlapping multi-selection actions with a nested Markdown note and an image. Two distinct notes entered review. Skip the first, apply the second and undo it.
- Substitute a fixed suggestion and a successful credit decision for the following rename tests. Verify that YAML is absent from the suggestion input. Preview a collision with Tulip Garden.md, which produces Tulip Garden-1.md. Enter CON to trigger invalid preview, edit the title to Spring Flowers, apply it, inspect the result and undo. Repeat with changed content before applying and verify a skip.
- Run automatic rename with backup enabled. The host received a copy request for Denali-Backup/Garden.md before the rename. Undo restored Garden.md. An empty body was skipped. With no active note the rename command was unavailable.

## Regression cases and findings

1. Enable Rename new notes automatically, turn off Only rename untitled notes and keep the default prefixes. Send creation events for Garden.md and Untitled 1.md. Only the second starts a rename. The [creation handler](../../../main.ts) checks prefixes unconditionally. The setting description suggests broader coverage.
2. Open Advanced settings and scroll through Recovery and diagnostics to Help and diagnostics. Version 5.0.78 appears twice in the wide capture. Both the [settings tab](../../../main.ts) and [layout helper](../../../settings-layout.ts) add version text.
3. The last result shows literal double asterisks around several values. Keep file and provider text safe when improving formatting.

These observations apply to the released bundle. No release files changed. Native Windows, Android and iOS hosts, actual vault persistence and link updates, live accounts, payment recovery and provider requests remain unverified.

## Repeatable folder check

Run from the repository root with Node.js 26.

```sh
node --input-type=module -e "import {normalizeFolderSuggestion as path} from './folder-path.js'; import assert from 'node:assert/strict'; for (const s of ['', '..', '/abs', 'C:/a', 'aux', 'con.txt', 'a//b', './a', 'a/b.', 'a/?', '~', 'a/../b']) assert.equal(path(s),null); assert.equal(path('A'+String.fromCharCode(92)+'B'),'A/B')"
```
