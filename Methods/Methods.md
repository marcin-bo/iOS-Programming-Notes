# Methods in Swift

# Table Of Contents

1. [What's the Difference Between a Function and a Method?](#function_vs_method)
2. [Instance Methods and Type Methods](#arc)
    1. [Instance Methods](#instance_methods)
    2. [Type Methods  (`static` & `class`)](#type_methods)
	    1. [Type Method Keywords in Classes](#type_method_keywords)
3. [Methods Behavior Across Types ](#methods_behaviour)
4. [References](#references)

# What's the Difference Between a Function and a Method? <a name="function_vs_method"></a>

- **Function:** A self-contained, reusable block of code that performs a specific task. Functions can be placed in three scopes:
    - **Global scope:** Declared at the top level of a file (e.g., `print()`).
    - **Nested scope:** Declared inside the body of another function.
    - **Type scope (Method):** Declared inside a `class`, `struct`, `actor`, `enum`, `protocol` (as well as inside `extension` blocks for those types).
- **Method:** Any function declared inside a `class`, `struct`, `actor`, `enum`, `protocol`, or `extension`:
	- Every **method** is a function
	- Methods have an implicit `self` parameter referring to the instance or type, whereas global and nested functions do not.

# Instance Methods and Type Methods (`static` & `class`) <a name="function_vs_method"></a>

Let's consider the following example:

```swift
class Foo {
    init() {}
        
    func instanceMethod() {
        print("An instance method")
    }
    
    static func staticMethod() {
        print("A type method (static)")
    }
    
    class func classMethod() {
        print("A type method (class) that can be overridden in a subclass")
    }
}

let foo = Foo()
foo.instanceMethod()
Foo.staticMethod()
Foo.classMethod()
```

## Instance Methods <a name="instance_methods"></a>

- Called on an instance (`service.run()`).
- Cannot be called on a type.

## Type Methods <a name="type_methods"></a>

- Called directly on the type (`Service.version()`).
- Cannot be called on an instance.
- Defined with `static` or `class` keywords:
    - The `class` keyword is used in classes and actors when you want to override the method in a subclass.
    - The `static` keyword is used in enums and structs or in classes and actors when you do want to override the method in a subclass.

### Type Method Keywords in Classes <a name="type_method_keywords"></a>

- **`class func`:** 
	- Can be overridden in a subclass using `override class func` 
	- Can be overridden in a subclass using `override static func` to stop further overriding.
- **`static func`:** 
	- Implicitly `final`– cannot be overridden in a subclass (trying to use `override` will cause a compiler error).

```swift
class Service {
    class func configure() {
        print("Default service configuration")
    }
}

class CustomService: Service {
    // ✅ Allowed: Subclass overrides the parent's class method
    override class func configure() {
        print("Custom service configuration")
    }
}

class FinalService: Service {
    // ✅ Also allowed: Prevents any further subclasses from overriding it
    override static func configure() {
        print("Final service configuration")
    }
}
```

# Methods Behavior Across Types <a name="methods_behaviour"></a>

- **Value Types (`struct`, `enum`):** 
	- Require the `mutating` keyword on methods that modify `self` (e.g., changing a struct's properties or reassigning an enum's case).
- **Reference Types (`class`):** 
	- Modify properties freely without `mutating`.
	- Support `override` on instance methods.
- **Reference Types with Concurrency Isolation (`actor`):** 
	- Modify properties freely without `mutating`.
	- Do not support inheritance.
	- Isolate mutable state – requiring `await` for external calls unless marked `nonisolated`.

# References <a name="references"></a>
- [What Is the Difference Between Instance Methods and Type Methods in Swift](https://cocoacasts.com/swift-fundamentals-what-is-the-difference-between-instance-methods-and-type-methods-in-swift)
- [What Are Functions Types in Swift](https://cocoacasts.com/swift-fundamentals-what-are-functions-types-in-swift)
