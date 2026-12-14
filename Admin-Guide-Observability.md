`atticusd` can export traces to an [OpenTelemetry](https://opentelemetry.io/) collector over OTLP/HTTP.
Export is off by default: without an endpoint, `atticusd` starts no exporter and opens no connection.

Trace export needs the `otel` Cargo feature, which is on by default and in the Nix packages.
A server built with `--no-default-features` ignores the variables below.

## Turning it on

Set an OTLP endpoint in the server's environment:

```sh
OTEL_EXPORTER_OTLP_ENDPOINT=http://collector.example.com:4318 atticusd -f server.toml
```

`atticusd` sends spans to `<endpoint>/v1/traces`.
Configuration uses the standard OpenTelemetry environment variables only, with no `server.toml` keys:

| Variable | Default | Meaning |
|---|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | unset | Base URL of the collector. Export is on if this or `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is set and not empty. |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | unset | Full URL for traces, used as is. Takes precedence over `OTEL_EXPORTER_OTLP_ENDPOINT`. |
| `OTEL_SDK_DISABLED` | `false` | `true` turns export off, even with an endpoint. |
| `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` | `http/protobuf` | Only `http/protobuf` is supported. Any other value, such as `grpc` or `http/json`, stops `atticusd` at startup with an error. |
| `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | none | Extra request headers, as `key=value` pairs separated by commas, with URL-encoded values, e.g. `Authorization=Bearer%20<token>`. |
| `OTEL_EXPORTER_OTLP_TIMEOUT`, `OTEL_EXPORTER_OTLP_TRACES_TIMEOUT` | `10000` | Timeout of one export request, in milliseconds. |
| `OTEL_SERVICE_NAME` | `atticusd` | The `service.name` resource attribute. |
| `OTEL_RESOURCE_ATTRIBUTES` | none | Extra resource attributes, as `key=value` pairs separated by commas. A `service.name` here also replaces the default. |
| `OTEL_BSP_SCHEDULE_DELAY` | `5000` | Milliseconds between batch exports. |
| `OTEL_BSP_MAX_QUEUE_SIZE`, `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` | `2048`, `512` | Size of the span queue and of one batch. Spans beyond a full queue are dropped. |

Exports are not compressed: `atticusd` is built without gzip support, so `OTEL_EXPORTER_OTLP_COMPRESSION` has no effect.
An `https://` endpoint is verified against the system's root certificates, as for S3.
`atticusd` exports from a background thread, and exports what is still queued when it exits, so a short run such as `--mode garbage-collector-once` is exported too.
Stop the server with SIGTERM or SIGINT to export its last spans: a killed process loses up to `OTEL_BSP_SCHEDULE_DELAY` worth of spans.

If exports fail, for example because the collector is down or rejects the headers, `atticusd` prints one line on stderr (in the journal on NixOS), `OTLP trace export failed: <reason>`, and then stays quiet until an export succeeds and it prints `OTLP trace export recovered`.
The lines never contain the endpoint or the headers.
At startup, it also warns on stderr if the system's root certificates cannot be loaded, since an `https://` endpoint cannot be verified then.

## On NixOS

Set the variables on the `atticd` service, and put anything secret in the environment file:

```nix
{
  systemd.services.atticd.environment = {
    OTEL_EXPORTER_OTLP_ENDPOINT = "https://collector.example.com:4318";
    OTEL_RESOURCE_ATTRIBUTES = "deployment.environment=production";
  };

  # /run/secrets/atticusd.env also holds, for example:
  #   OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer%20<collector token>
  services.atticusd.environmentFile = "/run/secrets/atticusd.env";
}
```

`systemd.services.atticd.environment` ends up in the world-readable Nix store, so keep tokens out of it.
`atticusd-atticusadm` does not export traces.

## What is exported

- One span per HTTP request.
  Its name is the method and the route template, such as `GET /{cache}/nar/{path}` or `PUT /_api/v1/upload-path`, so the set of names stays small.
  A request that matches no route is named after its method only.
  Its attributes are `method`, `uri` (the path, which includes the cache name and store hash, but no query string), `version`, `http.route` and `http.response.status_code`.
- The server's own spans inside requests and background work, such as `get_missing_paths`, `upload_path`, `get_store_path_info`, `get_nar`, `create_cache` and the garbage collection passes (`run_garbage_collection_once`, `run_time_based_garbage_collection`, `run_reap_orphan_nars`, `run_reap_stale_pending_uploads`, `run_reap_orphan_chunks`, `run_prune_token_revocations`), as children of their request span.
- Log events at `info` and above inside those spans, as span events.
- Timing and source attributes added by the tracing bridge: busy and idle time, code location and thread.

Only spans and events at `info` and above are exported, and none from the HTTP, TLS, database, AWS, Google Cloud and tokio libraries (`hyper`, `h2`, `reqwest`, `rustls`, `sqlx`, `sea_orm`, `aws*`, `google_cloud*`, `tokio`, `tower`).
This filter is fixed and independent of `RUST_LOG`, which only controls what `atticusd` prints.
Traces are the only signal: there are no metrics or log exports.

## What is never exported

- Request and response headers, including `Authorization` with its bearer token, and the presigned URLs of S3 redirects.
- Query strings and request or response bodies.
- The configuration, signing keys and token secrets.

## Log format

`atticusd` writes its log lines to stdout as human-readable text.
For a log collector, set `ATTICUS_LOG_FORMAT=json` to get one JSON object per line instead:

```json
{"timestamp":"2026-12-11T22:39:59.690701Z","level":"INFO","message":"Found 0 caches subject to time-based garbage collection","target":"attic_server::gc","span":{"name":"run_time_based_garbage_collection"},"spans":[{"name":"run_garbage_collection_once"},{"name":"run_time_based_garbage_collection"}]}
```

The event's fields are at the top level, with `message`, `level`, `target` and `timestamp`.
The span the event happened in is under `span`, with its name and fields.
`spans` lists every span the event is in, outermost first, so a line logged while handling a request also carries the request span's `method`, `uri` and `http.route`, when `RUST_LOG` enables that span.

| `ATTICUS_LOG_FORMAT` | Output |
|---|---|
| unset, empty or `text` | Text lines (the default). |
| `json` | One JSON object per line. |
| anything else | `atticusd` stops at startup with an error. |

Values are matched without regard to case.
`RUST_LOG` still selects which lines are written; the format does not change that, and it does not affect trace export.
A few messages are printed directly to stderr rather than through the log, such as the version banner, `Listening on …`, migration progress and configuration warnings. They stay plain text in both formats.

On NixOS:

```nix
{
  systemd.services.atticd.environment.ATTICUS_LOG_FORMAT = "json";
}
```
