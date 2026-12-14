`atticusd` and `atticusadm` read one TOML file, `server.toml`.
This page lists every setting it accepts.
The file that `atticusd` writes on its first run (see the [Tutorial](Tutorial)) is a commented starting point with the recommended values.

## Where the configuration comes from

`atticusd` and `atticusadm` take the first of these that is present:

1. The file given with `-f`/`--config`.
2. The whole file, base64-encoded, in `ATTICUS_SERVER_CONFIG_BASE64`.
3. `$XDG_CONFIG_HOME/atticus/server.toml` (by default `~/.config/atticus/server.toml`), or the deprecated `~/.config/attic/server.toml` if only that exists.

If none exists and `atticusd` runs in the default `monolithic` mode, it creates a configuration at the XDG path, with SQLite and local storage under `~/.local/share/atticus` and a fresh 32-byte HS256 secret.
An existing configuration is never rewritten, so one created by an older version keeps its RS256 key.
Other modes, and `atticusadm`, fail instead.

The configuration written on the first run is created with mode 0600, because it holds the token-signing key.
`atticusd` and `atticusadm` print a warning when they load a configuration file that holds a secret (a JWT signing secret, `secret_access_key`, or a database URL with a password, either in the userinfo as in `postgres://user:password@host/db` or as a query parameter as in `postgres://host/db?password=password`) and that other users can read.
They do not change the file. To fix it:

```console
$ chmod 600 ~/.config/atticus/server.toml
```

Configurations written by earlier versions were readable by every local user.
If other users could log into that machine, also consider rotating the signing key: replacing it invalidates every token issued so far.

To check a configuration without starting the server:

```console
$ atticusd -f server.toml --mode check-config
```

It exits with an error if the configuration is invalid, and prints the same warnings as a normal start.
It does not connect to the database or the storage.
The [NixOS module](Admin-Guide-NixOS) runs this check when it builds the system.

How keys are checked:

- Keys are kebab-case, except `type` and the S3 credential keys `access_key_id` and `secret_access_key`.
- An unknown top-level key is an error.
- An unknown key inside a table (`[database]`, `[storage]`, `[chunking]`, `[compression]`, `[garbage-collection]`, `[jwt]`) is ignored with a warning: `warning: ignoring unknown key … in …; unknown keys will be rejected in a future version`.

Required: the `[database]`, `[storage]` and `[chunking]` tables, and a JWT signing key in `[jwt.signing]` or the environment.
Everything else has a default.

## Listening and endpoints

```toml
listen = "[::]:8080"
allowed-hosts = ["cache.example.com"]
api-endpoint = "https://cache.example.com/"
#substituter-endpoint = "https://cdn.example.com/"
```

| Key | Default | Meaning |
|---|---|---|
| `listen` | `"[::]:8080"` | Socket address to listen on. `atticusd -l`/`--listen` overrides it. |
| `allowed-hosts` | `[]` | Accepted `Host` headers. Requests with any other `Host` are rejected. An empty list accepts every host. Case is ignored, but the port is part of the match, so include it if clients send one (`"localhost:8080"`). |
| `api-endpoint` | unset | The public URL of the API, which the server gives to clients. A trailing `/` is added if missing. |
| `substituter-endpoint` | `api-endpoint` | The public base URL of the binary caches, if it differs from the API, for example behind a CDN. A trailing `/` is added if missing. |

Set `allowed-hosts` and `api-endpoint` in production.
Without `api-endpoint`, the server builds the endpoints it advertises from the request's `Host` header, and uses `https` only when the request carries `X-Forwarded-Proto: https`; both headers come from the client.
See [Reverse proxy and TLS](Admin-Guide-Reverse-Proxy).

## Database

```toml
[database]
url = "postgresql://atticus@db.example.com/atticus"
#heartbeat = false
#max-connections = 10
#acquire-timeout = "30s"
```

| Key | Default | Meaning |
|---|---|---|
| `url` | (required) | Connection URL: `sqlite:///path/to/server.db?mode=rwc` or `postgresql://…`. If omitted, it is read from `ATTICUS_SERVER_DATABASE_URL`. |
| `heartbeat` | `false` | Send a heartbeat query every minute. |
| `max-connections` | 10 (PostgreSQL), 1 (SQLite) | The most database connections the server's pool opens. See [Connection pool](#connection-pool). |
| `acquire-timeout` | `"30s"` | How long a query waits for a free pooled connection before it fails. See [Connection pool](#connection-pool). |

The `[database]` table must be present even when the URL comes from the environment.
PostgreSQL is recommended for production.
For TLS to a remote PostgreSQL, see [Reverse proxy and TLS](Admin-Guide-Reverse-Proxy#remote-postgresql).

### Connection pool

`max-connections` is the most database connections the server's pool opens. Optional.

- PostgreSQL: defaults to 10.
- SQLite: always 1. A value above 1 is rejected when the configuration loads (including by `atticusd --mode check-config`), because the database migrations only work on a single connection. `max-connections = 1` is accepted.

Raise it if concurrent pushes fail with `Database error: Failed to acquire connection from pool: Connection pool timed out`. Each push issues several statements per chunk, so a handful of simultaneous pushes, typically from CI, can keep 10 connections busy.

Every connection counts against PostgreSQL's own `max_connections` (100 by default), which is shared by every client of the database server. Add up the pools of every `atticusd` process that uses the database: with `--mode api-server` and `--mode garbage-collector` run as separate processes, each opens its own pool of up to `max-connections`. Leave headroom for `atticusadm`, migrations and other clients. Connections beyond PostgreSQL's limit are refused by PostgreSQL, so a pool larger than the server allows does not help.

`acquire-timeout` is how long a query waits for a free pooled connection before it fails, as a duration such as `"30s"` or `"1m 30s"`. Optional, defaults to `"30s"`. Must be greater than zero. Applies to SQLite and PostgreSQL.

A longer timeout lets requests ride out a short burst instead of failing with a 500, at the cost of slower failure when the database is really stuck. Prefer raising `max-connections` first.

Example:

    [database]
    url = "postgresql://atticus@db.example.com/atticus"
    max-connections = 30
    acquire-timeout = "1m"

### Database TLS

When `[database] url` points at PostgreSQL over TCP, set `sslmode=verify-full`:

    url = "postgresql://atticus@db.example.com/atticus?sslmode=verify-full"

If the server's certificate is issued by a private CA, also pass that CA:

    url = "postgresql://atticus@db.example.com/atticus?sslmode=verify-full&sslrootcert=/etc/atticus/db-ca.pem"

Only `verify-full` checks both the certificate chain and the host name. Without it,
an active attacker on the network path can impersonate the database and read or
alter everything in it, including the cache signing keys.

| `sslmode` | Encrypts | Verifies the server |
|---|---|---|
| `disable` | no | no |
| `allow` | no (Atticus treats it as `disable`) | no |
| `prefer` (the default) | if the server supports it | no |
| `require` | yes | no |
| `verify-ca` | yes | chain only, not the host name |
| `verify-full` | yes | chain and host name |

`ssl-mode` is accepted as a spelling of `sslmode`. The `PGSSLMODE` environment
variable sets the mode when the URL does not; a `sslmode` in the URL takes
precedence. `PGHOST`, `PGPORT` and the other libpq variables apply the same way.

At startup, `atticusd` (including `--mode check-config`) prints a warning when
the database is PostgreSQL over TCP and the effective `sslmode` is not
`verify-full`. The warning names the host and port, never the credentials.
Nothing else changes: the connection proceeds as configured.

No warning is printed, and no TLS is needed, for:

- a unix socket, e.g. `postgresql:///atticus?host=/run/postgresql`, which never
  leaves the machine;
- a loopback host: `localhost`, `127.0.0.0/8` or `::1`;
- SQLite.

## Storage

Local storage:

```toml
[storage]
type = "local"
path = "/var/lib/atticus/storage"
```

S3 or an S3-compatible service (MinIO, Garage, Cloudflare R2, Backblaze B2):

```toml
[storage]
type = "s3"
region = "us-east-1"
bucket = "atticus"
endpoint = "https://s3.example.com"

[storage.credentials]
access_key_id = "…"
secret_access_key = "…"
```

| Key | Applies to | Meaning |
|---|---|---|
| `type` | all | `"local"`, `"s3"`, `"gcs"` or `"azure"` (required). See [Google Cloud Storage](#google-cloud-storage) and [Azure Blob Storage](#azure-blob-storage) for the last two. |
| `path` | local | Directory that holds all files (required). |
| `region` | s3 | Region (required). |
| `bucket` | s3 | Bucket name (required). |
| `endpoint` | s3 | Custom endpoint, for S3-compatible services. Unset means AWS, or the endpoint the AWS SDK reads from `AWS_ENDPOINT_URL_S3`, `AWS_ENDPOINT_URL` or the AWS config file. Must be a URL without a username or password, wherever it is set: presigned download URLs copy it unless `public-endpoint` is set. |
| `public-endpoint` | s3 | Endpoint used only in presigned download URLs, the redirects clients follow. Unset means `endpoint`. Uploads, streamed downloads and deletes always use `endpoint`. Path-style, like `endpoint`. Must be a URL without a username or password. See [S3 public endpoint and streaming](#s3-public-endpoint-and-streaming). |
| `prefer-stream` | s3 | `false` (default): a single-chunk NAR download redirects the client to a presigned URL. `true`: the server fetches it from S3 and streams it. NARs of several chunks are always streamed. |
| `credentials.access_key_id`, `credentials.secret_access_key` | s3 | Static keys. Optional: see [S3 credentials](#s3-credentials). |

### S3 public endpoint and streaming

A NAR stored as one chunk is served by redirecting the client to a presigned S3 URL, valid for 600 seconds.
That URL points at `endpoint`. If `endpoint` is an address only the server can reach (localhost, a cluster-internal
service, a VPC endpoint), clients cannot fetch those downloads. Two optional keys fix this:

- `public-endpoint`: presign for an address clients can reach. Downloads still go straight to S3.
- `prefer-stream = true`: the server streams the download itself, so clients never contact S3. This costs the server's bandwidth.

```toml
[storage]
type = "s3"
region = "garage"
bucket = "atticus"
endpoint = "http://127.0.0.1:3900"          # what atticusd uses
public-endpoint = "https://s3.example.com"  # what clients are redirected to
```

A presigned URL signs the `Host` header. A reverse proxy in front of `public-endpoint` must pass the original `Host`
through, and the S3 service must accept requests for that host.

### Google Cloud Storage

Set `type = "gcs"` to store NARs and chunks in a Google Cloud Storage bucket. Atticus uses the
GCS API directly, so you don't need S3-interoperability HMAC keys.

```toml
[storage]
type = "gcs"
bucket = "my-atticus-bucket"
# Optional: a service account key file. If unset, Application Default Credentials are used.
credentials-file = "/run/credentials/atticd.service/gcs.json"
# Optional: a custom endpoint, for an emulator or a private endpoint.
#endpoint = "https://storage.example.com"
#grpc-endpoint = "https://storage.example.com:8443"
```

| Key | Required | Meaning |
|---|---|---|
| `bucket` | yes | The bucket name. |
| `credentials-file` | no | Path to a service account key JSON file. It is read when the server first uses storage. |
| `endpoint` | no | A custom endpoint instead of `https://storage.googleapis.com`, for example an emulator or Private Service Connect. Signed download URLs point at it too. Must be a URL without a username or password. |
| `grpc-endpoint` | no | A custom endpoint for the gRPC API, which Atticus uses to delete objects. Defaults to `endpoint`. Set it only if gRPC is served elsewhere, as with an emulator. Must be a URL without a username or password. |

**Credentials.** Without `credentials-file`, Atticus uses Application Default Credentials, in this order:
the file named by `GOOGLE_APPLICATION_CREDENTIALS`, the gcloud ADC file
(`gcloud auth application-default login`), then the GCE / GKE metadata server (the instance or workload identity service account).
With Application Default Credentials, Atticus assumes the default Google Cloud universe (`googleapis.com`).
Off GCE and GKE, set `credentials-file` or `GOOGLE_APPLICATION_CREDENTIALS`. If ADC finds neither, it falls back to the metadata
server. The server still starts, but every storage request then hangs for more than a minute while the SDK retries.

**Permissions.** The service account needs to create, read, list and delete objects in the bucket.
`roles/storage.objectUser` on the bucket covers this.

**Downloads.** When Atticus can sign URLs, a NAR download redirects the client to a V4 signed URL that is valid for 600 seconds.
A service account key file can always sign. With ADC from the metadata server or an impersonated account, signing calls the IAM
`signBlob` API, so the account needs `iam.serviceAccounts.signBlob` on itself, which `roles/iam.serviceAccountTokenCreator` grants.
If no signer can be built, or signing fails (for example because that permission is missing), the server logs a warning and
streams the download through itself instead.
NARs that were split into several chunks are always streamed through the server.
If `endpoint` is set, signed URLs point at it, so clients are redirected there. If `endpoint` is an address that only the
server can reach, such as a private endpoint, clients cannot fetch those downloads.

**Compatibility.** Chunks stored in GCS are recorded in the database in a form that upstream attic and older versions of Atticus
cannot read. Once a cache holds GCS data, don't downgrade below the first version with GCS support.

### Azure Blob Storage

Set `type = "azure"` to store NARs and chunks as block blobs in an Azure Blob Storage container.

```toml
[storage]
type = "azure"
account = "mystorageaccount"
container = "attic"
# Optional: a custom HTTPS endpoint, for a private endpoint, a custom domain or a sovereign cloud.
#endpoint = "https://mystorageaccount.blob.core.windows.net"

# Credentials: at most one of the following. With none, the host's managed identity is used.
account-key-file = "/run/credentials/atticd.service/azure-account-key"
```

| Key | Required | Meaning |
|---|---|---|
| `account` | yes | The storage account name: 3 to 24 lowercase letters and digits. |
| `container` | yes | The container name. Atticus does not create it. |
| `endpoint` | no | The blob service endpoint. Defaults to `https://<account>.blob.core.windows.net`. Must be `https://`, without credentials, query or fragment. Download URLs point at it too. |
| `account-key-file` | no | Path to a file holding the storage account key. Read once, when the storage backend is first used (the first push, pull or GC), and kept until restart. |
| `client-id` | no | The client ID of a user-assigned managed identity, or of the Entra application for `client-secret-file` and `federated-token-file`. |
| `tenant-id` | with `client-secret-file` or `federated-token-file` | The Entra tenant (directory) ID. |
| `client-secret-file` | no | Path to a file holding an Entra application's client secret. Read once, when the storage backend is first used (the first push, pull or GC), and kept until restart. Needs `client-id` and `tenant-id`. |
| `federated-token-file` | no | Path to a workload identity federated token, as AKS projects it. Read again for each access token, because it rotates. Needs `client-id` and `tenant-id`. |

**Credentials.** Atticus reads credentials from the configuration only; it ignores `AZURE_*` environment variables. Exactly one
mode applies:

| Mode | Keys |
|---|---|
| Account key | `account-key-file` |
| Managed identity (Azure VMs, VM scale sets, AKS) | none; `client-id` selects a user-assigned identity |
| Workload identity (AKS) | `client-id`, `tenant-id`, `federated-token-file` |
| Entra application with a client secret | `client-id`, `tenant-id`, `client-secret-file` |

Combining keys of two modes, or setting `tenant-id` without a secret or token file, is a configuration error.
Atticus reads the key or secret file, and makes its first request to Azure, when storage is first used (the first push, pull or GC),
not at startup. `atticusd --mode check-config` does not read the files either, so a wrong path or a wrong identity shows up on
the first push or pull.

Managed identity uses the Azure Instance Metadata Service (IMDS), so it works on VMs, VM scale sets and AKS, but not on App Service,
Functions, Container Apps or Azure Arc, which publish their own identity endpoint.
All Entra modes, managed identity included, request tokens for the public-cloud storage resource (`https://storage.azure.com`),
and the client secret and workload identity modes use the public-cloud authority (`login.microsoftonline.com`). In a sovereign
cloud, use `account-key-file`.

**Permissions.** With an Entra identity, assign it the **Storage Blob Data Contributor** role on the container or the account. It
covers reading, writing and deleting blobs, and requesting the user delegation key that signs download URLs. With an account key,
the account must allow Shared Key access.

**Downloads.** A NAR download redirects the client to a SAS URL valid for 600 seconds: a service SAS signed with the account key,
or a user delegation SAS with an Entra identity. If signing fails, for example because the identity may not request a user delegation
key, the server logs a warning and streams the download through itself instead. NARs that were split into several chunks are always
streamed through the server. Because download URLs use `endpoint`, clients must be able to reach it: with a private endpoint that only
the server can reach, clients cannot fetch those downloads.

**Moving endpoints.** Stored chunks record the account and container, not the endpoint, so you can change `endpoint` (for example to
a private endpoint or a custom domain) without losing them. Changing `account` or `container` makes existing chunks unreadable.

**Compatibility.** Chunks stored in Azure are recorded in the database in a form that upstream attic and older versions of Atticus
cannot read. Once a cache holds Azure data, don't downgrade below the first version with Azure support.

### S3 credentials

Without `[storage.credentials]`, atticusd uses the AWS SDK's default credential chain.
The first source that yields credentials wins:

1. The environment: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and an optional `AWS_SESSION_TOKEN`.
1. The shared AWS config and credentials files (`~/.aws/config`, `~/.aws/credentials`), honouring `AWS_PROFILE`, `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE`. Assume-role profiles, `credential_process` and SSO profiles work.
1. Web identity tokens: `AWS_WEB_IDENTITY_TOKEN_FILE` with `AWS_ROLE_ARN`, for example EKS IAM roles for service accounts.
1. ECS/EKS container credentials (`AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` or `AWS_CONTAINER_CREDENTIALS_FULL_URI`).
1. The EC2 instance metadata service (IMDSv2): the instance role.

`[storage.credentials]` replaces the whole chain.
It has no session token, so temporary (STS) credentials must come from the environment or a profile.

On a host off EC2 with none of these sources, the chain ends by trying the instance metadata service, which fails after its timeouts; the first S3 request then fails with a credentials error.

Prefer the environment variables to `[storage.credentials]`: they keep the secret out of the config file.
On NixOS, put them in `services.atticusd.environmentFile` (see [NixOS](Admin-Guide-NixOS#generating-the-credentials-file)).

## Chunking

The table is required and has no defaults.
These are the recommended values, which the first-run configuration writes:

```toml
[chunking]
nar-size-threshold = 65536 # 64 KiB
min-size = 16384           # 16 KiB
avg-size = 65536           # 64 KiB
max-size = 262144          # 256 KiB
```

| Key | Meaning |
|---|---|
| `nar-size-threshold` | NARs of at least this many bytes are chunked. `0` disables chunking for new uploads; `1` chunks every NAR. |
| `min-size` | Preferred minimum chunk size, in bytes. |
| `avg-size` | Preferred average chunk size, in bytes. |
| `max-size` | Preferred maximum chunk size, in bytes. |

While chunking is enabled (`nar-size-threshold` is not `0`), the server refuses to load sizes that are not `0 < min-size <= avg-size <= max-size` with `min-size < max-size`. With chunking disabled the sizes are not checked.

Changing these values on a server with data lowers deduplication for a while, because new chunk boundaries no longer match the stored chunks.
See [Chunking](Admin-Guide-Chunking).

## Compression

```toml
[compression]
type = "zstd"
#level = 8
```

| Key | Default | Meaning |
|---|---|---|
| `type` | `"zstd"` | `"none"`, `"zstd"`, `"xz"` or `"brotli"`. Required if the table is present. |
| `level` | per type | Compression level. Unset means 8 for zstd, 2 for xz and 5 for brotli. |

Without a `[compression]` table, the server uses zstd.
Compression applies to newly uploaded data; stored objects keep the compression they were written with.
Use zstd; brotli is deprecated, see the brotli entry in [Differences from Attic](Differences-from-Attic).

## Garbage collection

```toml
[garbage-collection]
interval = "12 hours"
#default-retention-period = "6 months"
```

| Key | Default | Meaning |
|---|---|---|
| `interval` | `"12 hours"` | How often garbage collection runs. `"0s"` disables the periodic run. |
| `default-retention-period` | `"0s"` | Objects neither created nor accessed for this long are collected, in caches without their own period. `"0s"` disables time-based collection by default. |

Durations take forms such as `"1 day"`, `"6 months"` or `"1y"`.
A cache can set its own period with `atticus cache configure <cache> --retention-period <period>`, or return to the default with `--reset-retention-period`.
To run garbage collection once and exit, use `atticusd --mode garbage-collector-once`.
In a split deployment, run exactly one `atticusd --mode garbage-collector`.

Objects kept by a pin (see [Pinning paths](User-Guide#pinning-paths)) are exempt from the retention period.
Pins of a soft-deleted cache keep nothing, so its objects still expire.
Each run logs "Not deleting N pinned objects" per cache when pins kept expired objects (at the `info` level).

Uploads interrupted by a crash or restart of `atticusd` leave unfinished NARs and chunks behind.
Each run deletes those that have shown no sign of life for 24 hours, and their files in storage.
An upload that is still running is never collected, however long it takes: it refreshes its unfinished rows every hour.
Chunks that such an upload had already finished, or shared with existing NARs, may stay held and are not collected.

On S3, an upload interrupted by a crash can also leave an incomplete multipart upload in the bucket, which `atticusd` cannot see.
Add a lifecycle rule that aborts incomplete multipart uploads (e.g. `AbortIncompleteMultipartUpload` after 2 days).

## JWT signing

Access tokens are JWTs signed by the server.

```toml
[jwt]
#token-bound-issuer = "some-issuer"
#token-bound-audiences = ["some-audience"]

[jwt.signing]
token-hs256-secret-base64 = "…"
```

`[jwt.signing]` takes exactly one of:

| Key | Meaning |
|---|---|
| `token-hs256-secret-base64` | Base64 of an HMAC secret. Signs and verifies tokens. Recommended. |
| `token-rs256-secret-base64` | Base64 of an RSA private key in PEM PKCS#1 form. Signs and verifies tokens. |
| `token-rs256-pubkey-base64` | Base64 of an RSA public key in PEM PKCS#1 form. Verifies tokens only, so `atticusadm make-token` cannot sign with it. |

Use HS256 with a secret of at least 32 random bytes:

```console
$ openssl rand -base64 32
```

HS256 with a 32-byte random secret keeps a margin of about 128 bits against a quantum attacker, while a large enough quantum computer breaks RSA outright.

Use RS256 only if a separate party must verify tokens without being able to mint them: give that party only the public key, as `token-rs256-pubkey-base64`.
Generate an RS256 key with:

```console
$ openssl genrsa -traditional 4096 | base64 -w0
```

If `[jwt.signing]` is absent, the key is read from the environment, trying `ATTICUS_SERVER_TOKEN_RS256_PUBKEY_BASE64`, then `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64`, then `ATTICUS_SERVER_TOKEN_HS256_SECRET_BASE64`, and using the first one that is set.
The `[jwt]` table itself can then be omitted.
With no key anywhere, the server stops with an error that lists these options.

Key requirements:

- An RS256 key (`token-rs256-secret-base64` / `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64`, or a public key for verification only) must have a 2048- to 4096-bit modulus and public exponent 65537; 3072 bits or more is recommended, and a key under 3072 bits works with a warning.
- An HS256 secret (`token-hs256-secret-base64`) must be at least 12 bytes; use 32 random bytes. A secret under 32 bytes works with a warning.

`atticusd` refuses to start with a key outside these limits; see [Rotating the RS256 signing key](#rotating-rekeying-the-rs256-signing-key).

Replacing the key invalidates every token signed with the old one.

`token-bound-issuer` and `token-bound-audiences` make the server require a matching `iss` claim, and an `aud` claim with one of the listed values.
Changing anything in `[jwt]` can invalidate existing tokens.

An old-style top-level `token-hs256-secret-base64` is an error that tells you to move it into `[jwt.signing]`.

### Rotating (rekeying) the RS256 signing key

Do this if `atticusd` refuses your RS256 key (too short, longer than 4096 bits, or an exponent other than 65537), or to replace a key.

1. Generate a new key: `openssl genrsa -traditional 4096 | base64 -w0`
2. Set the output as `token-rs256-secret-base64` in `server.toml`, or as `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64` in the environment (with the NixOS module, in the file given by `services.atticusd.environmentFile`). A verify-only server takes the public key: `openssl rsa -pubout` on the PEM, base64-encoded, as `token-rs256-pubkey-base64`.
3. Restart `atticusd`.
4. Every token signed with the old key is now invalid. Issue new ones with `atticusadm make-token` and give them to your clients (`atticus login`).

An HS256 secret is rotated the same way, using `openssl rand -base64 32` and `token-hs256-secret-base64`.

## Cache key encryption

The `[cache-key-encryption]` table sets the key encryption keys (KEKs) that protect the cache signing keys stored in the database, and whether unencrypted keys are refused.
Its keys are `kek-file`, `kek-base64`, `previous-kek-files`, `require-encrypted` and `allow-plaintext`.
See [Cache key encryption](Admin-Guide-Cache-Key-Encryption) for each key, the environment variables and systemd credentials that can set the KEKs instead, and how to enable, rotate and remove encryption.

## Other settings

```toml
#max-nar-info-size = 1048576
#soft-delete-caches = false
#require-proof-of-possession = true
```

| Key | Default | Meaning |
|---|---|---|
| `max-nar-info-size` | `1048576` (1 MiB) | Maximum size, in bytes, of the path information a client sends with an upload, in a header or in a preamble before the NAR. It does not limit the size of the NAR itself. |
| `soft-delete-caches` | `false` | Mark destroyed caches as deleted instead of removing them. A soft-deleted cache's name cannot be reused while its records remain. |
| `require-proof-of-possession` | `true` | Make a client upload a NAR in full even if the server already has it. With `false`, knowing the NAR hash is enough to add an existing NAR to a cache. See [FAQs](FAQs). |

## Environment variables

| Variable | Used when | Content |
|---|---|---|
| `ATTICUS_SERVER_CONFIG_BASE64` | no `-f` is given | The whole `server.toml`, base64-encoded. |
| `ATTICUS_SERVER_DATABASE_URL` | `[database] url` is not set | The database URL. |
| `ATTICUS_SERVER_TOKEN_RS256_PUBKEY_BASE64` | `[jwt.signing]` is not set | As `token-rs256-pubkey-base64`. |
| `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64` | `[jwt.signing]` is not set | As `token-rs256-secret-base64`. |
| `ATTICUS_SERVER_TOKEN_HS256_SECRET_BASE64` | `[jwt.signing]` is not set | As `token-hs256-secret-base64`. |
| `ATTICUS_SERVER_CACHE_KEK_BASE64` | `[cache-key-encryption]` sets no current KEK | The current cache key encryption key, base64. Setting the current KEK in two places is an error. See [Cache key encryption](Admin-Guide-Cache-Key-Encryption). |
| `ATTICUS_SERVER_CACHE_KEK_FILE` | `[cache-key-encryption]` sets no current KEK | A file holding the current cache key encryption key. |
| `ATTICUS_LOG_FORMAT` | always (`atticusd` only) | `text` (default) or `json`: the format of the log lines on stdout. See [Observability](Admin-Guide-Observability#log-format). |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 storage without `[storage.credentials]` (one source of the AWS default chain) | S3 credentials. |

An empty `TOKEN_*` or `CACHE_KEK_*` variable counts as unset; an empty `CONFIG_BASE64` or `DATABASE_URL` counts as set.

Compatibility note: each `ATTICUS_SERVER_*` variable above, except the `CACHE_KEK_*` ones, which Attic did not have, also has a deprecated `ATTIC_SERVER_*` name from Attic.
The old name still works, with a warning on stderr, and is ignored (also with a warning) when the new one is set.
See [Migrating from Attic](Migrating-from-Attic#server-environment-variables).

The standard OpenTelemetry variables (`OTEL_*`) turn on and configure trace export; see [Observability](Admin-Guide-Observability).
