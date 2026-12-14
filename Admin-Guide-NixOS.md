Atticus provides [a NixOS module](https://github.com/matteo-pacini/atticus/blob/main/nixos/atticusd.nix) that deploys the Atticus server on a NixOS machine.

## Prerequisites

1. A machine running NixOS
1. _(Optional)_ A dedicated bucket on S3 or an S3-compatible storage service
    - You can either [set up MinIO](https://search.nixos.org/options?query=services.minio) or use a hosted service like [Backblaze B2](https://www.backblaze.com/b2/docs) or [Cloudflare R2](https://developers.cloudflare.com/r2).
1. _(Optional)_ A PostgreSQL database

Without them, the module uses SQLite at `/var/lib/atticd/server.db` and local storage in `/var/lib/atticd/storage`.

The module and packages are built and tested against nixpkgs-unstable.

## Generating the Credentials File

The server needs a JWT signing key, which goes in an environment file kept out of the Nix store.
Generate an HS256 secret with `atticusadm`:

```bash
nix shell github:matteo-pacini/atticus#atticus-server -c atticusadm generate-jwt-key --algorithm hs256 --secret-file atticusd.env
```

It creates the file, with mode 0600, with one line per variable (it never overwrites an existing file):

```
ATTICUS_SERVER_TOKEN_ALGORITHM=hs256
ATTICUS_SERVER_TOKEN_SECRET_BASE64=…
```

Without atticusadm, run `nix run nixpkgs#openssl -- rand -base64 32` and write these two lines yourself, with its output as the secret: any 32 random bytes are an HS256 secret or an ML-DSA-44 seed.

`environmentFile` holds the JWT key: `ATTICUS_SERVER_TOKEN_ALGORITHM` (`hs256`, `ml-dsa-44`, or the deprecated `rs256`) plus `ATTICUS_SERVER_TOKEN_SECRET_BASE64`, or, for a server that only verifies tokens, `ATTICUS_SERVER_TOKEN_PUBKEY_BASE64`.
The older `ATTICUS_SERVER_TOKEN_HS256_SECRET_BASE64`, `ATTICUS_SERVER_TOKEN_RS256_SECRET_BASE64` and `ATTICUS_SERVER_TOKEN_RS256_PUBKEY_BASE64` (the RS256 ones deprecated) still work, but not together with these; see [Environment variables](Admin-Guide-Configuration#environment-variables).

With `--algorithm ml-dsa-44`, `generate-jwt-key` also prints the public key, for servers that only verify tokens.
A public key is no secret, so a verify-only server can put it in `settings` instead, and then needs no `environmentFile` for it:

```nix
services.atticusd.settings.jwt.signing = {
  token-algorithm = "ml-dsa-44";
  token-pubkey-base64 = "…";
};
```

RS256 is deprecated: the build-time configuration check prints its deprecation warning (visible with `nix build -L`) when `settings` name RS256.
To move an RS256 deployment to ML-DSA-44 or HS256 without reissuing every token at once, see [Moving off RS256](Admin-Guide-Configuration#moving-off-rs256).

To keep accepting the tokens of an older key after switching, add it to `settings.jwt.also-verify` if it is a public key (`rs256`, `ml-dsa-44`); it renders as a `jwt.also-verify` table.
An old HS256 secret goes in `environmentFile` instead, as `ATTICUS_SERVER_TOKEN_ALSO_VERIFY_BASE64`, the base64 of a TOML document of `also-verify` tables.
At most 4 in all.
See [JWT signing](Admin-Guide-Configuration#jwt-signing).

Ensure the file is only accessible by root, and keep it out of the Nix store: the module refuses an `environmentFile` string that points into the Nix store, such as `"${inputs.secrets}/atticusd.env"`.
Set `services.atticusd.environmentFile` to the file's quoted absolute path, such as `"/etc/atticusd.env"`.
A Nix path literal such as `./atticusd.env` is deprecated and will be rejected in a future release: inside a flake, it points into the flake's copy in the world-readable Nix store.
The module passes the value to the unit as a plain string, so nixpkgs does not copy a path literal into the store when it renders the unit, but a quoted string is the only safe form.
Create the file outside the Nix store, by hand or with a secrets manager such as sops-nix or agenix.
The file is loaded as the service's systemd `EnvironmentFile`, so it can also hold other variables, such as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for S3, or, with a `configFile` that sets no `database.url`, `ATTICUS_SERVER_DATABASE_URL` (with `settings`, the module always sets `database.url`, which takes precedence).
See [Environment variables](Admin-Guide-Configuration#environment-variables).
To encrypt the cache signing keys in the database, use `services.atticusd.cacheKekFile` (see [Cache key encryption](#cache-key-encryption) below); setting `ATTICUS_SERVER_CACHE_KEK_BASE64` in this file also works.

Put S3 keys in this file, not in `services.atticusd.settings.storage.credentials`: `settings` is written to the world-readable Nix store.
On EC2, EKS or ECS you can leave the keys out and let the AWS SDK's [default credential chain](Admin-Guide-Configuration#s3-credentials) use the instance, pod or task role.
The service runs with `DynamicUser` and `ProtectHome`, so it has no `~/.aws`.
If `settings.storage.credentials` is set, evaluation warns:

    services.atticusd.settings.storage.credentials is set; this will be rejected in a future release. Secrets in settings land in the world-readable Nix store. Remove it and set AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY in services.atticusd.environmentFile instead, or let the AWS SDK's default credential chain find them (for example an instance role).

A future release will refuse such a configuration.

The older `ATTIC_SERVER_*` variable names are still accepted but deprecated: `atticusd` prints a deprecation warning when it reads one.

## Importing the Module

You can import the module in one of two ways:

- Ad-hoc: Import the `nixos/atticusd.nix` from [the repository](https://github.com/matteo-pacini/atticus).
- Flakes: Add `github:matteo-pacini/atticus` as an input, then import `atticus.nixosModules.atticusd`.
  To stay on a release rather than follow `main`, pin the input to its tag: `atticus.url = "github:matteo-pacini/atticus/v2026.12.13";`.

Importing `nixosModules.atticusd` (or the deprecated `nixosModules.atticd`, or `nixos/atticusd.nix` by path) disables the `services.atticd` module that ships with nixpkgs.
You cannot use both.
Existing `services.atticd.*` settings are redirected to `services.atticusd.*` with a rename warning.
To keep using nixpkgs' own module instead, do not import this module.
Applying this flake's overlay together with nixpkgs' module is unsupported: its `attic-server` no longer has `bin/atticadm`, so nixpkgs' `atticd-atticadm` breaks.

## Configuration

> Note: These options are subject to change.

```nix
{
  services.atticusd = {
    enable = true;

    # Replace with absolute path to your environment file
    environmentFile = "/etc/atticusd.env";

    settings = {
      listen = "127.0.0.1:8080";

      # The public URL and host name, as clients reach the server
      api-endpoint = "https://cache.example.com/";
      allowed-hosts = [ "cache.example.com" ];

      # The signing key comes from the environment file
      jwt = { };

      # Data chunking (required)
      #
      # Warning: If you change any of the values here, it will be
      # difficult to reuse existing chunks for newly-uploaded NARs
      # since the cutpoints will be different. As a result, the
      # deduplication ratio will suffer for a while after the change.
      chunking = {
        # The minimum NAR size to trigger chunking
        #
        # If 0, chunking is disabled entirely for newly-uploaded NARs.
        # If 1, all NARs are chunked.
        nar-size-threshold = 64 * 1024; # 64 KiB

        # The preferred minimum size of a chunk, in bytes
        min-size = 16 * 1024; # 16 KiB

        # The preferred average size of a chunk, in bytes
        avg-size = 64 * 1024; # 64 KiB

        # The preferred maximum size of a chunk, in bytes
        max-size = 256 * 1024; # 256 KiB
      };
    };
  };
}
```

`settings` is written to `server.toml` as is; every key is described in [Server configuration](Admin-Guide-Configuration).
The module only fills in `database.url` and `storage`, with the defaults above.
It does not provide `chunking`, which the server requires, so always set it.
The module checks the generated file with `atticusd --mode check-config` when the system is built, so a missing `chunking` table or a misspelt top-level key fails the build rather than the service.

Set `api-endpoint` to the public HTTPS URL and `allowed-hosts` to its host name.
Without them, the server trusts the client's `Host` and `X-Forwarded-Proto` headers to build the URLs it hands out.

After the new configuration is deployed, the Atticus server listens on port 8080 of the loopback interface.
It's highly recommended to place it behind a reverse proxy like NGINX to provide HTTPS: see [Reverse proxy and TLS](Admin-Guide-Reverse-Proxy) for a complete NGINX configuration.

Other options of `services.atticusd`:

| Option | Default | Meaning |
|---|---|---|
| `mode` | `"monolithic"` | `"monolithic"`, `"api-server"` or `"garbage-collector"`. See [Server modes](Admin-Guide#server-modes). |
| `package` | `pkgs.atticus-server` | The server package. |
| `configFile` | generated from `settings` | Use an existing `server.toml` instead. |
| `user`, `group` | `"atticd"` | The account the service runs as. |
| `cacheKekFile` | `null` | The current cache key encryption key. See [Cache key encryption](#cache-key-encryption). |
| `previousCacheKekFiles` | `[ ]` | Previous cache key encryption keys, which only decrypt. |
| `allowPlaintextKeys` | `false` | Keep the cache signing keys unencrypted without a warning. |
| `confinement.enable`, `confinement.extraReadOnlyPaths`, `confinement.extraReadWritePaths`, `restrictNetwork` | see [Confinement](#confinement) | Run the service in an empty root, and block non-loopback IP traffic. |

With a PostgreSQL database on the same machine, the service starts only after PostgreSQL has created its users and databases.
That is the case with `services.postgresql.enable` and a `postgresql://` or `postgres://` URL whose host is a socket directory (an absolute path), a loopback address (`localhost`, `127.0.0.0/8` or `::1`), or absent, which means the socket in `/var/run/postgresql`.
A `hostaddr` or `host` query parameter counts as the host, in that order.

### Cache key encryption

To store the signing keys of caches encrypted, set `services.atticusd.cacheKekFile` to a key file from your secret manager; see [Cache key encryption](Admin-Guide-Cache-Key-Encryption#nixos).
Until you do, or set `services.atticusd.allowPlaintextKeys = true`, the module warns at evaluation.

### Recommended hardening

```nix
services.atticusd.confinement.enable = true;
```

- This is safe as is when `environmentFile` holds only secrets, such as the JWT secret: everything else is inferred from `settings`.
- If `environmentFile` names files, add them to `services.atticusd.confinement.extraReadOnlyPaths`: `ATTICUS_SERVER_CACHE_KEK_FILE`, a socket directory in `PGHOST`, `GOOGLE_APPLICATION_CREDENTIALS`, and `AWS_*_FILE` variables such as `AWS_SHARED_CREDENTIALS_FILE` or `AWS_WEB_IDENTITY_TOKEN_FILE`.
- If atticusd exports to a remote OTLP endpoint set outside `settings` and `systemd.services.atticd.environment` (for example in `environmentFile`), set `services.atticusd.restrictNetwork = false`.
- Confinement is off by default in this release. The default is planned to flip to on in a later release.

### Confinement

With `services.atticusd.confinement.enable = true`, `atticd.service` and `atticusd-atticusadm` run in an otherwise empty root and see only what their configuration needs:

- the Nix store, read-only;
- the state directory `/var/lib/atticd`;
- for `local` storage, its directory, read-write, wherever it is (also on its own filesystem; the unit waits for that mount);
- for SQLite, the database file's directory, read-write;
- for PostgreSQL over a socket, the socket directory (`?host=/run/postgresql`, or `/var/run/postgresql` for a host-less URL);
- files that `settings` names: GCS `credentials-file`, Azure `account-key-file` / `client-secret-file` / `federated-token-file`, `cache-key-encryption.kek-file` and `previous-kek-files`, and `sslrootcert` / `sslcert` / `sslkey` in a PostgreSQL URL;
- for DNS and TLS: `/etc/resolv.conf`, `/etc/hosts`, `/etc/nsswitch.conf`, `/etc/ssl/certs/ca-certificates.crt` and nscd's socket (`/run/nscd`, seen at `/var/run/nscd`, where glibc looks).

Nothing else is visible: not `/home`, `/root`, `/srv`, `/mnt`, other disks, or the rest of `/etc`. `cacheKekFile` and `environmentFile` keep working, because systemd reads them for the unit.

The paths are inferred from `services.atticusd.settings`. With `configFile`, list what the file needs in the options below.

**When you enable it:**

- `ReadWritePaths` that you set on `systemd.services.atticd.serviceConfig` keep working: the module binds them into the root. `ReadOnlyPaths` and `InaccessiblePaths` there have no effect (the module warns). List paths atticusd must read in `services.atticusd.confinement.extraReadOnlyPaths`.
- Each path is bound when atticd starts:
  - A file replaced by a rename while atticd runs (e.g. a rotated Azure `federated-token-file`) keeps its old contents for atticd: restart atticd after a rotation, or add the file's directory to `extraReadOnlyPaths`.
  - Storage remounted outside systemd (`zfs unmount`/`mount`, autofs, a manual `umount`) needs an atticd restart.
  - A PostgreSQL socket directory from a container or another service, rather than the local `services.postgresql`, needs an atticd restart when that service recreates it.
- The module does not see a database URL in `ATTICUS_SERVER_DATABASE_URL`, which atticusd uses only with a `configFile` that sets no `database.url`, nor an OTLP endpoint or OTLP certificate files that are not in `systemd.services.atticd.environment`: add their paths to `extraReadOnlyPaths`, and set `restrictNetwork = false` if they are remote.
- If you pass file paths through `environmentFile`, such as `ATTICUS_SERVER_CACHE_KEK_FILE`, `GOOGLE_APPLICATION_CREDENTIALS`, `AWS_SHARED_CREDENTIALS_FILE` or `AWS_WEB_IDENTITY_TOKEN_FILE`, add them to `services.atticusd.confinement.extraReadOnlyPaths`. The module cannot see them. A missing KEK file stops atticusd at startup; a missing GCS or AWS credentials file fails the first storage request.

`atticusd-atticusadm` also sees the directory you run it from (with symlinks resolved), read-only, unless that is `/` or contains or lies inside one of the paths above. File arguments must be inside that directory.

So that nscd stays reachable across its restarts, the module sets `RuntimeDirectoryPreserve=yes` on `nscd.service` (with `mkDefault`) while confinement is on. A restart of a local PostgreSQL restarts atticd, which then sees the new socket.

| Option | Default | Effect |
|---|---|---|
| `services.atticusd.confinement.enable` | `false` | The empty root described above. |
| `services.atticusd.confinement.extraReadOnlyPaths` | `[ ]` | More absolute paths to show read-only. Each must exist when atticd starts. For other bind forms, use `systemd.services.atticd.serviceConfig.BindReadOnlyPaths`. |
| `services.atticusd.confinement.extraReadWritePaths` | `[ ]` | More absolute paths that atticusd may write. atticd waits for their mounts. |
| `services.atticusd.restrictNetwork` | see below | `IPAddressDeny=any` + `IPAddressAllow=localhost` on both units: no IP traffic to non-loopback addresses. Unix sockets, nscd's lookups and 127.0.0.0/8 / ::1 stay reachable. |

### Network lockdown

`services.atticusd.restrictNetwork` defaults to `true` only when confinement is enabled and everything the module can see is local:

- `services.atticusd.confinement.enable` is set;
- the configuration comes from `settings`;
- storage is `local`;
- the database is SQLite, or PostgreSQL over a socket or a loopback address;
- any `OTEL_EXPORTER_OTLP_ENDPOINT` / `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` in `systemd.services.atticd.environment` is a loopback address;
- `settings.listen` is a loopback address (in `127.0.0.0/8`, or `[::1]`), so clients reach atticusd through a reverse proxy on the same host.

The filter applies to packets in both directions, so it stays off with the default `listen = "[::]:8080"`: replies to remote clients would be dropped. If you set it to `true` with a non-loopback `listen`, add your clients' networks to `systemd.services.atticd.serviceConfig.IPAddressAllow`.

Set it to `false` if `environmentFile` sends atticusd somewhere else, for example with `PGHOST` or an OTLP endpoint. Set to `true` without confinement, it adds only the IP filter.

### Google Cloud Storage credentials

`atticd.service` runs with `DynamicUser`, so it cannot read a key file that only root can read, such as a secret that
sops-nix or agenix deploys. Pass the file in with systemd credentials instead, and point `credentials-file` at the copy:

```nix
{
  services.atticusd.settings.storage = {
    type = "gcs";
    bucket = "my-atticus-bucket";
    credentials-file = "/run/credentials/atticd.service/gcs.json";
  };
  systemd.services.atticd.serviceConfig.LoadCredential = [ "gcs.json:/run/secrets/gcs.json" ];
}
```

Alternatively, leave `credentials-file` unset, and set `GOOGLE_APPLICATION_CREDENTIALS` in `services.atticusd.environmentFile` to a
path the service can read. On GCE or GKE you can rely on the instance or workload identity service account and set neither.

Never put the key file in the Nix store: the store is world-readable. `atticusd --mode check-config`, which the module runs at build
time, does not read the key file.

### Azure Blob Storage credentials

`atticd.service` runs with `DynamicUser`, so it cannot read a secret that only root can read, such as one that sops-nix or agenix
deploys. Pass the account key or client secret in with systemd credentials instead, and point the `*-file` key at the copy:

```nix
{
  services.atticusd.settings.storage = {
    type = "azure";
    account = "mystorageaccount";
    container = "attic";
    account-key-file = "/run/credentials/atticd.service/azure-account-key";
  };
  systemd.services.atticd.serviceConfig.LoadCredential = [ "azure-account-key:/run/secrets/azure-account-key" ];
}
```

For an Entra application, use `client-id`, `tenant-id` and
`client-secret-file = "/run/credentials/atticd.service/azure-client-secret"` the same way. On an Azure VM with a managed identity,
set no credential keys at all (or only `client-id` for a user-assigned identity), and nothing needs to be passed in.

Never put the key or secret in the Nix store: the store is world-readable. `atticusd --mode check-config`, which the module runs at
build time, does not read the files.

## Operations

The NixOS module installs the `atticusd-atticusadm` wrapper, which runs the `atticusadm` command as the service's user (`atticd` by default), with the service's configuration and environment file.
Use this command to [generate new tokens](CLI-atticusadm#atticusadm-make-token) to be distributed to users, for example:

```bash
sudo atticusd-atticusadm make-token --sub alice --validity '3 months' --pull 'alice-*' --push 'alice-*'
sudo atticusd-atticusadm list-tokens
sudo atticusd-atticusadm revoke-token --sub alice
```

The wrapper runs atticusadm in a transient systemd unit with the service's settings, including its state directory.
Most commands open the server's database, so on SQLite running `atticusadm` directly as another user can fail or leave files the server cannot write.
See [Token management](Admin-Guide-Token-Management) and [Cache key encryption](Admin-Guide-Cache-Key-Encryption).

The `atticd-atticadm` wrapper is still installed, but it is deprecated: it prints a warning and runs `atticusd-atticusadm`.

The service keeps the `atticd` names, so existing deployments keep their data: the systemd unit is `atticd.service`, it runs as the `atticd` user and group, and its default state lives in `/var/lib/atticd`.
Use `systemctl status atticd` and `journalctl -u atticd` to inspect it.
