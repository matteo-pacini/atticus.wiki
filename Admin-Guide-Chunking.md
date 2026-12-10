Atticus uses the [FastCDC algorithm](https://www.usenix.org/conference/atc16/technical-sessions/presentation/xia) to split uploaded NARs into chunks for deduplication.
Identical chunks are stored once, even when they come from different NARs or caches.
There are four parameters that control chunking in Atticus:

- `nar-size-threshold`: The minimum NAR size to trigger chunking
    - When set to 0, chunking is disabled entirely for newly-uploaded NARs
    - When set to 1, all newly-uploaded NARs are chunked
- `min-size`: The preferred minimum size of a chunk, in bytes
- `avg-size`: The preferred average size of a chunk, in bytes
- `max-size`: The preferred maximum size of a chunk, in bytes

## Configuration

The `[chunking]` section is required: the server refuses to start without it, and it has no built-in defaults.
These are the recommended values, which the first-run configuration writes:

```toml
# Data chunking
#
# Warning: If you change any of the values here, it will be
# difficult to reuse existing chunks for newly-uploaded NARs
# since the cutpoints will be different. As a result, the
# deduplication ratio will suffer for a while after the change.
[chunking]
# The minimum NAR size to trigger chunking
#
# If 0, chunking is disabled entirely for newly-uploaded NARs.
# If 1, all newly-uploaded NARs are chunked.
nar-size-threshold = 65536 # chunk files that are 64 KiB or larger

# The preferred minimum size of a chunk, in bytes
min-size = 16384            # 16 KiB

# The preferred average size of a chunk, in bytes
avg-size = 65536            # 64 KiB

# The preferred maximum size of a chunk, in bytes
max-size = 262144           # 256 KiB
```

On NixOS, set the same values under `services.atticusd.settings.chunking`; see [Deploying to NixOS](Admin-Guide-NixOS#configuration).

## Changing the parameters

The parameters apply to new uploads only.
Stored NARs keep their chunks and stay readable, so you can change the values at any time.
New uploads are then cut at different points, so they share fewer chunks with the stored data, and the deduplication ratio suffers for a while.
Pick the values when you set up the server, and change them rarely.

NARs that already exist in the global NAR store are deduplicated as a whole, without chunking, whatever these values are.
See [FAQs](FAQs#on-what-granularity-is-deduplication-done).
