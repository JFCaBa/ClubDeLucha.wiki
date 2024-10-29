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

protocol FightServiceProtocol {
    func fetchFights() async throws -> [Fight]
    func scheduleFight(_ fight: Fight) async throws
    func cancelFight(id: String) async throws
    func updateFight(_ fight: Fight) async throws
}

final class FightService: FightServiceProtocol {
    func fetchFights() async throws -> [Fight] {
        // Mock implementation
        return [
            Fight(id: "1",
                 title: "Championship Fight",
                 date: Date(),
                 location: "Main Arena"),
            Fight(id: "2",
                 title: "Qualifier Match",
                 date: Date().addingTimeInterval(86400),
                 location: "Training Center")
        ]
    }
    
    func scheduleFight(_ fight: Fight) async throws {
        // Implementation for scheduling new fight
    }
    
    func cancelFight(id: String) async throws {
        // Implementation for canceling fight
    }
    
    func updateFight(_ fight: Fight) async throws {
        // Implementation for updating fight
    }
}

protocol ProfileServiceProtocol {
    func fetchProfile() async throws -> Profile
    func updateProfile(_ profile: Profile) async throws
    func uploadProfileImage(_ image: Data) async throws -> URL
}

struct Profile: Codable {
    let id: String
    var name: String
    var location: String
    var imageURL: URL?
    var fightCount: Int
    var winCount: Int
    var clubCount: Int
}

final class ProfileService: ProfileServiceProtocol {
    func fetchProfile() async throws -> Profile {
        // Mock implementation
        return Profile(
            id: "1",
            name: "John Doe",
            location: "Madrid, Spain",
            imageURL: nil,
            fightCount: 12,
            winCount: 8,
            clubCount: 4
        )
    }
    
    func updateProfile(_ profile: Profile) async throws {
        // Implementation for updating profile
    }
    
    func uploadProfileImage(_ image: Data) async throws -> URL {
        // Implementation for image upload
        return URL(string: "https://example.com/image.jpg")!
    }
}

protocol NotificationServiceProtocol {
    func fetchNotifications() async throws -> [Notification]
    func markAsRead(id: String) async throws
    func registerForPushNotifications() async throws
    func unregisterFromPushNotifications() async throws
}

final class NotificationService: NotificationServiceProtocol {
    func fetchNotifications() async throws -> [Notification] {
        // Mock implementation
        return [
            Notification(
                id: "1",
                title: "New Training Session",
                message: "GB1 training tomorrow at 9:30",
                date: Date(),
                type: .training,
                isRead: false
            ),
            Notification(
                id: "2",
                title: "Fight Update",
                message: "Your next fight has been scheduled",
                date: Date().addingTimeInterval(-86400),
                type: .fight,
                isRead: true
            )
        ]
    }
    
    func markAsRead(id: String) async throws {
        // Implementation for marking notification as read
    }
    
    func registerForPushNotifications() async throws {
        // Implementation for push notification registration
    }
    
    func unregisterFromPushNotifications() async throws {
        // Implementation for push notification unregistration
    }
}

protocol PersistenceServiceProtocol {
    func save<T: Encodable>(_ item: T, forKey key: String) throws
    func load<T: Decodable>(forKey key: String) throws -> T
    func delete(forKey key: String) throws
}

final class PersistenceService: PersistenceServiceProtocol {
    private let userDefaults = UserDefaults.standard
    
    func save<T: Encodable>(_ item: T, forKey key: String) throws {
        let data = try JSONEncoder().encode(item)
        userDefaults.set(data, forKey: key)
    }
    
    func load<T: Decodable>(forKey key: String) throws -> T {
        guard let data = userDefaults.data(forKey: key) else {
            throw PersistenceError.notFound
        }
        return try JSONDecoder().decode(T.self, from: data)
    }
    
    func delete(forKey key: String) throws {
        userDefaults.removeObject(forKey: key)
    }
}

enum PersistenceError: Error {
    case notFound
    case encodingFailed
    case decodingFailed
}

protocol APIServiceProtocol {
    func fetch<T: Decodable>(endpoint: APIEndpoint) async throws -> T
    func post<T: Encodable>(endpoint: APIEndpoint, body: T) async throws
    func put<T: Encodable>(endpoint: APIEndpoint, body: T) async throws
    func delete(endpoint: APIEndpoint) async throws
}

enum APIEndpoint {
    case training
    case fight
    case profile
    case notifications
    
    var path: String {
        switch self {
        case .training: return "/trainings"
        case .fight: return "/fights"
        case .profile: return "/profile"
        case .notifications: return "/notifications"
        }
    }
}

final class APIService: APIServiceProtocol {
    private let baseURL = "https://api.clubdelucha.com"
    private let session: URLSession
    
    init(session: URLSession = .shared) {
        self.session = session
    }
    
    func fetch<T: Decodable>(endpoint: APIEndpoint) async throws -> T {
        // Implementation for GET requests
        fatalError("Not implemented")
    }
    
    func post<T: Encodable>(endpoint: APIEndpoint, body: T) async throws {
        // Implementation for POST requests
        fatalError("Not implemented")
    }
    
    func put<T: Encodable>(endpoint: APIEndpoint, body: T) async throws {
        // Implementation for PUT requests
        fatalError("Not implemented")
    }
    
    func delete(endpoint: APIEndpoint) async throws {
        // Implementation for DELETE requests
        fatalError("Not implemented")
    }
}

enum APIError: Error {
    case invalidURL
    case networkError
    case decodingError
    case serverError
    case unauthorized
}


