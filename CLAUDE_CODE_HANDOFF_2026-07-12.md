# Shortcut Coach — Claude Code Handoff

**Prepared:** 2026-07-12 (America/Sao_Paulo)  
**Repository:** `/Users/gabrielblacher/GitHub & Coding Projects/shortcut-coach`  
**Writable alias used by Codex:** `/Users/gabrielblacher/Projects/shortcut-coach`  
**Branch:** `feature/foundation-persistence`  
**Current committed HEAD:** `830b19a5ffff0fbaf354f26485aabf71de8ee654` (`chore: restore protected local artifacts`)

## Mission

Finish and verify the Shortcut Coach overhaul already in progress. Do not restart, redesign, or replace the current implementation. Review the actual working tree, complete the remaining source/catalog and live-UI checks, preserve Gabriel's personal state, organize the existing work into small coherent commits, and leave the repository ready to run.

The intended product is a calm, private, native macOS shortcut library with:

- a three-column full-window library;
- a menu-bar companion using the same query engine;
- the immutable nine-app catalog;
- a separate local “My Mac” overlay for macOS, Karabiner-Elements, Hammerspoon, and BetterStage bindings;
- favourites, To Learn, collections, notes, and recents stored only on this Mac.

## Read first

1. `AGENTS.md`
2. `_briefs/2026-07-12-finish-my-mac-layer-validation-and-ui.md`
3. `_briefs/2026-07-12-fix-my-mac-layer-review-findings.md`
4. `_briefs/2026-07-12-add-my-mac-environment-layer.md`
5. `CATALOG-SOURCES.md`
6. `README.md`
7. Every currently modified or untracked Swift file listed below

The reports appended by Antigravity are historical claims, not proof of the current working tree. Validate the live code and append a new superseding execution report to the active brief.

## Non-negotiable safety rules

- Do **not** reset, stash, checkout away, rebase, amend, squash, force-push, or rewrite history.
- Do **not** discard or overwrite the current uncommitted implementation.
- Inspect `git status` and `git diff` before every commit.
- Preserve the immutable base catalog and its stable IDs unless a source audit proves a defect.
- Keep the My Mac overlay separate from the nine-app catalog.
- Do not add accounts, cloud sync, monitoring, permissions, global event taps, foreground-app detection, web views, third-party dependencies, shortcut creation, or key-binding changes.
- Do not modify Karabiner, Hammerspoon, BetterStage, WhatsApp, Antigravity, or macOS settings.
- Never use `swift test`; this repository uses `ShortcutCoachChecks` because the machine has Command Line Tools only.
- Do not delete unrelated files. Quarantine is required instead of deletion, but no quarantine action should be necessary here.
- Do not claim a manual check passed unless you actually observed it.

## Protected local artifacts

Commit `830b19a` removed four unrelated/protected artifacts from Git tracking while preserving their local copies. They are intentionally hidden with repository-local `.git/info/exclude` entries. Do not add, edit, delete, or stage them:

- `history-recovery.md`
- `_briefs/2026-07-11-verify-and-commit-overhaul.md`
- `_briefs/2026-07-12-add-my-mac-environment-layer.md`
- `_briefs/2026-07-12-fix-my-mac-layer-review-findings.md`

The active tracked brief that should receive the final report is:

- `_briefs/2026-07-12-finish-my-mac-layer-validation-and-ui.md`

## Current working-tree scope

At handoff time there are 18 modified tracked files and three new Swift files, plus this handoff file.

Modified:

- `AGENTS.md`
- `CATALOG-SOURCES.md`
- `README.md`
- `Sources/ShortcutCoach/App/ShortcutCoachApp.swift`
- `Sources/ShortcutCoach/Stores/ShortcutStore.swift`
- `Sources/ShortcutCoach/Views/InspectorView.swift`
- `Sources/ShortcutCoach/Views/MenuBarSearchView.swift`
- `Sources/ShortcutCoach/Views/ResultsListView.swift`
- `Sources/ShortcutCoach/Views/ShortcutCoachRootView.swift`
- `Sources/ShortcutCoach/Views/SidebarView.swift`
- `Sources/ShortcutCoachChecks/main.swift`
- `Sources/ShortcutCoachCore/Models/EnvironmentCatalog.swift`
- `Sources/ShortcutCoachCore/Models/ShortcutCatalogEntry.swift`
- `Sources/ShortcutCoachCore/Services/CatalogLoader.swift`
- `Sources/ShortcutCoachCore/Services/UserLibraryManager.swift`
- `Sources/ShortcutCoachCore/Support/ShortcutFilters.swift`
- `_briefs/2026-07-12-finish-my-mac-layer-validation-and-ui.md`
- `script/build_and_run.sh`

New:

- `Sources/ShortcutCoach/App/MainWindowCoordinator.swift`
- `Sources/ShortcutCoachCore/Support/LegacyShortcutIDMigrator.swift`
- `Sources/ShortcutCoachCore/Support/ShortcutQueryScopeAdapter.swift`

Run `git status --short --branch` immediately; this list is a snapshot, not a substitute for checking.

## Work already implemented but not yet committed

### Environment contract and catalog isolation

- `EnvironmentCatalog.swift` now models and validates the complete versioned My Mac v1 contract: 37 bindings, three conflicts, all four recommendation groups, typed inputs/outputs, sources, confidence, scope, status, and reciprocal conflict evidence.
- Validation rejects malformed or semantically invalid overlays, incomplete or overlapping classifications, dangling references, duplicate IDs, display/key mismatches, blank required metadata, invalid official URLs, and unresolved audit records.
- `CatalogLoader` has injectable base/environment sources for deterministic tests.
- Base-catalog failures remain fatal; missing/rejected My Mac data falls back nonfatally to the untouched 56-entry nine-app catalog.
- Cross-catalog stable-ID collisions are rejected.
- Packaged resource lookup prefers the staged `ShortcutCoachCore` resource bundle and falls back to `Bundle.module` during development.

### Shared query behavior

- `ShortcutQueryScopeAdapter.swift` centralizes full-window and menu-bar scope construction.
- All seven My Mac sidebar scopes compose with text search.
- Search includes action, owner/app, chord/keys, category, output, caveat/guidance, source, confidence, classification, and status metadata.
- Recents filtering tolerates duplicate legacy IDs instead of trapping.

### Personal-state migration and recovery

- `LegacyShortcutIDMigrator.swift` contains 27 reviewed exact legacy-to-stable-ID mappings covering Karabiner, Spaces/Mission Control, input sources, and tiling/arrangement bindings.
- Favourites, To Learn, notes, collections, recents, and practice records are migrated together.
- Unmatched legacy IDs are retained verbatim; recents are deduplicated without reordering their first occurrence.
- Malformed legacy practice data now aborts migration after creating the exact backup instead of silently committing partial state.
- Personal-state backup/export intentionally excludes immutable catalog and My Mac environment data.

### UI and accessibility

- The sidebar exposes seven My Mac scopes and an accessible nonfatal unavailable/rejected notice.
- Dense result rows and inspector metadata were expanded for local owner, input/output, classification, confidence, source, and stable conflict information.
- Official documentation renders as links; local configuration sources render as readable text.
- Conflict warnings include severity, evidence, and safe test guidance.
- Full-window and menu-bar results use the shared query adapter.
- Search/selection reconciliation prevents stale inspector selection.
- User-facing import/export success and failure messages were added.

### Window and packaging work

- `MainWindowCoordinator.swift` is a narrow AppKit bridge that owns one `NSWindowController` hosting the existing SwiftUI root view.
- `ShortcutCoachApp.swift`, the app delegate, menu-bar command, and menu-bar “Open Shortcut Coach” action now share one `ShortcutStore` and reopen the same main window.
- The build script cleans stale SwiftPM resources, stages bundles in `Contents/Resources`, signs the completed app, strictly verifies the signature, rejects duplicate catalog resources, checks My Mac schema/counts, launches the staged app, and checks process survival.

## Automated checks already added

`Sources/ShortcutCoachChecks/main.swift` now covers:

- immutable base-catalog integrity and fatal base mutations;
- valid/missing/rejected My Mac loading;
- malformed JSON, format/schema errors, duplicates, dangling/nonreciprocal conflicts, recommendation-group errors, classification overlap/gaps, disabled bindings, blank fields, output/display/source errors, and cross-catalog collisions;
- exact My Mac and sidebar-scope counts;
- search across every required metadata field;
- full-window/menu-bar query and ordered-result equivalence;
- duplicate-recents resilience;
- My Mac stable IDs across every personal-state field;
- save/load, export/import, malformed import, corrupt-primary recovery, and legacy migration/backup behavior.

The expanded runner passed before the latest window-lifecycle and final build-script edits. It **must be rerun** against the present working tree.

## Live personal-state protection

Before manual UI work, Codex copied Gabriel's exact Shortcut Coach application-support state to:

`/private/tmp/shortcut-coach-live-state-before-ui/`

Expected backup files and SHA-256 checksums:

```text
9909300e5876318d2a9350c8bfca722093d4ae5d77025e187a6358477bae5076  LegacyUserDefaults.backup.json
5c59acc7efc86f1609a971e63ccf5113d1c04f3278a4fc94b1442da5b0f5af54  UserLibraryState.json
5c59acc7efc86f1609a971e63ccf5113d1c04f3278a4fc94b1442da5b0f5af54  UserLibraryState.recovery.json
```

Before intentional UI mutations, verify this backup again. After persistence/export/import tests:

1. quit all Shortcut Coach processes;
2. preserve any test-generated evidence separately under `/private/tmp` if needed;
3. restore only these three known files into `~/Library/Application Support/ShortcutCoach/`;
4. verify their restored hashes exactly match the values above;
5. relaunch once and ensure the original usable state loads.

Do not use a broad deletion command against Application Support.

## Verification completed so far

- The expanded `swift run ShortcutCoachChecks` passed before the most recent window/script changes.
- `swift build` passed during the implementation pass.
- `./script/build_and_run.sh --verify` passed after the window coordinator was introduced, before the final five-second process-check adjustment.
- Strict ad-hoc signature verification passed.
- The staged app contained exactly one `mac-shortcuts.json` and one `my-mac-environment.json`, both inside `Contents/Resources/ShortcutCoach_ShortcutCoachCore.bundle`.
- The staged app launched successfully after removing `.build`, proving it used packaged resources.
- A direct binary launch produced one accessible main window and remained alive.

These are interim observations. Rerun all final commands and record fresh output.

## Unresolved finding from the paused UI test

Normal bundle-launch behavior needs a final determination:

- A direct launch of `dist/ShortcutCoach.app/Contents/MacOS/ShortcutCoach` produced one window and stayed running.
- One `open -n /.../dist/ShortcutCoach.app` probe did not reveal a matching process in the immediate accessibility query.
- This might be Launch Services routing/name/timing or a genuine bundle-launch lifecycle issue. It was not resolved before pausing.

Do not work around this by weakening verification. Test the exact staged bundle from a clean state, identify the launched process by bundle identifier as well as process name, and ensure double-click/`open` behavior opens the main window and keeps the menu-bar extra alive.

A direct-launch test instance may still be running. Check before starting new GUI tests and quit it cleanly.

## Remaining work, in priority order

### 1. Review the entire diff

- Inspect every changed/new file, not only agent summaries.
- Check model truthfulness, validation readability, error sanitization, strict-concurrency safety, selection reconciliation, accessibility, and reduced-motion/increased-contrast behavior.
- Confirm `AGENTS.md` accurately describes the final resource staging path; its older wording may still say bundles are copied into `Contents/` even though the script now stages them in `Contents/Resources`.
- Check that no stale, duplicate, absolute-path-bearing, or developer-only resource enters the app bundle.

### 2. Complete the catalog/source audit

- Reconcile all 56 immutable app shortcuts against `CATALOG-SOURCES.md` and current evidence.
- Give particular scrutiny to Antigravity and WhatsApp; inspect their installed menus if the local environment permits it.
- Prefer official documentation. Omit uncertain bindings rather than guessing.
- Do not encode structured metadata inside notes as a workaround.
- Record every intentionally omitted shortcut and verification limitation in the source ledger and final report.
- Do not modify `mac-shortcuts.json` unless a concrete evidence-backed defect is found; if one is found, explain it before changing the immutable catalog and update integrity tests/versioning deliberately.

### 3. Rerun automated and packaged-app verification

From the repository root:

```bash
swift run ShortcutCoachChecks
swift build
./script/build_and_run.sh --verify
codesign --verify --deep --strict --verbose=2 dist/ShortcutCoach.app
find dist/ShortcutCoach.app -type f \( -name 'mac-shortcuts.json' -o -name 'my-mac-environment.json' \) -print
```

Also reproduce from a clean disposable copy/worktree without altering this dirty working tree. Do not use the protected local artifacts as inputs.

### 4. Complete manual UI checks

Observe and record:

- automatic main-window presentation from the staged bundle;
- menu-bar picker/search/favourites/recents and “Open Shortcut Coach”;
- all seven My Mac rows and expected counts: 37 total, 23 system, 14 personal, 17 window management, six Spaces & Mission Control, 12 text editing, two input sources;
- text search composed with every scope;
- representative owner, chord, category, output, caveat, source, confidence, and classification queries;
- full-window/menu-bar ordered-result equivalence;
- conflict warnings for Command-Y, both Hammerspoon bindings, and middle-click;
- official Apple link behavior versus local source text;
- favourites, To Learn, notes, collection membership, recents, relaunch persistence, valid restore import, and malformed import preserving current state;
- keyboard-only navigation and Escape/focus behavior;
- VoiceOver labels/hints;
- light/dark mode, increased contrast, and reduced motion;
- visible nonfatal UI for both missing and rejected My Mac resources, with the 56-entry nine-app catalog still usable.

For missing/rejected UI tests, use a disposable copy of the staged app or dependency injection. Never corrupt the tracked resource or Gabriel's live app state.

### 5. Restore Gabriel's exact personal state

This is mandatory after UI mutation tests. Use the backup and hashes above. Confirm the restored app opens successfully.

### 6. Commit coherently

After fresh verification, create small commits without rewriting existing history. A sensible split is:

1. environment models, loader, shared query adapter, and checks;
2. personal-state migration and recovery;
3. UI, inspector, menu bar, and window lifecycle;
4. packaging/build verification;
5. docs, source ledger, and final execution report.

Use actual dependency boundaries if a slightly different split is cleaner. Do not include this handoff in a product commit unless Gabriel explicitly wants it retained in repository history.

### 7. Final report

Append a superseding Codex/Claude execution report to `_briefs/2026-07-12-finish-my-mac-layer-validation-and-ui.md` containing:

- final commit hashes and subjects;
- exact commands and exit results;
- complete modified-file list;
- catalog and My Mac counts;
- migration mapping, backup timing, failure behavior, and unmatched-ID behavior;
- personal-state export/import and corrupt-state recovery behavior;
- packaged-resource and strict-signature evidence;
- manual UI results, with any unperformed item explicitly marked;
- intentional catalog omissions and source limitations;
- confirmation that protected local artifacts and unrelated work remained untouched.

Then confirm `git status --short --branch` is clean except for deliberately local/protected artifacts and, if not committed, this handoff file.

## Definition of done

Do not stop at “build passes.” Completion requires all of the following:

- reviewed current diff;
- trustworthy catalog/source ledger;
- passing current logic runner and build;
- valid self-contained signed app bundle;
- normal bundle launch and menu-bar/full-window lifecycle proven;
- required manual UI/accessibility/persistence checks completed or explicitly and narrowly disclosed;
- Gabriel's exact pre-test personal state restored and hash-verified;
- coherent commits created without rewriting history;
- active brief updated with evidence;
- repository left ready to run with unrelated files preserved.
