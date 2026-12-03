# Engineering Rules

- Use Go 1.26.
- Use `github.com/lithammer/shortuuid/v4` for new product IDs, with its default alphabet. IDs retain all 128 UUID bits; never truncate them or invent another alphabet. Treat IDs as opaque, case-sensitive strings. Keep provider-owned IDs in their provider's format.
- Store product IDs and references as text. Preserve existing ID strings and links; generate shortuuids only for new records. Security tokens still use cryptographically secure token generation.
- Write self-documenting code. Add comments only to explain non-obvious behavior, constraints or reasons the code cannot express; omit comments that narrate the code.
- Keep implementations and JSON minimal; every line and field must earn its place. Prefer correcting contracts and deleting duplication over adding branches or layers.
- Publish MCP tool input schemas compatible with Antigravity/Google function declarations: one concrete type per property, explicit items for arrays, and only genuinely required fields in `required`. Represent optionality by omission instead of nullable type unions. Keep dynamic maps as open objects, validate their contents in the owning handler, and preserve documented empty-string/list clearing.
- Workspace members share records and named presets outside Follow Ups. Follow Ups has fixed Everyone and Assigned to me views; other saved filters are private to their creator. Active search, conditions, preset selection and navigation belong to each client instance.
- Core CRM properties are built in and available in every workspace without custom-schema setup. Custom properties extend the core model; preserve existing property IDs, values and history when adopting compatible fields.

- Never add useless or fake tests. Every test must run in the normal verification path, exercise real production behavior, and fail when that behavior breaks. Delete tautologies, tests of trivial helpers or forwarding, checks of source text or internal constants, duplicate coverage, and permanently skipped or inactive tests.
- Fakes may isolate external boundaries; they must preserve the real contract and never stand in for end-to-end verification.
- Write one statement per line; never join statements with semicolons.
- Trim strings at real input boundaries only: user input, config files, env vars, HTTP payloads, CLI args, and persisted loose text. Do not sprinkle `strings.TrimSpace` over internal constants, typed IDs, enum values, or values that have already crossed a validation boundary.
- When there's an opportunity for dramatic simplification or restructuring, bring it up. Favor moves that delete layers, unify shapes, collapse special cases, or make the design inevitable over incremental patches.
- Bug fixes should first look for deletion or correction of the underlying contract. A solution that only adds branches, flags, helpers, or UI glue is suspicious.
- Keep concrete implementations focused and interfaces small.
- Put behavior in the layer that owns the concept.
- Split files when a feature starts mixing transport, persistence, formatting, and UI concerns. Avoid pushing files toward 1k lines without a strong structural reason.
- Keep feature diffs scoped. Do not mix unrelated UI polish, dependency churn, or generated output into behavioral changes.
- Keep `main.go` files as command dispatch and process entrypoints only. Domain types, helpers, clients and request/response shapes belong in the package that owns that concept.
- Use Fx constructors directly in `fx.Provide`; avoid pass-through wrappers.
- Do not add defensive nil checks for required constructor-injected dependencies. If a required Fx service is missing, fail fast; model truly optional dependencies explicitly.
- Never commit secrets. Configuration comes from flags and env vars; document them in `.env.example`.
- Target deployments run the server on a VM and clients on user computers; never assume client-local file paths are visible to the server.
- Before handing off a completed feature or fix, run a code-review pass.
- Tests that require Postgres must fail when it is unavailable.

## Jaz design language

Linear is the reference and Jaz Tasks its in-house model; CRM and future products match both.

- Make aesthetic, product and UI/UX decisions as a world-class product designer and product manager. Start from the established, well-tested patterns of leading products for the same job, such as chat threads, mail readers, composers, lists and navigation, and adapt them to Jaz instead of inventing new interactions. Judge every screen in its idle and busy states: each element earns its space at the moment it appears.
- Calm, dense work surfaces. Records set the hierarchy; no filler copy, explanatory paragraphs or decorative UI.
- Colour comes only from the tokens in `frontend/src/styles.css` (see `frontend/THEMING.md`): `bg` content, `panel` chrome, `raised` menus and dialogs, `ink`/`ink-2`/`ink-3` text, `border` hairlines, `primary` for selection and primary actions with white labels. Support light, dark and MCP host themes.
- Inter 13px for UI, 12px for secondary text, medium-weight headings, tabular figures for counts. Icons are 16px in `ink-2`.
- `--radius-control` (6px) for controls and rows, `--radius-card` (10px) for cards, menus and popovers. Separate surfaces by fill, not outlines; only floating layers get shadows.
- Actions use `Button` from `@jaz/ui/button`, the source package in Jaz Tasks `ui/`. Both products pin the same Git commit. Choose `variant` and `size`; callers add layout only. Keep form submission explicit with `type="submit"`; update the shared source instead of copying styles or adding another Button.
- Tasks' 232px sidebar, slim page headers, aligned table rows and short board cards. Create and edit in dialogs or contextual controls.
- Menus share `components/ui/menu.tsx`, `context-menu.tsx` and `dropdown-menu.tsx`, kept identical in every product: 32px rows of icon and label, `ink-3` shortcut hints where a shortcut exists, a filled ▸ on submenus, edge-to-edge separators. Group properties, then actions, then delete; delete stays neutral and confirms. Property submenus use `ContextMenuOptions`: a filter field, a check on the current value and number keys 1–9.
- Right-click menus repeat visible controls, never replace them. Hover and selection fills stay subtle; focus stays visible.
- Motion is 100–160ms on named properties, interruptible, and off under reduced motion. No bounce or load choreography.
- Inline MCP results fit their content; full app views keep navigation and record links.
- Verify UI in the real screen with realistic data, both themes and a narrow width, against Tasks and Linear.

## Backend architecture

- Imports point one way: `server` -> `httpapi/<feature>` -> `internal/<feature>` and the public `records` and `interactions` -> `storage` contracts. Feature packages must not import `server`, `httpapi`, or `storage/postgres`; the Postgres adapter must not import feature packages.
- The root package `crm` (`github.com/gluonfield/jaz-crm`), `records`, `interactions` and `errs` are the public API other Go programs embed. `crm` is a composition root like `internal/app`: it builds the services on the host's pool, and `CRM.Actor` turns a user the host has already authenticated and admitted to a tenant into a `records.Actor`. The tenant ID is the workspace ID, and the CRM keeps the member rows its history and foreign keys need, found by the host's user ID under the `host` issuer. Public packages never import `internal/auth`, `internal/workspaces`, transports, Temporal, Google or LLM clients. Calls act as a `records.Actor`; `auth.Actor` embeds it with the session state only the standalone app has.
- The CRM runs on a pool it does not own. With a schema, every statement runs in a transaction that sets `search_path` locally; never change session settings on a pool connection or close the pool. Only `crm.Migrate` changes the schema; `crm.Open` refuses one with pending migrations.
- `internal/server` is the HTTP process shell: routing, CORS and health. Feature behavior does not live there.
- `records` owns the CRM data model: objects, typed attributes, records and their values. Values are append-only: a change closes the current row (`active_until`) and inserts its successor, so never update or delete a value in place. Every value records its source (`user` > `agent` > `sync`); a write replaces or removes only values from its own or a lower-ranked source and reports the rest as skipped.
- Unique attributes (emails, domains, phone numbers) identify records within a workspace through `record_values.unique_key` and its partial unique index; an upsert matches on them instead of creating duplicates.
- Add an attribute type by extending the `attributes.type` check in a new migration and `records.normalize`; add value columns only with the type that needs them.
- `interactions` owns conversations and triage. Sync links are derived: whatever changes who is kept calls `Relink` on the affected interactions; never write sync links another way. Provider content (parts with a `provider_id`) exists only while its interaction has a link.
- `internal/google` is provider-only: no storage, no workflow knowledge, raw HTTP. Test it and its callers against `httptest` fakes of Google's wire format.
- `internal/worker` owns Temporal. Workflows only orchestrate; activities are idempotent, bounded per call and heartbeat inside loops. Sync position lives in `sync_cursors`, never in workflow state. A deleted or revoked connection surfaces as a non-retryable `Gone` or `Revoked` application error, which ends its sync.
- Every operation is one transport-neutral `op` registered in `httpapi/mcpapi`, published as an MCP tool and at `POST /api/tools/{tool}`. Only `errs.Invalid` errors reach clients; everything else is logged and reported as an internal error. Writes take their source from the actor: a browser session writes as `user`, a bearer credential as `agent`.
- Transports (the MCP endpoint, the tools API, webhooks) translate protocol shapes only.
- Services take the actor explicitly; services never read HTTP headers.
- Keep multi-record writes atomic in storage methods. `WriteRecord` locks the record and runs the service's mutation inside the transaction.

## Authentication

- `internal/auth` owns identity. People sign in with OIDC and hold a server-side session cookie; agents and apps get OAuth 2.1 tokens from our own authorization server; personal API keys are a secondary path for scripts. All three resolve to the same `auth.Actor`.
- Tokens, keys, codes and session ids are opaque random values; store only their SHA-256. Never log them.
- `PUBLIC_URL` is the single source for the OIDC redirect URI, the OAuth issuer, metadata URLs and the cookie domain. Do not add parallel settings.
- Every 401 from `/mcp` carries `WWW-Authenticate: Bearer resource_metadata=...`; keep it on the go-sdk bearer middleware.
- Settings endpoints that mint or revoke credentials require a browser session, never a bearer token.
- `internal/workspaces` owns membership: a person (OIDC identity) has one user row per workspace; new people get their own workspace with the standard objects; invites are the only way into another. A session or token acts as exactly one user row, so as exactly one workspace. Every member sees every record; the only role is `admin`, who invites people.
- Tenant isolation is a hard requirement. Every storage query touching workspace data filters by `workspace_id` or reaches it through an already-scoped record. Extend `TestTenantIsolation` (MCP) and `TestReferencesAndSearch` (records) whenever you add a query or tool that takes a reference.

## Postgres and sqlc

- Migrations live in `internal/storage/postgres/migrations` (goose, embedded; the standalone app runs them at startup, hosts through `crm.Migrate`). Never edit a migration that has shipped; add a new one. Name only the CRM's own objects, unqualified: an embedded CRM shares the database with its host's `public` schema, where an `IF EXISTS` or catalog lookup could reach the host's objects.
- Query SQL lives in `internal/storage/postgres/queries/<feature>`; sqlc output goes to `internal/storage/postgres/generated/<feature>` and is checked in. Handwritten `storage/postgres/*.go` files may scope the pool, run migrations, manage transactions and map rows, but must not contain query SQL.
- `storage` records and inputs mirror the sqlc models and params field for field, so the adapter converts with a type conversion. A schema change fails to compile until the record follows; keep it that way instead of writing field-by-field mappers.
- Regenerate with `sqlc generate` at the repository root. sqlc cannot parse multi-array `unnest`; pair arrays with `generate_subscripts`.
- Open pages refetch when Postgres notifies channel `changes` with a workspace ID (`internal/changes`, `GET /api/changes`). Every table holding workspace data gets the `notify_change` triggers of migration 0059; add them to new ones. Its columns need equality operators (no `json`), since the triggers compare old and new rows.
- A write a sync pass repeats must leave rows as they were when nothing changed: a per-pass timestamp in a watched table makes every idle pass refetch every open page.

## Testing

- Test at the lowest boundary that protects behavior. Service tests run against a throwaway Postgres database (`postgrestest.New`); workflow tests use Temporal's `testsuite` with mocked activities; activity tests run the real services against a fake Google; MCP, auth and webhook tests drive the real HTTP handlers. Start Postgres with `docker compose up -d postgres`.
- `examples/embed` is a separate module that drives the public API as a host does; extend it when the public API changes.
- Verification before every push: `bun run check` in `frontend` first (it builds `mcp-app.html`, which the server embeds), then `go build ./... && go vet ./... && go test ./...` at the root and `go vet ./... && go test ./...` in `examples/embed`.
