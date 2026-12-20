# Delivery sequence and decisions

[Handbook](../README.md) · **Design draft 0.1**

The current deliverable is a design for a new language. The database is a future consumer. The milestones below describe dependencies and exit criteria. There is no release schedule or claim that an implementation already passes these gates.

## Decisions proposed for the first implementation

| Choice | Reason | Revisit when |
| --- | --- | --- |
| Independent source grammar and semantics | Let resource restrictions, shapes, contracts and effects influence the design from the beginning | Experience exposes an ambiguity or a smaller equivalent rule |
| Hardware-native execution with optional OS services | Keep resource negotiation outside restricted paths and make active dependencies observable | Provider tests expose a hidden service or an unsupported guarantee |
| A processor and privilege profile beneath each extension | Expose where control passes to hardware, a runtime or the kernel | A second target reveals hidden machine assumptions |
| Reference evaluator plus direct native emitter | Compare semantics with inspectable machine code | Optimizer or portability needs justify another backend |
| Python standard library as a bootstrap option | Keep the initial toolchain small and avoid a runtime dependency in generated programs | Compiler throughput becomes a bottleneck or AXIOM can host itself |
| Linux x86-64 as the first target | A well-documented platform for inspecting executable behavior | Baseline conformance is established |
| Exact signed-byte kernels before floating point | Make overflow, shape and cross-machine agreement testable | A numerical policy covers rounding, reductions and exceptional values |
| No mandatory allocator, executor or model | Keep the minimal execution path measurable and usable offline | Optional libraries have explicit dependency and resource reports |

These decisions refine the initial concept. Using an existing backend such as LLVM remains an option for later comparison. Translation evidence is required for any machine correctness claim regardless of backend choice.

## Milestones

| Stage | Deliverable | Evidence required to move forward |
| --- | --- | --- |
| 0 · Design review | Core rules, hardware model, example corpus and measurable goals | Resolve conflicting rules and identify the first target assumptions |
| 1 · Machine and reference foundations | Target descriptor, instruction fixtures, parser, checker, evaluator and diagnostic schema | Inspect instruction encodings independently. Run all [Core cases](conformance.md) on the reference path and reject unfinished code |
| 2 · Native execution | ELF64 emitter, startup, checked operations, argument and output helpers | Compare every accepted Core case across native and reference paths. Inspect generated calls, stack bounds and trap behavior |
| 3 · First extension | Scalar and SIMD implementations of one exact kernel with a target selection report | Force both variants, verify tails and access bounds, publish latency and code size, and reject a prohibited helper |
| 4 · Systems foundation | Records, tagged results, fixed-width integers, borrowing, bounded regions, libraries and modules | Demonstrate the [bounded reservation](hardware.md#5-bounded-reservation) example, rejection of stale views and versioned byte fixtures |
| 4A · Optional kernel extension | Compile a bounded function for an existing Linux socket hook alongside the native host program | Pass [extension acceptance tests](kernel-extensions.md#acceptance-tests), including denied activation, clean detach and measured break-even against user space |
| 4B · Dynamic hardware reservation | AHRM lease types, grouped admission, prepared pools and a deterministic provider | Pass [R01–R09](resource-manager.md#acceptance-cases), including rollback, revocation and stale generation checks |
| 5 · Independent port | AArch64 Linux backend and explicit external ABI adapters | Compare exact results on real hardware and disclose platform differences |
| 6 · Storage capabilities | File interfaces, explicit failure, synchronization, cancellation and fault testing | Pass the [database readiness checks](database.md#readiness-for-a-database-prototype) before beginning a separate storage project |
| 6A · Direct device access | An authorized device provider with explicit hosted alternatives and observable resizing | Repeat supported lease tests on hardware and publish the [scaling comparison](evaluation.md#dynamic-reservation-experiments) with transition costs |
| 7 · Ecosystem | Stable package boundaries, tooling, self-hosting experiments and additional devices | Rebuild the compiler with itself, compare outputs, audit dependencies and retain an independent reference path |

Begin proof research alongside the reference semantics. Start with exact arithmetic and one independently checked transformation. Broaden only after publishing the precise statement, trusted assumptions, acceptance tests and rejection tests. No stage automatically implies end-to-end verification.

## Open questions

| Question | First useful experiment |
| --- | --- |
| Which operations deserve primitive status? | Implement the same dot product, region reservation and queue handoff on two architectures. Identify which details actually need language support |
| Where should restrictions be enforced? | Trace a compile-time prohibition from source through an inserted helper to the final executable. Include an indirect call and a trap path |
| Should a numerical compute profile prohibit all traps? | Compare proof requirements and generated code for explicit error returns versus fail-fast guards |
| Which memory rules are usable for database buffers? | Model a pinned page, an in-flight device request and a cancelled read. Check recovery of ownership on every path |
| When is a new backend worthwhile? | Compare direct emission with an established optimizing backend using equal semantics, compile time and runtime budgets |
| Can a model improve implementation without changing authority? | Run the controlled [agent experiment](evaluation.md#agent-assisted-development) with and without typed holes |

## Evolving the language

Version the source edition, tool protocol, compiler artifacts, external ABI and application data format independently. An internal IR revision need not force a source migration. A new source edition must either support old code under its declared edition or document a tested migration.

For each significant design change record the motivating workload, alternatives considered, specification changes, valid and invalid examples, required hardware, new authority, failure cases, compatibility impact and method of evaluation. Publish negative results. An experiment stays experimental until it has a defined correctness boundary and a reason to keep its cost.
