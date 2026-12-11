---
title: "Benchmarking O Language Against 13 Installed Languages"
layout: post
categories: [Development, OLanguage, OpenSource]
tags: [olanguage, benchmarking, performance, engineering]
comments: true
toc: true
---

One short program produced the same answer in fourteen language runtimes on my workstation. The best median was 1.230 milliseconds. Running the same work through O Language's source runner took a median of 1.018 seconds.

That is a large gap, and it deserves a precise explanation. This is one deliberately small benchmark, not a universal ranking of languages. It measures naive recursive function calls in a fresh process. It does not measure web requests, database access, compilation time, or how these languages behave on a real application.

## The machine and the language set

I ran the benchmark on an x86_64 Arch Linux workstation with a 13th Gen Intel Core i5-13420H and 12 online logical CPUs. The installed O Language executable reports version `20260825.898_eb2301c`.

The other tools reported Python 3.14.10, Go 1.27.5, GCC/G++ 16.2.1, Ruby 3.3.8, PHP 8.5.13, Node.js 26.15.0, Rust 1.100.1, OpenJDK 27.0.1, Perl 5.44.0, Lua 5.5.1, and R 4.6.2. The C# program used Microsoft C# compiler 3.9.0-6.21124.20 and Mono 6.12.

I compared O Language with every general-purpose language runtime from the requested list that I could invoke in `PATH`: Python, Go, C, C++, Ruby, and PHP. I extended that list with JavaScript through Node.js, Rust, Java, C# through Mono, Perl, Lua, and R. The machine also has GHC, but its installed Haskell `base` package is missing `Prelude`, so a Haskell program could not be compiled and I left it out of the timing table.

The O Language source checkout identifies the measured version with commit `eb2301c`. Recent work in that repository has focused on the web project workflow: a web CLI, command progress and debug output, typed route scaffolding, and centralized project loading. Those changes make the project more useful to build with, but they are separate from the arithmetic runtime measured here.

## The benchmark

Each program calculates the same naive recursive Fibonacci value, `fib(28)`, and prints `317811`. The recurrence is intentionally simple and makes a large number of function calls: `fib(28)` expands to 1,028,457 calls, including the base cases. It gives us one identical piece of work and a useful look at function-call overhead.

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
func fib(n int) int { if n < 2 { return n }; return fib(n-1) + fib(n-2) }
func main() { println(fib(28)) }
```

### C

```c
#include <stdio.h>
long long fib(int n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
int main(void) { printf("%lld\n", fib(28)); }
```

### C++

```cpp
#include <iostream>
long long fib(int n) { if (n < 2) return n; return fib(n-1) + fib(n-2); }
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

I built C and C++ with GCC `-O2`, Go with `GO111MODULE=off go build`, Rust with `rustc -O`, and C# with `csc -optimize+`. I compiled Java to a class file once. Compilation is not included in the figures. Every timed sample launched a fresh process, so interpreter or virtual machine startup is included. I used Python's `perf_counter_ns` around each process launch, ran one untimed output check, then made seven timed runs per language in shuffled order. The table reports the median and the observed range.

![Logarithmic chart of median Fibonacci(28) process times across fourteen language runtimes](/assets/img/olang-benchmark-fib28.svg)

_Figure 1: Median wall time for each fresh process. The horizontal axis is logarithmic; compilation time is excluded._

| Language | Median | Range |
| --- | ---: | ---: |
| C | 1.230 ms | 1.104 to 1.996 ms |
| Rust | 2.345 ms | 1.790 to 2.574 ms |
| C++ | 2.573 ms | 1.835 to 2.799 ms |
| Go | 2.882 ms | 2.760 to 4.123 ms |
| Lua | 20.743 ms | 17.604 to 23.899 ms |
| Java | 25.299 ms | 16.840 to 33.467 ms |
| C# | 26.727 ms | 22.637 to 30.075 ms |
| Node.js | 30.212 ms | 28.753 to 35.474 ms |
| Python | 37.603 ms | 36.559 to 46.274 ms |
| PHP | 42.366 ms | 40.430 to 47.147 ms |
| Ruby | 62.176 ms | 59.097 to 71.093 ms |
| Perl | 97.892 ms | 91.605 to 104.375 ms |
| R | 318.018 ms | 307.859 to 327.230 ms |
| O Language | 1,017.979 ms | 924.667 to 1,154.208 ms |

All fourteen programs returned the expected value. In this run, O Language source execution took about 828 times as long as the C binary. Against Python, the ratio was about 27 times. Those ratios describe this recursive workload on this machine, not the overall performance of either language.

At the low end, the differences between C, Rust, C++, and Go are only a few milliseconds. Process launch and scheduling noise matter at that scale, so the exact ordering is less interesting than the size of the gap between compiled native runs and this interpreted recursive workload. Java's per-process JVM startup is part of its number. O Language's `run` path parses and evaluates the `.ola` source; this benchmark does not use O Language's separate bytecode or ELF compilation paths.

## What the syntax and numbers tell me

The syntax differences are easy to see in the implementations. Python uses indentation and `def`; Go, C, C++, Java, and C# use brace-delimited blocks with explicit types to varying degrees; Ruby closes the function with `end`; PHP marks variables with `$`; R assigns the function with `<-`; Lua uses `local function`; Perl declares a `sub`; and Rust puts types in the function signature. O Language uses `def` and `fn`, and explicitly converts the numeric result before sending it to `output`.

The result is also a useful engineering signal for O Language. The current source runner is expensive for a workload dominated by recursive calls. The gap is large enough to justify profiling the evaluator and measuring the bytecode and ELF paths separately. It is not enough to say that every O Language program is hundreds of times slower. A web application can spend most of its time waiting on a database or network, and those workloads need their own tests.

The clearest follow-up is a small benchmark suite rather than a single headline number: arithmetic loops, collection operations, string handling, file I/O, and the same workloads through O Language's source, bytecode, and ELF modes. Each result should include the exact command, compiler flags, runtime version, and whether startup or compilation time is counted.

## References

- [O Language documentation](https://onix-project.com/olanguage/)
- [O Language source repository](https://gitlab.com/olanguage/olang)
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
