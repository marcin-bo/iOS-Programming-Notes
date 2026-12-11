# Methods in Swift

# Table Of Contents

1. [What's the Difference Between a Function and a Method?](#function_vs_method)
2. [Instance Methods and Type Methods](#arc)
    1. [Instance Methods](#instance_methods)
    2. [Type Methods  (`static` & `class`)](#type_methods)
3. [References](#references)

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

# References <a name="references"></a>
- [What Is the Difference Between Instance Methods and Type Methods in Swift](https://cocoacasts.com/swift-fundamentals-what-is-the-difference-between-instance-methods-and-type-methods-in-swift)
- [What Are Functions Types in Swift](https://cocoacasts.com/swift-fundamentals-what-are-functions-types-in-swift)
