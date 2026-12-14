Every cache has a signing key, which the server keeps in the database and uses to sign the narinfo files it serves.
Atticus can store these keys encrypted, under a key encryption key (KEK) that is kept outside the database.
Without a KEK, the keys are stored unencrypted, as in Attic.

Clients that ran `atticus use` trust a cache's public key, so whoever holds its signing key can sign store paths that those clients will install.

**What encryption protects:** database dumps and backups, read access to the database (DBAs, read-only credentials, replicas, managed-database providers), and database traffic, for data written after you encrypt the keys and scrub the old values (see **Old values on disk** below).

**What it does not protect:** a compromised atticusd host or process, which holds the KEK, and anyone with write access to the database, who can change what the server signs.

## Configuring the key

A KEK is the standard base64 encoding of exactly 32 random bytes.
Surrounding whitespace and a trailing newline are ignored; anything else is an error.
Generate one with:

```console
$ (umask 077; openssl rand -base64 32 > /run/keys/atticus-cache-kek)
```

Keep the KEK apart from the database and its backups: whoever has both can decrypt the keys.
Without the KEK, the encrypted keys are lost, and every client that trusts a cache's public key needs a new one. So:

- Back up each KEK, or escrow it, somewhere other than the database backups. A backup that holds both protects nothing.
- Keep a retired KEK for as long as you keep database backups made while it was in use. Restoring such a backup needs it.
- After a restore, run `atticusadm cache-keys status`. It names every key id the server does not know.

The server knows one **current** KEK, which encrypts and decrypts, and any number of **previous** KEKs, which only decrypt.
A server with only previous KEKs is decrypt-only: it reads encrypted keys and stores new keys unencrypted.

Each role can be set in exactly one place.
Setting the same role in two places is a startup error that names both.
The current KEK and the previous KEKs may come from different places.

| Role | Where it can be set |
|---|---|
| Current | `kek-file` or `kek-base64` in `[cache-key-encryption]`; the environment variable `ATTICUS_SERVER_CACHE_KEK_BASE64` (the key) or `ATTICUS_SERVER_CACHE_KEK_FILE` (a file holding it); the systemd credential `atticus-cache-kek` |
| Previous | `previous-kek-files` in `[cache-key-encryption]`; the systemd credentials `atticus-cache-kek-previous-*` |

Environment variables set to the empty string count as unset.
systemd credentials are found through `$CREDENTIALS_DIRECTORY`, as set by `LoadCredential=`.

```toml
[cache-key-encryption]
# File holding the current KEK. Must be an absolute path.
kek-file = "/run/keys/atticus-cache-kek"

# The current KEK inline. Do not use this if others can read the
# configuration file (for example, in the Nix store). Set at most one of
# kek-file and kek-base64.
#kek-base64 = ""

# Files holding previous KEKs. Absolute paths.
previous-kek-files = []

# Refuse cache signing keys that are stored unencrypted.
# Requires a current KEK. Default: false.
require-encrypted = false

# Acknowledge that keys are stored unencrypted when no KEK is configured,
# which silences the startup warning. Default: false.
allow-plaintext = false
```

The table is strict: an unknown key is an error.

`atticusd --mode check-config` checks only the shape of the table: that `kek-file` and `kek-base64` are not both set, that every path is absolute, and that an inline `kek-base64` is 32 bytes.
It reads no key file and ignores the environment and credentials, so it works where the keys are not available, such as in a Nix build.
The server reads and checks the keys themselves when it starts.

## NixOS

Point `services.atticusd.cacheKekFile` at the KEK.
The module passes it to `atticd.service`, and to the `atticusd-atticusadm` wrapper, as the systemd credential `atticus-cache-kek`.
systemd reads the file as root, so it can be owned by root with mode 0400, as secret managers create them.

With agenix:

```nix
{ config, ... }:
{
  age.secrets.atticus-cache-kek.file = ./secrets/atticus-cache-kek.age;

  services.atticusd.cacheKekFile = config.age.secrets.atticus-cache-kek.path;
}
```

With sops-nix:

```nix
{ config, ... }:
{
  sops.secrets.atticus-cache-kek = { };

  services.atticusd.cacheKekFile = config.sops.secrets.atticus-cache-kek.path;
}
```

| Option | Meaning |
|---|---|
| `cacheKekFile` | The current KEK: encrypts and decrypts. An absolute path outside the Nix store, or `null` (the default). |
| `previousCacheKekFiles` | Previous KEKs: decrypt only. A list of such paths. Each one is passed as the credential `atticus-cache-kek-previous-<index>`, counting from 0. |
| `allowPlaintextKeys` | Keep the keys unencrypted and silence the warnings. Sets `cache-key-encryption.allow-plaintext`, so it has no effect with `configFile`. Default `false`. |

`cacheKekFile = ./kek` is an evaluation error: a path literal would copy the KEK into the world-readable Nix store.
Use a string such as `"/run/agenix/atticus-cache-kek"`.
Keep the KEK out of `services.atticusd.settings` too, which ends up in the Nix store.
Setting `ATTICUS_SERVER_CACHE_KEK_BASE64` in `services.atticusd.environmentFile` also works.

While neither `cacheKekFile` nor a KEK in `settings` is set and `allowPlaintextKeys` is false, the module prints an evaluation warning: the keys are stored unencrypted, and a future version of atticusd will refuse them.

On NixOS, run the admin commands as `atticusd-atticusadm cache-keys …`.
The wrapper runs atticusadm in a transient unit with the same credentials as the server.

## Other systems

With systemd, prefer credentials:

```ini
[Service]
LoadCredential=atticus-cache-kek:/etc/atticus/cache-kek
LoadCredential=atticus-cache-kek-previous-1:/etc/atticus/cache-kek-2025
```

Give the unit that runs `atticusadm cache-keys` the same credentials, or the same configuration or environment.

### Keeping the KEK off disk snapshots

A KEK file on the same disk as an SQLite database ends up in the same snapshots and image backups.
systemd can keep it encrypted at rest with `LoadCredentialEncrypted=` instead of `LoadCredential=`.
Encrypt it with the TPM2 key, so that only this machine can decrypt it:

```sh
systemd-creds encrypt --with-key=tpm2 --name=atticus-cache-kek \
  atticus-cache-kek /etc/credstore.encrypted/atticus-cache-kek
shred -u atticus-cache-kek   # after backing it up elsewhere
```

```ini
[Service]
LoadCredentialEncrypted=atticus-cache-kek:/etc/credstore.encrypted/atticus-cache-kek
```

`--name` must equal the credential id.
`--with-key=host+tpm2` also binds it to this installation; `--with-key=host` alone uses a key stored in `/var/lib/systemd/credential.secret`, which is on the same disk and so does not help against disk snapshots.
The server sees the decrypted key under `$CREDENTIALS_DIRECTORY` as usual.
The NixOS module does not expose `LoadCredentialEncrypted=`.

## What the server does

With a current KEK, the server encrypts the signing key of every cache it creates, and every key set with `atticus cache configure --regenerate-keypair` or a new keypair.
Keys stored earlier stay unencrypted until you run `atticusadm cache-keys encrypt` (see below).
Unencrypted and encrypted keys can coexist: the server reads both, unless `require-encrypted` is set.

Only the API server reads the keys.
The `api-server` and default `monolithic` modes load the KEKs when they start; the monolithic mode loads them before running migrations, so a bad KEK configuration stops it before it migrates.
The `garbage-collector`, `garbage-collector-once` and `db-migrations` modes never read the KEK.

Before it starts listening, the API server (`--mode api-server`, or the monolithic mode, after migrations) checks the stored keys and prints what it finds on stderr:

| Situation | Result |
|---|---|
| No KEK configured | Warning: keys are stored unencrypted and will be refused in a future version. Set `allow-plaintext = true` to acknowledge it and silence the warning. The database is not opened. |
| Only previous KEKs (decrypt-only) | Warning: new keys are stored unencrypted. |
| A current KEK, and live caches with unencrypted keys | Warning naming the count and `atticusadm cache-keys encrypt`. |
| `require-encrypted = true`, and live caches with unencrypted keys | The server refuses to start. Run `atticusadm cache-keys encrypt` first. |
| A live cache's key is encrypted with a KEK that is not configured | The server refuses to start, naming the key ids. |
| A key does not decrypt with the KEK it names (a tampered or moved row) | An error naming the cache. The server starts, and only that cache fails. |
| Any of these on a soft-deleted cache | A warning only. |
| The database cannot be reached | A warning; the check is skipped. |

The check of the stored keys runs only when a KEK, current or previous, is configured.
A server with no KEK at all does not look at the keys, so if the database holds encrypted keys, it starts, and requests for those caches fail.
Check with `atticusadm cache-keys status`.

When a cache's key cannot be used, its narinfo and cache-config requests fail with HTTP 500 and the generic "internal error" message.
The server log names the cache, the key id and the reason.
Other caches are not affected.

## Managing the stored keys: `atticusadm cache-keys`

`atticusadm cache-keys` reports and converts the cache signing keys stored in the database.
It uses the same KEKs as `atticusd`, from the same places.
On NixOS, run it as `atticusd-atticusadm cache-keys …`.
Like the token commands, it refuses a database with pending or unknown migrations.

| Command | What it does |
|---|---|
| `status` | Prints a table of keys by form (plaintext, or encrypted per key id, marked `current`, `previous` or `unknown`), counting live and soft-deleted caches separately. Exits non-zero if any key cannot be opened, for example because its KEK is not configured. Suggests `require-encrypted` once no live key is unencrypted. |
| `encrypt` | Encrypts unencrypted keys with the current KEK. |
| `rewrap` | Re-encrypts keys encrypted with a previous KEK under the current KEK. |
| `decrypt --yes-store-plaintext` | Stores every key unencrypted again. Runs only when previous KEKs are configured and no current one is; without the flag it refuses. |

The writers take `--dry-run`, which checks everything and writes nothing, and `--no-vacuum` (see below).
They handle soft-deleted caches too, change one row at a time and verify each one, so they are safe to re-run, to interrupt and to run while servers are up.
No command ever prints a secret key.

**Old values on disk.** Rewriting a row does not erase its old value.
On SQLite the commands overwrite freed space and `VACUUM` the database at the end.
`--no-vacuum` skips the `VACUUM`, for example on a large database, and old values may then remain in the file.
On PostgreSQL, run `VACUUM FULL cache` afterwards.
Neither database scrubs WAL archives, backups, snapshots or replicas made before the run.
Treat any key that was ever in one of those as leaked.
If they may have left your control, rotate the affected cache keys themselves (`atticus cache configure <cache> --regenerate-keypair`); clients then need the new public key (`atticus use` again).

### Enabling encryption

1. Configure the new KEK as a *previous* key on every server (`previousCacheKekFiles` on NixOS) and restart. Servers can now read encrypted keys and keep writing unencrypted ones.
2. Make it the *current* key on every server (`cacheKekFile`) and restart.
3. Run `atticusadm cache-keys encrypt`.
4. Run `atticusadm cache-keys status`. Once no live key is unencrypted, scrub the old values (see **Old values on disk**) and consider [`require-encrypted`](#refusing-unencrypted-keys).

With a single server, steps 1 and 2 can be done at once.

### Rotating the KEK

1. Add the new KEK as a previous key everywhere and restart.
2. Make it current, move the old one to the previous keys, and restart.
3. Run `atticusadm cache-keys rewrap`, then `atticusadm cache-keys status`. The old key id must be gone.
4. Remove the old KEK. Keep a copy for as long as you keep database backups made under it.

### Going back to unencrypted keys

Do this before downgrading to a version without key encryption.

1. On every server, move the current KEK to the previous keys, leave no current key, and restart.
2. Run `atticusadm cache-keys decrypt --yes-store-plaintext`.
3. Install the older version.

`decrypt` refuses to run while a current KEK is configured, and prints these steps: while servers have a current KEK, they keep encrypting new and regenerated keys.

## Refusing unencrypted keys

```toml
[cache-key-encryption]
require-encrypted = true
```

With `require-encrypted`, the server refuses to start while a live cache has an unencrypted key, and it never uses an unencrypted key that appears later, for example one written into the database directly.
It needs a current KEK.
`atticusadm cache-keys status` suggests it once no live key is unencrypted.
On NixOS, set it through `services.atticusd.settings.cache-key-encryption.require-encrypted`.
