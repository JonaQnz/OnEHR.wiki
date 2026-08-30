# Form Scripting Engine

The built-in Scripting Engine lets you attach dynamic behavior directly to a Form Section or Form, in TypeScript, without writing an external plugin.

## Lifecycle hooks

```ts
import { defineFormScript } from "@formbuilder/runtime";

export default defineFormScript(({ form, events }) => {
  events.beforeLoad(() => { /* runs before initial data loads */ });
  events.afterLoad(() => { /* runs after data has loaded */ });
  events.onValidation(() => { /* runs during validation */ });
  events.beforeSubmit(() => { /* runs before submission */ });
  events.afterSubmit(() => { /* runs after a successful submission */ });
});
```

Each hook receives a `LifecycleEvent` that can `cancel(message?)` to abort the operation with a user-facing reason.

## UI state management

Dynamically change field properties via the `ui` API — show/hide, enable/disable, mark required, change labels/options — typically driven by another field's value inside an `onChange` handler.

```ts
form.field('has_allergy').onChange(({ value }) => {
  ui.field('allergy_details').setVisible(value === true);
});
```

## Validation

Cross-field validation that blocks submission until resolved:

```ts
form.field('end_date').validate((value, { form }) => {
  const start = form.values['start_date'];
  if (start && value && value < start) return 'End date must be after start date.';
  return null;
});
```

## Repeatable group operations

Read, replace, add, and remove items in a repeatable group — the mechanism behind the lab-panel Form Sections' fixed-analyte pre-fill (see [Terminology](Terminology)):

```ts
events.beforeLoad(() => {
  const group = form.group('laboratory_analyte_result');
  // repeatMin already creates N empty placeholder items on load, so
  // group.items.length is never 0 — check whether every item is still
  // an empty placeholder instead, so an in-progress draft is never
  // overwritten.
  const allEmpty = group.items.every((item) => !item['analyte_name']);
  if (allEmpty) {
    group.replaceItems([
      { analyte_name: 'Hämoglobin', textual_reference_range: '13.5–17.5', quantity_value: { magnitude: 0, unit: 'g/dL' } },
      // ...
    ]);
  }
});
```

`GroupApi` also exposes `addItem(initial?)`, `removeItem(index)`, `onAddItem`, `onRemoveItem`, and `onItemChange` for runtime-driven (not just load-time) group manipulation.

## Context injection

Every script gets a `context` object with `formId`, `formVersion`, `templateId`, `patientId`, `ehrId`, `sessionId`, `locale`, `mode` (`create`/`edit`/`view`/`preview`), the current `user`, and — when available — the latest Flat Composition for the template as read-only reference data (`context.composition`).

## Integration function calls

Scripts can call installed [Integration Functions](Integration-Functions) synchronously via `functions['package'].name(...)`, or hit external APIs via the async `api.call(...)` / `api.request(...)` connector surface.

## Where scripts are compiled and run

- Compiled server-side to plain JS + a generated `.d.ts` (`FieldId`, `GroupId`, `FormValues`, `GroupItems` types are derived from the form's own fields, so `form.field('typo')` fails to typecheck) via `formScriptCompiler.ts` / `formScriptAiService.ts`.
- Executed in the browser inside `FormRuntime.tsx` / `CompositionRuntime.tsx` for live sessions, and inside the Form Builder's Preview tab for design-time testing.
