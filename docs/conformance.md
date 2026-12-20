# Core conformance cases

[Handbook](../README.md) · **Proposed acceptance corpus** · [Specification](core.md)

These are expected behaviors for future tests. They have not been run through an AXIOM compiler. Each case must eventually record the source, argument vector, compiler revision, target, optimization settings and exact observations.

## How to run a case once tools exist

1. Parse and check the source. A negative case passes only when rejected for the designated reason. A crash or unrelated syntax error fails.
2. For accepted cases, run the reference evaluator and compare with the independent expectation below.
3. Build and run the same source on every supported native target. Compare output bytes, trap category and process status. Force each optional accelerated path separately.
4. Preserve the smallest failing input as a regression fixture. Distinguish an unsupported target, a harness timeout, a crash and a language trap.

In the tables, an emitted number includes a trailing LF. A trap means status 70 and the [specified diagnostic](core.md#7-contracts-and-failures) on standard error. Unless stated, expect no other output.

## Expressions and evaluation order

For each row, substitute the expression for `EXPR` in this complete test template.

```axiom
fn main() -> i64 effects(stdout) {
    emit(EXPR);
    return 0;
}
```

| ID | Expression | Expected observation |
| --- | --- | --- |
| C01 | `2 + 3 * 4` | 14 |
| C02 | `-7 / 3` | −2 |
| C03 | `-7 % 3` | −1 |
| C04 | `-9223372036854775808` | −9223372036854775808 |
| C05 | `9223372036854775807 + 1` | Trap `overflow` |
| C06 | `-9223372036854775808 / -1` | Trap `overflow` |
| C07 | `-9223372036854775808 % -1` | Trap `overflow` |
| C08 | `1 / 0` | Trap `division_by_zero` |
| C09 | `lane([-128, 127], 0)` | −128 |
| C10 | `lane([1], -1)` | Trap `bounds` |
| C11 | `lane([1], 1)` | Trap `bounds` |
| C12 | `dot([2, -1, 3, 4], [1, 2, 0, 5])` | 20 |
| C13 | `dot([-128, -128], [-128, -128])` | 32768 |
| C14 | `dot([-128, -128], [127, 127])` | −32512 |
| C15 | `len([127 + 1, 1 / 0])` | Trap `lane_range` before division |
| C16 | `dot([1, 2], [1])` | Reject `E_SHAPE` |
| C17 | `lane([128], 0)` | Reject `E_RANGE` |
| C18 | `true` | Reject `E_TYPE` |
| C19 | `?value` | Reject `E_HOLE` with expected type `i64` |
| C20 | `9223372036854775808` | Reject `E_RANGE` |

## Conditional execution

```axiom
fn main() -> i64 effects(stdout) {
    assert true || (1 / 0 == 0);
    if false && (lane([1], 2) == 1) {
        emit(99);
    }
    emit(1);
    assert false;
    return 0;
}
```

**C21** emits `1` and then traps with `assert`. No division or indexing fault is reached. Replacing the first `true` with `false` creates **C22**. It must trap with `division_by_zero` and emit nothing. Even though traps are possible, neither program can be rejected solely because a constant expression might trap.

## Contract and argument boundaries

```axiom
fn twice(x: i64) -> i64
    requires x >= 0
    ensures result >= x
{
    return x * 2;
}

fn main() -> i64 effects(args, stdout) {
    emit(twice(arg(0)));
    return 0;
}
```

| ID | Arguments or modification | Expected observation |
| --- | --- | --- |
| C23 | `+0021` and an unused second argument `bad` | 42 |
| C24 | `-1` | Trap `requires` |
| C25 | No arguments | Trap `argument` |
| C26 | One argument containing `3` followed by a space | Trap `argument` |
| C27 | `4611686018427387904` | Trap `overflow` |
| C28 | Replace the body of `twice` with `return 0;` and supply `1` | Trap `ensures` before output |
| C29 | Remove `args` from `main` | Reject `E_EFFECT` |
| C30 | Change the precondition to `argc() > 0` | Reject `E_EFFECT` even if the function declares `args` |

## Scope, effects and termination

Use the [positive sum program](core.md#1-a-complete-program) for C31–C35.

| ID | Arguments or modification | Expected observation |
| --- | --- | --- |
| C31 | `-8 4 7` | 11 |
| C32 | No arguments | 0 |
| C33 | Change `var total` to `let total` | Reject assignment to immutable binding |
| C34 | Replace `return total;` with `return value;` | Reject `E_NAME` because the loop binding expired |
| C35 | Remove the final return from `positive_sum` | Reject `E_FLOW` |
| C36 | `fn main() -> i64 { return main(); }` | Reject a recursive call cycle |
| C37 | `fn main() -> i64 { return 256; }` | Trap `status` |
| C38 | `fn main() -> i64 { return 70; }` | Normal status 70 with empty standard error |
| C39 | `fn main() -> i64 { if false { emit(1); } return 0; }` | Reject `E_EFFECT` |

## Generated coverage

Exercise every vector length from 1 through 256. For each length include all zeros, all minimum lanes, opposite extremes, an isolated nonzero last lane, alternating signs and seeded random values. Compute the oracle with independent arbitrary-precision integer arithmetic. Include every signed-byte pair in the one-lane tests.

Compare optimized and baseline paths using vectors that end at protected memory boundaries. Include one lane below, exactly at and one above each hardware block width when legal. Generate valid expression trees with occasional overflowing subexpressions behind short-circuit operations. Check both the first executed failure and the final status.

Keep separate counts for passed, failed, skipped, unsupported and unrun cases. The test runner must fail if an expected target or group silently executes zero tests.
