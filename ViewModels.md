# ViewModels

This document indexes and describes all ViewModels in the ClubDeLucha app, organized by feature.

## Core ViewModels Overview

```
ViewModels/
├── Home/
│   └── HomeViewModel
├── Schedule/
│   └── ScheduleViewModel
├── Profile/
│   ├── ProfileViewModel
│   └── EditProfileViewModel
├── Authentication/
│   └── PhoneLoginViewModel
├── Notifications/
│   └── NotificationsViewModel
└── Settings/
    └── SettingsViewModel
```

## Home Feature

### HomeViewModel
```swift
@MainActor
final class HomeViewModel: ObservableObject {
    @Published private(set) var qrCode: QRCode?
    @Published private(set) var isLoading = false
    @Published var error: String?
}
```
- **Purpose**: Manages QR code generation and display
- **Dependencies**: QRCodeServiceProtocol
- **Key Features**:
  - QR code refresh management
  - Error handling
  - Loading state management

## Schedule Feature

### ScheduleViewModel
```swift
@MainActor
final class ScheduleViewModel: ObservableObject {
    @Published var selectedDate: Date
    @Published var calendarState: CalendarState
    @Published private(set) var trainingsForSelectedDate: [Training]
}
```
- **Purpose**: Manages training schedule and calendar
- **Dependencies**: None
- **Key Features**:
  - Calendar navigation
  - Training session filtering
  - Date management

## Profile Feature

### ProfileViewModel
```swift
@MainActor
final class MainTabViewModel: ObservableObject {
    @Published var showNotifications = false
}
```
- **Purpose**: Manages profile information and settings
- **Dependencies**: None
- **Key Features**:
  - Navigation state
  - Notification display control

### EditProfileViewModel
```swift
@MainActor
final class EditProfileViewModel: ObservableObject {
    // Profile editing state management
}
```
- **Purpose**: Handles profile editing
- **Dependencies**: None
- **Key Features**:
  - Profile updates
  - Validation
  - Save operations

## Authentication Feature

### PhoneLoginViewModel
```swift
@MainActor
final class PhoneLoginViewModel: ObservableObject {
    @Published var isLoading = false
    @Published var error: String?
    @Published var isAuthenticated = false
}
```
- **Purpose**: Manages phone authentication
- **Dependencies**: AuthServiceProtocol
- **Key Features**:
  - Phone validation
  - Authentication state
  - Error handling

## Notifications Feature

### NotificationsViewModel
```swift
@MainActor
final class NotificationsViewModel: ObservableObject {
    @Published private(set) var notifications: [Notification]
}
```
- **Purpose**: Manages notifications list
- **Dependencies**: None
- **Key Features**:
  - Notification list management
  - Read status tracking

## Settings Feature

### SettingsViewModel
```swift
@MainActor
final class SettingsViewModel: ObservableObject {
    @Published var notificationsEnabled: Bool
    @AppStorage("notifications_enabled") private var storedNotificationsEnabled: Bool
}
```
- **Purpose**: Manages app settings
- **Dependencies**: None
- **Key Features**:
  - Settings persistence
  - Notification preferences
  - App configuration

## Common Patterns

### Error Handling
```swift
extension ObservableObject {
    func handleError(_ error: Error) {
        if let viewModel = self as? any ErrorHandling {
            viewModel.error = error.localizedDescription
        }
    }
}

protocol ErrorHandling {
    var error: String? { get set }
}
```

### Loading State
```swift
protocol LoadingState {
    var isLoading: Bool { get set }
}
```

### Async Operations
```swift
extension ObservableObject {
    func withLoading<T>(_ operation: () async throws -> T) async throws -> T {
        if let viewModel = self as? LoadingState {
            viewModel.isLoading = true
            defer { viewModel.isLoading = false }
            return try await operation()
        }
        return try await operation()
    }
}
```

## Testing Support

### Mock ViewModels
```swift
// Example mock for testing
final class MockHomeViewModel: HomeViewModel {
    var mockQRCode: QRCode?
    override func fetchQRCode() async {
        qrCode = mockQRCode
    }
}
```

## Dependencies

### Service Protocols
```swift
protocol ServiceProtocol {
    func performOperation() async throws
}
```

### Environment Objects
```swift
final class AppCoordinator: ObservableObject {
    @Published var path = NavigationPath()
    @Published var authenticationState: AuthenticationState
}
```

## Best Practices

### Implementation Guidelines
1. Use `@MainActor` for UI-related ViewModels
2. Implement error handling
3. Support loading states
4. Use dependency injection
5. Keep ViewModels testable

### State Management
1. Use `@Published` for observable state
2. Private setters for read-only properties
3. Clear state initialization
4. Proper cleanup in deinit

### Testing Approach
1. Create mock implementations
2. Test async operations
3. Verify state changes
4. Test error scenarios

## Common Extensions

### ObservableObject Extension
```swift
extension ObservableObject {
    func withErrorHandling(_ operation: () async throws -> Void) async {
        do {
            try await operation()
        } catch {
            handleError(error)
        }
    }
}
```

## Integration Pattern

### Coordinator Communication
```swift
extension ObservableObject {
    func coordinate(to route: AppCoordinator.Route, using coordinator: AppCoordinator) {
        coordinator.path.append(route)
    }
}
```

## Performance Guidelines

1. Avoid unnecessary updates
2. Use efficient data structures
3. Implement proper memory management
4. Handle background operations correctly
5. Cache when appropriate

## Documentation Standards

### ViewModel Documentation
```swift
/// Manages the home screen state and QR code generation
/// - Note: Requires QRCodeService for operation
@MainActor
final class HomeViewModel: ObservableObject {
    // Implementation
}
```

### Method Documentation
```swift
/// Fetches the latest QR code
/// - Throws: QRCodeError if generation fails
/// - Note: Automatically refreshes every 4.5 minutes
func fetchQRCode() async throws
```