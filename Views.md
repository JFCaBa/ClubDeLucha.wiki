# Home View

## Structure
```swift
struct HomeView: View {
    @StateObject private var viewModel: HomeViewModel
    @Environment(\.scenePhase) private var scenePhase
    
    var body: some View {
        VStack {
            QRCodeView
            StatusView
            ErrorView
        }
    }
}
```

## Features
- QR code display
- Loading states
- Error handling

# Schedule View

## Structure
```swift
struct ScheduleView: View {
    @StateObject private var viewModel = ScheduleViewModel()
    
    var body: some View {
        VStack {
            CalendarView
            TrainingsList
        }
    }
}
```

## Components
- Calendar navigation
- Training session list
- Date selection

# Profile View

## Structure
```swift
struct ProfileView: View {
    @EnvironmentObject private var coordinator: AppCoordinator
    
    var body: some View {
        VStack {
            ProfileHeader
            StatsView
            MenuList
        }
    }
}
```

## Features
- Profile management
- Statistics display
- Settings access