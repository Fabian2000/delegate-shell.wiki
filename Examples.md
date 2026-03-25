# Examples

Practical scripts showing dgsh in action across a range of use cases.

---

## Variables

```dgsh
name = "Alice"
age = 30
pi = 3.14159
active = true

# Variables keep their type after first assignment
counter = 0
counter = counter + 1

# String interpolation
println("Name: {name}, Age: {age}")
println("Pi to 2 decimals: {round!!(pi, 2)}")
```

---

## Type Annotations

```dgsh
# Annotate variables
count: Int = 42
label: String = "status"
ratio: Float = 0.75
flag: Bool = true

# Annotate function parameters and return types
add(a: Int, b: Int) -> Int
    return a + b

greet(name: String) -> String
    return "Hello, {name}"

# Lists with type annotations
scores: List[Int] = [95, 87, 73, 100]
names: List[String] = ["Alice", "Bob", "Carol"]
```

---

## The dyn Keyword

```dgsh
# dyn opts out of type checking for a parameter or variable
process(data: dyn)
    println("Received: {data}")

process("a string")
process(42)
process([1, 2, 3])

# dyn and a type annotation on the same binding is a parse error:
# bad: dyn x: Int = 5    <- this will not compile
```

---

## Functions

```dgsh
# Named parameters, indentation-based blocks
deploy(env, version)
    println("Deploying v{version} to {env}")
    result = kubectl("apply", "-f", "deploy-{env}.yaml")
    if result.status != 0
        throw "Deploy failed: {result.err}"
    println("Deploy complete")

deploy!("production", "2.4.1")

# Functions with return values
factorial(n: Int) -> Int
    if n <= 1
        return 1
    return n * factorial(n - 1)

println("10! = {factorial(10)}")
```

---

## Control Flow

```dgsh
# if / else if / else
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

# for loop with range
for i in 0..9
    println("Index: {i}")

# for loop over a list
languages = ["Rust", "dgsh", "Python"]
for lang in languages
    println("Language: {lang}")
```

---

## Lists

```dgsh
# Create and manipulate lists
tasks = ["write tests", "fix bug", "deploy"]
push(tasks, "update docs")

println("Tasks ({len(tasks)}):")
for task in tasks
    println("  - {task}")

# Filter and map with lambdas
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = filter(numbers, |n| n % 2 == 0)
doubled = map(evens, |n| n * 2)
println("Doubled evens: {doubled}")

# Sorting
names = ["Charlie", "Alice", "Bob"]
sorted_names = sort(names)
println("Sorted: {sorted_names}")
```

---

## Objects

```dgsh
# Object literals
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

```dgsh
# Inline lambdas for callbacks
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

sorted = sort_by(numbers, |a, b| a - b)
println("Sorted: {sorted}")

total = reduce(numbers, 0, |acc, n| acc + n)
println("Sum: {total}")

# Lambdas with filter
words = ["apple", "banana", "avocado", "blueberry", "apricot"]
a_words = filter(words, |w| starts_with(w, "a"))
println("Words starting with 'a': {a_words}")

# Passing lambdas to functions
apply_twice(f, x)
    return f(f(x))

result = apply_twice(|n| n * 2, 3)
println("3 doubled twice: {result}")
```

---

## Error Handling

```dgsh
# The ? operator captures success/failure
# The ! suffix calls a function that may throw

safe_divide(a, b)
    if b == 0
        throw "division by zero"
    return a / b

result? = safe_divide!(10, 0)
if result?
    println("Error: {result?.error}")
else
    println("Result: {result}")

# try/catch blocks
try
    data = from_json(read("config.json"))
    println("Loaded config: {data.name}")
catch e
    println("Failed to load config: {e}")

# Propagating errors
load_settings(path)
    content = read(path)
    if len(content) == 0
        throw "Empty config at {path}"
    return from_json(content)

settings? = load_settings!("app.json")
if settings?
    println("Using defaults")
```

---

## Match

```dgsh
# Match with literal patterns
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

# Match on strings
command = "deploy"

match command
    "build"
        println("Compiling project...")
    "test"
        println("Running test suite...")
    "deploy"
        println("Deploying to production...")
    "rollback"
        println("Rolling back last deploy...")
    default
        println("Unknown command: {command}")
```

---

## Enum

```dgsh
enum LogLevel
    DEBUG
    INFO
    WARN
    ERROR

log(level: LogLevel, message: String)
    prefix = match level
        LogLevel.DEBUG
            "[DEBUG]"
        LogLevel.INFO
            "[INFO]"
        LogLevel.WARN
            "[WARN]"
        LogLevel.ERROR
            "[ERROR]"
        default
            "[UNKNOWN]"
    println("{prefix} {message}")

log(LogLevel.INFO, "Server started on port 8080")
log(LogLevel.ERROR, "Connection refused")
```

---

## Threads and the Send Operator

```dgsh
# Spawn a thread
worker(id)
    println("Worker {id} starting")
    sleep(1000)
    return "Worker {id} done"

t1 = thread(@worker(1))
t2 = thread(@worker(2))
t3 = thread(@worker(3))

results = wait_all([t1, t2, t3])
for r in results
    println(r)

# The send operator (->) pipes data between steps
# $ refers to the value received from the left side
content = read("/var/log/syslog")
    -> split($, "\n")
    -> filter($, |line| contains(line, "ERROR"))
    -> len($)

println("Error lines: {content}")

# Atomic values for thread-safe shared state
atomic val = 0

increment()
    val = val + 1

threads = []
for i in 0..9
    push(threads, thread(@increment()))

wait_all(threads)
println("Final value: {val}")
```

---

## File Operations

```dgsh
# Read and write files
write("output.txt", "Line 1\nLine 2\nLine 3\n")
content = read("output.txt")
println("File contents:\n{content}")

# Append to a file
append("output.txt", "Line 4\n")

# Check file existence
if is_file("output.txt")
    println("File exists")

# Directory operations
mkdir("build/artifacts")
entries = ls!!(".")
for entry in entries
    println("{entry.name} ({entry.type}, {entry.size} bytes)")

# Copy and move
cp("output.txt", "output.bak")
mv("output.bak", "backups/output.bak")

# Line-by-line reading for large files
fh = open_file!!("/var/log/syslog")
count = 0
line? = read_line!!(fh)
while !line?
    count++
    line? = read_line!!(fh)
close_file!!(fh)
println("Total lines: {count}")
```

---

## HTTP Requests

```dgsh
# GET request
resp = http_get("https://api.github.com/repos/Fabian2000/delegate-shell")
if resp.status == 200
    repo = from_json(resp.body)
    println("Stars: {repo.stargazers_count}")
    println("Language: {repo.language}")
else
    println("Request failed: {resp.status}")

# POST request with JSON body
payload = to_json({
    title = "Bug report",
    body = "Something broke",
    labels = ["bug"]
})

resp = http_post("https://api.example.com/issues", payload, {
    "Content-Type" = "application/json",
    "Authorization" = "Bearer {env("API_TOKEN")}"
})

println("Created issue: {resp.status}")

# Download a file
download("https://example.com/archive.zip", "/tmp/archive.zip")
println("Download complete")
```

---

## JSON Parsing

```dgsh
# Parse JSON from a string
raw = '{"name": "dgsh", "version": "0.1.0", "features": ["jit", "vm", "treewalk"]}'
data = from_json(raw)

println("Project: {data.name} v{data.version}")
for feature in data.features
    println("  Feature: {feature}")

# Build and serialize JSON
config = {
    host = "0.0.0.0",
    port = 8080,
    workers = 4,
    tls = {
        enabled = true,
        cert = "/etc/ssl/cert.pem"
    }
}

json_str = to_json(config)
write("server.json", json_str)
println("Config written")

# Round-trip: read, modify, write
settings = from_json(read("server.json"))
settings.workers = 8
write("server.json", to_json(settings))
```

---

## String Operations

```dgsh
text = "  Hello, World!  "

# Trimming and case
println(trim(text))
println(upper("hello"))
println(lower("HELLO"))

# Searching
println(contains("delegate-shell", "shell"))
println(starts_with("config.json", "config"))
println(ends_with("backup.tar.gz", ".tar.gz"))
println(index_of("abcdef", "cd"))

# Splitting and joining
parts = split("one,two,three", ",")
println(parts)
joined = join(parts, " | ")
println(joined)

# Replacement
url = "https://example.com/path?key=old_value"
new_url = replace(url, "old_value", "new_value")
println(new_url)

# Substring and padding
println(substring("Hello, World!", 7, 12))
println(pad_right("Name", 20, "."))
println(pad_left("42", 6, "0"))

# Repeat
println(repeat("=-", 20))
```

---

## Math Operations

```dgsh
# Basic arithmetic
println(10 + 3)
println(10 - 3)
println(10 * 3)
println(10 / 3)
println(10 % 3)

# Built-in math functions
println(abs(-42))
println(round(3.14159, 2))
println(floor(3.7))
println(ceil(3.2))
println(min(10, 20))
println(max(10, 20))
println(sqrt(144))
println(pow(2, 10))

# Random numbers
r = rand(1, 100)
println("Random: {r}")

# Type conversion
println(int("42") + 8)
println(float("3.14") * 2)
println(str(100) + " percent")
```

---

## Debugger

```dgsh
# Drop into the interactive debugger at any point
process_data(items)
    total = 0
    for item in items
        total = total + item.value
        # Pause here to inspect state
        debugger()
    return total

data = [
    { name = "a", value = 10 },
    { name = "b", value = 20 },
    { name = "c", value = 30 }
]

result = process_data!(data)
println("Total: {result}")
```

When execution hits `debugger()`, the REPL opens with full access to local variables, the call stack, and all built-in functions. Type `continue` to resume execution.

---

## Deploy Check

Check if a git repository is ready for deployment:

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

deploy_check!()
```

---

## Log Analyzer

Process a large log file line by line:

```dgsh
analyze_log(path)
    fh = open_file(path)
    errors = 0
    warnings = 0
    total = 0

    line? = read_line!!(fh)
    while !line?
        total++
        if contains!!(line, "ERROR")
            errors++
        else if contains!!(line, "WARN")
            warnings++
        line? = read_line!!(fh)

    close_file!!(fh)
    return {total = total, errors = errors, warnings = warnings}

result = analyze_log!("/var/log/syslog")
println("Total: {result.total}, Errors: {result.errors}, Warnings: {result.warnings}")
```

---

## Parallel Downloads

Download multiple files simultaneously using threads:

```dgsh
download_one(url, dest)
    println("Downloading: {url}")
    download(url, dest)
    return dest

urls = [
    "https://example.com/file1.zip",
    "https://example.com/file2.zip",
    "https://example.com/file3.zip",
]

threads = []
for i in 0..2
    dest = "/tmp/file{i}.zip"
    t = thread(@download_one(urls[i], dest))
    push(threads, t)

results = wait_all(threads)
println("All downloads complete: {len(results)} files")
```

---

## System Info Script

Display system information:

```dgsh
println("=== System Info ===")
println("OS:       {os()}")
println("Arch:     {arch()}")
println("Hostname: {hostname()}")
println("IP:       {ip()}")
println("Home:     {home()}")
println("PID:      {pid()}")

size = term_size()
println("Terminal: {size.width}x{size.height}")

println("")
println("=== Environment ===")
println("PATH: {env("PATH")}")
println("USER: {env("USER")}")

println("")
println("=== Disk Usage ===")
for entry in ls!!("/")
    if entry.type == "dir"
        println("  {pad_right(entry.name, 20, " ")}{entry.size} bytes")
```

---

## teach/FFI -- Calling C Libraries

Use `teach` to declare C functions from shared libraries. The syntax copies C header signatures directly. All calls require the `unsafe` keyword.

### Calling libm (sin, cos, sqrt)

```dgsh
teach "double sin(double x)" from "libm.so.6" on "linux"
teach "double cos(double x)" from "libm.so.6" on "linux"
teach "double sqrt(double x)" from "libm.so.6" on "linux" as c_sqrt

angle = 3.14159 / 4.0
unsafe println("sin(pi/4) = {sin(angle)}")
unsafe println("cos(pi/4) = {cos(angle)}")
unsafe println("sqrt(2)   = {c_sqrt(2.0)}")
```

### Calling SQLite

```dgsh
teach "int sqlite3_open(const char *filename, sqlite3 **ppDb)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_exec(sqlite3 *db, const char *sql, void *callback, void *arg, char **errmsg)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_close(sqlite3 *db)" from "libsqlite3.so.0" on "linux"

db = 0
unsafe sqlite3_open(":memory:", db)
unsafe sqlite3_exec(db, "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)", void, void, void)
unsafe sqlite3_exec(db, "INSERT INTO users (name) VALUES ('Alice')", void, void, void)
unsafe sqlite3_close(db)
println("SQLite operations complete")
```

---

## HTTP Server (http_serve)

Start a web server with HTML and JSON endpoints:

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
        return {status = 200, body = to_json!!(data), headers = {content_type = "application/json"}}

    if req.method == "POST"
        if req.path == "/api/echo"
            return {status = 200, body = req.body, headers = {content_type = "application/json"}}

    return {status = 404, body = "Not found"}

http_serve!!(8080, @handle)
```

---

## The void Keyword

Use `void` to explicitly indicate a function returns no value:

```dgsh
log_message(msg: String) -> void
    println("[LOG] {msg}")

setup() -> void
    log_message("Initializing...")
    log_message("Loading config...")
    log_message("Ready")

setup!()
```

`void` makes intent clear at the call site and in documentation. Attempting to use the return value of a void function is an error.

---

## Cloning Values

Use `clone` to create a deep copy of a value. Without `clone`, objects and lists are shared by reference:

```dgsh
original = { name = "Alice", scores = [90, 85, 95] }

# Without clone -- both point to the same data
shared = original
shared.name = "Bob"
println(original.name)        # "Bob" -- original was modified

# With clone -- independent copy
original2 = { name = "Alice", scores = [90, 85, 95] }
copied = clone(original2)
copied.name = "Carol"
println(original2.name)       # "Alice" -- original is unchanged
println(copied.name)          # "Carol"
```

---

## Regex (re_* Functions)

dgsh provides built-in regex functions for pattern matching, searching, and replacement:

```dgsh
# re_match -- test if a string matches a pattern
email = "user@example.com"
if re_match(email, "^[\\w.+-]+@[\\w-]+\\.[a-zA-Z]{2,}$")
    println("Valid email")

# re_find -- find the first match
text = "Order #12345 placed on 2026-03-25"
order_num = re_find(text, "#(\\d+)")
println("Order number: {order_num}")

# re_find_all -- find all matches
log = "Error at 10:05, Warning at 10:12, Error at 10:30"
times = re_find_all(log, "\\d{2}:\\d{2}")
println("Timestamps found: {times}")

# re_replace -- replace matches
messy = "too    many     spaces"
clean = re_replace(messy, "\\s+", " ")
println(clean)

# re_split -- split by pattern
csv_line = "Alice,30,,\"New York\""
fields = re_split(csv_line, ",(?=(?:[^\"]*\"[^\"]*\")*[^\"]*$)")
for field in fields
    println("Field: {field}")
```
