# Requirements from a future database

[Handbook](../README.md) · **Downstream design constraints** · No database implementation is proposed for Core

The future database should be written in AXIOM as an independent application. Its storage format, transaction model, indexes, query syntax, deployment model and name remain open. This document uses hard database problems to decide which *general language features* deserve priority.

## The dividing line

| Application need | AXIOM or library responsibility | Database responsibility |
| --- | --- | --- |
| Persistent records | Fixed-width values, endian conversion, checked slices and codecs | Page layout, format versions, validation rules and migration |
| Buffer cache | Ownership, borrowed views, pin lifetimes and synchronization | Replacement policy, eviction and dirty-page handling |
| Durable updates | Explicit storage capabilities, completion semantics and failure results | Transaction protocol, ordering, recovery and acknowledgement |
| Concurrent readers | Structured tasks, safe sharing and atomics | Snapshot visibility, isolation and conflict resolution |
| Query execution | Typed kernels, memory budgets and legal target dispatch | Plans, statistics, indexes and result ordering |
| Distributed changes | Messages, deadlines, identities and failure-aware APIs | Replication protocol, membership and consistency guarantees |
| AI-derived values | Explicit model effects, shape checks and typed provenance | Validation, storage policy, indexing and reproducible replay |

Avoid special grammar for tables, transactions or SQL until multiple applications demonstrate a need that good library abstractions cannot meet.

## Scaling a running database

Consider the [proposed resource declaration](resource-manager.md#request-a-range-and-inspect-the-grant) on a host that supports live changes. The table describes one hypothetical workload trace. Capacities are grants to this application. They exclude host resources reserved for other users and the OS.

| Phase | Exclusive physical cores | Memory | NVMe queue pairs | Decision |
| --- | ---: | ---: | ---: | --- |
| Startup | 8 | 64 GiB | 4 | Prepare worker pools and recover the log before admitting clients |
| Write burst | 12 | 72 GiB | 6 | Add workers, buffers and queues together after confirming device headroom |
| Bandwidth saturation | 12 | 72 GiB | 6 | Hold capacity and apply backpressure if extra workers would only increase contention |
| Demand subsides | 8 | 64 GiB | 4 | Drain two queues, retire four workers and reclaim 8 GiB when safe |

**Growth failure.** If the provider grants extra memory but refuses the new queues, discard the provisional plan and account for its cleanup. Continue serving at the previous valid capacity. A resource decision must never weaken the durability barrier.

**Shrink failure.** Suppose one retiring queue still holds a log write and a reader has pinned a page in the retiring pool. Keep the affected memory and queue until completion and release of the pin. If the page cannot be reclaimed, report the outstanding allocation and defer the reduction. Never report the target as the actual grant until the transition completes.

**Unexpected device loss.** Stop submissions to the lost generation, quarantine memory still exposed to the device and reconcile uncertain writes through the [recovery protocol](#durable-state-and-failures). A replacement queue cannot establish what the previous device persisted.

## Where a kernel extension could help

A database might use an [application-specific OS extension](kernel-extensions.md) to exclude irrelevant optional telemetry on a dedicated monitoring socket. Keep transaction validation, authorization, durable commit decisions and recovery in the database. A filter that cannot establish relevance must deliver the original input. Never discard a client operation on the strength of an untrusted header.

For storage requests, compare a tuned user-space implementation using the OS's existing batch APIs first. Moving a user-resident query into the kernel can add copies, execution restrictions and extra transitions. Require evidence of avoided work and identical durability semantics before adopting a custom extension. Measure durable transactions per second within a fixed tail-latency budget.

## Bytes that outlive a compiler

An application that writes native structs to disk inherits the compiler's decisions about widths, padding, alignment, tags and pointer representation. Instead, define an external byte format. The following deliberately small test fixture exercises a codec. A production database format remains an open decision.

| Offset | Length | Field | Rule |
| ---: | ---: | --- | --- |
| 0 | 4 | Magic | ASCII `AXEX` |
| 4 | 1 | Major version | `1` for this fixture |
| 5 | 1 | Flags | Zero in version 1. Reject unsupported bits |
| 6 | 2 | Element count | Little-endian unsigned integer in 1 through 256 |
| 8 | N | Payload | N signed bytes in two's-complement representation |

```text
41 58 45 58  01 00 04 00  02 ff 03 04
```

The decoded payload must be `[2, -1, 3, 4]` on every supported target. The decoder checks the header before accessing any field, validates the version and count, verifies the remaining length exactly and then exposes a bounded payload. Never trust a length merely because it fits the field. Test a truncated header, a count of 257, an unknown version, extra bytes and a payload truncated by one byte.

**Compatibility exercise.** Keep these bytes as a golden fixture across compiler releases. A future reader can support multiple versions. A writer should only enable a new format after every required reader can consume it. Document whether rollback remains possible after the first new-format write. A migration must preserve a recoverable source until validation and cutover succeed.

A real format also needs integrity checks, corruption handling, size limits and a recovery strategy. The fixture offers no protection against corruption.

## Durable state and failures

A successful write to an operating-system buffer does not by itself imply crash durability. A storage adapter must document its guarantees for short writes, synchronization, ordering, torn writes, device caches, file creation, rename and directory persistence on the selected platform.

One future acceptance exercise would use a simple append log on a device with documented synchronization semantics.

1. Serialize a bounded, versioned record with an identity and integrity information.
2. Write every byte, handling short writes. Preserve partial-progress information on error.
3. Request the required durability barrier. Distinguish a confirmed durable result from an uncertain outcome.
4. Acknowledge durability to the client only after the protocol's required barriers succeed.
5. Inject interruption before and after every transition. Reopen from retained bytes with a new process and compare recovered state with a simple reference model.

For this exercise, every acknowledged update must survive the stated fault model. Unacknowledged updates may be present after an interrupted response. An uncertain result must never be retried as an unconditional duplicate mutation. The database must decide how to deduplicate, recognize a torn tail and handle interior corruption. The language must make these outcomes representable.

Process termination tests are useful for recovery logic. Power-loss guarantees additionally require a storage fault model and suitable device or emulation tests.

## Repeatable query behavior

Consider scoring items by the exact dot operation from [Core](core.md#vectors). Let the query be `[2, -1, 3, 4]`. Sort by descending score, then ascending stable item identifier.

| Item ID | Vector | Score |
| ---: | --- | ---: |
| 7 | `[1, 2, 0, 5]` | 20 |
| 3 | `[0, 0, 0, 5]` | 20 |
| 9 | `[-1, 0, 1, 0]` | 1 |

The first two IDs must be `3, 7` regardless of thread completion order, physical row layout, instruction set or device selection. The language defines the numeric operation. The database defines the tie-breaker. Approximate retrieval would need its own accuracy and reproducibility contract.

For model-generated embeddings, preserve the model revision, preprocessing policy, dimension and quantization alongside the accepted value. A new model with the same dimension can still produce an incompatible representation. Keep old and new spaces distinguishable during migration.

## Readiness for a database prototype

Before attempting a storage engine entirely in AXIOM, demonstrate checked byte codecs, bounded allocation, lifetimes for borrowed pages, robust file operations, explicit failure handling, concurrency semantics and reproducible native tests. Run the same fixtures through at least two independent execution paths. The next gate is a small recoverable single-node store with fault-injection tests. Distribution and learned optimization can wait for an explicit correctness model.
