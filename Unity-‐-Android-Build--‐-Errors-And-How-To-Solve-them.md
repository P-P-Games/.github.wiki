# Android Build Errors and How To Solve them
Here we collected some documentation no how to avoid some cimplation errors.

## Unity 2022.3.50f1, AdMob 9.2.1, Firebase 12.3.0

### (1) Error: SDK licenses are not accepted
This is the MAC Os command that will find all SDK installation inside all Unity Editors and for each execute sdkmanager --licenses to accept them
```shell
find /Applications/Unity/Hub/Editor -name "sdkmanager" -exec {} --licenses \;
```
[source](https://stackoverflow.com/questions/58426797/unity-build-error-failed-to-install-the-following-android-sdk-packages-as-some)

### (2) Error: Gradle sdk35 is not supported
To avoid this kind of warning simply modify your file `Assets\Plugins\Android\gradleTemplate.properties` and add following row
android.suppressUnsupportedCompileSdk=35

this

This is the MAC Os command that will find all SDK installation inside all Unity Editors and for each execute sdkmanager --licenses to accept them
```shell
find /Applications/Unity/Hub/Editor -name "sdkmanager" -exec {} --licenses \;
```
