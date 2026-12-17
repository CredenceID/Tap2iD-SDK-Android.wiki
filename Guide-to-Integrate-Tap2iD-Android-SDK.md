## Prerequisites

- **Android Studio Version**: Otter 2 Feature Drop | 2025.2.2 Patch 1
- **JDK Version**: 17.0.7
- **Gradle Wrapper**: `gradle-8.14.3-bin.zip`
- **Kotlin Version**: 2.2 or later
- **Minimum OS Version** : Android 10

### Step 1: Add the Nexus Repository Dependency
Add the Nexus repository to the `settings.gradle.kts` file of your project:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven(url = "https://jitpack.io")

        maven {
            url = uri("https://nexus.credenceid.com/repository/credenceid-sdk-group/")
        }
    }
}
```

### Step 2: Add the Tap2iD SDK Dependency
Include the SDK dependency in the `build.gradle.kts` file of your app module:

```kotlin
dependencies {
    implementation("com.credenceid:tap2idSdk:2.3.0") 
}
```
That's it. Sync the project and now you should be able to access Tap2iD Android SDK APIs.
