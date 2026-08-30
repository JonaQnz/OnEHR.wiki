# Plugin SDK

Plugins are ordinary TypeScript/JavaScript npm packages using the shared `plugin-api` contract. The server securely executes trusted backend code while dynamically serving frontend React extensions — plugins never need to know onEHR's internals, only the `plugin-api` surface.

## Enabling plugins

Install the plugin package in the repository, then list it in your environment variables or local `data/config.json`:

```json
"pluginPackages": [
  "formbuilder-plugin-aql-prefill",
  "formbuilder-plugin-iframe",
  "formbuilder-plugin-clinical-scores",
  "formbuilder-plugin-postal-lookup",
  "formbuilder-example-n8n-plugin"
]
```

## Included plugins

| Package | What it does |
|---|---|
| `formbuilder-plugin-aql-prefill` | Query EHRbase via AQL to automatically prefill form data, configurable on a form, group, or field level directly via the designer. |
| `formbuilder-plugin-iframe` | Frontend custom field plugin that embeds an iframe anywhere in a form; demonstrates custom layout fields and runtime renderers. |
| `formbuilder-plugin-clinical-scores` | Ships reusable clinical calculation functions (`clinical.calculateBmi`, `clinical.calculateNews2`) callable from any form's [Form Scripting Engine](Form-Scripting-Engine). |
| `formbuilder-plugin-postal-lookup` | Looks up city/state from a German/Austrian/Swiss/Liechtenstein postal code via the open-source OpenPLZ API, for use in a form's script. |
| `formbuilder-example-n8n-plugin` | Provisions an [n8n](https://n8n.io/) webhook-to-EHRbase workflow from form settings, triggered on events like `afterSubmit`. |
| `formbuilder-example-vitals-plugin` | Small example plugin for testing the plugin system itself. |

## Two kinds of extension point

### Function packages (backend, callable from scripts)
A `FunctionPackageDefinition` (see `formbuilder-plugin-clinical-scores/src/index.ts`) declares an `id`, a `version`, and a list of named `functions`, each with `parameters`, `returns`, and an `execute` implementation. These become reachable from the [Form Scripting Engine](Form-Scripting-Engine) as `functions['package-id'].functionName(...)`.

### Frontend field injections (custom UI in the Designer/Runtime)
- **`registerField`** — inject an entirely new drag-and-drop component into the Form Builder's *Layout Elements* toolbox.
- **`registerRenderer`** — provide the native React implementation for that custom field when it's actually executed inside `FormRuntime` (Live Mode / Preview).

The iframe plugin is the reference implementation for this pattern: it registers both a designer-time field and a runtime renderer for the same field type.

## Backend execution model

The server executes plugin backend code itself (trusted, in-process) while dynamically serving each plugin's frontend bundle to the browser — plugin actions are reachable via `POST /api/plugins/actions/:pluginId/:actionId`, and plugin manifests/UI contributions are listed at `GET /api/plugins`.
