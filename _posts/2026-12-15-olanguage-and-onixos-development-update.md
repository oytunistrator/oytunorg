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

The previous benchmark post used naive recursive Fibonacci, `fib(28)`, and reported both fresh `olang run` timings and the built-in engine benchmark. The same input program was measured again with the existing `olang` binary. Each built-in engine run used one warm-up and ten measured iterations. Two independent rounds are shown alongside the previously published rounds.

![Logarithmic comparison of O Language Interpreter, Compiler, VM, and Native engine benchmark medians from the previous and updated runs.](/assets/img/olang-engine-benchmark-update.svg)

The latest built-in benchmark produced these medians:

| Engine | Updated round A | Updated repeat | Preparation excluded |
| --- | ---: | ---: | --- |
| Interpreter | 15.103 ms | 14.998 ms | none |
| Compiler | 102.390 µs | 54.943 µs | none |
| VM | 15.173 ms | 14.916 ms | 79.044 µs / 45.423 µs |
| Native | 1.326 ms | 2.383 ms | 75.883 ms / 68.572 ms |

The Compiler row measures bytecode compilation, not execution. VM and Native preparation is reported separately by `olang bench`; it is excluded from each engine's per-run time. Native preparation includes native compilation. For a separate command-level view, `run` and `compile` were timed as fresh CLI processes, then the resulting native executable was timed independently. Each measurement used one warm-up and ten measured runs, with process startup included.

![Logarithmic comparison of fresh-process O Language run, compile, and compiled-executable command timings.](/assets/img/olang-run-compile-benchmark.svg)

| Command or stage | Median | Range |
| --- | ---: | ---: |
| `olang run fib28.ola` | 27.773 ms | 23.707 to 37.920 ms |
| `olang compile fib28.ola -o /tmp/fib28` | 87.341 ms | 80.988 to 91.468 ms |
| Compiled executable | 2.363 ms | 2.088 to 2.592 ms |

Compilation time includes the `olang compile` process and native C compilation/linking, but excludes running the output. The built program and both `run` paths printed `317811`.

### Comparison with other installed languages

The cross-language run uses the same `fib(28)` recurrence as the earlier comparison. It launches a fresh process for each sample, checks for `317811`, excludes compilation, and reports the median of seven measured runs after one warm-up. Compiler optimizations were disabled where the toolchain allows it, and Node.js used `--jitless`. The source shapes and compiler settings follow the earlier benchmark post.

![Fresh-process Fibonacci(28) medians and ranges for O Language and the same thirteen installed language runtimes used in the previous comparison.](/assets/img/olang-language-comparison-update.svg)

| Language | Previous median | Updated median | Updated range |
| --- | ---: | ---: | ---: |
| C | 3.309 ms | 6.401 ms | 5.774 to 8.139 ms |
| Rust | 3.813 ms | 5.624 ms | 3.825 to 7.455 ms |
| Go | 7.247 ms | 4.663 ms | 4.307 to 6.644 ms |
| C++ | 8.334 ms | 6.919 ms | 5.636 to 8.475 ms |
| Lua | 22.789 ms | 23.397 ms | 18.338 to 31.082 ms |
| C# on Mono | 26.040 ms | 26.800 ms | 24.310 to 35.228 ms |
| Java | 38.706 ms | 38.368 ms | 35.627 to 43.082 ms |
| PHP | 41.608 ms | 43.933 ms | 41.498 to 47.852 ms |
| Python | 42.707 ms | 43.774 ms | 37.424 to 48.664 ms |
| Node.js | 52.689 ms | 54.178 ms | 52.501 to 61.369 ms |
| Ruby | 62.197 ms | 60.919 ms | 60.193 to 66.931 ms |
| Perl | 97.467 ms | 94.896 ms | 92.103 to 98.214 ms |
| O Language | 178.781 ms | 29.020 ms | 26.164 to 39.997 ms |
| R | 336.999 ms | 319.490 ms | 309.545 to 331.315 ms |

This remains a narrow recursive-call workload. In these measurements, the O Language `run` process printed the expected result and had a 29.020 ms median. The change from the earlier 178.781 ms figure is a comparison of two recorded sessions and executable revisions, not proof that a specific feature caused a speedup. The C, C++, Rust, and several other timings also shifted between sessions, which is one reason to keep each median beside its measured range.

The measured executable identifies itself as `4.8-195-g302113b-dirty` and was last modified on December 15, 2026 at 09:39 local time. The repository head is `6a8a1da`, committed at 09:40. The results therefore describe the specified binary, not the later source commits that added and fixed native HTTP routing, database support, and exception-scope behavior. The previous and updated measurements are useful as snapshots, but they are not a controlled before-and-after test: the executable revision and benchmark timing session differ. These Fibonacci timings do not measure HTTP throughput, SQLite performance, compilation of a real application, or the new type system's checking cost.

## New O Language features

### Newly added and improved features

- Typed Structs & Fields
- Nominal Type Checking
- Nested Struct Fields
- Typed Function Parameters & Return Types
- Struct Copy Semantics
- Exception Recovery (`recover`)

### Current language features

- Custom Types & Variant Types
- Generic Functions & Generic Types
- Union & Nullable Types
- Pattern Matching
- Scope, Invariant & Contract
- Exception Handling (`begin`, `except`, `recover`, `final`)
- Dynamic Evaluation (`eval`)
- Vector, Pointer, Handle, Buffer & View
- Task, Channel, Atomic & Signal
- Asynchronous Programming
- Compile-Time Evaluation (`comptime`)
- Constants (`const`)
- Reactive Monitoring (`watch`)
- Module & Package System
- Global Package Management & Autoload

### Examples and implementation details

#### Typed values and structs

O Language keeps dynamic bindings through `def`, while explicit annotations check values at assignment, parameter, and return boundaries. Named structs add a stronger value model: fields have declared types, nested fields are checked recursively, and struct names are nominal. Two structs with identical fields are still distinct types.

```olang
type Point = struct {
    int x,
    int y,
}

type Box = struct {
    Point point,
}

def move = Point fn(Point value) {
    value->x = value->x + 5
    return value
}

Box box = Box { point = Point { x = 10, y = 20, }, }
Box copy = box
copy->point->x = 40
def moved = move(box->point)

output(itostr(box->point->x))
output(itostr(copy->point->x))
output(itostr(moved->x))
```

Expected output:

```text
10
40
15
```

The nested assignment changes `copy` without changing `box`, and the typed function returns a separate `Point` value. A value of another struct type cannot be assigned to `Point` just because it has `x` and `y` fields. The Interpreter, VM, and native backend implement struct values, typed fields, typed function parameters and returns, and nested struct fields. Packed layouts and bitfields are separate declarations with their own layout rules.

Generic types and functions extend these checks across reusable definitions. Type arguments can be inferred from calls, while constraints can restrict the operations available to a type parameter.

```olang
type Pair<T> = struct { T first, T second, }

def identity = T fn<T>(T value) {
    return value
}

Pair<int> pair = Pair<int> { first = 11, second = 12, }
output(itostr(identity(pair->first)))
```

Expected output: `11`.

Custom variant types carry typed payloads. `match` can bind those payloads and must cover the closed set of cases unless it has a wildcard arm. Union and nullable annotations use the same type checking at boundaries:

```olang
type Response {
    Success(string data),
    Error(int code, string message),
    Pending,
}

Response response = Response->Error(7, "offline")
match response {
    Response->Success(data) => output("success: %s", data)
    Response->Error(code, message) => output("error %s: %s", itostr(code), message)
    Response->Pending => output("pending")
}

int | null result = null
match result {
    int value => output(itostr(value))
    null => output("no value")
}
```

Expected output:

```text
error 7: offline
no value
```

#### Scope, contracts, and recovery

Scopes can expose typed members and invariants. Invariants are checked when a scope is created and after member updates or method calls. Function contracts add preconditions and postconditions around a call.

```olang
scope counter {
    int value = 0
    invariant { value >= 0; value <= 100 }

    def add = fn(int amount) {
        this->value = this->value + amount
    }
}

counter->add(5)
output(itostr(counter->value))
```

Expected output: `5`.

A function contract can state call preconditions and postconditions:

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

Expected output: `4`. A failed precondition or postcondition raises a contract error.

The exception lifecycle now includes `recover` as a distinct step after a matching handler. The captured value is available as `error`; `final` runs whether the named block completed or failed.

```olang
begin request {
    except request(true) {
        output("handler")
    }
    recover request {
        if (error == error) {
            output("recovered")
        }
    }
    final request {
        output("cleanup")
    }
}
```

When the handler matches, the output is `handler`, `recovered`, then `cleanup`. Nested exception scopes keep independent state. Recent work brought this lifecycle and scope-invariant checking to the Native Compiler and fixed VM scope restoration after a failed invariant.

`eval` accepts source text supplied by a string literal or an expression. This keeps dynamic evaluation explicit in source:

```olang
def source = "output(\"loaded at runtime\")"
eval source
```

The Interpreter and VM evaluate runtime-provided source. The Native Compiler accepts only source it can resolve statically.

#### Runtime and systems programming

O Language has managed `buffer` and `view` values for byte-oriented work. A view is a bounds-checked, zero-copy window over its backing buffer. Typed pointers provide controlled memory access, while vectors add fixed-lane arithmetic and reductions. The Interpreter and VM use scalar lane execution, while native builds use the host C compiler's vector representation where supported.

```olang
buffer data = buffer(4)
data[0] = 7
data[1] = 11
view header = view(data, 0, 2)

output(itostr(header[1]))
output(itostr(len(header)))
```

Expected output:

```text
11
2
```

The language also has an opaque `handle` type for C interop. A handle represents a C pointer, but O Language does not expose general raw pointer arithmetic. FFI ownership remains explicit: close or free an owned resource with the matching library function.

```olang
handle stream = ffi_call("libc.so.6", "tmpfile", "handle()")
ffi_call("libc.so.6", "fclose", "int(handle)", stream)
```

This is a Native Compiler FFI example and requires a compatible system C library. A handle is not automatically closed when a scope ends.

Tasks, channels, atomics, and asynchronous expressions cover different coordination needs. `spawn` starts a task, `await` obtains its result, and typed channels can coordinate senders and receivers. Cancellation is cooperative. Atomic integers use sequentially consistent operations.

```olang
channel<int> messages = channel(0)

def consume = int fn() {
    def packet = receive(messages)
    output(itostr(packet[0]))
    return 0
}

def worker = spawn(consume)
send(messages, 42)
await(worker)
close_channel(messages)
```

Expected output: `42`.

An `async` expression can also capture a deferred result that is collected with `await`:

```olang
async job = async itostr(13)
output(await(job))
```

Expected output: `13`.

The `signal` expression stores a named signal value from hexadecimal bytes. For example, `signal interrupt "0f"` creates a signal value named `interrupt` containing the byte `0x0f`. It is a runtime value; it should not be read as an operating-system signal handler declaration.

#### Compile-time values and reactive monitoring

`const` prevents reassignment. `comptime` evaluates supported expressions before runtime, including target checks and layout assertions. The allowed compile-time function subset is pure, so code that reads runtime state or performs side effects cannot be used there.

```olang
const int PAGE_SIZE = 4096

comptime def roundUp = fn(value, alignment) {
    return ((value + alignment - 1) / alignment) * alignment
}

comptime int BUFFER_SIZE = roundUp(PAGE_SIZE * 16, 4096)
comptime assert(BUFFER_SIZE == 65536, "unexpected buffer size")
output(itostr(BUFFER_SIZE))
```

Expected output: `65536`.

`derive` declares a read-only value computed from other bindings. `watch` observes a binding and receives `old` and `new` when its value changes. Watches of derived values run after the derived expression is recalculated.

```olang
int temperature = 20
derive int doubled = temperature * 2

watch doubled {
    output("doubled: %s -> %s", itostr(old), itostr(new))
}

temperature = 21
```

Expected output: `doubled: 40 -> 42`.

#### Modules, packages, and project entrypoints

Literal `load` paths are resolved relative to the source file and evaluated once in a source graph. The project manifest, `olang.json`, declares the main file, optional entry function, scripts, and dependencies. Packages live under `lib/<name>/`; `lib/loader.olm` is the generated package loader.

```sh
olang get olang-html https://gitlab.com/olanguage/libraries/olang-html.git
olang install
olang dump-autoload
```

The first two commands manage declared package checkouts. `dump-autoload` regenerates the local loader without network access. Existing `library.olp` projects remain supported. The web starter and OLF tooling have also moved toward manifest entrypoints, so a project can name its main file and entry function instead of depending on a fixed `main.ola` convention.

#### Web and database support

Recent O Language source changes add native HTTP server routing and broaden route handling across the Native Compiler and VM. The HTTP server can bind to explicit IPv4 or IPv6 addresses, route requests by method, and return strings or handler results. Native support includes static routes, multipart upload routes, and request data such as query parameters, headers, path parameters, and URL-encoded forms.

SQLite support is available in native builds for connections, migrations, parameterized queries, and model create, fetch, update, delete, drop, and truncate operations. Native PostgreSQL, MySQL, and internal database modes remain unsupported. The Interpreter and VM support the broader set of database modes described in the language documentation.

```olang
def db = database("sqlite3", "example.db")
def users = model(db, "users", {
    "id": "int",
    "name": "text",
    "email": "text"
})

migrate(users)
create(users, {"name": "Ada", "email": "ada@example.test"})
def result = query(users, "SELECT * FROM users LIMIT ?", 10)
```

Native SQLite builds require SQLite development headers and a library. Native HTTP client support currently covers HTTP and HTTPS; typed TCP, UDP, stream, and download clients are not yet in that backend.

## OnixOS integration

The O Language package has been pinned to a verified upstream revision in the OnixOS package repository. `onix-meta` depends on `olang` and registers `.ola` files with a desktop launcher. OLF Deployment Manager has migrated to an O Language project manifest and lock file, with its runtime data and project paths aligned to the packaged service. The OnixOS build system now resolves transitive dependencies between local repositories, which is needed when a package depends on another package being built in the same repository set.

The wider OnixOS work in this period includes stricter installer inputs and repository policy, including validation of locale, keymap, timezone, and hostnames, signature requirements for configured package repositories, and protection against selecting the live installation media as the destination disk. Server profile changes include cloud-init support and corrections to the unattended installer profile path. Desktop profile defaults and package integration were updated across Core, GNOME, KDE, XFCE, and Security. Other focused work hardened QVM's storage and supervisor inputs, enabled its ARMv7 package target, and improved updater reporting and cancellation behavior.

These are source and package metadata changes. This article does not claim a new OnixOS image build or installed-system validation.

## References

- [O Language source repository](https://gitlab.com/olanguage/olang)
- [O Language documentation](https://gitlab.com/olanguage/docs)
- [O Language learning examples](https://gitlab.com/olanguage/others/o-language-learning)
- [O Language web framework and CLI](https://gitlab.com/olanguage/web/framework)
- [OnixOS O Language package](https://gitlab.com/onix-os/onixos-packages/olang)
- [OnixOS desktop metadata package](https://gitlab.com/onix-os/onixos-packages/onix-meta)
- [OLF Deployment Manager package](https://gitlab.com/onix-os/onixos-packages/olf-deployment-manager)
- [OnixOS build system](https://gitlab.com/onix-os/onix-build-system)
- [Earlier O Language benchmark and methodology]({{ site.baseurl }}/p/benchmarking-o-language-against-installed-languages/)
