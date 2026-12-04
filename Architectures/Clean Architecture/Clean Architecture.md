# Clean Architecture

# Table of Contents
1. [Clean Architecture](#clean_architecture)
    1. [Dependency Direction](#dependency_direction)
    2. [Data Flow in Clean Architecture](#data_flow)
	    1. [Scenario 1: Presentation Layer → Domain Layer → Data Layer (Write / Request - User Action)](#data_flow_1)
	    2. [Scenario 2: Data Layer → Presentation Layer (Read / Response - State Update)](#data_flow_2)
	3. [Dependencies Between Layers](#dependencies_layers)
	4. [Example](#example)
2. [Layers](#layers)
    1. [Presentation Layer (User Interface)](#)
    2. [Domain Layer (Business Logic)](#layer2)
    3. [Data Layer (Data Access)](#layer3)
3. [References](#references)

# Clean Architecture <a name="clean_architecture"></a>

Clean Architecture contains 3 main layers:
1. **Domain Layer** (Business Logic).
	- Entities
	- Use Cases (or Interactors)
	- Repositories Interfaces
2. **Data Layer** (Data Access).
	- Repositories Implementations: API clients (Network), Persistence clients
3. **Presentation Layer** (User Interface).
	- E.g. for the MVVM = ViewModels + Views

## Dependency Direction <a name="dependency_direction"></a>

Lower-level layers, which are user interface and data access, should depend on the business logic layer.
- The Presentation Layer depends on the Domain Layer
- The Data Layer depends on the Domain Layer

<img src="https://raw.githubusercontent.com/kudoleh/iOS-Clean-Architecture-MVVM/refs/heads/master/README_FILES/CleanArchitectureDependencies.png" width="700" />

## Data Flow in Clean Architecture <a name="data_flow"></a>

Basic rule in Clean Architecture:
- **Data never flows directly between the UI Layer and the Data Layer**.
- **All communication passes through the Domain Layer** to enforce the **Dependency Rule**.

### Scenario 1: Presentation Layer → Domain Layer → Data Layer (Write / Request - User Action) <a name="data_flow_1"></a>

When a user triggers an action (e.g., clicking "Save" or opening a screen), the request travels inward to the core and then outward to external storage:
1. **Presentation Layer**:
	1. **UI (View)**:
		- Captures the user event.
		- Notifies the state holder (e.g., ViewModel, Presenter).
	2. **State Holder**: 
		- Maps UI input into a request model or primitive parameters.
		- Invokes a Use Case.
2. **Domain Layer**
	1. **Use Case**:
		- Executes business rules.
		- Calls a Repository Interface (Domain Layer).
3. **Data Layer**
	1. **Repository Implementation (Data Layer)**: 
		- Implements the Domain interface
		- Maps Domain entities into Data Transfer Objects (DTOs) or database entities.
		- Writes to a Data Source (API, local DB, cache).

**The transition from the Domain Layer (step 2) to the Data Layer (step 3):**
- Happens through **Dependency Inversion** and **Dependency Injection (DI)**.
	- The **Domain Layer** defines _what_ needs to be done via an interface (contract).
	- The **Data Layer** defines _how_ it is done by providing the concrete implementation that gets "plugged in" at runtime.

### Scenario 2:  Data Layer → Domain Layer → Presentation Layer (Read / Response - State Update) <a name="data_flow_2"></a>

When data is retrieved/updated (via a one-time response or reactive stream like Observable), it travels back up through the layers:
1. **Data Layer**
	1. **Data Source**: Fetches raw data (e.g., JSON from a REST API or a row from SQLite).
	2. **Repository Implementation**: Maps the raw DTO/database model into a clean Domain Entity and returns it through the Repository Interface.
2. **Domain Layer**
	1. **Use Case**: Applies any final business transformations or combines data from multiple repositories before passing the Domain Entity to the Presentation Layer.
3. **Presentation Layer**
	1. **State Holder** (Presentation Layer): Maps the Domain Entity into a UI State (e.g., Loading, Success, Error) formatted specifically for display.
	2. **UI (View)**: Observes the state changes and re-renders the screen.

## Dependencies Between Layers <a name="dependencies_layers"></a>

Dependencies between items from layers:
- **View keeps reference to ViewModel:** 
	- `BlogListView` holds `@State var viewModel: BlogListViewModel` to read the state and trigger actions.
- **ViewModel keeps reference to UI State and Use Case:** 
	- `BlogListViewModel` holds `var state: BlogListState` and `private let fetchPostsUseCase: FetchBlogPostsUseCase`.
- **Use Case keeps reference to Repository Interface:** 
	- `DefaultFetchBlogPostsUseCase` holds `private let repository: BlogRepository` (the protocol, never the concrete class).
- **Repository Implementation returns Entity:** 
	- `RemoteBlogRepository` fetches raw `BlogPostDTO` objects and maps them via `.toDomain()` before returning `[BlogPost]`.
- **Repository Interface returns Entity:** 
	- `protocol BlogRepository` declares `func fetchPosts() async throws -> [BlogPost]` (`BlogPost` is the Domain Entity).

## Example <a name="example"></a>

```swift
import Foundation

// ------------- 1. Domain Layer -------------

// MARK: - Domain Entity
struct BlogPost: Equatable {
    let title: String
    let text: String
}

// MARK: - Repository Interface
protocol BlogRepository {
    func fetchPosts() async throws -> [BlogPost]
}

// MARK: - Use Case
protocol FetchBlogPostsUseCase {
    func execute() async throws -> [BlogPost]
}

final class DefaultFetchBlogPostsUseCase: FetchBlogPostsUseCase {
    private let repository: BlogRepository
    
    init(repository: BlogRepository) {
        self.repository = repository
    }
    
    func execute() async throws -> [BlogPost] {
        return try await repository.fetchPosts()
    }
}

// ------------- 2. Data Layer -------------

// MARK: - Data Transfer Object (DTO)
struct BlogPostDTO {
    let headline: String
    let body_text: String
    
    func toDomain() -> BlogPost {
        BlogPost(
            title: headline,
            text: body_text
        )
    }
}

// MARK: - Repository Implementation (Simulated 10s Delay)
final class RemoteBlogRepository: BlogRepository {
    func fetchPosts() async throws -> [BlogPost] {
        // 1. Simulate a 10-second network delay
        try await Task.sleep(for: .seconds(10))
        
        // 2. Mock raw data (DTOs)
        let dtos = [
            BlogPostDTO(
                headline: "Clean Architecture in Swift",
                body_text: "Separate your business logic from UI and networking."
            ),
            BlogPostDTO(
                headline: "Dependency Inversion Explained",
                body_text: "Domain defines the protocol, Data provides the implementation."
            )
        ]
        
        // 3. Map DTOs to Domain Entities
        return dtos.map { $0.toDomain() }
    }
}

// ------------- 3. UI / Presentation Layer (MVVM) -------------

import SwiftUI

// MARK: - UI State
enum BlogListState: Equatable {
    case idle
    case loading
    case loaded([BlogPost])
    case error(String)
}

// MARK: - ViewModel
@MainActor
@Observable
final class BlogListViewModel {
    private(set) var state: BlogListState = .idle
    private let fetchPostsUseCase: FetchBlogPostsUseCase
    
    init(fetchPostsUseCase: FetchBlogPostsUseCase) {
        self.fetchPostsUseCase = fetchPostsUseCase
    }
    
    func loadPosts() async {
        state = .loading
        do {
            let posts = try await fetchPostsUseCase.execute()
            state = .loaded(posts)
        } catch {
            state = .error("Failed to load blog posts.")
        }
    }
}

// MARK: - SwiftUI View
struct BlogListView: View {
    @State var viewModel: BlogListViewModel
    
    var body: some View {
        NavigationStack {
            Group {
                switch viewModel.state {
                case .idle, .loading:
                    ProgressView("Loading posts (10s)...")
                case .loaded(let posts):
                    List(posts, id: \.title) { post in
                        VStack(alignment: .leading, spacing: 6) {
                            Text(post.title)
                                .font(.headline)
                            Text(post.text)
                                .font(.subheadline)
                                .foregroundStyle(.secondary)
                        }
                    }
                case .error(let message):
                    Text(message)
                        .foregroundStyle(.red)
                }
            }
            .navigationTitle("Blog")
            .task {
                await viewModel.loadPosts()
            }
        }
    }
}

// ------------- 4. Composition Root (DI Wiring) -------------
@main
struct BlogApp: App {
    var body: some Scene {
        WindowGroup {
            makeBlogListView()
        }
    }
    
    @MainActor
    private func makeBlogListView() -> BlogListView {
        let repository = RemoteBlogRepository()
        let useCase = DefaultFetchBlogPostsUseCase(repository: repository)
        let viewModel = BlogListViewModel(fetchPostsUseCase: useCase)
        return BlogListView(viewModel: viewModel)
    }
}
```

# Layers <a name="layers"></a>
## Domain Layer (Business Logic) <a name="layer2"></a>

### Responsibility
- It contains:
	- Business logic.
	- Business rules:
	    - Are described with **use cases**.
	        - Use case defines the behavior of the app in terms of user inputs and matching outputs.
	            - Example: what the app should do when user submits a login and a password.
	- Entities.

### Implementation

The implementation should contain:
- **Entities**
    - Objects that encapsulate critical business rules and data.
    - Business rules are the most important part of this definition. 
        - A struct with several fields is not enough to make for an entity.
    - Some business concepts are naturally described by operations rather than data, which leads us to the notion of services.
- **Repository Interfaces / Interfaces**
    - They abstract operations that will be performed by data access layer.
- **Use Cases / Interactors / Services**
    - A **stateless object** with **operations** on data.
        - However, they can mutate global data, leading to side-effects.
    - Input and output: **entities** and **language primitives**.
    - Should interact with Repository Interfaces and Entities.
        - Repository Interfaces typically injected in a constructor.
    - Fulfill following operations:
        - Business logic.
        - CRUD (create, read, update, delete) on entities.
        - Networking.
        - Validations.

## Data Layer (Data Access) <a name="layer3"></a>

### Responsibility
Contains **communication** with external **data stores** such as databases and network.
### Implementation
- Design Paterns used by that layer:
    - **Gateway**
        - Encapsulates **access** to external system or resource.
        - It transforms complex API into a convenient one for your app to use.
        - Is client-oriented and not intended for a general-purpose use (Repository is more general-purpose).
    - **Repository**
        - Encapsulates:
            - **Object** contained in a data source (e.g. API or database).
            - **Operations** on those objects.
        - Is more general-purpose compared to Gateway.
        - Can provide authorization capabilities if any required by the underlying data source.
    - **Domain Transfer Object**
        - An object that contains data without any behavior.
        - Extensively used for communication with network.
            - For this purpose, an intermediate Codable structs are created which reflect the structure of request and response.
- Implementation:
    - Repositories Implementations + API (Network) + Persistence DB
        - Mapping Codable
        - User Defaults, Core Data
        - Cache, File System
        - REST API


## Presentation Layer (User Interface) <a name="layer1"></a>

### Responsibility

Handles **interactions** between **the user** and **the app**.

### Implementation
- Design Patterns used by that layer:
    - MVC, MVP, MVVM, ... - MV*-patterns 
- Examples:
    - View models
    - Views (UIKit or SwiftUI)

# References <a name="references"></a>
- [iOS-Clean-Architecture-MVVM](https://github.com/kudoleh/iOS-Clean-Architecture-MVVM)
- [Template iOS App using Clean Architecture and MVVM](https://github.com/kudoleh/iOS-Clean-Architecture-MVVM/tree/master)
- [Layered Architecture to Design iOS Apps](https://www.vadimbulavin.com/layered-architecture-ios/)
