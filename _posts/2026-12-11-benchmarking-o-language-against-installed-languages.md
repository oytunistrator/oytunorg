---
title: "Benchmarking O Language Against 13 Installed Languages"
layout: post
categories: [Development, OLanguage, OpenSource]
tags: [olanguage, benchmarking, performance, engineering]
comments: true
toc: true
---

I compared a small recursive Fibonacci program across the language runtimes installed on my workstation, then measured the current O Language executable separately with both a direct source run and its built-in benchmark command. With the current O Language binary, `olang run` measured a 178.781 ms median for `fib(28)` across seven fresh processes. The built-in benchmark separated interpreter, compiler, VM, and native engines. The user's latest native average was 1.167 ms after 58.944 ms of excluded preparation; my repeat averaged 2.364 ms after 82.298 ms of preparation. These figures answer different questions, so I report each timing boundary explicitly.

That is a large gap, and it deserves a precise explanation. This is one deliberately small benchmark, not a universal ranking of languages. It measures naive recursive function calls in a fresh process. It does not measure web requests, database access, compilation time, or how these languages behave on a real application.

## The machine and the language set

I ran the benchmark on an x86_64 Arch Linux workstation with a 13th Gen Intel Core i5-13420H and 12 online logical CPUs. For the O Language measurements below, I used the current checkout executable (`/home/ted/Workspace/olanguage/olang/olang`), not the older system release. I ran the benchmark on a temporary copy of the exact `fib.ola` source under `/tmp`; the source checkout was not modified.

O Language was updated while these measurements were in progress. Results from the older release were superseded and are not mixed into this table. The figures below use the updated checkout binary. Since the binary and benchmark paths changed between rounds, this is an updated benchmark, not a controlled before-and-after performance claim.

The other tools reported Python 3.14.10, Go 1.27.5, GCC/G++ 16.2.1, Ruby 3.3.8, PHP 8.5.13, Node.js 26.15.0, Rust 1.100.1, OpenJDK 27.0.1, Perl 5.44.0, Lua 5.5.1, and R 4.6.2. The C# program used Microsoft C# compiler 3.9.0-6.21124.20 and Mono 6.12.

I compared O Language with every general-purpose language runtime from the requested list that I could invoke in `PATH`: Python, Go, C, C++, Ruby, and PHP. I extended that list with JavaScript through Node.js, Rust, Java, C# through Mono, Perl, Lua, and R. The machine also has GHC, but its installed Haskell `base` package is missing `Prelude`, so a Haskell program could not be compiled and I left it out of the timing table.

Recent O Language project work has also covered the web development workflow: a web CLI, command progress and debug output, typed route scaffolding, and centralized project loading. Those features make it easier to build and operate O Language web projects, but they are separate from the arithmetic runtime measured here.

## The benchmark

Each cross-language program calculates naive recursive Fibonacci, `fib(28)`, and prints `317811`. The recurrence expands to 1,028,457 calls, including base cases. It is a deliberately narrow way to expose function-call overhead, not a general performance score. Since optimizing compilers can transform this recurrence, I disabled optimizer passes where the toolchain allows it; these are runtime comparisons, not best-optimized-build rankings.

Here is the O Language version. `def` binds the function, `fn` introduces its parameters, and `itostr` converts the integer result because `output` expects text.

```olang
def fib = fn(n) {
  if (n < 2) { return n }
  return fib(n - 1) + fib(n - 2)
}

output(itostr(fib(28)))
```

The other implementations use the same base case and recurrence. These are the benchmark functions and their output calls, with the relevant syntax differences visible in each language.

### Python

```python
import sys
sys.setrecursionlimit(10000)

def fib(n):
    if n < 2: return n
    return fib(n-1) + fib(n-2)

print(fib(28))
```

### Go

```go
package main
import "fmt"
//go:noinline
func fib(n int) int { if n < 2 { return n }; return fib(n-1) + fib(n-2) }
func main() { fmt.Println(fib(28)) }
```

### C

```c
#include <stdio.h>
__attribute__((noinline)) long long fib(int n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
int main(void) { printf("%lld\n", fib(28)); }
```

### C++

```cpp
#include <iostream>
__attribute__((noinline)) long long fib(int n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
int main() { std::cout << fib(28) << '\n'; }
```

C and C++ share braces and a C-like function shape here, but they are separate implementations. C uses `printf`; C++ writes through `std::cout`.

### Ruby

```ruby
def fib(n); return n if n < 2; fib(n-1) + fib(n-2); end
puts fib(28)
```

### PHP

```php
<?php
function fib($n) { if ($n < 2) return $n; return fib($n-1) + fib($n-2); }
echo fib(28), "\n";
```

### JavaScript with Node.js

```javascript
function fib(n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
console.log(fib(28));
```

### Perl

```perl
sub fib { my ($n)=@_; return $n if $n < 2; return fib($n-1)+fib($n-2); }
print fib(28), "\n";
```

### Lua

```lua
local function fib(n)
  if n < 2 then return n end
  return fib(n-1) + fib(n-2)
end
print(fib(28))
```

### R

```r
fib <- function(n) { if (n < 2) return(n); fib(n-1) + fib(n-2) }
cat(fib(28), "\n")
```

### Rust

```rust
#[inline(never)]
fn fib(n: i64) -> i64 { if n < 2 { n } else { fib(n-1) + fib(n-2) } }
fn main() { println!("{}", fib(28)); }
```

### Java

```java
public class Main {
  static long fib(int n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
  public static void main(String[] args) { System.out.println(fib(28)); }
}
```

### C# on Mono

```csharp
using System;
class MainClass {
  static long Fib(int n) { if (n < 2) return n; return Fib(n-1) + Fib(n-2); }
  static void Main() { Console.WriteLine(Fib(28)); }
}
```

## Results

I built C and C++ with GCC `-O0 -fno-inline -fno-optimize-sibling-calls`, Go with `-gcflags=all=-N -l`, Rust with `-C opt-level=0 -C no-prepopulate-passes`, and C# with `csc -optimize-` plus Mono `--optimize=-all`. Java ran with `-Xint`; Node.js ran with `--jitless`. Compilation is excluded. Each timed sample launched a fresh process, so startup is included. After one warm-up per language, I used `perf_counter_ns` and measured seven fresh-process runs for each. All programs were checked for the same output, `317811`.

![Logarithmic chart of Fibonacci(28) fresh-process times for fourteen language runtimes. Compiler optimizations were disabled where possible.](/assets/img/olang-benchmark-fib28.svg)

_Figure 1: Wall time for a fresh process. The horizontal axis is logarithmic; compilation is excluded. Every bar is a seven-run median; O Language used the `run` subcommand. Compiler optimization settings are recorded above._

| Language | Median | Range |
| --- | ---: | ---: |
| C | 3.309 ms | 2.968 to 3.465 ms |
| Rust | 3.813 ms | 3.284 to 5.246 ms |
| Go | 7.247 ms | 6.179 to 8.525 ms |
| C++ | 8.334 ms | 5.021 to 14.264 ms |
| Lua | 22.789 ms | 18.129 to 27.421 ms |
| C# | 26.040 ms | 23.545 to 32.359 ms |
| Java | 38.706 ms | 36.052 to 47.021 ms |
| PHP | 41.608 ms | 41.162 to 48.332 ms |
| Python | 42.707 ms | 38.522 to 47.916 ms |
| Node.js | 52.689 ms | 51.066 to 61.932 ms |
| Ruby | 62.197 ms | 59.401 to 75.830 ms |
| Perl | 97.467 ms | 92.996 to 101.299 ms |
| R | 336.999 ms | 322.753 to 347.158 ms |
| O Language, `run` | 178.781 ms | 157.727 to 203.895 ms |

Every language program printed the expected result. The current O Language `run` median was 178.781 ms across seven fresh processes. The optimizer-disabled C and Rust times are higher than earlier `-O2` and `-O` runs because those compiler settings could transform the recursive call path. Those optimized numbers are excluded from this comparison.

### O Language interpreter, compiler, VM, and native engine

I ran the current executable with the sample through `run`, the built-in all-engine benchmark, and `compile`. The benchmark performs one warm-up and ten measured iterations per engine:

```sh
./olang run ../o-language-learning/samples/fib.ola
time ./olang bench --engine all --count 10 --warmup 1 ../o-language-learning/samples/fib.ola
time ./olang compile ../o-language-learning/samples/fib.ola
```

I repeated these commands with `/home/ted/Workspace/olanguage/olang/olang` against an identical `fib.ola` copy in `/tmp`. `run` returned `317811` in 194.728 ms in one repeat; seven fresh processes had a 178.781 ms median and a 157.727 to 203.895 ms range. The user's separate direct run took 191.97 ms.

| Engine | Run | Average | Median | P95 | Min to max | Total for 10 runs | Preparation excluded |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Interpreter | User's latest | 139.442 ms | 137.767 ms | 158.017 ms | 126.228 to 158.017 ms | 1.394 s | n/a |
| Interpreter | Repeat | 151.763 ms | 150.111 ms | 176.366 ms | 137.417 to 176.366 ms | 1.518 s | n/a |
| Compiler | User's latest | 13.208 µs | 12.749 µs | 18.449 µs | 11.128 to 18.449 µs | 132.085 µs | n/a |
| Compiler | Repeat | 15.928 µs | 14.665 µs | 21.105 µs | 11.342 to 21.105 µs | 159.288 µs | n/a |
| VM | User's latest | 90.906 ms | 88.610 ms | 103.835 ms | 83.001 to 103.835 ms | 909.063 ms | 11.907 µs |
| VM | Repeat | 107.677 ms | 105.525 ms | 128.517 ms | 97.731 to 128.517 ms | 1.077 s | 14.222 µs |
| Native | User's latest | 1.167 ms | 1.225 ms | 1.471 ms | 0.781 to 1.471 ms | 11.667 ms | 58.944 ms |
| Native | Repeat | 2.364 ms | 2.545 ms | 2.941 ms | 1.674 to 2.941 ms | 23.643 ms | 82.298 ms |

`Total` is the sum of ten measured iterations for one engine, not a single program runtime. The full all-engine command took 2.63 seconds wall time in the user's run and 2.964 seconds in my repeat, including warm-up and engine setup. The native engine's preparation is excluded from its per-run average, so that average is not the time to compile and run from scratch. Running the compiled artifact separately seven times produced a 2.448 ms median (2.131 to 2.845 ms). The separate `compile` command took 102.76 ms in the user's run and 76.935 ms in my repeat.

![Logarithmic chart of O Language run, interpreter, compiler, VM, and native timings, with native preparation shown separately.](/assets/img/olang-fib28-benchmark.svg)

_Figure 2: The `run` bar is the median of seven fresh processes. Engine bars show the latest user result and my repeat. Native preparation is shown separately because it is excluded from the engine average. The compiler and VM are separate measurements._

## A small API benchmark with olf

Fibonacci isolates repeated function calls. I also measured the O Language web starter, `olf`, because request handling has different costs. The benchmark used a temporary copy of the framework and the current checkout executable. I added a small health route to that copy; the framework repository itself was left unchanged. The application listened on loopback port 18323.

The existing `hello` controller returns JSON, and the added health handler is intentionally minimal:

```olang
def hello = fn(name){
  return json({"message": ("Hello, "+name+"!")})
}

def health = fn(){
  return json({"status": "ok"})
}
```

The route configuration follows olf's `type` and `response` convention:

```olang
"/api/health": {
  "type": "GET",
  "response": health
},
"/hello/:name": {
  "type": "GET",
  "response": hello
}
```

I sent 20 warm-up requests, then 500 sequential HTTP/1.1 requests per route over a persistent connection. Each response was checked for status 200 and the expected JSON body. These are single-client loopback latencies, not concurrent capacity or production network measurements. Server startup is excluded.

![Loopback HTTP API latency chart showing p50 and p95 for the olf health and hello routes.](/assets/img/olf-api-benchmark.svg)

_Figure 3: Sequential loopback latency for two small JSON responses. The chart shows p50 and p95, not concurrent server capacity._

| Route | Response | p50 | p95 | Sequential rate |
| --- | --- | ---: | ---: | ---: |
| `GET /api/health` | `{"status":"ok"}` (15 B) | 0.110 ms | 0.472 ms | 5,883 req/s |
| `GET /hello/Oytun` | `{"message":"Hello, Oytun!"}` (27 B) | 0.059 ms | 0.193 ms | 12,409 req/s |

The numbers show that the sample framework can serve these tiny handlers quickly on loopback. They do not show how it behaves under concurrency, with a database, or across a real network. The request rate is calculated from this sequential client run and should not be read as a server capacity claim.

## What the syntax and numbers tell me

The syntax differences are easy to see in the implementations. Python uses indentation and `def`; Go, C, C++, Java, and C# use brace-delimited blocks with explicit types to varying degrees; Ruby closes the function with `end`; PHP marks variables with `$`; R assigns the function with `<-`; Lua uses `local function`; Perl declares a `sub`; and Rust puts types in the function signature. O Language uses `def` and `fn`, and explicitly converts the numeric result before sending it to `output`.

The benchmark separates several different layers: direct source execution, interpreter execution, bytecode compilation, VM execution, and HTTP request handling. The interpreter spends hundreds of milliseconds on this call-heavy Fibonacci function, while the VM path is around 100 ms and a tiny local HTTP handler responds in fractions of a millisecond on the measured route. Neither result predicts every O Language program or production service. The next useful work is to profile representative evaluator workloads and test the web framework with concurrency and real dependencies.

A broader suite should add arithmetic loops, collection operations, string handling, file I/O, and concurrent API traffic. Every result needs its exact command, executable version, workload, and timing boundary.

## References

- [O Language documentation](https://onix-project.com/olanguage/)
- [O Language source repository](https://gitlab.com/olanguage/olang)
- [olf web framework repository](https://gitlab.com/olanguage/web/framework)
- [O Language web framework guide](https://onix-project.com/O_Language/Web_Framework)
- [Python documentation](https://docs.python.org/3/)
- [Go documentation](https://go.dev/doc/)
- [C language reference](https://en.cppreference.com/w/c/language)
- [C++ language reference](https://en.cppreference.com/w/cpp/language)
- [Ruby documentation](https://docs.ruby-lang.org/en/)
- [PHP manual](https://www.php.net/manual/en/)
- [Node.js documentation](https://nodejs.org/docs/latest/api/)
- [Rust book](https://doc.rust-lang.org/book/)
- [Java learning documentation](https://dev.java/learn/)
- [C# documentation](https://learn.microsoft.com/en-us/dotnet/csharp/)
- [Perl documentation](https://perldoc.perl.org/)
- [Lua 5.5 manual](https://www.lua.org/manual/5.5/)
- [R introduction](https://cran.r-project.org/doc/manuals/r-release/R-intro.html)
