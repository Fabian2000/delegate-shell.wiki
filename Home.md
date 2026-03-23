# Delegate Shell (dgsh)

Delegate Shell is a hybrid shell language. It combines the directness of shell scripting with the structure of a programming language. Use it as a script runner, an interactive shell, or embed it as a scripting engine in your own applications.

## Why Delegate Shell?

- **Minimal syntax.** No keywords for variables or functions. Context determines meaning.
- **Fast.** Auto mode scores each function and picks the best execution path. Simple scripts run instantly via tree-walking with zero compilation overhead. Compute-heavy functions are JIT-compiled to native code (x86_64, ARM64). Competitive with Python and Node.js.
- **Type-safe.** Variables are typed at first assignment. Type annotations and structural object typing available. No implicit coercion.
- **Error handling built in.** `?=` assignment and `?` checks make error handling explicit without boilerplate.
- **Sandboxing.** Disable exec, network, or entire builtin categories per interpreter instance.
- **Cross-platform.** Runs on Linux, macOS, and Windows.
- **160+ built-in functions.** File I/O, networking, JSON/YAML/TOML, threading, hashing, and more.
- **C-ABI FFI.** Embed dgsh in any language via `libdelegate_shell.so` (29 exported functions).

## Execution Modes

dgsh supports multiple execution modes, selectable via CLI flags or the embedding API:

| Mode | Flag | Description |
| --- | --- | --- |
| Auto (default) | _(none)_ | Scores each function. Simple scripts run via TreeWalk, compute-heavy functions are JIT-compiled |
| TreeWalk | `--tw` | Interprets the AST directly. Zero startup overhead, no compilation step |
| JIT | `--jit` | Bytecode VM + JIT compilation. Hot functions become native code, the rest runs on the VM |
| VM | `--vm` | Bytecode VM only. No JIT compilation. Used automatically as fallback on platforms without JIT support (e.g. iOS) |

## Table of Contents

1. **[Installation](Installation)** -- How to install and run dgsh
2. **[Getting Started](Getting-Started)** -- Quick overview of the language
3. **[Language Reference](Language-Reference)** -- Complete, detailed documentation of every language feature
4. **[System Functions](System-Functions)** -- All built-in functions, organized by category
5. **[Migration Guide](Migration-Guide)** -- How to convert Bash scripts to dgsh (experimental)
6. **[Examples](Examples)** -- Real-world scripts and patterns
7. **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** -- Common questions and solutions
