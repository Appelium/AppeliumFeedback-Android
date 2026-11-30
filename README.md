# AppeliumFeedback Android SDK

AppeliumFeedback is the Android SDK of [Appelium](https://www.appelium.com/), the mobile app quality platform hosted in Switzerland. It adds [in-app bug reporting](https://www.appelium.com/bug-reporting), [crash reporting](https://www.appelium.com/crash-reporting), [non-fatal error and ANR reporting](https://www.appelium.com/error-reporting), [network monitoring](https://www.appelium.com/network-monitoring), [performance traces](https://www.appelium.com/performance-traces) and [sessions and active devices](https://www.appelium.com/sessions-active-devices) to your app, which together show the [release health](https://www.appelium.com/release-health) of every version. Every feature is off until you enable it.

## Installation

The SDK is on [Maven Central](https://central.sonatype.com/artifact/com.appelium/feedback), which Android projects include by default. Add its latest version to your app module:

```gradle
implementation("com.appelium:feedback:<feedback-version>")
```

If your app uses OkHttp, also add `com.appelium:okhttp-v4`, which captures its requests for the [network logs](https://developer.appelium.com/documentation/feedback/android/network-logs/). The [integration guide](https://developer.appelium.com/documentation/feedback/android/integration/) also covers the requirements, the permissions and apps that use Firebase.

## Start the SDK

Call `start` once, as early as possible, in `onCreate` of your `Application` class. Enable the features you need:

```kotlin
import android.app.Application
import com.appelium.feedback.AppeliumFeedback
import com.appelium.feedback.configuration.BugReportingConfiguration
import com.appelium.feedback.configuration.CrashReportingConfiguration
import com.appelium.feedback.configuration.ErrorReportingConfiguration

class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        AppeliumFeedback.start(
            apiKey = "YOUR_API_KEY",
            application = this,
            bugReporting = BugReportingConfiguration.Enabled(),
            crashReporting = CrashReportingConfiguration.Enabled,
            errorReporting = ErrorReportingConfiguration.Enabled
        )
    }

}
```

You find the API key in the settings of your application in the [Dashboard](https://dashboard.appelium.com/settings/applications). No account yet? Bug and crash reporting are part of the [free plan](https://www.appelium.com/pricing).

## Documentation

The [developer portal](https://developer.appelium.com/documentation/) describes every feature and its options, from [bug reports](https://developer.appelium.com/documentation/feedback/android/bug-reports/) and [crash reports](https://developer.appelium.com/documentation/feedback/android/crash-reports/), with the [upload of R8 mapping files](https://developer.appelium.com/documentation/feedback/android/mapping-upload/), to [error reports](https://developer.appelium.com/documentation/feedback/android/error-reports/) and [performance traces](https://developer.appelium.com/documentation/feedback/android/performance-traces/). The [release notes](https://developer.appelium.com/release-notes/) list what each version adds.

To [record your UI tests](https://www.appelium.com/ui-tests-recording) with the logs of your app, add [AppeliumTests for Android](https://github.com/Appelium/AppeliumTests-Android) to your instrumented tests. For iOS apps, see [AppeliumFeedback for iOS](https://github.com/Appelium/AppeliumFeedback) and its [integration guide](https://developer.appelium.com/documentation/feedback/ios/integration/).
