# Compiler and hardware architecture

[Handbook](../README.md) · **Proposed architecture** · [Core behavior](core.md)

The architecture separates **meaning**, **execution strategy** and **evidence**. Meaning fixes the values, effects and failures a program may observe. An execution strategy chooses instructions, layout, parallelism and placement. Evidence records why a particular strategy is acceptable. These boundaries let a later compiler replace a backend without forcing applications to adopt new semantics.

Read [Hardware primitives and extension design](hardware.md) first. Each backend should expose its primitives, privilege requirements and possible service calls. An extension that promises no kernel entry must retain that property on every reachable path after code generation.

## From hardware to applications

| Layer, bottom to top | Responsibility | What can change independently |
| --- | --- | --- |
| Machine | Instruction encoding, registers, memory ordering, atomics, alignment, caches | CPU family, device generation, available extensions |
| Platform | Executable loader, startup, ABI, syscalls, device drivers | Linux initially, later other operating systems and bare metal |
| Target backend | Instruction selection, register allocation, object layout and relocations | Code generation and scheduling |
| Portable operations | Typed arithmetic, calls, control flow, effects and explicit failures | Interpreter, optimizers and analysis tools |
| Language | Syntax, static semantics, contracts and observable behavior | Source tools within the same edition |
| Libraries | Allocators, collections, codecs, I/O, tasks and device interfaces | Library versions and platform adapters |
| Applications | Policies, protocols, formats, services and a future database | Application releases, migrations and deployments |

Machine code is the lowest executable boundary. A new language needs a precise mapping onto existing instruction sets. An optional [application-specific extension](kernel-extensions.md) can run in the existing OS kernel. The compiler targets its supported interfaces. The OS remains responsible for device access, scheduling and isolation.

## Compilation path

```text
 Source bytes + edition
       |
 Tokens and source spans ---> syntax tree ---> declarations and name resolution
                                                     |
                                  types, shapes, effects and contracts
                                           |                  |
                                    checked program       diagnostics / holes
                                           |
                +--------------------------+---------------------------+
                |                          |                           |
       reference evaluator          typed control flow          proof obligations
                                          |                           |
                               checked transformations <----- validated facts
                                          |
                                  target operations
                                          |
                        machine code + platform startup
                                          |
                             executable + build record
```

| Stage | Output and invariant | Failure example |
| --- | --- | --- |
| Parse | A source tree with precise spans. Retain incomplete expressions for tooling | Missing delimiter |
| Resolve | Every use names one declaration. Calls have a known signature | Unbound name or call cycle |
| Check | Every expression has a type and every call has sufficient declared effects | Mismatched vector dimensions |
| Lower | Typed basic blocks with explicit branches, returns, guards and effect ordering | A use has no defining value on one incoming path |
| Validate | Every block terminates, argument types match, definitions dominate uses and trap edges survive | Removed overflow check without justification |
| Specialize | Each target operation has a valid implementation on the selected machine | An optional instruction lacks a feature guard |
| Emit | Every branch and data reference resolves to its intended region | Relative displacement does not fit |
| Audit | Inspect the final reachable instruction and helper graph against target and resource restrictions | A generated helper can make a prohibited syscall |
| Package | Executable, target metadata and a reproducible account of the build | Missing mandatory target or incompatible cached artifact |

The reference evaluator should walk the checked syntax tree independently of native lowering. This catches backend mistakes that two paths sharing an optimizer could miss. Bugs in the common parser and checker still require independent conformance cases.

## Compiling for two execution contexts

For an application requesting kernel acceleration, split the checked program before target lowering. Keep the reference implementation in the host binary. Compile explicitly selected functions separately under the extension interface's pointer, helper, stack, control-flow and failure rules. Both outputs carry the same interface revision.

The host backend emits normal CPU instructions. A proposed Linux eBPF backend emits a restricted instruction stream and metadata for an authorized host to validate and attach. The running OS can interpret or compile that stream for the CPU. A build must never activate its own extension. Report target incompatibility and use only the fallback specified by the deployment policy.

## One operation through the compiler

Take the [opening example](../README.md#the-central-idea). Both inputs to `score` have four signed lanes. The front end resolves `dot` to the exact signed operation. A conceptual portable representation follows. The notation is explanatory and has no stable binary encoding.

```text
score(a: vec<i8,4>, b: vec<i8,4>) -> i64, effects {}
entry:
    s  = dot.signed.exact a, b
    lo = cmp.ge.s64 s, -65024
    branch lo, check_high, failed
check_high:
    hi = cmp.le.s64 s, 65536
    branch hi, done, failed
failed:
    trap ensures
done:
    return s
```

A first scalar backend can expand `dot` into a zero accumulator and four signed products. Each iteration loads one signed byte from each input, sign-extends both, multiplies at a safe width and adds to the accumulator. A small illustrative x86-64 instruction sequence for one lane follows. Assume `rsi` and `rdi` point at the respective lanes and `rax` holds the accumulator.

| Bytes in hexadecimal | Intel syntax | Why this instruction is legal |
| --- | --- | --- |
| `48 0F BE 0E` | `movsx rcx, byte ptr [rsi]` | Read exactly one signed byte |
| `48 0F BE 17` | `movsx rdx, byte ptr [rdi]` | Preserve the sign of the second input |
| `48 0F AF CA` | `imul rcx, rdx` | A single signed-byte product fits in 64 bits |
| `48 01 C8` | `add rax, rcx` | The established partial-sum bound prevents overflow |

Regular user additions still need checked overflow behavior. The dot product bound authorizes this particular accumulation. A later SIMD implementation may widen signed bytes to words, multiply pairs into 32-bit lanes and horizontally reduce. It must handle the tail without overreading a page boundary. [Proof requirements](assurance.md#what-a-dot-product-proof-must-show)

## First native target

**Proposed target** — baseline x86-64 Linux, little-endian, ELF64. Choose a narrow first platform to make each emitted instruction inspectable. The proposed bootstrap compiler uses Python's standard library to write machine bytes and executable headers directly. This is a tooling decision. AXIOM programs have their own syntax and semantics, and Core executables should require only the platform loader and kernel.

- Emit a minimal static executable with an entry address, bounded loadable segments and a non-executable stack request. Keep code read/execute and writable data non-executable. Validate offsets, alignment and sizes before writing the artifact.
- The entry stub obtains the process arguments, initializes the private calling convention, calls `main`, checks its returned status and exits. A small platform layer implements argument parsing, decimal output and trap reporting.
- Use fixed stack frames first. Pass values in read-only input slots and reserve caller-owned result space. A function cannot retain the address of a caller slot. Internal values can be copied or passed by reference when observations are identical.
- Calculate the largest possible static frame path across the acyclic call graph. Include argument slots, temporary spills, alignment, saved registers and helper frames. Reject a build that exceeds its declared target limit with the responsible call chain. Record assumptions about available process stack separately.
- A byte emitter needs explicit labels and checked fixups. Test both forward and backward branches, signed comparisons, trap exits, the minimum integer and short writes. Independently disassemble representative outputs. The first target makes no production hardening or formal binary verification claim.

The private calling convention can change with the compiler. Externally callable libraries will require a separately versioned ABI and adapters to the platform's C calling convention.

## Intermediate representation and optimization

Start with typed basic blocks and explicit locals. Lower to static single assignment (SSA) with block parameters as optimization work justifies it. Make control dependencies and observable effect order explicit. Give every instruction an originating source span. A backend must handle each operation or report an unsupported target.

| Candidate transformation | Required condition | Counterexample to test |
| --- | --- | --- |
| Constant folding | Same value or same fault at the correct execution point | Folding `false && (1 / 0 == 0)` into a trap |
| Eliminate a bounds check | The index is proven valid on every incoming path | A loop exits with the index equal to the length |
| Reassociate integer arithmetic | Each changed intermediate is safe and effects remain ordered | `(MAX + 1) - 1` must trap |
| Reorder independent work | No visible dependency, change of termination or change in first failure | A later precondition fails before an earlier output |
| Replace a scalar kernel | Same signedness, lane coverage, result, memory footprint requirements and error semantics | A saturating multiply-add loses a carry |

An unknown proof result leaves a guard in place or rejects the requested assurance level. Keep one baseline path for differential testing, even after adding aggressive optimizers.

## Portability contract

A target descriptor should state the architecture, operating system or bare-metal environment, byte order, pointer width, ABI, required and optional instructions, alignment constraints, atomics, available platform services and resource limits.

1. Use conservative baseline instructions for the selected target.
2. Attach explicit requirements to each specialized variant. Detect support through trusted platform interfaces. For example, check operating-system vector state support as well as CPU feature bits.
3. Select a compatible variant at load time or an agreed dispatch point. Include conversion, transfer and synchronization costs in the decision.
4. Fall back only to an explicitly permitted implementation with equivalent semantics and compatible resource restrictions. Fail clearly before launching work if a required device or service is missing.
5. Record the selected variant and make it possible to force a baseline for debugging. Repeat conformance tests on actual hardware.

| Target family | Proposed role | Admission criterion |
| --- | --- | --- |
| Portable evaluator | Executable reference for Core | Independent expected results and failure traces |
| x86-64 Linux | First machine-code target | Full Core comparison and binary inspection |
| Linux eBPF | Companion code at an authorized application hook | Verifier acceptance, scope checks, host equivalence, cleanup and measured benefit |
| AArch64 Linux | First independent ISA port | Same programs and observations on physical hardware |
| RISC-V | Expose assumptions about instructions, alignment and word sizes | ISA-specific tests and documented extension requirements |
| GPU or NPU | Selected compute kernels | Explicit numeric policy, data movement and fallback tests |
| Bare metal | Freestanding subset | A platform contract for startup, memory and available effects |

A portable program may need recompilation. An executable is tied to its target. A persistent format has its own compatibility rules independent of either. See [database requirements](database.md#bytes-that-outlive-a-compiler).

## Build requirements and runtime grants

A hardware-aware build records each variant's instruction set, effects, resource bounds, device operations and allowed alternatives. An application can require a direct submission path for a particular function while permitting hosted management calls elsewhere. Keep all reachable helpers and error paths in the audit.

At deployment the [AXIOM Hardware Resource Manager](resource-manager.md) matches these requirements to live provider grants. The compiler can check a lease's type and permitted uses. Only the provider can establish current capacity, exclusivity and device access. Never embed a live device handle or assume that yesterday's grant remains valid in a cached executable.

At a resize boundary, revalidate any variant whose assumptions changed. A worker moved to a different CPU cluster may need a different instruction set or memory placement. Publish its compatible implementation and lease generation together. Refuse the change if no permitted implementation meets the requirements.

## Incremental builds and self-hosting

**Planned.** Represent work as queries over an immutable input snapshot. A source edit can invalidate parsing for a file and checking for a single function. A signature or effect change invalidates dependent callers. An inlined body change also invalidates consumers of the old body. A target-only change can reuse checked source while forcing new machine code.

Cache keys must cover all inputs that affect the answer, including edition, normalized source, dependencies, compiler and checker versions, target features, optimization settings, profile inputs and assurance policy. Keep proof reuse conditional on the exact statement and assumptions. An untrusted cache entry needs independent validation. A cache miss must always permit an ordinary rebuild. Test a warm rebuild against a clean one.

The bootstrap sequence should keep a readable seed compiler, reimplement the compiler in AXIOM once its libraries are sufficient, then compile that compiler with itself. Compare successive generations under fixed inputs, run the conformance corpus on each and retain an independently implemented execution path. Reproducible outputs are useful evidence about the build process. They cannot establish that the compiler is correct.

## Technical references

Use primary manuals when implementing or revising a backend.

- [Intel software developer manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) for instruction encodings, feature discovery and exception behavior
- [ELF generic ABI](https://gabi.xinuos.com/) for executable structures and loading
- [System V x86-64 ABI project](https://gitlab.com/x86-psABIs/x86-64-ABI) for process initialization and external calling conventions
- [Linux system-call conventions](https://man7.org/linux/man-pages/man2/syscall.2.html) and [write semantics](https://man7.org/linux/man-pages/man2/write.2.html) for the initial platform layer
