# Migration Guide (Experimental)

This guide covers common patterns for converting Bash scripts to dgsh. If you have existing shell scripts, use this as a reference for rewriting them idiomatically. The automated migration tool (`dgsh -migrate`) is experimental and requires manual review of its output.

## Quick Reference

| Bash | dgsh |
|---|---|
| `x="hello"` | `x = "hello"` |
| `echo "$x"` | `println("{x}")` |
| `echo -n "$x"` | `print("{x}")` |
| `read VAR` | `VAR = input()` |
| `$(command)` | `command()` or `result = command()` |
| `if [ ... ]; then ... fi` | `if ...` (indentation) |
| `elif` | `else if` |
| `for x in ...; do ... done` | `for x in ...` (indentation) |
| `while ...; do ... done` | `while ...` (indentation) |
| `function f() { ... }` | `f()` followed by indented body |
| `$?` (exit code) | `result? = cmd!()` then `if result?` |
| `cmd1 \| cmd2` | `cmd1() -> cmd2($)` |
| `${var^^}` | `upper(var)` |
| `${var,,}` | `lower(var)` |
| `${var#pattern}` | `replace(var, pattern, "")` |
| `$((x + y))` | `x + y` |
| `[ -f file ]` | `is_file(file)` |
| `[ -d dir ]` | `is_dir(dir)` |
| `[ -z "$str" ]` | `len(str) == 0` |
| `[ -n "$str" ]` | `len(str) > 0` |
| `-eq`, `-ne`, `-gt`, `-lt` | `==`, `!=`, `>`, `<` |
| `exit 1` | `exit(1)` |
| `local VAR` | (not needed, dgsh has function scope) |
| `case ... esac` | `match ...` with `default` |
| `>&2 echo "err"` | `errprintln("err")` |
| `export VAR=val` | `env_set("VAR", val)` |
| `cat file` | `read(file)` |
| `rm file` | `rm(file)` |
| `mkdir -p dir` | `mkdir(dir)` |
| `command -v prog` | `which("prog")` |

---

## Variable Assignment

```bash
# Bash
NAME="Alice"
AGE=30
echo "Hello, $NAME. You are $AGE."
```

```dgsh
# dgsh
NAME = "Alice"
AGE = 30
println("Hello, {NAME}. You are {AGE}.")
```

Key differences:

- Spaces around `=` are required in dgsh.
- No `$` prefix to reference variables.
- String interpolation uses `{var}` inside double quotes.

---

## Command Execution

```bash
# Bash
BRANCH=$(git rev-parse --abbrev-ref HEAD)
echo "On branch: $BRANCH"

OUTPUT=$(ls -la /tmp)
echo "$OUTPUT"
```

```dgsh
# dgsh
result = git("rev-parse", "--abbrev-ref", "HEAD")
println("On branch: {trim(result.out)}")

result = ls_cmd("-la", "/tmp")
println(result.out)
```

External commands are called as functions. Arguments are passed as separate string parameters. The return value is an object with `.out`, `.err`, and `.status` fields.

---

## Conditionals

```bash
# Bash
if [ "$x" -gt 5 ]; then
    echo "big"
elif [ "$x" -gt 0 ]; then
    echo "small"
else
    echo "zero or negative"
fi
```

```dgsh
# dgsh
if x > 5
    println("big")
else if x > 0
    println("small")
else
    println("zero or negative")
```

No brackets, no `then`, no `fi`. Blocks are defined by indentation.

---

## Loops

```bash
# Bash: numeric loop
for i in 1 2 3 4 5; do
    echo "$i"
done

# Bash: iterate over command output
for f in $(ls *.txt); do
    echo "File: $f"
done

# Bash: while loop
count=0
while [ $count -lt 10 ]; do
    echo "$count"
    count=$((count + 1))
done
```

```dgsh
# dgsh: numeric loop (range is inclusive)
for i in 1..5
    println(str(i))

# dgsh: iterate over directory entries
for entry in ls!!(".")
    if ends_with(entry.name, ".txt")
        println("File: {entry.name}")

# dgsh: while loop
count = 0
while count < 10
    println(str(count))
    count = count + 1
```

---

## Functions

```bash
# Bash
greet() {
    local name=$1
    local greeting=${2:-"Hello"}
    echo "$greeting, $name!"
}

greet "World"
greet "World" "Hi"
```

```dgsh
# dgsh
greet(name, greeting)
    if greeting == null
        greeting = "Hello"
    println("{greeting}, {name}!")

greet("World")
greet("World", "Hi")
```

dgsh uses named parameters instead of positional `$1`, `$2`. No `local` keyword needed; all variables inside functions are function-scoped.

---

## Error Handling

```bash
# Bash
output=$(curl -s https://api.example.com/data 2>/dev/null)
if [ $? -ne 0 ]; then
    echo "Request failed" >&2
    exit 1
fi
echo "$output"
```

```dgsh
# dgsh
result? = http_get!("https://api.example.com/data")
if result?
    println(result.body)
else
    errprintln("Request failed: {result?.error}")
    exit(1)
```

The `?` suffix on a variable captures whether the call succeeded or failed. The `!` suffix on a function call indicates it may throw. If the call throws, `result?` evaluates to `false` and `result?.error` contains the error message.

---

## Pipes and the Send Operator

```bash
# Bash
cat /var/log/syslog | grep "ERROR" | wc -l
```

```dgsh
# dgsh
read("/var/log/syslog")
    -> split($, "\n")
    -> filter($, |line| contains(line, "ERROR"))
    -> len($)
    -> println("Error count: {$}")
```

The send operator `->` passes the result of the left side as `$` to the right side. This replaces Unix pipes with a typed data pipeline.

---

## String Operations

```bash
# Bash
str="Hello, World"
echo "${str^^}"           # uppercase
echo "${str,,}"           # lowercase
echo "${str:0:5}"         # substring
echo "${#str}"            # length
echo "${str/World/dgsh}"  # replace
```

```dgsh
# dgsh
str = "Hello, World"
println(upper(str))
println(lower(str))
println(substring(str, 0, 5))
println(len(str))
println(replace(str, "World", "dgsh"))
```

---

## Arithmetic

```bash
# Bash
x=10
y=3
echo $((x + y))
echo $((x * y))
echo $((x / y))
echo $((x % y))
```

```dgsh
# dgsh
x = 10
y = 3
println(x + y)
println(x * y)
println(x / y)
println(x % y)
```

Arithmetic works directly on numeric values. No special syntax required.

---

## Case/Match

```bash
# Bash
case "$action" in
    start)
        echo "Starting..."
        ;;
    stop)
        echo "Stopping..."
        ;;
    restart)
        echo "Restarting..."
        ;;
    *)
        echo "Unknown action: $action"
        ;;
esac
```

```dgsh
# dgsh
match action
    "start"
        println("Starting...")
    "stop"
        println("Stopping...")
    "restart"
        println("Restarting...")
    default
        println("Unknown action: {action}")
```

---

## curl to http_get/http_post

```bash
# Bash: GET request
response=$(curl -s https://api.example.com/users)
echo "$response"

# Bash: POST request with JSON
curl -s -X POST https://api.example.com/users \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $TOKEN" \
    -d '{"name": "Alice", "email": "alice@example.com"}'
```

```dgsh
# dgsh: GET request
resp = http_get("https://api.example.com/users")
if resp.status == 200
    users = from_json(resp.body)
    for user in users
        println("{user.name}: {user.email}")
else
    errprintln("GET failed: {resp.status}")

# dgsh: POST request with JSON
payload = to_json({
    name = "Alice",
    email = "alice@example.com"
})

resp = http_post("https://api.example.com/users", payload, {
    "Content-Type" = "application/json",
    "Authorization" = "Bearer {env("TOKEN")}"
})

if resp.status == 201
    println("User created")
else
    errprintln("POST failed: {resp.status}")
```

---

## Using the Migration Tool

dgsh includes an experimental migration tool that automates roughly 80% of common Bash-to-dgsh conversions. The output requires manual review.

```bash
dgsh -migrate script.sh
```

This reads `script.sh` and writes the converted code to `script.dgsh`. Lines that could not be converted are marked with `# TODO` comments.

### What Requires Manual Adjustment

These patterns are flagged with `# TODO` in the output:

- **Positional parameters** (`$1`, `$2`, `shift`) -- use named function parameters
- **Here-documents** (`<<EOF`) -- use multiline strings (`"""`)
- **Process substitution** (`<(cmd)`) -- use variables instead
- **Complex pipes** (`cmd1 | cmd2 | cmd3`) -- rewrite with the send operator (`->`)
- **Traps** (`trap`) -- not yet supported; handle cleanup in your script logic
- **Array syntax** (`${arr[@]}`) -- use list syntax
- **Associative arrays** (`declare -A`) -- use objects
