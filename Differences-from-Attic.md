Atticus is a fork of [Attic](https://github.com/zhaofengli/attic).
It speaks the same protocol, so Atticus clients work with Attic servers and Attic clients work with Atticus servers.

This page summarises, by theme, what Atticus does differently from Attic and why.
For the steps to move an existing setup over, see [Migrating from Attic](Migrating-from-Attic).
Entries marked *(pending)* are not merged yet; see [Pending](#pending) at the end.

## Naming and compatibility

The programs are called `atticus` (client), `atticusd` (server) and `atticusadm` (admin tool), so the fork can be told apart from Attic.
Configuration paths, environment variables, flake attributes and NixOS options have new names too, but the old ones keep working with a deprecation warning, so existing setups can migrate at their own pace.
The binaries are the exception: the old names are no longer installed.

What other software depends on is unchanged on purpose: the API, the HTTP headers and the token format.
Existing tokens stay valid, and Atticus and Attic clients and servers can be mixed freely.

The database is upgraded in place: Atticus adds to Attic's schema and keeps all existing data.
The upgrade is one-way, though.
Once Atticus has upgraded a database, Attic can no longer run its own database migrations on it, so an Attic server in its default mode fails to start.
Back up the database before switching if you may want to go back.

## Security and cryptography

- Every client build, including the client-only package, offers a post-quantum hybrid key exchange first on HTTPS connections; in Attic, only the combined package did.
  The server offers it too on TLS connections to PostgreSQL.
- The main TLS library is updated to fix several security advisories.
- The client trusts the same CA bundle as Nix when `NIX_SSL_CERT_FILE` is set, and refuses to connect if that bundle is unusable rather than falling back to the system store.
- **Tokens.** HS256 by default; RS256 as in Attic, but deprecated (a start-up warning now, refusal in a later version); additionally post-quantum ML-DSA-44 (RFC 9964), for setups in which a separate party must verify tokens without being able to mint them.
  The algorithm is configured with `token-algorithm`; Attic's `token-*-base64` keys still work.
  Several verification keys can be accepted at once (`jwt.also-verify` entries), for gradual key rotation, such as moving off RS256.
  `atticusadm generate-jwt-key` makes HS256 and ML-DSA-44 keys, and `atticusadm show-jwt-public-key` prints the public key of a configured key.
  Atticus refuses RS256 keys outside 2048-4096 bits or with a public exponent other than 65537, and HS256 secrets shorter than 12 bytes, and warns about HS256 secrets under 32 bytes; upstream attic accepts any of these.
  The limits follow the JWT library Atticus uses, a pure-Rust build without the RSA timing issue (RUSTSEC-2023-0071) in older versions, and they make a weak key fail at startup with instructions instead of at request time.
  See [JWT signing](Admin-Guide-Configuration#jwt-signing) and [Moving off RS256](Admin-Guide-Configuration#moving-off-rs256).
- Cache signing keys are kept out of debug output and wiped from memory when no longer needed.
- **Cache signing keys can be encrypted at rest**, under a 256-bit key encryption key set in a `[cache-key-encryption]` table, the variables `ATTICUS_SERVER_CACHE_KEK_BASE64` / `ATTICUS_SERVER_CACHE_KEK_FILE` or the systemd credentials `atticus-cache-kek` / `atticus-cache-kek-previous-*`.
  With one configured, the server encrypts every key it creates or regenerates, and `atticusadm cache-keys` encrypts existing keys, rotates the key encryption key and can go back to unencrypted keys.
  Upstream attic stores these keys only in plaintext in the database.
  Without a key encryption key, Atticus warns at startup that unencrypted keys will be refused in a future version.
  The NixOS module adds `services.atticusd.cacheKekFile`, `previousCacheKekFiles` and `allowPlaintextKeys`, and passes the keys to the server and to `atticusd-atticusadm` as systemd credentials.
  See [Cache key encryption](Admin-Guide-Cache-Key-Encryption).
- New tokens record when they were issued, in preparation for token revocation.
- **Token registry and revocation.** `atticusadm make-token` gives each token a random `jti` and records it in the database (subject, permissions, issuer and audiences, times, an optional note), never the token itself, its signature or a hash of it.
  It therefore needs the server's database, unless `--no-record` is given.
  New subcommands `list-tokens`, `revoke-token`, `unrevoke-token` and `list-revocations` list and revoke tokens, by subject, by JWT ID or all at once; a revoked token is treated as no token, and running servers apply a revocation within about 10 seconds, with no restart.
  Upstream attic can only invalidate tokens by rotating the signing secret.
  Garbage collection deletes a single token's revocation a day after the token expires; subject and all-token revocations stay until unrevoked.
  See [Token management](Admin-Guide-Token-Management).
- A client without pull permission on a private cache gets the same answer whether or not a store path, or the cache itself, exists, so it can no longer probe which paths the cache holds.
  In Attic it got `401` for a path the cache held and `404` for one it did not.
  Now a client that may not see the cache gets `401`, one that may see it but not pull gets `403`, and a client allowed to pull gets `200` or `404` as before.
- The server rejects uploads whose path information would corrupt the narinfo it serves, such as a store path, deriver or reference containing a newline or another control character, or a store path that does not match the hash being uploaded.
  In Attic these fields were stored unchecked and written verbatim into the signed narinfo. Pushes from `atticus push` are unaffected.
- **Uploads are authorised before the server reads them.** A push without a token is refused with `401`, and a push with a token that grants push on no cache with `403`, before any of the upload is read; the full per-cache permission check still runs once the upload information is read, and deduplication reads at most the declared NAR size.
  In Attic the server read the upload information, up to 1 MiB of the request body, before checking permissions, for any client, anonymous included, and hashed the whole request body when it deduplicated a NAR, however much the client sent.
  An anonymous push to a public cache now gets `401` instead of `403`; pushes with a valid push token work as before.
- A narinfo or NAR request with an invalid store path hash in its URL gets `400 Bad Request`, with `"error": "InvalidStorePathHash"` in the JSON body, and is not logged as a server error.
  In Attic it got `500 Internal Server Error` and an error in the server log, so any client could fill the log with its own bad input.

## Configuration

Atticus checks configuration files more strictly than Attic, so a mistake shows up when the file is loaded instead of as a setting that silently has no effect.
The client and the server follow the same rule:

- A value that cannot work is an error: a wrong type or value, or a missing required setting.
  For example, a client server entry whose token has the wrong type is refused, where Attic loaded it as an unauthenticated server.
  A server with no token-signing key or database URL, in the file or the environment, stops with a configuration error instead of crashing.
- A key that Atticus does not recognise, such as a misspelt one, is ignored with a warning that names the key and the file, and loading continues.
  A future version will refuse such keys.
  This covers the client's whole file and the server's nested sections; unknown top-level server keys were already refused, and still are.

The server's `api-endpoint` and `substituter-endpoint` get a trailing slash if they lack one, so an endpoint written without it no longer produces broken URLs.

- **Database pool settings.** `[database]` takes `max-connections` and `acquire-timeout`, so a PostgreSQL deployment with many concurrent pushes can size its connection pool.
  Attic always uses the driver defaults (10 connections, 30 s). SQLite stays at one connection, and a larger value is rejected.
  See [Database](Admin-Guide-Configuration#database).

## Storage and garbage collection

- **brotli compression is deprecated.**
  Attic stored a NAR above the chunking threshold as independently compressed chunks and served them joined end to end; joined zstd or xz streams are valid, joined brotli streams are not.
  So Nix could not fetch such NARs: `nix store dump-path` silently returned only the first chunk, substitution failed with "NAR … is incomplete", and `nix copy` failed.
  With brotli, Atticus no longer chunks new uploads, so each NAR stays one valid brotli stream (NARs that share content no longer share chunks).
  NARs already stored as several brotli chunks are served uncompressed, with `Compression: none` in their narinfo; nothing is migrated, and hashes, sizes and signatures stay valid.
  At startup `atticusd` warns: `warning: compression type "brotli" is deprecated and will be refused in a future version; it disables chunking. Use "zstd" instead`.
  Switch to `compression.type = "zstd"`; existing brotli objects stay readable.
- **Very large retention periods keep everything.**
  In Attic, a `default-retention-period` of about 68 years or more overflowed, and garbage collection then deleted every object in caches without their own period.
  Exactly 2³² seconds silently turned garbage collection off.
  In Atticus, any period means "keep objects for that long"; a period too large to represent keeps everything.
- **Interrupted uploads are cleaned up.** In Attic, a NAR or chunk whose upload was cut short by a crash or restart stayed in the database and in storage forever.
  Atticus's garbage collection deletes them once they have shown no sign of life for 24 hours; uploads still running refresh theirs and are never collected.
- The S3 backend no longer probes EC2 instance metadata for the region, which slowed startup and cross-region downloads off EC2.
  Set `region` in the S3 configuration, as before.
  Instance-role credentials still work: without `[storage.credentials]`, the metadata service remains the last source of the AWS credential chain.
- **Native Google Cloud Storage.** Atticus can store data in GCS through the GCS API (`type = "gcs"`), authenticating with a service
  account key or Application Default Credentials. Upstream attic reaches GCS only through its S3-interoperability API with HMAC keys.
  Database rows that point at GCS data cannot be read by upstream attic or by older Atticus.
- **S3 behind a private address.** Atticus can presign S3 download URLs for a separate `public-endpoint`, or stream S3
  downloads through the server (`prefer-stream`) instead of redirecting. Upstream attic always redirects clients to the
  endpoint it uses itself, so clients that cannot reach that endpoint cannot download.
- **Native Azure Blob Storage.** Atticus can store data in an Azure Blob Storage container (`type = "azure"`), authenticating with an
  account key, a managed identity, workload identity or an Entra application, and redirects downloads to short-lived SAS URLs.
  Upstream attic has no Azure support. Database rows that point at Azure data cannot be read by upstream attic or by older Atticus.
- **A newer local storage layout is refused.** The local storage directory's `VERSION` file records its on-disk layout.
  In Attic, any version other than 0 was accepted and overwritten with 1, so an older server started on a directory written by a newer one silently downgraded the marker and used a layout it did not understand.
  In Atticus, a layout version newer than the server supports stops startup with a storage error naming the directory and both versions, and `VERSION` is left as it is.
  If you see this error, run the newer server version that wrote the directory, or restore the directory from a backup made for this version.
- **Pinning.** `atticus pin` / `atticus unpin` keep a store path and its closure from garbage collection.
  It is based on upstream attic PR https://github.com/zhaofengli/attic/pull/227 (unmerged), and its HTTP routes and JSON shapes match that PR. The differences:
  a pin keeps the closure of the path as recorded when it is pinned, not only the path itself (after Yaroslav Bolyukin's follow-up design);
  pointing an existing pin at another path needs the `delete` permission;
  the CLI is `atticus pin` / `atticus unpin` / `atticus pin --list` rather than `pin create/destroy/list/get`.
  See [Pinning paths](User-Guide#pinning-paths).
- **Narinfo files include `System`.** In Attic, the server dropped the system that the client sent with each path, so served narinfo files never had a `System:` line.
  In Atticus, paths uploaded from now on keep their system, and their narinfo includes it, for example `System: x86_64-linux`.
  Paths uploaded earlier have no stored system; they get one when they are pushed again.
  Like the other uploaded fields, a system containing a control character is rejected with `400`.

## Performance and reliability

- Garbage collection and deduplication use database indexes that Attic lacks, so they stay fast on large caches.
  On PostgreSQL, writes are blocked while the indexes are built, which can take a while on a large cache.
- Downloads no longer write to the database every time; an object's last-access time is updated at most once a minute, which is plenty for retention periods measured in days.
  This removes download stalls on SQLite.
- The server no longer hits intermittent "database is locked" errors on SQLite at startup.
- PostgreSQL peer authentication works again for database URLs without a user name.
- The server recognises HTTPS behind reverse proxies that send the forwarded protocol in upper case.

## Observability

The server can export traces to an OpenTelemetry collector over OTLP/HTTP, configured with the standard `OTEL_*` environment variables and off unless an endpoint is set; Attic has no telemetry export.
Spans are named after route templates rather than request paths, and no header, query string or body is exported.
See [Observability](Admin-Guide-Observability).
Log lines can be written as JSON, one object per line, with `ATTICUS_LOG_FORMAT=json`; Attic writes text only.
See [Observability](Admin-Guide-Observability#log-format).

## Client behaviour

- Server endpoints with a path prefix, such as `https://example.com/cache`, work, with or without a trailing slash.
- `atticus cache configure` leaves a cache's retention period alone unless you ask to change it with `--retention-period` or `--reset-retention-period`, and only those flags need the retention permission.
  In Attic, any change, such as `--public`, reset a custom retention period to the global default.
- `atticus login` and `atticus use` can no longer leave the netrc file empty.
- **`atticus use` keeps the rest of your Nix netrc.** It edits `~/.config/nix/netrc` in place, preserving other entries, comments and `macdef` macros: it only sets the password for the cache's host, or adds an entry for it before `default`.
  The file is replaced atomically, a symlinked netrc stays a symlink, and a read-only netrc is left alone with an error.
  In Attic, `attic use` rewrote the whole netrc from what it understood: it rejected comments before the first entry, turned comments and `macdef` macros into credentials, could move `default` in front of other entries, and turned a stray `machine` keyword into `default`.
  Nothing needs doing; if `attic use` changed your netrc before, check it once for entries it may have altered.
- **A stable default server.** With several servers in the client configuration and no `default-server`, a cache named without its server (`atticus push mycache …`) goes to the first server by name every time, and `atticus` warns that `default-server` should be set; a future version will make this an error.
  In Attic it went to whichever server came first in a randomly ordered map, which could differ from run to run.
  With a single server, it is used as before, and `atticus login` sets a default for the first server you add.
  If you see the warning, set `default-server` in `~/.config/atticus/config.toml`, or name the server as `<server>:<cache>`.
- **Retention periods longer than 136 years are rejected.** `atticus cache configure --retention-period` with a period longer than 4294967295 seconds, such as `200y`, is an error, and nothing is changed.
  In Attic it was silently truncated, and the cache got a much shorter retention period.
  To keep objects indefinitely, configure no retention period.
- **Nix 2.35 as root.** When the atticus client runs as root and opens the local store directly, it enters a private mount namespace first, as the `nix` CLI does. Nix 2.35 refuses to make a read-only `/nix/store` writable otherwise, so upstream attic fails as root on NixOS with Nix 2.35.
- `atticus push` rejects a store path whose name contains a comma, as Nix does: names may only contain `A-Za-z0-9` and `+-._?=`.
  In Attic, the name check wrongly allowed `,`. A real Nix store cannot contain such a path.
- `atticus cache list` lists the caches a server lets you see (public ones, plus those your token has any permission on), and `atticus server list` lists the servers you have logged into.
- `atticus push` and `atticus watch-store` can also push derivers and build-time outputs (`--include-derivers`, `--include-outputs`), so a CI cache can serve `nix build` of a derivation; Attic lacks these flags.
- The client can take its server from `ATTICUS_ENDPOINT` and `ATTICUS_TOKEN` or `ATTICUS_TOKEN_FILE`, with no `login` and no configuration file, for CI. Attic reads no such variables.
- Tokens are trimmed, and a token that cannot be sent in an HTTP header, such as one containing a line break, is an error naming the server rather than a crash.
- `atticus use` refuses to write a token of 4096 bytes or more into Nix's netrc, which libcurl would silently ignore, leaving a private cache looking empty; `--allow-long-token` overrides it, and `atticusadm make-token` warns about such a token.
  Attic writes it unchecked.
  See [Enabling a cache](User-Guide#enabling-a-cache).

## NixOS

The module is `services.atticusd`, and the old `services.atticd` options and module paths still work with a warning.
The systemd unit, state directory, user and group keep the `atticd` name, because they hold existing data.
The admin wrapper `atticusd-atticusadm` runs with the service's user and state directory, so it can open the server's database.
With a local PostgreSQL database, the server starts only once its database user and database exist, so the first boot no longer fails and restarts.
Atticus warns that a Nix path literal for `environmentFile` (or the old `credentialsFile`) is deprecated, because inside a flake it points into the world-readable Nix store; Attic accepts it silently.
Atticus also warns when S3 keys are set in `settings.storage.credentials`, which puts them in the world-readable Nix store, and points to `environmentFile`; a future release will refuse them.
With one option, `confinement.enable`, the module runs atticusd and its admin wrapper in an empty root that shows only the Nix store, the state, storage and database paths, and the files DNS and TLS need; when everything is local and atticusd listens on loopback, it also blocks IP traffic to every non-loopback address.
Upstream's module limits only what the service can write.
Confinement is off by default for now, and planned to become the default.
See [Confinement](Admin-Guide-NixOS#confinement).

## Platforms and building

Atticus supports Linux on x86_64 and aarch64, and macOS on aarch64.
riscv64 Linux packages are also provided cross-compiled from x86_64 Linux, since there is no hosted riscv64 builder or binary cache, so a native build would bootstrap the whole toolchain.
wasm32 and Intel macOS are no longer supported: nothing used the former, and nixpkgs has stopped building packages for the latter.

**Static binaries (Linux).** `nix build .#atticus-client-static` (or `.#atticus-server-static`, `.#atticus-static`) produces fully static musl binaries for x86_64-linux and aarch64-linux that don't depend on the host's libc or Nix installation.
The static client still talks to the local nix-daemon.
By design, the static client is not position-independent, so it has no ASLR: the static libstdc++ that libnixstore needs is not PIC.
Static builds are not available on macOS: Apple doesn't support statically linked executables, and nixpkgs doesn't build its static package set on Darwin.

**Releases.** Atticus is released as date-tagged versions (CalVer, such as `v2026.12.13`), so a flake input or `nix shell` can pin a tested state instead of following `main`.
Each [GitHub release](https://github.com/matteo-pacini/atticus/releases) has its notes and the static client and server for x86_64-linux and aarch64-linux, with SHA-256 checksums.
The crates' own version numbers stay at 0.1.0.

**Nix 2.34 or newer.** Atticus links against libnixstore: building it needs the Nix development libraries (`nix-store` and `nix-main` via pkg-config), version 2.34 or newer, and a C++23 compiler; the flake's dev shell provides both.
Upstream attic accepts Nix 2.24.
Every maintained NixOS release ships Nix 2.34 or newer.
Atticus is tested against 2.34 and against the Nix of nixpkgs-unstable (2.35).

**Minimum supported Rust version: 1.99.** Atticus builds with the Rust toolchain of nixpkgs-unstable. The MSRV is never above that toolchain's rustc and is raised only when the code needs a newer Rust. It is declared but not tested in CI.
Building with an older toolchain fails early with a clear error, instead of with confusing compile errors.
The flake's option to build with a custom Rust toolchain works, including for the static and cross-compiled packages.

## Pending

Entries marked *(pending)* or *(pending #N)* describe fixes that are finished and tested but not yet merged into Atticus.
The *(pending)* marks are removed when their pull requests merge.
Details may change slightly in review.

---

For the individual changes, see the [repository history](https://github.com/matteo-pacini/atticus/commits/main).
