# Application-specific kernel extensions

[Handbook](../README.md) · **Proposed compiler feature beyond Core** · Design only

An AXIOM build should be able to produce a normal application **plus a companion extension for the running OS kernel**. The existing operating system keeps control of processes, memory, scheduling and devices. Only explicitly selected functionality runs at an authorized kernel interface. The application can be deployed and updated without replacing the OS or rebooting the machine.

The practical question is **where can a small operation avoid more work than it adds?** For example, a kernel hook can reject an irrelevant event before the OS queues it, wakes a worker and copies the event to the process. Moving ordinary arithmetic from a user-space buffer into the kernel can add a new boundary crossing and slow it down.

## One source tree, two execution contexts

```text
AXIOM application + explicitly selected functions + deployment policy
                              |
                 Type, effect and cost checks
                    /                    \
             Host compiler          Extension compiler
                    |                     |
          Normal application       Kernel extension object
          + reference path         + interface manifest
                    |                     |
              User process        Authorized OS hook
                    |                     |
                    +---- Existing OS ----+
                              |
                           Hardware
```

The application owns the business logic. The extension performs a bounded operation where the OS already has the data or where a supported service can combine repeated work. Every extension has a user-space reference implementation and an explicit policy for hosts without the capability.

A proposed command would be `axiom build feed.ax --extension linux-ebpf`. The build itself runs unprivileged and does not install or activate kernel code.

| Proposed output | Purpose |
| --- | --- |
| `feed` | Native application, reference behavior and host-side activation checks |
| `feed.bpf.o` | Compiled functions for the declared Linux hook |
| `feed.extension.json` | Compatible interface versions, hook, resource limits, permitted operations, scope and fallback policy |
| `feed.extension.report` | Why each function is eligible, static bounds, remaining host checks and proposed measurements |

These names illustrate an interface. The initial target proposal is Linux eBPF because it supports restricted programs at defined OS hooks and applies a kernel verifier at load time. Other operating systems require their own supported extension interfaces. A Linux kernel module would be a separate privileged target with a different review process.

## Choosing an extension mechanism

| Application need | Candidate mechanism | Important constraint |
| --- | --- | --- |
| Decide whether an event belongs on an application-owned socket | Restricted program attached to that socket | The OS defines the input view and permitted decisions |
| Count or summarize events at an available application-scoped hook | Bounded kernel-side counters with periodic reads | Include synchronization, loss and readback costs |
| Combine many storage requests | First compare existing asynchronous and batched OS interfaces | A normal batched API may eliminate the overhead without custom kernel code |
| Add a service with no supported hook | Separately reviewed native extension or driver on a managed platform | Requires explicit operator authorization, kernel compatibility, maintenance and isolation analysis |
| Score vectors already present in process memory | Native user-space SIMD | A kernel transition adds cost without avoiding data movement |

An extension can run when the kernel invokes a hook. A normal application cannot invoke an arbitrary kernel function by annotating a call. A request-driven service needs an actual OS-supported interface, a versioned request format, validated arguments and an explicit completion contract.

## Worked example — filter an application event stream

Suppose a service receives optional telemetry from many topics on a dedicated datagram socket. This instance only uses topic 7. Its existing user-space decoder discards valid events for all other topics. Can that decision happen before the socket queues the datagram?

The following syntax is exploratory. `EventView` is a bounded view supplied by a target adapter. `Pass` delivers the original datagram intact. `Skip` suppresses delivery only to this socket.

```axiom
@kernel_extension(hook = linux.socket_filter, scope = owned_socket)
@resources(heap = 0, blocking = false)
fn select_topic(event: EventView) -> Delivery effects(pure) {
    if !event.has_valid_v1_header() {
        return Pass;
    }
    if event.topic() == 7 {
        return Pass;
    }
    return Skip;
}
```

The adapter must establish the byte offsets, byte order, lengths and protocol version it can interpret on the actual hook. Invalid, short, encrypted or unfamiliar inputs go to the normal application decoder when classification is uncertain. The reference decoder remains responsible for validation and authorization. The fast path must never drop an event the application needs to process, log or count.

| Input | Extension action | User-space behavior |
| --- | --- | --- |
| Valid event for topic 7 | Deliver the entire message | Validate and process |
| Valid event for topic 9 | Skip delivery to this socket | Reference path would discard it |
| Short or unknown header | Deliver the entire message | Existing decoder decides how to handle it |
| Extension unavailable | No early filtering | Process every message through the reference path |

For a fixed, identical input trace, compare the resulting application events, ordering requirements, counters and errors. Early filtering intentionally changes socket queue occupancy and wakeup behavior. Under overload it can also change which packets the OS drops. Measure those effects separately. An application requiring raw traffic accounting cannot use this optimization unless that accounting is preserved.

## Compiler responsibilities

1. **Select explicitly.** A developer marks a candidate region and names its hook and scope. A profiler or AI assistant may suggest candidates. Deployment authority always comes from the operator.
2. **Check the complete reachable code.** Include helper functions and compiler-generated paths. The first profile permits bounded reads, fixed-size values and approved decisions. Reject unbounded work, general heap allocation, blocking calls, recursion, arbitrary pointers and implicit logging.
3. **Separate the two execution contexts.** Generate a normal host implementation and lower the restricted variant to the selected OS interface. Never copy process pointers or native object layouts across the boundary. Define widths, limits, byte order and versioning for exchanged data.
4. **Check failure paths.** Core traps normally write a diagnostic and exit the process. That behavior is invalid in a kernel hook. Require proof that a trap cannot occur or an explicitly equivalent path that hands the original input back to the host for handling. Reject unresolved cases.
5. **Emit an auditable manifest.** Include the program type, permitted attachment point, resource owner, required helpers, maximum input reads, stack and state budgets, build identity, compatible host versions and failure behavior.
6. **Validate at deployment.** Check the running kernel's features and policy. Obtain acceptance from its verifier where available. Compiler acceptance alone cannot establish host compatibility. Kernel acceptance alone cannot establish application correctness.

## Activation, updates and rollback

The host uses an operator-approved deployment mechanism. Scope each attachment to an explicitly owned resource. The initial design permits a dedicated application socket and excludes machine-wide hooks. Do not grant the application broad kernel-management privileges as a side effect of compiling it.

| State | Required behavior |
| --- | --- |
| Built | Artifacts exist. Nothing is attached |
| Validated | The host supports the requested interface, resource owner and policy |
| Active | Report the exact extension revision and active resource. Keep host validation enabled |
| Unavailable | Use the declared fallback for optional acceleration. Refuse startup if a required property cannot be provided |
| Retiring | Stop admitting new work to the old revision, drain outstanding state, detach and release resources |

For the stateless example, route uncertain events to user space during an update. Keep the reference path valid across both revisions. If the platform cannot switch safely, quiesce the resource before changing it. A failed update must leave either the last compatible revision or a functioning fallback. Test repeated activation, process exit and resource reuse. Never leave stale policy attached to another application's resource.

Stateful extensions need an additional protocol for ownership, synchronization, versioned state migration and recovery after process exit. Defer them until the stateless lifecycle is reliable. A kernel extension must not become the sole source of durable transaction state.

## When does it pay off?

Let `N` be the offered events per second, `r` the fraction safely skipped, `C` the average CPU time avoided per skipped event, `H` the extra classification time per offered event and `M` the management cost per second. Use the same units throughout.

```text
estimated CPU time saved per second = N × (r × C − H) − M
break-even skip fraction            = (H + M / N) / C
```

For a hypothetical million events per second, 500 ns of avoidable work per skipped event, 50 ns of hook work per event and negligible management overhead, the break-even fraction is 10%. At 80% skipped the estimate is 350 ms of CPU time saved per second. At 5% skipped the extension costs an extra 25 ms per second. These are arithmetic examples. Queueing, contention, batching, drops and cache effects require measurement.

**Peak performance means the highest sustained useful work that satisfies the application's constraints.** A busy-waiting core can report 100% utilization while completing zero requests. Measure the bottleneck with a matched workload and disclose the assumptions behind any estimate of attainable throughput. A compiler cannot guarantee 100% of every hardware resource or universally faster execution.

## Acceptance tests

- Run the same trace through the reference path and the restricted variant. Include malformed inputs, protocol upgrades, boundary lengths and inputs that must always be delivered.
- Reject a candidate with an unbounded loop, a prohibited helper or a possible unhandled trap. Reject a manifest requesting another application's resource.
- Exercise missing features, verifier rejection, denied activation, stale interface versions, rollback, abrupt process exit and cleanup. Record which implementation actually ran.
- Compare a tuned user-space baseline, the best relevant built-in OS facility and the custom extension. Sweep selectivity from 0% through 100% and test both idle and overloaded systems.
- Record useful throughput, p99 latency, copies, wakeups, system calls, CPU time across the process and kernel, memory, energy and losses. Charge setup and update costs separately. Keep the extension optional when it loses.

See the [measurement plan](evaluation.md#application-specific-kernel-extensions) and Linux documentation for the [BPF verifier](https://docs.kernel.org/bpf/verifier.html) and [socket filtering](https://docs.kernel.org/networking/filter.html).
