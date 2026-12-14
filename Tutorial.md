Let's spin up Atticus in just 15 minutes (yes, it works on macOS too!):

```bash
$ nix shell github:matteo-pacini/atticus
```

This uses the latest `main`. To use a release instead, add its tag, for example `nix shell github:matteo-pacini/atticus/v2026.12.13`; the [releases page](https://github.com/matteo-pacini/atticus/releases) also has static Linux binaries.

Simply run `atticusd` to start the server in monolithic mode with a SQLite database and local storage.
On the first run, with no configuration, it writes `~/.config/atticus/server.toml` and keeps its data in `~/.local/share/atticus`:

```console
$ atticusd
Atticus Server 0.1.0 (release)

-----------------
Welcome to Atticus!

A simple setup using SQLite and local storage has been configured for you in:

    /home/alice/.config/atticus/server.toml

Run the following command to log into this server:

    atticus login local http://localhost:8080 eyJ...

Documentation and guides:

    https://github.com/matteo-pacini/atticus/wiki

Enjoy!
-----------------

Running migrations...
* Migrating NARs to chunks...
* Migrating NAR schema...
Starting API server...
Listening on [::]:8080...
```

## Cache Creation

`atticusd` is the server, and `atticus` is the client.
We can now log in and create a cache:

```console
# Copy and paste from the atticusd output
$ atticus login local http://localhost:8080 eyJ...
✍️ Configuring server "local"

$ atticus cache create hello
✨ Created cache "hello" on "local"
```

## Pushing

Let's push `atticus` itself to the cache:

```console
$ atticus push hello $(which atticus)
⚙️ Pushing 1 paths to "hello" on "local" (0 already cached, 45 in upstream)...
✅ r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0 (52.89 MiB/s)
```

The interesting thing is that `atticus` automatically skipped over store paths cached by `cache.nixos.org`!
This behavior can be configured on a per-cache basis.

Note that Atticus performs content-addressed global deduplication, so when you upload the same store path to another cache, the underlying NAR is only stored once.
Each cache is essentially a restricted view of the global cache.

## Pulling

Now, let's pull it back from the cache.
For demonstration purposes, let's use `--store` to make Nix download to another directory because Atticus already exists in `/nix/store`:

```console
# Automatically configures ~/.config/nix/nix.conf for you
$ atticus use hello
Configuring Nix to use "hello" on "local":
+ Substituter: http://localhost:8080/hello
+ Trusted Public Key: hello:vlsd7ZHIXNnKXEQShVnd7erE8zcuSKrBWRpV6zTibnA=
+ Access Token

$ nix-store --store $PWD/nix-demo -r $(which atticus)
[snip]
copying path '/nix/store/r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0' from 'http://localhost:8080/hello'...
warning: you did not specify '--add-root'; the result might be removed by the garbage collector
/nix/store/r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0

$ ls nix-demo/nix/store/r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0/bin/atticus
nix-demo/nix/store/r5d7217c0rjd5iiz1g2nhvd15frck9x2-atticus-0.1.0/bin/atticus
```

Note that to pull into the actual Nix Store, your user must be considered [trusted](https://nixos.org/manual/nix/stable/command-ref/conf-file.html#conf-trusted-users) by the `nix-daemon`.

## Trying it without saving anything

To try a server without changing your configuration, for example on a shared machine, log in for the current shell only:

```console
$ eval "$(atticus login --ephemeral local http://localhost:8080 --token-file ./token)"
$ atticus push hello $(which atticus)
```

`--ephemeral` saves nothing to `~/.config/atticus` or `~/.config/nix`.
It writes the token, and a netrc file for Nix, to a new private directory under `$XDG_RUNTIME_DIR/atticus` (or in `$TMPDIR` where `XDG_RUNTIME_DIR` is not set, as on macOS).
It then prints `export` commands that make `local` the default server for this shell (see [environment variables](User-Guide#using-environment-variables-instead-of-logging-in)), and that add the netrc file to `NIX_CONFIG`.
In this shell, that `netrc-file` replaces the one in `nix.conf`, including one written by `atticus use`.
Nix uses that netrc file only if your user is [trusted](https://nixos.org/manual/nix/stable/command-ref/conf-file.html#conf-trusted-users) by the `nix-daemon`.

Instead of `--token-file`, you can pipe the token in with `-` (`atticus login --ephemeral local http://localhost:8080 - <token`).
Avoid passing it as an argument: it would end up in your shell history.

When you are done, remove the token:

```console
$ rm -rf "$ATTICUS_EPHEMERAL_DIR"
```

`$XDG_RUNTIME_DIR` is also emptied when you log out; `$TMPDIR` usually is not.
Logging in again with `--ephemeral` creates a new directory and leaves the old one in place, so remove it first.

## Set it up for real (declarative)

`atticus use` edits your `~/.config/nix/nix.conf` and netrc in place. To keep
the cache in your system or flake configuration instead, let Atticus print the
snippet and paste it where it belongs. `--print` writes nothing.

```sh
atticus use --print nixos demo           # NixOS: configuration.nix
atticus use --print home-manager demo    # Home Manager
atticus use --print flake demo           # the nixConfig of a flake.nix
atticus use --print nix-conf demo        # plain nix.conf lines
```

On NixOS:

```nix
nix.settings = {
  extra-substituters = [ "https://cache.example.com/demo" ];
  extra-trusted-public-keys = [ "demo:..." ];
};
```

With Home Manager, the same `nix.settings` goes into your user `nix.conf`.
The Nix daemon honours those settings only if you are in `trusted-users`.
Otherwise the system configuration must list the substituter in
`trusted-substituters`, the key in `trusted-public-keys` and, for a private
cache, the netrc in `netrc-file`. Standalone Home Manager (without the NixOS or
nix-darwin module) also needs `nix.package`, e.g. `nix.package = pkgs.nix;`.

In a flake:

```nix
{
  nixConfig = {
    extra-substituters = [ "https://cache.example.com/demo" ];
    extra-trusted-public-keys = [ "demo:..." ];
  };
}
```

Nix asks before applying a flake's `nixConfig`, unless `accept-flake-config`
is set. For a user who is not in `trusted-users`, the daemon ignores these
settings, as with Home Manager.

### Private caches

A private cache needs your access token in a netrc file. `--print` never
prints the token: it adds a commented `machine <host> password <TOKEN>` line
for you to fill in. Keep that file out of the Nix store, for example as a
sops-nix or agenix secret, and point `netrc-file` at it:

```nix
# sops-nix
sops.secrets.atticus-netrc = { };
nix.settings.netrc-file = config.sops.secrets.atticus-netrc.path;

# or agenix
age.secrets.atticus-netrc.file = ./secrets/atticus-netrc.age;
nix.settings.netrc-file = config.age.secrets.atticus-netrc.path;
```

The secret holds one line per host:

```
machine cache.example.com password <TOKEN>
```

`nixConfig` in a flake cannot carry a netrc: set `netrc-file` in `nix.conf`
or your NixOS configuration as above.

## Access Control

Atticus performs stateless authentication using signed JWT tokens which contain permissions.
The root token printed out by `atticusd` is all-powerful and should not be shared.

Let's create another token that can only access the `hello` cache:

```console
$ atticusadm make-token --sub alice --validity '3 months' --pull hello --push hello
eyJ...
```

Let's say Alice wants to have her own caches.
Instead of creating caches for her, we can let her do it herself:

```console
$ atticusadm make-token --sub alice --validity '3 months' --pull 'alice-*' --push 'alice-*' --create-cache 'alice-*'
eyJ...
```

Now Alice can use this token to _create_ any cache beginning with `alice-` and push to them.
Try passing `--dump-claims` to show the JWT claims without encoding the token to see what's going on.

## Going Public

Let's make the cache public. Making it public gives unauthenticated users pull access:

```console
$ atticus cache configure hello --public
✅ Configured "hello" on "local"

# Now we can query the cache without being authenticated
$ curl http://localhost:8080/hello/nix-cache-info
WantMassQuery: 1
StoreDir: /nix/store
Priority: 41
```

## Garbage Collection

It's a bad idea to let binary caches grow unbounded.
Let's configure garbage collection on the cache to automatically delete objects that haven't been accessed in a while:

```
$ atticus cache configure hello --retention-period '1s'
✅ Configured "hello" on "local"
```

Now the retention period is only one second.
Instead of waiting for the periodic garbage collection to occur (`[garbage-collection] interval` in `server.toml`), let's trigger it manually:

```bash
atticusd --mode garbage-collector-once
```

Now the store path doesn't exist on the cache anymore!

```console
$ nix-store --store $PWD/nix-demo-2 -r $(which atticus)
don't know how to build these paths:
  /nix/store/v660wl07i1lcrrgpr1yspn2va5d1xgjr-atticus-0.1.0
error: build of '/nix/store/v660wl07i1lcrrgpr1yspn2va5d1xgjr-atticus-0.1.0' failed

$ curl http://localhost:8080/hello/v660wl07i1lcrrgpr1yspn2va5d1xgjr.narinfo
{"code":404,"error":"NoSuchObject","message":"The requested object does not exist."}
```

Let's reset it back to the default, which is to not garbage collect (configure it in `server.toml`):

```console
$ atticus cache configure hello --reset-retention-period
✅ Configured "hello" on "local"

$ atticus cache info hello
               Public: true
           Public Key: hello:vlsd7ZHIXNnKXEQShVnd7erE8zcuSKrBWRpV6zTibnA=
Binary Cache Endpoint: http://localhost:8080/hello
         API Endpoint: http://localhost:8080/
      Store Directory: /nix/store
             Priority: 41
  Upstream Cache Keys: ["cache.nixos.org-1"]
     Retention Period: Global Default
```

Because of Atticus's global deduplication, garbage collection actually happens on three levels:

1. **Local Cache**: When an object is garbage collected, only the mapping between the metadata in the local cache and the NAR in the global cache gets deleted. The local cache loses access to the NAR, but the storage isn't freed.
2. **Global NAR Store**: Orphan NARs not referenced by any local cache then become eligible for deletion.
3. **Global Chunk Store**: Finally, orphan chunks not referenced by any NAR become eligible for deletion. This time the storage space is actually freed and subsequent uploads of the same chunk will actually trigger an upload to the storage backend.

Paths kept by a pin (`atticus pin`) are never deleted by time-based garbage collection, and neither is the rest of their closure in the cache.
Unpin them (`atticus unpin`) to let them expire.
See [Pinning paths](User-Guide#pinning-paths).

## Summary

In just a few commands, we have:

1. Set up a new Atticus server and a binary cache
2. Pushed store paths to it
3. Configured Nix to use the new binary cache
4. Generated access tokens that provide restricted access
5. Made the cache public
6. Performed garbage collection

## What's next

For a less temporary setup, you can set up `atticusd` with PostgreSQL and S3; see [Server configuration](Admin-Guide-Configuration).
You should also place it behind a reverse proxy like NGINX to provide HTTPS (see [Reverse proxy and TLS](Admin-Guide-Reverse-Proxy)).
Take a look at `~/.config/atticus/server.toml` to see what you can configure!
If that file does not exist but `~/.config/attic/server.toml` does, `atticusd` uses the latter and prints a deprecation warning (see [Migrating from Attic](Migrating-from-Attic)).

While it's easy to get started by running `atticusd` in monolithic mode, for production use it's best to run different components of `atticusd` separately with `--mode`:

- `api-server`: Stateless and can be replicated.
- `garbage-collector`: Performs periodic garbage collection. Cannot be replicated.
- `db-migrations`: Runs the database migrations, then exits. Only `monolithic` runs them on its own, so run this before starting `api-server` instances on a new or upgraded database.

`garbage-collector-once` (used above) and `check-config` (validates the configuration, then exits) are one-off modes.
The [`atticusd` CLI reference](CLI-atticusd) lists every flag.
