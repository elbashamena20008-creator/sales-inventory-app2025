SalesInventoryApp - Android prototype (Kotlin + Jetpack Compose + Room)
--------------------------------------------------------------------

What you get:
- A buildable Android Studio project skeleton with Compose UI screens that match the prototype.
- Room entities and DAOs scaffolded for Products.
- Theme and basic navigation using Tabs.
- Placeholder UI for Sales, Purchases, Customers, Reports, Settings.

Important:
- This repository is a functional skeleton. To build the APK you need:
  1) Android Studio Flamingo or later installed.
  2) Open the project root (the folder containing settings.gradle) in Android Studio.
  3) Let Gradle sync (it will download dependencies).
  4) Build -> Build Bundle(s) / APK(s) -> Build APK(s) or run on an emulator/device.

Notes on extending to full features:
- Add Room database builder in Application class or Hilt for DI.
- Implement ViewModels (AndroidX lifecycle) and repository pattern to connect UI to Room.
- Add barcode scanning (ZXing/ML Kit), PDF generation (PrintManager/iText), and thermal printing SDKs if needed.
- Implement user authentication and role-based UI (shared preferences or remote auth).


CI/CD:
- A GitHub Actions workflow was added at `.github/workflows/android.yml`. On push to `main` or `master` it will run `./gradlew assembleDebug` and upload the debug APK as an artifact.
