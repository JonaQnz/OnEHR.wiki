# Authentication & Access Control

Forms owns application authentication, authorization, and its own opaque server-side session. System connection plugins (EHRbase, HIP) own only their *target-system* credentials — the active EHRbase/HIP connection is never a Forms browser session.

## Bootstrapping the first administrator

Before the first start with local authentication, set these environment variables once:

```text
FORMS_BOOTSTRAP_ADMIN_USERNAME=admin-name
FORMS_BOOTSTRAP_ADMIN_PASSWORD=a-long-unique-password-of-at-least-12-characters
FORMS_BOOTSTRAP_ADMIN_DISPLAY_NAME=Forms Administrator
FORMS_BOOTSTRAP_ADMIN_EMAIL=admin-name@example.com
```

`FORMS_BOOTSTRAP_ADMIN_EMAIL` is optional and only sets the account's contact email — it's never used as the login username (usernames may not contain `@`). Remove `FORMS_BOOTSTRAP_ADMIN_PASSWORD` after the first successful start; subsequent administrators are managed in **Users**.

The API creates the bootstrap account only when no `ADMIN` role exists yet. Passwords are hashed with Argon2id and never logged. The normal policy requires 12+ characters; a shorter password is accepted only for an explicit bootstrap outside production.

`LOCAL_AUTH_USERNAME` / `LOCAL_AUTH_PASSWORD` are accepted only as a one-time legacy compatibility bootstrap source and are no longer checked on every login.

## Auth modes (`USER_AUTH_MODE`)

- **`local`** (default) — Forms' own accounts, username/password.
- **`hip`** — displays a username/password login and forwards the credentials to the active HIP/Keycloak system-connection plugin. A successful token response creates or resolves a local *shadow user* keyed by the plugin's stable `issuer + subject`. The upstream token is discarded immediately and never reaches the browser — no separate HIP issuer, discovery, callback URL, or client configuration exists in Forms itself.
- **`disabled-development-only`** — accepted only outside production; must never be used for a real deployment.

`SESSION_LIFETIME_MINUTES` controls the server-side session lifetime (default: 480 minutes).

## Granting admin in HIP mode

In `hip` mode there's no local password to bootstrap, and Keycloak/EHRbase generally has no built-in notion of "Forms admin." Two mechanisms decide it, both re-checked on **every** HIP login, not just the first:

1. **Token role claims** — if the Keycloak access token's `realm_access.roles`, or the roles for this connection's `resource_access[client_id]`, contain anything matching `/admin/i`, the user is granted `ADMIN`.
2. **`FORMS_HIP_ADMIN_EMAILS`** — a comma-separated, case-insensitive allowlist of emails (or Keycloak subjects/usernames) always granted `ADMIN` on login, regardless of token claims:
   ```text
   FORMS_HIP_ADMIN_EMAILS=admin@example.com,another-admin@example.com
   ```

Because both are re-evaluated on every login, removing an identity from the allowlist (with no admin token role either) demotes it back to `USER` on its next login. Role changes are recorded as `user.role-changed` audit events with `source: "hip-keycloak-login"`; the decoded claim summary (subject, email, roles, and which mechanism granted admin) is logged as `[AUTH][HIP] Keycloak login`.

## Roles, permissions, and identity

- `ApplicationUser` / `RoleAssignment` — granular, permission-based authorization rather than a fixed admin/user split.
- `IdentityLink` — links a Forms account to an external identity (e.g. a HIP/Keycloak `issuer + subject` pair) for shadow-user resolution.
- `ApplicationSession` — the opaque server-side session backing the browser cookie.
- `AuditEvent` — structured audit log covering authentication and user administration.

## Security properties

- Browser cookie: opaque id, `HttpOnly`, `SameSite=Lax`, `Path=/`, `Secure` when `SESSION_COOKIE_SECURE=true`.
- Passwords use Argon2id; hashes and tokens are never returned by any API or exposed to plugin/browser contexts.
- Deactivating a user or resetting a password revokes all of that user's active sessions immediately.
- HIP credentials are checked only by the active HIP/Keycloak system connection plugin. The returned access token is never persisted, exposed to the browser, or forwarded to Forms plugins.
- Audit events cover authentication and user administration; target-system authentication stays inside the relevant system connection plugin.

See also: [EHRbase Connections](EHRbase-Connections) for how the active EHRbase/HIP connection itself is configured.
