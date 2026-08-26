# Configurable Settings — Analysis & Roadmap

**Status:** P0 and all four P1 items implemented (see below). Everything else in this document is analysis only, not yet implemented. This is the design reference for turning currently-hardcoded, one-size-fits-all behavior into settings that are configurable **globally (backend)**, **globally (frontend)**, and **per form / per Composition**.

## Why this exists

A lot of runtime behavior added recently (session reuse, autosave, the openEHR CONTRIBUTION grouped-save pipeline, lifecycle/change-type defaults) currently follows exactly one hardcoded policy for every form. Some forms genuinely need different behavior — e.g. a patient-registration form should probably always create a new session, while a progress-note form should resume the same draft; a Composition combining unrelated dashboard widgets shouldn't necessarily require atomic multi-form saves the way a discharge-summary Composition should.

## Existing extension points (reuse these, don't invent new ones)

Three places already exist for exactly this kind of configuration — every proposal below slots into one of them:

| Location | Scope | Type | Currently holds |
|---|---|---|---|
| `AppConfig` (`apps/api/src/services/configService.ts`, persisted to `.data/config.json`) | Backend, global | TS interface | EHRbase connection(s), auth mode, session lifetime, plugin settings, patient-registry template id, script-AI config |
| `CanonicalForm.settings` (`packages/core/src/canonical/index.ts`) | Per form | `{ submission?: FormSubmissionSettings; runtime?: FormRuntimeSettings; ... }` | `submission.providerId`/`submission.workflow` (already wired into `formLaunchService.ts`, `n8nDataProvider.ts`, `LiveForm.tsx`), `runtime.defaultMode` (already wired, editable in `FormBuilder.tsx`'s inspector panel) |
| `CompositionDefinition` (`packages/core/src/composition/index.ts`) | Per Composition | Plain fields | `viewMode: 'tabs' \| 'stacked'` (already wired, editable per-Composition + remembered per-browser in `localStorage`) |
| `packages/openehr-engine/src/index.ts` `OPEN_EHR_FORM_EXTENSION` (`OpenEhrFormOptions`) | Per form | `{ storageStrategy?: 'always_new' \| 'update_latest' }` | **Defined, has a getter/setter (`getOpenEhrFormOptions`/`withOpenEhrFormOptions`), but read by nothing.** See P0 below. |

There's no separate "frontend settings" store today — frontend-only defaults are currently either hardcoded constants in the component file, or (for view mode) a plain `localStorage` key. The proposal below keeps that pattern: a small number of org-wide frontend defaults belong in `AppConfig` (fetched once via the existing `/api/config` shape) with the same `localStorage` per-browser override pattern `viewMode` already uses.

---

## Priority list

**P0** = do first, near-zero cost (wiring, not new schema). **P1** = high value. **P2** = medium value. **P3** = nice-to-have / rare.

### Per-form settings (`CanonicalForm.settings.runtime` / `OPEN_EHR_FORM_EXTENSION`)

| P | Setting | Lives in | Current (hardcoded) behavior | File(s) to change |
|---|---|---|---|---|
| **P0 ✅ done** | `storageStrategy: 'always_new' \| 'update_latest'` | `OPEN_EHR_FORM_EXTENSION` (already existed) | **Implemented.** `createFormSession`/`startCompositionSession` now check `getOpenEhrFormOptions(form.canonical_json).storageStrategy` before reusing an open session; `'always_new'` skips reuse the same way an explicit `forceNew` already did, as the form's own default. Editable per form via the new "Session Reuse" dropdown in `FormBuilder.tsx`'s runtime-settings inspector panel (same tab as "Default Runtime Mode"). Default (no extension set) behavior is unchanged. Covered by `apps/api/tests/session-reuse.test.js` (5 tests) + one test in `composition-session.test.js`; verified live against the real API. | `apps/api/src/services/formSessionService.ts`, `apps/api/src/services/compositionSessionService.ts`, `apps/web/src/pages/FormBuilder.tsx` |
| **P1 ✅ done** | `autosaveEnabled: boolean`, `autosaveDebounceMs: number` | `settings.runtime` (new fields) | **Implemented.** LiveForm.tsx resolves both from the form's own `settings.runtime`, falling back to a new `GET /api/config/runtime-defaults` (gated at `form.execute`, same "one safe field for a narrower audience" pattern `preview-defaults` already used) backed by `AppConfig.autosaveEnabledByDefault`/`autosaveDebounceMsDefault`. `autosaveEnabled: false` only disables the debounced timer - the manual "Entwurf speichern" button is unaffected. Editable per form in `FormBuilder.tsx`'s runtime-settings panel; global default on the Config page. | `apps/web/src/pages/LiveForm.tsx`, `apps/web/src/pages/FormBuilder.tsx`, `apps/api/src/routes/configRoutes.ts`, `apps/api/src/services/configService.ts` |
| **P1 ✅ done** | `pushDraftsToProvider: boolean` | `settings.runtime` (new field) | **Implemented.** `autosaveFormSessionDraft` (the debounced autosave and the manual "Entwurf speichern" button both call this) resolves `pushDraftsToProvider` via `resolvePushDraftsToProvider()` - the form's own setting wins, else the new global `pushDraftsToProviderByDefault` in `AppConfig` (defaulting to `true` - unchanged behavior for every form that sets nothing). `false` only skips the provider-push half of the action; the local DB write always happens either way, and a final submit always pushes regardless. Editable per form in `FormBuilder.tsx`'s runtime-settings panel ("Entwürfe an Provider senden"); global default on the Config page (same card as the autosave settings). 4 new unit tests (`push-drafts-to-provider.test.js`) exercising the real compiled service function; setting round-tripped live through get_form/update_form. | `apps/api/src/services/formSessionService.ts` (`autosaveFormSessionDraft`, `resolvePushDraftsToProvider`), `apps/api/src/services/configService.ts`, `apps/web/src/pages/FormBuilder.tsx`, `apps/web/src/pages/Config.tsx` |
| **P2** | `defaultChangeType: 'modification' \| 'amendment' \| 'ask'` | `settings.runtime` (new field) | Re-editing an already-`complete` composition always defaults `changeType` to `'modification'` unless the caller explicitly overrides it per call (`formSessionService.ts:783`). No per-form policy for "this form's edits are usually corrections, default to amendment" or "always make the user pick." | `apps/api/src/services/formSessionService.ts` (`submitFormSessionToProvider`) |
| **P2** | `requireChangeDescription: boolean` | `settings.runtime` (new field) | `changeDescription` is always optional. Some clinical-governance policies require a reason on every correction. | `apps/api/src/services/formSessionService.ts`, `apps/web/src/pages/LiveForm.tsx` |
| **P3** | `draftValidationStrictness` | `settings.runtime` (new field) | Draft-mode validation (`autosaveFormSessionDraft`) rejects invalid *typed* values but always allows missing-required fields, globally. Rarely worth varying per form. |  |

### Per-Composition settings (`CompositionDefinition`)

| P | Setting | Lives in | Current (hardcoded) behavior | File(s) to change |
|---|---|---|---|---|
| **P1 ✅ done** | `requireAtomicCommit: boolean` | `CompositionDefinition` (new field) | **Implemented.** `commitClinicalTransaction` resolves `requireAtomicCommit` (Composition's own setting, else the new global `requireAtomicCommitByDefault` in `AppConfig`, defaulting to `true` — unchanged behavior for every Composition that sets nothing). Only an explicit `false` on both is allowed to fall back to a new `commitSequentialFallback()` path, which saves each operation independently via the same single-composition `commit()` path `submitFormSessionToProvider` already uses (real per-form conflict detection included) and reports the outcome honestly - `committed` only if every operation succeeded, `partial` (new `ClinicalTransactionStatus` value) if some did, `failed` if none did - never a blanket success. A new `ClinicalTransaction.atomic: boolean?` column records whether a commit actually landed as one real Contribution or via the fallback, so the UI never has to infer atomicity from `contributionUid` alone. Editable per Composition via CompositionBuilder's "Gemeinsames Speichern" dropdown (next to "Ansicht im Vorgang"); global default editable on the Config page. 6 new unit tests (`clinical-transaction-fallback.test.js`) - the only way to exercise the fallback, since this deployment's real EHRbase always supports Contribution; the unaffected atomic path was separately re-verified live. | `apps/api/src/services/clinicalTransactionService.ts`, `apps/api/src/services/configService.ts`, `apps/api/prisma/schema.prisma` (new migration), `apps/web/src/pages/CompositionBuilder.tsx`, `apps/web/src/pages/Config.tsx`, `apps/web/src/pages/CompositionRuntime.tsx` |
| **P2** | `groupedSaveEnabled: boolean` | `CompositionDefinition` (new field) | Every Composition now shows the single "Alle Änderungen speichern" button (`CompositionRuntime.tsx`) committing all children as one Contribution. Some Compositions genuinely group *unrelated* forms (a dashboard-style page) where independent per-child submission is the actually-correct model, not a grouped clinical transaction. | `apps/web/src/pages/CompositionRuntime.tsx` |
| **P3** | Transaction description template | `CompositionDefinition` (new field) | `commitTransaction()` always sends the Composition's own `record.name` as the Contribution's `transactionDescription`. Rarely worth customizing. | `apps/web/src/pages/CompositionRuntime.tsx` |
| — | `viewMode: 'tabs' \| 'stacked'` | already exists | — | — |

### Backend global settings (`AppConfig`)

| P | Setting | Current (hardcoded) behavior |
|---|---|---|
| **P1 ✅ done** | `sessionReuseDefault: 'reuse' \| 'always-new'` | **Implemented.** `resolveSessionAlwaysNew()` in `configService.ts` - a form/Composition's own `storageStrategy` (per-form P0 above) always wins when set; unset defers to this new global default (defaulting to `'reuse'` - unchanged behavior for everything that sets nothing). Shared by `createFormSession` (`formSessionService.ts`) and `startCompositionSession` (`compositionSessionService.ts`) so there's exactly one place this resolves, not two independently-hardcoded copies. Takes the resolved default as a parameter rather than calling `getConfig()` itself, so it stays on the normal cross-module (and test-mockable) path - the first version of this change called `getConfig()` directly from within the same file as its own definition and silently ignored the global default, caught by the new tests below. Editable on the Config page (new "Session-Wiederverwendung" card). 5 new unit tests (`session-reuse-default.test.js`) covering both the form side and the Composition side; verified live against the real API. |
| **P1 ✅ done** | `requireAtomicCommitByDefault: boolean` | **Implemented** alongside the per-Composition setting above — see that row. Defaults to `true` (unchanged behavior). Editable on the Config page. |
| **P1 ✅ done** | `autosaveEnabledByDefault: boolean`, `autosaveDebounceMsDefault: number` | **Implemented** alongside the per-form setting above — see that row. |
| **P2** | `defaultChangeTypeOnReEdit` | Global default for the per-form setting above. |
| **P3** | `clinicalTransactionRetryWindowMinutes` | A `ClinicalTransaction`'s `clientRequestId` idempotency has no expiry policy today — a `ready`-but-never-committed transaction can technically be resumed indefinitely. Low priority; only matters for very long-abandoned sessions. |
| **P3** | `composerNameSource: 'user-id' \| 'display-name'` | `composerName`/`committer.name` is always `actor.userId` (a raw id, not a resolved display name) throughout `formSessionService.ts`/`clinicalTransactionService.ts`. Would need a user-display-name lookup to be worth adding. |

### Frontend global settings

There's no dedicated frontend-settings store yet; these would be small additions to the existing public `/api/config` shape (read once, cached), following the exact pattern `CompositionRuntime.tsx` already uses for `viewMode` (`localStorage` per-browser override on top of a server-provided default).

| P | Setting | Current (hardcoded) behavior |
|---|---|---|
| **P1 ✅ done** | Autosave debounce (reads backend default, see above) | **Implemented** — see the per-form row above; this row and that one were the same piece of work. |
| **P2** | Default Composition view mode, org-wide | Currently defaults to whatever the Composition's own author picked, or `'tabs'`; per-browser override already works via `localStorage`. An org-wide default (e.g. clinics that always prefer stacked) doesn't exist yet. |
| **P2** | Unsaved-changes navigation guard on/off | `CompositionRuntime.tsx`'s `pendingNav` modal always fires when any child iframe reports itself dirty. Some orgs may find this friction unwanted if autosave is trusted. |
| **P3** | Require an explicit confirmation dialog before "Alle Änderungen speichern" commits | Currently commits immediately on click (no "are you sure" step) — relevant for organizations wanting an extra confirmation gate on a multi-document clinical save. |
| **P3** | Validate-on-blur vs validate-on-submit-only | Global UX default, currently a single fixed behavior in `FormRuntime.tsx`. |

---

## Recommended implementation order

1. ~~**P0 — wire up `storageStrategy`.**~~ ✅ Done.
2. ~~**P1 — `requireAtomicCommit` per Composition + `requireAtomicCommitByDefault` global.**~~ ✅ Done.
3. ~~**P1 — autosave debounce + enable/disable, per form and global default.**~~ ✅ Done.
4. ~~**P1 — `pushDraftsToProvider` per form + global default.**~~ ✅ Done.
5. ~~**P1 — `sessionReuseDefault` global.**~~ ✅ Done. All P0/P1 items are now implemented.
6. Everything P2/P3 as follow-up, roughly in the table order above. *Next up, in priority order: `defaultChangeType`/`requireChangeDescription` per form, `groupedSaveEnabled` per Composition, org-wide default Composition view mode, unsaved-changes navigation guard toggle.*

## Where to add the UI

`FormBuilder.tsx`'s existing per-form settings inspector (the same panel that already renders the `defaultMode` dropdown, `apps/web/src/pages/FormBuilder.tsx:2281`) is the natural home for every new per-form setting above — same `updateRuntimeSetting()` helper, same panel. Per-Composition settings belong in the Composition Builder's equivalent settings panel, alongside the existing `viewMode` control.
