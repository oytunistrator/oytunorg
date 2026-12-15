---
title: "O Language Type, Runtime, and OnixOS Updates"
layout: post
categories: [Development, OLanguage, OpenSource]
tags: [olanguage, onixos, engineering, open-source, benchmarking]
comments: true
toc: true
---

Recent O Language work has filled in several connected parts of the language: typed values, structs, generics, control flow, compile-time evaluation, runtime coordination, and project packaging. At the same time, the Interpreter, bytecode VM, and Native Compiler gained more shared behavior. The examples below focus on the language first, then show how O Language is being packaged and used in OnixOS.

## O Language updates

The recent O Language updates connect typed data and function boundaries with structs, generics, variants, matching, contracts, and exception recovery. Runtime work spans managed byte views, concurrency primitives, asynchronous values, compile-time evaluation, reactive watches, and package loading. The Interpreter, VM, and Native Compiler now share more of these language behaviors, while recent source changes add native HTTP routing and SQLite support.

The measurements below cover the requested `olang` binary and fresh comparisons against the languages from the earlier benchmark. Detailed feature examples follow them, with OnixOS packaging and system updates last.

## Updated O Language benchmarks

I reran the Fibonacci workload with the updated O Language executable. The program recursively calculates `fib(28)` and prints `317811`. The December 11 benchmark's `178.781 ms` O Language median is retained below as the historical baseline; every current value in this section comes from fresh timing runs.

The fresh-process `olang run` median is now **27.629 ms**, down from **178.781 ms** in the earlier benchmark. That is a 151.152 ms reduction, or 84.5% lower, on this workload. The earlier run is a reference point, not a controlled attribution to any single code change.

![Logarithmic comparison of O Language engine timings from the earlier benchmark and the current O Language executable.](/assets/img/olang-engine-benchmark-update.svg)

The built-in benchmark was run with `--engine all --count 10 --warmup 1`. The previous column is the last repeat recorded in the December 11 article. The current column is the latest run with the specified binary. The compiler row measures bytecode compilation; VM and Native preparation is reported separately and excluded from engine runtime.

| Engine | Earlier benchmark | Current binary | Change |
| --- | ---: | ---: | ---: |
| Interpreter | 150.111 ms | 15.041 ms | 90.0% lower |
| Compiler | 14.665 µs | 50.936 µs | 3.47x higher |
| VM | 105.525 ms | 14.918 ms | 85.9% lower |
| Native | 2.545 ms | 2.149 ms | 15.6% lower |

In the latest run, the VM preparation measured 47.369 µs and Native preparation measured 73.386 ms. The Native average includes execution only; its preparation includes native compilation. These engine measurements run repeatedly inside the benchmark process, so they are different from command-level timings.

![Logarithmic comparison of current fresh-process O Language run, compile, and compiled executable timings.](/assets/img/olang-run-compile-benchmark.svg)

The command-level timings below each include a warm-up followed by ten measured fresh processes. Compilation includes the compiler process and native toolchain work. The executable timing starts after compilation and measures only the produced program.

| Command or stage | Earlier result | Current median | Current range |
| --- | ---: | ---: | ---: |
| `olang run --file fib.ola` | 178.781 ms | 27.565 ms | 23.286 to 32.301 ms |
| `olang compile --file fib.ola` | 76.935 ms | 92.596 ms | 78.134 to 100.766 ms |
| Compiled executable | 2.448 ms | 1.638 ms | 1.198 to 2.127 ms |

The current `run` median is 84.6% lower than the earlier fresh-process median, and the compiled executable median is 33.1% lower than its earlier result. The current compile command is 20.4% higher than the earlier repeat. That command measures producing the executable, not running it, and includes native compiler and linker work. All current paths printed `317811`.

### Comparison with other installed languages

I repeated the same `fib(28)` workload for the thirteen languages in the earlier comparison. Each timed sample started a fresh process, printed and checked `317811`, and excluded compilation. I used one warm-up and seven measured samples per language. Optimization settings remain as documented in the earlier article. The table keeps the December 11 median as the reference, replaces the newer column with measurements from this run, and sorts rows by current median from fastest to slowest. This table compares `olang run` with each language runtime.

![Fresh-process Fibonacci(28) medians and ranges for O Language and thirteen other installed language runtimes, measured with the updated O Language binary.](/assets/img/olang-language-comparison-update.svg)

| Language | Earlier median | Current median | Current range |
| --- | ---: | ---: | ---: |
| Rust | 3.813 ms | 5.413 ms | 3.127 to 7.885 ms |
| C | 3.309 ms | 7.164 ms | 5.720 to 9.628 ms |
| Go | 7.247 ms | 7.289 ms | 4.783 to 10.746 ms |
| C++ | 8.334 ms | 7.622 ms | 6.474 to 8.992 ms |
| O Language, `run` | 178.781 ms | 27.629 ms | 23.061 to 33.344 ms |
| C# on Mono | 26.040 ms | 28.689 ms | 24.898 to 32.394 ms |
| Lua | 22.789 ms | 29.937 ms | 18.340 to 34.367 ms |
| Java | 38.706 ms | 40.555 ms | 33.652 to 48.126 ms |
| Python | 42.707 ms | 42.436 ms | 38.077 to 50.732 ms |
| PHP | 41.608 ms | 46.138 ms | 41.448 to 53.368 ms |
| Node.js | 52.689 ms | 57.274 ms | 49.308 to 59.307 ms |
| Ruby | 62.197 ms | 60.119 ms | 59.194 to 66.254 ms |
| Perl | 97.467 ms | 93.477 ms | 91.832 to 100.812 ms |
| R | 336.999 ms | 321.944 ms | 311.546 to 334.433 ms |

O Language's new median is lower than the medians for Lua, C# on Mono, Java, PHP, Python, Node.js, Ruby, Perl, and R. The C# and Lua ranges overlap O Language's range, so those median orderings are not cleanly separated by these samples. The O Language range does not overlap the measured ranges for Java, PHP, Python, Node.js, Ruby, Perl, or R. C, Rust, Go, and C++ have lower medians than O Language in this run.

This is still one recursive-call workload, not a general language ranking. Results changed for several other runtimes between sessions too, and the old and new sessions differ in executable revision and timing conditions. The change from 178.781 ms to 27.629 ms is observable in the recorded samples, but it does not isolate the effect of a particular feature. The compiler benchmark also rose from 14.665 µs to 50.936 µs, which is why I report each engine independently instead of summarizing all rows as a universal speedup.

### Native executable comparison

The `run` row above executes O Language source through its runtime. I also compared compiled executables separately so the comparison uses the same execution boundary. I built O Language with optimization level 2, C and C++ with `-O2` and inlining and sibling-call optimization disabled, Rust with optimization level 2, and Go with its default optimizer. Each executable printed `317811`; timings include fresh process startup and use one warm-up plus seven measured runs.

![Fresh-process Fibonacci(28) medians and ranges for optimized native executables.](/assets/img/olang-compiled-language-comparison.svg)

| Native executable | Median | Range |
| --- | ---: | ---: |
| O Language | 1.738 ms | 1.443 to 2.752 ms |
| Rust | 3.550 ms | 3.501 to 4.677 ms |
| C | 4.812 ms | 3.464 to 7.679 ms |
| C++ | 5.268 ms | 3.392 to 7.341 ms |
| Go | 6.707 ms | 6.456 to 8.278 ms |

The O Language native executable has the lowest median in this compiled subset, about 2.04 times lower than Rust's median. Its measured range is also below the minimum observed for each of the other four executables. These results apply to this recursive Fibonacci input and compiler configuration, not to all programs or workloads.

### Loopback API measurements

I repeated the earlier OLF loopback checks with the current binary and the same two JSON responses: `GET /api/health` and `GET /hello/Oytun`. The client warmed each route with 20 requests, then sent three rounds of 500 sequential requests over a persistent HTTP/1.1 connection. Every response was checked for status 200 and the expected body. The server ran on loopback; startup time is excluded.

![Comparison of previous and current OLF loopback API p50 and p95 latency measurements.](/assets/img/olf-api-benchmark.svg)

| Route | Earlier p50 / p95 | Current p50 / p95 | Earlier rate | Current rate |
| --- | ---: | ---: | ---: | ---: |
| `GET /api/health` | 0.110 / 0.472 ms | 0.063 / 0.248 ms | 5,883 req/s | 10,680 req/s |
| `GET /hello/Oytun` | 0.059 / 0.193 ms | 0.068 / 0.210 ms | 12,409 req/s | 11,235 req/s |

These are sequential single-client loopback results, not concurrent capacity or production network measurements. The current health route has lower p50 and p95 latency in this run; the hello route is slightly slower than its earlier sample. As with Fibonacci, the sessions are snapshots taken under different process and host conditions, so they do not isolate the cause of the difference. The O Language repository also contains behavioral tests for native HTTP, HTTPS, multipart uploads, and SQLite; those tests check behavior rather than API performance.

## O Language - New Features and Improvements

O Language brings modern programming models, a stronger type system, systems programming, and Smart Programming mechanisms into one language architecture. The sections below explain each feature separately and show where engine and platform support differs.

### Advanced Type System

#### Typed Structs & Fields

Named structs declare the type of each field. Assignments, function arguments, and returns validate those fields, so a misshaped value fails where it crosses a typed boundary. Struct values use copy semantics in the Interpreter, VM, and native backend.

#### Nested Struct Fields

A struct field can itself be another named struct. The field type is checked recursively, and copying an outer value copies its nested values as well.

```olang
type Point = struct { int x, int y, }
type Box = struct { Point point, }

Box first = Box { point = Point { x = 10, y = 20, }, }
Box second = first
second->point->x = 40
output(itostr(first->point->x))
output(itostr(second->point->x))
```

Expected output:

```text
10
40
```

#### Nominal Type Checking

Struct and enum identity comes from the declared type name, not just the members it contains. Two structs with identical fields remain incompatible, preventing accidental interchange of values that represent different concepts.

#### Struct Copy Semantics

Assignment, typed parameter passing, and typed returns copy struct values. Changing a copied value does not mutate the original, including when the struct contains nested struct fields. Packed layouts and bitfields use their own explicit representation rules.

#### Custom Types

`type` declares reusable language types, including aliases, structs, variants, flags, interfaces, and layout-oriented forms. Aliases preserve the underlying type rules, while nominal declarations retain their own identity.

```olang
type Color { Red = 1, Green = 2, Blue = 3, }
Color accent = Color->Green
output(itostr(accent))
```

Expected output: `2`.

#### Variant Types

A variant is a closed set of named cases. Cases can have typed payloads or no payload, and construction checks payload types. `match` can bind payload values and can be checked for full case coverage.

```olang
type Response {
    Success(string data),
    Error(int code, string message),
    Pending,
}
Response response = Response->Error(7, "offline")
match response {
    Response->Success(data) => output(data)
    Response->Error(code, message) => output(message)
    Response->Pending => output("pending")
}
```

Expected output: `offline`.

#### Generic Types & Functions

Generic functions and structs parameterize reusable definitions. Type arguments are inferred from annotated inputs where possible, and constraints such as `numeric`, `integer`, `ordered`, or `comparable` restrict valid substitutions. Native generic specialization applies to the subset whose types can be resolved statically.

```olang
type Pair<T> = struct { T first, T second, }
def identity = T fn<T>(T value) { return value }
Pair<int> pair = Pair<int> { first = 11, second = 12, }
output(itostr(identity(pair->first)))
```

Expected output: `11`.

#### Union & Nullable Types

A union annotation such as `int | string` accepts a value matching one of its members. Adding `null`, as in `int | null`, makes absence explicit; a `match` arm narrows the value to the selected member.

```olang
int | null result = null
match result {
    int value => output(itostr(value))
    null => output("no value")
}
```

Expected output: `no value`.

#### Optional Primitive Types

Primitive type annotations are opt-in. `int value = 3` checks an integer binding, while `def value = 3` retains dynamic binding behavior. Optional annotations do not mean that a value is nullable; include `null` explicitly in a union when absence is valid.

#### Nominal Enums

Custom enum declarations give a fixed set of named values a distinct type identity. Their members can be used in typed variables and function boundaries, and aliases of an enum preserve its nominal identity.

```olang
type Color { Red = 1, Green = 2, }
Color accent = Color->Green
if (accent == Color->Green) { output("green") }
```

Expected output: `green`.

#### Fixed-Width Integer Types

`i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `isize`, `usize`, and `byte` validate integer ranges at typed boundaries. O Language currently stores integers as signed 64-bit values, so `u64` cannot represent values above the signed maximum.

```olang
u8 channel = 255
output(itostr(channel))
```

Expected output: `255`; assigning `256` fails the range check.

#### Typed Function Parameters & Return Types

A function signature can declare types for each parameter and its return value. The engines check arguments before the call and validate the returned value. A `void` return annotation states that the function has no value result.

#### Pattern Matching

`match` selects a branch from a variant, union, nullable value, or supported collection pattern. Variant payloads can be bound by name; a typed match must cover all cases or include a wildcard arm.

### Smart Programming

#### Smart Types: Refinement Types & Value Validation

Refinement types combine a base type with a supported pure predicate over `value`. The predicate is checked at initialization, assignment, parameter, and return boundaries. Predicates can describe an interval or a supported string condition:

```olang
type Port = u16 { value >= 1 && value <= 65535 }
Port servicePort = 8080
output(itostr(servicePort))
```

Expected output: `8080`. An out-of-range value is rejected at the typed boundary. The documentation also uses `type Email = string { contains(value, "@") }` to show a string refinement.

#### Smart Functions: Requires, Ensures & Contracts

`requires` checks a precondition before a function body runs. `ensures` checks a postcondition after return and can refer to the result through `result`:

```olang
def divide = int fn(int numerator, int denominator) {
    return numerator / denominator
} requires {
    denominator != 0
} ensures {
    result * denominator == numerator
}

output(itostr(divide(12, 3)))
```

Expected output: `4`. A false condition produces a contract error.

#### Smart Scope: Invariants & State Consistency

A scope invariant defines valid state and is checked when the scope is created and after a member update or method call. The Interpreter and VM restore the managed scope state captured before a failed update, keeping the prior valid state intact.

```olang
scope account {
    int balance = 10
    invariant { balance >= 0; balance <= 1000 }
    def deposit = fn(int amount) {
        this->balance = this->balance + amount
    }
}
account->deposit(4)
output(itostr(account->balance))
```

Expected output: `14`.

#### Smart Return: Return Value Validation

Typed, union, and nullable return annotations describe the values a function may return. Each return is checked against the declaration, and pattern matching lets callers handle each supported case explicitly. The native backend supports representable union members for its target.

```olang
def lookup = int | null fn(bool found) {
    if (found) { return 42 }
    return null
}
match lookup(false) {
    int value => output(itostr(value))
    null => output("no value")
}
```

Expected output: `no value`.

#### Smart Error: Structured Error Management

Runtime errors carry diagnostic messages with categories such as `Type error` and `Contract error`; an error propagates through expression evaluation instead of being silently treated as an ordinary value. The current runtime error object is message-based rather than a user-defined hierarchy. The `begin`, `except`, `recover`, and `final` lifecycle provides explicit handling for named failure scopes, with the captured result bound as `error` during recovery.

```olang
begin operation {
    except operation(true) { output("handled") }
    recover operation {
        if (error == error) { output("recovered") }
    }
    final operation { output("finished") }
}
```

Expected output:

```text
handled
recovered
finished
```

#### Smart Variables: Derive, Watch & Dependency Tracking

`derive` creates a read-only computed value. Eligible pure scalar expressions are evaluated lazily and cached; changes to tracked dependencies invalidate the cached value. `watch` runs after a change and receives `old` and `new`. The Interpreter and VM track local and global dependencies, while the Native Compiler currently supports watches for global bindings.

```olang
int temperature = 20
derive int doubled = temperature * 2
watch doubled {
    output("doubled: %s -> %s", itostr(old), itostr(new))
}
temperature = 21
```

Expected output: `doubled: 40 -> 42`.

#### Smart Pipeline: Pipeline Operator

The `|>` operator passes its left-hand value as the first argument to the function on its right. Additional call arguments follow that value, allowing a sequence of transformations to read from left to right:

```olang
def add = fn(value, extra) { return value + extra }
def double = fn(value) { return value * 2 }
output(itostr(20 |> add(1) |> double))
```

Expected output: `42`.

#### Smart Resource: Automatic Resource Management

A `using` block closes supported file descriptors or channels when control leaves the block normally, through a return or loop control, or after an execution error. Opaque C handles do not infer a destructor; the program must call the library's matching close function explicitly.

```olang
using file = fd_open("input.txt", "r") {
    def data = buffer(1)
    read(file, data)
    output(itostr(data[0]))
}
```

For a file that begins with `a`, this prints `97`; the descriptor is closed on leaving the block.

#### Smart Transactions: Commit & Rollback

A `transaction` snapshots supported mutable language state. Completing the block commits its changes; a failure restores the captured managed state. External effects such as file writes or network requests are outside the rollback boundary.

```olang
scope account { int balance = 10 }
transaction account {
    account->balance = account->balance + 4
}
output(itostr(account->balance))
```

Expected output: `14`.

#### Smart Memory: Managed Memory & Buffers

`buffer` allocates managed byte storage and `view` creates a bounds-checked, zero-copy window over it. Reads and writes validate indices and byte values. General raw pointer arithmetic is not exposed; an opaque `handle` is used for C interop, where ownership remains explicit.

```olang
buffer data = buffer(4)
data[0] = 7
data[1] = 11
view header = view(data, 0, 2)
output(itostr(header[1]))
output(itostr(len(header)))
```

Expected output: `11`, then `2`.

#### Smart Execution: Intelligent Execution Management

The language can evaluate a program through the Interpreter, bytecode compiler and VM, or Native Compiler for supported constructs. `comptime` evaluates its supported pure subset before runtime, including constant calculations and layout assertions. Engine capabilities are not identical, so target-specific unsupported constructs are diagnosed rather than assumed to work everywhere.

### Advanced Language Features

#### Exception Handling (`begin`, `except`, `recover`, `final`)

A named `begin` block tracks its own lifecycle. A matching `except` marks it failed and stores the handler result; `recover` can inspect that value as `error`, and `final` runs for either normal completion or failure. Nested blocks keep separate state.

#### Compile-Time Evaluation (`comptime`)

`comptime` evaluates supported constant expressions before execution. Compile-time functions must stay within the pure expression subset; target checks, assertions, `sizeof`, `alignof`, and `offsetof` are available for supported declarations.

```olang
comptime def roundUp = fn(value, alignment) {
    return ((value + alignment - 1) / alignment) * alignment
}
comptime int BUFFER_SIZE = roundUp(4096 * 16, 4096)
comptime assert(BUFFER_SIZE == 65536)
output(itostr(BUFFER_SIZE))
```

Expected output: `65536`.

#### Dynamic Evaluation (`eval`)

`eval` evaluates source text from a string literal or a value resolved at runtime in the Interpreter and VM. The Native Compiler accepts only source text it can resolve statically, so dynamic runtime-generated code is outside that backend's subset.

```olang
def source = "output(\"loaded at runtime\")"
eval source
```

Expected output: `loaded at runtime`.

#### Reactive Programming (`watch`)

A `watch` block observes a binding and runs after its value changes. The callback receives the old and new values; watches on derived values run after recomputation. Equal derived results do not trigger a callback.

#### Constants (`const`)

`const` prevents reassignment to a declared value. It can be combined with `comptime` when the initializer must be evaluated before runtime; compile-time declarations have stricter expression rules.

```olang
const int PAGE_SIZE = 4096
output(itostr(PAGE_SIZE))
```

Expected output: `4096`.

#### Scope & Visibility Management

Scopes group state and functions under a named value. Members can have explicit types and visibility, and scopes can declare invariants or implement interface signatures. The runtime binds method calls to their scope instance.

#### Dynamic Code Loading (`load`)

`load` evaluates another source file as part of the program. Literal paths are resolved relative to the source file and evaluated once within the source graph, allowing modules to share definitions without repeating execution.

### Concurrency & Asynchronous Programming

#### Task

`spawn` starts a function as a task and `await` obtains its result. Cancellation is cooperative: a task must check its cancellation handle. Native task support covers a narrower subset than the Interpreter and VM.

```olang
channel<int> messages = channel(0)
def worker = int fn() {
    send(messages, 42)
    return 0
}
def task = spawn(worker)
def packet = receive(messages)
output(itostr(packet[0]))
await(task)
close_channel(messages)
```

Expected output: `42`.

#### Channel

Channels coordinate senders and receivers. A zero-capacity channel rendezvouses between them, while a positive capacity buffers a bounded number of values. Typed channels validate sent values; closing wakes blocked operations.

#### Atomic

Atomic integers support sequentially consistent load, store, exchange, compare-and-swap, and fetch operations. Fixed-width atomic types check values before committing updates.

```olang
atomic u64 counter = atomic(2)
atomic_add(counter, 5)
output(itostr(atomic_load(counter)))
```

Expected output: `7`.

#### Signal

A `signal` expression stores a named signal value from hexadecimal bytes. It is a language runtime value and does not itself register an operating-system signal handler.

```olang
signal interrupt "0f"
```

This declares the runtime signal value `interrupt` containing the byte `0x0f`.

#### Asynchronous Execution

`async` captures deferred work and `await` retrieves its result. Tasks and asynchronous expressions have distinct runtime forms; availability and supported result types depend on the selected engine.

```olang
async job = async itostr(13)
output(await(job))
```

Expected output: `13`.

### System & Low-Level Programming

#### Vector

Fixed-width vectors provide lane construction and access, elementwise arithmetic and comparisons, reductions, and array load/store operations. The Interpreter and VM execute lanes scalarly; native builds use the host C compiler's vector representation when supported.

```olang
def values = [1, 2, 3, 4]
def lanes = vector_load(values, 0, "int", 4)
output(itostr(vector_sum(lanes)))
output(itostr(lanes[2]))
```

Expected output: `10`, then `3`.

#### Pointer

O Language keeps addresses behind managed buffers, views, and opaque handles rather than exposing general pointer arithmetic. This constrains memory access while still allowing controlled system calls and C interop.

#### Handle

`handle` represents an opaque C pointer for FFI. A handle does not carry automatic ownership, so the program must follow the external library's lifetime and cleanup rules.

#### Buffer

`buffer` is managed byte storage. Indexes are bounds checked and assigned values must be between 0 and 255. Buffers can be passed to supported system and FFI calls while remaining alive for the duration of the call.

#### View

`view(buffer, start, end)` creates a zero-copy window over a buffer. The view shares backing storage, validates its bounds, and supports byte-oriented access without copying the selected range.

#### Zero-Copy Operations

Views reuse their backing buffer instead of allocating another byte array. The same managed storage can be accessed by a bounded view or passed to supported synchronous system calls without copying its bytes into a second O Language buffer.

#### Low-Level I/O

The runtime includes file descriptor operations, pipes, sockets, memory mapping, and process I/O. Supported resource cleanup can be scoped with `using`; platform-specific operations report unsupported-platform errors outside their supported targets.

#### System Calls

On Linux, `syscall(number, arguments...)` invokes the host or compiled target ABI and returns two result words plus an errno value. System call numbers and argument layouts are architecture-specific; strings and mutable managed buffers have defined argument handling.

#### Inline Assembly

`asm` is available in the Native Compiler, where literal templates and operand constraints are passed to the host C compiler. Supported clobbers depend on the target architecture. The Interpreter and VM reject inline assembly because they do not emit target machine instructions.

#### FFI & ABI Integration

`ffi_call` resolves a shared-library symbol and invokes it through the native C ABI. The bridge supports declared scalar types, buffers, handles, native structs, and callbacks for the implemented subset. It requires a compatible dynamic loader and shared libraries, and is not available in the Interpreter or VM.

### Networking & Database

#### HTTP Client

The HTTP client sends requests with methods, headers, timeouts, and string or byte-array bodies, then exposes the status, headers, and response body. The Native client uses libcurl and currently supports HTTP and HTTPS.

```olang
def response = client("https://example.test/health", null, {
    "method": "GET",
    "headers": {"Accept": "application/json"},
    "timeout": 5000000000,
})
output(itostr(response["status"]))
stream_close(response["body"])
```

The status depends on the server response; the body stream must be closed after it is consumed.

#### HTTPS & TLS

Typed web server configuration can bind HTTP and HTTPS ports and load a certificate and matching private key. HTTPS enforces TLS 1.2 or newer. Native HTTPS builds require OpenSSL development headers and libraries.

#### Multipart File Upload

The Native Compiler supports multipart upload routes with a configured destination folder, input field, and status handling. It validates filenames and malformed requests. In the inspected native implementation, the `maxsize` route value is accepted but is not enforced yet, so applications must not treat it as an active upload limit.

#### Native SQLite Integration

Native SQLite support includes connections, migrations, parameterized queries, and model create, fetch, update, delete, drop, and truncate operations. It requires SQLite development headers and a library. PostgreSQL, MySQL, and internal database modes remain limited to the Interpreter and VM.

```olang
def db = database("sqlite3", "example.db")
def users = model(db, "users", {"id": "int", "name": "text"})
migrate(users)
create(users, {"name": "Ada"})
def rows = query(users, "SELECT * FROM users WHERE name = ?", "Ada")
output("query completed")
```

Expected output: `query completed`. The parameter value is bound separately from the SQL text.

#### O Language Framework (OLF)

OLF provides a web application framework and command-line workflow for O Language projects. The associated starter and deployment tooling use project manifests so the boot file and optional entry function are explicit.

### Module & Package Management

#### Module System

`load` composes source files into a module graph. Paths are relative to the loading file, and each literal source path is evaluated once in that graph.

#### Package System

An O Language project uses `olang.json` to declare its main source file, optional entry function, scripts, and dependencies. Packages are installed under `lib/<name>/`, with `lib/loader.olm` as the generated loader.

#### Global Package Management

`olang get` fetches a declared package, and `olang install` reconciles the project dependencies. Existing `library.olp` projects remain supported for compatibility.

```sh
olang get olang-html https://gitlab.com/olanguage/libraries/olang-html.git
olang install
olang dump-autoload
```

#### Automatic Package Loading

`olang dump-autoload` regenerates the local package loader from installed dependencies without accessing the network. The project can then load packages through its generated loader.

#### Standard Library

Core runtime functions provide text conversion, collections, file and process I/O, networking, database access, concurrency, and system services. These built-ins are implemented by the selected engine, so native availability follows the documented backend subset; packages are loaded separately through the project package system.

### Multi-Engine Architecture

#### Interpreter

The Interpreter evaluates O Language syntax directly and is the most flexible environment for dynamic evaluation and runtime behavior. It supports the documented language runtime, subject to operating-system capabilities.

#### Bytecode Compiler

The bytecode compiler translates source expressions into VM instructions. Its `Compiler` measurement in `olang bench` is the time spent compiling the test source to bytecode, not the time spent running the program.

#### Virtual Machine (VM)

The VM executes bytecode produced by the compiler. It provides a separate execution path for language features and is benchmarked independently from both source interpretation and native execution.

#### Native Compiler

The Native Compiler emits C-backed native executables for its supported constructs and target platforms. Some runtime features are not available in the native subset; those limitations are explicit in the documentation and compiler diagnostics.

#### Standalone Native Executables

`olang compile` produces an executable that can run without the O Language interpreter process. The build still depends on the target C toolchain and any required system libraries, such as SQLite, OpenSSL, or libcurl.

#### Cross-Engine Compatibility

The Interpreter, VM, and Native Compiler share semantics for many types and control-flow forms, and the language samples exercise those paths. Compatibility is feature-specific rather than absolute; native target and runtime constraints remain relevant.

#### Performance Optimization

`olang bench` reports Interpreter, bytecode compilation, VM, and Native timings separately, including preparation time where relevant. Native compilation also exposes optimization levels and link-time optimization options; benchmark conclusions depend on the workload and measurement boundary.

```sh
./olang bench --engine all --count 10 --warmup 1 program.ola
./olang compile --optimization 2 --lto --file program.ola --output program
```

## OnixOS integration

The O Language package has been pinned to a verified upstream revision in the OnixOS package repository. `onix-meta` depends on `olang` and registers `.ola` files with a desktop launcher. OLF Deployment Manager has migrated to an O Language project manifest and lock file, with its runtime data and project paths aligned to the packaged service. The OnixOS build system now resolves transitive dependencies between local repositories, which is needed when a package depends on another package being built in the same repository set.

The wider OnixOS work in this period includes stricter installer inputs and repository policy, including validation of locale, keymap, timezone, and hostnames, signature requirements for configured package repositories, and protection against selecting the live installation media as the destination disk. Server profile changes include cloud-init support and corrections to the unattended installer profile path. Desktop profile defaults and package integration were updated across Core, GNOME, KDE, XFCE, and Security. Other focused work hardened QVM's storage and supervisor inputs, enabled its ARMv7 package target, and improved updater reporting and cancellation behavior.

These are source and package metadata changes. This article does not claim a new OnixOS image build or installed-system validation.

## References

- [O Language source repository](https://gitlab.com/olanguage/olang)
- [O Language documentation](https://gitlab.com/olanguage/docs)
- [O Language learning examples](https://gitlab.com/olanguage/others/o-language-learning)
- [O Language native HTTP, upload, HTTPS, and SQLite behavior tests](https://gitlab.com/olanguage/olang/-/blob/master/compiler/native_database_test.go)
- [O Language server recovery tests](https://gitlab.com/olanguage/olang/-/blob/master/compiler/server_recovery_test.go)
- [O Language web framework and CLI](https://gitlab.com/olanguage/web/framework)
- [OnixOS O Language package](https://gitlab.com/onix-os/onixos-packages/olang)
- [OnixOS desktop metadata package](https://gitlab.com/onix-os/onixos-packages/onix-meta)
- [OLF Deployment Manager package](https://gitlab.com/onix-os/onixos-packages/olf-deployment-manager)
- [OnixOS build system](https://gitlab.com/onix-os/onix-build-system)
- [Earlier O Language benchmark and methodology]({{ site.baseurl }}/p/benchmarking-o-language-against-installed-languages/)
