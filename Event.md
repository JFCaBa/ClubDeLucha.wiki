# Event Model

## Overview
The Event model serves as a base structure for both training sessions and fights in the ClubDeLucha app. It encapsulates common properties shared between different types of events while providing type-specific functionality.

## Structure
```swift
struct Event: Identifiable {
    let id: String
    let title: String
    let date: Date
    let location: String
    let participantsCount: Int
    let type: EventType
    
    enum EventType: String {
        case fight = "Fight"
        case training = "Training"
    }
}
```

## Properties

### Core Properties
- `id`: Unique identifier for the event
- `title`: Display name of the event
- `date`: Date and time when the event occurs
- `location`: Physical location where the event takes place
- `participantsCount`: Number of participants
- `type`: Discriminator between fight and training events

### EventType
```swift
enum EventType: String {
    case fight = "Fight"
    case training = "Training"
}
```

## Usage

### Creation
```swift
// Create a training event
let trainingEvent = Event(
    id: UUID().uuidString,
    title: "No-Gi Training",
    date: Date(),
    location: "Main Gym",
    participantsCount: 20,
    type: .training
)

// Create a fight event
let fightEvent = Event(
    id: UUID().uuidString,
    title: "Championship Match",
    date: Date(),
    location: "Competition Arena",
    participantsCount: 2,
    type: .fight
)
```

### Type-Specific Handling
```swift
extension Event {
    var isFight: Bool {
        type == .fight
    }
    
    var isTraining: Bool {
        type == .training
    }
}
```

## Relationships
```
Event
  ├─ Training (type = .training)
  └─ Fight (type = .fight)
```

## Validation Rules
- ID must be unique
- Title cannot be empty
- Date must be valid
- Location cannot be empty
- ParticipantsCount must be positive
- Type must be specified

## Mock Data
```swift
extension Event {
    static var mock: Event {
        Event(
            id: "mock_id",
            title: "Mock Event",
            date: Date(),
            location: "Mock Location",
            participantsCount: 10,
            type: .training
        )
    }
    
    static func mockFight() -> Event {
        Event(
            id: UUID().uuidString,
            title: "Mock Fight",
            date: Date(),
            location: "Fight Arena",
            participantsCount: 2,
            type: .fight
        )
    }
    
    static func mockTraining() -> Event {
        Event(
            id: UUID().uuidString,
            title: "Mock Training",
            date: Date(),
            location: "Training Room",
            participantsCount: 15,
            type: .training
        )
    }
}
```

## Codable Implementation
```swift
extension Event: Codable {
    enum CodingKeys: String, CodingKey {
        case id
        case title
        case date
        case location
        case participantsCount
        case type
    }
}
```

## Equatable Implementation
```swift
extension Event: Equatable {
    static func == (lhs: Event, rhs: Event) -> Bool {
        lhs.id == rhs.id
    }
}
```

## Testing
```swift
final class EventTests: XCTestCase {
    func test_eventCreation_withValidData_shouldSucceed() {
        // Given
        let id = UUID().uuidString
        let title = "Test Event"
        let date = Date()
        let location = "Test Location"
        let participantsCount = 10
        let type = Event.EventType.training
        
        // When
        let event = Event(
            id: id,
            title: title,
            date: date,
            location: location,
            participantsCount: participantsCount,
            type: type
        )
        
        // Then
        XCTAssertEqual(event.id, id)
        XCTAssertEqual(event.title, title)
        XCTAssertEqual(event.date, date)
        XCTAssertEqual(event.location, location)
        XCTAssertEqual(event.participantsCount, participantsCount)
        XCTAssertEqual(event.type, type)
    }
}
```

## Best Practices
1. Always validate event data before creation
2. Use type-safe enums for event types
3. Implement proper equatable for identity comparison
4. Provide mock data for testing and previews
5. Keep the model immutable
6. Follow naming conventions for properties

## Related Components
- `ScheduleViewModel`: Uses events for calendar display
- `EventRowView`: Displays event information
- `EventDetailsView`: Shows complete event information

## Migration Guide
When updating the Event model:
1. Update mock data
2. Update tests
3. Update related views
4. Update JSON encoding/decoding if needed
5. Update database schema if persisting