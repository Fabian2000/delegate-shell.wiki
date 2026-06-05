# Examples

Practical scripts showing dgsh in action. Every snippet on this page has been verified against the current `dgsh` interpreter.

---

## Variables and Strings

```dgsh
name = "Alice"
age = 30
pi = 3.14159
active = true

# Variables keep their inferred type after the first assignment.
counter = 0
counter = counter + 1

# String interpolation
println("Name: {name}, Age: {age}")
println("Pi to 2 decimals: {round(pi, 2)}")
```

---

## Type Annotations

```dgsh
count: int = 42
label: string = "status"
ratio: float = 0.75
flag: bool = true

# Function parameters and return type
add(a: int, b: int): int
    return a + b

greet(name: string): string
    return "Hello, {name}"

# Lists do not take a generic parameter - the type is inferred.
scores = [95, 87, 73, 100]
names = ["Alice", "Bob", "Carol"]
```

---

## The dyn Keyword

`dyn` makes a parameter generic: the type is re-inferred on each call. Without `dyn`, the first call locks the parameter type permanently.

```dgsh
process(dyn data)
    println("Received: {data}")

process("a string")    # data is string for this call
process(42)            # data is int for this call
process([1, 2, 3])    # data is list for this call

# Without dyn, the first call locks the parameter type:
strict(x)
    println("{x}")
strict(1)
# strict("hi")   # would fail: inferred as int from first call
```

---

## Functions

```dgsh
deploy(env: string, version: string)
    println("Deploying v{version} to {env}")

deploy("production", "2.4.1")

factorial(n: int): int
    if n <= 1
        return 1
    return n * factorial(n - 1)

println("10! = {factorial(10)}")

# Optional parameters use angle brackets.
greet(name: string, <greeting>)
    g = "Hello"
    if <greeting>
        g = greeting
    println("{g}, {name}!")

greet("Alice")
greet("Bob", "Hi")
```

---

## Control Flow

```dgsh
temp = 35

if temp > 30
    println("Hot")
else if temp > 15
    println("Mild")
else
    println("Cold")

# while loop
attempts = 0
while attempts < 3
    println("Attempt {attempts}")
    attempts = attempts + 1

# for over a range (BOTH ends are inclusive: 0,1,2,3)
for i in 0..3
    println("Index: {i}")

# for over a list
languages = ["Rust", "dgsh", "Python"]
for lang in languages
    println("Language: {lang}")
```

---

## Lists

```dgsh
tasks = ["write tests", "fix bug", "deploy"]
push(tasks, "update docs")

println("Tasks ({len(tasks)}):")
for task in tasks
    println("  - {task}")

is_even(n: int): bool
    return n % 2 == 0

double(n: int): int
    return n * 2

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = filter(numbers, @is_even)
doubled = map(evens, @double)
println("Doubled evens: {doubled}")

names = ["Charlie", "Alice", "Bob"]
println("Sorted: {sort(names)}")
```

---

## Objects

```dgsh
# Object literals use = between key and value.
server = {
    host = "10.0.1.5",
    port = 8080,
    tags = ["web", "production"]
}

println("Connecting to {server.host}:{server.port}")

# Nested objects
config = {
    database = {
        host = "db.internal",
        port = 5432,
        pool_size = 10
    },
    cache = {
        enabled = true,
        ttl = 300
    }
}

println("DB pool size: {config.database.pool_size}")
println("Cache TTL: {config.cache.ttl}s")
```

---

## Lambdas

Pass named functions with `@name`, or use inline lambdas with `@(params) expr`.

```dgsh
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

# Inline lambdas: @(params) expr
println("Doubled: {map(numbers, @(n) n * 2)}")
println("Evens:   {filter(numbers, @(n) n % 2 == 0)}")
println("Sum:     {reduce(numbers, @(a, b) a + b, 0)}")

# sort_by takes a key extractor (1 arg), not a comparator
people = [
    {name = "Charlie", age = 30},
    {name = "Alice", age = 25},
    {name = "Bob", age = 28}
]
sorted = sort_by(people, @(p) p.age)
for p in sorted
    println("{p.name}: {p.age}")

# filter with a named function
words = ["apple", "banana", "avocado", "blueberry", "apricot"]
a_words = filter(words, @(w) starts_with(w, "a"))
println("a-words: {a_words}")

# Named functions work the same way as inline lambdas:
double(n: int): int
    return n * 2

println("Pre-bound: {map([1,2,3], @double)}")
```

---

## Error Handling

dgsh has no `try`/`catch`. Use `x? = call()` to capture an error, then `if x?` to check.

```dgsh
safe_divide(a: float, b: float): float
    if b == 0.0
        throw "division by zero"
    return a / b

result? = safe_divide(10.0, 0.0)
if result?
    println("Error: {result?.error}")
else
    println("Result: {result}")

# A throw without ?= aborts the script.
load_settings(path: string): object
    content = read(path)
    if len(content) == 0
        throw "Empty config at {path}"
    return from_json(content)

settings? = load_settings("missing.json")
if settings?
    println("Using defaults (load failed: {settings?.error})")
```

`->` crashes on errors (fatal, not catchable). `?>` returns the error early instead, so an error variable can receive it.

```dgsh
safe_divide(a: float, b: float): float
    if b == 0.0
        throw "division by zero"
    return a / b

# ?> returns the error instead of crashing
result? = safe_divide(10.0, 0.0) ?> str($)
if result?
    println("caught: {result?.error}")
else
    println("got: {result}")
```

---

## Match

```dgsh
status_code = 404

match status_code
    200
        println("OK")
    301
        println("Moved Permanently")
    404
        println("Not Found")
    500
        println("Internal Server Error")
    default
        println("Unknown status: {status_code}")

command = "deploy"

match command
    "build"
        println("Compiling project...")
    "test"
        println("Running test suite...")
    "deploy"
        println("Deploying to production...")
    default
        println("Unknown command: {command}")
```

---

## Enum

An enum is sugar for an object whose fields are integer constants starting at 0.

```dgsh
enum LogLevel
    DEBUG
    INFO
    WARN
    ERROR

log(level: int, message: string)
    prefix = "[UNKNOWN]"
    match level
        LogLevel.DEBUG
            prefix = "[DEBUG]"
        LogLevel.INFO
            prefix = "[INFO]"
        LogLevel.WARN
            prefix = "[WARN]"
        LogLevel.ERROR
            prefix = "[ERROR]"
    println("{prefix} {message}")

log(LogLevel.INFO, "Server started on port 8080")
log(LogLevel.ERROR, "Connection refused")
```

---

## Threads, Atomics, and the Send Operator

```dgsh
worker(id: int): string
    println("Worker {id} starting")
    sleep(100)
    return "Worker {id} done"

t1 = thread(@worker(1))
t2 = thread(@worker(2))
t3 = thread(@worker(3))

results = wait_all([t1, t2, t3])
for r in results
    println(r)
```

`->` sends data through a chain of operations. The value before `->` becomes `$` in the expression after it.

```dgsh
write("/tmp/sample.log", "INFO start\nERROR boom\nINFO mid\nERROR fail\nINFO end\n")

has_error(line: string): bool
    return contains(line, "ERROR")

count = read("/tmp/sample.log") -> split!!($, "\n") -> filter($, @has_error) -> len($)
println("Error lines: {count}")
```

Values declared with `atomic` are thread-safe and shared by reference when passed to threads.

```dgsh
bump(v)
    v++

counter = atomic 0
threads = []
for i in 0..9
    push(threads, thread(@bump(counter)))

wait_all(threads)
println("Final value: {counter}")
```

---

## File Operations

```dgsh
write("output.txt", "Line 1\nLine 2\nLine 3\n")
content = read("output.txt")
println("File contents:\n{content}")

# Append to a file
append("output.txt", "Line 4\n")

if is_file("output.txt")
    println("File exists")

mkdir("build/artifacts")
for entry in ls!!(".")
    println("  {entry.name}")

cp("output.txt", "output.bak")

# Line-by-line reading. read_line throws on EOF, so capture with ?=.
fh = open_file("/var/log/syslog")
count = 0
line? = read_line(fh)
while !line?
    count++
    line? = read_line(fh)
close_file(fh)
println("Total lines: {count}")
```

---

## HTTP Requests

`env` collides with the `/usr/bin/env` binary on POSIX systems, so call the builtin explicitly with `env!!`.

```dgsh
resp = http_get("https://api.github.com/repos/Fabian2000/delegate-shell")
if resp.status == 200
    repo = from_json(resp.body)
    println("Stars:    {repo.stargazers_count}")
    println("Language: {repo.language}")
else
    println("Request failed: {resp.status}")

payload = to_json({
    title = "Bug report",
    body = "Something broke",
    labels = ["bug"]
})

token = env!!("API_TOKEN")
resp = http_post("https://api.example.com/issues", payload, {
    Authorization = "Bearer {token}"
})
println("Created issue: {resp.status}")

download("https://example.com/archive.zip", "/tmp/archive.zip")
println("Download complete")
```

---

## JSON

```dgsh
raw = '{"name": "dgsh", "version": "0.2.0", "features": ["jit", "vm", "tw"]}'
data = from_json(raw)

println("Project: {data.name} v{data.version}")
for feature in data.features
    println("  Feature: {feature}")

config = {
    host = "0.0.0.0",
    port = 8080,
    workers = 4,
    tls = {
        enabled = true,
        cert = "/etc/ssl/cert.pem"
    }
}

write("server.json", to_json(config))

settings = from_json(read("server.json"))
settings.workers = 8
write("server.json", to_json(settings))
```

---

## String Operations

```dgsh
text = "  Hello, World!  "

println(trim(text))
println(upper("hello"))
println(lower("HELLO"))

has_shell  = contains("delegate-shell", "shell")
is_config  = starts_with("config.json", "config")
is_tarball = ends_with("backup.tar.gz", ".tar.gz")
cd_at      = index_of("abcdef", "cd")
println("contains: {has_shell}")
println("starts:   {is_config}")
println("ends:     {is_tarball}")
println("index_of: {cd_at}")

# `split` collides with /usr/bin/split on POSIX, so call the builtin directly.
parts = split!!("one,two,three", ",")
println("{parts}")
println(join!!(parts, " | "))    # join also collides with /usr/bin/join

new_url = replace("https://example.com/path?key=old", "old", "new")
println(new_url)

println(substr("Hello, World!", 7, 5))
println(pad_right("Name", 20, "."))
println(pad_left("42", 6, "0"))
println(repeat("=-", 20))
```

---

## Math

```dgsh
println("{10 + 3}")
println("{10 - 3}")
println("{10 * 3}")
println("{10 / 3}")
println("{10 % 3}")

println("{abs_num(-42)}")
println("{round(3.14159, 2)}")
println("{floor(3.7)}")
println("{ceil(3.2)}")
println("{min([10, 20])}")
println("{max([10, 20])}")
println("{sqrt(144.0)}")
println("{pow(2, 10)}")

println("Random: {random_int(1, 100)}")

parsed_i = int("42")
parsed_f = float("3.14")
println("{parsed_i + 8}")
println("{parsed_f * 2.0}")
println(str(100) + " percent")
```

---

## Debugger

Drop into the interactive debugger at any point with `debugger()`.

```dgsh
process_data(items: list): int
    total = 0
    for item in items
        total = total + item.value
        debugger()
    return total

data = [
    {name = "a", value = 10},
    {name = "b", value = 20},
    {name = "c", value = 30}
]

println("Total: {process_data(data)}")
```

When execution hits `debugger()`, the REPL opens with full access to local variables and built-ins. Type `continue` to resume.

---

## Deploy Check

```dgsh
deploy_check()
    println("=== Deploy Check ===")

    status = git("status", "--porcelain")
    if len(trim(status.out)) == 0
        println("OK: Clean working tree")
    else
        println("WARN: Dirty working tree")

    branch = trim(git("rev-parse", "--abbrev-ref", "HEAD").out)
    println("Branch: {branch}")

    log = trim(git("log", "--oneline", "-1").out)
    println("Commit: {log}")

    println("OS: {os()}")
    println("=== Done ===")

deploy_check()
```

---

## Log Analyzer

```dgsh
analyze_log(path: string): object
    fh = open_file(path)
    errors = 0
    warnings = 0
    total = 0

    line? = read_line(fh)
    while !line?
        total++
        if contains(line, "ERROR")
            errors++
        else if contains(line, "WARN")
            warnings++
        line? = read_line(fh)

    close_file(fh)
    return {total = total, errors = errors, warnings = warnings}

result = analyze_log("/var/log/syslog")
println("Total: {result.total}, Errors: {result.errors}, Warnings: {result.warnings}")
```

---

## Parallel Downloads

```dgsh
download_one(url: string, dest: string): string
    println("Downloading: {url}")
    download(url, dest)
    return dest

urls = [
    "https://example.com/file1.zip",
    "https://example.com/file2.zip",
    "https://example.com/file3.zip"
]

threads = []
for i in 0..2
    dest = "/tmp/file{i}.zip"
    push(threads, thread(@download_one(urls[i], dest)))

results = wait_all(threads)
println("All downloads complete: {len(results)} files")
```

---

## System Info

```dgsh
println("=== System Info ===")
println("OS:       {os()}")
println("Arch:     {arch()}")
println("Hostname: {hostname()}")
println("Home:     {home()}")
println("PID:      {pid()}")

size = term_size()
println("Terminal: {size.width}x{size.height}")

println("")
println("=== Environment ===")
path_var = env!!("PATH")
user_var = env!!("USER")
println("PATH: {path_var}")
println("USER: {user_var}")
```

---

## teach / FFI - Calling C Libraries

`teach` declares a C function from a shared library using its C-header signature. Calls require the `unsafe` keyword.

### libm - sin, cos, sqrt

```dgsh
teach "double sin(double x)" from "libm.so.6" on "linux"
teach "double cos(double x)" from "libm.so.6" on "linux"
teach "double sqrt(double x)" from "libm.so.6" on "linux" as c_sqrt

angle = 3.14159 / 4.0
unsafe println("sin(pi/4) = {sin(angle)}")
unsafe println("cos(pi/4) = {cos(angle)}")
unsafe println("sqrt(2)   = {c_sqrt(2.0)}")
```

### SQLite - Handles Round-Trip

C libraries that hand out handles via output parameters (`Type **ptr` in the C signature) work end-to-end in dgsh. Declare an `int` placeholder before the call; the FFI writes the produced handle into that variable, and you pass the same variable as input to subsequent calls.

```dgsh
teach "int sqlite3_open(const char *filename, sqlite3 **ppDb)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_exec(sqlite3 *db, const char *sql, void *callback, void *arg, char **errmsg)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_close(sqlite3 *db)" from "libsqlite3.so.0" on "linux"

db = void                                # will receive the handle via output param
unsafe sqlite3_open(":memory:", db)      # db is now a handle to the open connection
println("opened: {db}")

unsafe sqlite3_exec(db, "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)", void, void, void)
unsafe sqlite3_exec(db, "INSERT INTO users (name) VALUES ('Alice')", void, void, void)
unsafe sqlite3_exec(db, "INSERT INTO users (name) VALUES ('Bob')", void, void, void)

unsafe sqlite3_close(db)
println("closed")
```

Output parameters bind to a **variable name** in the call - initialize it with `void` beforehand. Pass `void` directly at the call site to discard the output (e.g. when you don't need an error message).

---

## Live Output with `run()`

By default, dgsh captures every child process's stdout and stderr into the returned `result.out` / `result.err` strings, which means progress output only appears after the process exits. For long-running tools (`ffmpeg`, `wget`, build scripts) or interactive ones (`htop`, `vim`), wrap the call in `run(@…)` to inherit the terminal's stdin/stdout/stderr — output streams live, and the user can still type into the child process.

```dgsh
# Without run: ffmpeg's progress bar is captured silently, only visible when done.
result = ffmpeg("-i", "input.mp4", "-c:v", "libx264", "output.mp4")
println!!("done, rc={result.status}")

# With run: progress streams live to the terminal as ffmpeg runs.
run(@() ffmpeg("-i", "input.mp4", "-c:v", "libx264", "output.mp4"))
```

Multiple statements inside the run block require a named function — inline `@(…)` bodies are limited to a single expression:

```dgsh
encode_and_check()
    ffmpeg("-i", "in.mp4", "-c:v", "libx264", "out.mp4")
    println!!("ffmpeg finished")
    ls("out.mp4")    # confirms the file exists, output is live

run(@encode_and_check)
```

Interactive programs work too — Ctrl+C is forwarded to the child without killing dgsh:

```dgsh
run(@() htop())
run(@() vim("notes.txt"))
```

A bare `htop` (no parens) would be a variable reference, not an executable invocation — always include `()` even for argument-less commands.

Inside `run`, `result.out` and `result.err` are always empty because the data flows directly to the terminal. Only `result.status` carries the child's exit code.

---

## HTTP Server

`http_serve(port, @handler)` takes exactly two arguments - a port and a handler function. The handler returns an object with `status`, `body`, and an optional `headers` object whose `content_type` field sets the Content-Type response header.

```dgsh
handle(req)
    if req.path == "/"
        html = """
<html>
<body>
<h1>Welcome to dgsh</h1>
<p>Visit <a href="/api/status">/api/status</a> for JSON.</p>
</body>
</html>
"""
        return {status = 200, body = html, headers = {content_type = "text/html"}}

    if req.path == "/api/status"
        data = {ok = true, uptime = 12345, version = "0.2.0"}
        return {status = 200, body = to_json(data), headers = {content_type = "application/json"}}

    if req.method == "POST" && req.path == "/api/echo"
        return {status = 200, body = req.body, headers = {content_type = "application/json"}}

    return {status = 404, body = "Not found", headers = {content_type = "text/plain"}}

http_serve(8080, @handle)
```

---

## The void Literal

`void` is dgsh's null/empty-value literal. You can pass it as an argument, store it in a variable, or check optional parameters against it.

```dgsh
maybe(<x>)
    if x?
        println("got: {x}")
    else
        println("no value")

maybe()
maybe("hello")
maybe(void)     # explicit
```

There is no `: void` return-type annotation - to declare that a function returns nothing, simply omit the return type:

```dgsh
log_message(msg: string)
    println("[LOG] {msg}")

log_message("Initializing...")
```

---

## Cloning Values

Without `clone`, objects and lists are shared by reference.

```dgsh
original = {name = "Alice", scores = [90, 85, 95]}

shared = original
shared.name = "Bob"
println(original.name)     # "Bob" - shared reference

original2 = {name = "Alice", scores = [90, 85, 95]}
copied = clone(original2)
copied.name = "Carol"
println(original2.name)    # "Alice" - unchanged
println(copied.name)       # "Carol"
```

---

## Regex

dgsh ships these regex builtins: `re_test`, `re_match`, `re_match_all`, `re_replace`, `re_split`.

```dgsh
# Use single-quoted strings for regex patterns. dgsh's double-quoted
# strings interpolate `{...}`, which collides with regex quantifiers.

# re_test - does the pattern match anywhere?
email = "user@example.com"
if re_test(email, '^[\w.+-]+@[\w-]+\.[a-zA-Z]{2,}$')
    println("Valid email")

# re_match - first match plus capture groups, as a list
text = "Order #12345 placed on 2026-03-25"
m = re_match(text, '#(\d+)')
println("Whole match: {m[0]}")
println("Capture 1:   {m[1]}")

# re_match_all - every match
log_text = "Error at 10:05, Warning at 10:12, Error at 10:30"
times = re_match_all(log_text, '\d{2}:\d{2}')
println("Timestamps: {times}")

# re_replace
clean = re_replace("too    many     spaces", '\s+', " ")
println(clean)

# re_split
fields = re_split("a, b ,c , d", '\s*,\s*')
for f in fields
    println("Field: {f}")
```
