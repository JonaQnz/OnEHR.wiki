# Architecture

OnEHR is an npm workspaces monorepo split into two deployable apps and a set of shared packages.

```text
onehr/
├── docker-compose.yml           # Multi-container setup (PostgreSQL, API, Web)
├── .mcp.json                    # MCP server registration (formbuilder + openehr-architect)
├── apps/
│   ├── api/                     # Express.js + TypeScript + Prisma ORM backend
│   └── web/                     # React + Vite + TypeScript frontend
└── packages/
    ├── core/                            # Shared TypeScript interfaces & canonical models
    ├── openehr-engine/                  # Pure openEHR mapping & form-definition helpers
    ├── plugin-api/                      # Plugin SDK definitions & runtime interfaces
    ├── react-form-builder2/             # Drag-and-drop UI component library
    ├── mcp-server/                      # formbuilder-mcp-server
    ├── openehr-architect-mcp/           # Direct EHRbase Definitions API as MCP tools
    └── (plugins...)                     # aql-prefill, iframe, clinical-scores, postal-lookup, examples
```

## Layered separation

- **`core`** holds the canonical form model, composition model, form-runtime types, and form-scripting types. Neither app talks openEHR-wire-format directly to the UI — everything routes through `core`'s canonical JSON.
- **`openehr-engine`** is pure mapping logic (WebTemplate → canonical, canonical → FLAT/openEHR paths) with no HTTP, no database, no React. It's deliberately reusable outside the web app.
- **`apps/api`** owns persistence (Prisma/PostgreSQL), authentication, EHRbase connectivity, plugin execution, and all business services (form generation, session lifecycle, clinical transactions, AQL/code functions).
- **`apps/web`** is the designer, the live runtime, and the admin surfaces (users, config, templates). It renders `core` canonical JSON and never encodes openEHR-specific logic itself.
- **`plugin-api`** is the one stable contract both the app and every plugin package compile against, so plugins don't need to know the app's internals.

## Data flow: designing a form

1. A WebTemplate JSON is imported (`POST /api/templates/import`) and parsed by `apps/api/src/parsers/webTemplateParser.ts` into a flat field registry.
2. `POST /api/forms/generate` (or the MCP `generate_form_from_template` tool) turns that registry into a canonical `Form` — a layout tree of containers/rows/columns/fields, each leaf carrying its openEHR binding (`path`, `rmType`, `archetypeNodeId`, ...).
3. The Designer (`FormBuilder.tsx`) renders that canonical layout via `react-form-builder2`, using `formBuilderAdapter.ts` to go canonical ⇄ builder-item array.
4. Saving calls `update_form` (draft) then `publish_form` (immutable, versioned release).

## Data flow: running a form for a patient

1. `launch_form` (or the UI) creates a `FormSession`/`CompositionSession` for a `Form` + `Patient`.
2. `FormRuntime.tsx` (single Form Section) or `CompositionRuntime.tsx` (multi-block Form) hydrates the canonical layout, runs the Form Scripting Engine's `beforeLoad`/`afterLoad` hooks, and optionally loads a Flat Composition from EHRbase for prefill.
3. Edits autosave as drafts (debounce configurable — see [Configurable Settings](Configurable-Settings)); `beforeSubmit`/`afterSubmit` hooks run around the real submission.
4. Submission maps canonical values back to openEHR paths and commits a Composition (or a grouped multi-block Contribution) to the active EHRbase connection.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, TypeScript, React Router, Recharts, customized `react-form-builder2` |
| Backend | Node.js, Express.js, TypeScript, Prisma ORM, Argon2id, `jose` |
| Database | PostgreSQL (JSONB for canonical forms, sessions, audit events) |
| AI tooling | Two MCP servers on `@modelcontextprotocol/sdk` + `zod` |
| Containerization | Docker & Docker Compose |

See also: [Terminology](Terminology), [MCP Servers](MCP-Servers), [Authentication & Access Control](Authentication-and-Access-Control).
