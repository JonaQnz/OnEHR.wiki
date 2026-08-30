# Getting Started

## Prerequisites

- **Node.js** `v18.x` or higher
- **npm** `v9.x` or higher
- **Docker & Docker Compose** (highly recommended for the EHRbase backend stack)

## Method 1: Docker Compose (recommended)

```bash
git clone https://github.com/JonaQnz/OnEHR.git
cd OnEHR
docker-compose up --build
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- API: [http://localhost:3001/api/health](http://localhost:3001/api/health)
- PostgreSQL: `localhost:5432`

## Method 2: Local development

```bash
npm install
npm run build:packages
```

Set up the database:
```bash
cp apps/api/.env.example apps/api/.env
# update DATABASE_URL if needed
cd apps/api
npx prisma migrate dev
npx prisma db push
cd ../..
```

Bootstrap the first administrator (local auth mode — see [Authentication & Access Control](Authentication-and-Access-Control) for HIP/Keycloak mode):
```text
FORMS_BOOTSTRAP_ADMIN_USERNAME=admin-name
FORMS_BOOTSTRAP_ADMIN_PASSWORD=a-long-unique-password-of-at-least-12-characters
FORMS_BOOTSTRAP_ADMIN_DISPLAY_NAME=Forms Administrator
```

Start both dev servers:
```bash
cd apps/api && npm run dev   # backend
cd apps/web && npm run dev   # frontend, separate terminal
```

## Connecting EHRbase

Configure at least one EHRbase connection (see [EHRbase Connections](EHRbase-Connections)) before importing WebTemplates or launching forms against real patient data — `docker-compose.yml` includes a local EHRbase stack for development, or point at an existing instance.

## Enabling MCP tooling

Both bundled MCP servers (see [MCP Servers](MCP-Servers)) are registered in `.mcp.json` at the repo root. Build them once:
```bash
npm run build --workspace=formbuilder-mcp-server
npm run build --workspace=openehr-architect-mcp
```
Any MCP-compatible agent (including Claude Code) pointed at this repo picks them up automatically.

## Next steps

- [Terminology](Terminology) — understand Form Sections vs. Forms before designing anything.
- [Form Scripting Engine](Form-Scripting-Engine) — add lifecycle logic, validation, and prefill to a form.
- [Plugin SDK](Plugin-SDK) — extend the platform with custom fields or backend functions.
- [Configurable Settings](Configurable-Settings) — session reuse, autosave, and atomic-commit behavior, globally or per form.
