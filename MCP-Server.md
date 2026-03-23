# MCP Server

dgsh includes a built-in [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. This allows AI tools like Claude Code, Cursor, and other MCP-compatible editors to execute, debug, and analyze dgsh scripts.

## Starting the Server

```sh
dgsh --mcp
```

This starts the MCP server on stdio (JSON-RPC). The server is managed by the AI tool (Claude Code, Cursor, etc.) and stays running as long as the tool keeps the connection open. You do not need to start it manually.

## Configuration

### Claude Code

Add to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "dgsh": {
      "command": "dgsh",
      "args": ["--mcp"]
    }
  }
}
```

Restart Claude Code after adding the configuration. The dgsh tools will appear as available tools.

### Cursor

Add to `.cursor/mcp.json` in your project root:

```json
{
  "mcpServers": {
    "dgsh": {
      "command": "dgsh",
      "args": ["--mcp"]
    }
  }
}
```

Restart Cursor after adding the configuration.

## Tools

### run_source

Execute dgsh source code and return captured output.

**Parameters:**

| Name   | Type   | Required | Description                     |
|--------|--------|----------|---------------------------------|
| `code` | string | yes      | The dgsh source code to execute |

**Request:**

```json
{"name": "run_source", "arguments": {"code": "println(\"Hello!\")"}}
```

**Response (script completed):**

```json
{
  "output": "Hello!\n",
  "finished": true,
  "session_id": "s1",
  "waiting_for_input": false
}
```

**Response (script paused at `input()`):**

```json
{
  "output": "Enter name: ",
  "finished": false,
  "session_id": "s1",
  "waiting_for_input": true
}
```

When `waiting_for_input` is `true`, the script is paused and waiting for user input. Use `provide_input` with the returned `session_id` to resume execution.

**Response (runtime error):**

```json
{
  "output": "",
  "error": "Division by zero",
  "finished": true,
  "session_id": "s1",
  "waiting_for_input": false
}
```

The `error` field is only present when the script failed. The `output` field may contain partial output produced before the error.

**Response fields:**

| Field               | Type             | Description                                                                                                                                         |
|---------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `output`            | string           | All text produced by `print`/`println`/`errprint`/`errprintln` since the last response. `errprint`/`errprintln` output is prefixed with `[stderr]`. |
| `finished`          | bool             | `true` if the script has completed (successfully or with error). `false` if the script is paused waiting for input.                                 |
| `session_id`        | string           | Unique session identifier. Use this with `provide_input` or `session_end`.                                                                          |
| `waiting_for_input` | bool             | `true` if the script called `input()` and is waiting for a value.                                                                                   |
| `error`             | string or absent | Only present when the script encountered a runtime error. Contains the error message.                                                               |

### run_file

Execute a `.dgsh` file. Behaves identically to `run_source` but reads the code from a file. Supports `input()` pausing and session management the same way.

**Parameters:**

| Name   | Type   | Required | Description                                   |
|--------|--------|----------|-----------------------------------------------|
| `path` | string | yes      | Absolute or relative path to the `.dgsh` file |

**Request:**

```json
{"name": "run_file", "arguments": {"path": "/home/user/scripts/hello.dgsh"}}
```

**Response:** Same format as `run_source`. Returns an error if the file does not exist or cannot be read.

### provide_input

Send input text to a paused session that is waiting for `input()`.

**Parameters:**

| Name         | Type   | Required | Description                                           |
|--------------|--------|----------|-------------------------------------------------------|
| `session_id` | string | yes      | The session ID returned by `run_source` or `run_file` |
| `input`      | string | yes      | The text to provide as input                          |

**Request:**

```json
{"name": "provide_input", "arguments": {"session_id": "s1", "input": "Alice"}}
```

**Response:** Same format as `run_source`. The `output` field contains only the NEW output produced after the input was provided (the buffer is cleared between calls). If the script hits another `input()`, it pauses again with `waiting_for_input: true`. If the script finishes, `finished` is `true`.

**Example flow with multiple inputs:**

1. `run_source` with code that calls `input()` twice:
   - Response: `{"output": "Name? ", "waiting_for_input": true, "session_id": "s1", ...}`
2. `provide_input` with `session_id: "s1"` and `input: "Alice"`:
   - Response: `{"output": "Age? ", "waiting_for_input": true, "session_id": "s1", ...}`
3. `provide_input` with `session_id: "s1"` and `input: "30"`:
   - Response: `{"output": "Hello Alice, age 30!\n", "finished": true, "session_id": "s1", ...}`

### debug_start

Start a debug session. The script runs in tree-walk mode until it hits the first `debugger()` call, then pauses. If the script has no `debugger()` call, it runs to completion.

**Parameters:**

| Name   | Type   | Required | Description                   |
|--------|--------|----------|-------------------------------|
| `code` | string | yes      | The dgsh source code to debug |

**Request:**

```json
{"name": "debug_start", "arguments": {"code": "x = 10\ny = 20\ndebugger()\nz = x + y\nprintln(\"{z}\")"}}
```

**Response (paused at debugger):**

```json
{
  "output": "",
  "finished": false,
  "session_id": "s1",
  "waiting_for_input": false,
  "debug_stop": {
    "line": 3,
    "column": 1,
    "file": "<stdin>",
    "function": "",
    "variables": [
      {"name": "x", "value": "10", "type": "int"},
      {"name": "y", "value": "20", "type": "int"}
    ],
    "call_stack": [],
    "source": [
      {"line": 1, "content": "x = 10", "current": false},
      {"line": 2, "content": "y = 20", "current": false},
      {"line": 3, "content": "debugger()", "current": true},
      {"line": 4, "content": "z = x + y", "current": false},
      {"line": 5, "content": "println(\"{z}\")", "current": false}
    ]
  }
}
```

**debug_stop fields:**

| Field        | Type             | Description                                                                                                                                                                                     |
|--------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `line`       | int              | Current line number (1-based)                                                                                                                                                                   |
| `column`     | int              | Current column number (1-based)                                                                                                                                                                 |
| `file`       | string           | File name. `<stdin>` for code passed via `debug_start`. File path for `run_file`.                                                                                                               |
| `function`   | string           | Name of the current function. Empty string if at top level.                                                                                                                                     |
| `variables`  | array            | All variables in scope. Each element: `{"name": string, "value": string, "type": string}`.                                                                                                      |
| `call_stack` | array of strings | Function names on the call stack. Empty at top level. Example: `["outer", "inner"]` when inside `inner()` called from `outer()`.                                                                |
| `source`     | array            | Source lines around the current position (3 lines before and after). Each element: `{"line": int, "content": string, "current": bool}`. The line where execution is paused has `current: true`. |

### debug_step

Continue a paused debug session with an action.

**Parameters:**

| Name         | Type   | Required | Description                                          |
|--------------|--------|----------|------------------------------------------------------|
| `session_id` | string | yes      | The debug session ID                                 |
| `action`     | string | yes      | One of: `step_over`, `step_into`, `continue`, `quit` |

**Actions:**

| Action      | Behavior                                                                                                                                                                                             |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `step_over` | Execute the current line and pause at the next line. If the current line calls a function, the function executes completely and the debugger pauses after it returns.                                |
| `step_into` | Execute the current line and pause at the next line. If the current line calls a function, the debugger pauses at the first line inside that function. Variables inside the function become visible. |
| `continue`  | Resume execution until the next `debugger()` call or until the script finishes.                                                                                                                      |
| `quit`      | Stop execution immediately. The session ends.                                                                                                                                                        |

**Request:**

```json
{"name": "debug_step", "arguments": {"session_id": "s1", "action": "step_over"}}
```

**Response:** Same format as `debug_start`. Contains `debug_stop` if the script paused again, or `finished: true` if the script completed.

**Example debug flow:**

1. `debug_start` with code containing `debugger()`:
   - Response: paused at `debugger()` line, shows variables `x` and `y`
2. `debug_step` with `action: "step_over"`:
   - Response: paused at next line (`z = x + y`), `z` not yet in variables
3. `debug_step` with `action: "step_over"`:
   - Response: paused at `println("{z}")`, `z` now visible with value `"30"`
4. `debug_step` with `action: "continue"`:
   - Response: `finished: true`, `output: "30\n"`

### lint

Parse dgsh code and check for syntax errors without executing it.

**Parameters:**

| Name   | Type   | Required | Description                   |
|--------|--------|----------|-------------------------------|
| `code` | string | yes      | The dgsh source code to check |

**Request:**

```json
{"name": "lint", "arguments": {"code": "x = 42\nprintln(\"{x}\")"}}
```

**Response (valid):**

```text
OK: no errors
```

**Response (syntax error):**

```text
Error: Unexpected token: Newline
```

Only checks syntax. Does not detect runtime errors like undefined variables or type mismatches.

### list_builtins

List all available built-in function names.

**Parameters:** None.

**Request:**

```json
{"name": "list_builtins", "arguments": {}}
```

**Response:**

```text
170 builtins: abs, abs_num, all, any, append, append_bytes, arch, args, ...
```

Returns a single line with the count and a comma-separated list of all builtin function names.

### session_end

End a running or debug session and free all associated resources (threads, buffers, channels).

**Parameters:**

| Name         | Type   | Required | Description           |
|--------------|--------|----------|-----------------------|
| `session_id` | string | yes      | The session ID to end |

**Request:**

```json
{"name": "session_end", "arguments": {"session_id": "s1"}}
```

**Response:**

```text
Session 's1' ended
```

Returns an error if the session ID does not exist. Sessions that finish normally (`finished: true`) are cleaned up automatically. Use `session_end` to cancel a session that is still waiting for input or paused in the debugger.

## Session Lifecycle

```text
run_source / debug_start
        |
        v
  [session created, session_id returned]
        |
        +----> finished: true  ---->  session auto-cleaned
        |
        +----> waiting_for_input: true
        |           |
        |           v
        |     provide_input(session_id, text)
        |           |
        |           +----> finished: true  ---->  session auto-cleaned
        |           +----> waiting_for_input: true  ---->  (loop)
        |
        +----> debug_stop present
                    |
                    v
              debug_step(session_id, action)
                    |
                    +----> finished: true  ---->  session auto-cleaned
                    +----> debug_stop present  ---->  (loop)
                    +----> action was "quit"  ---->  session ended

  At any point:
        session_end(session_id)  ---->  session force-ended
```

Sessions that are not interacted with stay alive until the MCP server shuts down. For long-running servers, always call `session_end` when done.

## Output Capture

The MCP server overrides `print`, `println`, `errprint`, and `errprintln` to capture output into an internal buffer instead of writing to stdout/stderr. This prevents script output from corrupting the JSON-RPC stream.

- `print(text)` and `println(text)` output appears in the `output` field as-is.
- `errprint(text)` and `errprintln(text)` output appears in the `output` field prefixed with `[stderr]`.
- The output buffer is cleared between interactions (`provide_input`, `debug_step`), so each response contains only the NEW output since the last call.
