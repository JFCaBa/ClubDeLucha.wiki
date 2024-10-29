# Training Model

## Structure
```swift
struct Training: Identifiable {
    let id: String
    let title: String
    let trainer: String?
    let location: String
    let startTime: Date
    let endTime: Date
    let type: TrainingType
    
    enum TrainingType {
        case gi
        case noGi
        case juniors
        case women
        case allLevels
    }
}
```

## Usage
- Schedule management
- Training session display
- Calendar integration