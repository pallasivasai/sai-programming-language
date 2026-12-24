# SAI Programming Language

> An experimental general-purpose programming language project exploring clear syntax, a safe execution model, and a practical developer experience, with research directions in AI and cybersecurity.

**Source extension:** `.s`  
**Project status:** Early design / initial implementation planning

SAI is intended to become a real programming language—not merely a new syntax layered over another language. The long-term project includes a language specification, lexer, parser, semantic analysis, compiler, runtime or virtual machine, standard library, tooling, and documentation.

> **Status note:** This repository is at the beginning of the project. The architecture and features below are design goals and proposals, not claims that they are already implemented or benchmarked. The first milestone is a small, working implementation that can read and execute `.s` programs.

## Contents

- [Vision](#vision)
- [Design goals](#design-goals)
- [Language examples](#language-examples)
- [Architecture](#architecture)
- [Memory management](#memory-management)
- [Intended project layout](#intended-project-layout)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

## Vision

The goal is to design a language that can grow from a small, understandable core into a dependable tool for general-purpose programming, AI and machine-learning workflows, cybersecurity tooling, networking, databases, and cross-platform development.

SAI will prioritize clarity, predictable behaviour, safety, good diagnostics, and measured performance. It will not claim to outperform established languages without reproducible benchmarks.

## Design goals

| Area | Direction |
| --- | --- |
| Source files | SAI programs use the `.s` extension. |
| Syntax | Readable, compact syntax with explicit grammar rules. |
| Types | Explore type inference and explicit annotations; define static/dynamic boundaries in the specification. |
| Execution | Start with an interpreter; consider bytecode/VM and native compilation as the language matures. |
| Memory | Safe defaults, clear ownership/lifetime rules, and managed facilities where justified. |
| AI | Libraries and integrations for data, tensors, and model inference. |
| Security | Safe APIs, explicit permissions, and security-focused libraries. |
| Portability | Aim for Windows, Linux, and macOS. |
| Tooling | Formatter, package manager, diagnostics, debugger, tests, and editor support over time. |

Many individual capabilities already exist in other languages. SAI's opportunity is to make their integration coherent and approachable.

## Language examples

These examples illustrate proposed syntax. They are design sketches and may not execute yet.

### Hello world

```s
say("Hello, world!")
```

### Variables and functions

```s
let name = "Siva Sai"
let age: Int = 27

fn add(a: Int, b: Int) -> Int {
    return a + b
}

say("Hello, " + name)
say(add(10, 20))
```

### Conditions and loops

```s
let score = 85

if score >= 50 {
    say("Pass")
} else {
    say("Try again")
}

repeat 3 {
    say("SAI")
}
```

The final syntax, type rules, operators, and standard-library APIs will be defined in the language specification.

## Architecture

The planned toolchain separates source processing, language semantics, execution, and developer tools.

```mermaid
flowchart TD
    A["Source file: program.s"] --> B["Lexer / tokenizer"]
    B --> C["Parser"]
    C --> D["Abstract Syntax Tree (AST)"]
    D --> E["Semantic analysis and type checking"]
    E --> F{"Execution target"}
    F --> G["Interpreter"]
    F --> H["Bytecode compiler"]
    H --> I["SAI virtual machine"]
    F -. "Future research" .-> J["Native-code backend"]
    G --> K["SAI runtime and standard library"]
    I --> K
    J --> K
    K --> L["Program output"]
```

### Main components

1. **Lexer:** Converts source characters into tokens and reports invalid characters with locations.
2. **Parser:** Applies SAI's grammar and creates an AST.
3. **Semantic analysis:** Checks declarations, scopes, types, function calls, and other language rules.
4. **Interpreter:** Provides the earliest executable implementation.
5. **Bytecode compiler and VM:** A possible next execution path once language semantics are stable.
6. **Native backend:** A later research direction; LLVM or another backend may be evaluated rather than assumed.
7. **Runtime and standard library:** Provide values, memory facilities, strings, collections, files, networking, and APIs.
8. **Developer tools:** Diagnostics, formatter, tests, package manager, debugger, and editor integration.

### Execution flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CLI as SAI CLI
    participant Front as Lexer and Parser
    participant Sem as Semantic Analysis
    participant Exec as Interpreter / VM
    Dev->>CLI: sai run program.s
    CLI->>Front: Read .s source
    Front-->>CLI: Tokens and AST
    CLI->>Sem: Validate program
    Sem-->>CLI: Valid program or diagnostics
    CLI->>Exec: Execute
    Exec-->>Dev: Program output
```

## Memory management

Memory management is a core design concern, especially for long-running services, concurrent programs, and large data workloads.

### Proposed memory model

- **Stack / call frames:** Function parameters, local bindings, and execution state with well-defined lifetimes.
- **Heap:** Dynamically allocated values and objects.
- **Ownership and borrowing:** Explore compile-time restrictions that prevent dangling references, invalid aliases, and use-after-free.
- **Managed allocation:** Consider garbage-collected or reference-managed facilities for value categories where they materially improve usability.
- **Specialized allocators:** Consider arenas, pools, and tensor/buffer allocators for workloads that justify them.
- **Observability:** Allocation statistics, profiling, limits, and clear out-of-memory diagnostics.

A hybrid ownership-plus-managed model is a proposal, not a settled implementation. The specification must define how the runtime prevents double-free, use-after-free, data races, and leaks.

```mermaid
flowchart TD
    A["SAI program"] --> B["Memory manager"]
    B --> C["Stack / call frames"]
    B --> D["Heap objects"]
    B --> E["Static data"]
    D --> F["Ownership and lifetime checks"]
    D --> G["Managed-object policy"]
    D --> H["Optional pools / arenas"]
    F --> I["Safe release or transfer"]
    G --> J["Reclaim unreachable objects"]
    H --> K["Reuse allocated blocks"]
    I --> L["Diagnostics and profiler"]
    J --> L
    K --> L
```

### Large-workload considerations

- Streaming and incremental processing instead of loading every large file into RAM.
- Lazy loading for expensive resources.
- Bounded queues and back-pressure for concurrent workloads.
- Predictable cleanup for files, sockets, and database connections.
- Thread-safe allocation and an explicit concurrency model.
- Profiling to find retention, fragmentation, and allocation hot spots.
- Configurable resource limits where applications need them.

## Intended project layout

This is the intended organization as the implementation grows. Directories will be added when their first meaningful code or documentation is ready.

```text
sai-programming-language/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── LANGUAGE_SPEC.md
│   ├── ARCHITECTURE.md
│   ├── MEMORY_MODEL.md
│   └── ROADMAP.md
├── compiler/
│   ├── lexer/
│   ├── parser/
│   ├── semantic/
│   └── codegen/
├── interpreter/
├── runtime/
├── stdlib/
├── tools/
│   └── cli/
├── examples/
│   ├── hello.s
│   └── calculator.s
└── tests/
```

## Roadmap

| Milestone | Deliverable | Completion criteria |
| --- | --- | --- |
| 0 — Language definition | Grammar, keywords, values, operators, error rules | Written specification with examples and edge cases |
| 1 — Minimum interpreter | `.s` reader, lexer, parser, expressions, output | A testable Hello World program runs from the SAI CLI |
| 2 — Core language | Variables, scopes, types, conditions, loops, functions | Automated tests cover documented behaviour |
| 3 — Runtime foundations | Values, collections, errors, resource handling | Defined runtime semantics and tests |
| 4 — Memory model | Ownership/lifetime rules and/or managed values | Safety tests and documented trade-offs |
| 5 — Bytecode and VM | Stable bytecode format and virtual machine | Conformance tests pass on interpreter and VM |
| 6 — Standard library | Strings, math, files, networking, data APIs | Versioned API documentation |
| 7 — Tooling | Formatter, package manager, diagnostics, debugger | Repeatable developer workflow |
| 8 — Ecosystem | AI/security integrations and editor support | Examples, compatibility policy, security review |
| 9 — Self-hosting research | Implement compiler components in SAI | Reproducible bootstrap process |

Milestones are goals, not delivery-date promises. Each stage should be tested and documented before the next becomes a dependency.

## Build philosophy

- **Specification first:** Do not let accidental implementation behaviour become the language design.
- **Small executable steps:** Keep every milestone runnable and testable.
- **Correctness before speed:** Define semantics and build conformance tests before optimizing.
- **Safety by default:** Unsafe operations, if ever supported, must be explicit and tightly scoped.
- **Evidence-based performance:** Publish benchmark methodology and results, including workloads and hardware.
- **Cross-platform by design:** Avoid unnecessary operating-system assumptions in the language core.
- **Open development:** Track proposals, trade-offs, bugs, and decisions in the repository.

## Contributing

The project is in an early design stage. For a major change, open an issue describing the problem, use case, proposed behaviour, alternatives, and effects on safety, portability, performance, and compatibility. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation

- [Language specification](docs/LANGUAGE_SPEC.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Memory model](docs/MEMORY_MODEL.md)
- [Roadmap](docs/ROADMAP.md)

---

**SAI is an independent experimental language project.** The project name does not imply compatibility with any existing language or compiler.


## Engineering standards

SAI is developed as a language-engineering project. Design decisions must be explicit, implementation work must be testable, and claims must be supported by repository evidence.

### Engineering principles

1. **Specification-driven development** — define syntax, semantics, invariants, and error behaviour before relying on implementation details.
2. **Modular architecture** — keep source handling, lexer, parser, semantic analysis, IR, execution engines, runtime, and tooling independently testable.
3. **Correctness before optimization** — establish conformance tests and correctness baselines before performance work.
4. **Memory and type safety** — document ownership, lifetimes, mutability, aliasing, and concurrency guarantees; reject unsafe ambiguity.
5. **Security by design** — review file, process, network, FFI, and package operations for capability boundaries and attack surface.
6. **Cross-platform engineering** — isolate platform-specific behaviour and test supported operating systems in CI as support is added.
7. **Reproducible performance work** — publish benchmark code, environment, workload, compiler settings, and raw results.
8. **Maintainability** — prefer small modules, clear naming, focused changes, and useful diagnostics over premature abstraction.
9. **Documentation as part of implementation** — update specifications, examples, and migration notes alongside behaviour changes.
10. **Evidence-based status** — distinguish implemented, experimental, planned, and deferred features in issues, documentation, and release notes.

### Definition of done

A language feature is not considered complete until:

- Its syntax and semantics are documented.
- Invalid input produces predictable diagnostics with source locations where applicable.
- Unit and integration tests cover normal cases, boundary cases, and failure cases.
- The feature passes the relevant conformance tests.
- Memory-safety, security, and portability implications have been reviewed.
- Examples and user-facing documentation are updated.
- The implementation status is accurately reflected in the roadmap.

### Development workflow

```mermaid
flowchart TD
    A["Problem or language proposal"] --> B["Design and trade-off review"]
    B --> C["Specification update"]
    C --> D["Small implementation change"]
    D --> E["Unit and integration tests"]
    E --> F{"Checks pass?"}
    F -- "No" --> D
    F -- "Yes" --> G["Review safety and portability"]
    G --> H["Update documentation and status"]
    H --> I["Merge with a focused commit"]
```

For the detailed process, see [Engineering Standards](docs/ENGINEERING_STANDARDS.md).
