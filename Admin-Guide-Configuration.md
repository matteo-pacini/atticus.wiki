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
`atticusd` and `atticusadm` print a warning when they load a configuration file that holds a secret (a JWT signing secret such as `token-secret-base64`, an HS256 `token-secret-base64` in a `jwt.also-verify` entry, `secret_access_key`, `cache-key-encryption.kek-base64`, or a database URL with a password, either in the userinfo as in `postgres://user:password@host/db` or as a query parameter as in `postgres://host/db?password=password`) and that other users can read.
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

Required: the `[database]`, `[storage]` and `[chunking]` tables, and a JWT signing key in `[jwt.signing]` or the environment (`--mode check-config` accepts a configuration without one; see [JWT signing](#jwt-signing)).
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

Choose the algorithm with `token-algorithm` in `[jwt.signing]`, and give either the secret (`token-secret-base64`, which signs and verifies) or, for a server that only verifies, the public key (`token-pubkey-base64`). Each can come from the environment instead: `ATTICUS_SERVER_TOKEN_ALGORITHM`, `ATTICUS_SERVER_TOKEN_SECRET_BASE64`, `ATTICUS_SERVER_TOKEN_PUBKEY_BASE64`; a value in the config file takes precedence.

```toml
[jwt.signing]
token-algorithm = "ml-dsa-44"   # hs256 | ml-dsa-44 | rs256 (deprecated)
token-secret-base64 = "…"       # signs and verifies
# or, for ml-dsa-44 and rs256, to only verify:
# token-pubkey-base64 = "…"
```

| `token-algorithm` | Secret | Public key |
|---|---|---|
| `hs256` (recommended) | ≥ 32 random bytes | none: HS256 is symmetric |
| `ml-dsa-44` | the 32-byte seed | the raw 1312-byte public key |
| `rs256` (**deprecated**) | RSA private key PEM, 2048-4096 bits, exponent 65537 | RSA public key PEM |

`token-algorithm` has no default: set it (or `ATTICUS_SERVER_TOKEN_ALGORITHM`) whenever `token-secret-base64` or `token-pubkey-base64` is set, in the file or the environment.

All values are base64-encoded (`base64 -w0`). Generate a key with atticusadm:

```sh
atticusadm generate-jwt-key --algorithm ml-dsa-44 --secret-file atticusd.env   # or --algorithm hs256
```

It writes the secret to a new file with mode 0600 (it never overwrites one), as the environment variables `ATTICUS_SERVER_TOKEN_ALGORITHM` and `ATTICUS_SERVER_TOKEN_SECRET_BASE64`, ready for a systemd `EnvironmentFile`. For ML-DSA-44 it prints the `[jwt.signing]` block of a server that only verifies tokens, with `token-pubkey-base64`, and then the same key as a `jwt.also-verify` entry (see below); use one or the other. With `--secret-file -` it prints the secret to standard output instead. It needs no configuration. It does not make RS256 keys.

`atticusadm show-jwt-public-key` prints both blocks for the configured key, or, with `--key-file <file> --algorithm <ml-dsa-44|rs256>`, for a base64 private key in a file. For RS256 it prints the public key PEM, base64-encoded.

Without atticusadm, use OpenSSL:

```sh
# hs256, or an ml-dsa-44 seed: any 32 random bytes
openssl rand -base64 32
# ml-dsa-44 seed and public key together (OpenSSL 3.5 or later)
openssl genpkey -algorithm ML-DSA-44 -provparam ml-dsa.output_formats=seed-only -outform DER -out k.der
tail -c 32 k.der | base64 -w0                                                        # token-secret-base64
openssl pkey -in k.der -inform DER -pubout -outform DER | tail -c 1312 | base64 -w0  # token-pubkey-base64
rm k.der
```

macOS's `/usr/bin/openssl` is LibreSSL, which has no ML-DSA: use OpenSSL from nixpkgs, or atticusadm.

The older keys `token-hs256-secret-base64`, `token-rs256-secret-base64` and `token-rs256-pubkey-base64` keep working, and so do their variables.
They are read only when no key or variable of the `token-algorithm` form is set: an older key in `[jwt.signing]` is used, or else the first that is set of `ATTICUS_SERVER_TOKEN_RS256_PUBKEY_BASE64`, `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64` and `ATTICUS_SERVER_TOKEN_HS256_SECRET_BASE64`.
Setting both forms, in the file or the environment, is a start-up error.

**RS256 is deprecated** and will be refused in a future version; Atticus prints a warning at start-up while it is configured. See [Moving off RS256](#moving-off-rs256).

**Which algorithm?** HS256 unless a separate party must verify tokens without being able to mint them; then ML-DSA-44 (post-quantum). Nix sends tokens through netrc, which ignores passwords of 4096 bytes or more: an ML-DSA-44 token stays under that with up to about 11 cache patterns, so prefer wildcards (`team-*`).

`atticusd --mode check-config` accepts a configuration without a key (with or without `token-algorithm`), since the running server may take it from the environment; whatever is set is checked.
With no key anywhere, the server itself stops with an error that lists the options.

Key requirements:

- An HS256 secret must be at least 12 bytes. A secret under 32 bytes, not counting trailing zero bytes, works with a warning, and will be refused in a future version: use 32 random bytes.
- An RS256 key must have a 2048- to 4096-bit modulus and public exponent 65537; `atticusd` refuses to start with any other.

Replacing the signing key invalidates every token signed with the old one, unless the old key stays as a `jwt.also-verify` entry (see [Accepting older keys](#accepting-older-keys)).

```toml
[jwt]
#token-bound-issuer = "some-issuer"
#token-bound-audiences = ["some-audience"]
```

`token-bound-issuer` and `token-bound-audiences` make the server require a matching `iss` claim, and an `aud` claim with one of the listed values.
Changing anything in `[jwt]` can invalidate existing tokens.

An old-style top-level `token-hs256-secret-base64`, outside `[jwt.signing]`, is an error that tells you to move it into `[jwt.signing]`.

## Accepting older keys

Besides the `[jwt.signing]` key, a server can accept the tokens of up to 4 more keys, so that you can switch keys without reissuing every token at once. Keep the old key here until its tokens are gone, then remove it and restart.

```toml
[jwt.signing]                     # the key that mints (or verifies only, if a public key)
token-algorithm = "ml-dsa-44"
token-pubkey-base64 = "…"

[[jwt.also-verify]]               # 0 to 4 extra keys, which only verify
token-algorithm = "rs256"
token-pubkey-base64 = "…"         # rs256 and ml-dsa-44: the public key only

[[jwt.also-verify]]
token-algorithm = "hs256"
token-secret-base64 = "…"         # hs256: the secret, which is the verify key
```

| Key | Required | |
|---|---|---|
| `token-algorithm` | yes | `hs256`, `ml-dsa-44` or `rs256` |
| `token-pubkey-base64` | for `rs256` and `ml-dsa-44` | the public key, in the formats of `[jwt.signing]`; a private key is refused |
| `token-secret-base64` | for `hs256` only | the shared secret |

A token is checked only against the keys of its own algorithm (and, for ML-DSA-44, its `kid`), the signing key first; at most 4 extra keys. The older `token-hs256-secret-base64`-style keys are not accepted here, and the same key may not appear twice.

`atticusadm show-jwt-public-key` prints the entry for the key in `[jwt.signing]` (RS256 or ML-DSA-44): run it before you replace that key. `atticusadm generate-jwt-key --algorithm ml-dsa-44` prints one for each new key.

Entries can also come from the environment, appended after the ones in the file (4 in all): set `ATTICUS_SERVER_TOKEN_ALSO_VERIFY_BASE64` to the base64 of a TOML document with one `also-verify` table per key, written like the `jwt.also-verify` tables above but named `also-verify`. Use it for HS256 secrets, which should not be in a world-readable file or the Nix store; it is as secret as the signing key:

```sh
printf '[[also-verify]]\ntoken-algorithm = "hs256"\ntoken-secret-base64 = "%s"\n' "$OLD_SECRET" | base64 -w0
```

## Moving off RS256

These steps switch a server from RS256 to ML-DSA-44 (or HS256) without a flag day.

**To ML-DSA-44** (the server can then be verify-only):

1. **Upgrade** Atticus. The server keeps working on RS256 and prints the deprecation warning.
2. **Get the current RS256 public key:** `atticusadm show-jwt-public-key` reads the running configuration and prints it as a ready `jwt.also-verify` entry (the part after the `# or, …` comment). Without atticusadm:
   `printf %s "$ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64" | base64 -d | openssl pkey -pubout | base64 -w0`
3. **Generate the new key** on the host that mints tokens:
   ```sh
   atticusadm generate-jwt-key --algorithm ml-dsa-44 --secret-file /root/atticus-jwt.env
   ```
   It writes the secret to that new file (mode 0600) and prints the public key as a `[jwt.signing]` block. Keep the file on the minting host. To use OpenSSL instead, see **JWT signing**.
4. **Change the server config, in one step:**
   - `[jwt.signing]`: `token-algorithm = "ml-dsa-44"` and `token-pubkey-base64 = "<new public key>"` (or the secret, if this server also mints);
   - add a `jwt.also-verify` entry with `token-algorithm = "rs256"` and `token-pubkey-base64 = "<old RS256 public key>"`;
   - **remove** the older `token-rs256-*` key from the file **and** `ATTICUS_SERVER_TOKEN_RS256_*` from the environment: an older key next to `token-algorithm` is a start-up error.
5. **Restart, and check:** `atticusd --mode check-config` passes, the warning now names `jwt.also-verify` entry #1, and old tokens still work.
6. **Reissue** every token with `atticusadm make-token` (with the variables of the file of step 3 in its environment), and redistribute them: clients run `atticus login` again, Nix hosts `atticus use` again. ML-DSA-44 tokens are about 3.6 KB; Nix ignores netrc passwords of 4096 bytes or more, so keep a Nix-facing token to about 11 cache patterns, or use wildcards.
7. **Drop RS256:** delete the `jwt.also-verify` entry and restart. The warning is gone; any remaining RS256 token is now anonymous.

**To HS256**, the same steps, except: generate the secret with `atticusadm generate-jwt-key --algorithm hs256 --secret-file …` (or `openssl rand -base64 32`); the server holds it, in the environment (`ATTICUS_SERVER_TOKEN_ALGORITHM=hs256`, `ATTICUS_SERVER_TOKEN_SECRET_BASE64=…`); the RS256 public key still goes in a `jwt.also-verify` entry in the file.

**On NixOS** (ML-DSA-44, verify-only server):

```nix
services.atticusd = {
  settings.jwt.signing = {
    token-algorithm = "ml-dsa-44";
    token-pubkey-base64 = "<new public key>";   # public: fine in the store
  };
  settings.jwt.also-verify = [
    { token-algorithm = "rs256"; token-pubkey-base64 = "<old RS256 public key>"; }   # step 7: delete this element
  ];
  # environmentFile: delete the ATTICUS_SERVER_TOKEN_RS256_* line(s). A verify-only server
  # with its public key in settings needs no environmentFile for it.
};
```

`nixos-rebuild` runs the configuration check at build time; with `-L` its log shows the RS256 warning for the entry until step 7. To retire an old **HS256** secret instead, keep it out of the store: put `ATTICUS_SERVER_TOKEN_ALSO_VERIFY_BASE64=<base64 of the also-verify TOML>` in `environmentFile`.

Upstream attic deployments follow the same steps: attic's `token-rs256-secret-base64` is the older key of step 4.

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
| `ATTICUS_SERVER_TOKEN_ALGORITHM` | `token-algorithm` is not set | As `token-algorithm`: `hs256`, `ml-dsa-44` or `rs256`. See [JWT signing](#jwt-signing). |
| `ATTICUS_SERVER_TOKEN_SECRET_BASE64` | `token-secret-base64` is not set | As `token-secret-base64`. |
| `ATTICUS_SERVER_TOKEN_PUBKEY_BASE64` | `token-pubkey-base64` is not set | As `token-pubkey-base64`. |
| `ATTICUS_SERVER_TOKEN_ALSO_VERIFY_BASE64` | always | The base64 of a TOML document of `also-verify` tables, appended to the `jwt.also-verify` entries. See [Accepting older keys](#accepting-older-keys). |
| `ATTICUS_SERVER_TOKEN_RS256_PUBKEY_BASE64` | nothing of the `token-algorithm` form and no older key in `[jwt.signing]` is set | As `token-rs256-pubkey-base64`. Deprecated: RS256. |
| `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64` | as above | As `token-rs256-secret-base64`. Deprecated: RS256. |
| `ATTICUS_SERVER_TOKEN_HS256_SECRET_BASE64` | as above | As `token-hs256-secret-base64`. |
| `ATTICUS_SERVER_CACHE_KEK_BASE64` | `[cache-key-encryption]` sets no current KEK | The current cache key encryption key, base64. Setting the current KEK in two places is an error. See [Cache key encryption](Admin-Guide-Cache-Key-Encryption). |
| `ATTICUS_SERVER_CACHE_KEK_FILE` | `[cache-key-encryption]` sets no current KEK | A file holding the current cache key encryption key. |
| `ATTICUS_LOG_FORMAT` | always (`atticusd` only) | `text` (default) or `json`: the format of the log lines on stdout. See [Observability](Admin-Guide-Observability#log-format). |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 storage without `[storage.credentials]` (one source of the AWS default chain) | S3 credentials. |

An empty `TOKEN_*` or `CACHE_KEK_*` variable counts as unset; an empty `CONFIG_BASE64` or `DATABASE_URL` counts as set.

Compatibility note: each `ATTICUS_SERVER_*` variable above, except the `CACHE_KEK_*` ones and `TOKEN_ALGORITHM`, `TOKEN_SECRET_BASE64`, `TOKEN_PUBKEY_BASE64` and `TOKEN_ALSO_VERIFY_BASE64`, which Attic did not have, also has a deprecated `ATTIC_SERVER_*` name from Attic.
The old name still works, with a warning on stderr, and is ignored (also with a warning) when the new one is set.
See [Migrating from Attic](Migrating-from-Attic#server-environment-variables).

The standard OpenTelemetry variables (`OTEL_*`) turn on and configure trace export; see [Observability](Admin-Guide-Observability).
