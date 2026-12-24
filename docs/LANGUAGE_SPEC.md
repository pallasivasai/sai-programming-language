# SAI Language Specification — Working Draft

**Status:** Proposal; not yet a stable or implemented specification  
**Source extension:** `.s`

This document records the initial language-design direction. Examples are illustrative until the lexer, parser, and conformance tests implement them.

## 1. Design goals

- Readable syntax with explicit, consistent grammar.
- Useful diagnostics with line and column locations.
- A small core for general-purpose programming.
- Type inference with optional explicit annotations.
- Safe resource and memory handling.
- A clear path from interpreter to bytecode VM and possible native compilation.

## 2. Proposed lexical rules

- Source files use UTF-8 text and the `.s` extension.
- Identifiers are case-sensitive.
- Whitespace separates tokens; newlines may separate statements where the grammar allows.
- Proposed line comments begin with `//`.
- String literals use double quotes with documented escape sequences.
- Numeric formats and overflow rules must be specified before implementation.

## 3. Proposed keywords

`let`, `const`, `fn`, `return`, `if`, `else`, `repeat`, `while`, `for`, `break`, `continue`, `use`, `true`, `false`, `null`.

This list is provisional. Keywords should be added only when their semantics are defined.

## 4. Illustrative syntax

### Output

```s
say("Hello, world!")
```

### Bindings and types

```s
let count = 10
const title = "SAI"
let total: Int = 42
```

### Functions

```s
fn add(a: Int, b: Int) -> Int {
    return a + b
}
```

### Conditions

```s
if count > 0 {
    say("positive")
} else {
    say("zero or negative")
}
```

## 5. Type-system questions to settle

- Are variables immutable by default, or is mutability explicit with `let mut`?
- Which integer widths and floating-point types are built in?
- How are nullability and optional values represented?
- Are generics, traits/interfaces, and inference included in the first stable core?
- How are dynamic values represented and checked?
- Which conversions are implicit, and which require explicit syntax?

## 6. Execution model

The first implementation should prioritize a clear interpreter. A bytecode format and VM can follow after semantics stabilize. Native compilation is a future backend decision. The `sai` command is the intended CLI name; exact commands will be finalized with the CLI implementation.

Proposed command examples:

```sh
sai run examples/hello.s
sai check examples/hello.s
sai build examples/hello.s
```

## 7. Compatibility policy

Before a stable release, syntax may change. Once a versioned language specification is published, breaking changes should be documented and versioned deliberately.
