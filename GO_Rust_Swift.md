# Go vs Rust vs Swift
## Understanding Three Modern Programming Languages Through Code and Engineering

**Objective:** Understand why Go, Rust and Swift exist, what problems they solve, how they differ, and when developers should use them.

---

# 1. Introduction

Programming languages evolve because software engineering requirements evolve.

Modern applications need:
- High performance.
- Memory safety.
- Efficient concurrency.
- Maintainable code.
- Reliable applications.
- Cross-platform development.

Go, Rust and Swift approach these requirements differently.

| Feature | Go | Rust | Swift |
|---|---|---|---|
| Developed by | Google | Mozilla Research origins | Apple |
| First released | 2009 | 2015 | 2014 |
| Main philosophy | Simplicity and concurrency | Safety and performance | Safety and expressive application development |
| Memory management | Garbage collection | Ownership and borrowing | Automatic Reference Counting (ARC) |
| Performance | High | Very high | High |
| Concurrency | Goroutines and channels | Threads and async programming | Structured concurrency |
| Common applications | Backend, cloud, infrastructure | Systems, embedded, performance-critical software | iOS, macOS, Apple-platform apps |

These languages are not direct replacements for one another. Their design goals overlap, but their strengths differ.

---

# 2. Go (Golang)

## 2.1 What is Go?

Go is a statically typed, compiled programming language designed at Google.

It was created to make software development easier for large engineering teams working on complex systems.

Its main design priorities include:
- Simple syntax.
- Fast compilation.
- Built-in concurrency support.
- Strong standard library.
- Efficient networking.
- Maintainable code.

Go is particularly popular in backend engineering and cloud infrastructure.

## 2.2 Your first Go program

```go
package main

import "fmt"

func main() {
    message := "Hello, Go!"
    fmt.Println(message)
}
```

### Explanation

- `package main`: Declares an executable program package.
- `import "fmt"`: Imports formatting and printing functionality.
- `func main()`: Defines the program entry point.
- `:=`: Declares and initializes a variable using type inference.
- `fmt.Println()`: Prints output.

Go can infer the type of `message` as a string.

## 2.3 Variables and data types

```go
package main

import "fmt"

func main() {
    var age int = 21
    var price float64 = 99.50
    var name string = "Shrijit"
    var isStudent bool = true

    fmt.Println(age)
    fmt.Println(price)
    fmt.Println(name)
    fmt.Println(isStudent)
}
```

Go is statically typed.

This means variable types are established during compilation, even when the compiler infers them.

## 2.4 Conditions and loops

```go
package main

import "fmt"

func main() {
    number := 10

    if number > 0 {
        fmt.Println("Positive")
    } else {
        fmt.Println("Not positive")
    }

    for i := 1; i <= 5; i++ {
        fmt.Println(i)
    }
}
```

An interesting detail: Go uses `for` for traditional loops, condition-based loops and infinite loops. It does not have a separate `while` keyword.

## 2.5 Functions

```go
package main

import "fmt"

func add(a int, b int) int {
    return a + b
}

func main() {
    result := add(10, 20)
    fmt.Println(result)
}
```

Go functions can return multiple values.

```go
func divide(a float64, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }

    return a / b, nil
}
```

This is an important Go convention: errors are commonly returned as values and checked explicitly.

## 2.6 Concurrency: Goroutines

Concurrency allows a program to make progress on multiple tasks during overlapping periods.

Go provides goroutines, lightweight execution units managed by the Go runtime.

```go
package main

import (
    "fmt"
    "time"
)

func task() {
    fmt.Println("Background task running")
}

func main() {
    go task()

    time.Sleep(time.Second)
    fmt.Println("Main function finished")
}
```

The `go` keyword launches a goroutine.

The sleep is only used here to keep the demonstration simple. Production programs should coordinate tasks using proper synchronization mechanisms.

### Channels

Channels allow goroutines to communicate.

```go
package main

import "fmt"

func calculate(result chan int) {
    result <- 100
}

func main() {
    result := make(chan int)

    go calculate(result)

    value := <-result

    fmt.Println(value)
}
```

Here:
- `make(chan int)` creates an integer channel.
- `result <- 100` sends a value.
- `<-result` receives a value.

## 2.7 Where is Go used?

- Backend services.
- Cloud infrastructure.
- Container tooling.
- Distributed systems.
- Networking applications.
- Command-line tools.

Examples of well-known Go-based projects include Docker, Kubernetes and Prometheus.

---

# 3. Rust

## 3.1 What is Rust?

Rust is a systems programming language designed around performance, memory safety and concurrency.

Its defining feature is its ownership system.

Unlike Go, Rust does not use a traditional garbage collector.

Instead, its compiler enforces rules governing ownership, borrowing and lifetimes.

This allows Rust to provide memory safety without requiring a garbage collector.

## 3.2 Your first Rust program

```rust
fn main() {
    let message = "Hello, Rust!";
    println!("{}", message);
}
```

### Explanation

- `fn main()`: Program entry point.
- `let`: Declares a variable.
- `println!`: A macro that prints formatted output.
- `{}`: A formatting placeholder.

Rust variables are immutable by default.

```rust
let age = 21;
```

To allow modification:

```rust
let mut age = 21;

age = 22;
```

This encourages developers to make data modification explicit.

## 3.3 Data types

```rust
fn main() {
    let age: i32 = 21;
    let price: f64 = 99.50;
    let name: &str = "Shrijit";
    let is_student: bool = true;

    println!("{}", age);
    println!("{}", price);
    println!("{}", name);
    println!("{}", is_student);
}
```

Rust supports explicit type annotations and type inference.

## 3.4 Conditions and loops

```rust
fn main() {
    let number = 10;

    if number > 0 {
        println!("Positive");
    } else {
        println!("Not positive");
    }

    for i in 1..=5 {
        println!("{}", i);
    }
}
```

The range `1..=5` includes both 1 and 5.

## 3.5 Functions

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let result = add(10, 20);

    println!("{}", result);
}
```

Notice something interesting:

Rust functions can return an expression without explicitly writing `return`, provided the expression is the final expression in the function.

The final expression does not have a semicolon.

## 3.6 Ownership: The defining feature of Rust

Ownership is one of Rust's most important concepts.

Every value has an owner.

When the owner goes out of scope, Rust automatically releases resources associated with that value.

Consider:

```rust
fn main() {
    let first = String::from("Hello");

    let second = first;

    println!("{}", second);
}
```

What happened?

The ownership of the `String` moved from `first` to `second`.

After the move, `first` cannot be used.

This prevents multiple owners from accidentally managing the same resource in unsafe ways.

### Borrowing

Rust allows a function to access data without taking ownership.

```rust
fn display(message: &String) {
    println!("{}", message);
}

fn main() {
    let text = String::from("Learning Rust");

    display(&text);

    println!("{}", text);
}
```

`&String` represents a reference to a String.

The function borrows the value rather than taking ownership.

### Mutable borrowing

```rust
fn change_value(number: &mut i32) {
    *number += 10;
}

fn main() {
    let mut value = 20;

    change_value(&mut value);

    println!("{}", value);
}
```

The `&mut` syntax creates a mutable reference.

Rust enforces borrowing rules to prevent many memory and data-race errors.

## 3.7 Error handling with Result

Rust commonly uses `Result` to represent operations that may succeed or fail.

```rust
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        return Err(String::from("Cannot divide by zero"));
    }

    Ok(a / b)
}

fn main() {
    match divide(20.0, 5.0) {
        Ok(value) => println!("Result: {}", value),
        Err(error) => println!("Error: {}", error),
    }
}
```

- `Ok(value)` represents success.
- `Err(error)` represents failure.
- `match` handles the possible outcomes.

## 3.8 Where is Rust used?

- Operating systems.
- Embedded systems.
- Command-line tools.
- WebAssembly.
- Security-sensitive software.
- Performance-critical applications.
- Networking infrastructure.

Rust is particularly useful when performance and memory safety are both important.

---

# 4. Swift

## 4.1 What is Swift?

Swift is a modern, statically typed programming language developed by Apple.

It was designed to make application development safer, more readable and more expressive.

Its major application areas include:
- iOS applications.
- macOS applications.
- iPadOS applications.
- watchOS applications.
- tvOS applications.
- Server-side applications.

Swift is especially important in Apple's software ecosystem.

## 4.2 Your first Swift program

```swift
let message = "Hello, Swift!"

print(message)
```

Swift uses `let` for constants and `var` for variables.

```swift
let age = 21
var score = 80

score = 95

print(age)
print(score)
```

The type of a variable can be inferred from its assigned value.

## 4.3 Data types

```swift
let age: Int = 21
let price: Double = 99.50
let name: String = "Shrijit"
let isStudent: Bool = true

print(age)
print(price)
print(name)
print(isStudent)
```

## 4.4 Conditions and loops

```swift
let number = 10

if number > 0 {
    print("Positive")
} else {
    print("Not positive")
}

for i in 1...5 {
    print(i)
}
```

Swift uses `1...5` for a closed range that includes both endpoints.

It also supports `1..<5` for a half-open range that excludes the upper endpoint.

## 4.5 Functions

```swift
func add(a: Int, b: Int) -> Int {
    return a + b
}

let result = add(a: 10, b: 20)

print(result)
```

Swift supports named parameters, which can make function calls easier to understand.

## 4.6 Optionals

One important Swift feature is the Optional type.

An Optional represents a value that may exist or may be absent.

```swift
var username: String? = "Shrijit"

print(username!)
```

The `!` operator force-unwraps an Optional. It can cause a runtime crash if the value is `nil`, so it should not be used carelessly.

A safer approach is optional binding:

```swift
var username: String? = "Shrijit"

if let name = username {
    print("Welcome, \(name)")
} else {
    print("Username is unavailable")
}
```

Swift's Optional system helps developers handle missing values explicitly.

## 4.7 Structures

Swift uses structures extensively to model data.

```swift
struct Student {
    var name: String
    var age: Int

    func introduce() {
        print("My name is \(name)")
    }
}

let student = Student(name: "Alex", age: 21)

student.introduce()
```

Structures in Swift are value types.

This means assigning a structure to another variable generally copies its value rather than sharing a reference to the same instance.

## 4.8 Where is Swift used?

- iPhone applications.
- Mac applications.
- Apple Watch applications.
- iPad applications.
- Apple ecosystem software.
- Some server-side applications.

SwiftUI is Apple's declarative framework for building user interfaces using Swift.

---

# 5. Comparing the Three Languages Through One Problem

Let's implement the same problem in all three languages.

**Problem:** Find the largest number in a collection.

### Go

```go
package main

import "fmt"

func largest(numbers []int) int {
    max := numbers[0]

    for _, number := range numbers {
        if number > max {
            max = number
        }
    }

    return max
}

func main() {
    numbers := []int{10, 40, 20, 80, 30}

    fmt.Println(largest(numbers))
}
```

### Rust

```rust
fn largest(numbers: &[i32]) -> Option<i32> {
    let mut max = *numbers.first()?;

    for &number in numbers {
        if number > max {
            max = number;
        }
    }

    Some(max)
}

fn main() {
    let numbers = vec![10, 40, 20, 80, 30];

    println!("{:?}", largest(&numbers));
}
```

### Swift

```swift
func largest(numbers: [Int]) -> Int? {
    guard var max = numbers.first else {
        return nil
    }

    for number in numbers {
        if number > max {
            max = number
        }
    }

    return max
}

let numbers = [10, 40, 20, 80, 30]

print(largest(numbers) ?? -1)
```

All three solutions implement the same algorithm.

Time complexity: O(n).

The differences lie in:
- Collection types.
- Syntax.
- Handling empty collections.
- Return types.
- Language-specific safety mechanisms.

Notice that Rust and Swift explicitly represent the possibility of an empty collection. The Go example assumes a non-empty collection, so a production implementation should also handle that case.

---

# 6. Memory Management: Three Different Philosophies

Memory management is one of the biggest differences between these languages.

| Language | Memory management |
|---|---|
| Go | Garbage collector |
| Rust | Ownership and borrowing, with deterministic resource cleanup |
| Swift | Automatic Reference Counting (ARC) |

### Go: Garbage Collection

Go's runtime automatically identifies objects that are no longer reachable and reclaims their memory.

Developers do not normally need to manually free memory.

### Rust: Ownership

Rust uses compile-time ownership and borrowing rules.

It does not need a traditional garbage collector to manage ordinary memory allocation and cleanup.

### Swift: ARC

Swift uses reference counting for class instances.

When strong references to an object disappear, ARC can release it.

Developers must understand reference cycles, particularly strong reference cycles involving closures and class instances.

**Important:** All three languages aim to make memory management safer, but they achieve this through different mechanisms.

---

# 7. Which Language Should You Learn?

There is no universally best language.

Choose according to the engineering problems you want to solve.

| Goal | Recommended language |
|---|---|
| Backend development | Go |
| Cloud infrastructure | Go |
| Distributed systems | Go |
| Systems programming | Rust |
| Memory-safe low-level software | Rust |
| Performance-critical applications | Rust |
| iOS development | Swift |
| macOS development | Swift |
| Apple ecosystem applications | Swift |

### My suggested learning order

1. **Go:** Understand clean backend development, networking and concurrency.
2. **Rust:** Explore memory, ownership, borrowing and systems engineering.
3. **Swift:** Understand modern application development and type-safe UI programming.

You do not need to master all three simultaneously. Build a small project with one language before moving to the next.

---

# 8. Installation and Development Tools

| Language | Compiler / Toolchain | Editor |
|---|---|---|
| Go | Go toolchain | VS Code |
| Rust | Rustup, rustc, Cargo | VS Code |
| Swift | Swift toolchain | Xcode on macOS, compatible editors elsewhere |

Official websites:

- Go: https://go.dev/
- Rust: https://www.rust-lang.org/
- Swift: https://www.swift.org/

### Go commands

```bash
go version
go run main.go
go build
```

### Rust commands

```bash
rustc --version
cargo new my_project
cd my_project
cargo run
cargo build
```

### Swift commands

```bash
swift --version
swift main.swift
```

On Windows, Go and Rust have straightforward native toolchains. Swift also has Windows support, but its tooling and Apple-platform development experience differ from macOS. Building and testing iOS applications normally requires macOS and Xcode.

---

# 9. Practical Challenges

Try these exercises in each language.

### Beginner

1. Print numbers from 1 to 100.
2. Check whether a number is even or odd.
3. Calculate the factorial of a number.
4. Find the largest and smallest values in a collection.
5. Reverse a string.

### Intermediate

1. Implement a second-largest distinct number algorithm.
2. Build a student record management system.
3. Implement a simple calculator.
4. Read data from a file.
5. Handle invalid input and errors.

### Advanced

1. Build a REST API.
2. Create a concurrent task-processing program.
3. Implement a basic file search utility.
4. Build a small database-backed application.
5. Benchmark different implementations of the same algorithm.

For Rust, pay particular attention to ownership and borrowing.

For Go, explore goroutines, channels and interfaces.

For Swift, explore optionals, structures, protocols and SwiftUI.

---

# 10. Final Engineering Perspective

Go, Rust and Swift demonstrate that programming language design involves trade-offs.

- Go prioritises simplicity and practical concurrency.
- Rust prioritises memory safety without a traditional garbage collector.
- Swift prioritises safe, expressive programming for modern applications.

Learning these languages is not about collecting more syntax.

It is about understanding how different engineering philosophies solve different classes of problems.

**The real objective is not to become someone who knows three programming languages. It is to become an engineer who can choose the right tool, understand its trade-offs and build reliable software with it.**
