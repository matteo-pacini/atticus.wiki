`atticusd` speaks plain HTTP.
To serve it over HTTPS, terminate TLS in a reverse proxy such as NGINX or Caddy and forward the requests to `atticusd`.

## What the Server Needs from the Proxy

- **Listen on loopback.**
  Bind `atticusd` to an address that only the proxy can reach, for example `listen = "127.0.0.1:8080"`, so clients cannot bypass TLS.
- **Set `api-endpoint` to the public HTTPS URL**, for example `api-endpoint = "https://cache.example.com/"`.
  This is the endpoint `atticusd` hands out to clients in cache configurations.
  If it is unset, `atticusd` builds it from the request's `Host` header, and uses `https` only if the request carries `X-Forwarded-Proto: https`.
- **Forward the `Host` header unchanged**, and set `allowed-hosts` to the public host name.
  `atticusd` rejects requests whose `Host` is not in `allowed-hosts` (when the list is not empty).
  The comparison is exact, so a `Host` that carries a port, such as `cache.example.com:8443`, must be listed with that port.
- **Set `X-Forwarded-Proto`** to the scheme the client used.
- **Do not limit the request body size below your largest NAR.**
  `atticus push` uploads each store path in a single `PUT` request whose body is the whole uncompressed NAR, streamed with chunked transfer encoding.
  The path's metadata, at most `max-nar-info-size` (1 MiB by default), travels in a header or, when it is large, in a JSON preamble before the NAR.
  `atticusd` itself does not limit the size of that body, and a single NAR can be several gigabytes.
  A smaller proxy limit makes pushes of large paths fail with `413 Request Entity Too Large`.

## Post-Quantum Key Exchange

TLS stacks built with OpenSSL 3.5 or later (such as NGINX) and Go 1.24 or later (such as Caddy) negotiate the hybrid key exchange X25519MLKEM768 by default.
It combines X25519 with ML-KEM-768, so traffic recorded today stays confidential even if a quantum computer later breaks X25519 ("record now, decrypt later").
This protects access tokens, pushed NARs and downloaded NARs in transit.

The clients already offer it:

- Nix fetches from the binary cache with libcurl, which nixpkgs builds with OpenSSL.
- The `atticus` client uses rustls with the aws-lc-rs provider.

Authentication stays classical: the TLS certificate, and the Ed25519 signatures on narinfos.
Post-quantum narinfo signatures depend on Nix adding support for them.

## NGINX on NixOS

The following configuration serves `atticusd` at `https://cache.example.com/` with a certificate from Let's Encrypt:

```nix
{
  services.atticusd = {
    enable = true;
    environmentFile = "/etc/atticusd.env";

    settings = {
      listen = "127.0.0.1:8080";
      api-endpoint = "https://cache.example.com/";
      allowed-hosts = [ "cache.example.com" ];

      jwt = { };

      # Required; see "Chunking" in the Admin Guide
      chunking = {
        nar-size-threshold = 64 * 1024;
        min-size = 16 * 1024;
        avg-size = 64 * 1024;
        max-size = 256 * 1024;
      };
    };
  };

  services.nginx = {
    enable = true;

    # Sets proxy_http_version 1.1 and forwards Host, X-Forwarded-Proto
    # and X-Forwarded-For
    recommendedProxySettings = true;
    recommendedTlsSettings = true;

    virtualHosts."cache.example.com" = {
      enableACME = true;
      forceSSL = true;

      locations."/" = {
        proxyPass = "http://127.0.0.1:8080";
        extraConfig = ''
          # A NAR is uploaded in one request; atticusd has no size limit
          client_max_body_size 0;
          # Stream uploads to atticusd instead of spooling them to disk first
          proxy_request_buffering off;
        '';
      };
    };
  };

  security.acme = {
    acceptTerms = true;
    defaults.email = "admin@example.com";
    defaults.keyType = "ec384";
  };

  networking.firewall.allowedTCPPorts = [ 80 443 ];
}
```

About the upload settings:

- `client_max_body_size 0` disables NGINX's body size check for this location.
  NGINX's own default is 1 MiB, and `services.nginx.clientMaxBodySize` defaults to `10m`; either rejects most pushes.
  If you prefer a cap, choose a value above the largest NAR you will push.
- `proxy_request_buffering off` makes NGINX pass the upload to `atticusd` as it arrives.
  Otherwise NGINX first writes the whole NAR to a temporary file.
  For a chunked request body this only takes effect with `proxy_http_version 1.1`, which `recommendedProxySettings` sets.
- If pushes of very large paths fail with `504 Gateway Timeout`, raise `proxy_read_timeout` and `proxy_send_timeout` (NGINX's default is 60 seconds) in the same `extraConfig`.
  This advice is inferred from the code, which streams the NAR with no server-side limit, and has not been tested.

About TLS:

- With OpenSSL 3.5 or later, NGINX negotiates X25519MLKEM768 even without `recommendedTlsSettings`: its default, `ssl_ecdh_curve auto`, keeps OpenSSL's default groups, which include it.
- `recommendedTlsSettings = true` adds `ssl_conf_command Groups` with X25519MLKEM768 first and P-384 among the classical fallbacks, along with session settings.
  Depending on the nixpkgs version, P-384 comes either last (`X25519MLKEM768:X25519:P-256:P-384`) or right after the hybrid (`X25519MLKEM768:P-384:X25519:P-256`).

## Caddy

Caddy obtains certificates automatically and sets `X-Forwarded-Proto`.
With a plain HTTP upstream like this one it forwards the `Host` header unchanged, and it does not limit the request body size unless configured to:

```caddyfile
{
	key_type p384
}

cache.example.com {
	tls {
		curves x25519mlkem768 secp384r1 x25519 secp256r1
	}

	reverse_proxy 127.0.0.1:8080
}
```

Caddy offers X25519MLKEM768 by default.
Its default list is X25519MLKEM768, X25519 and P-256, without P-384.
The `curves` line above keeps the hybrid and adds P-384 as a classical fallback.
The curve names Caddy accepts are `x25519mlkem768`, `x25519`, `secp256r1`, `secp384r1` and `secp521r1`.

## Checking the Setup

From another machine, check that the proxy reaches `atticusd` and that a cache answers.
Atticus serves each cache under its own path, so ask for `/<cache>/nix-cache-info`, not `/nix-cache-info`:

```console
$ curl https://cache.example.com/foo/nix-cache-info
WantMassQuery: 1
StoreDir: /nix/store
Priority: 41
```

For a private cache, add `-H 'Authorization: Bearer eyJ...'`; without it the server answers `401`.
Then check that the advertised endpoints use the public HTTPS URL:

```console
$ atticus cache info foo
```

`Binary Cache Endpoint` and `API Endpoint` should start with `https://cache.example.com/`.
Finally, push a large path (a few hundred MiB) with `atticus push` to exercise the body size and timeout settings.

## Mirroring cache.nixos.org on the Same Host

A host that runs Atticus can also serve a mirror of cache.nixos.org, for example to save bandwidth on a local network.
This is optional and independent of Atticus.
It works because Atticus serves nothing at the root: its caches live under `/<cache>/` and its API under `/_api/`, while a Nix binary cache such as cache.nixos.org uses `/nix-cache-info`, `/<hash>.narinfo` and `/nar/…` at the root.

With Caddy, send those root paths to cache.nixos.org and everything else to `atticusd`:

```caddyfile
cache.example.com {
	@mirror_paths path /nix-cache-info /nar/* /*.narinfo

	handle @mirror_paths {
		reverse_proxy https://cache.nixos.org {
			header_up Host {upstream_hostport}
		}
	}

	handle {
		reverse_proxy 127.0.0.1:8080
	}
}
```

Clients then use `https://cache.example.com` in place of `https://cache.nixos.org` (with the usual `cache.nixos.org-1` public key, since the narinfos keep their signatures), and `https://cache.example.com/<cache>` for Atticus caches.

Caveats:

- **Do not name an Atticus cache `nar`.** Every path of a cache called `nar` matches `/nar/*` and would go to cache.nixos.org.
- **Caching needs a plugin.** As written, Caddy forwards every request, which gives one endpoint but saves no bandwidth.
  To keep copies, add an HTTP cache plugin to Caddy, such as the third-party `cache-handler` module, which means building Caddy with that plugin and maintaining it.
- **Cache only the mirror.** Apply any HTTP caching to the `@mirror_paths` routes only, never to the `atticusd` route: that route carries the API, uploads (`PUT` and `POST`) and authenticated requests to private caches, which a shared cache could serve to other clients.
- NARs under `/nar/` never change, so they can be kept for a long time; `.narinfo` files and `/nix-cache-info` should be kept briefly, so that new and removed paths show up.

The routing above was checked with Caddy 2.11.9: the three matchers send `/nix-cache-info`, `/nar/…` and `/<hash>.narinfo` to the mirror, and `/<cache>/…` and `/_api/…` to `atticusd`.
The caching advice is not tested.

## Certificates

Prefer P-384 certificate keys (or RSA keys of at least 3072 bits), in line with current CA and browser guidance.

- On NixOS, set `security.acme.defaults.keyType = "ec384"` (or `keyType` on a single certificate), as in the example above.
  Depending on the nixpkgs version, the default is `ec256` or `ec384`.
- In Caddy, set the global `key_type p384` option, as in the example above.

## Remote PostgreSQL

When `atticusd` connects to PostgreSQL over a network you do not trust, protect that connection like the HTTPS endpoint.
The cache signing keys cross it: they are stored in the database and read whenever `atticusd` signs a narinfo.

Use `sslmode=verify-full` in the database URL, so that `atticusd` verifies the server's certificate and host name:

```
postgresql://atticusd@db.example.com/atticus?sslmode=verify-full&sslrootcert=/etc/atticusd/db-ca.pem
```

- `atticusd` trusts only its bundled Mozilla root certificates, plus the certificates in `sslrootcert`.
  It does not read the system certificate store.
  If the database server's certificate comes from a private CA, point `sslrootcert` at that CA.
- `sslmode=require` encrypts the connection but does not verify the certificate, so an active attacker can intercept it.
- The password can be kept out of the URL: `atticusd` reads `PGPASSWORD` from its environment, for example from the NixOS module's `environmentFile`.

### Post-quantum key exchange to PostgreSQL

`atticusd` offers X25519MLKEM768 when it connects to PostgreSQL, and falls back to classical key exchange if the server does not support it.
There are two ways to make the connection use it:

- **Configure PostgreSQL to offer it.**
  This needs PostgreSQL 18 or later (which introduced the `ssl_groups` setting) built with OpenSSL 3.5 or later.
  PostgreSQL's default `ssl_groups` is `X25519:prime256v1`, which does not include the hybrid.
  Set:

  ```
  ssl_groups = 'X25519MLKEM768:X25519:prime256v1'
  ```

  On NixOS, this is `services.postgresql.settings.ssl_groups`.
  A PostgreSQL built with an older OpenSSL rejects this value.
- **Tunnel the connection** through a link with post-quantum protection.
  OpenSSH uses the hybrid `mlkem768x25519-sha256` key exchange by default since OpenSSH 10.0.
  WireGuard's key exchange is classical, but its optional per-peer pre-shared key mixes a symmetric key into it for post-quantum resistance; the pre-shared key must be distributed over a separate secure channel.

Adapted from the NixOS Wiki: [Binary Cache](https://wiki.nixos.org/wiki/Binary_Cache) ([MIT License](https://github.com/NixOS/nixos-wiki-infra/blob/main/LICENSE.md)).
