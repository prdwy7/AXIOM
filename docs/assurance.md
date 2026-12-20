# Verification and trust

[Handbook](../README.md) · **Core checks and planned verification**

The word “verified” needs a precise object, statement, checker and set of assumptions. Checking a source property, validating one optimization and proving properties of an executable answer different questions. A build report should name each separately.

## Evidence levels

| Evidence | What it establishes | What remains open |
| --- | --- | --- |
| Parsing and static checks | The program passes the implemented grammar, type, shape and effect rules | Soundness of those rules and their implementation |
| Runtime guards | An executed operation met a checked condition or produced a defined trap | All paths that have yet to execute |
| Differential tests | Selected independent executions agree on the cases tried | Unseen cases and shared mistakes |
| Source proof | A stated theorem holds under the specified source semantics and assumptions | Fidelity of parsing, lowering, code generation and libraries |
| Translation validation | A particular transformation preserves the stated observations under a model | Other transformations and the correctness of that model |
| Machine-level evidence | The modeled instructions meet an identified property under explicit preconditions | Loader, platform, devices, environmental assumptions and model fidelity |

**Core goal.** Type checking, checked execution, runtime contracts and independent tests. All proof and translation-validation capabilities are later work. The following argument still needs machine checking.

## What a dot product proof must show

Let the inputs be signed bytes `a[i]` and `b[i]` of equal length `N`, with `1 ≤ N ≤ 256`. The desired result is the mathematical sum of pairwise products. There are at least three distinct obligations.

### 1. Range safety

For each lane the greatest product is `(-128) × (-128) = 16384`. The smallest is `(-128) × 127 = -16256`. The sum of any `k` distinct products lies between `-16256 × k` and `16384 × k`.

| Lanes | Minimum | Maximum |
| --- | ---: | ---: |
| 1 | −16,256 | 16,384 |
| 4 | −65,024 | 65,536 |
| 256 | −4,161,536 | 4,194,304 |

A signed 32-bit accumulation is sufficient across Core. A signed 16-bit pair sum is unsafe. Two products of `(-128) × (-128)` sum to `32768`. Saturation produces `32767` and wrapping produces `-32768`. Either violates the language rule, even if the final result is widened to 64 bits.

### 2. Functional correctness

For a scalar loop, record the invariant that immediately before iteration `i`, the accumulator equals the sum over indices `0` through `i - 1`, and `0 ≤ i ≤ N`.

1. At entry, the empty sum is zero.
2. Reading lane `i` when `i < N` is legal. Correct signed extension and multiplication produce exactly its mathematical contribution.
3. Adding that contribution preserves the invariant for `i + 1`. The range argument makes the addition safe.
4. `N - i` decreases to zero. At exit the accumulator equals the complete sum.

For a tiled implementation, prove the vector blocks and scalar tail form a disjoint cover of all lane indices, that every product uses the correct pair and that every reduction intermediate fits. A constant zero implementation satisfies the range contract but violates the functional statement. Tests and proof obligations must distinguish them.

### 3. Machine behavior

Allocate buffers with exactly `N` readable bytes at the end of a mapped page. A vector implementation that unconditionally loads a wider final block could fault while the reference finishes. Check actual access widths, alignment, extension signs, register preservation, feature guards and the returned representation. Arithmetic correctness alone cannot justify that load.

## Contracts and proof obligations

Each `requires` creates an obligation for the caller. Inside the function it becomes an assumption after the guard succeeds. For each return, prove the postconditions under the path conditions. Loops may need an invariant. A claim of termination additionally requires a decreasing measure or an equivalent argument.

A future proof mode should distinguish “the result is correct if returned” from “the function returns for every permitted input.” A false precondition can make a theorem vacuous. Check that the allowed input set is inhabited and supply boundary examples.

| Outcome | Proposed action |
| --- | --- |
| Proved with accepted evidence | Record statement, dependencies, checker and assumptions. Remove only guards justified by the proof |
| Refuted | Present a counterexample and replay it where possible |
| Unknown or timeout | Retain the runtime guard if allowed, otherwise fail the requested proof build |
| Unsupported external operation | Expose an explicit assumption or reject the assurance request |
| Invalid or stale certificate | Reject evidence and recompute or fail |

A runtime guard cannot replace every theorem. For example, a single execution cannot establish absence of a data race across schedules. An assurance policy must prohibit silent downgrades.

## Proposed proof architecture

1. Define executable semantics for the supported subset. Version integer, memory, effect and failure rules.
2. Derive explicit obligations from the checked program. Record their source spans and precise assumptions.
3. Let solvers, optimization passes and AI assistants suggest invariants, rewrites or proof terms. Give these producers no authority to approve their own claims.
4. Check the evidence with a small independently reviewable verifier. Unsupported solver results remain assumptions unless independently reconstructed.
5. Bind evidence to the program, dependencies, statement, semantics version and target when relevant. Reject reuse if a required input changes.
6. Publish a coverage report listing proven properties, remaining guards, open obligations, foreign calls and platform dependencies.

A source checker initially trusts the connection between source text and the formal representation. A backend validator initially trusts an instruction model. Neither removes the need to inspect startup code, linking, operating-system interfaces and any unsafe libraries. State that trusted base for every claim.

## Tests that challenge the checker

Deliberately swap signed and unsigned loads, drop the final lane, replace a checked addition with wrapping arithmetic, move output across a failing assertion and reuse evidence after changing an input type. The appropriate checker or test must fail in each case. Track undetected mutations as gaps. Release claims must be limited to properties with an identified validation path.
