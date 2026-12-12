# Method Dispatch in Swift

**Method dispatch** = the step that decides *which implementation runs* when a method is called.

## TLDR: The 3 Types

| Type | How the call finds the code | Speed | Overridable at runtime? |
|---|---|---|---|
| **Static** | Address known at compile time | 🟢 Fastest | ❌ No |
| **Table** | Looked up in a vtable or witness table | 🟡 Medium | ✅ Via subclass |
| **Message** | Looked up by name via `objc_msgSend` | 🔴 Slowest | ✅ Yes (e.g. swizzling) |

## 1. Static Dispatch (Direct) 🟢
- **One-liner:** The compiler knows the exact address, so the call jumps straight there.
- **Applies to:**
	- **Value types** (`struct`, `enum`)
	- **Extension members** (non-`@objc`, non-`dynamic`)
	- **`final`** classes and members
	- **`static`** members
	- **`private` / `fileprivate`** members, when nothing overrides them

## 2. Table Dispatch (Dynamic) 🟡

- **One-liner:** Look up the function pointer at runtime through a table.

- **Two kinds of table:**
	- **vtable** → one per **class**. Subclasses copy the parent's table, then replace overridden entries and append new ones.
	- **Witness table** → one per **protocol conformance** (e.g. `English: Greeter`). Maps each requirement to the concrete function for that type.
		- A protocol-typed value carries its witness table. Unspecialized generic code receives it as a hidden argument.

- **Applies to:**
	- **Non-`final` class members** in the class body (unless `@objc dynamic`)
	- **Protocol requirements**, when called through a protocol type or generic constraint

## 3. Message Dispatch 🔴

- **One-liner:** Resolve the method by name at runtime via the Objective-C runtime.

- **Applies to:**
	- **`@objc dynamic`** members (both keywords together)
	- **`@objc` methods declared in a class extension** (no `dynamic` needed, because extensions cannot add vtable entries)

- **Only on:** Apple platforms (needs Objective-C interop).

> ⚠️ **Trap:** `@objc` **alone** in a class body does **NOT** mean message dispatch. It generates an Objective-C thunk so Objective-C callers can reach the method, but Swift callers still use the vtable. Only `@objc dynamic` makes Swift callers use `objc_msgSend`.

> ⚠️ **Trap:** plain `dynamic` (no `@objc`) is **not** message dispatch. It is Swift's own dynamic replacement (`@_dynamicReplacement(for:)`), which swaps function pointers and never calls `objc_msgSend`.

## Dispatch Depends on the Call Site

The same method can dispatch differently based on the **static type at the call site**:

```swift
protocol Greeter { func greet() }
struct English: Greeter { func greet() { print("Hello") } }

let concrete = English()
concrete.greet()          // ✅ Static: compiler knows the type

let existential: any Greeter = English()
existential.greet()       // 🟡 Witness table: called through the protocol existential
```

> **Style:** write `any Greeter`. Since Swift 5.6, `any` marks a value as an existential, which is the case that uses the witness table. Bare `Greeter` as a type still compiles outside strict `ExistentialAny` mode, but it is being phased out.

> **Rule:** Generic code uses the witness table too, **unless** the optimizer specializes it for a concrete type.

## Declaration Context Cheat Sheet

| Declaration                                                       | Initial declaration                                | In an extension                               |
| ----------------------------------------------------------------- | -------------------------------------------------- | --------------------------------------------- |
| **Global function** (top level)                                   | 🟢 Static                                          | –                                             |
| **`static` member** (any type)                                    | 🟢 Static                                          | 🟢 Static                                     |
| **Struct / enum**                                                 | 🟢 Static                                          | 🟢 Static                                     |
| **`final` class** member                                          | 🟢 Static                                          | 🟢 Static                                     |
| **Actor** member                                                  | 🟢 Static (see [Actors](#actors))                  | 🟢 Static (see [Actors](#actors))             |
| **Protocol requirement**                                          | 🟡 Table (witness table)                           | – (requirements can't be added in extensions) |
| **Protocol extension**: new method (not declared in the protocol) | –<br>                                              | 🟢 Static                                     |
| **Protocol extension**: default implementation of a requirement   | –                                                  | 🟡 Table (witness table) ⚠️                   |
| **Non-final class**, plain member                                 | 🟡 Table                                           | 🟢 Static                                     |
| **Non-`final` class**, `class` member                             | 🟡 Table (vtable)                                  | 🟢 Static                                     |
| **Non-final class**, `@objc` only                                 | 🟡 Table (Swift calls; an ObjC thunk is generated) | 🔴 Message                                    |
| **Non-final class**, `@objc dynamic`                              | 🔴 Message                                         | 🔴 Message                                    |
| **Non-final class**, `dynamic` only (no `@objc`)                  | 🟡 Swift dynamic replacement (not `objc_msgSend`)  | 🟡 Swift dynamic replacement                  |
| **`NSObject` subclass**, plain member                             | 🟡 Table (vtable)                                  | 🟢 Static                                     |
| **`NSObject` subclass**, `@objc dynamic` member                   | 🔴 Message                                         | 🔴 Message                                    |
| **`NSObject` subclass**, `dynamic` alone                          | 🔴 Message (implicitly `@objc`)                    | 🔴 Message (implicitly `@objc`)               |
| **Override of an ObjC method** (e.g. `viewDidLoad`)               | 🔴 Message (both Swift & ObjC calls)               | – (cannot override in extensions)             |

> ⚠️ **Most surprising row:** a protocol-extension default for a requirement is **witness table**, even though it is written in an extension.

### Protocol extension: the two cases

- **New method (not declared in the protocol):** the extension adds a method the protocol doesn't require. It is **static**, and conforming types **cannot override it** from their own code. Calls through `any P` use the extension version, even if the conforming type has a method with the same name.
- **Default implementation of a requirement:** the protocol declares `f()`, and the extension provides a body for it. Calls go through the **witness table**, so a conforming type that implements `f()` itself gets its own version.

```swift
protocol P {
    func required()            // requirement
}
extension P {
    func required() { print("default") }   // default for a requirement → witness table
    func helper() { print("new") }          // new method → static, not overridable
}
```

## Actors

**One-liner:** Actors are dispatched statically. The only extra cost on calls from outside is the `await` hop, which comes from isolation, not from dispatch.

- **No subclassing** → no vtable. Actors are effectively `final`.
- **Isolated methods** called from outside → **static call + `await` hop**. The call is queued on the actor's executor, and the caller may suspend.
- **`nonisolated` methods** → static, **no hop**.
- **Protocol conformance** → calls through a protocol type use the **witness table**, as for any other type.

> **Remember:** Actors change *when* a call runs (isolation), not *how* it is found (dispatch).

## Keywords That Change Dispatch

| Keyword                       | Effect                                 | Target dispatch                                                                              |
| ----------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------- |
| **`final`**                   | Nothing can override it                | 🟢 Static                                                                                    |
| **`static`**                  | Not overridable                        | 🟢 Static                                                                                    |
| **`class`**                   | Overridable in non-`final` classes     | 🟡 Table                                                                                     |
| **`private` / `fileprivate`** | Can't be overridden from other files   | 🟢 Static if nothing in the file overrides it; otherwise 🟡 Table                            |
| **`internal`** (default)      | Overridable within the module          | 🟢 Static with **Whole Module Optimization** if nothing overrides it; <br>otherwise 🟡 Table |
| **`@objc`**                   | Exposes the member to the ObjC runtime | 🟡 Table for class body<br>🔴 Message in an extension                                        |
| **`@objc dynamic`**           | Forces message dispatch                | 🔴 Message                                                                                   |
| **`dynamic`** (alone)         | Enables Swift dynamic replacement      | Dynamic replacement (function-pointer swap, not one of the three types)                      |

## Performance Tips

1. **Use `final`** when a class or member is not meant to be overridden.
2. **Use `private` / `fileprivate`** for file-local helpers.
3. **Keep Whole Module Optimization on** in release builds.
4. **Avoid `@objc dynamic`** unless you need KVO or swizzling.
5. **Prefer concrete types or specialized generics** over `any` existentials in hot paths.

## Examples

```swift
import Foundation

protocol Noisy {
    func makeNoise() -> Int              // 🟡 Table (witness table): requirement
}

extension Noisy {
    func makeNoise() -> Int { 0 }        // 🟡 Table (witness table): default for a requirement
    func isAnnoying() -> Bool { true }   // 🟢 Static: new method, not declared in the protocol
}

class Animal: Noisy {
    func makeNoise() -> Int { 1 }        // 🟡 Table (vtable) on Animal; 🟡 Table (witness table) via Noisy
    func isAnnoying() -> Bool { false }  // 🟡 Table (vtable): not an override of the extension method
    @objc func rest() { }                // 🟡 Table (vtable): ObjC thunk generated
    @objc dynamic func wake() { }        // 🔴 Message: objc_msgSend
    private func digest() { }            // 🟢 Static if nothing in the file overrides it
}

final class Fish: Noisy {
    func makeNoise() -> Int { 2 }        // 🟢 Static on Fish; 🟡 Table (witness table) via Noisy
}

extension Animal {
    func eat() { }                       // 🟢 Static: non-@objc extension member
    @objc func getWild() { }             // 🔴 Message: @objc in an extension
}

actor Counter {
    var count = 0
    func increment() { count += 1 }     // 🟢 Static: outside callers need await (isolation hop)
    nonisolated func label() -> String { "counter" }  // 🟢 Static: no hop
}

// Call sites
let a = Animal()
a.makeNoise()          // 🟡 Table (vtable) → 1
a.isAnnoying()         // 🟡 Table (vtable) → false

let n: any Noisy = a
n.makeNoise()          // 🟡 Table (witness table) → Animal.makeNoise → 1
n.isAnnoying()         // 🟢 Static → extension version → true

let f: any Noisy = Fish()
f.makeNoise()          // 🟡 Table (witness table) → Fish.makeNoise → 2

// Async context:
// let c = Counter()
// await c.increment()  // 🟢 Static + await hop
// c.label()            // 🟢 Static, no await
```
