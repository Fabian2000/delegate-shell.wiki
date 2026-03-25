# Installation

## Quick Install

**Linux / macOS:**

```bash
curl -sSL https://raw.githubusercontent.com/Fabian2000/delegate-shell/main/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/Fabian2000/delegate-shell/main/install.ps1 | iex
```

This downloads the latest release binary for your platform and installs it.

## Building from Source

Building from source requires a Rust toolchain (1.85+).

```bash
git clone https://github.com/Fabian2000/delegate-shell.git
cd delegate-shell
cargo build --release
```

The binary will be at `target/release/dgsh`. Copy it somewhere on your `PATH`:

```bash
sudo cp target/release/dgsh /usr/local/bin/
```

Verify the installation:

```bash
dgsh -c 'println("dgsh is working")'
```

## Running Scripts

```bash
# Run a script file
dgsh script.dgsh

# Run a one-liner
dgsh -c 'println("Hello, World!")'

# Start the interactive REPL
dgsh
```

## CLI Flags

| Flag | Description |
| --- | --- |
| `dgsh <file>` | Run a script file |
| `dgsh -c '<code>'` | Execute a one-liner |
| `dgsh -migrate <file>` | Convert a Bash script to dgsh (experimental) |
| `dgsh` (no args) | Start the interactive REPL |
| `--vm` | Force bytecode VM execution |
| `--jit` | Force JIT compilation |
| `--tw` | Force tree-walk interpretation |
| `--compile` | AOT compilation -- produces a standalone native binary |
| `--debug` | Force TreeWalk with interactive stepping |
| `--mcp` | Start the MCP server for AI tool integration |
| `--version` | Show version |

## What Can You Do with dgsh?

Once installed, dgsh supports a wide range of tasks out of the box:

- Run scripts and one-liners with multiple execution backends (TreeWalk, VM, JIT, AOT)
- Call any program on your PATH as a function
- Build HTTP servers with `http_serve` -- no external dependencies
- Call C libraries directly using `teach`/FFI
- Embed dgsh in other applications via the Rust API or C-ABI shared library

## Shebang Support

Make dgsh scripts directly executable:

```dgsh
#!/usr/bin/env dgsh

println("Hello from dgsh!")
```

Then mark the file as executable and run it:

```bash
chmod +x script.dgsh
./script.dgsh
```

## Embedding as a Library

You can embed the dgsh runtime in a Rust project by adding it as a dependency in your `Cargo.toml`:

```toml
[dependencies]
delegate-shell = { path = "path/to/delegate-shell" }
```

The public API exposes `Runtime`, `Value`, `Param`, `Type`, and `ExecutionMode`:

```rust
use delegate_shell::interpreter::value::Value;
use delegate_shell::builtins::registry::{Param, Type};
use delegate_shell::Runtime;

fn main() -> Result<(), String> {
    let mut engine = Runtime::new()?;

    // Register a custom builtin
    engine.register("greet", &[Param::Required(Type::String)], Type::String,
        |args, _| {
            let name = args[0].as_str_ref().ok_or("expected string".to_string())?;
            Ok(Value::string_from(&format!("Hello, {name}!")))
        }
    )?;

    // Run dgsh code
    engine.run_source("println(greet(\"World\"))")?;

    Ok(())
}
```

## FFI: Shared Library for C, Python, and Other Languages

Build dgsh as a shared library to call from C, Python, or any language with C FFI support.

### Building the Shared Library

```bash
cargo build --release
```

This produces `target/release/libdelegate_shell.so` (Linux), `libdelegate_shell.dylib` (macOS), or `delegate_shell.dll` (Windows).

### Calling from C

```c
#include <stdio.h>

// Functions exported by libdelegate_shell
extern void* dgsh_new(void);
extern int dgsh_run_source(void* engine, const char* code);
extern void dgsh_free(void* engine);

int main() {
    void* engine = dgsh_new();
    dgsh_run_source(engine, "println(\"Hello from C\")");
    dgsh_free(engine);
    return 0;
}
```

Compile and link:

```bash
gcc -o my_app my_app.c -L target/release -ldelegate_shell
LD_LIBRARY_PATH=target/release ./my_app
```

### Calling from Python

```python
import ctypes

lib = ctypes.CDLL("target/release/libdelegate_shell.so")

lib.dgsh_new.restype = ctypes.c_void_p
lib.dgsh_run_source.argtypes = [ctypes.c_void_p, ctypes.c_char_p]
lib.dgsh_free.argtypes = [ctypes.c_void_p]

engine = lib.dgsh_new()
lib.dgsh_run_source(engine, b'println("Hello from Python")')
lib.dgsh_free(engine)
```
