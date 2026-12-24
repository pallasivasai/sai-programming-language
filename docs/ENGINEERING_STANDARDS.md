# SAI Engineering Standards

**Status:** Project development policy  
**Applies to:** Language design, compiler, runtime, standard library, tooling, documentation, and releases.

## 1. Engineering approach

SAI is developed as a language-engineering project. Design decisions must be explicit, implementation work must be testable, and claims must be supported by repository evidence.

## 2. Core principles

1. **Specification-driven development:** Define syntax, semantics, invariants, and error behaviour before relying on implementation details.
2. **Modular architecture:** Keep source handling, lexer, parser, semantic analysis, IR, execution engines, runtime, and tooling independently testable.
3. **Correctness before optimization:** Establish conformance tests and correctness baselines before performance work.
4. **Memory and type safety:** Document ownership, lifetimes, mutability, aliasing, and concurrency guarantees; reject unsafe ambiguity.
5. **Security by design:** Review file, process, network, FFI, and package operations for capability boundaries and attack surface.
6. **Cross-platform engineering:** Isolate platform-specific behaviour and test supported operating systems in CI as support is added.
7. **Reproducible performance work:** Publish benchmark code, environment, workload, compiler settings, and raw results.
8. **Maintainability:** Prefer small modules, clear naming, focused changes, and useful diagnostics over premature abstraction.
9. **Documentation with implementation:** Update specifications, examples, and migration notes alongside behaviour changes.
10. **Evidence-based status:** Distinguish implemented, experimental, planned, and deferred features in issues, documentation, and release notes.

## 3. Definition of done

A language feature is not complete until:

- Its syntax and semantics are documented.
- Invalid input produces predictable diagnostics with source locations where applicable.
- Unit and integration tests cover normal cases, boundary cases, and failure cases.
- The feature passes relevant conformance tests.
- Memory-safety, security, and portability implications have been reviewed.
- Examples and user-facing documentation are updated.
- The implementation status is accurately reflected in the roadmap.

## 4. Development workflow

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

## 5. Code review checklist

- Does the change solve a clearly stated problem?
- Is the language behaviour specified rather than accidental?
- Are errors actionable and source-located?
- Are edge cases and regression tests included?
- Are memory ownership and concurrency effects understood?
- Does the change introduce security or portability risks?
- Are performance claims backed by reproducible measurements?
- Are docs and examples consistent with the implementation?

## 6. Performance policy

Do not describe SAI as faster, safer, or more memory-efficient than another language without evidence. Benchmarks must include the workload, source code, compiler/runtime version, platform, hardware, configuration, warm-up methodology where relevant, and repeated measurements.

## 7. Status vocabulary

- **Implemented:** Code exists and relevant tests pass.
- **Experimental:** Code exists but behaviour or interfaces may change.
- **Planned:** Design intent only; no working implementation is implied.
- **Deferred:** Deliberately postponed pending dependencies or evidence.
- **Rejected:** Considered and not selected, with rationale recorded where useful.

## 8. Release discipline

Each release should include a version, supported platforms, known limitations, compatibility notes, test status, and a concise changelog. A stable language release requires a versioned specification and a repeatable conformance suite.
