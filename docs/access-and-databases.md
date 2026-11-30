# Access and Databases

**Status:** Proposed · **Date:** 2026-11-30 · **Touches:** silo-engine, sharpnr-engine (`silo_engine`, `orchestrator`, `sentinel`)

This document proposes two things:

- how requests to Silo are authenticated and authorized
- how Silo provisions PostgreSQL databases for organizations

It covers Phase 3 (Access) and Phase 4 (PostgreSQL) of the [roadmap](../README.md#roadmap). It also covers the parts of Phase 2 (Storage) that depend on them: upload, download and quotas.

## Summary

- **Silo has no login of its own.** sharpnr-engine authenticates the employee and decides, through Sentinel, what they may do. Silo trusts sharpnr-engine and enforces what it owns: tenancy, quotas, sizes and expiry.
- **File bytes do not pass through sharpnr-engine.** sharpnr-engine gets a short-lived upload ticket or signed download URL from Silo, and the client uses it to talk to Silo directly.
- **Silo never receives `JWT_SECRET`.**
- **Silo runs two listeners.** A public one handles tickets, signed URLs and public files. An internal one, on the LAN only, serves sharpnr-engine.
- **User-uploaded files are served from their own domain**, not from `cdn.sharpnr.com`.
- **Customer databases live on separate PostgreSQL 16+ clusters.** Silo creates them through a job that can resume after a crash, using a role that is not a superuser. Customers log in with PostgreSQL's own SCRAM passwords over TLS.

## Context

What exists today:

| Where | What |
| --- | --- |
| sharpnr-engine `authentication/`, `middlewares/` | Employee login. A web session is an HS256 JWT in an HttpOnly cookie scoped to `.sharpnr.com`. A separate CSRF cookie, which JavaScript can read, is checked against the `X-CSRF-Token` header. Mobile uses Bearer access tokens with refresh rotation. Both are signed with `JWT_SECRET`. |
| sharpnr-engine `sentinel*` | Cedar-based authorization through `guard.Authorize(ctx, orgID, emplID, action, resourceType, id)`. |
| sharpnr-engine `silo_engine/` | The org's Silo account, stored in `silo_engine.org_silo_accounts`. Each org has one account, and `is_active` switches it off. `GET /silo/status` reports whether it is on. Starting the service goes through `POST /orchestrator/silo/start`. |
| sharpnr-engine `orchestrator/service/silo.go` | No Sentinel checks yet. Silo has no registered Sentinel resource, so any signed-in employee can start the service for their org. |
| sharp-account | The OAuth 2.0 / OIDC provider behind "Sign in with Sharpnr". It signs access tokens with RS256 and publishes its keys at `/.well-known/jwks.json`. Its users are separate from Sharpnr employees. |
| silo-engine | Config, the Axum server and health endpoints. No storage, metadata database or auth yet. |

## Goals

- One identity for employees across Sharpnr, Silo included.
- Authorization decisions in one place: Sentinel.
- Large uploads and downloads that do not pass through sharpnr-engine.
- An attacker who takes over Silo cannot sign in as a Sharpnr employee.
- Organizations get real PostgreSQL databases they can reach with standard clients. Each is isolated from other organizations and from Sharpnr's own data.

## Non-goals

- A separate Silo login, user directory or permission model.
- Organizations calling the Silo HTTP API with their own API keys. This may come later; see [Open questions](#open-questions).
- Arbitrary SQL in the database explorer. The README already rules it out for V1.
- A dedicated database server per organization. Shared clusters come first.

---

# Part 1: Access to files and the console

## Decision

sharpnr-engine authenticates and authorizes. Silo enforces limits and serves bytes.

```text
Browser / mobile app
   │
   │ 1. "upload avatar.png, 2 MB"         session cookie + CSRF header, or Bearer token
   ▼
sharpnr-engine
   │   authenticates the employee
   │   authorizes with Sentinel
   │   checks that the org's Silo account is active
   │
   │ 2. POST /internal/v1/tenants/{tenant_id}/uploads          service key, LAN only
   ▼
Silo: internal listener
   │   checks that the tenant is active and the quota has room
   │   reserves the bytes, records a pending object
   │
   │ 3. upload URL + ticket, returned to the client through sharpnr-engine
   ▼
Browser / mobile app
   │
   │ 4. PUT bytes                                 Authorization: Bearer <ticket>
   ▼
Silo: public listener ──► storage backend
```

Who answers what:

| Question | Answered by |
| --- | --- |
| Who is this person? | sharpnr-engine, from the session or access token |
| May they do this? | Sentinel, in sharpnr-engine |
| Is the org's Silo account on? | sharpnr-engine (`org_silo_accounts`). Silo keeps a copy as the tenant status. |
| Does the quota have room? | Silo |
| Is the file within the declared size and an allowed type? | Silo |
| Has the ticket expired or already been used? | Silo |
| Does this object belong to this tenant? | Silo, on every query |

## Why Silo does not verify Sharpnr sessions

The session cookie is scoped to `.sharpnr.com`, so browsers already send it to `silo.sharpnr.com`. Checking it inside Silo would save a hop, but it would mean giving Silo `JWT_SECRET`.

The tokens are HS256, so the key that verifies them also signs them. Any process holding that key can create a session for any employee of any organization. Silo parses untrusted uploads and talks to customer databases, so it should hold as few secrets as possible, and certainly not this one.

If employee sign-in later moves to sharp-account, Silo could verify user tokens with public keys alone. See [Future direction](#future-direction-sharp-account).

## Callers

| Caller | Reaches | Authenticates with |
| --- | --- | --- |
| sharpnr-engine | internal listener | service key |
| Browser or mobile app, uploading | public listener | single-use upload ticket |
| Browser or mobile app, private download | public listener | signed URL |
| Anyone, public file | public listener | nothing |
| Database clients (`psql`, app servers) | PgBouncer, then the tenant cluster | PostgreSQL SCRAM over TLS ([Part 2](#part-2-postgresql-databases)) |

## Two listeners

| Listener | Binds to | Reached through | Serves |
| --- | --- | --- | --- |
| public | `0.0.0.0:SILO_ENGINE_PORT` (9254 dev, 9255 prod, as today) | Nginx, on the content domain | ticket uploads, signed downloads, public files, health |
| internal | `SILO_ENGINE_INTERNAL_HOST:SILO_ENGINE_INTERNAL_PORT` | the LAN only | `/internal/v1/*`, Swagger UI, ReDoc |

- **The internal host has no default.** If `SILO_ENGINE_INTERNAL_HOST` is not set to the LAN address, Silo refuses to start. It never falls back to listening on every interface.
- **Nginx never proxies `/internal`.**
- **Each listener has its own router**, assembled in `api/router.rs` from per-module `router()` functions as today. A route registered on one listener cannot be reached from the other. That separation comes from how the routers are built, not from a middleware check someone could forget.
- **Swagger UI and ReDoc move to the internal listener**, because they document the internal API.

## Service authentication

sharpnr-engine sends `Authorization: Bearer <service key>` on every internal request.

- The key is 32 random bytes, base64url-encoded.
- Silo's config stores SHA-256 hashes of the keys, never the keys themselves, in `SILO_SERVICE_KEY_HASHES`. It takes a comma-separated list, so an old and a new key can both work while you rotate.
- Silo hashes the key it receives and compares hashes in constant time.
- Every internal request also names who is acting, in `Silo-Actor-Type` (`employee` or `system`) and `Silo-Actor-Id`. Silo writes both to its audit log but cannot verify them.
- Because Silo takes those headers on trust, **anyone holding the service key has full access to every tenant.** That is why the key only travels on the LAN, to a listener Nginx does not expose.

Later, without changing the API, this can move to one of:

- Ed25519-signed JWTs that live about a minute, with tenant and actor as signed claims.
- mTLS between the two hosts.

## Tenants

Silo keeps its own record of each tenant, so it never has to call sharpnr-engine while handling a request.

- **The tenant id is `org_silo_accounts.id`, not the organization id.** Migration 000058 keeps the account table so that accounts not owned by an organization stay possible later. Silo should keep that option open too. Tenants still store `organization_id`.
- **sharpnr-engine pushes lifecycle changes** with `PUT /internal/v1/tenants/{tenant_id}` and a body of `{organization_id, status}`. It sends this after the start, resume or switch-off transaction commits.
- **A missed push is repaired on first use.** The call is idempotent. If Silo answers `tenant_not_found`, sharpnr-engine pushes the tenant and retries once.
- **A suspended tenant gets no new tickets or signed URLs**, and any it already holds stop working. Its data is kept, just as the `is_active` switch keeps data on the sharpnr-engine side.

## Uploads

1. The client asks sharpnr-engine to upload a file, giving its name, folder, size and content type.
2. sharpnr-engine checks `canUploadSiloFile` and calls `POST /internal/v1/tenants/{tenant_id}/uploads`.
3. Silo does the following in one transaction:
   - Checks that the tenant is active.
   - Reserves the declared size against the organization quota. If the file belongs to an employee, it also reserves against that employee's quota:
     ```sql
     UPDATE quotas
        SET reserved_bytes = reserved_bytes + $1
      WHERE tenant_id = $2 AND subject_type = $3 AND subject_id = $4
        AND used_bytes + reserved_bytes + $1 <= limit_bytes
     ```
     If no row is updated, the quota is full and the transaction rolls back.
   - Inserts the object with state `pending`.
   - Inserts the ticket. It stores the SHA-256 hash of 32 random bytes, along with the tenant, object, actor, `max_bytes` (the declared size), the allowed content type and `expires_at` (15 minutes ahead).
4. Silo returns `{ upload_url, ticket, expires_at }`, and sharpnr-engine passes them to the client.
5. The client sends `PUT upload_url` with `Authorization: Bearer <ticket>`. The ticket goes in a header rather than the URL so it never appears in Nginx access logs.
6. Silo finds the ticket by its hash and marks it used. Then it streams the body to the storage backend, computing the checksum along the way. If the body reaches `max_bytes + 1`, Silo stops reading and fails the upload.
7. If the upload succeeds, the object becomes `stored` with its real size and checksum. The reservation moves into `used_bytes`, and any unused part is released. If it fails, the reservation is released and any partial data is deleted.

A worker sweeps expired, unused tickets. It releases their reservations and deletes their pending objects.

Quota is reserved when the ticket is issued, not counted after the upload finishes. That way two uploads running at once cannot both squeeze into the last gigabyte.

**CORS.** The upload route needs CORS, because the browser app (for example `silo.sharpnr.com`) and the upload host are different origins. Allow the Sharpnr app origins, the `PUT` method, and the `Authorization` and `Content-Type` headers. Do not allow credentials. The mobile app needs none of this.

## Downloads

### Private objects

1. sharpnr-engine checks `canReadSiloFile` and calls `POST /internal/v1/tenants/{tenant_id}/objects/{object_id}/download-url`.
2. Silo returns a URL signed with a key only Silo holds:

   ```text
   https://<content-domain>/o/{object_id}?exp={unix_seconds}&sig={signature}

   signature = base64url(HMAC-SHA256(key, "GET\n" + object_id + "\n" + exp))
   ```
3. When the URL is requested, Silo:
   - checks the expiry
   - recomputes the HMAC and compares it in constant time
   - checks that the tenant is active
   - streams the object

Details:

- **Lifetime:** 10 minutes by default. A request can ask for longer, up to a configured cap.
- **Uncompressed objects:** Silo can reply with `X-Accel-Redirect` and let Nginx send the file from disk.
- **Key rotation:** works like the service key. Silo accepts both the current and the previous key while you rotate.

A signed URL works for anyone who holds it until it expires. Keep lifetimes short, and keep signed URLs out of places that get cached or forwarded. In an email, for example, link to the app, which then issues a fresh URL.

### Public objects

Objects with `visibility = public` are served with no credential. They live on the content domain at the stable path from the README, `/{org_id}/{employee_id}/{folder}/{filename}`.

Only public objects can be fetched by path. A private object can only be reached through a signed URL, so guessing its path gets you nothing.

## The user-content domain

The README plans to serve files from `cdn.sharpnr.com`. That is a subdomain of `sharpnr.com`, and an uploaded `.html` or `.svg` file runs its scripts there. From there a script can:

- **Read the CSRF cookie.** It is scoped to `.sharpnr.com` and deliberately readable by JavaScript, because the CSRF check needs scripts to read it.
- **Set cookies for every `*.sharpnr.com` app.** For example, it could sign a visitor into an account the attacker controls.

User files are therefore served from a separate domain that has nothing to do with `sharpnr.com`. GitHub uses `githubusercontent.com` and Google uses `googleusercontent.com` for the same reason. This document writes it as `<content-domain>`.

Every response from that domain carries these headers:

- `X-Content-Type-Options: nosniff`
- `Content-Security-Policy: sandbox; default-src 'none'`
- `Content-Disposition: attachment` for any type not on an inline allowlist (raster images, PDF, audio, video)
- `Content-Type` set to the type Silo recorded after checking the file, never copied from the upload request

The content domain has no cookies, and Silo never sets any.

The README promises stable file URLs, so choose this domain before the first file URL leaves Sharpnr. Changing it later breaks every link already shared.

## The Silo console

`silo.sharpnr.com` is already in sharpnr-engine's CORS list.

- **Everything except file bytes goes through sharpnr-engine.** Listing, folders, deleting, quotas and databases use sharpnr-engine's `/silo/*` routes, the same way `GET /silo/status` works today. sharpnr-engine authorizes each call and forwards it to Silo's internal API.
- **Uploads and downloads go directly to Silo's public listener**, using tickets and signed URLs as described above.

The console needs no new auth mechanism, and the browser never talks to Silo's internal listener.

Other Sharpnr apps take the same path. HR storing employee photos or Accounting storing invoices asks Silo for a ticket or URL on the employee's behalf.

## Sentinel actions (sharpnr-engine)

These follow the existing naming (`ResourceTypeDepartment = "Department"`, `ActionCanCreateDepartment = "canCreateDepartment"`). Proposed:

| Resource type | Actions |
| --- | --- |
| `SiloAccount` | `canStartSiloService`, `canManageSiloQuotas` |
| `SiloFile` | `canUploadSiloFile`, `canReadSiloFile`, `canDeleteSiloFile` |
| `SiloDatabase` | `canCreateSiloDatabase`, `canExploreSiloDatabase`, `canRotateSiloDatabaseCredentials`, `canDeleteSiloDatabase` |

`orchestrator/service/silo.go` is waiting for these before it can add its `guard.Authorize` calls. Until they are registered, any signed-in employee can start Silo for their org. Storage routes must not ship in that state.

## Internal API

This is a sketch. All routes sit under `/internal/v1` on the internal listener and require the service key.

| Method | Path | Purpose |
| --- | --- | --- |
| `PUT` | `/tenants/{tenant_id}` | Create or update a tenant (`organization_id`, `status`) |
| `PUT` | `/tenants/{tenant_id}/quotas/{subject_type}/{subject_id}` | Set an organization or employee limit |
| `POST` | `/tenants/{tenant_id}/uploads` | Reserve quota, create a pending object, issue a ticket |
| `POST` | `/tenants/{tenant_id}/objects/{object_id}/download-url` | Issue a signed URL |
| `GET` | `/tenants/{tenant_id}/objects` | List objects by prefix |
| `DELETE` | `/tenants/{tenant_id}/objects/{object_id}` | Delete an object and release its quota |
| `POST` | `/tenants/{tenant_id}/databases` | Start provisioning (Part 2) |
| `GET` | `/tenants/{tenant_id}/databases/{database_id}` | State, size, connection details |
| `POST` | `/tenants/{tenant_id}/databases/{database_id}/credentials/{login}/rotate` | Set a new password and return it once |
| `GET` | `/tenants/{tenant_id}/databases/{database_id}/explorer/...` | Explorer reads (Part 2) |

Every query behind these routes filters on `tenant_id`, including lookups by object or database id. An id that belongs to another tenant therefore comes back as not found. `SiloAccountSwitch` in sharpnr-engine follows the same rule.

Public listener:

| Method | Path | Purpose |
| --- | --- | --- |
| `PUT` | `/v1/uploads/{object_id}` | Upload body, with `Authorization: Bearer <ticket>` |
| `GET` | `/o/{object_id}?exp=…&sig=…` | Private download |
| `GET` | `/{org_id}/{employee_id}/{folder}/{filename}` | Public file |
| `GET` | `/v1/health`, `/v1/health/ready`, `/v1/version`, `/v1/status` | As today |

## Data model

These tables live in Silo's metadata database:

```text
tenants         id (= org_silo_accounts.id), organization_id, status, created_at, updated_at
quotas          tenant_id, subject_type (organization | employee), subject_id,
                limit_bytes, used_bytes, reserved_bytes
objects         id (UUID v7), tenant_id, owner_employee_id, folder, filename, visibility,
                content_type, size_bytes, checksum, storage_key, state, created_at
upload_tickets  token_hash, tenant_id, object_id, actor_type, actor_id, max_bytes,
                content_type, expires_at, consumed_at
audit_events    as described in the README
```

`storage_key` tells the storage backend where the bytes are. It is never built from names a user supplied, and it never appears in a URL.

---

# Part 2: PostgreSQL databases

## Topology

```text
sharpnr-engine DB     Sharpnr business data                          (exists)
Silo metadata DB      tenants, objects, quotas, databases, jobs,     (new, Silo's own)
                      audit
Tenant cluster(s)     customer databases only                        (new)
```

Customer databases never share a PostgreSQL instance with either of the other two. A heavy query, a full disk or a bad extension in a customer database must not affect Sharpnr's own data.

Tenant clusters run **PostgreSQL 16 or later**. The reason is how `CREATEROLE` works:

- **Before 16**, a role with `CREATEROLE` could make itself a member of almost any other role, including the built-in `pg_*` roles that read server files or run programs. A "non-superuser" provisioner was close to a superuser.
- **From 16**, it can only manage roles it has `ADMIN OPTION` on, which in practice means the roles it created.

## Cluster setup

A cluster administrator does this once per cluster:

- **`silo_provisioner`:** `LOGIN CREATEDB CREATEROLE`, plus `pg_read_all_stats` (to read database sizes) and `pg_signal_backend` (to end sessions when a database is deleted).
- **`silo_explorer`:** `LOGIN NOINHERIT`, with nothing else.

Silo never holds superuser credentials for a tenant cluster.

## Roles

Each database gets its own roles, named after the database.

The README sketches names per organization (`org_123_app`). This document proposes names per database instead. An organization can have several databases, and a password for one should not open the others.

Silo generates every name from UUIDs. A database is named `db_` followed by its UUID v7 without hyphens (35 characters). That leaves room for suffixes within PostgreSQL's 63-byte limit on identifiers.

| Role | Login | Member of | Purpose |
| --- | --- | --- | --- |
| `<db>_owner` | no | | owns the database and its objects (DDL) |
| `<db>_writer` | no | | reads and writes table data |
| `<db>_reader` | no | | reads table data |
| `<db>_migrator` | yes | `<db>_owner` | runs migrations |
| `<db>_app` | yes | `<db>_writer` | the application's day-to-day connection |
| `<db>_readonly` | yes | `<db>_reader` | reporting and BI tools |

Customers get the three login roles. They never get the group roles or `ADMIN OPTION` on anything, so they cannot hand out access themselves.

`<db>_migrator` also gets `ALTER ROLE <db>_migrator SET role = '<db>_owner'`, so every session it opens acts as the owner. Tables it creates are then owned by `<db>_owner`, and the default privileges below apply to them. Without this setting, the migrator login would own those tables and the app role could not see them.

## Provisioning

`POST /internal/v1/tenants/{tenant_id}/databases` does not create the database. It does two things:

1. Inserts a `databases` row with state `pending`, and a provisioning job.
2. Generates the three passwords and computes their SCRAM-SHA-256 hashes (`postgres_protocol::password::scram_sha_256`). Only the hashes are saved, in the job's payload. The plain passwords go back in the response, and that response is the only place they ever exist outside the client.

The passwords pass through sharpnr-engine on their way to the client. Neither service may log them.

A Silo worker runs the job. `CREATE DATABASE` cannot run inside a transaction, so the job is a series of steps. Each step checks whether its work is already done before doing it, so a job interrupted by a crash resumes where it stopped:

1. Create `<db>_owner`, `<db>_writer` and `<db>_reader` as `NOLOGIN`, unless `pg_roles` already has them. Then run `GRANT <db>_owner TO silo_provisioner WITH INHERIT FALSE, SET TRUE`. PostgreSQL 16 requires this before the provisioner can create a database owned by that role, and step 4 needs it as well.
2. Run `CREATE DATABASE <db> OWNER <db>_owner CONNECTION LIMIT <n>`, unless `pg_database` already has it.
3. Run `REVOKE ALL ON DATABASE <db> FROM PUBLIC`, then grant `CONNECT, TEMPORARY` to the three group roles.
4. Connect to the new database, run `SET ROLE <db>_owner`, and set default privileges:
   ```sql
   ALTER DEFAULT PRIVILEGES GRANT USAGE ON SCHEMAS TO <db>_writer, <db>_reader;
   ALTER DEFAULT PRIVILEGES GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO <db>_writer;
   ALTER DEFAULT PRIVILEGES GRANT USAGE, SELECT ON SEQUENCES TO <db>_writer;
   ALTER DEFAULT PRIVILEGES GRANT SELECT ON TABLES TO <db>_reader;
   ```
5. Create the login roles from their hashes, for example `CREATE ROLE <db>_app LOGIN PASSWORD 'SCRAM-SHA-256$4096:…' IN ROLE <db>_writer CONNECTION LIMIT <n>`, and likewise for the other two. Because Silo sends a hash, the plain password never reaches the database server, its logs or `pg_stat_statements`.
6. Set per-role limits: `ALTER ROLE … SET statement_timeout` and `idle_in_transaction_session_timeout`.
7. Give the explorer access: `GRANT <db>_reader TO silo_explorer WITH INHERIT FALSE, SET TRUE`.
8. Mark the database `ready` and delete the hashes from the job payload.

**Names and passwords cannot be bind parameters** in these statements. Silo generates every identifier itself, checks it against `^db_[0-9a-f]{32}(_[a-z]+)?$` before using it, and quotes it. Nothing a customer types reaches this SQL. The name a customer chooses is a display name, stored only in Silo's metadata.

**Customers can see each other's names.** On a shared cluster, any customer can list every database and role, because `pg_database` and `pg_roles` cover the whole cluster. That is another reason the real names are UUIDs: they reveal nothing.

**Several workers can run at once.** They claim jobs from a `jobs` table in the metadata database with `SELECT … FOR UPDATE SKIP LOCKED`, so no job is processed twice.

**Deletion is also a job:**

1. Revoke `CONNECT`.
2. Take a final dump.
3. Run `DROP DATABASE … WITH (FORCE)`, which ends any remaining sessions.
4. Drop the roles.

## Credentials and rotation

- **Passwords are shown once**, at creation or rotation. Silo stores none of them.
- **Rotation** (`…/credentials/{login}/rotate`) generates a new password, applies its hash with `ALTER ROLE`, and returns it. Sessions already open stay connected; new sessions need the new password.
- **Silo never uses customer logins.** It connects only as `silo_provisioner` and `silo_explorer`, so a customer rotating a password never breaks Silo.

## Connection endpoint

Customers connect to `silo-engine-db.sharpnr.com:5432` (the README's name), served by PgBouncer:

- **TLS with a publicly trusted certificate**, so clients can use `sslmode=verify-full`. The README's example uses `sslmode=require`, which encrypts but does not check who is on the other end. Connection strings that Silo hands out should say `verify-full`.
- **`auth_type = scram-sha-256` with `auth_query`.** PgBouncer looks up password hashes in the cluster, so new roles work without editing a user list.
- **Session pooling by default.** Customers expect a normal PostgreSQL connection, and transaction pooling breaks per-session state such as `SET`, advisory locks and `LISTEN`.
- **`pg_hba.conf` on the tenant cluster** accepts only `scram-sha-256`, and only from the PgBouncer hosts and the Silo workers.

With one cluster, a single wildcard entry in PgBouncer's `[databases]` section routes every database. With several clusters, PgBouncer needs one entry per database; see [Open questions](#open-questions).

## Disk quota

PostgreSQL has no size limit per database, so Silo enforces one:

1. A worker reads `pg_database_size()` for each database on a schedule and stores the result.
2. When a database goes over its limit, Silo runs `ALTER DATABASE <db> SET default_transaction_read_only = on`. This is a soft brake: it only affects new sessions, and a session can turn it off.
3. What happens if the database stays over the limit is a product decision: a hard stop, a grace period or an automatic upgrade. See [Open questions](#open-questions).

## Database explorer

- **Connections:** Silo keeps a small pool per database. It opens the pool on first use as `silo_explorer` and closes it when idle.
- **Role per request:** every explorer request runs in a transaction that starts with `SET LOCAL ROLE <db>_reader`. `SET LOCAL` ends with the transaction, so a reused connection never carries one request's role into the next. `silo_explorer` is `NOINHERIT`, so without that line it can read nothing. PostgreSQL, not Silo's code, enforces what each request can see.
- **Queries:** schemas, tables, columns, indexes and constraints come from `information_schema` and `pg_catalog`. Row reads use generated SQL with quoted identifiers and bound values, a row limit and `statement_timeout`.
- **Authorization:** `canExploreSiloDatabase` is checked in sharpnr-engine, as for files.

Editing rows from the explorer is out of scope for V1. If it is added, it would use `<db>_writer` in the same way.

## Backups

- **Whole-cluster recovery:** pgBackRest or WAL-G on each tenant cluster archives the write-ahead log continuously and allows point-in-time recovery for the whole cluster.
- **Single-database restore:** point-in-time recovery restores a whole cluster, not one database. To restore or export one organization's database, Silo also takes a scheduled `pg_dump -Fc` of each database and stores it as an object in Silo storage.

## Data model additions

```text
clusters         id, name, host, port, pg_version, state
databases        id (UUID v7), tenant_id, cluster_id, pg_name, display_name, state,
                 size_bytes, size_checked_at, quota_bytes, created_at
database_logins  id, database_id, pg_role, kind (migrator | app | readonly),
                 password_rotated_at
jobs             id, kind, subject_id, state, step, attempts, payload, last_error,
                 run_after, created_at, updated_at
```

---

## Configuration

Only `src/config/` reads the environment. Under that rule, Silo gains these settings:

```env
# Internal listener, LAN only. The host has no default and must be set.
# Port: the public port + 10 (9264 development, 9265 production).
SILO_ENGINE_INTERNAL_HOST=
SILO_ENGINE_INTERNAL_PORT=9264

# SHA-256 hashes of the accepted service keys, comma-separated (current,previous).
SILO_SERVICE_KEY_HASHES=

# HMAC key for signed download URLs, and the previous one during rotation.
SILO_URL_SIGNING_KEY=
SILO_URL_SIGNING_KEY_PREVIOUS=

# Origin of the user-content domain, and the app origins allowed to upload from a browser.
SILO_CONTENT_ORIGIN=
SILO_UPLOAD_ALLOWED_ORIGINS=

# Silo's metadata database.
DATABASE_URL=
DATABASE_MAX_CONNECTIONS=20

# The first tenant cluster. The explorer swaps in each database's name.
# More clusters come with the `clusters` table.
TENANT_PG_PROVISIONER_URL=
TENANT_PG_EXPLORER_URL=
```

The README plans `AUTH_SERVICE_URL` and `AUTH_SERVICE_TOKEN`. This design does not need them. Silo never calls an auth service; sharpnr-engine authenticates to Silo instead.

sharpnr-engine gains:

```env
SILO_ENGINE_INTERNAL_URL=
SILO_SERVICE_KEY=
```

## Work in sharpnr-engine

1. Register the [Sentinel actions](#sentinel-actions-sharpnr-engine) and add the `guard.Authorize` calls in `orchestrator/service/silo.go`.
2. Add a Silo internal client: one package, used by `silo_engine` and by any module that stores files, such as HR for employee photos.
   - It sends the service key and the actor headers.
   - It never logs request or response bodies, because database passwords pass through it.
3. Push tenant lifecycle to Silo after `StartSiloServiceForOrg` commits, and when an account is switched off.
4. Add `/silo/*` routes for files, quotas and databases. Each one authorizes and then forwards to Silo.

No CORS change is needed, because `silo.sharpnr.com` is already allowed.

## Rollout

Each step works on its own:

1. Two listeners, the service-key middleware and the tenant push.
2. Sentinel registration in sharpnr-engine.
3. The content domain and its response headers, ticket uploads, quotas and reservations, signed downloads and public files. The content domain must be in place before the first file URL is shared outside Sharpnr.
4. The tenant cluster, PgBouncer, the provisioning job, and credentials with rotation.
5. The disk-quota worker and backups.
6. The explorer.

## Open questions

1. What is the user-content domain called?
2. Does database size count against the same organization quota as files, or against a separate one?
3. What happens when a database stays over quota: a hard stop (`CONNECTION LIMIT 0` on the write logins), a grace period, or an automatic upgrade? With a hard stop, the organization cannot connect to delete data and free space.
4. When do large files need resumable or multipart uploads? Until then, what is the size limit for a single request?
5. Should a suspended tenant's public files, such as an organization's logo, keep being served?
6. With several tenant clusters, does Silo regenerate PgBouncer's config for each new database, or move to a pooler that routes on its own?
7. Should organizations be able to call Silo from their own systems, for example a backup job pushing files? That needs API keys that Silo issues per tenant, which is a separate design.
8. How long is the final dump of a deleted database kept?
9. Where do off-machine copies of backups go? RAID protects against a failed disk, not against losing the machine, so it is not a backup.

## Future direction: sharp-account

If employee sign-in moves to sharp-account, Silo can become an ordinary OAuth resource server. It would verify RS256 access tokens against sharp-account's JWKS, with no shared secret, and could accept requests from the console directly.

Authorization would still need an answer. Either Sentinel's decisions travel in the token as scopes, or Silo asks sharpnr-engine. This changes how Silo authenticates callers, not who decides what they may do.
