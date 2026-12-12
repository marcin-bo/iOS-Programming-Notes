# Initializers in Swift

> Target: Swift 6.4+ (Xcode 27). Behaviour changes are tagged **(6.4)**.

# Table of Contents

1. [Basics](#basics)
2. [Structs and Enums](#structs_and_enums)
    1. [Memberwise Initializer](#memberwise_init)
    2. [Delegating Initializers](#delegating_init)
3. [Classes](#classes)
    1. [Two-Phase Initialization](#two_phase)
    2. [Designated Initializers](#designated_init)
    3. [Convenience Initializers](#convenience_init)
    4. [Inheritance of Initializers](#inheritance)
    5. [Required Initializers](#required_init)
4. [Any Type](#any_type)
    1. [Failable Initializers](#failable_init)
    2. [Throwing Initializers](#throwing_init)
5. [Actors](#actors)
6. [Common Mistakes](#mistakes)
7. [References](#references)

# Basics <a name="basics"></a>

- Every stored property must have a value before an initializer finishes.
- Initializers don't return a value and are always named `init`.
- For classes, initialization runs in two phases. See [Two-Phase Initialization](#two_phase).

# Structs and Enums <a name="structs_and_enums"></a>

## Memberwise Initializer <a name="memberwise_init"></a>

### What it is

- A compiler-synthesized initializer for a struct.
- Its access level is the most restrictive of its stored properties, capped at `internal`.
    - Before **(Swift 6.4)**, one `private` property with a default value made the initializer `private`.
    - **(Swift 6.4)** Private properties that have an initial value are left out of the memberwise initializer instead (SE-0502).

```swift
struct Post {
    var title: String
    var body: String
    private var id = UUID()   // (6.4) excluded; before 6.4 this made init private
}
let post = Post(title: "Hi", body: "...")   // init(title:body:)
```

### When we get one

- The struct declares **no** initializer in its body.
    - Workaround: put a custom initializer in an **extension**. The memberwise initializer is kept.
- Stored properties are included as follows:

| Property                                        | In memberwise init?                                                  |
| ----------------------------------------------- | -------------------------------------------------------------------- |
| `var x: T`                                      | Yes, required parameter                                              |
| `var x: T = value`                              | Yes, defaulted parameter                                             |
| `let x: T`                                      | Yes, required parameter                                              |
| `let x: T = value`                              | **No**, cannot be changed by the initializer                         |
| `private`/`fileprivate` (see access note above) | Affects access level<br>**(Swift 6.4)** excluded if it has a default |
| Computed property                               | No, not stored                                                       |
| Property wrapper (e.g. `@State var x = 0`)      | Included, with the wrapper's default as its default                  |

```swift
struct User {
    var name: String
    var age: Int = 0      // Defaulted parameter
    let id = UUID()       // Excluded
}
let u = User(name: "Ana") // init(name:age:)
```

## Delegating Initializers <a name="delegating_init"></a>

- Structs and enums have no designated or convenience initializers and no inheritance.
- A custom initializer that calls `self.init(...)` is a delegating initializer.

```swift
struct Point {
    var x, y: Double
    init(x: Double, y: Double) { self.x = x; self.y = y }
    init() { self.init(x: 0, y: 0) } // Delegating
}
```

# Classes <a name="classes"></a>

## Two-Phase Initialization <a name="two_phase"></a>

A class initializer runs in two phases.

**Phase 1: set mine, call up**
1. Set every stored property this class declares.
2. If there's a superclass, call one of its designated initializers. Swift may do this for you (see Case 2 below).

**Phase 2: use `self`**
- Once phase 1 is complete for the whole chain, `self` is fully usable. You can call methods and read properties.

**Case 1: root class (no superclass)**
- Phase 1 is only step 1. There's no `super.init` call.

```swift
class Root {
    let id: Int
    init(id: Int) {
        self.id = id // Phase 1 done; phase 2 starts
    }
}
```

**Case 2: superclass has a no-argument designated initializer**
- Swift inserts `super.init()` for you at the end of phase 1, so you can leave it out.

```swift
class Base {
    init() {}
}

class Child: Base {
    let x: Int
    init(x: Int) {
        self.x = x // Step 1: own properties
        // super.init() is inserted here automatically
    }
}
```

**Case 3: superclass has no no-argument designated initializer**
- Swift can't choose an initializer for you, so you must write `super.init(...)` after setting your own properties.

```swift
class Parent {
    let id: Int
    init(id: Int) { self.id = id }
}

class Child: Parent {
    let name: String
    init(name: String) {
        self.name = name   // Step 1: own properties
        super.init(id: 0)  // Step 2: call up
        print(self.name)   // Phase 2: self is usable
    }
}
```

If you leave out `super.init(id:)` in Case 3, the compiler reports an error.

Calling a method or passing `self` before phase 2 is an error.

## Designated Initializers <a name="designated_init"></a>

**Memorize:** *A designated initializer owns its properties and delegates up.*

**What it does**
- Declared with plain `init(...)`, with no extra keyword.
- Sets every stored property the class introduces.
- Calls a designated initializer of its superclass `super.init`, if it has one.

**Calling `super.init`**
- If the superclass has a no-argument designated initializer, Swift calls it for you.
- Otherwise, you write `super.init(...)` yourself.

**Rules**

| It can                                          | It cannot                                                        |
| ----------------------------------------------- | ---------------------------------------------------------------- |
| Set its own properties before `super.init`      | Call a convenience initializer (its own class or the superclass) |
| Call a designated initializer of its superclass | Call another initializer in its own class                        |

```swift
class Vehicle {
    let wheels: Int
    init(wheels: Int) { self.wheels = wheels } // Designated, root class
}

class Car: Vehicle {
    let brand: String
    init(brand: String) {                      // Designated
        self.brand = brand                     // Owns its property
        super.init(wheels: 4)                  // Delegates up
    }
}
```

## Convenience Initializers <a name="convenience_init"></a>

**Memorize:** *A convenience initializer delegates sideways and ends at a designated initializer.*

**What it does**
- Declared with `convenience init(...)`.
- Offers another way to create an instance, usually with preset arguments.
- Doesn't set up the object itself. It hands off to another initializer in the same class.

**Rules**

| It can | It cannot |
|---|---|
| Call another initializer in the same class (designated or convenience) | Call `super.init` directly |
| | Skip the chain: it must eventually reach a designated initializer |

```swift
class Car: Vehicle {
    let brand: String
    init(brand: String) {
        self.brand = brand
        super.init(wheels: 4) // Designated
    }

    convenience init() {
        self.init(brand: "Generic") // Sideways, to a designated one
    }
}

let car = Car() // Runs convenience init(), then designated init(brand:)
```

**Quick check:** designated initializers go *up*, convenience initializers go *sideways*. If you're tempted to call `super.init` from a convenience initializer, use a designated one instead.
## Inheritance of Initializers <a name="inheritance"></a>

- A subclass inherits its superclass's designated initializers only if it **defines none of its own**.
- A subclass that provides an implementation of **all** its superclass's designated initializers also inherits its convenience initializers.
- A subclass that defines its own designated initializer loses the inherited ones, so check that the remaining set is what you intend.

## Required Initializers <a name="required_init"></a>

- **What it is:** an initializer every subclass must provide, directly or by inheriting one.
- **Why:** it guarantees the initializer exists on every subclass, so generic code and factories can call `T()` or `T(...)` safely.
- **Declaration:** `required init(...)`. Subclasses that implement it must repeat `required`.
- A subclass doesn't need its own implementation if it inherits a matching initializer.

```swift
class Shape {
    required init() {}
}
class Circle: Shape {
    required init() { super.init() } // Must repeat `required`
}

func make<T: Shape>(_: T.Type) -> T { T() } // Works for every subclass
```

# Any Type <a name="any_type"></a>

## Failable Initializers <a name="failable_init"></a>

- **What it is:** an initializer that can return `nil` when setup fails. It produces an optional instance.
- **Declaration:** `init?(...)`. Works on classes, structs, and enums.
- **Can** `return nil` before all properties are set, in classes and structs.
- Use it for validation, not for reporting *why* setup failed. For that, use a throwing initializer.

```swift
struct Port {
    let number: Int
    init?(number: Int) {
        guard (0...65535).contains(number) else { return nil }
        self.number = number
    }
}
let p = Port(number: 80_000) // nil
```

## Throwing Initializers <a name="throwing_init"></a>

- **Declaration:** `init(...) throws` or `init?(...) throws`.
- Use when the caller needs the reason for failure.

```swift
enum PortError: Error { case outOfRange(Int) }

struct Port {
    let number: Int
    init(number: Int) throws {
        guard (0...65535).contains(number) else { throw PortError.outOfRange(number) }
        self.number = number
    }
}
```

# Actors <a name="actors"></a>

## Actor Initializers <a name="actor_init"></a>

| Initializer                                | Isolated to the actor?                     | Caller needs `await`?                                                                                                               |
| ------------------------------------------ | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `init()` (synchronous, actor)              | No                                         | No                                                                                                                                  |
| `init() async` (actor)                     | Yes, once all stored properties are set    | Yes                                                                                                                                 |
| `nonisolated init() async` (actor)         | No, so no hop onto the actor               | Yes                                                                                                                                 |
| `init()` on a `@MainActor` class or struct | Yes, isolated to the main actor by default | From main-actor code, no. <br>From other contexts, it's an error unless the caller uses `await` or the initializer is `nonisolated` |

**Rules to remember**

1. **Sync = not isolated, no `await`.** Creating the actor is like creating a plain object. The body can set stored properties, but it can't call isolated methods on `self`.
2. **Async = isolated after setup.** Set every stored property first. After that, the body runs on the actor and can call isolated methods on `self`. Callers use `await`.
3. **Set first, then use `self`.** Until all stored properties are set, use `self` only to set them. In a synchronous initializer, using `self` for anything else also ends your access to its stored properties from that point on.
4. **`nonisolated` depends on the kind of initializer.**
    - On a synchronous actor initializer, it's redundant, and the compiler reports it as an error in Swift 6. Leave it off.
    - On `init() async`, it stops the hop onto the actor after setup. The body follows the same rules as a synchronous initializer: it can set stored properties, and it can't use isolated state.
    - On `@MainActor` classes and structs, initializers are isolated by default. Marking one `nonisolated` lets it be created from any context, as long as its body doesn't use isolated state.

# Common Mistakes <a name="mistakes"></a>

**Structs and enums**
- Relying on the memberwise initializer's access level without checking the properties' access levels (see the 6.4 note above).
- Using `let x = value` and expecting to pass `x` through the memberwise initializer. It's excluded.

**Classes**
- Calling a method on `self` before all stored properties are set. This is a compile error in phase 1.
- Assuming a subclass always inherits initializers. It doesn't if it defines any designated initializer.
- Forgetting `required` on subclass implementations of a `required` initializer.

**Any type**
- Expecting `init?` to explain *why* it failed. Use `throws` instead.

**Actors**
- Calling isolated methods on `self` from an actor initializer before initialization finishes.

# References <a name="references"></a>

- [Swift Book: Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/)
- [SE-0327: Swift's actor initialization rules](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0327-actor-initializers.md)
- [SE-0242: Synthesize default values for the memberwise initializer](https://github.com/apple/swift-evolution/blob/main/proposals/0242-default-values-memberwise.md)
- [SE-0502: Exclude private initialized properties from memberwise initializer](https://forums.swift.org/t/accepted-with-modifications-se-0502-exclude-private-initialized-properties-from-memberwise-initializer/84565)
- [What Is a Memberwise Initializer](https://cocoacasts.com/swift-fundamentals-what-is-a-memberwise-initializer)
- [When can a struct's memberwise initializer be used?](https://www.swiftbysundell.com/tips/when-can-memberwise-initializers-be-used/)