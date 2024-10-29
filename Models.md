# Models

This section contains documentation for all data models used in ClubDeLucha.

## Core Models

### Training
- [Training Documentation](Training)
- Represents training sessions
- Includes schedule and type information
- Links to trainers and locations

### Fight
- [Fight Documentation](Fight)
- Represents competition events
- Contains scheduling and location data
- Tracks participants and results

### Notification
- [Notification Documentation](Notification)
- System notifications
- Training and fight alerts
- System messages

### QRCode
- [QRCode Documentation](QRCode)
- Club access codes
- Time-based validation
- Access control

### Event
- [Event Documentation](Event)
- Generic event representation
- Used for both fights and trainings
- Includes participant tracking

## Type Definitions

### Training Types
```swift
enum TrainingType {
    case gi
    case noGi
    case juniors
    case women
    case allLevels
}
```

### Event Types
```swift
enum EventType: String {
    case fight = "Fight"
    case training = "Training"
}
```

### Notification Types
```swift
enum NotificationType {
    case training
    case fight
    case system
}
```

## Model Relationships
```
Training ───┐
           │
Fight ─────┼──► Event
           │
QRCode ────┘
     │
     └──► Notification
```

## Usage Guidelines

### Data Flow
1. Models are immutable structs
2. All have Identifiable conformance
3. Used as source of truth in ViewModels
4. Passed as reference in Views

### Best Practices
- Keep models simple and focused
- Use enums for type safety
- Implement Codable when needed
- Add validation where appropriate

### Example Implementation
```swift
struct BaseModel: Identifiable {
    let id: String
    let createdAt: Date
    let updatedAt: Date
}

extension Training: BaseModel { }
extension Fight: BaseModel { }
extension Event: BaseModel { }
```

## Testing
Each model includes:
- Unit tests
- Mock data generators
- Preview content helpers

## Related Components
- ViewModels using these models
- Services handling data operations
- Views displaying model data