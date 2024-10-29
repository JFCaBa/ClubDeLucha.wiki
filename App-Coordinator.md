# App Coordinator

## Overview
The AppCoordinator manages navigation and app state.

## Implementation
```swift
final class AppCoordinator: ObservableObject {
    @Published var path = NavigationPath()
    @Published var authenticationState: AuthenticationState
    
    enum Route: Hashable {
        case login
        case tabBar
        case fightDetails(String)
        case clubDetails(String)
        case editProfile
        case settings
        case myFights
        case myClubs
    }
}
```

## Features
- Authentication state management
- Navigation path handling
- Deep linking support