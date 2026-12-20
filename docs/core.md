# Core language specification

[Handbook](../README.md) · **Proposed Core 0.1** · No implementation yet

Core is the smallest language intended to exercise the complete path from text to native execution. It includes data-dependent control flow, functions, checked integer arithmetic, fixed-size vectors, explicit effects and executable contracts. A conforming implementation must preserve the behavior defined here, including observable errors.

Core intentionally leaves pointers, user-defined aggregates, general allocation, recursion, files, tasks, floating point and foreign calls to [later systems work](systems.md). A database cannot be built in Core alone.

## 1. A complete program

```axiom
// Sum positive command-line arguments.
fn positive_sum() -> i64 effects(args)
    ensures result >= 0
{
    var total = 0;
    var i = 0;
    while i < argc() {
        let value = arg(i);
        if value > 0 {
            total = total + value;
        }
        i = i + 1;
    }
    return total;
}

fn main() -> i64 effects(args, stdout) {
    let sum: i64 = positive_sum();
    emit(sum);
    return 0;
}
```

With arguments `-8 4 7` the program emits `11` and a newline. With no arguments it emits `0`. With `9223372036854775807 1` the addition traps before `emit`. A release build must preserve that behavior.

## 2. Source text and tokens

Source is UTF-8. Normalize CRLF to LF before computing positions. A diagnostic uses a one-based line and one-based Unicode scalar column. A tab is one scalar. Outside comments the grammar uses ASCII. Identifiers are case-sensitive. Spaces, tabs, carriage returns, line feeds and `//` comments through the end of the line separate tokens and carry no further meaning.

Use the longest matching token. For example, leave a space before `=` in `let x: vec<i8,4> = values;` so the closing angle bracket is distinct from `>=`. Negative decimal literals are parsed as a prefix minus and a magnitude. Leading zeros are decimal.

Reserved words are `fn let var if else while return assert true false effects requires ensures result bool i64 i8 vec pure emit`. Reserve the built-in function names `arg argc dot lane len` against user function declarations. A hole starts with `?` followed immediately by an identifier.

## 3. Grammar

In this EBNF, quoted text is a terminal, braces indicate repetition, brackets indicate optional content and a vertical bar separates alternatives. Lists have no trailing commas.

```ebnf
program      = { function } ;
function     = "fn" name "(" [ params ] ")" "->" type
               [ effects ] { contract } block ;
params       = param { "," param } ;
param        = name ":" type ;
type         = "bool" | "i64" | "vec" "<" "i8" "," decimal ">" ;
effects      = "effects" "(" ( "pure" | effect { "," effect } ) ")" ;
effect       = "args" | "stdout" ;
contract     = ( "requires" | "ensures" ) expression ;
block        = "{" { statement } "}" ;
statement    = ( "let" | "var" ) name [ ":" type ] "=" expression ";"
             | name "=" expression ";"
             | "if" expression block [ "else" block ]
             | "while" expression block
             | "assert" expression ";"
             | "emit" "(" expression ")" ";"
             | "return" expression ";" ;
expression   = disjunction ;
disjunction  = conjunction { "||" conjunction } ;
conjunction  = equality { "&&" equality } ;
equality     = relation { ( "==" | "!=" ) relation } ;
relation     = sum { ( "<" | "<=" | ">" | ">=" ) sum } ;
sum          = product { ( "+" | "-" ) product } ;
product      = prefix { ( "*" | "/" | "%" ) prefix } ;
prefix       = ( "!" | "-" ) prefix | primary ;
primary      = decimal | "true" | "false" | name | "result" | hole
             | name "(" [ expressions ] ")"
             | "[" expressions "]" | "(" expression ")" ;
expressions  = expression { "," expression } ;
decimal      = digit { digit } ;
name         = letter { letter | digit } ;
hole         = "?" name ;
letter       = "A" … "Z" | "a" … "z" | "_" ;
digit        = "0" … "9" ;
```

Type names and literal lengths are resolved during checking. The grammar establishes precedence from low to high. Binary operators at the same level associate left. Prefix operators associate right. `1 < x < 3` is ill-typed because `1 < x` is a boolean. Write `1 < x && x < 3`.

## 4. Values and representation

| Type | Values | Operations and restrictions |
| --- | --- | --- |
| `bool` | `true` or `false` | `!`, `&&`, `\|\|`, `==`, `!=` and control flow |
| `i64` | Integers from −2⁶³ through 2⁶³ − 1 | Checked arithmetic, ordered comparison and equality |
| `vec<i8,N>` | N ordered signed bytes, each from −128 through 127 | Construction, `len`, `lane`, `dot` and passing by value |

There are no implicit conversions between these types. `i8` is only a lane type in Core. A vector is a logical value. Its width does not require a physical register of the same size. No program can observe padding, addresses or an internal calling convention.

### Integers

- Decimal literals must fit in `i64`. A directly prefixed minus permits `-9223372036854775808`. An unprefixed `9223372036854775808` is invalid.
- Unary negation, addition, subtraction and multiplication compute the mathematical result and trap on overflow. No wrapping, saturation or undefined overflow is permitted.
- Division truncates toward zero. Remainder has the dividend's sign when nonzero. For example, `-7 / 3` yields `-2` and `-7 % 3` yields `-1`.
- Zero divisors trap for both operators. The minimum integer divided by `-1` traps for both `/` and `%`. Both require a representable quotient.
- A literal outside the type is a static error. A well-typed operation that overflows is a runtime trap even when its operands are literals. Folding it must preserve whether and when the trap is reached.

### Vectors

`N` is a literal length from 1 through 256. A vector literal evaluates its expressions left to right. Each expression must have type `i64`. A direct signed literal outside the lane range is a static error. Other expressions are range-checked as each lane is constructed. The first failing lane traps before evaluating later lanes.

```axiom
fn weighted(x: i64) -> i64
    requires x >= -128 && x <= 127
{
    let v: vec<i8,3> = [x, 5, -2];
    return dot(v, [2, 3, 4]);
}
```

| Operation | Result | Rule |
| --- | --- | --- |
| `len(v)` | `i64` | The declared number of lanes |
| `lane(v, i)` | `i64` | Zero-based signed lane widened to `i64`. Trap unless `0 <= i && i < len(v)` |
| `dot(a, b)` | `i64` | Vectors must have identical types. Sum the exact signed products of corresponding lanes |

For a length N the possible dot product lies in [−16256N, 16384N]. Every partial sum of distinct lane products fits in a signed 32-bit accumulator for all Core lengths. The public result is always `i64`. Portable implementations must agree on every bit.

## 5. Names, statements and control flow

A program is one source file with exactly one `fn main() -> i64`. Functions may refer to later declarations. Function names are unique and separate from local names. Calls use exact arity and parameter types. Parameters are immutable values. Every function has an explicit result type. The static call graph includes contracts, unreachable branch arms and short-circuited expressions. Reject any cycle, including direct recursion.

- A block introduces a lexical scope. Parameter names are distinct. No declaration may shadow an active local or parameter. Names in disjoint blocks can be reused.
- `let` binds an immutable value. `var` creates a mutable local. Both require an initializer, checked before the new binding becomes visible. Infer its type if omitted. Assignment preserves the original type and cannot mutate part of a vector.
- `if` and `while` require a boolean condition. Only the selected branch executes. A loop reevaluates its condition before every iteration. Its block bindings are fresh each time.
- `return` evaluates a value, checks postconditions and transfers control to the caller. A block definitely returns if it ends in a return or an `if` with two definitely returning branches. A loop alone never counts. Reject a function that can fall through and reject statements after a definitely returning statement.
- Check all branches statically. A constant false condition cannot hide a missing capability, invalid name, unresolved hole or ill-typed expression.

## 6. Evaluation and effects

Evaluate operands and arguments left to right, exactly once. `false && e` and `true || e` do not evaluate `e`. Boolean operators only accept booleans. Ordered comparisons require integers. Equality requires two integers or two booleans. Comparing two vectors directly is outside Core.

Effects form a set. Omitting the annotation means `effects(pure)`, the empty set. An explicit list must have at least one item, no duplicates, and cannot mix `pure` with other entries. Every operation and callee must require a subset of the caller's declared effects. An unused authorization can produce a warning. Local mutation is allowed in a pure function. A pure function can trap or fail to terminate.

| Source | Type | Required effect | Observable behavior |
| --- | --- | --- | --- |
| `argc()` | `i64` | `args` | Count user arguments, excluding the executable name |
| `arg(i)` | `i64` | `args` | Parse argument `i`, starting at zero, as a signed decimal integer |
| `emit(x);` | Statement | `stdout` | Write `i64` in minimal decimal form followed by one LF byte |

Argument text must match `[+-]?[0-9]+` exactly and fit in `i64`. There is no whitespace trimming. An absent index, negative index, invalid argument or out-of-range value traps when accessed. Unused arguments are never parsed. Output writes complete in program order. Handle short writes and interrupted calls. A permanent output error traps, and previously written bytes are observable.

## 7. Contracts and failures

A contract is a boolean expression with no external effects. Preconditions see only parameters. Postconditions also see `result`, the function's returned value. Body-local names are unavailable. Multiple clauses of the same kind are evaluated in source order.

1. Evaluate the actual arguments and bind parameters.
2. Evaluate each `requires` before the body. A false clause fails immediately.
3. Execute the body. Evaluate the selected return expression exactly once.
4. Evaluate each `ensures` with the saved result. Return it only after all clauses succeed.

`assert condition;` evaluates a boolean at its statement position. A false assertion traps. Traps inside an expression retain their own cause. In particular, an overflow during a precondition is an overflow. Failed checks never undo completed I/O. Core offers no recovery handler.

| Outcome | Observable behavior |
| --- | --- |
| Static error | Reject the program and produce a diagnostic. Do not produce a new executable |
| Normal exit | Return the `main` result from 0 through 255 as process status |
| Language trap | Stop at the first fault, write `axiom: <kind>` and LF to standard error where available, exit 70 |
| External termination | Report separately in tests. Process kills, timeouts and host failures do not establish a language trap |

Trap kinds are `overflow`, `division_by_zero`, `bounds`, `lane_range`, `requires`, `ensures`, `assert`, `argument`, `output` and `status`. Use `status` for an out-of-range `main` result after its postconditions. A program returning 70 normally has no trap message. The harness must compare both streams and the exit status.

## 8. Diagnostics and conformance

A named hole is legal to parse but must produce `E_HOLE` during checking. A compiler may report more than one error. The first must identify a source position and a specific violated rule. See the [agent interface](ai-native.md#the-hole-protocol) for the proposed machine-readable form.

A conforming optimization can change instruction order only when all defined observations are preserved. A faster path that reorders visible effects, skips a failed check, changes termination or changes a result fails conformance. Start implementation testing with the [example corpus](conformance.md).
