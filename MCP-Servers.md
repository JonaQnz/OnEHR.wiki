# MCP Servers (AI-Agent-Native Tooling)

OnEHR ships two [Model Context Protocol](https://modelcontextprotocol.io/) servers, registered in `.mcp.json` at the repo root, so any MCP-compatible AI agent gets full tool access to both the Forms application and the underlying openEHR template layer out of the box.

```json
{
  "mcpServers": {
    "formbuilder": {
      "command": "node",
      "args": ["packages/mcp-server/dist/index.js"],
      "env": { "FORMBUILDER_API_URL": "http://localhost:3001" }
    },
    "openehr-architect": {
      "command": "node",
      "args": ["packages/openehr-architect-mcp/dist/index.js"]
    }
  }
}
```

## `formbuilder-mcp-server`

Exposes onEHR's own Form Builder, Composition Builder, patient, and form-runtime APIs as MCP tools — the same operations the web UI performs, callable directly by an agent.

**Forms & Templates**
`create_form`, `create_form_draft`, `update_form`, `publish_form`, `archive_form`, `get_form`, `list_forms`, `list_form_versions`, `check_form_script`, `generate_form_from_template`, `apply_template_to_form`, `get_template_fields`, `list_templates`, `import_remote_template`, `list_remote_templates`, `get_remote_template_detail`, `pack_forms_into_document_template`

**Patients**
`create_patient`, `get_patient`, `list_patients`, `sync_patients`

**Live Sessions**
`launch_form`, `create_form_session`, `get_form_session`, `patch_form_session`, `list_form_sessions`, `validate_form_session`, `load_form_session_from_provider`, `submit_form_session_to_provider`, `start_composition_session`, `get_composition_session`, `validate_composition_session`, `attach_composition_block`, `get_patient_composition_sessions`, `get_patient_compositions`

**Integration Functions & Widgets**
`create_aql_function`, `update_aql_function`, `delete_aql_function`, `list_aql_functions`, `run_aql_query`, `create_data_widget`, `update_data_widget`, `delete_data_widget`, `query_data_widget`, `list_widget_packages`

**EHRbase Admin**
Tools in `ehrbaseAdminTools.ts` for direct administrative operations against the connected EHRbase instance.

## `openehr-architect-mcp`

Talks directly to EHRbase's own openEHR **Definitions** REST API — not through the Forms app — so an agent can inspect and author openEHR Operational Templates. No self-hostable, API-driven template-design tool exists in the ecosystem today (researched: Better's Archetype Designer is SaaS-only with no authoring API; LinkEHR has no public self-host/API story; everything else is a Windows-only desktop tool), so this server is a thin, direct bridge to the one genuine, already-running external API for the job.

**Tools**: `list_ehrbase_templates`, `get_ehrbase_template_webtemplate`, `get_ehrbase_template_opt`, `upload_ehrbase_template`, `compose_document_template`

Template composition itself (valid ADL2/AOM constraints) is done by the calling agent, informed by `get_ehrbase_template_opt` on a known-good existing template as a structural reference; EHRbase's own upload validation (a `400` response) is the safety net for a malformed one.

`formbuilder-mcp-server` depends on `openehr-architect-mcp` directly (`pack_forms_into_document_template` reuses its `composeDocumentTemplate`/`deriveDocumentComponents` pipeline) rather than duplicating the OPT-composition logic — a Form's own `sourceTemplates`/bindings are turned into the same `DocumentComponent` shape the lower-level server already knows how to compose, so packing several already-built Forms into one merged document template doesn't require hand-written archetype references.

See also: [Architecture](Architecture), [Integration Functions](Integration-Functions).
