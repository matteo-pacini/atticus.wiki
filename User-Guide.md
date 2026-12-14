## Logging in

You should have received an `atticus login` command from an admin like the following:

```
atticus login central https://atticus.domain.tld/ eyJ...
```

To keep the token out of your shell history, read it from a file or from standard input instead:

    atticus login central https://atticus.domain.tld/ --token-file ~/.secrets/atticus-token
    atticus login central https://atticus.domain.tld/ - <~/.secrets/atticus-token

With `--token-file`, the configuration refers to the file, which is read each time the token is needed, so you can replace the file without logging in again.
With `-`, the token is stored in the configuration file.
To log in for the current shell only, without saving anything, see `--ephemeral` in the [Tutorial](Tutorial#trying-it-without-saving-anything).

The `atticus` client can work with multiple servers at the same time.
To select the `foo` cache from server `central`, use one of the following:

- `foo`, if the `central` server is configured as the default
- `central:foo`

To configure the default server, set `default-server` in `~/.config/atticus/config.toml`.
If that file does not exist but `~/.config/attic/config.toml` does, `atticus` reads the latter, prints a deprecation warning, and writes any changes back to it (see [Migrating from Attic](Migrating-from-Attic)).

Use `NIX_SSL_CERT_FILE` to select a PEM CA bundle for HTTPS, overriding the
default trust roots and `SSL_CERT_FILE`.
When it is set and non-empty, `atticus` trusts only the certificates in that bundle.
If the file cannot be read, contains no certificates, or contains an invalid certificate, `atticus` fails with an error and does not fall back to other roots.
An empty value is treated as unset.

When `NIX_SSL_CERT_FILE` is unset, `atticus` uses the operating system's trust roots:

- On Linux, the files named by `SSL_CERT_FILE` or `SSL_CERT_DIR`, or else the system bundle. On NixOS, that bundle follows `security.pki`.
- On macOS, the Keychain.

On macOS, Nix's shell profile and nix-darwin set `NIX_SSL_CERT_FILE`, so `atticus` uses the same bundle as `nix` rather than the Keychain.
A CA that exists only in the Keychain, such as one installed by MDM, must be added to that bundle, for example with nix-darwin's `security.pki.certificateFiles`.

`atticus` does not read the `ssl-cert-file` setting from `nix.conf`.
`NIX_SSL_CERT_FILE` affects only the `atticus` client, not `atticusd`.

## Listing servers and caches

To see the servers you have logged into:

```
atticus server list
```

To see the caches on a server:

```
atticus cache list           # the default server
atticus cache list central   # server `central`
```

It lists the caches your token can access in any way, plus the public ones.
Without a token, it lists only the public caches.
An older server that doesn't support listing caches gives the error `The server does not support listing caches; it may be older than this client`.

## Using environment variables instead of logging in

`atticus` can take a server from the environment instead of the configuration file.
This is meant for CI and other throwaway environments: there is no `atticus login`, `atticus` writes no configuration of its own, and the token never appears on the command line.

| Variable | Meaning |
|---|---|
| `ATTICUS_ENDPOINT` | The server's endpoint, such as `https://atticus.domain.tld/`. Setting it defines the server. |
| `ATTICUS_TOKEN` | The access token. |
| `ATTICUS_TOKEN_FILE` | A file containing the access token, read when it is needed. |
| `ATTICUS_SERVER` | The server's name. Defaults to `env`. |

Set at most one of `ATTICUS_TOKEN` and `ATTICUS_TOKEN_FILE`.
With neither, requests are sent without a token, which is enough to read a public cache.
Leading and trailing whitespace around the token, such as a trailing newline in the file, is ignored.

When `ATTICUS_ENDPOINT` is set, its server is the **default server**: `atticus push foo ...` uses it, whatever `default-server` says in the configuration file.
`<name>:foo`, where `<name>` is `ATTICUS_SERVER` (or `env` when that is unset), also refers to it, even if the configuration file has a server with that name.
Any other `server:foo` still comes from the configuration file, so servers you logged into remain reachable by name.
`atticus cache list` follows the same rule: without a server name, and with the environment server's name, it lists the caches on the environment's server.
`atticus server list` lists only the servers in the configuration file.

The server exists only while the variables are set: `atticus login` never saves it.
`atticus use` works with it as usual, and writes the token to Nix's netrc file as it does for a logged-in server.

These are errors rather than being ignored:
- a variable that is empty or only whitespace, or whose value is not valid UTF-8;
- both `ATTICUS_TOKEN` and `ATTICUS_TOKEN_FILE`;
- `ATTICUS_TOKEN`, `ATTICUS_TOKEN_FILE` or `ATTICUS_SERVER` without `ATTICUS_ENDPOINT`.

### In CI

A GitHub Actions job that pushes its build to cache `foo`, with the token stored as the repository secret `ATTICUS_TOKEN`:

```yaml
- name: Build and push
  env:
    ATTICUS_ENDPOINT: https://atticus.domain.tld/
    ATTICUS_TOKEN: ${{ secrets.ATTICUS_TOKEN }}
  run: |
    nix build .#default
    nix run github:matteo-pacini/atticus#atticus-client -- push foo ./result
```

If the runner already has the token in a file, for example one written by a secrets manager, use `ATTICUS_TOKEN_FILE: /path/to/token` instead of `ATTICUS_TOKEN`.
Use a token with only the permissions the job needs, such as `--push foo --pull foo`.

## Enabling a cache

To configure Nix to automatically use cache `foo`:

```
atticus use foo
```

This adds the cache's substituter URL and public key to your `~/.config/nix/nix.conf`.
If the server entry has a token, `atticus use` also writes it to `~/.config/nix/netrc` and sets `netrc-file` in `nix.conf`, so Nix can pull from a private cache.

> **Token length.** Nix reads cache credentials only from netrc, and libcurl
> ignores a netrc password of 4096 bytes or more. Nix then sends no credentials
> at all, so a private cache answers 401 and looks empty. `atticus use` refuses
> to write such a token. Mint a token with fewer cache patterns instead: one
> wildcard such as `team-*` replaces many cache names. `--allow-long-token`
> writes it anyway, for clients that don't read it through Nix's netrc.
> `atticusadm make-token` warns on stderr when it mints a token that long.

If you wish to configure Nix manually, you can view the binary cache endpoint and the cache public key:

```console
$ atticus cache info foo
               Public: true
           Public Key: foo:WcnO6s4aVkB6CKRaPPpKvHLZykWXASV6c+/Ssg8uQEY=
Binary Cache Endpoint: https://atticus.domain.tld/foo
         API Endpoint: https://atticus.domain.tld/
      Store Directory: /nix/store
             Priority: 41
  Upstream Cache Keys: ["cache.nixos.org-1"]
     Retention Period: Global Default
```

See [Using a cache without the CLI](#using-a-cache-without-the-cli) for what to put where.

## Disabling a cache

To configure Nix to no longer use a cache, remove the corresponding entries from the list of `substituters` and `trusted-public-keys` in `~/.config/nix/nix.conf`.

## Pushing to the cache

To push a store path, with its closure, to cache `foo`:

```bash
atticus push foo /nix/store/...
```

Other examples include:

```bash
atticus push foo ./result
atticus push foo /run/current-system
```

Useful options:

- `--stdin` reads the paths to push from standard input, one per line, instead of from the arguments.
- `--no-closure` pushes only the given paths, not their dependencies.
- `--include-derivers` also pushes the deriver (`.drv` file) of every path in the closure, with the `.drv`'s own closure, if it is still in the local store.
- `--include-outputs` also pushes the outputs, present in the local store, of every `.drv` in the closure.
- `--ignore-upstream-cache-filter` also pushes paths signed by the cache's upstream keys (by default `cache.nixos.org-1`), which are otherwise skipped.
- `-j`/`--jobs` sets the number of parallel uploads (default 5).

Together, `--include-derivers --include-outputs` push the whole build-time closure that is in the local store, so that a CI cache can serve `nix build` of a derivation and not only its runtime closure.

To push every new path as it appears in the local Nix store, keep this running:

```bash
atticus watch-store foo
```

It accepts `--include-derivers`, `--include-outputs`, `--ignore-upstream-cache-filter` and `-j` too.
It never pushes a new `.drv` file on its own account, so for `watch-store` `--include-outputs` only has an effect together with `--include-derivers`.

`watch-store` skips a queued path that is not a valid store path, such as a path that was deleted, or one whose build failed after its lock file was removed.
A failed upload of one path is printed and does not stop it.
An error that ends its push session, such as a failure to reach the server or a rejected token when it asks which paths the cache is missing, stops it with that error and a non-zero exit code, so a service manager can restart it.
On Ctrl-C it finishes uploading the paths it has already queued, then exits.
It exits non-zero if an upload failed during the run and that path was not uploaded later.
Press Ctrl-C again to stop it without waiting for those uploads; it then exits non-zero.
The [`atticus` CLI reference](CLI-atticus) lists every command and flag.

## Pinning paths

Garbage collection deletes paths that nobody has pushed or pulled within the cache's retention period.
To keep a path regardless, pin it:

```bash
atticus pin <cache> <name> <path>
```

- `<name>` names the pin within the cache: up to 50 ASCII letters, digits, `-` and `_`, starting with a letter or digit.
- `<path>` is a store path, or a symlink to one such as `./result`. It must already be in the cache: push it first.

A pin keeps the path **and its closure**: every path it references, directly or indirectly, that the cache holds when you pin it.
Paths that are not in the cache at that moment (for example because an upstream cache serves them) are not covered, even if you push them later.
Pin the same path again to refresh the pin.

Pinning an existing name to another path moves the pin; the old path becomes subject to garbage collection again unless another pin keeps it.

List the pins of a cache:

```bash
atticus pin --list <cache>
```

Remove a pin:

```bash
atticus unpin <cache> <name>
```

Removing a pin that does not exist succeeds.

Permissions:

| Action | Permission |
|---|---|
| Pin a path, re-pin the same path, list pins | `push` |
| Point an existing pin at another path | `push` and `delete` |
| Unpin | `delete` |

`atticusadm make-token --delete <cache>` grants `delete`.
A typical push-only CI token can pin, but not unpin or move a pin.

Any token with `push` can create pins, and a pin keeps its paths from retention garbage collection until someone with `delete` unpins it.

## Using a cache without the CLI

Nix itself does not need the `atticus` client to pull from an Atticus cache.
Every cache is an ordinary Nix binary cache at `<server>/<cache>`, for example `https://atticus.domain.tld/foo`, and its narinfos are signed with a per-cache key that the server keeps.
You only need two values, both shown by `atticus cache info` (or given to you by the cache's admin):

- the **substituter URL**, the "Binary Cache Endpoint";
- the **public key**, such as `foo:WcnO6s4aVkB6CKRaPPpKvHLZykWXASV6c+/Ssg8uQEY=`.

> Adding a public key to `trusted-public-keys` means Nix will install anything signed with that key, without building it.
> Only trust a cache whose operator you trust, and whose server you trust to keep the signing key safe.

### On NixOS

Add the cache next to the defaults in your system configuration:

```nix
{
  nix.settings = {
    substituters = [
      "https://atticus.domain.tld/foo"
    ];
    trusted-public-keys = [
      "foo:WcnO6s4aVkB6CKRaPPpKvHLZykWXASV6c+/Ssg8uQEY="
    ];
  };
}
```

On NixOS, `nix.settings.substituters` is merged with the default `https://cache.nixos.org/`, so this adds the cache rather than replacing cache.nixos.org.
To use only your cache, set the list with `lib.mkForce`.

### Other systems

Edit `/etc/nix/nix.conf` as root, then restart the Nix daemon:

```
extra-substituters = https://atticus.domain.tld/foo
extra-trusted-public-keys = foo:WcnO6s4aVkB6CKRaPPpKvHLZykWXASV6c+/Ssg8uQEY=
```

Settings in a user's `~/.config/nix/nix.conf` (which `atticus use` writes) apply to that user's commands, but a multi-user Nix daemon only accepts a substituter from an untrusted user if it is listed in the system's `trusted-substituters`, or if the user is in `trusted-users`.

### In a flake

A flake can suggest the cache to whoever uses it:

```nix
{
  nixConfig = {
    extra-substituters = [ "https://atticus.domain.tld/foo" ];
    extra-trusted-public-keys = [ "foo:WcnO6s4aVkB6CKRaPPpKvHLZykWXASV6c+/Ssg8uQEY=" ];
  };

  outputs = { ... }: { };
}
```

Nix asks before applying these settings, unless `accept-flake-config` is set; as above, an untrusted user's settings only take effect for substituters the daemon already trusts.

### Private caches

A private cache needs a token with pull permission.
Nix sends it from a netrc file, as the password; the user name is ignored.
Put a line like this in the file named by `netrc-file` in `nix.conf`:

```
machine atticus.domain.tld password eyJ...
```

With a multi-user daemon, the daemon reads the netrc file, so set `netrc-file` in the system `nix.conf` to a file root can read.

### Priority

When several caches have a path, Nix uses the one with the lowest priority number.
An Atticus cache advertises its priority in `/<cache>/nix-cache-info`: 41 by default, just after cache.nixos.org's 40, so Nix still prefers cache.nixos.org.
Change it with `atticus cache configure foo --priority N`, or override it on the client by adding `?priority=N` to the substituter URL.

### Checking a cache

Check that the cache answers:

```console
$ curl https://atticus.domain.tld/foo/nix-cache-info
WantMassQuery: 1
StoreDir: /nix/store
Priority: 41
```

To see whether a store path is in the cache, fetch its narinfo, named after the hash part of the store path:

```console
$ curl https://atticus.domain.tld/foo/r5d7217c0rjd5iiz1g2nhvd15frck9x2.narinfo
```

A signed narinfo ends with a `Sig: foo:…` line.
For a private cache, add `--netrc-file` or `-H 'Authorization: Bearer eyJ...'` to the `curl` commands.

Nix can do the same check, and `--sigs` shows the signatures it finds:

```console
$ nix path-info --sigs --store https://atticus.domain.tld/foo /nix/store/r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0
```

Adapted from the NixOS Wiki: [Binary Cache](https://wiki.nixos.org/wiki/Binary_Cache) ([MIT License](https://github.com/NixOS/nixos-wiki-infra/blob/main/LICENSE.md)).
