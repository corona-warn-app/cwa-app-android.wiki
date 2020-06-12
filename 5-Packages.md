The packages are structured as de.rki.coronawarnapp.*

## exception
This package contains all defined App Exceptions and the ExceptionReporter which generally report exceptions.

## http
HTTP communication with servers. Classes for building, sending and parsing HTTP-requests, as well as requesting tokens.

## nearby
Code to consume [Google Exposure Notification API](https://www.google.com/covid19/exposurenotifications/). This is where the scanning and broadcasting for other devices happens. Here is also the Worker which will be executed by the BroadcastReceiver from the EN API Event. The InternalExposureNotificationPermissionHelper will handle the required system permission dialogs.

## notification
Local notifications

## receiver
[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) for com.google.android.gms.nearby.exposurenotification.EXPOSURE_CALLBACK. This is a receiver for the Exposure Notification Exposure State Updated event in Google Exposure Notification API.

## risk
Contains the code for the calculation of the risk level and all relevant default time variables for the application.

## service
Retrieval of diagnosis keys from server, submit exposure keys to server and test result retrieval.

## sharing
Code for QR code sharing. For testing purposes only.

## storage
For persistence. LocalData class is used to persist using [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) and for more complex data structures SQLite and SQLCipher is used.
Stores tracing data, risk levels, submissions and exposure summaries.

## timer
Handling time counters for manual key retrieval when background tasks cannot be executed

## transaction
Abstract Transaction class offers general transaction implementation with state management and rollback behaviour.
Contains the transactions for risk level calculation, as well as submission and retrieval of diagnosis keys

## ui
Fragments and activities for ui. The key activities are:
- LauncherActivity - if the user is new, routes to OnboardingActivity, else MainActivity. Will also check if an app update is needed.
- OnboardingActivity - onboarding
- MainActivity - home screen

OnboardingActivity and MainActivity follows the 'single Activity multiple Fragments' pattern
- also contains the package information with fragments for additional information, such as About, Contact, Legal, Privacy, Technical and Terms & Conditions

## update
Handling app update necessity depending on client / server version

## util
Helper functions declared as [object](https://kotlinlang.org/docs/reference/object-declarations.html), such as functions for formatting, security and smaller helper functions.

## worker
Background tasks, using [CoroutineWorker](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker), mostly used to retrieve the diagnosis key.