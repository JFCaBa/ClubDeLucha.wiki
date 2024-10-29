# Testing Guide

## Unit Tests
- ViewModels
- Services
- Models

## UI Tests
- Authentication flow
- Main features
- Navigation

## Mock Services
```swift
final class MockQRCodeService: QRCodeServiceProtocol {
    func fetchQRCode() async throws -> QRCode
}

final class MockAuthService: AuthServiceProtocol {
    func login(phoneNumber: String) -> AnyPublisher<Void, Error>
}
```