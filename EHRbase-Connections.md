# Multi-Connection EHRbase Support

OnEHR can talk to more than one EHRbase (or HIP-fronted EHRbase) instance, each with its own pluggable authentication method, rather than a single hardcoded endpoint.

## Why

Different deployments (dev/staging/prod, or multiple hospital systems) need different EHRbase endpoints and different auth — some use HTTP Basic auth against a local EHRbase, others sit behind a HIP/Keycloak gateway that issues short-lived bearer tokens. Hardcoding one connection made it impossible to point the same Forms instance at more than one target, or to swap auth strategy without a code change.

## How it works

- `EhrbaseConnection` definitions live in `AppConfig` (`apps/api/src/services/configService.ts`, persisted to `.data/config.json`), each with its own URL and `EhrbaseAuthPluginId`.
- `EhrbaseConnectionAuthPlugin` (`apps/api/src/services/ehrbaseConnectionPlugins.ts`) is the contract each auth strategy implements:
  ```ts
  interface EhrbaseConnectionAuthPlugin {
    id: EhrbaseAuthPluginId;
    displayName: string;
    createRequestConfig(connection: EhrbaseConnection): Promise<Pick<EhrbaseRequestConfig, 'headers' | 'auth'>>;
    authenticateLogin?(connection: EhrbaseConnection, credentials: { username: string; password: string }): Promise<HipLoginIdentity>;
  }
  ```
- `getEhrbaseRequestConfig()` resolves the *active* connection's headers/auth for every outgoing request to EHRbase — AQL queries, Composition commits, template imports, and so on all go through this single resolution point rather than each service hardcoding its own auth.
- A token cache avoids re-authenticating on every request for token-based auth plugins.
- `authenticateLogin` is the same hook [HIP auth mode](Authentication-and-Access-Control) uses to turn a username/password submitted to Forms into a Keycloak identity, without that token ever reaching the browser.

## Patient discovery

With a connection active, onEHR can discover **every EHR** in that EHRbase instance as a `Patient` record, flagging which ones are natively registered in EHRbase versus imported from an external registry — rather than requiring every patient to be pre-registered through the Forms UI first.

## Native drafts

Drafts created while filling out a Form persist as real EHRbase versions (not only rows in the local Postgres database), so in-progress clinical documentation is visible and recoverable directly from EHRbase, not just from Forms' own session table.

See also: [Authentication & Access Control](Authentication-and-Access-Control), [MCP Servers](MCP-Servers) (the `openehr-architect-mcp` server talks to EHRbase's Definitions API directly, independent of the active connection's data-plane auth).
