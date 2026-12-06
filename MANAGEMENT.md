# OpenSharing Management: admin-api and the end-user wizard

This document covers the two pieces that sit alongside the main OpenSharing server for publishing and consuming shares, kept separate from [README.md](README.md) because these are optional components for dynamic share management

- **admin-api** (`cmd/opensharing-admin-api`): a sidecar service for admins/tenants to live-verify a bucket/prefix is actually readable, then publish it into `config/shares.yaml`
- **`/wizard`**: a static page served by the main opensharing-server for end users to turn a
  bearer token into a downloadable `profile.share`

Neither of these is required to run OpenSharing - see [README.md](README.md) for the core server. Both exist to reduce manual YAML editing and manual `profile.share` construction. For maximum security, remote management isn't exposed by default and you may keep it that way.

## Why a separate publishing step exists

`profile.share` only carries `{shareCredentialsVersion, endpoint, bearerToken}` - it never encodes which share/table/bucket a user wants. Access is decided entirely server-side, by matching the bearer token's OIDC claims (`sub`/`email`/groups) against each share's `recipients` block in `config/shares.yaml`. That means:

- A user can't self-service their way into seeing a bucket that isn't already shared - publishing a share is inherently an admin-side action.
- Conversely, once a share exists, any recipient's `profile.share` is just their identity - the end-user side (`/wizard`) needs no bucket/table knowledge at all.

admin-api exists to make the admin-side step safer (if done from a secure network) and less manual than hand-editing YAML: it never writes a share unless a live list of the target bucket/prefix succeeds with the supplied credentials/role. This listing alone does not prove that objects can be read or that access is isolated.

## admin-api

### What it does and doesn't do

- Accepts a tenant's own S3 access/secret keys, StorageGRID AssumeRole calling credentials, or a VGW OIDC bearer token - **per request only**, never stored
- Supports the same three credential-vending modes the main server supports: `presigned`, `assume_role` (StorageGRID), `assume_role_web_identity` (VGW 1.8.0+). No new sharing mode is invented
- `POST /verify` performs a real `ListObjectsV2` (and, for the `assume_role*` modes, a real `AssumeRole`/`AssumeRoleWithWebIdentity` first) against the bucket/prefix you specify. It does not read an object or check isolation.
- `POST /diagnose` performs additional read-only checks for a registered Iceberg table and reports each result separately; it never publishes or changes a share.
- `POST /shares` re-runs that same verification, and **only on success** loads, updates, and atomically rewrites `config/shares.yaml` (`internal/registry.SaveFile` - temp file + rename, so a crash mid-write can't corrupt the file). The main server picks up the change automatically via its existing hot-reload (`registry.Store.ReloadIfChanged`) - no restart needed
- Its own auth is a single shared bearer token (`ADMIN_API_TOKEN`), not OIDC. This is deliberate: admin-api is meant to run on a trusted admin network, never publicly exposed, since callers pass real tenant credentials/JWTs on every request
- It adds no authorization logic of its own beyond that token gate - the live verify call *is* the authorization boundary. Whether a bucket is actually readable is decided by StorageGRID/VGW's own ACLs/role policy, exactly as if you ran the AWS CLI directly.

### Running it

Docker Compose (recommended for evaluation, mirrors README.md's compose stack):

```sh
export ADMIN_API_TOKEN='some-long-random-string'
docker compose up -d admin-api
```

It mounts `./config:/app/config:rw` (read-write, unlike the main `api` service's read-only mount of the same directory) and is **not published to the host** by default - reach it from inside the compose network, or add a `ports:` mapping yourself if you understand the exposure.

CLI, against your own S3/StorageGRID/VGW directly (no Docker, no OAuth needed at all - see "Do I need OAuth to use admin-api?" below):

```sh
ADMIN_API_TOKEN=devtoken REGISTRY_PATH=config/shares.yaml HTTP_ADDR=127.0.0.1:8001 \
  go run ./cmd/opensharing-admin-api
```

Environment variables: `HTTP_ADDR` (default `:8001`), `REGISTRY_PATH` (default `config/shares.yaml`), `ADMIN_API_TOKEN` (required, no default - the process refuses to start without it).

### Do I need OAuth to use admin-api?

No. `AUTH_REQUIRED`/OIDC/dex is a main-opensharing-server concept (gates `/shares` etc. for end users). admin-api has its own, completely separate `ADMIN_API_TOKEN` gate and never touches OIDC. You can verify/publish a `presigned`-mode StorageGRID or VGW share entirely from the CLI,
with the main server not even running, using nothing but real S3 keys.

### `POST /verify`

Request body fields depend on `mode`:

| Field | presigned | assume_role | assume_role_web_identity |
|---|---|---|---|
| `bucket`, `prefix` | required | required | required |
| `endpoint` (S3 API) | required | required | required |
| `region`, `caBundle`, `tlsVerify` | optional | optional | optional |
| `accessKey`, `secretKey` | required | - | - |
| `stsEndpoint`, `roleArn` | - | required | required |
| `callingAccessKey`, `callingSecretKey` | - | required | - |
| `webIdentityToken` | - | - | required |
| `storageGRIDForm` | - | `true` (StorageGRID accepts `urn:sgws:s3:::` ARNs) | `false` (VGW rejects that partition) |

Example, presigned mode against real StorageGRID:

```sh
curl -s -X POST http://127.0.0.1:8001/verify \
  -H "Authorization: Bearer $ADMIN_API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "mode": "presigned",
    "bucket": "example",
    "prefix": "warehouse",
    "endpoint": "https://192.168.1.211:10443",
    "accessKey": "bla",
    "secretKey": "bla-bla",
    "caBundle": "'"$PWD"'/certs/storagegrid-ca.crt",
    "tlsVerify": true
  }' | jq
```

You may choose to skip certificate verification or even HTTPS in a lab environment, but doing it with real credentials could expose both the credentials and data.

Success:

```json
{ "ok": true, "message": "bucket/prefix is readable", "sampleKeys": ["warehouse/metadata/..."] }
```

Failure (e.g. wrong keys, bucket ACL doesn't grant access, wrong bucket/prefix):

```json
{ "ok": false, "message": "list objects failed: ..." }
```

For the AssumeRole modes, a nonempty prefix without a trailing slash is listed as
a directory prefix (for example, `warehouse` becomes `warehouse/`) to match the
session policy. Presigned-mode listing retains the prefix exactly as supplied.
A successful empty listing does not prove that the prefix contains any objects.

Example, `assume_role` mode against StorageGRID (see README.md's *Dynamic* section for the underlying StorageGRID AssumeRole setup this depends on):

```sh
curl -s -X POST http://127.0.0.1:8001/verify \
  -H "Authorization: Bearer $ADMIN_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "mode": "assume_role",
    "bucket": "example", "prefix": "warehouse",
    "endpoint": "http://192.168.1.211:10080",
    "stsEndpoint": "http://192.168.1.211:10080",
    "roleArn": "urn:sgws:identity::55295525968323305569:group/AssumedRole",
    "callingAccessKey": "blah", "callingSecretKey": "blah blah",
    "storageGRIDForm": true
  }' | jq
```

Example, `assume_role_web_identity` mode against VGW (needs a real dex/OIDC bearer token - see README.md's VGW STS section for the standalone IAM bootstrap this depends on):

```sh
curl -s -X POST http://127.0.0.1:8001/verify \
  -H "Authorization: Bearer $ADMIN_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "mode": "assume_role_web_identity",
    "bucket": "iceberg-vgw-bucket", "prefix": "warehouse",
    "endpoint": "http://192.168.1.211:27070",
    "stsEndpoint": "http://192.168.1.211:7071",
    "roleArn": "arn:aws:iam::000000000000:role/opensharing-web-identity",
    "webIdentityToken": "'"$JWT"'",
    "storageGRIDForm": false
  }' | jq
```

### `POST /diagnose`

Run this protected endpoint for an **existing Iceberg table** in the admin API's
registry. It uses the same share lookup as the main server and derives the bucket
and prefix from the table's effective registry configuration; `verify.bucket` and
`verify.prefix` in the request are ignored. The supplied `verify` block must use
`assume_role` or `assume_role_web_identity` and includes the same endpoint,
credential and TLS fields as `/verify`.

```json
{
  "shareName": "analytics-share",
  "schemaName": "analytics-schema",
  "tableName": "iceberg_demo_table",
  "verify": {
    "mode": "assume_role",
    "endpoint": "https://s3.example.test:10443",
    "stsEndpoint": "https://s3.example.test:10443",
    "roleArn": "urn:sgws:identity::12345678901234567890:group/AssumedRole",
    "callingAccessKey": "<trusted-caller-access-key>",
    "callingSecretKey": "<trusted-caller-secret-key>",
    "storageGRIDForm": true,
    "caBundle": "/path/to/trusted-ca.pem"
  }
}
```

Each entry in the response's `checks` object has a `status` (`pass`, `fail`, or
`inconclusive`) and a `message`:

| Check | What it establishes |
|---|---|
| `share` | The named Iceberg table exists in the admin registry and its storage location matches its effective bucket/prefix. |
| `transport` | Both supplied endpoints use HTTPS with certificate verification enabled. This is a configuration check; successful network calls separately exercise TLS. |
| `assumeRole` | The supplied identity can assume the supplied role with the generated session policy. |
| `list` | The resulting credentials can list the table prefix. |
| `read` | A real object in the prefix can be opened and read. An empty listing is inconclusive; optionally supply `objectKey` under the prefix to select an existing object. Object contents and temporary credentials are not returned. |
| `scope` | Listing with an absent prefix, an empty prefix and a similarly named sibling prefix was denied. An empty table prefix means whole-bucket access, so this check is inconclusive. |
| `serverConfig` | Always inconclusive: the admin API cannot inspect the running OpenSharing server's configuration. |

The scope result describes only those probes; another policy may have caused the
denial, and a pass is **not proof of complete isolation**. This endpoint does not
inspect StorageGRID management policies, check all trusted identities, test writes,
check recipients, or prove that clients can reach the external S3 endpoint. The
supplied credentials, role and endpoints may differ from those actually configured
on the main server. Use the live release checks in [README_INT.md](README_INT.md)
for stronger testing against a disposable bucket and a broadly permitted control role.

The diagnostic refuses to send credentials if either endpoint uses HTTP or TLS
verification is disabled. `allowInsecure: true` explicitly permits a lab-only
probe, but `transport` still reports failure; credentials and data can be exposed.
STS and S3 redirects are not followed by this diagnostic.
There is no automatic publish gate based on this endpoint: `/shares` continues to
use `/verify`'s existing listing check. Keep admin-api on a trusted network; it
accepts credentials and endpoint URLs from authorized callers.

### `POST /shares`

Same `verify` object nested under `"verify"`, plus the share/schema/table (or volume) to publish. Exactly one of `table`/`volume` is required.

**`verify.bucket`/`verify.prefix` are ignored for this endpoint.** The server always derives
the bucket/prefix it actually verifies from `table.storageLocation`/`volume.storageLocation` -
whatever you put in `verify.bucket`/`verify.prefix` here is overwritten before the check runs.
This is deliberate: it guarantees the location that gets verified and the location that gets
written to `shares.yaml` can never diverge, even if you copy-paste a `verify` block from a
different bucket by mistake. You still need `verify.mode` plus its credential/endpoint fields
(`accessKey`/`secretKey`, or `stsEndpoint`/`roleArn`/etc.) - just not `bucket`/`prefix`.

### Table or Volume, and what to do with a plain Parquet file

Both `table` and `volume` work off the same `storageLocation` (an `s3://bucket/prefix/` or
`s3://bucket/prefix/object` URL) - the difference is how OpenSharing clients are expected to
read the data, not the file format:

- **Table**: use this if the data has (or should have) a schema and is meant to be read by a
  Delta/Iceberg-aware client (`GET .../metadata`, `POST .../query`, or the Iceberg REST catalog).
  `format` is one of `parquet` (static, non-Delta Parquet - what this repo calls "OpenSharing
  Tables"), `iceberg`, or (implicitly) Delta-style. A **single Parquet file** is still a Table if
  you want it queried/discovered as one - set `storageLocation` to its *parent prefix* and
  `singleObject` to the file's basename, e.g. for `s3://example/sgac/logs.parquet`:
  ```json
  { "name": "logs", "format": "parquet", "storageLocation": "s3://example/sgac/", "singleObject": "logs.parquet" }
  ```
  `storageLocation` must be the prefix, not the full object key - `POST /shares` derives
  `bucket`/`prefix` from it (see note above), and a full object key would leave `prefix` pointing
  at a "directory" that doesn't exist. If you omit `singleObject` and there's exactly one
  `.parquet` file directly under that prefix, it still works (`queryTable` lists the prefix and
  picks up any `*.parquet` file that isn't under `_delta_log/`) - `singleObject` just makes the
  intent explicit and avoids ever picking up an unrelated file added later.
- **Volume**: use this for arbitrary files meant to be listed/downloaded as-is (`GET .../files`,
  `POST .../files/download`) - no schema, no query endpoint, just `include`/`exclude` glob
  filtering. A single shared file works the same way: point `storageLocation` at the exact
  object (`s3://default-bucket/volumes/shared-file.md` in README.md's example), not a prefix.

If you just want your Parquet file downloadable as a file (no schema, no `query`/`metadata`
endpoints), publish it as a `volume` with `storageLocation` set to the exact object key instead.

```sh
curl -s -X POST http://127.0.0.1:8001/shares \
  -H "Authorization: Bearer $ADMIN_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "verify": {
      "mode": "presigned",
      "endpoint": "https://192.168.1.211:10443",
      "accessKey": "bla", "secretKey": "bla-bla",
      "caBundle": "'"$PWD"'/certs/storagegrid-ca.crt"
    },
    "tenant": "default",
    "shareName": "analytics-share",
    "schemaName": "analytics-schema",
    "recipients": { "oidcEmails": ["alice@example.com"] },
    "table": {
      "name": "iceberg_demo_table",
      "format": "iceberg",
      "storageLocation": "s3://example/warehouse/"
    }
  }' | jq
```

- On a failed verify: `409 Conflict`, body `{"verify": {"ok": false, "message": "..."}}` - `shares.yaml` is left untouched.
- On success: `200 OK`, body `{"verify": {"ok": true, ...}}`, and `shares.yaml` now has the share/schema/table (creating the tenant/share/schema if they didn't already exist, replacing an existing table/volume of the same name if it did). `recipients` always **replaces** the share's recipients wholesale - it's not a merge.


`GET /shares` returns the full current registry (for the tool/UI to confirm state after a write) - same bearer-token gate as the other routes.

## `/wizard` (end-user side)

Served by the **main** opensharing-server (not admin-api), unauthenticated, at `http://<opensharing-host>:8000/wizard`. It's a static page (`internal/api/wizard/`), embedded into the server binary, with no build step

Flow: 
- paste a bearer token (see README.md's *JWT* section for how to get one from dex, or use your own OIDC token) 
- optionally click "Preview my access" (calls `GET /shares` client-side to show which shares that token can see)
- click "Download profile.share". The browser assembles `{shareCredentialsVersion: 1, endpoint, bearerToken}` and saves it as a file

You may use this `profile.share` in an OpenSharing-enabled platform such as Databricks.

Notes:

- The token is held only in the page's in-memory JS state - never written to `localStorage`/`sessionStorage` - so nothing survives once the tab is closed
- The `endpoint` field is pre-filled from the server's `PUBLIC_ENDPOINT` env var if set (`GET /wizard/config.json`); otherwise the user fills it in manually. If you're accessing on-premises storage from the public cloud, change the IP to be the other-other external IP (VPN gateway or public firewall/DNS, for example)
- The wizard cannot grant access to anything - it only packages whatever the pasted token is already authorized to see (per `config/shares.yaml`'s `recipients`, published via admin-api or by hand). See "Why a separate publishing step exists" above
- The token expires as per OpenSharing server settings. Your OpenSharing clients could provide a token refresh button to the OAuth2 source
