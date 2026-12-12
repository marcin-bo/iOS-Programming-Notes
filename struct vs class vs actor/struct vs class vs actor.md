# `struct` vs `class` vs `actor`

## Table of Contents
1. [Comparison](#comparison)
2. [Structs](#structs)
3. [Classes](#classes)
4. [Actors](#actors)
5. [Decision guide](#decision-guide)

## Comparison<a name="comparison"></a>

|                        | Struct                                                                   | Class                                                                 | Actor                                                                          |
| ---------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Semantics              | Value                                                                    | Reference                                                             | Reference, isolated                                                            |
| Inheritance            | ❌                                                                        | ✅                                                                     | ❌                                                                              |
| Memberwise initializer | ✅                                                                        | ❌                                                                     | ❌                                                                              |
| `deinit`               | No (Yes for `~Copyable` structs)                                         | ✅                                                                     | ✅                                                                              |
| Storage                | Inline in its owner; <br>heap if captured or nested inside a heap object | Heap                                                                  | Heap                                                                           |
| Access from outside    | Direct                                                                   | Direct                                                                | Requires `await` across actors                                                 |
| Concurrency inside     | None; sharing is by copy                                                 | You must synchronize shared state                                     | Serialized - One task at a time; <br>suspended calls can interleave at `await` |
| Conforms to            | Any protocol                                                             | `AnyObject` (gives `Identifiable` an automatic `ObjectIdentifier` id) | `Actor` and `AnyObject`                                                        |
| Can form leaks         | Only through a strong reference held in a stored property or closure     | Through reference cycles                                              | Through reference cycles                                                       |
## Structs<a name="structs"></a>
- **Value semantics**: 
	- Assigning or passing one creates an independent copy.
- **Copy-on-write (COW)**:
	- Standard collections such as `Array` and `Dictionary` use **copy-on-write** internally, so copies are cheap until one is mutated. 
	- This is a property of those types, not automatic for your own structs.
- **Can form memory leaks**:
	- A struct can participate in a reference cycle if it holds a strong reference to a class instance, either directly as a stored property or through a closure.
	- Break such cycles with `weak` or `unowned`.
- **Not thread-safe by default**: 
	- A struct is not thread-safe by default. 
	- Copies are independent, but a `var` shared across threads is still a data race. 
	- Passing values across isolation boundaries requires `Sendable`.
- **Storage**: Why "Inline in its owner" + Compiler Choice is Best
	- In Swift, a struct doesn't have its own independent heap box by default; instead, its bytes live **inline** wherever it is stored:
		- **Local variable in a function:** Stored inline in the function's stack frame (or optimized straight into CPU registers if small).
		- **Stored property inside another struct:** Stored inline inside that outer struct's memory.
		- **Stored property inside a class or actor:** Stored inline inside that class/actor's heap allocation.
		- **Captured by an escaping closure, boxed in an existential (`any Protocol`), or grown too large:** Moved to a heap allocation (e.g., an existential container's heap buffer or closure capture context).

### Use structs when...<a name="use-structs"></a>
- You're modeling **data or values**, where equal values are interchangeable.
- You **don't need** identity (`===`), shared mutation, Objective-C interop, or inheritance.
- **Apple's guidance:** prefer structs and protocols by default.

## Classes<a name="classes"></a>
- **Reference types**:
	- Multiple owners can share one mutable instance.
- **Can form memory leaks:**
	- Through **reference cycles**. 
	- Break them with `[weak self]` or `unowned`.
- **Only class for:** inheritance, and Objective-C interop with `NSObject` subclasses (`@objc`).

### Use classes when...<a name="use-classes"></a>
- You need **identity** (`===`).
- **Multiple owners** must observe the same mutable instance.
- You need **inheritance** or **Objective-C interop**.
- Mark classes `final` unless you need subclassing. It helps the compiler optimize.

## Actors<a name="actors"></a>
- **Isolation:** an actor is a reference type that **isolates** its mutable state. Only one task runs actor-isolated code at a time.
- **`await` required:** calls from outside the actor must use `await`.
- **⚠️ Reentrancy:** while an async method is suspended at an `await`, other calls can run on the actor and change its state. Re-check state after every `await`.
- **`nonisolated`:** opts a member out of isolation. 
	- Callers use it **without `await`**, but it **cannot touch mutable actor state**. 
	- Use it for immutable or independent data.

```swift
actor Counter {
    var value = 0

    func increment() async {
        let old = value
        await Task.yield() // Other calls may run here
        value = old + 1    // `old` may be stale
    }
}
```

### Use actors when...<a name="use-actors"></a>
- **Several tasks** read and write the **same mutable state**.
- The work is **async** and the state is **not tied to the UI**.

### Don't use actors when...<a name="do-not-use-actors"></a>
- **Your state is UI-bound.** Use a **`@MainActor` class** instead.
	- SwiftUI views are main-actor isolated.
	- `@Observable` is the current approach for observable models.
	- ⚠️ **Annotate explicitly.** `@Observable` does **not** isolate to `@MainActor` on its own.

```swift
@MainActor
@Observable
final class ProfileModel {
    var name = ""
}
```

⚠️ **VERIFY** the claim that `@Observable` does not imply `@MainActor` against Apple's Observation documentation. The supporting evidence so far is a Developer Forums thread.

- **You only need a short, synchronous critical section.** A lock is cheaper, because every actor call is an async hop. `Mutex` is a good fit. ⚠️ **VERIFY** the availability (Synchronization module, Swift 6.0, iOS 18+) against Apple's documentation:

```swift
import Synchronization

final class Cache: Sendable {
    private let storage = Mutex<[String: Int]>([:])

    func set(_ key: String, _ value: Int) {
        storage.withLock { $0[key] = value }
    }
}
```

- **You need background work that feeds the UI.** Do the work in a separate actor that is not `@MainActor`, then hand results back to a `@MainActor` model.

## Decision guide<a name="decision-guide"></a>
1. **Modeling a value** (data, config, a result)? → **Struct**
2. **Need identity, shared mutation, or inheritance?** → **Class** (`final` unless you subclass)
3. **Shared mutable state used from concurrent tasks?** → **Actor**
4. **Shared UI-bound state?** → **`@MainActor` class**, typically `@Observable`
5. **Short synchronous critical section?** → **Lock or `Mutex`****


