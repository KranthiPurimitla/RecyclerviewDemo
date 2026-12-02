# RecyclerView Demo

A Java Android learning project demonstrating a contact list with `RecyclerView`, a custom adapter and navigation between activities. The app also includes the Android Studio navigation drawer starter screens.

## Project layout

- `app/src/main/java/` — activities, contact model, adapter and fragments.
- `app/src/main/res/` — layouts, navigation, strings and images.
- `app/src/test/` and `app/src/androidTest/` — starter test examples.
- `gradle/wrapper/` — the checked-in Gradle wrapper used to build the project.

## Run locally

Open the repository in Android Studio and configure a local Android SDK. The project currently uses Android Gradle Plugin 7.2.1, Gradle 7.3.3, compile/target SDK 32 and minimum SDK 21. Use JDK 11 for this existing build configuration.

Android Studio generates `local.properties` for your machine. Keep that file and build caches out of Git. After the SDK and dependencies are installed:

```sh
bash gradlew testDebugUnitTest assembleDebug
```

Run the app on an emulator or connected device. The test files are starter examples; they do not establish application coverage.

## Repository hygiene

Generated Gradle caches, IDE dependency indexes and machine-specific SDK paths do not belong in source control. The ignore rules retain application source, resources, shared IDE settings and the Gradle wrapper.

Use obviously fictional contact data when extending this demo. Review screenshots and images for personal information and permission to redistribute them before sharing a build.
