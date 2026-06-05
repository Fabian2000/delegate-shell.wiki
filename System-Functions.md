# System Functions

Delegate Shell provides built-in system functions organized by category.

Call system functions explicitly with `!!`:

```dgsh
ls!!()          # always calls the system function, never /usr/bin/ls
```

---

## Table of Contents

- [Always Available](#always-available)
- [I/O](#io)
- [Type Conversion](#type-conversion)
- [Collections](#collections)
- [Strings](#strings)
- [Math](#math)
- [Date and Time](#date-and-time)
- [Filesystem](#filesystem)
- [File I/O (Streaming)](#file-io-streaming)
- [Data Formats](#data-formats)
- [Network](#network)
- [Hashing](#hashing)
- [Threads](#threads)
- [Terminal](#terminal)
- [Process Control](#process-control)
- [System](#system)

---

## Access Levels

Builtins are grouped into **Core** and **All** access levels, controlled by the `BuiltinAccess` sandbox setting:

| Level | Categories |
|---|---|
| **Core** | Type Conversion, Strings, Collections, Math, Threads (if allowed) |
| **All** | Everything in Core plus I/O, Filesystem, File I/O, Network, Hashing, DateTime, Data Formats, Terminal, Process, System |
| **None** | No builtins. Only user-registered functions. |

`debugger()` is always available regardless of access level. `cd()` is only available in shell mode (registered by the CLI, not the library).

---

## Always Available

| Function | Signature | Returns | Description |
|---|---|---|---|
| `debugger()` | (none) | void | Trigger the interactive debugger (requires `--debug` flag) |

## Shell Only

These functions are registered by the CLI and are not available when embedding dgsh as a library.

| Function | Signature | Returns | Description |
|---|---|---|---|
| `cd(path)` | path: string | void | Change working directory |
| `run(@fn)` | fn: lambda | result | Execute `fn` with stdin, stdout, and stderr connected directly to the terminal. Any child process launched inside `fn` writes its output live and can read interactive input from the user. Outside of `run`, child output is captured into `result.out`/`result.err` instead. |
| `http_serve(port, handler)` | port: int, handler: lambda | void | Start an HTTP server on the given port. The handler receives a request object `{ method, path, body, headers }` and must return a response object `{ status, body, headers }`. Set `headers.content_type` to control the Content-Type header. |

```dgsh
debugger()          # pauses execution when --debug is active
cd("/tmp")          # shell mode only

# run: live output and interactive input
run(@() ffmpeg("-i", "input.mp4", "-c:v", "libx264", "output.mp4"))

# HTTP server
handle(req)
    if req.path == "/hello"
        return { status = 200, body = "Hello!", headers = { content_type = "text/plain" } }
    return { status = 404, body = "Not found", headers = { content_type = "text/plain" } }

http_serve(8080, @handle)
```

> **About `run()`** — Without `run`, dgsh captures every child process's stdout
> and stderr into the returned `result.out` and `result.err` strings, which
> means progress output (FFmpeg, `wget`, build tools) only becomes visible
> *after* the process exits. Inside a `run` lambda, stdin/stdout/stderr are
> inherited directly from the terminal: output streams live, and the child can
> read prompts from the user. The returned `result.out` and `result.err` are
> always empty in that mode — only `result.status` carries information.
> Inheritance is all-or-nothing per `run` call; there is no flag for streaming
> only one stream.

---

## I/O

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `print(s)` | s: string | void | Print to stdout (no newline) |
| `println(s)` | s: string | void | Print to stdout with newline |
| `errprint(s)` | s: string | void | Print to stderr (no newline) |
| `errprintln(s)` | s: string | void | Print to stderr with newline |

All four functions take exactly 1 string argument. Convert values with `str()` first.

```dgsh
print("Hello ")
println("World!")      # Hello World!\n
errprintln("Error!")   # prints to stderr
println(str(42))       # convert int to string first
```

---

## Type Conversion

**Access: Core**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `str(value)` | value: dyn | string | Convert any value to string |
| `int(value)` | value: dyn | int | Convert to integer (truncates floats) |
| `float(value)` | value: dyn | float | Convert to float |
| `bool(value)` | value: dyn | bool | Truthy check |
| `type(value)` | value: dyn | string | Get type name as string |
| `retype(obj, path, value)` | obj: object, path: string, value: dyn | object | Returns a new object with the field at path set to value (any type change allowed). Supports dot-notation (`"user.score"`) and indices (`"items[0]"`). Original object is unchanged. |
| `clone(value)` | value: dyn | dyn | Deep copy of lists and objects. Primitives are returned as-is. |

```dgsh
str(42)        # "42"
int("42")      # 42
int(3.7)       # 3 (truncates)
float(42)      # 42.0
bool("")       # false
bool("hello")  # true
type([1,2])    # "list"
```

---

## Collections

**Access: Core**

### Basic Operations

| Function | Signature | Returns | Description |
|---|---|---|---|
| `len(value)` | value: dyn | int | Length of list, string, or object |
| `push(list, value)` | list: list, value: dyn | void | Append element (in-place) |
| `pop(list)` | list: list | dyn | Remove and return last element |
| `insert(list, idx, value)` | list: list, idx: int, value: dyn | void | Insert at index (in-place) |
| `remove(list, idx)` | list: list, idx: int | dyn | Remove at index, return element |
| `has(obj, key)` | obj: object, key: string | bool | Check if object has key |
| `merge(obj1, obj2)` | obj1: object, obj2: object | object | Merge objects (right overwrites) |

```dgsh
items = [1, 2, 3]
len(items)            # 3
push(items, 4)        # items = [1, 2, 3, 4]
pop(items)            # returns 4
insert(items, 0, 0)   # items = [0, 1, 2, 3]
remove(items, 0)       # returns 0
```

### Searching and Sorting

| Function | Signature | Returns | Description |
|---|---|---|---|
| `sort(list)` | list: list | list | Sort ascending (new list) |
| `sort_by(list, fn)` | list: list, fn: lambda | list | Sort by extracted key |
| `index(list, value)` | list: list, value: dyn | int | First index of value (-1 if not found) |
| `find(list, fn)` | list: list, fn: lambda | dyn | First matching element (errors if none found) |
| `contains(target, value)` | target: dyn, value: dyn | bool | Check if list contains value or string contains substring |

**Lambda signatures:**

```dgsh
sort([3, 1, 2])                   # [1, 2, 3]

# sort_by: fn takes 1 element, returns a sortable key (int, float, or string)
get_age(person)
    return person.age
sort_by(people, @get_age)         # sorted by age ascending

# find: fn takes 1 element, returns true if it matches
is_admin(user)
    return user.role == "admin"
find(users, @is_admin)            # first admin user

index([10, 20, 30], 20)           # 1
contains([1, 2, 3], 2)            # true
contains("hello", "ell")          # true
```

### Transformation

| Function | Signature | Returns | Description |
|---|---|---|---|
| `map(list, fn)` | list: list, fn: lambda | list | Transform each element |
| `filter(list, fn)` | list: list, fn: lambda | list | Keep matching elements |
| `reduce(list, fn, init)` | list: list, fn: lambda, init: dyn | dyn | Fold with accumulator |
| `flat(list)` | list: list | list | Flatten one level |
| `unique(list)` | list: list | list | Remove duplicates |
| `zip(list1, list2)` | list1: list, list2: list | list | Pair elements from two lists |
| `reverse(value)` | value: dyn | dyn | Reverse list or string |

**Lambda signatures:**

```dgsh
# map: fn takes 1 element, returns transformed value
double(x)
    return x * 2
map([1, 2, 3], @double)               # [2, 4, 6]

# filter: fn takes 1 element, returns true to keep
is_even(x)
    return x % 2 == 0
filter([1, 2, 3, 4], @is_even)        # [2, 4]

# reduce: fn takes accumulator + element, returns new accumulator
add(acc, x)
    return acc + x
reduce([1, 2, 3], @add, 0)            # 6

flat([[1, 2], [3, 4]])                # [1, 2, 3, 4]
unique([1, 2, 2, 3])                  # [1, 2, 3]
zip([1, 2], ["a", "b"])               # [[1, "a"], [2, "b"]]
reverse([1, 2, 3])                    # [3, 2, 1]
```

### Aggregation

| Function | Signature | Returns | Description |
|---|---|---|---|
| `sum(list)` | list: list | number | Sum of numeric elements |
| `min(list)` | list: list | dyn | Minimum value |
| `max(list)` | list: list | dyn | Maximum value |
| `count(list, fn)` | list: list, fn: lambda | int | Count matching elements |
| `any(list, fn)` | list: list, fn: lambda | bool | True if any element matches |
| `all(list, fn)` | list: list, fn: lambda | bool | True if all elements match |

**Lambda signatures for count, any, all:** fn takes 1 element, returns bool.

```dgsh
sum([1, 2, 3, 4])                 # 10
min([3, 1, 2])                    # 1
max([3, 1, 2])                    # 3

is_positive(x)
    return x > 0
count([1, -2, 3, -4], @is_positive)  # 2
any([1, -2, 3], @is_positive)        # true
all([1, -2, 3], @is_positive)        # false
```

### Slicing and Ranges

| Function | Signature | Returns | Description |
|---|---|---|---|
| `slice(list, start, end)` | list: list, start: int, end: int | list | Extract sub-list |
| `range(start, end, [step])` | start: int, end: int, [step: int] | list | Generate integer sequence (inclusive) |

```dgsh
slice([10, 20, 30, 40], 1, 3)     # [20, 30]
range(0, 5)                        # [0, 1, 2, 3, 4, 5]
range(0, 10, 2)                    # [0, 2, 4, 6, 8, 10]
range(10, 0, -1)                   # [10, 9, 8, ..., 0]
```

---

## Strings

**Access: Core**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `split(s, delim)` | s: string, delim: string | list | Split string by delimiter |
| `join(list, delim)` | list: list, delim: string | string | Join list with delimiter |
| `trim(s)` | s: string | string | Remove leading/trailing whitespace |
| `upper(s)` | s: string | string | Convert to uppercase |
| `lower(s)` | s: string | string | Convert to lowercase |
| `replace(s, old, new)` | s: string, old: string, new: string | string | Replace all occurrences |
| `contains(s, sub)` | s: dyn, sub: dyn | bool | Check if string contains substring (also works on lists) |
| `starts_with(s, prefix)` | s: string, prefix: string | bool | Check prefix |
| `ends_with(s, suffix)` | s: string, suffix: string | bool | Check suffix |
| `substr(s, start, len)` | s: string, start: int, len: int | string | Extract substring |
| `index_of(s, sub)` | s: string, sub: string | int | Find substring position (-1 if not found) |
| `pad_left(s, width, char)` | s: string, width: int, char: string | string | Pad on left |
| `pad_right(s, width, char)` | s: string, width: int, char: string | string | Pad on right |
| `repeat(s, n)` | s: string, n: int | string | Repeat string n times |
| `reverse(value)` | value: dyn | dyn | Reverse characters (also works on lists) |
| `chars(s)` | s: string | list | Split into character list |
| `re_match(s, pattern)` | s: string, pattern: string | dyn | Regex match: returns list of groups, or false on no match |
| `re_match_all(s, pattern)` | s: string, pattern: string | list | Find all regex matches |
| `re_replace(s, pattern, replacement)` | s: string, pattern: string, replacement: string | string | Replace all regex matches |
| `re_split(s, pattern)` | s: string, pattern: string | list | Split string by regex pattern |
| `re_test(s, pattern)` | s: string, pattern: string | bool | Test if string matches regex |

```dgsh
split("a,b,c", ",")               # ["a", "b", "c"]
join(["a", "b", "c"], "-")        # "a-b-c"
trim("  hello  ")                  # "hello"
upper("hello")                     # "HELLO"
replace("foo bar foo", "foo", "x") # "x bar x"
substr("hello", 1, 3)             # "ell"
pad_left("42", 5, "0")            # "00042"
re_match("abc123", "([a-z]+)([0-9]+)")   # ["abc123", "abc", "123"]
re_match_all("a1 b2 c3", "\\w\\d")      # ["a1", "b2", "c3"]
re_replace("hello 123", "[0-9]+", "X")  # "hello X"
re_split("one,,two,,,three", ",+")      # ["one", "two", "three"]
re_test("hello123", "[0-9]+")            # true
```

---

## Math

**Access: Core**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `abs_num(n)` | n: number | number | Absolute value |
| `ceil(n)` | n: number | int | Ceiling |
| `floor(n)` | n: number | int | Floor |
| `round(n, [decimals])` | n: number, [decimals: int] | number | Round (int if 0 decimals, float otherwise) |
| `sqrt(n)` | n: number | float | Square root |
| `pow(base, exp)` | base: number, exp: number | number | Power |
| `log(n)` | n: number | float | Natural logarithm |
| `log10(n)` | n: number | float | Base-10 logarithm |
| `sin(n)` | n: number | float | Sine (radians) |
| `cos(n)` | n: number | float | Cosine (radians) |
| `tan(n)` | n: number | float | Tangent (radians) |
| `random()` | (none) | float | Random float 0.0 to 1.0 |
| `random_int(min, max)` | min: int, max: int | int | Random integer in range (inclusive) |
| `pi()` | (none) | float | 3.14159... |
| `infinity()` | (none) | float | Positive infinity |

```dgsh
abs_num(-42)           # 42
ceil(3.2)              # 4
floor(3.8)             # 3
round(3.456, 2)        # 3.46
sqrt(16.0)             # 4.0
random_int(1, 100)     # random number between 1 and 100
```

---

## Date and Time

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `now()` | (none) | object | Current time as `{ year, month, day, hour, min, sec, unix }` |
| `timestamp()` | (none) | int | Current Unix timestamp (seconds) |
| `date_format(ts, pattern)` | ts: int, pattern: string | string | Format timestamp with strftime pattern |
| `date_parse(s, pattern)` | s: string, pattern: string | int | Parse date string to Unix timestamp |
| `elapsed(start, end)` | start: int, end: int | int | Seconds between timestamps |

```dgsh
t = now()
println(str(t.year))              # 2026
println("{t.hour}:{t.min}")

ts = timestamp()
date_format(ts, "%Y-%m-%d")       # "2026-03-22"
```

---

## Filesystem

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `read(path)` | path: string | string | Read entire file as text |
| `write(path, content)` | path: string, content: dyn | void | Write to file (converts to string) |
| `append(path, content)` | path: string, content: dyn | void | Append to file (converts to string) |
| `exists(path)` | path: string | bool | Check if path exists |
| `is_file(path)` | path: string | bool | Check if path is a file |
| `is_dir(path)` | path: string | bool | Check if path is a directory |
| `mkdir(path)` | path: string | void | Create directory (with parents) |
| `rm(path)` | path: string | void | Remove file or directory |
| `cp(src, dst)` | src: string, dst: string | void | Copy file or directory (recursive) |
| `mv(src, dst)` | src: string, dst: string | void | Move / rename |
| `ls([path])` | [path: string] | list | List directory contents (defaults to ".") |
| `cwd()` | (none) | string | Current working directory |
| `basename(path)` | path: string | string | Get filename from path |
| `dirname(path)` | path: string | string | Get directory from path |
| `ext(path)` | path: string | string | Get file extension |
| `abs(path)` | path: string | string | Get absolute canonical path |
| `glob(pattern)` | pattern: string | list | Match files by glob pattern |
| `tempfile()` | (none) | string | Create temporary file, return path |
| `tempdir()` | (none) | string | Create temporary directory, return path |
| `filesize(path)` | path: string | int | Get file size in bytes |

The `ls!!()` system function returns a list of objects with `name`, `size`, and `type` fields. Calling `ls()` without `!!` runs `/usr/bin/ls` and returns a `CommandResult`.

```dgsh
content = read("config.toml")
write("output.txt", "hello")
append("log.txt", "new line\n")

for f in ls!!("/home")
    println(f.name + " - " + str(f.size) + " bytes")

files = glob("src/*.rs")
println("{len(files)} Rust files found")
```

---

## File I/O (Streaming)

**Access: All**

For large files, use streaming instead of reading everything into memory.

| Function | Signature | Returns | Description |
|---|---|---|---|
| `open_file(path)` | path: string | file_handle | Open file for reading |
| `read_line(fh)` | fh: file_handle | string | Read next line (returns `Err("...EOF")` at end) |
| `read_chunk(fh, size)` | fh: file_handle, size: int | bytes | Read n bytes (returns `Err("...EOF")` at end) |
| `close_file(fh)` | fh: file_handle | void | Close file handle |
| `read_bytes(path)` | path: string | bytes | Read entire file as bytes |
| `write_bytes(path, data)` | path: string, data: bytes | void | Write bytes to file |
| `append_bytes(path, data)` | path: string, data: bytes | void | Append bytes to file |
| `byte_len(data)` | data: bytes | int | Length of bytes |
| `byte_at(data, idx)` | data: bytes, idx: int | int | Byte value at index (0-255) |
| `byte_slice(data, start, end)` | data: bytes, start: int, end: int | bytes | Extract byte range |
| `to_bytes(s)` | s: string | bytes | String to UTF-8 bytes |
| `from_bytes(data)` | data: bytes | string | UTF-8 bytes to string |
| `bytes_from_list(list)` | list: list | bytes | Create bytes from list of ints (0-255) |

`read_line()` and `read_chunk()` return `Err("...EOF")` at end-of-file, not `false`. Use `?` to catch the error:

### Reading Line by Line

```dgsh
fh = open_file("huge.log")
line? = read_line(fh)
while line?
    println(line)
    line? = read_line(fh)
close_file(fh)
```

### Chunk Processing

```dgsh
fh = open_file("large.bin")
chunk? = read_chunk(fh, 4096)
while chunk?
    # process chunk...
    chunk? = read_chunk(fh, 4096)
close_file(fh)
```

---

## Data Formats

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `from_json(s)` | s: string | dyn | Parse JSON |
| `to_json(value)` | value: dyn | string | Convert to pretty-printed JSON |
| `from_toml(s)` | s: string | dyn | Parse TOML |
| `to_toml(value)` | value: dyn | string | Convert to TOML |
| `from_yaml(s)` | s: string | dyn | Parse YAML |
| `to_yaml(value)` | value: dyn | string | Convert to YAML |
| `from_csv(s)` | s: string | list | Parse CSV to list of objects (first row = headers) |
| `to_csv(list)` | list: list | string | Convert list of objects to CSV |
| `to_base64(s)` | s: string | string | Base64 encode |
| `from_base64(s)` | s: string | string | Base64 decode |
| `to_hex(s)` | s: string | string | Hex encode |
| `from_hex(s)` | s: string | string | Hex decode |
| `url_encode(s)` | s: string | string | URL percent-encode |
| `url_decode(s)` | s: string | string | URL percent-decode |

```dgsh
data = from_json(read("config.json"))
println(data.name)

csv_data = from_csv(read("data.csv"))
for row in csv_data
    println(row.name + ": " + row.value)

encoded = to_base64("Hello, World!")   # "SGVsbG8sIFdvcmxkIQ=="
decoded = from_base64(encoded)          # "Hello, World!"
```

---

## Network

**Access: All**

Disabled when `allow_network` is `false` in sandbox mode.

| Function | Signature | Returns | Description |
|---|---|---|---|
| `http_get(url, [headers])` | url: string, [headers: object] | object | GET request |
| `http_post(url, body, [headers])` | url: string, body: string, [headers: object] | object | POST request |
| `http_put(url, body, [headers])` | url: string, body: string, [headers: object] | object | PUT request |
| `http_delete(url, [headers])` | url: string, [headers: object] | object | DELETE request |
| `download(url, path)` | url: string, path: string | void | Download file to path |
| `hostname()` | (none) | string | System hostname |
| `ip()` | (none) | string | Local IP address |

HTTP functions return `{ status, body }`:

```dgsh
resp = http_get("https://api.example.com/users")
if resp.status == 200
    users = from_json(resp.body)
    for user in users
        println(user.name)

http_post("https://api.example.com/data", to_json({ key = "value" }), {
    content_type = "application/json"
})

download("https://example.com/file.zip", "/tmp/file.zip")
```

---

## Hashing

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `md5(s)` | s: string | string | MD5 hash (hex) |
| `sha256(s)` | s: string | string | SHA-256 hash (hex) |
| `sha512(s)` | s: string | string | SHA-512 hash (hex) |
| `uuid()` | (none) | string | Generate UUID v4 |

```dgsh
sha256("password")     # "5e884898da28047151d0e56f8dc..."
uuid()                 # "a1b2c3d4-e5f6-..."
```

---

## Threads

**Access: Core** (only when threads are allowed)

| Function | Signature | Returns | Description |
|---|---|---|---|
| `thread(fn)` | fn: lambda | thread_handle | Spawn a new thread |
| `wait(handle)` | handle: thread_handle | dyn | Wait for thread, return result |
| `wait_all(list)` | list: list | list | Wait for all threads, return results |
| `wait_any(list)` | list: list | dyn | Wait for first thread to finish |

```dgsh
t1 = thread(@heavy_computation(data1))
t2 = thread(@heavy_computation(data2))

results = wait_all([t1, t2])
println("Done: " + str(len(results)) + " results")
```

---

## Terminal

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `set_color(color)` | color: string | void | Set text color |
| `set_bg(color)` | color: string | void | Set background color |
| `set_bold(on)` | on: bool | void | Enable/disable bold |
| `set_dim(on)` | on: bool | void | Enable/disable dim |
| `set_underline(on)` | on: bool | void | Enable/disable underline |
| `reset_style()` | (none) | void | Reset all styles |
| `clear()` | (none) | void | Clear terminal screen |
| `cursor_pos(row, col)` | row: int, col: int | void | Move cursor |
| `term_size()` | (none) | object | Get `{ width, height }` |

Available colors: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `gray`/`grey`, and `bright_*` variants.

```dgsh
set_color("red")
set_bold(true)
println("ERROR: Something went wrong!")
reset_style()

size = term_size()
println("Terminal: " + str(size.width) + "x" + str(size.height))
```

---

## Process Control

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `get_processes()` | (none) | list | All running processes |
| `get_process_by_name(name)` | name: string | list | Find processes by name (case-insensitive substring match) |
| `get_process_by_id(pid)` | pid: int | dyn | Get process by PID |
| `kill_process(proc)` | proc: object | bool | Terminate a process (SIGTERM) |
| `is_process_running(proc)` | proc: object | bool | Check if process is alive |

Process objects have `name`, `id`, and (on Linux) `memory_kb` fields:

```dgsh
procs = get_process_by_name("nginx")
for p in procs
    println(p.name + " (PID: " + str(p.id) + ")")

if is_process_running(procs[0])
    kill_process(procs[0])
```

---

## System

**Access: All**

| Function | Signature | Returns | Description |
|---|---|---|---|
| `env(name)` | name: string | string | Get environment variable |
| `env_set(name, value)` | name: string, value: string | void | Set environment variable (disabled in sandbox) |
| `env_all()` | (none) | object | Get all environment variables |
| `os()` | (none) | string | Operating system (`"linux"`, `"macos"`, `"windows"`) |
| `arch()` | (none) | string | CPU architecture (`"x86_64"`, `"aarch64"`, etc.) |
| `pid()` | (none) | int | Current process ID |
| `home()` | (none) | string | Home directory path |
| `which(name)` | name: string | string | Find executable in PATH |
| `args()` | (none) | list | Command-line arguments (after script path) |
| `input(prompt)` | prompt: string | string | Read line from stdin (returns `Err("...EOF")` at end) |
| `exec(path, args)` | path: string, args: list | dyn | Execute program by path (disabled in sandbox) |
| `exec_in(path, args, stdin)` | path: string, args: list, stdin: dyn | dyn | Execute with stdin piped in (disabled in sandbox) |
| `sleep(duration)` | duration: number | void | Sleep (int = milliseconds, float = seconds) |
| `exit([code])` | [code: int] | void | Exit the program (default code 0) |
| `refresh_env()` | (none) | void | Reload environment and clear PATH cache |
| `on_event(name, handler)` | name: string, handler: lambda | void | Register an event handler. Events: "exit" (normal end), "cancel" (Ctrl+C) |

`exec()` and `exec_in()` return a result with `status`, `out`, and `err` fields.

`input()` returns `Err("...EOF")` at end-of-input, not `false`.

```dgsh
println("OS: " + os())            # "linux"
println("Arch: " + arch())        # "x86_64"
println("Home: " + home())        # "/home/user"

path = env("PATH")
env_set("MY_VAR", "hello")

name = input("Enter your name: ")
println("Hello, {name}!")

result = exec("/usr/bin/python3", ["script.py"])
println(result.out)
```
