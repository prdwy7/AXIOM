# Dynamic hardware reservation

[Handbook](../README.md) · **Planned systems feature beyond Core** · Design only

**AXIOM must let an application acquire hardware capacity, use it directly where authorized, and change its allocation while running.** A database should be able to expand its worker pool during a burst and return idle capacity later. Individual requests should be able to use already prepared resources without consulting the operating system for each allocation.

The proposed **AXIOM Hardware Resource Manager (AHRM)** coordinates that lifecycle. Applications that use only ordinary values and arithmetic need no resource manager, background thread or model.

## Separate management from execution

```text
                   Application requirements
                              |
              Control plane — AHRM and providers
              discover, reserve, resize, revoke
                              |
                    validated lease group
                              |
                 Data plane — application
                  worker pools and queues
                    /         |         \
             CPU and RAM   NVMe I/O   NIC or accelerator
```

On a hosted machine the OS, hypervisor or device provider controls access. The control plane negotiates capacity within that authority. A provider can require system calls, driver setup, page registration or a privileged administrator. The data plane uses the resulting handles within their limits.

The choice of **optional OS services** applies to a specified execution path. A worker might submit work to an authorized device queue without a syscall per submission while setup, recovery and teardown still use the OS. A [kernel extension](kernel-extensions.md) executes at a supported kernel hook. Direct queue access executes in the application. Neither requires replacing the host OS.

| Allocation level | Example | When capacity runs out |
| --- | --- | --- |
| Provider reservation | Obtain CPU placement, memory and queue rights from the host | Negotiate another permitted plan or report refusal |
| Application pool | Partition granted capacity among workers on each NUMA node | Redistribute unused capacity or request a resize |
| Local operation | Take a preallocated buffer and a free submission slot | Return `Full` or apply declared backpressure. Never silently refill on a restricted path |

A worker can signal demand through a bounded queue. The controller makes the slower admission decision separately. A function that forbids syscalls must satisfy that restriction even when the demand queue is full.

## Request a range and inspect the grant

The following exploratory syntax describes a database deployment. Each range gives a minimum, preferred quantity and maximum. The runtime can initially grant less than the preferred quantity. The application must inspect the grant before provisioning its workers.

```axiom
@hardware(
    cpu = cores(min = 4, preferred = 8, max = 32, exclusive = required),
    memory = GiB(min = 8, preferred = 64, max = 128),
    nvme = queue_pairs(min = 2, preferred = 4, max = 16),
    gpu = optional
)
@policy(placement = prefer_local_numa, scaling = adaptive)
application Database {
    // Storage and query logic use the admitted resources.
}
```

A request must satisfy `0 <= min <= preferred <= max` in the declared unit. The provider must enforce all mandatory properties, including isolation and locality when required. A preference can be relaxed if the actual outcome is reported. An optional GPU may be absent only when the selected implementation can meet the same application contract without it.

| Resource | What the grant must identify | Limits to disclose |
| --- | --- | --- |
| CPU | Logical processors or physical cores, topology, permitted workers, sharing policy | Affinity alone cannot promise exclusive cores. Account for sibling threads, interrupts and host scheduling |
| Memory | Bytes, NUMA placement, page size, residency and registration status | Virtual address space alone cannot promise resident or device-accessible memory |
| Cache and memory bandwidth | Supported partition or throttling controls and sharing domain | An allocation mask or cap cannot promise a hit rate or sustained bandwidth |
| NVMe | Authorized namespace, queue pairs, depth, registered buffers and persistence operations | Additional queues cannot guarantee more device throughput |
| Network | Interface, permitted queues, buffer ownership and steering rules | A queue grant need not imply exclusive link capacity |
| GPU, NPU or FPGA | Device or partition, memory budget, queue rights and permitted operations | Isolation, preemption, programmability and live resizing vary by provider |

A deployment can offer several explicit plans. For example, a portable service might permit either delegated queues or the OS's batched I/O API. An operation that prohibits kernel entry cannot silently select the latter. Report `Unsupported` for missing mechanisms, `Denied` for policy refusal and `InsufficientCapacity` when a valid request cannot currently be met.

## Leases and ownership

A **lease** is an owned capability for a particular grant. Record the provider, resource identity, owner, permitted operations, quantity, placement, sharing mode, generation and validity period. Record renewal and revocation rules, including whether a provider can reclaim the resource without notice.

The owning handle can move. A worker borrows a bounded view or receives a partition of the grant. Subleases cannot confer more authority than the parent or collectively exceed its capacity. A stale handle cannot access a later grant that happens to reuse the same queue number. Check the generation before accepting a submission and hold a valid borrow through its completion.

| State | Allowed behavior |
| --- | --- |
| Requested | Discover compatible providers and check quotas. No device access yet |
| Preparing | Reserve resources, create queues and validate mappings privately. Undo partial acquisitions on failure |
| Active | Admit work within the granted limits. Renew or request a change |
| Draining | Stop new submissions to retiring resources. Wait for outstanding users, transfers and required durability operations |
| Released | Invalidate handles and return capacity after safe teardown |
| Lost | Fence the affected generation, surface failures and follow the provider's recovery protocol |

Expiry or cancellation stops new use. Neither proves that a device has stopped accessing memory. Retain or quarantine affected buffers until the provider establishes completion or isolation. If a write's outcome is unknown, the application must reconcile it before retrying.

Renew before the provider deadline. A renewal request does not extend a lease until the provider confirms it. On refusal, begin draining while the grant remains valid. For a planned shutdown, explicitly release the group after draining and account for any resource still awaiting provider confirmation.

## Resize a group safely

A database often needs CPU, memory and queues together. Publish the new configuration as a single application-visible generation even when independent providers cannot grant resources atomically.

```axiom
// Control-plane sketch. Quantities are absolute targets.
var group = hardware.reserve(Database.requirements)?;
let current = group.grant();
let next = group.resize(
    expected_generation = current.generation,
    target = Capacity(cores = 12, memory = 72.GiB, queue_pairs = 6)
)?;
```

1. Validate the generation and requested bounds. Check the temporary cost of overlapping old and new allocations against the deployment budget. Reject conflicting updates.
2. Prepare additional capacity before routing work to it. On refusal, unwind partial allocations and keep the previous valid grant. Report any cleanup still pending.
3. For a reduction, stop routing work to the retiring workers and queues. Evict or migrate data while respecting live references. If draining stalls, report `Busy` and retain ownership. Never report capacity returned prematurely.
4. Publish the new grant at a synchronization point. Reject stale submissions. Keep valid records for earlier completions until they have been reconciled. Report the effective allocation and any retained resources.
5. If a provider revokes a required grant, stop affected work. Recover through an explicitly authorized alternative or return an error. The previous allocation is usable only while it remains valid.

Some devices require a reset to change queue counts. A provider must disclose that limitation. An application requiring uninterrupted operation can reject the resize and continue using its existing configuration when safe.

## Adaptive policy

Begin with deterministic thresholds. Observe queue depth, throughput, tail latency, memory pressure, bandwidth, device saturation and energy. Add capacity only when the selected resource is a credible bottleneck. Use separate growth and shrink thresholds, a minimum observation window and a cooldown to avoid oscillation. Bound each step and reserve headroom for recovery.

An optional [AI adviser](ai-native.md#resource-advice) can suggest plans. The controller checks every proposal against quotas, lease validity, locality, safety and spending limits. The application must work without the adviser. See the [database example](database.md#scaling-a-running-database) and [evaluation protocol](evaluation.md#dynamic-reservation-experiments).

## Acceptance cases

| Case | Required observation |
| --- | --- |
| R01 · Only three exclusive cores available | Reject the example's four-core minimum and release provisional allocations |
| R02 · Eight CPUs available through affinity alone | Reject the mandatory exclusivity request unless the provider can enforce it |
| R03 · Queue growth fails after memory preparation | Retain the original valid generation and account for all provisional memory |
| R04 · Shrink with device transfers in flight | Retiring queues reject new work. Buffers remain owned until safe completion |
| R05 · Two controllers resize the same generation | At most one update commits. The other must refresh its view |
| R06 · Lease expires during a write | Fence submissions, protect buffers and surface any uncertain write result |
| R07 · Local pool and demand queue are full | Follow the declared overload policy without a hidden allocation or syscall |
| R08 · Accelerator absent or adviser offline | Continue without the adviser. Use a permitted CPU path if acceleration is optional |
| R09 · Pause, resume and release repeatedly | No leaked resources, stale handles or excess grants after cleanup |
