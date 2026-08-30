# OnEHR Wiki

Welcome to the OnEHR wiki — the openEHR-native Clinical Form Platform.

## Pages

- [Getting Started](Getting-Started) — install, run, and connect EHRbase.
- [Architecture](Architecture) — monorepo layout, layered separation, data flow, tech stack.
- [Terminology](Terminology) — Form Section vs. Form (Composition), and why the split exists.
- [Authentication & Access Control](Authentication-and-Access-Control) — auth modes, RBAC, HIP/Keycloak admin, session security.
- [EHRbase Connections](EHRbase-Connections) — multi-connection support, pluggable auth, patient discovery, native drafts.
- [Form Scripting Engine](Form-Scripting-Engine) — lifecycle hooks, UI state, validation, repeatable groups, context.
- [Integration Functions](Integration-Functions) — AQL Functions, Code Functions, and Data Widgets.
- [Plugin SDK](Plugin-SDK) — the `plugin-api` contract, included plugins, `registerField`/`registerRenderer`.
- [MCP Servers](MCP-Servers) — `formbuilder-mcp-server` and `openehr-architect-mcp`, and their full tool inventories.
- [Configurable Settings](Configurable-Settings) — analysis and prioritized roadmap for turning currently-global, hardcoded behavior (session reuse, autosave, atomic multi-form saves, change-type defaults) into settings configurable per form, per Composition, and globally (backend/frontend).
