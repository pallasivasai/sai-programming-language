# SAI Architecture — Working Design

**Status:** Planned architecture, not a claim of implemented components.

## Overview

SAI is planned as a layered language implementation. The source language should remain independent of the implementation language used to bootstrap its first compiler.

```mermaid
flowchart TD
    A[".s source files"] --> B["Lexer"]
    B --> C["Parser"]
    C --> D["AST"]
    D --> E["Name resolution"]
    E --> F["Type / semantic checks"]
    F --> G["Intermediate representation"]
    G --> H["Interpreter"]
    G --> I["Bytecode generator"]
    I --> J["SAI virtual machine"]
    G -. "Future backend" .-> K["Native code generator"]
    H --> L["Runtime + standard library"]
    J --> L
    K --> L
```

## Components

### Front end

- **Source manager:** Read files, preserve source spans, handle encoding, and report locations.
- **Lexer:** Produce tokens with source spans.
- **Parser:** Validate grammar and construct AST nodes.
- **Resolver:** Track scopes, declarations, imports, and symbol references.
- **Semantic checker:** Validate types, mutability, function signatures, control flow, and lifetime rules.

### Intermediate representation

An IR can decouple language syntax from execution targets. Introduce it when its representation and optimization needs are understood. Keep source spans available for diagnostics and debugging.

### Execution

1. **Interpreter:** The initial route to a working implementation.
2. **Bytecode VM:** A portable execution target after the core language is stable.
3. **Native backend:** Evaluate LLVM or another backend using measured needs and maintenance costs.

### Runtime

The runtime owns core value representations, allocation policies, errors, resource handles, and interfaces to the standard library. Keep operating-system-specific code behind small platform layers.

## CLI direction

The intended command-line interface is:

```sh
sai run path/to/program.s
sai check path/to/program.s
sai build path/to/program.s
sai fmt path/to/program.s
sai test
```

These commands are design targets; they become available only when implemented.

## Development principles

- Keep lexer and parser tests independent from runtime tests.
- Use golden tests for diagnostics and language examples.
- Define semantics before optimizing.
- Make interpreter and VM pass the same language conformance suite.
- Record backend, platform, and optimization assumptions in benchmark reports.
