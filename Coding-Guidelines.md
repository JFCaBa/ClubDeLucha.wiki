# Coding Guidelines

## Swift Style Guide

### Naming

#### General Rules
```swift
// Types begin with capital letters
struct TrainingSession
class ProfileViewModel
enum NotificationType

// Functions, variables, and properties begin with lowercase
func fetchTrainingData()
var userName: String
let maxSessionCount = 10

// Use camelCase
var firstName: String
func didTapLoginButton()

// Boolean variables should read as assertions
var isLoggedIn: Bool
var hasActiveSubscription: Bool
```

#### Acronyms
```swift
// Acronyms should be all uppercase when they are all caps
var userID: String
var jsonData: Data
class URLHandler

// But lowercase when they start a variable/function name
var url: URL
var id: String
```

### Spacing and Formatting

#### Indentation
- Use 4 spaces for indentation
- No tabs
```swift
struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello")
                .padding()
        }
    }
}
```

#### Line Length
- Maximum 120 characters per line
- Break long lines at logical points
```swift
// Good
let longFunction = first(parameter: value)
    .second(parameter: value)
    .third(parameter: value)

// Avoid
let longFunction = first(parameter: value).second(parameter: value).third(parameter: value)
```

### SwiftUI Patterns

#### View Structure
```swift
struct FeatureView: View {
    // 1. Properties
    @StateObject private var viewModel: FeatureViewModel
    @Environment(\.dismiss) private var dismiss
    
    // 2. Initialization
    init(viewModel: FeatureViewModel) {
        _viewModel = StateObject(wrappedValue: viewModel)
    }
    
    // 3. Body
    var body: some View {
        content
    }
    
    // 4. Private Views
    private var content: some View {
        VStack {
            header
            mainContent
            footer
        }
    }
}
```

#### Property Organization
```swift
struct FeatureView: View {
    // 1. StateObject/ObservedObject
    @StateObject private var viewModel: FeatureViewModel
    
    // 2. State
    @State private var isLoading = false
    
    // 3. Bindings
    @Binding var selectedDate: Date
    
    // 4. Environment
    @Environment(\.dismiss) private var dismiss
    @EnvironmentObject private var coordinator: AppCoordinator
    
    // 5. Regular properties
    private let title: String
    private let spacing: CGFloat = 16
}
```

### MVVM Implementation

#### ViewModels
```swift
@MainActor
final class FeatureViewModel: ObservableObject {
    // 1. Published properties
    @Published private(set) var data: [Item] = []
    @Published var isLoading = false
    @Published var error: Error?
    
    // 2. Dependencies
    private let service: ServiceProtocol
    
    // 3. Init
    init(service: ServiceProtocol) {
        self.service = service
    }
    
    // 4. Public methods
    func fetchData() async {
        isLoading = true
        defer { isLoading = false }
        
        do {
            data = try await service.fetchItems()
        } catch {
            self.error = error
        }
    }
}
```

### Protocol Usage

#### Protocol Definition
```swift
protocol ServiceProtocol {
    // Clear method names
    func fetchData() async throws -> [Item]
    
    // Use async/await over completion handlers
    func processItem(_ item: Item) async throws
}
```

### Error Handling

#### Error Definition
```swift
enum FeatureError: LocalizedError {
    case invalidData
    case networkFailure
    case unauthorized
    
    var errorDescription: String? {
        switch self {
        case .invalidData:
            return "Invalid data received"
        case .networkFailure:
            return "Network connection failed"
        case .unauthorized:
            return "Unauthorized access"
        }
    }
}
```

### Documentation

#### Function Documentation
```swift
/// Fetches training sessions for the specified date
/// - Parameter date: The date to fetch sessions for
/// - Returns: An array of training sessions
/// - Throws: `TrainingError` if the fetch fails
func fetchTrainingSessions(for date: Date) async throws -> [Training]
```

### Testing

#### Test Structure
```swift
final class FeatureViewModelTests: XCTestCase {
    // 1. Properties
    private var sut: FeatureViewModel!
    private var mockService: MockService!
    
    // 2. Setup/Teardown
    override func setUp() {
        super.setUp()
        mockService = MockService()
        sut = FeatureViewModel(service: mockService)
    }
    
    override func tearDown() {
        sut = nil
        mockService = nil
        super.tearDown()
    }
    
    // 3. Tests
    func test_fetchData_whenSuccessful_shouldUpdateData() async {
        // Given
        mockService.mockResult = [Item.mock]
        
        // When
        await sut.fetchData()
        
        // Then
        XCTAssertFalse(sut.data.isEmpty)
    }
}
```

## File Organization

### File Header
```swift
//
//  FileName.swift
//  ClubDeLucha
//
//  Created by Author on Date
//  Copyright © 2024 Company. All rights reserved.
//
```

### Import Order
```swift
// 1. Apple Frameworks
import SwiftUI
import Combine

// 2. Third Party Frameworks (if any)

// 3. Internal Modules
import Common
```

### Code Organization with MARK
```swift
// MARK: - Types
// MARK: - Properties
// MARK: - Initialization
// MARK: - Public Methods
// MARK: - Private Methods
// MARK: - Helpers
```

## SwiftUI Preview

### Preview Implementation
```swift
#Preview {
    FeatureView(viewModel: FeatureViewModel(service: MockService()))
        .withTestDependencies()
}

#Preview("Custom Name") {
    FeatureView(viewModel: FeatureViewModel(service: MockService()))
        .withTestDependencies()
        .previewLayout(.sizeThatFits)
}
```

## Commenting Guidelines

### Code Comments
```swift
// TODO: Future implementation note
// FIXME: Needs attention
// WARNING: Important caveat
// NOTE: Additional information
```

## Git Commit Messages

### Format
```
feat: add training session calendar
fix: resolve QR code refresh issue
docs: update README
refactor: improve notification handling
test: add unit tests for profile view model
```

## Performance Guidelines

### Memory Management
- Use `weak` for delegate references
- Avoid retain cycles in closures
- Clean up subscriptions in `deinit`

### SwiftUI Performance
- Use `@StateObject` for view-owned ViewModels
- Use `@ObservedObject` for passed ViewModels
- Leverage `Equatable` for complex views
```swift
struct ComplexView: View, Equatable {
    static func == (lhs: ComplexView, rhs: ComplexView) -> Bool {
        // Implement equality
    }
}
```