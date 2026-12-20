# AI-native programming

[Handbook](../README.md) · **Proposed Core tooling and planned extensions**

AXIOM should work without a model, a network connection or a subscription. AI-native design has three distinct purposes. Agents need a precise interface to the language, numerical workloads need predictable operations, and applications that call models need an explicit trust boundary.

## The hole protocol

A developer can write a partial program that states the type, effects and constraints before choosing the algorithm. A hole is an expression left for a person or an automated tool to fill.

```axiom
fn score(a: vec<i8,4>, b: vec<i8,4>) -> i64 effects(pure)
    ensures result >= -65024 && result <= 65536
{
    return ?score;
}

fn main() -> i64 effects(stdout) {
    emit(score([2, -1, 3, 4], [1, 2, 0, 5]));
    return 0;
}
```

The proposed `axiom check --json score.ax` command should fail with a diagnostic like the following. The example illustrates the proposed interface.

```json
{
  "schema": "axiom.diagnostics/1",
  "ok": false,
  "diagnostics": [
    {
      "code": "E_HOLE",
      "message": "Unresolved expression ?score",
      "file": "score.ax",
      "line": 4,
      "column": 12,
      "endLine": 4,
      "endColumn": 18,
      "function": "score",
      "expected": "i64",
      "bindings": [
        {"name": "a", "type": "vec<i8,4>", "mutable": false},
        {"name": "b", "type": "vec<i8,4>", "mutable": false}
      ],
      "allowedEffects": [],
      "requires": [],
      "ensures": ["result >= -65024 && result <= 65536"]
    }
  ]
}
```

Positions are one-based and the end is exclusive. Use the exact file revision that produced the diagnostic. If a type is genuinely unconstrained, report `null` for `expected`. Report active lexical bindings only. Values, environment contents and unrelated source files are unnecessary for this interface.

A machine client should branch on the schema version and diagnostic code. Human prose can change. New optional fields can be added within a version. Breaking interpretation changes require a new version. Keep machine output separate from progress logs.

| Code | Action a tool can propose |
| --- | --- |
| `E_HOLE` | Supply an expression that satisfies the available context |
| `E_TYPE` | Correct an operator, argument type or returned value |
| `E_SHAPE` | Reconcile dimensions at the producer and consumer without silently discarding data |
| `E_EFFECT` | Remove unauthorized work or request a separately reviewed interface change |
| `E_RANGE` | Correct a literal or make the intended representation explicit |
| `E_FLOW` | Supply a missing return or remove unreachable statements |
| `E_NAME` | Resolve an unknown, duplicate or invalid binding |
| `E_SYNTAX` / `E_LEX` | Correct malformed syntax or an invalid token |

### A repair that passes the wrong test

`return 20;` fits the type, obeys the effects, satisfies the range and passes the example in `main`. It fails for the all-zero vector. This is why the diagnostic is context for a repair, never a certificate of intent.

A stronger workflow supplies an independent definition of the operation, such as exact summation of signed products. The agent proposes `dot(a, b)`. The host then performs the following checks.

1. Verify the edited source revision and restrict the patch to the intended hole.
2. Recheck all affected callers. Reject new authority, disabled checks, weaker contracts and edits to the test oracle unless explicitly reviewed.
3. Run independently authored edge cases, generated cases and a held-out set. Include zero, mixed signs and both byte extremes.
4. Compare reference execution with native execution. Run any requested proof checker in a separate process with explicit time and memory limits.
5. Report the patch, failed obligations, evidence and cost. A timed-out or incomplete proof stays unresolved.

The host decides which tools an agent may call. Checking text requires no authority to execute it. Running generated programs should use an isolated host with resource limits and explicit access to files, devices and networks. Effect annotations constrain language operations. The operating system must enforce isolation.

## Numerical computing

**Core** starts with signed byte vectors and an exact integer dot product. A concrete dimension catches a class of errors before execution and allows a backend to specialize without changing the source.

**Planned** extensions would introduce symbolic dimensions, bounded dynamic shapes, strided views and quantization metadata. A kernel that accepts `[batch, features]` and weights `[features, outputs]` must establish equality of the shared dimension. A loader must check dimensions supplied by an external file before exposing a typed view.

| Property | Required design choice |
| --- | --- |
| Element arithmetic | State storage type, compute type, accumulation width and conversion rules independently |
| Quantization | Make scale, zero point, axis and rounding visible. Prevent accidental mixing of incompatible encodings |
| Layout | Separate logical axes from row-major, tiled and device-specific representations |
| Reproducibility | Exact operations must produce identical results. A future floating-point policy must specify rounding, exceptional values and reduction order |
| Approximation | Require an explicit error contract, domain, reference calculation and rejection criterion |
| Placement | Account for transfer, synchronization, memory limits and fallback before dispatch |

For example, changing a signed byte to unsigned changes a negative feature into a large positive value. A backend using unsigned hardware must compensate exactly or decline that instruction. An accelerator that only supports approximate inference cannot silently implement an exact kernel.

## Models inside applications

**Planned.** Represent model invocation as an effectful library operation. A request has an authorized endpoint or local model handle, input classification, bounded output shape, deadline, cancellation behavior and spending limit. Return an explicit success or failure value.

A model response is untrusted data. Validate its structure, bounds and domain rules. Never turn generated text into executable code, a database mutation or a new capability without an independent authorization step. Keep prompts, credentials and sensitive payloads out of ordinary build logs.

For repeatable processing, record the accepted result and permitted provenance alongside the event that consumed it. Model identity and a random seed alone cannot guarantee replay. A future database can replay an accepted value without calling a remote model during recovery.

## Resource advice

A model can recommend a bounded change to the [hardware resource manager](resource-manager.md#adaptive-policy). Give it aggregate telemetry, the active generation, allowed resource ranges and the optimization objective. Its output should identify the suspected bottleneck, a proposed target, an observation period and a rollback condition. Keep live handles, application data and credentials outside that interface.

For example, when memory bandwidth is saturated and additional workers increase p99 latency, a model might recommend fewer workers or better placement. The deterministic controller checks the proposal against the latest grant, validates permissions and tests a bounded change. Reject stale, unsupported or over-budget suggestions. If the model times out, continue with ordinary policy. No model call belongs on the per-request path.

Compare model-assisted tuning with fixed allocations and deterministic scaling under the same workload and budgets. Include inference time, energy, failed changes and recovery costs.

## Research questions

- Do typed holes improve correct completion under an equal inference budget?
- Can a compiler expose the smallest useful context without revealing unrelated proprietary code?
- Which scheduling choices can an agent safely search when correctness is checked independently?
- Can a proposed proof be verified much more cheaply than it was generated?

The [evaluation plan](evaluation.md#agent-assisted-development) defines how to test these questions.
