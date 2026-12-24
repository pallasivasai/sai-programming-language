# SAI Development Roadmap

This roadmap is an ordered set of engineering milestones, not a schedule or a statement that features are already available.

| Stage | Focus | Exit criteria |
| --- | --- | --- |
| 0 | Language design | Grammar, types, scope, errors, and example semantics documented |
| 1 | Executable minimum | CLI reads a `.s` file and runs a Hello World program |
| 2 | Core language | Bindings, values, operators, conditions, loops, functions, and tests |
| 3 | Semantic checks | Scope resolution, type checking, and source-located diagnostics |
| 4 | Runtime | Core values, collections, strings, errors, and resource APIs |
| 5 | Memory safety | Documented lifetimes/ownership or managed-value rules with safety tests |
| 6 | Bytecode and VM | Bytecode specification and conformance-tested VM |
| 7 | Standard library | Math, files, networking, data, and database interfaces |
| 8 | Developer tools | Formatter, package manager, debugger, editor support |
| 9 | Ecosystem | AI and cybersecurity integrations with examples and security review |
| 10 | Self-hosting research | A documented bootstrap compiler process using SAI itself |

## Immediate next steps

1. Finalize the smallest language grammar.
2. Choose and document the compiler implementation language.
3. Build token and lexer tests.
4. Implement parser and AST tests.
5. Add a CLI that executes a minimal `.s` file.
6. Add CI to run the test suite on supported platforms.
