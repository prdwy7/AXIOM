# Systems programming beyond Core

[Handbook](../README.md) · **Planned design** · Syntax in this chapter is exploratory

AXIOM needs direct control over representation, allocation, synchronization and devices to serve as a systems language. Core avoids these features while the basic compiler is being established. This chapter describes the next constraints to solve, with particular attention to errors a storage engine cannot tolerate.

## Types and representation

| Extension | Intended use | Rule to preserve |
| --- | --- | --- |
| Fixed-width signed and unsigned integers | File formats, counters, hardware registers | Explicit widening, narrowing and overflow policy |
| Records and tagged unions | Domain objects, states and recoverable errors | Every field initialized and every variant handled |
| Arrays and bounded slices | Buffers, views and batch processing | A view carries its extent and cannot exceed its backing allocation |
| Type and constant parameters | Collections and shape-generic kernels | Check constraints at the declaration and the call site |
| Interfaces with static dispatch | Swap storage, allocators and compute policies | Expose requirements, layout assumptions and effects |
| Optional dynamic dispatch | Plugins and late-bound drivers | Make indirection, lifetime and ABI explicit |
| Distinct domain types | Page identifiers, offsets, timestamps, units | Prevent mixing identically represented but incompatible values |

Keep mathematical values, memory layouts and external encodings distinct. A compiler may reorder an ordinary record when no program can observe the layout. An externally specified layout requires explicit alignment, offsets, size and ABI checks. A persistent byte encoding additionally needs versioning and byte order.

## Ownership and borrowing

The proposed model uses a single owner for a resource, temporary shared or exclusive access, and explicit transfer. Copying plain values is separate from transferring ownership of a resource. Closing a file or releasing a device buffer must not happen twice.

| State | Legal operations | Rejected operations |
| --- | --- | --- |
| Owned and unborrowed | Read, mutate, move, lend, destroy | Use after a move |
| One or more shared borrows | Concurrent reads of immutable data | Mutation, destruction or moving the owner |
| Exclusive borrow | Read or mutate through the exclusive view | Competing aliases that access the same storage |
| Moved | Initialize a new value if the binding permits it | Any use of the old value |
| In flight on a device | Inspect the operation handle, await completion | Free or reuse storage still accessible to the device |

Use control-flow analysis to end a borrow at its last possible use. A returned view must be tied to an input or an explicitly longer-lived allocation. Reject a view backed by a local that is about to be destroyed.

**Example design test.** A query takes a slice of a pinned cache page. An eviction task tries to recycle the page. If the slice remains live, safe code must keep its pin or reject the attempted eviction. A raw pointer with an unrelated generation counter is insufficient without a checked protocol binding access to the correct generation.

### Allocation policy

There should be no mandatory tracing garbage collector. A library that allocates accepts an explicit allocator or a context carrying one. A function promising zero heap allocation must meet that promise across its transitive calls.

| Strategy | Suitable lifetime | Required check |
| --- | --- | --- |
| Stack | Bounded local work | No escaping references and a documented frame bound |
| Region or arena | A request, transaction or compiler pass | No live references across reset |
| Pool | Reusable fixed-size buffers | Prevent stale handles and double release |
| Owned heap allocation | Independent objects | Single destruction, explicit allocation failure |
| Shared ownership | Immutable shared state | Thread-safe counts where needed and a cycle policy |
| Registered device memory | Asynchronous I/O or accelerator use | Completion or proven quiescence before reuse |

Explore compiler-selected allocation only when it preserves lifetime, resource budgets, failure behavior and observable destruction order. Keep explicit placement available. Allocation changes should be inspectable in a build report.

## Authority and resources

Effects describe what a function may do. A capability is the value granting access to a particular resource. A future write operation should require both a declared write effect and a writable handle for the authorized object. Passing a read-only handle cannot authorize a write.

The following design sketch illustrates a function whose caller supplies the memory and the device handle. None of these extended types are Core syntax.

```axiom
@resources(heap = 0, stack <= 4096)
fn read_page(file: &ReadHandle, offset: ByteOffset, dst: &mut [u8; 4096])
    -> Result<PageInfo, ReadError>
    effects(storage.read, blocking)
```

The resource report must identify whether a bound is statically checked, dynamically enforced, conditional on a target or unknown. A 4096-byte caller buffer is distinct from 4096 bytes of callee stack. Blocking I/O cannot gain a hard wall-clock guarantee from a type annotation. A deadline needs a scheduler, platform assumptions and a defined timeout result.

### Hardware leases as capabilities

Treat an [AHRM lease](resource-manager.md#leases-and-ownership) as an owned resource. A worker can borrow a pool or receive an exclusive partition. The type checker should prevent a view from escaping its lease and prevent a local release while a live operation still owns the buffer. The provider must also enforce changes the type checker cannot predict, including expiry, quota changes and device loss.

Separate authority to use a queue from authority to resize it. A worker authorized to submit a request cannot silently expand a pool or invoke management services. If submission reaches capacity, return a bounded failure to an authorized caller. A control task can then apply backpressure, retry later or negotiate a new grant.

## Concurrency and failure

Start with structured tasks. A parent scope joins child tasks or cancels and waits for them to release resources before scope exit. Transferring an owned buffer moves authority. Shared mutation requires a synchronization primitive with explicit rules.

- Specify happens-before relationships for task creation, joining, channel handoff and locking. Require safe shared access to be free of data races.
- Start with sequentially consistent atomics. Admit weaker ordering only with a documented memory model, target mappings and litmus tests. Separate volatile device access from synchronization and durability.
- Require an explicit policy for locks or mutable borrows held across suspension. Test cancellation at every suspension point, including error paths.
- Represent expected failures with explicit result variants. Keep malformed input, out-of-space, timeouts, cancellation and partial success distinguishable.
- A timed-out remote operation may already have taken effect. Model uncertain outcomes, retries, deduplication and consistency in protocol libraries. A local reference cannot express remote availability.

Memory safety does not guarantee freedom from deadlocks, starvation, leaks or incorrect transactions. Each needs separate evidence.

## Hardware and foreign boundaries

**Planned.** Inside a small reviewed boundary, systems code may need raw addresses, inline assembly, memory-mapped registers, interrupts, platform syscalls or external C libraries. Require explicit unsafe scopes, a description of invariants and safe wrappers that validate incoming data.

Before admitting a foreign call, specify calling convention, integer widths, alignment, ownership transfer, aliasing, threading, reentrancy, error translation and lifetime. An external function that can retain a pointer cannot receive an ordinary short-lived borrow. A foreign exception must not unwind through an unsupported ABI.

Start library layering with freestanding values and arithmetic, then allocation-aware collections, then operating-system services and asynchronous adapters. Programs that need only the first layer should be buildable without a scheduler, file system or network stack. A bare-metal profile will need its own entry, interrupt, panic and memory contracts.

## Evidence required before stabilization

A candidate design must explain its behavior for aliasing across branches, borrow escape through a generic function, region resets, simultaneous readers and writers, allocator failure, task cancellation and callbacks from a device. Each accepted program needs a corresponding near-miss that must be rejected or return a defined error. The [database scenarios](database.md) supply practical stress tests.
