# Auth Service

## Protocol
```swift
protocol AuthServiceProtocol {
    func login(phoneNumber: String) -> AnyPublisher<Void, Error>
}
```

## Implementation
```swift
final class AuthService: AuthServiceProtocol {
    func login(phoneNumber: String) -> AnyPublisher<Void, Error>
}
```

## Features
- Phone authentication
- Session management
- Error handling

# QR Code Service

## Protocol
```swift
protocol QRCodeServiceProtocol {
    func fetchQRCode() async throws -> QRCode
}
```

## Implementation
```swift
final class QRCodeService: QRCodeServiceProtocol {
    func fetchQRCode() async throws -> QRCode
}
```

## Features
- QR generation
- Expiration handling
- Error management

