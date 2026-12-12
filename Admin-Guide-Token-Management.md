Atticus API tokens are JSON Web Tokens signed by the server's key.
They are minted, listed and revoked with `atticusadm` (see the [`atticusadm` CLI reference](CLI-atticusadm)).
On NixOS, run every command below through the wrapper, which runs atticusadm as the server's user with the server's configuration and database:

```sh
sudo atticusd-atticusadm make-token --sub alice --validity 1y --pull prod
```

(`atticd-atticadm` still works but is deprecated.)
Elsewhere, run `atticusadm -f /path/to/server.toml …` with the same configuration as the server.

Except for `make-token --no-record` and `make-token --dump-claims`, every command opens the server's database.
atticusadm never migrates the database: if the server has not created or upgraded it yet, the command refuses to run and says so (run `atticusd --mode db-migrations` or start the server once).
It also refuses a database newer than itself; use the atticusadm that comes with the running server.

## Minting tokens: `make-token`

```
atticusadm make-token --sub <SUB> --validity <DURATION> [--pull P] [--push P] [--delete P]
                      [--create-cache P] [--configure-cache P]
                      [--configure-cache-retention P] [--destroy-cache P]
                      [--note <TEXT>] [--no-record] [--dump-claims]
```

Each token gets a random JWT ID (`jti`).
Before the token is printed, it is recorded in the database's token registry: its jti, subject, cache permissions, issuer and audiences, issue, start and expiry times, the time it was recorded, and the optional `--note` (for example `--note "CI runner 3"`).
**The token itself is never stored, nor its signature or any hash of it**: a copy of the database cannot be used to recover or test tokens.

If the token cannot be recorded (the database is unreachable, not initialised, or not migrated), `make-token` exits with an error and prints no token.

- `--no-record` mints without touching the database, for example before the server has ever run, or on a machine that only has the signing key.
  It prints a warning on stderr.
  Such a token is not shown by `list-tokens` and cannot be revoked with `--jti`; revoke it with `--sub`, `--all`, or `--token -`.
- `--dump-claims` prints the claims, including the jti, without signing or recording anything.

If you mint with a separate config file (`-f`), for example one with different `token-bound-audiences`, it must point at the server's real database, or use `--no-record`.
A config with another valid database URL records the token in that database instead.

stdout carries only the token; warnings go to stderr, so `TOKEN=$(atticusd-atticusadm make-token …)` captures just the token.

## Listing tokens: `list-tokens`

```
atticusadm list-tokens [--sub <SUB>] [--status active|expired|revoked|all] [--json]
```

Lists recorded tokens, oldest first.
The default `--status active` shows tokens that are neither expired nor revoked.

```
JTI                                   SUB    STATUS   VIA                       NOT BEFORE            EXPIRES AT            PERMISSIONS  NOTE
050983aa-caea-4e9b-b047-cb8c430b9ff8  alice  revoked  sub<2026-12-10T20:25:12Z  2026-12-10T20:25:05Z  2027-12-11T02:25:05Z  dev-*:r,w    laptop
c65b841c-79ec-4b07-9958-79adcd2b0b08  bob    active   -                         2026-12-10T20:25:08Z  2027-12-11T02:25:08Z  prod:r       -
```

- **STATUS** is `revoked` if a revocation applies, else `expired` once the token has expired, else `active`.
  It is computed with the same rule the server uses to reject tokens.
  A token revoked by subject or all tokens stays `revoked` after it expires; one revoked by its jti shows as `expired` once that revocation is pruned, by the first garbage collection more than a day after the token expires.
- **VIA** names the revocation: `jti` (this token), `sub<T` (every token of the subject issued before T) or `all<T` (every token issued before T).
- **PERMISSIONS** abbreviates each cache pattern's rights: `r` pull, `w` push, `d` delete, `cc` create cache, `cr` configure cache, `cq` configure retention/quota, `cd` destroy cache.
- `--json` prints an array with every recorded field (times in unix seconds, the permission map exactly as in the token); the note about unlisted tokens then goes to stderr, so stdout stays valid JSON.

### Tokens that are not listed

The registry only knows tokens recorded by `make-token`.
Not listed are:

- tokens minted before the registry existed (the closing note gives the time it was created);
- tokens minted with `--no-record`;
- the root token printed when the server first started;
- tokens signed by anything else that holds the signing key.

Revoking by subject (`--sub`) or all tokens (`--all`) still covers all of them.
If you hold such a token and it has a jti, `revoke-token --token -` revokes it alone.

## Revoking tokens: `revoke-token`

```
atticusadm revoke-token (--jti <ID|PREFIX> | --sub <SUB> | --all | --token <JWT|->)
                        [--before <RFC3339>] [--reason <TEXT>] [--dry-run]
```

A revoked token is treated exactly like no token: public caches stay readable, private ones are refused.
Running servers apply a revocation within about 10 seconds.

- `--jti <ID|PREFIX>` revokes one recorded token, given its JWT ID from `list-tokens` or a unique prefix of at least 8 characters (`revoke-token --jti 050983aa`).
  An ambiguous or unknown prefix is refused, and an expired token needs no revocation.
  The revocation lasts until the token expires.
- `--sub <SUB>` revokes every token of a subject issued up to now; `--all` revokes every token issued up to now, **including the root token**.
  Tokens minted after the command returns are not affected, so you can re-issue right away:

  ```sh
  atticusadm revoke-token --sub alice --reason "laptop stolen"
  atticusadm make-token --sub alice --validity 1y --pull prod
  ```

  The output says how many recorded active tokens were revoked; tokens that are not recorded may be revoked too.
  `--before T` revokes only tokens issued before T (at most one second in the future).
- `--token -` reads a token on stdin (keeping it out of shell history) and revokes it by its jti, for tokens that are not recorded.
  The token must be valid for this server; an expired token needs no revocation.
- `--dry-run` shows the stored and the resulting revocation, and the number of recorded tokens it would revoke, without writing anything.

## Undoing a revocation: `unrevoke-token`

```
atticusadm unrevoke-token (--sub <SUB> | --all | --jti <ID>) [--dry-run]
```

Deletes a revocation, for example after a mistaken `--all`.
`--jti` takes the full JWT ID.

## Listing revocations: `list-revocations`

```
atticusadm list-revocations
```

Prints every stored revocation: its scope (`all`, `sub` or `jti`), target, cutoff, expiry, when it was written and its reason.

A revocation of a single token (`jti`) is only needed until the token expires.
Garbage collection deletes it on its first run more than a day after the token expired; the day of margin covers clock skew between hosts.
Until then it stays stored, so `list-tokens` keeps showing the token as `revoked`; after that, the token shows as `expired`.
With periodic garbage collection disabled (`interval = "0s"` under `[garbage-collection]`), these revocations are kept until `atticusd --mode garbage-collector-once` runs.
Subject and all-token revocations are never pruned: they stay until unrevoked.
