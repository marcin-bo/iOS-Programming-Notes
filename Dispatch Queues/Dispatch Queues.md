# Dispatch Queues

# Table of Contents

1. [TLDR - Types of Dispatch Queues](#tldr_1)
2. [TLDR - Dispatch Queues and Main Thread](#tldr_2)
3. [Dispatch Queues](#dispatch_queues)
	1. [The Main Queue](#dispatch_main_queue)
		1. [`DispatchQueue.main.sync`](#dispatch_main_queue_sync)
			1. [Risk of Deadlocks](#dispatch_main_queue_deadlocks)
			2. [When `DispatchQueue.main.sync` Makes Sense](#dispatch_main_queue_sync)
	2. [Global Concurrent Queues](#global_concurrent_queues)
	3. [Custom Queues](#custom_queues)
4. [Serial vs. Concurrent Queues](#serial_vs_concurrent)
5. [Examples](#examples)
    1. [Serial Queue Executing Task Asynchronously](#example_1)
    2. [Serial Queue Executing Task Synchronously](#example_2)
    3. [Serial Queue - Nested `.async` Calls](#example_3)
    4. [Concurrent Queue Executing Task Asynchronously](#example_4)
    5. [Concurrent Queue Executing Task Synchronously](#example_5)
6. [References](#references)

# TLDR - Types of Dispatch Queues <a name="tldr_1"></a>

```swift
// -- 1. Main Queue (serial) --
DispatchQueue.main.async { /* Main thread */ }

// -- 2. Global Queue (concurrent) --
DispatchQueue.global().async { }

DispatchQueue.global(qos: .userInteractive).async { }

// -- 3. Custom Queues (serial or concurrent) -- 
// Custom Queue (serial)
let serialQueue = DispatchQueue(label: "serialQueue")
serialQueue.async { /* ... */ }

// Custom Queue (concurrent)
let concurrentQueue = DispatchQueue(label: "concurrentQueue", attributes: .concurrent)
concurrentQueue.async { /* ... */ }
```

# TLDR - Dispatch Queues and Main Thread <a name="tldr_2"></a>

```swift
// -- 1. Main Queue --
DispatchQueue.main.async { /* Main thread */ }

// -- 2. Global Queue --
// Code called from Main Thread
// Main thread is forced to wait, so GCD runs the work directly on it to save resources
DispatchQueue.global().sync { /* Main thread */ }

// -- 3. Custom Queue --
// When explicitly point its target to the main queue
let customQueue = DispatchQueue(label: "customQueue", target: .main)
customQueue.async { /* Main thread */ }
```

# Dispatch Queues <a name="dispatch_queues"></a>
## The Main Queue <a name="dispatch_main_queue"></a>

- System provided.
- **Serial**.
- Use the Main Thread.
- UI is tied to the Main Thread, UI related operations must be performed on the Main Queue.
    - Why? To ensure thread safety and proper synchronization.
- Note: 
	- Main Queue **is bound** to Main Thread. 
	- Main Thread **is NOT bound** to Main Queue.
		- The main thread is not reserved _exclusively_ for tasks coming from `DispatchQueue.main`
		- Other queues can temporarily use the main thread to run their tasks

```swift
DispatchQueue.main.async { /* Main thread */ }
```

### `DispatchQueue.main.sync` <a name="dispatch_main_queue_sync"></a>

#### Risk of Deadlocks  <a name="dispatch_main_queue_deadlocks"></a>

Never call `DispatchQueue.main.sync` on Main Thread - it causes a deadlock.

```swift
class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        
        DispatchQueue.main.sync { /* */ } // Deadlock and crash.
    }
}
```

#### When `DispatchQueue.main.sync` Makes Sense <a name="dispatch_main_queue_sync"></a>

`DispatchQueue.main.sync` only makes sense:
- When you are on a background queue
- And must pause that background work to immediately read a value or state from the main thread before continuing.

**Example: Reading a UI Property from a Background Thread**  
- If a background task needs e.g. UIKit properties values mid-calculation, it can pause to grab it.
- UIKit properties (like a `UIView`'s frame, a `UILabel`'s text) must only be read on the main thread.

```swift
DispatchQueue.global().async {
    // Doing heavy background work...

    // Pause background thread to safely read UI state
    let currentText = DispatchQueue.main.sync {
        return self.titleLabel.text
    }

    // Continue background work using currentText
    self.process(text: currentText)
}
```

## Global Concurrent Queues <a name="global_concurrent_queues"></a>

- System provided.
- **Concurent**.
- Do not use Main Thread (with one exception).
    - However, the task may run in the main thread when you use sync in GCD.
        - When the system determines that there are no available threads to handle the task on the global queue.
        - When the task submitted to the global queue is very small and quick to execute.
        - To avoid that, use `DispatchQueue.global(qos: .background)`. This results in running the task on a background thread.
- Priorities are decided through QoS (4 main types, two special types):
    - **User-interactive** - UI updates, immediate results.
    - **User-initiated** - initiated by a user, when the user is waiting for results, data required for seamless user experience.
    - **Default** (special type of QoS) - falls between user-initiated and utility.
    - **Utility** - long running tasks, user is aware of the progress (there is a progress bar visible to the user).
    - **Background** - not visible to user, user is not aware of the task (prefetching, backup, maintenance).
    - **Unspecified** (special type of QoS) - the lowest priority.
- Optimally, use QoS level of utility or lower at least 90% of the time when user activity is not occurring.

```swift
DispatchQueue.global().async { }

DispatchQueue.global(qos: .userInteractive).async { }

// Code called from Main Thread
// Main thread is forced to wait, so GCD runs the work directly on it to save resources
DispatchQueue.global().sync { /* Main Thread */ }
```
    
## Custom Queues <a name="custom_queues"></a>

- **Serial or concurrent**.
- Parameters when creating a custom queue:
    - Attributes (a single attribute or an array):
        - `concurrent` - a concurrent queue, by default it;s a serial queue.
        - `initiallyInactive` - allows us to create inactive queues, we call to `activate()` to activate them.
    - Target queue
        - A queue that the custom queue will use behind the scenes.
        - The priority is inherited from its target queue.
        - By default default priority global queue is target queue.
        - Setting a target on an activated queue will compile but then throw an error in runtime. You can do it for `initiallyInactive` queue.
    - Auto Release Frequency
        - `inherit` - inherit from target queue, default behaviour.
        - `workItem` - individual auto release pool.
        - `never` - never setup an individual auto release pool.

```swift
// Initializers
DispatchQueue.init(label: "queueName")
DispatchQueue.init(label: "queueName", attributes: ...)
DispatchQueue.init(label: "queueName", qos: .., attributes: ..., autoReleaseFrequency: ..., target: ...)
```

```swift
// Setting target queue for initiallyInactive
let serialQueue = DispatchQueue(label: "serialQueue")
let concurrentQueue = DispatchQueue(label: "concurrentQueue", attributes: [.initiallyInactive, .concurrent])
concurrentQueue.setTarget(queue: serialQueue)
concurrentQueue.activate()
```

```swift
// Serial queue
let serialQueue = DispatchQueue(label: "serialQueue")
serialQueue.async { /* ... */ }

// Concurrent queue
let concurrentQueue = DispatchQueue(label: "concurrentQueue", attributes: .concurrent)
concurrentQueue.async { /* ... */ }

// Concurrent queue, but sync execution
// Although it's a concurrent queue, we explicitly specify the sync execution
let concurrentQueue = DispatchQueue(label: "concurrentQueue", attributes: .concurrent)
concurrentQueue.sync { print("started 1"); print("finished 1") } // 1
concurrentQueue.sync { print("started 2"); print("finished 2") } // 2

// The output:
// started 1
// finished 1
// started 2
// finished 2
```

# Serial vs. Concurrent Queues <a name="serial_vs_concurrent"></a>

- Every dispatch queue in GCD is FIFO when it comes to **starting** tasks
	- **Start order is guaranteed.** Tasks always begin executing in the exact order they were submitted to the queue. Task A always starts before Task B, and Task B always starts before Task C.
- They differ in whether they wait for tasks to **finish**.

|                           | Serial Dispatch Queue                                                   | Concurrent Dispatch Queue                                          |
| ------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Examples**              | - `DispatchQueue.main`<br>- Default custom queues                       | - `DispatchQueue.global()`<br>- `.concurrent` custom queues        |
| **Order tasks start**     | **Strictly FIFO**                                                       | **Strictly FIFO**                                                  |
| **How many run at once?** | **1**<br>- Waits for previous task to finish                            | **Multiple**<br>- Starts next task immediately on another thread   |
| **Order tasks finish**    | **Predictable** <br>- Strictly FIFO<br>- Completion order is guaranteed | **Unpredictable**<br>- Depends on task length & thread scheduling) |

# Examples <a name="examples"></a>

## Serial Queue Executing Task Asynchronously <a name="example_1"></a>

**Example:**
```swift
import Foundation
import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true

var value: Int = 20
let serialQueue = DispatchQueue(label: "serial")

func doAsyncTaskInSerialQueue() {
	for i in 1...3 {
		serialQueue.async {
			if Thread.isMainThread{
				print("task running in main thread")
			} else {
				print("task running in other thread")
			}
			let imageURL = URL(string: "https://upload.wikimedia.org/wikipedia/commons/0/07/Huge_ball_at_Vilnius_center.jpg")!
			let _ = try! Data(contentsOf: imageURL)
			print("\(i) finished downloading")
		}
    }
}

doAsyncTaskInSerialQueue()

serialQueue.async {
    for i in 0...3 {
        value = i
        print("\(value) ✴️")
    }
}

print("Last line in playground 🎉")
```

**Output:**
```
task running in other thread
Last line in playground 🎉
1 finished downloading
task running in other thread
2 finished downloading
task running in other thread
3 finished downloading
0 ✴️
1 ✴️
2 ✴️
3 ✴️
```

## Serial Queue Executing Task Synchronously <a name="example_2"></a>

**Example:**
```swift
import Foundation
import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true

var value: Int = 20
let serialQueue = DispatchQueue(label: "serial")

func doSyncTaskInSerialQueue() {
	for i in 1...3 {
		serialQueue.sync {
			if Thread.isMainThread{
				print("task running in main thread")
			} else {
				print("task running in other thread")
			}
			let imageURL = URL(string: "https://upload.wikimedia.org/wikipedia/commons/0/07/Huge_ball_at_Vilnius_center.jpg")!
			let _ = try! Data(contentsOf: imageURL)
			print("\(i) finished downloading")
		}
    }
}

doSyncTaskInSerialQueue()

serialQueue.async {
    for i in 0...3 {
        value = i
        print("\(value) ✴️")
    }
}

print("Last line in playground 🎉")
```

**Output:**
```
task running in main thread
1 finished downloading
task running in main thread
2 finished downloading
task running in main thread
3 finished downloading
Last line in playground 🎉
0 ✴️
1 ✴️
2 ✴️
3 ✴️
```

**Discussion:**
- Task may run in the main thread when you use sync in GCD. 
- Since the main queue needs to wait until the dispatched block completes, the main thread will be available to process blocks from queues other than the main queue. 
- Therefore there is a chance of the code executing on the background queue may actually be executing on the main thread since it’s serial queue, all are executed in the order they are added (FIFO).

## Serial Queue - Nested `.async` Calls <a name="example_3"></a>

```swift
serialQueue.async { 
  print("1") 
  serialQueue.async { 
    print("2") // Added to the BACK of the queue
  } 
  print("3") 
}

// Output: 1, 3, 2
```

Even though `"2"` appears before `"3"` in your code, calling `serialQueue.async` places `"2"` at the back of the line. 
Because the current block hasn't finished yet, `"3"` prints before `"2"` gets its turn.

## Concurrent Queue Executing Task Asynchronously <a name="example_4"></a>

**Example:**
```swift
import Foundation
import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true

var value: Int = 20
let concurrentQueue = DispatchQueue(label: "concurrent", attributes: .concurrent)

func doAsyncTaskInConcurrentQueue() {
	for i in 1...3 {
		concurrentQueue.async {
			if Thread.isMainThread{
				print("task running in main thread")
			} else {
				print("task running in other thread")
			}
			let imageURL = URL(string: "https://upload.wikimedia.org/wikipedia/commons/0/07/Huge_ball_at_Vilnius_center.jpg")!
			let _ = try! Data(contentsOf: imageURL)
			print("\(i) finished downloading")
		}
    }
}

doAsyncTaskInConcurrentQueue()

concurrentQueue.async {
    for i in 0...3 {
        value = i
        print("\(value) ✴️")
    }
}

print("Last line in playground 🎉")
```

**Output:**
```
task running in other thread
task running in other thread
task running in other thread
Last line in playground 🎉
0 ✴️
1 ✴️
2 ✴️
3 ✴️
2 finished downloading
1 finished downloading
3 finished downloading
```

**Discussion:**
- As in concurrent queue, task are processed in the order they are added to queue but with different threads attached to the queue. 
- They are not supposed to finish the task in the order they are added to the queue. 
- Order of task differs each time as threads are handled and assigned by the system. 
- All tasks get executed in parallel.

## Concurrent Queue Executing Task Synchronously <a name="example_5"></a>

**Example:**
```swift
import Foundation
import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true

var value: Int = 20
let concurrentQueue = DispatchQueue(label: "concurrent", attributes: .concurrent)

func doSyncTaskInConcurrentQueueQueue() {
    for i in 1...3 {
        concurrentQueue.sync {
			if Thread.isMainThread{
				print("task running in main thread")
			} else {
				print("task running in other thread")
			}
			let imageURL = URL(string: "https://upload.wikimedia.org/wikipedia/commons/0/07/Huge_ball_at_Vilnius_center.jpg")!
			let _ = try! Data(contentsOf: imageURL)
			print("\(i) finished downloading")
        }
    }
}

doSyncTaskInConcurrentQueueQueue()

concurrentQueue.async {
    for i in 1...3 {
        value = i
        print("\(value) ✴️")
    }
}

print("Last line in playground 🎉")
```

**Output:**
```
task running in main thread
1 finished downloading
task running in main thread
2 finished downloading
task running in main thread
3 finished downloading
1 ✴️
Last line in playground 🎉
2 ✴️
3 ✴️
```

**Discussion:**
- Task may run in the main thread when you use sync in GCD. 
- Since the main queue needs to wait until the dispatched block completes, the main thread will be available to process blocks from queues other than the main queue.
- There is a chance of the code executing on the background queue may actually be executing on the main thread. 
- Since its concurrent queue, tasks may not finish in the order they are added to the queue. 

# References <a name="references"></a>

- [Mastering Concurrency in iOS - Part 2 (Dispatch Queues, Quality of Service, Attributes) - iCode](https://www.youtube.com/watch?v=yH0RBTdNi3U)
- [Parallel Programming with Swift — Part 1/4](https://medium.com/swift-india/parallel-programming-with-swift-part-1-4-df7caac564ae)
