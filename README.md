# TVET Hub Android App

A native Android application for TVET (Technical and Vocational Education and Training) students in Kenya to access educational resources, past papers, study guides, and lecture tutorials.

## Features

✅ **User Authentication**
- Login and signup with email/password
- Secure authentication with Supabase

✅ **Department Browsing**
- Browse courses by department
- Expandable department cards
- Search functionality

✅ **Course Management**
- View courses for each department
- Save favorite courses
- Access course resources

✅ **KNEC Levels**
- Support for KNEC Level 3, 4, 5, and 6
- Organized educational resources

✅ **Modern UI**
- Material Design 3
- Amber/gold theme matching TVET Hub branding
- Smooth animations and transitions

## Technology Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose
- **Architecture:** MVVM (Model-View-ViewModel)
- **Dependency Injection:** Hilt
- **Backend:** Supabase (PostgreSQL + Auth)
- **Networking:** Ktor Client
- **Navigation:** Jetpack Navigation Compose

## Prerequisites

- Android Studio Hedgehog (2023.1.1) or later
- JDK 17 or later
- Android SDK API 34
- Minimum Android version: 7.0 (API 24)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd TvetHub_Android
```

### 2. Supabase Configuration

1. Create a Supabase project at https://supabase.com
2. Run the database migration script from the web app (`supabase/migrations/20251213104253_create_tvethub_schema.sql`)
3. Get your Supabase URL and Anon Key from the project settings
4. Update the build configuration:

Open `app/build.gradle.kts` and replace the placeholders:

```kotlin
buildConfigField("String", "SUPABASE_URL", "\"https://your-project.supabase.co\"")
buildConfigField("String", "SUPABASE_ANON_KEY", "\"your-anon-key-here\"")
```

### 3. Build and Run

1. Open the project in Android Studio
2. Sync Gradle files
3. Select a device or emulator
4. Click Run (▶️)

## Project Structure

```
app/
├── src/main/
│   ├── java/com/tvethub/android/
│   │   ├── data/
│   │   │   ├── model/          # Data models (Department, Course, etc.)
│   │   │   ├── remote/         # Supabase client configuration
│   │   │   └── repository/     # Data repositories
│   │   ├── di/                 # Dependency injection modules
│   │   ├── ui/
│   │   │   ├── auth/           # Authentication screens & ViewModels
│   │   │   ├── dashboard/      # Dashboard screens & ViewModels
│   │   │   └── theme/          # App theme, colors, typography
│   │   ├── MainActivity.kt     # Main activity
│   │   └── TvetHubApplication.kt
│   └── res/                    # Resources (layouts, strings, etc.)
└── build.gradle.kts
```

## Key Components

### Authentication
- `AuthViewModel`: Handles login/signup logic
- `AuthRepository`: Interfaces with Supabase Auth
- `AuthScreen`: Login/signup UI

### Dashboard
- `DashboardViewModel`: Manages department and course data
- `TvetRepository`: Fetches data from Supabase
- `DashboardScreen`: Main app interface
- `SideMenuDrawer`: Navigation drawer with KNEC levels

### Data Models
- `Department`: Academic departments
- `Course`: Courses within departments
- `Resource`: Educational resources (past papers, guides, tutorials)
- `SavedCourse`: User's saved courses

## Database Schema

The app uses the same Supabase schema as the web version:

- `profiles`: User profiles
- `departments`: Academic departments
- `courses`: Course listings
- `resources`: Educational resources
- `saved_courses`: User-saved courses

## Building for Production

1. Update the `versionCode` and `versionName` in `app/build.gradle.kts`
2. Configure signing in `app/build.gradle.kts`:

```kotlin
signingConfigs {
    create("release") {
        storeFile = file("path/to/keystore")
        storePassword = "your-store-password"
        keyAlias = "your-key-alias"
        keyPassword = "your-key-password"
    }
}
```

3. Build release APK:

```bash
./gradlew assembleRelease
```

The APK will be in `app/build/outputs/apk/release/`

## Customization

### Colors
Edit `app/src/main/java/com/tvethub/android/ui/theme/Color.kt` to change the app's color scheme.

### Typography
Edit `app/src/main/java/com/tvethub/android/ui/theme/Type.kt` to customize fonts and text styles.

### App Icon
Replace the launcher icons in `app/src/main/res/mipmap-*/ic_launcher.png`

## Troubleshooting

### Build Errors

1. **"Cannot resolve symbol 'BuildConfig'"**
   - Clean and rebuild the project: Build → Clean Project → Rebuild Project

2. **Supabase connection errors**
   - Verify your SUPABASE_URL and SUPABASE_ANON_KEY are correct
   - Check internet connectivity
   - Ensure Supabase project is active

3. **Gradle sync issues**
   - Update Gradle wrapper: `./gradlew wrapper --gradle-version=8.4`
   - Invalidate caches: File → Invalidate Caches → Invalidate and Restart

### Runtime Errors

1. **Authentication not working**
   - Check Supabase Auth settings
   - Verify email confirmation is disabled for development
   - Check error logs in Logcat

2. **Data not loading**
   - Verify database migrations ran successfully
   - Check Supabase Row Level Security policies
   - Ensure user is authenticated

## Testing

### Unit Tests
```bash
./gradlew test
```

### UI Tests
```bash
./gradlew connectedAndroidTest
```

## Performance Optimization

- Uses Kotlin Coroutines for async operations
- Implements proper state management with StateFlow
- Lazy loading of department courses
- Efficient list rendering with LazyColumn

## Security

- Uses Supabase Row Level Security (RLS)
- Secure credential storage with Android Keystore (future enhancement)
- HTTPS-only communication
- Password fields with secure input

## Future Enhancements

- [ ] Offline support with local database (Room)
- [ ] PDF viewer for past papers
- [ ] Push notifications for new resources
- [ ] Dark mode
- [ ] Course progress tracking
- [ ] Trial tests functionality
- [ ] Resource downloads
- [ ] Social sharing

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

[Add your license here]

## Support

For support, email: support@tvethub.co.ke

## Acknowledgments

- TVET Hub team
- Kenya TVET Authority
- Supabase for backend infrastructure
- Android development community

---

**Made with ❤️ for TVET students in Kenya**
