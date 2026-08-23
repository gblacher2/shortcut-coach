# Shortcut Coach — Final Verification Checklist

**Date:** 2026-07-12  
**Repository:** `/Users/gabrielblacher/GitHub & Coding Projects/shortcut-coach`  
**Companion handoff:** `CLAUDE_CODE_HANDOFF_2026-07-12.md`

Use this checklist against the final working tree. Record actual evidence beside each item. A successful build alone is not sufficient.

## Result legend

- `[x]` verified with current evidence
- `[ ]` not yet verified
- `[!]` failed or needs correction
- `N/A` genuinely inapplicable, with explanation

Never mark a manual item complete based only on source inspection or an automated assertion.

## 0. Safety gate

- [ ] Read `AGENTS.md` completely.
- [ ] Read `CLAUDE_CODE_HANDOFF_2026-07-12.md` completely.
- [ ] Read the active brief: `_briefs/2026-07-12-finish-my-mac-layer-validation-and-ui.md`.
- [ ] Confirm the branch is `feature/foundation-persistence`.
- [ ] Confirm the starting committed HEAD is at or descends from `830b19a5ffff0fbaf354f26485aabf71de8ee654`.
- [ ] Capture `git status --short --branch` before editing.
- [ ] Confirm no reset, stash, rebase, amend, squash, force-push, or destructive checkout will be used.
- [ ] Confirm the four protected local artifacts listed in the handoff remain untouched and unstaged.
- [ ] Confirm `mac-shortcuts.json` has not changed unintentionally.
- [ ] Confirm no external shortcut configuration or macOS setting will be modified.

Evidence:

```text
Branch:
HEAD:
Initial status:
Base catalog checksum:
```

## 1. Personal-state protection

Before launching or mutating the app:

- [ ] Confirm no Shortcut Coach process is running.
- [ ] Confirm `/private/tmp/shortcut-coach-live-state-before-ui/` exists.
- [ ] Verify all three backup checksums:

```bash
shasum -a 256 \
  /private/tmp/shortcut-coach-live-state-before-ui/LegacyUserDefaults.backup.json \
  /private/tmp/shortcut-coach-live-state-before-ui/UserLibraryState.json \
  /private/tmp/shortcut-coach-live-state-before-ui/UserLibraryState.recovery.json
```

Expected:

```text
9909300e5876318d2a9350c8bfca722093d4ae5d77025e187a6358477bae5076  LegacyUserDefaults.backup.json
5c59acc7efc86f1609a971e63ccf5113d1c04f3278a4fc94b1442da5b0f5af54  UserLibraryState.json
5c59acc7efc86f1609a971e63ccf5113d1c04f3278a4fc94b1442da5b0f5af54  UserLibraryState.recovery.json
```

- [ ] Do not proceed with state-mutating UI tests if any backup is missing or mismatched.
- [ ] Record the current live-state checksums separately before testing.
- [ ] Confirm backup/export tests contain personal state only—not either catalog.

Evidence:

```text
Backup verification:
Current live-state hashes:
```

## 2. Whole-diff review

- [ ] Review every modified tracked file.
- [ ] Review every new Swift file.
- [ ] Confirm the implementation matches the active brief rather than historical execution claims.
- [ ] Run `git diff --check`; confirm no whitespace errors.
- [ ] Confirm no absolute developer paths are embedded in Swift or packaged resources.
- [ ] Confirm no secrets, personal notes, raw decoder traces, or local configuration contents are exposed in UI errors.
- [ ] Confirm strict-concurrency annotations are justified.
- [ ] Confirm all shared observable UI state is main-actor isolated.
- [ ] Confirm no dead compatibility model or stale resource loader remains.
- [ ] Confirm `AGENTS.md` describes the final resource location accurately (`Contents/Resources`).

Evidence/findings:

```text

```

## 3. Base catalog integrity

- [ ] Schema version is supported and explicit.
- [ ] Exactly nine supported apps exist:
  - [ ] Google Chrome
  - [ ] ChatGPT
  - [ ] Antigravity
  - [ ] Pages
  - [ ] Finder
  - [ ] Spotify
  - [ ] WhatsApp
  - [ ] Preview
  - [ ] Apple Mail
- [ ] Exactly 56 base shortcuts load in the current catalog.
- [ ] Every app has at least five curated shortcuts.
- [ ] Every shortcut has a unique stable ID.
- [ ] Ordered keys and readable display text agree.
- [ ] Related IDs resolve.
- [ ] Required guidance, source, validation version, and stability metadata are nonblank.
- [ ] Official source URLs are HTTPS and validly formed.
- [ ] No My Mac binding has been inserted into the immutable base catalog.
- [ ] No uncertain shortcut is retained merely to meet a count.

Evidence:

```text
Base count:
Per-app counts:
Base checksum:
```

## 4. Source-ledger audit

- [ ] Reconcile every base shortcut with `CATALOG-SOURCES.md`.
- [ ] Prefer official product documentation where available.
- [ ] Inspect installed Antigravity menus if local UI access permits.
- [ ] Inspect installed WhatsApp menus if local UI access permits.
- [ ] Verify ChatGPT configuration-sensitive shortcuts are labelled with an accurate caveat.
- [ ] Remove or explicitly omit bindings that cannot be verified confidently.
- [ ] Record intentionally omitted shortcuts and why.
- [ ] Record app/macOS versions used for validation.
- [ ] Confirm source kinds are truthful:
  - [ ] official documentation
  - [ ] installed-app menu
  - [ ] system preference
  - [ ] local tool configuration
- [ ] Confirm local configuration evidence is never mislabelled as installed-app-menu evidence.

Intentional omissions:

```text

```

Verification limits:

```text

```

## 5. My Mac environment integrity

- [ ] Valid environment loads exactly 37 entries.
- [ ] Exactly 23 entries classify as macOS system.
- [ ] Exactly 14 entries classify as personal setup.
- [ ] Category counts are correct:
  - [ ] Window Management: 17
  - [ ] Spaces & Mission Control: 6
  - [ ] Text Editing: 12
  - [ ] Input Sources: 2
- [ ] Exactly three stable conflicts load.
- [ ] Every enabled binding appears in exactly one allowed recommendation classification.
- [ ] `add`, `update`, `keepSeparateFromBuiltInCatalog`, and `omit` all decode and validate.
- [ ] Recommendation groups are internally unique and mutually disjoint.
- [ ] Every recommendation and conflict reference resolves.
- [ ] Reciprocal binding/conflict references agree exactly.
- [ ] Required action, owner, category, scope, display, source, confidence, and output fields are nonblank.
- [ ] Ordered keys and display text agree for all 37 bindings.
- [ ] No unresolved audit record is accepted in v1.
- [ ] No environment ID collides with a base shortcut ID.

Evidence:

```text
Total:
System/personal:
Categories:
Conflicts:
Environment checksum:
```

## 6. Environment failure isolation

For every mutation below, verify all three outcomes:

1. typed missing/rejected state is returned;
2. exactly 56 base shortcuts remain usable;
3. zero My Mac entries or conflict metadata are merged.

- [ ] Missing environment resource.
- [ ] Malformed JSON.
- [ ] Wrong format identifier.
- [ ] Unsupported schema version.
- [ ] Duplicate binding ID.
- [ ] Duplicate conflict ID.
- [ ] Duplicate recommendation ID in each of the four groups.
- [ ] Dangling conflict reference.
- [ ] Nonreciprocal conflict reference.
- [ ] Dangling recommendation reference in each group.
- [ ] Overlapping classifications.
- [ ] Incomplete enabled-binding classification coverage.
- [ ] Classification of nonexistent or disabled binding.
- [ ] Blank required metadata.
- [ ] Missing or blank output summary.
- [ ] Inconsistent display text.
- [ ] Invalid official source URL.
- [ ] Cross-catalog stable-ID collision.
- [ ] Base-catalog errors remain fatal instead of silently falling back.

Evidence:

```text

```

## 7. Search and filter composition

Verify search matches each field with a representative query:

- [ ] action/title
- [ ] app
- [ ] owner/tool
- [ ] ordered keys
- [ ] display chord
- [ ] menu path
- [ ] task tag/category
- [ ] practical guidance
- [ ] output summary
- [ ] output keys
- [ ] caveat
- [ ] source title/value/URL
- [ ] confidence
- [ ] default status
- [ ] environment classification

Verify text search composes with:

- [ ] All Shortcuts
- [ ] Favourites
- [ ] To Learn
- [ ] Recently Viewed
- [ ] each of the nine apps
- [ ] dynamic task tags
- [ ] user collections
- [ ] All My Mac Shortcuts
- [ ] macOS System
- [ ] Personal Setup
- [ ] Window Management
- [ ] Spaces & Mission Control
- [ ] Text Editing
- [ ] Input Sources

Equivalence checks:

- [ ] Full-window and menu-bar query adapters produce identical ordered IDs for My Mac + `command shift`.
- [ ] Full-window and menu-bar query adapters produce identical ordered IDs for My Mac + `redo`.
- [ ] Full-window and menu-bar query adapters produce identical ordered IDs for at least one nine-app query.
- [ ] Duplicate recent IDs do not crash filtering or reorder first occurrences.

Evidence:

```text

```

## 8. Persistence, migration, and backup recovery

Automated verification:

- [ ] Favourite survives save/load.
- [ ] To Learn survives save/load.
- [ ] Note survives save/load.
- [ ] Collection membership survives save/load.
- [ ] Recents preserve order and deduplicate safely.
- [ ] Each applicable test uses at least one real My Mac stable ID.
- [ ] Export contains personal state only.
- [ ] Valid import replaces state only after complete validation.
- [ ] Malformed import leaves current state byte-for-byte usable.
- [ ] Corrupt primary state recovers from the recovery copy.
- [ ] Failed migration preserves the prior usable state.
- [ ] Exact pre-migration backup is created before one-time migration.
- [ ] All 27 reviewed legacy mappings apply across all personal-state fields.
- [ ] Unmatched legacy IDs are retained verbatim.
- [ ] Migrated recents preserve first-occurrence ordering.
- [ ] Malformed legacy practice/metadata cannot create a partial migration.

Manual verification:

- [ ] Toggle one favourite and relaunch.
- [ ] Toggle one To Learn item and relaunch.
- [ ] Add/edit a note and relaunch.
- [ ] Add/remove collection membership and relaunch.
- [ ] Open multiple shortcuts and confirm recent ordering after relaunch.
- [ ] Export personal state.
- [ ] Make a reversible state change.
- [ ] Import the valid backup and confirm restoration.
- [ ] Attempt malformed import and confirm nothing current is overwritten.

Evidence/export path:

```text

```

## 9. Automated commands

Run from the repository root in this order:

```bash
git diff --check
swift run ShortcutCoachChecks
swift build
./script/build_and_run.sh --verify
codesign --verify --deep --strict --verbose=2 dist/ShortcutCoach.app
find dist/ShortcutCoach.app -type f \( -name 'mac-shortcuts.json' -o -name 'my-mac-environment.json' \) -print
```

- [ ] `git diff --check` exits 0.
- [ ] `swift run ShortcutCoachChecks` exits 0 and reports all checks passed.
- [ ] `swift build` exits 0.
- [ ] `./script/build_and_run.sh --verify` exits 0.
- [ ] Strict signature verification exits 0.
- [ ] Exactly one base catalog resource is found.
- [ ] Exactly one My Mac environment resource is found.
- [ ] Both resources are inside `Contents/Resources/ShortcutCoach_ShortcutCoachCore.bundle`.
- [ ] No duplicate resource appears elsewhere in the bundle.
- [ ] The staged app still launches after removing or moving the development `.build` directory in a disposable checkout.
- [ ] A clean disposable copy/worktree reproduces the full build and verification.

Command results:

```text
git diff --check:
ShortcutCoachChecks:
swift build:
build_and_run --verify:
codesign:
resource inventory:
clean reproduction:
```

## 10. Bundle launch and lifecycle

Start from no running Shortcut Coach processes.

- [ ] Launch `dist/ShortcutCoach.app` through normal Launch Services/Finder behavior—not only by executing its Mach-O directly.
- [ ] Identify the process by bundle identifier `com.gabrielblacher.ShortcutCoach` as well as visible process name.
- [ ] Main window appears automatically.
- [ ] Main window remains alive for at least five seconds.
- [ ] Menu-bar extra appears and remains responsive.
- [ ] Closing the window does not terminate the menu-bar companion.
- [ ] “Open Shortcut Coach” reopens and focuses the existing main window.
- [ ] Reopen does not create duplicate main windows.
- [ ] File/menu command opens the same main window.
- [ ] Relaunch restores a usable window size and respects the configured minimum size.
- [ ] Quit terminates both full-window and menu-bar UI cleanly.

Evidence:

```text
Launch method:
Process/bundle ID:
Window count:
Lifecycle observations:
```

## 11. Three-column full-window UI

- [ ] Sidebar, dense results list, and inspector are simultaneously usable at the minimum supported window size.
- [ ] Sidebar contains library sections, nine apps, dynamic task tags, user collections, and seven My Mac scopes.
- [ ] Result rows show app/owner, action, context/category, key caps, and saved statuses.
- [ ] Inspector shows action, readable key caps, “When to use this,” optional menu path, related shortcuts, saved controls, notes, collections, and verification metadata.
- [ ] No selection produces a calm empty inspector state.
- [ ] Search/filter changes reconcile selection without showing a stale unrelated inspector.
- [ ] Long titles/guidance/source text wrap or truncate deliberately without clipping controls.
- [ ] Dark mode uses semantic colors and readable contrast.
- [ ] No custom chrome conflicts with native materials or system typography.

Evidence/screenshots:

```text

```

## 12. My Mac UI and conflicts

- [ ] All seven My Mac scopes are visible when loaded.
- [ ] Sidebar/result counts match the expected counts.
- [ ] Local results distinguish owner/tool from app name.
- [ ] Inspector displays input, output, scope, confidence, classification, and default status accurately.
- [ ] Command-Y conflict warning is visible and accurate.
- [ ] Both Hammerspoon conflict warnings are visible and accurate.
- [ ] Middle-click conflict warning is visible and accurate.
- [ ] Conflict severity, evidence, and safe test guidance are readable.
- [ ] Conflict styling remains understandable under increased contrast and without relying on color alone.
- [ ] Official Apple sources open as links.
- [ ] Local/system/tool configuration sources display as text and do not pretend to be web links.

Evidence:

```text

```

## 13. Missing/rejected overlay UI

Use dependency injection or disposable signed app copies. Never alter the tracked resource or live state.

- [ ] Missing overlay displays a calm, accessible nonfatal notice.
- [ ] Rejected overlay displays a calm, sanitized nonfatal notice.
- [ ] Notice explains that the nine-app library remains available.
- [ ] Exactly 56 base shortcuts remain usable in both cases.
- [ ] No broken My Mac scope or stale My Mac selection remains active.
- [ ] No raw decoder stack, local path, or sensitive configuration text appears.
- [ ] A valid overlay displays no warning.

Evidence:

```text

```

## 14. Menu-bar parity

- [ ] Manual scope picker includes Everything, My Mac when available, and each supported app.
- [ ] Search is keyboard-focusable immediately or via a documented shortcut.
- [ ] Escape behavior is predictable.
- [ ] Favourites display correctly.
- [ ] Recents display in correct order.
- [ ] Selecting a result opens the full app to the matching inspector.
- [ ] “Open Shortcut Coach” works with the window closed and open.
- [ ] Missing/rejected My Mac state is represented without breaking nine-app search.
- [ ] Menu-bar and full-window results are identical for equivalent query/scope state.

Evidence:

```text

```

## 15. Keyboard and accessibility

- [ ] Entire sidebar → results → inspector flow is keyboard reachable.
- [ ] Search can be focused without a pointer.
- [ ] Arrow keys move through results predictably.
- [ ] Return/Space activates appropriate controls without duplicate actions.
- [ ] Tab order follows the visual/semantic order.
- [ ] Focus remains visible in light and dark mode.
- [ ] Every icon-only button has a VoiceOver label and useful hint where needed.
- [ ] Key-cap groups have a readable combined accessibility value.
- [ ] Result rows announce app/owner, action, chord, and saved statuses.
- [ ] Conflict notices announce severity and meaning.
- [ ] Missing/rejected overlay notices have labels/hints.
- [ ] Related shortcuts and source links have meaningful names.
- [ ] Dynamic type/system text sizing does not clip essential controls at supported sizes.

Evidence:

```text

```

## 16. Appearance and motion

- [ ] Light mode inspected.
- [ ] Dark mode inspected.
- [ ] Increased Contrast inspected.
- [ ] Reduced Motion inspected.
- [ ] Semantic status colors remain legible in all tested combinations.
- [ ] No information depends solely on animation.
- [ ] Reduced Motion avoids unnecessary transitions or animated selection changes.
- [ ] Native materials and dividers remain distinguishable under increased contrast.

Evidence:

```text

```

## 17. Privacy and scope audit

- [ ] Personal data remains under local Application Support only.
- [ ] No account or cloud-sync code exists.
- [ ] No network request is required for normal app operation.
- [ ] No web view exists.
- [ ] No third-party dependency was added.
- [ ] No Accessibility permission request exists.
- [ ] No global keyboard/event monitor exists.
- [ ] No foreground-app detection exists.
- [ ] No automatic shortcut-use tracking exists.
- [ ] No custom shortcut creation/editor exists.
- [ ] No key-binding override or external configuration writer exists.
- [ ] Export/import includes only personal state.

Evidence:

```text

```

## 18. Restore Gabriel's original state

After all state-mutating tests:

- [ ] Quit every Shortcut Coach process.
- [ ] Restore only the three known backed-up files to `~/Library/Application Support/ShortcutCoach/`.
- [ ] Do not broadly delete the Application Support directory.
- [ ] Verify the restored checksums exactly match Section 1.
- [ ] Relaunch the final staged app once.
- [ ] Confirm the original personal state loads without a warning or reset.
- [ ] Quit cleanly after confirmation.

Evidence:

```text
Restored hashes:
Relaunch result:
```

## 19. Commit and repository hygiene

- [ ] Review staged content before every commit with `git diff --cached`.
- [ ] Commits are small and coherent.
- [ ] Existing commits are not rewritten.
- [ ] Protected local artifacts remain untouched and unstaged.
- [ ] `CLAUDE_CODE_HANDOFF_2026-07-12.md` is committed only if Gabriel explicitly requests it.
- [ ] This checklist is committed only if Gabriel explicitly requests it.
- [ ] The active brief receives the final evidence-backed execution report.
- [ ] Final `git diff --check` passes.
- [ ] Final `git status --short --branch` is clean except explicitly retained local handoff/checklist files.

Final commits:

```text

```

Final status:

```text

```

## 20. Final verdict

Choose exactly one:

- [ ] **READY TO RUN** — all required automated and manual checks passed, original personal state restored, and no unresolved product-risk finding remains.
- [ ] **READY WITH DISCLOSED LIMITATION** — only explicitly documented noncritical manual evidence is unavailable; all code, data, recovery, and packaging checks passed.
- [ ] **NOT READY** — at least one correctness, data-safety, catalog-trust, launch, persistence, packaging, or accessibility requirement remains unresolved.

Summary:

```text
Verdict:
Verified commit:
Automated result:
Manual result:
Personal-state restoration:
Remaining limitations:
Recommended follow-ups:
```
