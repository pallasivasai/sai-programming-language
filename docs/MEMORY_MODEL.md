# SAI Memory Model — Working Proposal

**Status:** Design proposal. No production memory manager is claimed to exist yet.

## Goals

1. Prevent invalid memory access by default.
2. Make object and resource lifetimes understandable.
3. Support large programs without requiring developers to manually manage every allocation.
4. Provide useful memory diagnostics and profiling.
5. Keep concurrency rules explicit.

## Conceptual memory regions

```mermaid
flowchart TD
    A["SAI execution"] --> B["Runtime memory subsystem"]
    B --> C["Call stack / frames"]
    B --> D["Managed or owned heap values"]
    B --> E["Static / constant data"]
    B --> F["External resources"]
    D --> G["Ownership and lifetime validation"]
    D --> H["Managed allocation policy"]
    D --> I["Optional arena / pool allocators"]
    F --> J["Deterministic close / release"]
    G --> K["Diagnostics and profiler"]
    H --> K
    I --> K
    J --> K
```

## Candidate mechanisms

### Stack and call frames

Use bounded, well-defined call-frame semantics. Local values that do not escape a function can have lifetimes tied to that frame. Returned values must remain valid according to the language's ownership rules.

### Ownership and borrowing

Explore compile-time ownership and borrowing checks for values that need deterministic destruction. The rules must prohibit dangling references, invalid aliasing, double-free, and use-after-free. The first version should prefer understandable rules over clever exceptions.

### Managed values

A managed-value facility may improve ergonomics for graph-shaped or dynamically typed data. If a garbage collector is selected, specify roots, tracing, cycles, pause behaviour, allocation thresholds, and how it interacts with deterministic resource cleanup.

### Specialized allocators

Arenas, pools, and tensor/buffer allocators may improve particular workloads. They should be optional implementation strategies with benchmarks, not universal claims about speed.

## Large-workload support

- Stream data in bounded chunks.
- Use lazy loading for expensive resources.
- Apply back-pressure to queues and pipelines.
- Close file, socket, and database resources deterministically.
- Offer resource limits and clear allocation failures.
- Provide allocation counters and heap profiles.
- Design concurrency and thread ownership together.

## Open design decisions

- Which values are owned by default?
- Which values, if any, are garbage-collected?
- How are cycles handled?
- What are the rules for shared mutable state and threads?
- How do foreign-function interfaces transfer ownership?
- How do allocation failure and out-of-memory errors propagate?

A hybrid ownership-plus-managed design may be useful, but it is substantially more complex. Do not combine models until the boundaries and safety guarantees are precise.
