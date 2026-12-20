# AXIOM

**A proposed hardware-first, AI-native systems programming language.**

AXIOM is an independent language design. Its first demanding application will be a new database built from scratch in AXIOM. The language must also be useful for storage engines, compilers, numerical kernels and services that have nothing to do with databases.

**Design draft 0.1 · Documentation only.** There is no compiler release, working build command, benchmark result or verified executable yet. All syntax, interfaces and targets below are proposals.

## Foundational requirement

**Hardware-native execution with optional OS services.** AXIOM should compile application logic to native instructions and let developers choose which operating-system services each path may use. On supported machines, a worker can use authorized buffers and device queues directly. The host still controls access, isolation and recovery.

An application should also be able to **reserve, expand and release hardware resources while running**. The proposed [AXIOM Hardware Resource Manager](docs/resource-manager.md) negotiates leases for CPU, memory and devices. Workers draw from prepared pools. A database can add capacity during a burst and return it once outstanding operations finish.

The performance goal is the highest sustained useful throughput that meets the application's latency, correctness and resource limits. The [evaluation plan](docs/evaluation.md#dynamic-reservation-experiments) counts the cost of reserving, moving and releasing resources.

## Start with the machine

A developer writing a latency-sensitive loop should be able to ask **“Can this call enter the kernel, obtain more memory, block or yield?”** The answer should cover the slow path and compiler-generated helpers as well as the visible source.

AXIOM starts with the operations available on a specific processor in a specific privilege mode. Extensions compose those primitives into memory regions, queues, scheduling policies and device operations. An application chooses the facilities it needs. A target-bound function can require exact hardware features and reject incompatible machines. Portable callers can select equivalent variants with a common contract.

For example, an application can obtain memory from Linux during setup, use a bounded region for each query and explicitly handle exhaustion. The reservation path can forbid heap calls and syscalls. It still runs on a processor subject to cache misses, page faults and preemption. Static restrictions and measured latency belong in separate reports.

**Start with [Hardware primitives and extension design](docs/hardware.md)** for the machine-to-application model, latency sources and proposed inspection tools.

## One application, two execution contexts

An AXIOM build should be able to produce a normal executable and a **companion kernel extension for that application**. The existing OS stays in control. The compiler checks which selected functions can run at a supported kernel hook and generates a matching user-space path.

For example, a service could filter irrelevant telemetry on its own socket before the OS queues messages and wakes a worker. The application still handles validation, business logic and unfamiliar inputs. The build should explain which work moves, how the extension is scoped and when using it pays off.

See [Application-specific kernel extensions](docs/kernel-extensions.md) for the proposed Linux eBPF target, deployment controls and break-even calculation.

## The central idea

A programmer should be able to say what a computation means, what resources it may use and which properties a replacement must preserve. A compiler, a human or an AI system can then propose a faster implementation. The same checks apply regardless of who wrote it.

Consider scoring a four-dimensional signed-byte vector.

```axiom
fn score(a: vec<i8,4>, b: vec<i8,4>) -> i64 effects(pure)
    ensures result >= -65024 && result <= 65536
{
    return dot(a, b);
}

fn main() -> i64 effects(stdout) {
    let query = [2, -1, 3, 4];
    let item  = [1,  2, 0, 5];
    emit(score(query, item));
    return 0;
}
```

The expected output is `20` followed by a newline. The exit status is zero.

- **Shape is part of the type.** A three-lane item is rejected before execution.
- **Arithmetic has a precise meaning.** Each product is widened before accumulation. A backend that silently saturates intermediate values is incorrect.
- **Effects are visible.** The scoring function cannot print or read process arguments. The entry point explicitly requests output.
- **Contracts travel with the function.** The first implementation would check the range at runtime. A future proof checker could discharge it once for every input. The range alone cannot establish that the score is correct.
- **An agent can ask for help.** Replacing the return expression with `?score` requests a typed diagnostic containing the expected result, inputs, effects and obligations. An unresolved hole prevents a build.

The [worked lowering](docs/architecture.md#one-operation-through-the-compiler) and [proof example](docs/assurance.md#what-a-dot-product-proof-must-show) follow this same operation to the hardware.

## What would make AXIOM worth adopting?

| Developer need | Proposed mechanism | Evidence we would require |
| --- | --- | --- |
| Predictable native speed | Explicit representation, bounded memory, target-specific schedules | Tail latency, throughput, memory and energy against tuned baselines |
| Fast, trustworthy AI edits | Typed holes, structured diagnostics, explicit authority and independent checks | More correct repairs per unit of time under the same model and tool budget |
| Reliable low-level code | Ownership, bounded views, checked arithmetic, explicit failure and resource contracts | Negative tests, cross-target agreement and separately identified proofs |
| Long-lived software | Stable value semantics, versioned byte formats and replaceable backends | Old data read on new targets, migration and rollback tests |
| Small edit cycles | Dependency-aware checking, reusable code and proof artifacts | Cold and incremental latency on published edit traces |
| Freedom to choose hardware | Scalar reference behavior, legal specialization and capability discovery | Equivalent observable results with acceleration forced on and off |

No language wins every workload. AXIOM should earn adoption by demonstrating specific advantages against credible competitors while making costs and assurance limits visible. [Evaluation plan](docs/evaluation.md)

## Architecture at a glance

```text
 Human source, agent edits and contracts
                   |
          Parser and type checker --------> Structured diagnostics
                   |
        Typed operations and effects -----> Reference interpreter
                   |
        Safety and contract obligations --> Evidence checker
                   |
       Target selection and scheduling
           +----------------------------+
           |                            |
    Native executable       Optional OS extension object
           |                            |
      User process             Authorized kernel hook
           |
           +---- Management tasks ----> Optional resource manager
           |                                     |
           +---- Request workers -----> Leased pools and queues
```

The diagram follows a program from source down to the machine. The manager prepares resources outside the request loop. Workers use the resulting leases directly. The hardware requirements flow in the opposite direction, constraining which extensions the compiler can select.

The first proposed backend writes x86-64 Linux machine code directly. A portable reference interpreter defines a second execution path for comparison. The longer-term goal is a self-hosted compiler, a small optional runtime and libraries for real systems work. Target-bound extensions make hardware dependencies explicit. Portable operations keep the same semantics across backends.

## Design handbook

| Document | What it settles or explores |
| --- | --- |
| [Hardware primitives](docs/hardware.md) | What executes on the machine, where delays arise and how extensions compose |
| [Dynamic hardware reservation](docs/resource-manager.md) | Admission, hardware leases, adaptive scaling, safe release and failure handling |
| [Application-specific kernel extensions](docs/kernel-extensions.md) | Compiling selected functions for the existing OS, lifecycle, fallback and performance |
| [Core language](docs/core.md) | The proposed first implementable subset, grammar, types, contracts, effects, errors and program behavior |
| [Compiler and hardware](docs/architecture.md) | From machine instructions to the toolchain, native ABI, caching, bootstrapping and porting |
| [AI-native programming](docs/ai-native.md) | How agents query the compiler, how numerical kernels behave and where models are allowed |
| [Systems programming](docs/systems.md) | Planned ownership, allocation, concurrency, capabilities, device access and interoperability |
| [Verification and trust](docs/assurance.md) | What each check establishes, what remains trusted and how to reject incorrect transformations |
| [Future database requirements](docs/database.md) | Requirements the database will place on AXIOM, including durable storage and deterministic search |
| [Conformance cases](docs/conformance.md) | Concrete programs, expected results, rejection cases and backend comparisons |
| [Performance and evaluation](docs/evaluation.md) | Competitors, measurement rules, proposed targets and conditions for making claims |
| [Delivery sequence](docs/roadmap.md) | Milestones, decisions, open questions and criteria for moving forward |

## How to read this draft

**Core** describes a proposed, testable first language version. **Planned** describes later capabilities whose syntax and implementation can change. **Experiment** identifies a hypothesis that must earn its place through measurements. Only the [Core specification](docs/core.md) defines Core program behavior. The [conformance cases](docs/conformance.md) illustrate those rules.

To propose a language change, include a motivating program, the rule being changed, a case that must be rejected, impact on existing code and a way to test the result. To propose a faster backend, include a counterexample that would expose an incorrect optimization.
