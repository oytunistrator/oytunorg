---
title: "Benchmarking O Language Against 13 Installed Languages"
layout: post
categories: [Development, OLanguage, OpenSource]
tags: [olanguage, benchmarking, performance, engineering]
comments: true
toc: true
---

I compared a small recursive Fibonacci program across the language runtimes installed on my workstation, then measured the current O Language executable separately with both a direct source run and its built-in benchmark command. A fresh-process run of `fib(28)` measured a 656.316 ms median across seven launches. In the latest `bench --engine all` pair, interpreter averages were 599.691 and 614.198 ms per measured run, while VM averages were about 118 ms. The `Total` fields are sums across ten measured runs, not the time for one O Language run.

That is a large gap, and it deserves a precise explanation. This is one deliberately small benchmark, not a universal ranking of languages. It measures naive recursive function calls in a fresh process. It does not measure web requests, database access, compilation time, or how these languages behave on a real application.

## The machine and the language set

I ran the benchmark on an x86_64 Arch Linux workstation with a 13th Gen Intel Core i5-13420H and 12 online logical CPUs. For the O Language measurements below, I used the current checkout executable (`/home/ted/Workspace/olanguage/olang/olang`), not the older system release. I ran the benchmark on a temporary copy of the exact `fib.ola` source under `/tmp`; the source checkout was not modified.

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

_Figure 1: Wall time for a fresh process. The horizontal axis is logarithmic; compilation is excluded. Every bar is a seven-run median; O Language was launched directly from its `.ola` source. Compiler optimization settings are recorded above._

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
| O Language, direct source run | 656.316 ms | 557.356 to 760.056 ms |

Every language program printed the expected result. The optimizer-disabled C and Rust times are higher than the earlier `-O2` and `-O` runs because those compiler settings could transform the recursive call path. Those optimized numbers are excluded from this comparison.

### O Language interpreter, compiler, and VM

I used the built-in benchmark's all-engine mode to separate interpreter, bytecode compilation, and VM execution. Parsing is excluded. The command runs one warm-up and ten measured iterations per engine:

```sh
./olang bench --engine all --count 10 --warmup 1 ../o-language-learning/samples/fib.ola
```

The table compares the latest `--engine all` run supplied for the project sample with my repeat using the current binary and identical source in `/tmp`. `Average` is the mean for one measured iteration. `Total` is the sum of ten iterations for that engine, not the duration of one O Language program run.

| Engine | Project sample average | Repeat average | Project sample total | Repeat total |
| --- | ---: | ---: | ---: | ---: |
| Interpreter | 599.691 ms | 614.198 ms | 5.997 s | 6.142 s |
| Compiler | 31.125 µs | 19.876 µs | 311.254 µs | 198.761 µs |
| VM | 117.731 ms | 118.076 ms | 1.177 s | 1.181 s |

Across the four `--engine all` invocations available for this article, interpreter averages ranged from 599.691 to 663.361 ms, compiler averages from 16.505 to 38.715 µs, and VM averages from 117.731 to 123.329 ms. The compiler and VM are separate stages: the compiler row is compilation time only, and the VM row is bytecode execution. The direct `.ola` launch includes parsing and process startup.

The latest project-sample command took 8.09 seconds wall-clock time according to `fish time`; my repeat took 7.907 seconds measured around the full process. Those timings include the warm-up and all three engine benchmarks. The internal `Total` rows instead sum only the ten measured iterations for each engine.

![Logarithmic chart of O Language direct process median and per-run averages for interpreter, compiler, and VM benchmarks.](/assets/img/olang-fib28-benchmark.svg)

_Figure 2: Direct source launch is the median of seven fresh processes. Engine bars span the latest project run and my repeat. The compiler measurement is compilation alone; VM is bytecode execution. Parsing is excluded from engine benchmarks._

## A small API benchmark with olf

Fibonacci isolates repeated function calls. I also measured the O Language web starter, `olf`, because request handling has different costs. The benchmark used a temporary copy of the framework and the current checkout executable. I added a small health route to that copy; the framework repository itself was left unchanged. The application listened on loopback port 18321.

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
| `GET /api/health` | `{"status":"ok"}` (15 B) | 0.069 ms | 0.219 ms | 10,614 req/s |
| `GET /hello/Oytun` | `{"message":"Hello, Oytun!"}` (27 B) | 0.185 ms | 0.592 ms | 3,858 req/s |

The numbers show that the sample framework can serve these tiny handlers quickly on loopback. They do not show how it behaves under concurrency, with a database, or across a real network. The request rate is calculated from this sequential client run and should not be read as a server capacity claim.

## What the syntax and numbers tell me

The syntax differences are easy to see in the implementations. Python uses indentation and `def`; Go, C, C++, Java, and C# use brace-delimited blocks with explicit types to varying degrees; Ruby closes the function with `end`; PHP marks variables with `$`; R assigns the function with `<-`; Lua uses `local function`; Perl declares a `sub`; and Rust puts types in the function signature. O Language uses `def` and `fn`, and explicitly converts the numeric result before sending it to `output`.

The benchmark separates several different layers: direct source execution, interpreter execution, bytecode compilation, VM execution, and HTTP request handling. The interpreter spends hundreds of milliseconds on this call-heavy Fibonacci function, while the VM path is around 123 ms and a tiny local HTTP handler responds in fractions of a millisecond on the measured route. Neither result predicts every O Language program or production service. The next useful work is to profile representative evaluator workloads and test the web framework with concurrency and real dependencies.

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
