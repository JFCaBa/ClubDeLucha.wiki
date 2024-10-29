# Testing Strategy

## Test Structure
```
Tests/
├── ClubDeLuchaTests/
│   ├── Features/
│   │   ├── Home/
│   │   │   ├── HomeViewModelTests.swift
│   │   │   └── QRCodeTests.swift
│   │   ├── Schedule/
│   │   │   ├── ScheduleViewModelTests.swift
│   │   │   └── TrainingTests.swift
│   │   ├── Profile/
│   │   │   └── ProfileViewModelTests.swift
│   │   └── Notifications/
│   │       └── NotificationsViewModelTests.swift
│   ├── Services/
│   │   ├── AuthServiceTests.swift
│   │   └── QRCodeServiceTests.swift
│   └── Common/
│       └── ExtensionsTests.swift
└── ClubDeLuchaUITests/
    ├── Flows/
    │   ├── AuthenticationFlowTests.swift
    │   ├── ScheduleFlowTests.swift
    │   └── ProfileFlowTests.swift
    └── Screenshots/
        └── ScreenshotTests.swift
```

## Unit Tests

### ViewModel Tests
```swift
final class HomeViewModelTests: XCTestCase {
    private var sut: HomeViewModel!
    private var mockQRService: MockQRCodeService!
    
    override func setUp() {
        super.setUp()
        mockQRService = MockQRCodeService()
        sut = HomeViewModel(qrCodeService: mockQRService)
    }
    
    override func tearDown() {
        sut = nil
        mockQRService = nil
        super.tearDown()
    }
    
    func test_fetchQRCode_whenSuccessful_shouldUpdateQRCode() async {
        // Given
        let expectedQRCode = QRCode(id: "1", url: "test", expiresAt: Date())
        mockQRService.mockResult = expectedQRCode
        
        // When
        await sut.fetchQRCode()
        
        // Then
        XCTAssertEqual(sut.qrCode, expectedQRCode)
        XCTAssertFalse(sut.isLoading)
        XCTAssertNil(sut.error)
    }
    
    func test_fetchQRCode_whenFails_shouldSetError() async {
        // Given
        mockQRService.shouldFail = true
        
        // When
        await sut.fetchQRCode()
        
        // Then
        XCTAssertNil(sut.qrCode)
        XCTAssertFalse(sut.isLoading)
        XCTAssertNotNil(sut.error)
    }
}
```

### Model Tests
```swift
final class TrainingTests: XCTestCase {
    func test_trainingType_titleShouldMatchCase() {
        // Given
        let types: [Training.TrainingType] = [.gi, .noGi, .juniors, .women, .allLevels]
        let expectedTitles = ["Gi", "No-Gi", "Juniors", "Women", "All Levels"]
        
        // Then
        zip(types, expectedTitles).forEach { type, title in
            XCTAssertEqual(type.title, title)
        }
    }
}
```

### Service Tests
```swift
final class AuthServiceTests: XCTestCase {
    private var sut: AuthService!
    private var cancellables: Set<AnyCancellable>!
    
    override func setUp() {
        super.setUp()
        sut = AuthService()
        cancellables = []
    }
    
    func test_login_withValidPhone_shouldSucceed() {
        // Given
        let expectation = expectation(description: "Login success")
        let phone = "1234567890"
        
        // When
        sut.login(phoneNumber: phone)
            .sink(
                receiveCompletion: { completion in
                    if case .failure = completion {
                        XCTFail("Should not fail")
                    }
                },
                receiveValue: {
                    expectation.fulfill()
                }
            )
            .store(in: &cancellables)
        
        // Then
        wait(for: [expectation], timeout: 1.0)
    }
}
```

## UI Tests

### Flow Tests
```swift
final class AuthenticationFlowTests: XCTestCase {
    private var app: XCUIApplication!
    
    override func setUp() {
        super.setUp()
        app = XCUIApplication()
        app.launchArguments = ["UITests"]
        app.launch()
    }
    
    func test_login_withValidCredentials_shouldShowMainTab() {
        // Given
        let phoneTextField = app.textFields["Phone Number"]
        let loginButton = app.buttons["Login"]
        
        // When
        phoneTextField.tap()
        phoneTextField.typeText("1234567890")
        loginButton.tap()
        
        // Then
        XCTAssertTrue(app.tabBars["Main Tab"].exists)
    }
}
```

### Screenshot Tests
```swift
final class ScreenshotTests: XCTestCase {
    func test_captureAllScreens() {
        let app = XCUIApplication()
        app.launch()
        
        // Login
        login(app)
        
        // Home
        snapshot("01_Home")
        
        // Schedule
        app.tabBars.buttons["Schedule"].tap()
        snapshot("02_Schedule")
        
        // Profile
        app.tabBars.buttons["Profile"].tap()
        snapshot("03_Profile")
    }
}
```

## Mock Objects

### Services
```swift
final class MockQRCodeService: QRCodeServiceProtocol {
    var mockResult: QRCode?
    var shouldFail = false
    
    func fetchQRCode() async throws -> QRCode {
        if shouldFail {
            throw NSError(domain: "Test", code: -1)
        }
        return mockResult ?? QRCode(id: "mock", url: "mock", expiresAt: Date())
    }
}
```

### ViewModels
```swift
final class MockHomeViewModel: HomeViewModel {
    var mockQRCode: QRCode?
    var mockError: Error?
    
    override func fetchQRCode() async {
        if let error = mockError {
            self.error = error
            return
        }
        qrCode = mockQRCode
    }
}
```

## Test Coverage Requirements

### Minimum Coverage Targets
- ViewModels: 90%
- Services: 90%
- Models: 85%
- Views: 70%
- Utilities: 80%

### Critical Paths
Must have 100% coverage:
- Authentication flow
- QR code generation
- Training schedule
- Fight management

## Testing Guidelines

### Unit Test Rules
1. Follow Arrange-Act-Assert pattern
2. One assertion per test
3. Clear test naming
4. Independent tests
5. Fast execution

### UI Test Rules
1. Test real user flows
2. Handle async operations
3. Verify UI elements exist
4. Test error states
5. Support multiple devices

## Continuous Integration

### Test Execution
```yaml
test_job:
  steps:
    - uses: actions/checkout@v2
    - name: Select Xcode
      run: sudo xcode-select -s /Applications/Xcode.app
    - name: Build and Test
      run: |
        xcodebuild test \
          -scheme ClubDeLucha \
          -destination 'platform=iOS Simulator,name=iPhone 15 Pro' \
          -enableCodeCoverage YES
```

### Coverage Reports
```bash
xcov \
  --workspace ClubDeLucha.xcworkspace \
  --scheme ClubDeLucha \
  --output_directory coverage \
  --min_coverage 80
```

## Test Data Management

### Mock Data
```swift
enum MockData {
    static let training = Training(
        id: "1",
        title: "Test Training",
        trainer: "John Doe",
        location: "Test Gym",
        startTime: Date(),
        endTime: Date().addingTimeInterval(3600),
        type: .gi
    )
    
    static let fight = Fight(
        id: "1",
        title: "Test Fight",
        date: Date(),
        location: "Test Arena"
    )
}
```

### Test Environment
```swift
enum TestEnvironment {
    static let isRunningTests = ProcessInfo.processInfo.environment["XCTestConfigurationFilePath"] != nil
    
    static func setupTestEnvironment() {
        if isRunningTests {
            // Configure test environment
            UserDefaults.standard.removePersistentDomain(forName: Bundle.main.bundleIdentifier!)
        }
    }
}
```