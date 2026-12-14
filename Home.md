**Atticus** is a self-hostable Nix binary cache server, with local or S3-compatible storage and a SQLite or PostgreSQL database.
It supports global deduplication and garbage collection.

Atticus is a fork of [Attic](https://github.com/zhaofengli/attic) by Zhaofeng Li, and is wire-compatible with Attic servers and clients.
If you are coming from Attic, read [Migrating from Attic](Migrating-from-Attic).

Want to try it? [Start your own Atticus server](Tutorial) in 15 minutes.

```
⚙️ Pushing 5 paths to "demo" on "local" (566 already cached, 2001 in upstream)...
✅ gnvi1x7r8kl3clzx0d266wi82fgyzidv-steam-run-fhs (29.69 MiB/s)
✅ rw7bx7ak2p02ljm3z4hhpkjlr8rzg6xz-steam-fhs (30.56 MiB/s)
✅ y92f9y7qhkpcvrqhzvf6k40j6iaxddq8-0p36ammvgyr55q9w75845kw4fw1c65ln-source (19.96 MiB/s)
🕒 vscode-1.74.2        ███████████████████████████████████████  345.66 MiB (41.32 MiB/s)
🕓 zoom-5.12.9.367      ███████████████████████████              329.36 MiB (39.47 MiB/s)
```

## Start here

- [Tutorial](Tutorial): run a server, push and pull, tokens, garbage collection.
- [User Guide](User-Guide): using the `atticus` client, and using a cache from plain Nix.
- [Admin Guide](Admin-Guide): running `atticusd`, with the [server configuration reference](Admin-Guide-Configuration), [NixOS deployment](Admin-Guide-NixOS) and [reverse proxy and TLS](Admin-Guide-Reverse-Proxy).
- [Migrating from Attic](Migrating-from-Attic) and [Differences from Attic](Differences-from-Attic).
- CLI reference: [`atticus`](CLI-atticus), [`atticusd`](CLI-atticusd), [`atticusadm`](CLI-atticusadm).
- [FAQs](FAQs).

These pages describe the current `main` branch.
Releases are tagged by date (CalVer, for example `v2026.12.13`); each [release](https://github.com/matteo-pacini/atticus/releases) lists its changes and has static Linux binaries with SHA-256 checksums.
To use a release with Nix, add its tag to the flake reference: `github:matteo-pacini/atticus/v2026.12.13`.

## Goals

- **Multi-tenancy**: Create a private cache for yourself, and one for friends and co-workers. Tenants are mutually untrusting and cannot pollute the views of other caches.
- **Global deduplication**: Individual caches (tenants) are restricted views of the content-addressed NAR store and chunk store. When paths are uploaded, a mapping is created to grant the local cache access to the global NAR.
- **Managed signing**: The server signs store paths on the fly when they are fetched. The user pushing store paths does not have access to the signing key.
- **Scalability**: The API server is stateless and can be replicated; it also works well on a single machine.
- **Garbage collection**: Unused store paths can be garbage-collected in an LRU manner.
