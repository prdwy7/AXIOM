# Performance and evaluation plan

[Handbook](../README.md) · **Experiments and acceptance criteria** · No benchmark results yet

AXIOM should compete on observable outcomes. Every claim must state the task, competing implementation, machine, constraints, evidence and exceptions. A fast microbenchmark supports a claim about that kernel. It cannot establish that an entire language is faster than every alternative.

## Questions and baselines

| Question | Comparison | Primary measures |
| --- | --- | --- |
| Can a checked kernel reach native speed? | Optimized Rust, C or C++ and Zig with equivalent arithmetic and checks | Cycles per element, throughput, p99 latency, code size |
| Can predictable memory beat hidden fallback costs? | Equal-capacity region implementations and tuned allocators in each language | Heap calls, faults, peak memory, tail latency and exhaustion behavior |
| Can typed compute simplify device use? | A tuned device library or handwritten kernel plus its host-side path | End-to-end latency, energy, transfer volume, numerical error |
| Does low-level control improve service behavior? | Matched synchronous, threaded and asynchronous implementations | Throughput at a fixed latency budget, cores consumed, dropped requests |
| Is development faster? | Equivalent projects and edit sequences in mature toolchains | Time to first diagnostic, incremental check, debug build and executable |
| Can proofs and AI tools reduce repair effort? | Conventional tests, contract tooling and an available proof-oriented system on shared tasks | Correct completions, missed defects, review time and proof coverage |

Use a pinned comparator release or commit. Where a research language such as Rattle can run a shared task, record the exact supported subset and assumptions. Mark unsupported comparisons as unavailable. Do not import performance or verification claims from promotional material.

## Isolating hardware and runtime costs

Measure the [hardware model](hardware.md) by changing one property at a time. Use a same-language control first. Cross-language comparisons come after the path is understood.

| Experiment | Variants | Required observations |
| --- | --- | --- |
| H1 · Memory | Caller buffer, fixed region, warm heap, forced refill | Reservation latency, bytes retained, calls, minor and major faults, failure behavior |
| H2 · Privilege transition | Local work, an actual inexpensive syscall, same useful work batched | Calls per operation, cycles, user and kernel time. Verify the library did not use a user-space shortcut |
| H3 · Scheduling | Inline call, cooperative handoff, two workers exchanging the same item | Handoffs, voluntary and involuntary context switches, queue latency, CPU occupancy |
| H4 · Locality | Cache-resident, beyond last-level cache, remote memory when available | Working set, cache and translation misses, bandwidth and placement |
| H5 · Computation | Scalar, baseline vector, optional device | Identical results, tail handling, dispatch, copying and synchronization costs |
| H6 · Contention | One owner, uncontended atomic, contested atomic, blocking wait | Retries, wait time, fairness, CPU consumption and long-tail delays |

For H1, match the backing capacity and include memory preparation, release and reuse in a second end-to-end measurement. For H3, distinguish queue wait from actual CPU execution. Record whether workers share a physical core, and whether threads are pinned. Dedicate a core to polling only when its resource cost is counted. For H5, report kernel-only and host-to-result times together.

**Static evidence** comes from inspecting the exact executable, reachable helpers, dispatch branches and instructions. **Dynamic evidence** can come from Linux syscall tracing, scheduler events, hardware counters and allocator instrumentation. Run instrumented observations separately from normal timing. A trace with zero syscalls in one sample cannot prove the absence of syscalls in all executions.

### Measurement example

A hypothetical batch of 1000 records incurs one service request taking 8 microseconds and 200 microseconds of computation. Its average service cost is 8 nanoseconds per record. A record waiting for a batch to fill can still suffer far more than 8 nanoseconds of additional latency. Report the waiting distribution and throughput separately. The numbers in this example illustrate arithmetic only.

## Application-specific kernel extensions

For the [socket filter experiment](kernel-extensions.md#when-does-it-pay-off), replay an identical offered event trace against three configurations. Compare tuned user-space filtering, the closest existing OS facility and the AXIOM extension. Record the active hook, kernel version, interpreter or JIT mode, queue limits, batching and CPU placement. Count kernel work on every participating core, including work outside the application's own process time.

Sweep event size, arrival rate and the fraction of safely discarded messages. Report total offered messages, intentional exclusions, accidental losses, correct results delivered, useful throughput and tail latency. Run a control where every event must pass. This reveals the cost of the hook when it saves no work.

Find the highest sustained correct delivery rate that meets a fixed p99 latency and loss budget. Compare that rate with an independently measured bottleneck estimate for the same event mix. State the constraining resource and uncertainty. If a run exceeds the estimated ceiling, investigate the model. Never equate CPU utilization with application efficiency.

## Dynamic reservation experiments

Replay the [database scaling trace](database.md#scaling-a-running-database) with identical requests, durability rules, host limits and failure injections. Compare a fixed preferred allocation, a fixed peak allocation, deterministic AHRM scaling and optional AI-assisted tuning. Keep the same maximum budget and disclose how much capacity each run actually holds.

| Question | Evidence |
| --- | --- |
| Did the hot path avoid management overhead? | Trace per-request provider calls, syscalls, allocations, copies and fallback frequency. Include local pool exhaustion |
| Did growth help? | Record time from demand to usable capacity, queue depth, useful throughput and p99 latency before, during and after each change |
| Did shrink return capacity safely? | Record drain time, outstanding operations, retained buffers, actual release time and any stale access |
| Was the resource cost worthwhile? | Integrate granted core-seconds, GiB-seconds and queue-pair-seconds. Include polling, control work, data migration and energy per durable commit |
| Did policy remain stable? | Count reversals, refused grants, cooldown violations, missed deadlines and impact on a competing workload |

For example, holding 12 cores for 30 seconds and 8 for 90 seconds costs 1,080 core-seconds. Keeping 12 cores for the full 120 seconds costs 1,440 core-seconds. The 25% reduction in reserved capacity is useful only if the dynamic run still meets correctness, latency and throughput requirements. These numbers illustrate accounting only.

Run [R01–R09](resource-manager.md#acceptance-cases) with a deterministic provider before using real hardware. Repeat supported cases on the target provider. A leaked grant, invalid access, lost acknowledged write or unauthorized fallback fails the run regardless of performance.

## Reproducible protocol

1. Freeze a specification, input corpus, seeds, output checks and acceptance thresholds before tuning. Compare the same useful work, failure semantics, precision and durability guarantees.
2. Record source revisions, compiler flags, libraries, operating system, CPU and microcode, memory topology, device drivers, power settings, target features, virtualization and resource limits. State unavailable counters or uncontrolled conditions.
3. Verify results against an independent oracle. Include edge cases and costs of required guards. For each language publish a straightforward implementation and, where possible, one reviewed by an experienced user of that language.
4. Separate cold startup, warm steady state, rare slow paths and cleanup. Use a declared warmup and sample count. Alternate or randomize implementation order. Prevent dead-code elimination by consuming and checking results.
5. Capture per-run data from multiple fresh processes. For latency use a controlled offered load, count queue time, timeouts and dropped requests, and avoid hiding stalls by pausing request generation. Publish sample counts for each percentile.
6. Report effect sizes and uncertainty across independent runs, including negative results. Show p50, p95, p99 and maximum where sample size permits. Separate projected limits, mathematical bounds and observations.
7. Publish harness sources, workload definitions, raw observations, analysis commands and known limitations. Reproduce consequential claims on a second physical machine before broadening them.

For exact kernels any result mismatch disqualifies the run. A change to checks, thread count, energy budget or numerical accuracy creates a new comparison. Use equal engineering budgets when evaluating tuning tools.

## Agent-assisted development

Build a held-out corpus of expression completions, dimension errors, missing effects, broken preconditions and incorrect optimizations. Store the intended behavior and tests outside the agent's editable inputs. Include cases that pass a visible example while violating the specification.

Compare plain source, human-readable diagnostics and [structured hole context](ai-native.md#the-hole-protocol). Hold model revision, sampling settings, tool access, prompt budget, retry limit and wall-clock budget constant. Repeat trials. Count hidden-test success, unauthorized edits, weakened contracts, token cost, model calls and human review time. Report first-attempt and bounded-retry success separately. A patch that changes the oracle fails.

## Proposed targets

These are **hypotheses**, subject to revision after baseline data exists.

| Milestone | Candidate target | Important constraint |
| --- | --- | --- |
| Incremental tools | p95 under 100 ms for a single local expression edit | Fixed project size and hardware, warm compiler, include all affected diagnostics |
| Native kernels | Match or exceed an optimized Rust baseline on selected exact workloads | Equal work, checks, features and measured uncertainty |
| Debug builds | Explore the original 5–10× faster build aspiration | Comparable projects and debug information. Report separate clean and warm times |
| Resource restrictions | No reachable prohibited operation in the selected audited path | Include failure paths, compiler helpers and foreign dependencies |
| Cross-target results | Zero mismatches in the exact conformance corpus | Cover forced baseline and every enabled specialized path |
| AI assistance | Improve correct completions per unit of time without increasing unsafe edits | Fixed model and budget, independent held-out tests |

Only promote a target to a release claim with linked measurements. When a design loses on speed, document whether safety, maintainability, energy or latency predictability justifies the cost.
