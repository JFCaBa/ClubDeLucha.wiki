# Project Structure

## Directory Layout
```
ClubDeLucha/
├── App/
│   ├── ClubDeLuchaApp.swift
│   └── RootView.swift
│
├── Coordinators/
│   ├── AppCoordinator.swift
│   └── CoordinatorProtocol.swift
│
├── Features/
│   ├── Home/
│   │   ├── Views/
│   │   │   ├── HomeView.swift
│   │   │   └── QRCodeView.swift
│   │   ├── ViewModels/
│   │   │   └── HomeViewModel.swift
│   │   └── Models/
│   │       └── QRCode.swift
│   │
│   ├── Schedule/
│   │   ├── Views/
│   │   │   ├── ScheduleView.swift
│   │   │   └── TrainingRowView.swift
│   │   ├── ViewModels/
│   │   │   └── ScheduleViewModel.swift
│   │   └── Models/
│   │       ├── Training.swift
│   │       ├── CalendarState.swift
│   │       └── Event.swift
│   │
│   ├── Profile/
│   │   ├── Views/
│   │   │   ├── ProfileView.swift
│   │   │   └── StatItem.swift
│   │   ├── ViewModels/
│   │   │   └── ProfileViewModel.swift
│   │   └── Models/
│   │       └── MenuItem.swift
│   │
│   ├── Fights/
│   │   ├── Views/
│   │   │   └── FightRowView.swift
│   │   ├── ViewModels/
│   │   │   └── FightsViewModel.swift
│   │   └── Models/
│   │       └── Fight.swift
│   │
│   ├── Notifications/
│   │   ├── Views/
│   │   │   ├── NotificationsView.swift
│   │   │   └── NotificationRow.swift
│   │   ├── ViewModels/
│   │   │   └── NotificationsViewModel.swift
│   │   └── Models/
│   │       └── Notification.swift
│   │
│   └── Settings/
│       ├── Views/
│       │   └── SettingsView.swift
│       └── ViewModels/
│           └── SettingsViewModel.swift
│
├── Services/
│   ├── Auth/
│   │   ├── AuthService.swift
│   │   └── AuthServiceProtocol.swift
│   │
│   └── QRCode/
│       ├── QRCodeService.swift
│       └── QRCodeServiceProtocol.swift
│
├── Common/
│   ├── Extensions/
│   │   └── String+Localised.swift
│   │
│   └── Components/
│       └── StatItem.swift
│
├── Resources/
│   ├── Assets.xcassets/
│   ├── Localizable.strings
│   └── Info.plist
│
├── Preview Content/
│   ├── Mocks.swift
│   └── Preview Assets.xcassets/
│
└── Tests/
    ├── ClubDeLuchaTests/
    │   ├── Features/
    │   │   ├── Home/
    │   │   ├── Schedule/
    │   │   ├── Profile/
    │   │   ├── Fights/
    │   │   └── Notifications/
    │   ├── Services/
    │   └── Common/
    └── ClubDeLuchaUITests/
        └── FlowTests/
```

## Feature Module Structure
Each feature follows this structure:
```
FeatureName/
├── Views/
│   ├── FeatureView.swift
│   └── Components/
│       └── FeatureSpecificComponent.swift
├── ViewModels/
│   └── FeatureViewModel.swift
└── Models/
    └── FeatureModels.swift
```

## Domain Model Organization

### Home Feature
- `QRCode.swift`: QR code generation and validation

### Schedule Feature
- `Training.swift`: Training session details
- `Event.swift`: Generic event structure
- `CalendarState.swift`: Calendar view state

### Profile Feature
- `MenuItem.swift`: Profile menu configuration

### Fights Feature
- `Fight.swift`: Fight event information

### Notifications Feature
- `Notification.swift`: System notifications

## Best Practices

### Feature Encapsulation
- Models belong to specific features
- Shared models go in Common/Models
- Each feature is self-contained

### Dependencies
- Features can depend on Common
- Features should not depend on each other
- Use Coordinator for cross-feature communication

### File Organization
- Group related files within features
- Use clear naming conventions
- Keep feature boundaries clear

### Model Access
- Models are internal to features
- Shared models are exported via protocols
- Use interfaces for cross-feature communication

## Import Guidelines

### Feature-level imports
```swift
import SwiftUI
import Combine
```

### Cross-feature communication
```swift
// Use coordinator or shared protocols
import Common
```

### Testing
```swift
@testable import ClubDeLucha
```

## Build Configurations
- Debug
- Release
- Testing

## File Naming Conventions

### Inside Features
- Views: `FeatureNameView.swift`
- ViewModels: `FeatureNameViewModel.swift`
- Models: `FeatureModel.swift`

### Common Components
- Extensions: `Type+Extension.swift`
- Utilities: `UtilityName.swift`

## Test Organization
Tests mirror the feature structure:
```
Tests/
└── Features/
    └── FeatureName/
        ├── Views/
        ├── ViewModels/
        └── Models/
```