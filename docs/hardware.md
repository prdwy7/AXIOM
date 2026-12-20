# Hardware primitives and extension design

[Handbook](../README.md) · **Architectural direction** · Extension annotations are proposals beyond Core

Start at the machine. What can this processor do, in this privilege mode, with this memory and these devices? Build extensions by composing those operations. Require the developer to opt into facilities such as an allocator, a scheduler, a kernel service or a device queue whenever the program depends on them.

The design goal is to answer a concrete question for any critical function. **After setup, which instructions can this function execute, what outside services can it request, and what could still delay it?**

**Hardware-native execution with optional OS services** is a design requirement. An application can mix hosted calls, [kernel extensions](kernel-extensions.md) and authorized direct hardware access. A hybrid design might use a hosted control plane to acquire resources, an application-specific socket filter for telemetry and a direct storage queue for data. Each path has its own permissions, costs and fallback rules.

## 1. The smallest controllable unit

Use an architectural operation as the smallest stable building block available to a programmer. Examples include a sign-extending load, an integer addition, an acquire load, a release store, a fence and a platform trap instruction. An operation may lower to one instruction on one target and a checked sequence on another.

Distinguish three meanings of “atomic” when designing an extension.

| Concept | Meaning | Example |
| --- | --- | --- |
| Primitive | The smallest operation exposed by the chosen interface | Read one signed byte from a permitted location |
| Atomic memory operation | A memory access with specified indivisibility and ordering | Compare-and-exchange on an aligned supported word |
| Micro-operation | Internal work performed by a particular processor | An instruction decoded into multiple pieces of work |

An ISA describes architectural behavior. Internal micro-operations, speculation, cache state and scheduling can vary even across processors that implement the same ISA. A primitive can be a useful unit of composition without being a unit of time. A single load can hit in cache, wait for memory or fault.

## 2. Build upward from the selected machine

```text
Physical target
  registers, execution units, cache hierarchy, MMU, timers, devices
        |
Architecturally available operations in the current privilege mode
  load/store, integer, branch, vector, atomic, fence, trap
        |
Target-specific building blocks
  bounded copy, dot, bump allocation, queue handoff, context save
        |
Optional facilities selected by the application
  +-- caller-owned memory and an inline loop
  +-- process services through an operating-system ABI
  +-- an optional function at an authorized OS hook
  +-- an executor, allocator or threaded runtime
  +-- a permitted device queue and completion interface
  +-- freestanding startup and board-specific drivers
        |
Application code
```

These branches can be combined. A program may use Linux to reserve memory and create workers at startup, run a computational loop over caller-supplied memory and request storage synchronization only at a commit boundary. Its steady-state computation can be analyzed separately from startup and persistence.

### Where the delays arise

A Rust program is a useful reference because it can use ordinary operating-system services or run in a freestanding configuration. The presence of a language feature alone does not determine how often a kernel or allocator is involved. AXIOM should expose the chosen path down to its operations.

| Request | Possible fast path | Additional work on a slow path | Control to expose |
| --- | --- | --- | --- |
| Read a value | Register access or cache hit | Cache miss, page-table walk, page fault, remote NUMA memory | Layout, placement, residency assumptions and access pattern |
| Obtain scratch space | Advance a checked pointer in a reserved region | Refill, lock contention, mapping, first touch or zeroing | Fixed capacity and explicit failure on exhaustion |
| Call the OS | Enter the kernel and return to the same task | Validation, copying, blocking, scheduling and later wakeup | Per-operation, batched or setup-only service use |
| Change work | Direct call or cooperative task handoff | Save registers, switch stacks, scheduler decisions, cache disruption | Inline, cooperative or OS-thread execution |
| Synchronize workers | Uncontended atomic operation | Coherence traffic, retries, a wait queue or kernel-assisted sleep | Ownership transfer, bounded retry and explicit waiting policy |
| Submit device work | Fill a mapped descriptor and signal a queue | Mapping, synchronization, interrupt handling, copying and completion waits | Authorized queue, batch size, transfer and completion policy |

A syscall is a privilege transition. A thread context switch selects a different execution context. Either can occur without the other. An allocator can serve many allocations from memory it already owns. An apparently ordinary memory access can trigger kernel work through a page fault. Count these events separately.

## 3. Two ways to depend on hardware

**Target-bound code** can require a particular ISA extension, ABI, address space, device or privilege mode. If a requirement is absent, refuse the build or reject the deployment before the routine runs. Never replace a prohibited instruction sequence with a hidden runtime helper.

**Portable code** specifies the outcome and allowed resource use. It can choose among certified or tested target variants that meet those requirements. This permits a database built for one generation of processors to adopt a new backend while preserving file formats, transaction semantics and query results.

A target should describe ISA version, instruction extensions, endianness, page sizes, atomic widths, alignment, memory ordering, available vector state, privilege mode, firmware or OS services and device access. Separate facts fixed at compilation from facts that must be checked at startup. Hardware support alone does not grant authority to access a device.

| Deployment | Directly available | Still required |
| --- | --- | --- |
| Hosted user process | Permitted instructions and mapped process memory | OS loader, scheduling, isolation and authorized services |
| Process with a companion kernel extension | A bounded operation at an OS-provided hook, such as a filter on an owned socket | Explicit authorization, host validation, lifecycle management and fallback |
| Hosted process with delegated device access | Permitted mapped buffers and queue operations | OS or driver setup, memory isolation, device ownership and recovery |
| Freestanding image | Instructions allowed at the chosen privilege level and platform-provided resources | Startup, memory map, exceptions, interrupts, drivers and a platform safety policy |

A [kernel extension](kernel-extensions.md) changes where selected work executes within a running OS. Its benefit comes from avoiding unnecessary work across that boundary. The OS still schedules the application and controls the hook.

A freestanding image removes the dependency on a general-purpose OS only when the required platform responsibilities are implemented elsewhere. It may increase engineering and verification costs.

### Direct hardware paths

On supported Linux deployments, a user-space NVMe driver such as SPDK can operate assigned storage queues. A network application might use DPDK or a supported AF_XDP zero-copy configuration. The driver, device, memory isolation and actual transfer mode all matter. Report whether the active path copies data, uses kernel notification or requires polling. Charge polling cores to the application.

The [resource manager](resource-manager.md#request-a-range-and-inspect-the-grant) negotiates access to these facilities. Device discovery alone never authorizes access. If a queue requires a kernel wakeup under load, a strict no-syscall path must return control to an authorized caller or decline that configuration.

## 4. What an extension must declare

Treat an extension as a checked implementation of an operation with a visible dependency list. It may be made of other extensions. Its source and generated code must be inspectable.

| Interface field | Question it answers |
| --- | --- |
| Inputs, outputs and equations | Which values and observations must agree across implementations? |
| Machine requirements | Which features, alignments, registers, ABI and privilege level are required? |
| Memory footprint | Which byte ranges may be read or written? Who owns them and for how long? |
| Ordering and visibility | What is atomic? Which ordering, coherence or device barriers are required? |
| Effects and dependencies | Can this call an allocator, scheduler, system service, external library or device? |
| Resources | What are the stack, scratch, transfer and retry bounds? Are they worst-case or measured? |
| Slow paths and failure | What happens on exhaustion, contention, unsupported features or interruption? |
| Evidence | Which tests, disassembly, proof obligations and hardware measurements support the claims? |

A composed extension inherits the reachable operations of its dependencies. For sequential work, add operation counts along the path. For alternative branches, take the worst permitted path for a bound. For loops, require a proven iteration bound before claiming a finite count. Peak live memory depends on overlapping lifetimes. Parallel work needs separate totals for work and elapsed time. Unknown costs must remain visible.

## 5. Bounded reservation

This example covers local allocation within a [prepared pool](resource-manager.md#separate-management-from-execution). Reserving physical capacity from the host is a separate operation.

Suppose a query needs space for temporary results. During setup the caller obtains a region with an aligned base, a capacity and an initially zero cursor. It gives one worker exclusive access. The following pseudocode omits the future ownership syntax.

```text
reserve(region, size, alignment):
    require alignment is a supported nonzero power of two
    require region.base satisfies alignment
    require 0 <= region.cursor <= region.capacity
    remaining = region.capacity - region.cursor
    padding = distance_to_next_aligned_offset(region.cursor, alignment)
    if padding > remaining:
        return Full
    if size > remaining - padding:
        return Full
    start = region.cursor + padding
    region.cursor = start + size
    return exclusive_slice(region, start, size)
```

The alignment distance is zero for an already aligned cursor and otherwise `alignment - (cursor mod alignment)`. Subtracting from known capacity before adding protects against an overflowing end offset. Returning a slice requires a lifetime tied to the region. Reset is forbidden until all outstanding slices expire.

For a 64-byte region, cursor 13, alignment 8 and request 16, padding is 3. Return bytes `[16, 32)` and set the cursor to 32. A subsequent request for 33 bytes must return `Full` with the cursor unchanged. Automatic growth would violate the extension's contract.

| Phase | Allowed work | Forbidden on this path |
| --- | --- | --- |
| Setup | Obtain and prepare memory, arrange ownership, choose alignment | Publishing a usable region before initialization |
| Reservation | Reads, arithmetic, comparisons, branches, one cursor update on success | Heap refill, syscalls, locks, unbounded retries or task suspension |
| Exhaustion | Return `Full` to the caller | Hidden allocation or a blocking fallback |
| Reset | Reuse after every view has expired | Invalidating live references |

A region reservation is still a form of allocation. Its claim is **zero general-heap calls during reservation**. The memory was acquired earlier, and the capacity remains a real cost.

## 6. Handoff without a scheduler request

A single producer and a single consumer already running on two cores can transfer one value through a shared slot. Start with an atomic flag set to EMPTY and an uninitialized payload. The producer owns the payload while the slot is empty. The consumer owns the published value while it is full. Both workers must retain access to coherent shared memory for the entire exchange.

The following is a design experiment for a future memory model with acquire and release operations. A first implementation can use sequentially consistent atomics.

```text
try_send(slot, value):
    if load_acquire(slot.flag) != EMPTY:
        return Busy(value)
    write(slot.payload, value)
    store_release(slot.flag, FULL)
    return Sent

try_receive(slot):
    if load_acquire(slot.flag) != FULL:
        return Empty
    value = take(slot.payload)
    store_release(slot.flag, EMPTY)
    return Received(value)
```

The first release and matching acquire publish the payload. The second pair prevents the producer from overwriting it before the consumer finishes reading. This protocol relies on exactly one producer and one consumer, exclusive ownership of each endpoint, correct initialization, and no interruption that abandons a partially transferred value. Adding another producer requires a different protocol.

| Primitive | Candidate x86-64 mapping | Candidate AArch64 mapping |
| --- | --- | --- |
| Acquire load of an aligned 32-bit flag | Ordinary 32-bit `MOV` load with compiler ordering | `LDAR` using a W register |
| Release store of that flag | Ordinary 32-bit `MOV` store with compiler ordering | `STLR` using a W register |

These mappings assume normal, coherent, cacheable memory and the applicable architecture ordering rules. They require validation against the future language memory model. Device memory and non-temporal accesses need separate rules.

With an inline payload and no hidden helpers, one attempt needs no OS wakeup, kernel wait or explicit task switch. A cache line may still migrate between cores. A descheduled consumer can leave the slot full indefinitely. Return control to the caller on a failed attempt. A separate extension can choose bounded spinning, scheduling other work or requesting an OS wait. The last policy introduces a service dependency that must appear in its effect and cost report.

## 7. Inspect the emitted path

The proposed annotations below apply to a selected machine implementation. They are design sketches, outside the [Core grammar](core.md#3-grammar).

```axiom
@target(arch = x86_64, requires = [sse2])
@forbid(syscall, heap_call, task_suspend, blocking_wait)
@resources(stack <= 256)
fn score16(a: vec<i8,16>, b: vec<i8,16>) -> i64 effects(pure) {
    return dot(a, b);
}
```

A prospective `axiom inspect` report should distinguish the following categories.

- **Static facts** include the selected implementation, instruction features, stack bound, call graph, reachable helper routines and explicit forbidden operations.
- **Conditional facts** include buffer residency, available stack, enabled CPU state, valid incoming pointers at foreign boundaries and device ownership.
- **Measured observations** include cycles, instructions retired, cache misses, context switches, faults, energy and latency percentiles on a named machine.
- **Unknowns** include unmodeled firmware behavior, contention and opaque dependencies. A strict build rejects an unknown that could violate a required bound.

Check restrictions after lowering and linking as well as at the source level. A compiler-generated division helper, stack probe, profiling hook, allocator fallback or panic reporter can introduce work the source never mentioned. Resolve indirect calls to an allowed target set or fail closed. If a trap path prints through a syscall, it violates an unconditional syscall ban. A restricted variant can return a typed failure to its caller, or prove that the path is unreachable.

The scope here is the function and its reachable callees. The entry stub, startup and outer error handler have separate reports. A program-wide claim must include them all.

## 8. How to test the hardware-first claim

For the same kernel compare a caller-provided buffer, the bounded region, an ordinary heap allocator and a deliberately forced refill. Separate setup, steady-state work, exhaustion and teardown. Keep the correctness oracle and input distribution identical. Compare a direct call with a cooperative handoff and an OS-thread handoff in a separate experiment.

Inspect binary calls and instructions, trace system calls, count scheduler events and faults, and sample hardware counters where the host permits it. Collect timing separately from intrusive tracing. Use both warm and cold memory and test under contention. Report costs shifted into startup or polling, including any dedicated cores. See [measurement protocol](evaluation.md#isolating-hardware-and-runtime-costs).

Even in the absence of explicit system calls or voluntary yields, an OS can preempt a process. Interrupts, page faults, cache contention, thermal constraints and virtualization can delay execution. Hard real-time claims require a specified platform and scheduling analysis in addition to source restrictions.
