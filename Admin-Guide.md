This section describes how to set up and run an Atticus server.
For a quick start, read the [Tutorial](Tutorial).

- **[Server configuration](Admin-Guide-Configuration)** - Every `server.toml` setting, with defaults and environment variables
- **[Deploying to NixOS](Admin-Guide-NixOS)** - Deploying to a NixOS machine with the `services.atticusd` module
- **[Reverse proxy and TLS](Admin-Guide-Reverse-Proxy)** - Serving Atticus over HTTPS, and protecting the database connection
- **[Chunking](Admin-Guide-Chunking)** - Configuring content-defined chunking for data deduplication
- **[Observability](Admin-Guide-Observability)** - Exporting traces to an OpenTelemetry collector over OTLP/HTTP
- **[Token management](Admin-Guide-Token-Management)** - Minting, listing and revoking API tokens with `atticusadm`
- **[Cache key encryption](Admin-Guide-Cache-Key-Encryption)** - Encrypting the cache signing keys in the database, and managing them with `atticusadm cache-keys`

## Overview

An Atticus deployment has three parts:

- **`atticusd`**, the server.
  It speaks plain HTTP, so put it behind a reverse proxy that terminates TLS.
- **A database**, SQLite or PostgreSQL.
  It holds caches, their signing keys and the metadata of every object.
- **Storage**, a local directory or an S3-compatible bucket.
  It holds the deduplicated, compressed chunks.

Clients authenticate with JWTs signed by the server's key.
Create them with `atticusadm make-token` (see the [`atticusadm` CLI reference](CLI-atticusadm#atticusadm-make-token)), which reads the same `server.toml` as `atticusd`.
To list and revoke them, see [Token management](Admin-Guide-Token-Management).

## Server modes

`atticusd --mode` selects what the process does:

| Mode | Does | Replicable |
|---|---|---|
| `monolithic` (default) | Runs migrations, the API server and periodic garbage collection. On a first run without configuration, creates one. | No |
| `api-server` | Serves the API and the binary caches. Stateless. | Yes |
| `garbage-collector` | Runs garbage collection periodically. | No: run one |
| `db-migrations` | Runs the database migrations, then exits. | - |
| `garbage-collector-once` | Runs garbage collection once, then exits. | - |
| `check-config` | Checks the configuration, then exits. | - |

A single machine can run `monolithic`.
To scale out, run `db-migrations` on each upgrade, any number of `api-server` instances behind a load balancer, and one `garbage-collector`, all with the same configuration, a shared PostgreSQL database and S3 storage.

## Production checklist

- Put `atticusd` behind HTTPS, and set `allowed-hosts` and `api-endpoint` ([Reverse proxy and TLS](Admin-Guide-Reverse-Proxy)).
- Use PostgreSQL, and back it up: the cache signing keys live in the database.
- Encrypt the cache signing keys with a key encryption key kept apart from the database and its backups ([Cache key encryption](Admin-Guide-Cache-Key-Encryption)).
- Use an HS256 secret of at least 32 random bytes (or, for split issuer/verifier setups, an ML-DSA-44 key from `atticusadm generate-jwt-key --algorithm ml-dsa-44`), kept out of the Nix store and out of version control ([JWT signing](Admin-Guide-Configuration#jwt-signing)).
- Set a garbage-collection policy ([Garbage collection](Admin-Guide-Configuration#garbage-collection)).
- Validate the configuration with `atticusd --mode check-config` before deploying.
