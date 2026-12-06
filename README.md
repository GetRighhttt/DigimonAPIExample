# DigimonAPIExample

![Amber handheld terminal displays a pixel paw print](docs/readme-header.jpg)

### Description :

<p>One of the first apps I ever made! It just receives a response from<br>
an API and returns a list of Digimon on the second fragment. Good demo<br>
for those who are just getting started with Android.</p>

<p>I added two horizontal recyclerviews to the main activity just<br>
to make the main screen look a little better.</p>

## Build and run

Open this project in Android Studio, install Android SDK 36, and use JDK 21 for
the Gradle build. The checked-in daemon settings select an installed JDK 21,
including when Android Studio itself runs on another Java version.

The build uses Gradle 8.13, Android Gradle Plugin 8.13.2, and Kotlin 2.3.20.
It compiles against SDK 36 and keeps the original minimum SDK 21 and target
SDK 33. The Kotlin source, XML layouts, and API configuration are unchanged.

From the project directory:

```sh
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

The second command requires a connected Android device or a running emulator.
The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

To run the existing unit test and compile the device-test APK:

```sh
./gradlew :app:testDebugUnitTest :app:assembleDebugAndroidTest
```

The original source still reports deprecation warnings. This build update does
not refactor the app or migrate it to Compose.

Verified on October 19, 2026: debug and unsigned release APK builds, the existing
unit test, and compilation of the device-test APK passed. On a Samsung SM-G990U,
the home screen opened and **All Digimon** loaded names, levels, and artwork from
the existing API. The device test was compiled but not executed.

### APP PREVIEW :
![2022-08-29](https://user-images.githubusercontent.com/105057858/187283105-b6c03d37-4792-4c2a-ade3-bb224b6f46ec.png)

<hr>

![2022-08-29 (1)](https://user-images.githubusercontent.com/105057858/187283119-d3571458-39a1-4de2-aa14-204f0382a21d.png)
