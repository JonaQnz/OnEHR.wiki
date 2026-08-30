# Integration Functions: AQL & Code Functions, Data Widgets

Reusable, versioned server-side logic that forms (via the [Form Scripting Engine](Form-Scripting-Engine)) or standalone widgets can call — instead of every form re-implementing the same query or calculation.

## AQL Functions

An `AqlFunction` wraps a named, parameterized AQL query, backed by **EHRbase's own stored-query service** — not a query string kept only in onEHR's database. `apps/api/src/services/aqlFunctionService.ts` treats the local `query` field as a read-through cache of what's actually defined on EHRbase under that function's qualified name, and tracks the `ehrbaseVersion` EHRbase reports for it.

- `packageName` + `name` form a stable, versioned identifier (`package.name`), matching the same shape the Form Scripting Engine's `functions` object uses.
- `parameters` declare required/optional inputs with defaults.
- `autoload: true` functions run automatically and land in a script's `context.aql[...]`, so a form can read pre-fetched clinical data without an explicit call.
- Identifiers are validated against `IDENTIFIER`/`NAME_SEGMENT` patterns, and query text is checked against an `UNSAFE_AQL` denylist (`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `GRANT`, `REVOKE`) — AQL functions are read-only by construction.

## Code Functions

A `CodeFunction` is a small, sandboxed JavaScript function (not AQL) — for calculations, formatting, or logic that doesn't need a database round-trip. Code is validated against an `UNSAFE_CODE` denylist (`import`, `require`, `fetch`, `XMLHttpRequest`, `WebSocket`, `eval`, `Function`) before it can be saved, so a code function can't reach the network or escape its sandbox.

The bundled `formbuilder-plugin-clinical-scores` plugin ships example clinical calculations in the same shape (`clinical.calculateBmi`, `clinical.calculateNews2`), callable from any form's script the same way a user-authored Code Function would be.

## Data Widgets

A `DataWidget` is a read-only "show me patient data" card, built on top of an AQL Function rather than tied to any single form. Typical flow:

1. `create_aql_function` (or the UI) defines and names the query.
2. `create_data_widget` wires a widget to that function, with a chart/table presentation.
3. `query_data_widget` runs it against a real patient to sanity-check the returned rows.
4. The widget is placed inside a Form's page (`extensions["watehr.composition"]`) alongside the clinical input blocks — e.g. a "Recent Lab Trend" chart sitting next to the lab-entry Form Section that feeds it.

## Reachable from an MCP agent

AQL Functions and Data Widgets are exposed as `formbuilder-mcp-server` tools (`create_aql_function`, `update_aql_function`, `list_aql_functions`, `run_aql_query`, `create_data_widget`, `query_data_widget`, `list_widget_packages`), so an AI agent can define and validate a new integration function against a real patient without leaving the tool-calling loop. Code Functions are currently REST-API-only (`/api/functions/code`, also reachable from the Config page) — no MCP tool wraps them yet. See [MCP Servers](MCP-Servers).
