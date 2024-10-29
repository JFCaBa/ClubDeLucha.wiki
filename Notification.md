# Notification Model

## Structure
```swift
struct Notification: Identifiable {
    let id: String
    let title: String
    let message: String
    let date: Date
    let type: NotificationType
    var isRead: Bool
    
    enum NotificationType {
        case training
        case fight
        case system
    }
}
```

## Features
- Read status tracking
- Type categorization
- Timestamp management