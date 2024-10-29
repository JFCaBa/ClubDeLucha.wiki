# Architecture Overview

## MVVM-C Pattern
The app follows the Model-View-ViewModel-Coordinator pattern:

- **Models**: Data structures
- **Views**: SwiftUI views
- **ViewModels**: Business logic and state
- **Coordinator**: Navigation flow

## Key Components

### Coordinator
- Manages navigation flow
- Handles authentication state
- Controls deep linking

### ViewModels
- Business logic
- State management
- Data transformation

### Views
- SwiftUI implementation
- UI components
- User interaction

### Services
- Network operations
- Local storage
- Authentication