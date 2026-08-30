# Terminology: Form Section vs. Form

OnEHR draws a hard line between two kinds of definitions, both stored as rows in the same `Form` table but distinguished by `kind`:

## Form Section (`kind: "form"`)

A reusable clinical building block — e.g. "Diagnosis", "Vital Signs", "Kleines Blutbild" (a lab panel). Bound to a specific openEHR archetype/template, with its own layout, bindings, and optional Form Scripting. **Not launchable on its own for a patient.**

Form Sections are designed to be small and composable: a single clinical concept, reused across many different Forms. The lab-panel Form Sections, for example, each model a *fixed* named set of analytes as a repeatable group (`repeatMin === repeatMax === N`), with a `beforeLoad` script that pre-fills the analyte names, units, and reference ranges — the clinician only has to enter the measured values.

## Form / Composition (`kind: "composition"`)

A patient-launchable assembly of one or more Form Sections into pages, plus widgets and shared/general data. This is what actually gets started, filled in, and submitted for a real patient — `launch_form` / `start_composition_session` only ever target a Form, never a bare Form Section.

A Form's `extensions["watehr.composition"]` holds its page/block structure: which Form Sections appear on which page, in what order, and how many instances of a repeatable block are pre-wired (e.g. one "Hauptdiagnose" block plus two "Nebendiagnose" blocks, all sourced from the same Diagnosis Form Section).

## Why the split

Modeling every clinical need as one large, bespoke Form leads to duplication — the same "Diagnosis" fields get re-invented slightly differently in every discharge letter, oncology report, and admission note that needs them. Splitting into small Form Sections plus a thin Form wrapper means:

- The same Form Section (e.g. "Kodierte Diagnose") is reused, unchanged, across many Forms.
- A Form's wrapper is exactly where cross-cutting concerns belong — shared/general data entered once, and widgets (read-only patient-data cards) placed alongside the clinical input blocks.
- Real-world clinical workflows launch a *document* (a discharge letter, an admission form), not a bare building block — the Form/Composition is that document.

## In the code

- MCP tools like `create_form`, `update_form`, `publish_form`, `launch_form` all take a `kind` (`"form"` or `"composition"`) — this is the same rename described here, using the pre-rename literal values that the running system still expects.
- `apps/web/src/pages/CompositionBuilder.tsx` is the Form (wrapper) editor; `apps/web/src/pages/FormBuilder.tsx` is the Form Section (building block) editor.
- `apps/web/src/pages/CompositionRuntime.tsx` runs a full Form for a patient; `apps/web/src/components/FormRuntime.tsx` renders a single Form Section block within it (or standalone, for legacy/bare launches).
