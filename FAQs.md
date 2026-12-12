## Does it replace [Cachix](https://www.cachix.org)?

No, it does not.
Cachix is an awesome product and the direct inspiration for the user experience of Atticus.
It works at a much larger scale than Atticus and is a proven solution.
Numerous open-source projects in the Nix community use Cachix to share publicly-available binaries.

Atticus can be thought to provide a similar user experience at a much smaller scale (personal or team use).

## What happens if a user uploads a path that is already in the global cache?

The user will still fully upload the path to the server because they have to prove possession of the file.
The difference is that instead of having the upload streamed to the storage backend (e.g., S3), it's only run through a hash function and discarded.
Once the NAR hash is confirmed, a mapping is created to grant the local cache access to the global NAR.
The global deduplication behavior is transparent to the client.

This requirement may be disabled by setting `require-proof-of-possession` to false in the configuration (see [Other settings](Admin-Guide-Configuration#other-settings)).
When disabled, uploads of NARs that already exist in the Global NAR Store will immediately succeed.

## What happens if a user uploads a path with incorrect/malicious metadata?

They will only pollute their own cache.
Path metadata (store path, references, deriver, etc.) are associated with the local cache and the global cache only contains content-addressed NARs and chunks that are "context-free."

## How is authentication handled?

Authentication is done via signed JWTs containing the allowed permissions.
Each instance of `atticusd --mode api-server` is stateless.
Tokens are created with `atticusadm make-token`, and the signing key is set in [JWT signing](Admin-Guide-Configuration#jwt-signing).

## On what granularity is deduplication done?

Global deduplication is done on two levels: NAR files and chunks.
During an upload, the NAR file is split into chunks using the [FastCDC algorithm](https://www.usenix.org/system/files/conference/atc16/atc16-paper-xia.pdf).
Identical chunks are only stored once in the storage backend.
If an identical NAR exists in the Global NAR Store, chunking is skipped and the NAR is directly deduplicated.

During a download, `atticusd` reassembles the entire NAR from constituent chunks by streaming from the storage backend.

Data chunking is optional and can be disabled entirely for NARs smaller than a threshold.
When chunking is disabled, all new NARs are uploaded as a single chunk and NAR-level deduplication is still in effect.
See [Chunking](Admin-Guide-Chunking).

## Why chunk NARs instead of individual files?

In the current design, chunking is applied to the entire uncompressed NAR file instead of individual constituent files in the NAR.
Big NARs that benefit the most from chunk-based deduplication (e.g., VSCode, Zoom) often have hundreds or thousands of small files.
During NAR reassembly, it's often uneconomical or impractical to fetch thousands of files to reconstruct the NAR in a scalable way.
By chunking the entire NAR, it's possible to configure the average chunk size to a larger value, ignoring file boundaries and lumping small files together.
This is also the approach [`casync`](https://github.com/systemd/casync) has taken.

You may have heard that [the Tvix store protocol](https://flokli.de/posts/2022-06-30-store-protocol/) chunks individual files instead of the NAR.
The design of Atticus is driven by the desire to effectively utilize existing platforms with practical limitations, while looking forward to the future.

## How do I keep a path from being garbage-collected?

Pin it: `atticus pin <cache> <name> <path>`.
See [Pinning paths](User-Guide#pinning-paths) in the User Guide.

## What happens if a chunk is corrupt/missing?

When a chunk is deleted from the database, all dependent `.nar` will be deleted.

At the moment, Atticus cannot automatically detect when a chunk is corrupt or missing.
Correctly distinguishing between transient and persistent failures is difficult.
There is no command yet to find or remove bad chunks.

## How is compression handled?

Uploaded NARs are chunked then compressed on the server before being streamed to the storage backend.
On the chunk level, we use the hash of the _uncompressed chunk_ to perform global deduplication.

```
                        ┌───────────────────────────────────►Chunk Hash
                        │
                        │
                        ├───────────────────────────────────►Chunk Size
                        │
                ┌───────┴────┐  ┌──────────┐  ┌───────────┐
 Chunk Stream──►│Chunk Hasher├─►│Compressor├─►│File Hasher├─►File Stream─►S3
                └────────────┘  └──────────┘  └─────┬─────┘
                                                    │
                                                    ├───────►File Hash
                                                    │
                                                    │
                                                    └───────►File Size
```

The compression type and level are set in [Compression](Admin-Guide-Configuration#compression).
