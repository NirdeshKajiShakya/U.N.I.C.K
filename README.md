# U.N.I.C.K

**U.N.I.C.K** (Universal Network for Institutions, Colleges & Knowledge) is an Android application for discovering, comparing, and applying to schools. It provides role-specific experiences for students, schools, and administrators.

## Features

### Students
- Browse verified schools and view detailed school profiles.
- Search and filter schools by location, distance, and supported criteria.
- Compare schools side by side.
- Save schools to a shortlist.
- Submit applications and track application status.
- View notifications and edit a student profile.
- Chat with an AI assistant that can use the loaded school information.

### Schools
- Register and sign in as a school account.
- Maintain school information and profile details.
- Upload a school gallery through Cloudinary.
- Review submitted student applications.
- View the school dashboard and manage account settings.

### Administrators
- Sign in to an administrative dashboard.
- Review and manage school submissions.
- View school and administrator profile screens.

## How It Works

The app launches on a welcome screen where users choose a student, school, or administrator flow. After Firebase Authentication, the dashboard determines the signed-in account type and presents the appropriate navigation and data.

School, application, notification, profile, and verification data is stored in Firebase Realtime Database. Firebase Authentication manages account creation and sign-in. Cloudinary handles image uploads, Google Maps provides location-based features, and the Groq OpenAI-compatible chat API powers the AI assistant.

The Android UI is built with Jetpack Compose. ViewModels and repositories separate screen state and data access, while Compose Navigation and Android activities handle user navigation.

## Tech Stack

- Kotlin
- Android SDK 36 / Gradle
- Jetpack Compose and Material 3
- Android Navigation Compose
- Firebase Authentication
- Firebase Realtime Database
- Firebase Analytics
- Google Maps and Location Services
- Retrofit and OkHttp
- Cloudinary Android SDK
- Groq chat completions API
- JUnit, Mockito, Espresso, Compose UI testing

## Project Structure

```text
U.N.I.C.K/
├── app/src/main/java/com/example/unick/
│   ├── api/                 # Groq and HTTP API clients
│   ├── model/               # Application data models
│   ├── navigation/          # Compose navigation graph
│   ├── repo/                # Repository implementations
│   ├── repository/          # Profiles, galleries, reviews, and Cloudinary
│   ├── utils/               # Filtering, image, and configuration helpers
│   ├── view/                # Activities and Compose screens
│   ├── viewmodel/           # Screen state and business logic
│   └── ui/theme/            # Compose theme
├── app/src/main/res/        # Android resources
├── app/src/test/            # JVM unit tests
└── app/src/androidTest/     # Instrumented and Compose tests
```

## Requirements

- Android Studio with Android SDK Platform 36
- JDK 17
- An Android emulator or physical device running API 26 or later
- A Firebase project for Authentication and Realtime Database
- A Google Maps API key for map features
- A Groq API key for AI chat
- A Cloudinary account for image uploads

## Getting Started

### 1. Clone the project

```bash
git clone https://github.com/NirdeshKajiShakya/U.N.I.C.K.git
cd U.N.I.C.K
```

### 2. Configure Firebase

1. Create or open a Firebase project.
2. Add an Android app whose package name is `com.example.unick`.
3. Enable **Email/Password** authentication.
4. Enable **Realtime Database** and configure rules appropriate for your use case.
5. Download `google-services.json` and place it at:

```text
app/google-services.json
```

The existing Firebase Realtime Database URL is defined in several repository and view-model classes. When using a different project, update those URLs and the Firebase configuration consistently.

### 3. Configure API keys

Create `local.properties` in the project root if it does not exist:

```properties
GROQ_API_KEY=your_groq_api_key
MAPS_API_KEY=your_google_maps_api_key
```

`GROQ_API_KEY` is injected into `BuildConfig.GROQ_API_KEY`. `MAPS_API_KEY` is inserted into the Google Maps manifest placeholder. Never commit real API secrets or service credentials.

The current Cloudinary configuration is in `app/src/main/java/com/example/unick/utils/CloudinaryConfig.kt`. Update the cloud name, unsigned upload preset, and folder if you use a different Cloudinary account.

### 4. Open and run

Open the project in Android Studio, allow Gradle synchronization, select a device or emulator, and run the `app` configuration.

The launcher activity is `WelcomeActivity`. It provides entry points for:

- Student login and registration
- School login and registration
- Administrator login

## Build and Test

Linux/macOS:

```bash
./gradlew assembleDebug
./gradlew test
./gradlew connectedAndroidTest
```

Windows:

```powershell
gradlew.bat assembleDebug
gradlew.bat test
gradlew.bat connectedAndroidTest
```

The debug APK is created at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

`connectedAndroidTest` requires an emulator or connected device.

## Configuration Notes

- Minimum Android SDK: 26 (Android 8.0)
- Target SDK: 34
- Compile SDK: 36
- Java/Kotlin target: 17
- Internet, location, media, and notification permissions are declared in `AndroidManifest.xml`.
- Cleartext HTTP is permitted by the manifest, though HTTPS endpoints are recommended.

## Development Data and Security

The repository includes Firebase and Cloudinary configuration needed by the application. Before publishing or contributing:

- Restrict the Firebase API key and Maps API key appropriately.
- Configure Firebase Authentication and database security rules.
- Prefer server-side or authenticated Cloudinary upload policies.
- Do not store private Groq or Cloudinary credentials in source files.
- Replace bundled development configuration with project-specific credentials when deploying.

## License

No license file is currently included. All rights are reserved unless an open-source license is added by the project maintainers.
