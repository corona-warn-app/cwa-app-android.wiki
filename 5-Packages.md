The packages are structured as de.rki.coronawarnapp.*

## exception

ExceptionReporter is used to generically report exceptions

## http
HTTP communication with servers.

## nearby

Code to consume [Google Exposure Notification API](https://www.google.com/covid19/exposurenotifications/)

## notification

Local notifications

## receiver

[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver) for com.google.android.gms.nearby.exposurenotification.EXPOSURE_CALLBACK. This is a receiver for the Exposure Notification Exposure State Updated event in Google Exposure Notification API

## service.diagnosiskey

Retrieval of diagnosis keys from server.

## service.riskparameter

Retrieval of risk parameters from server.


## sharing

Code for QR code sharing. For testing purposes only.

## storage

For persistence. LocalData class is used to persist using [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences)

## transaction
Transaction management using [Google Exposure Notifications API](https://www.google.com/covid19/exposurenotifications/). Transaction abstract class offers general functionality.

## ui

Fragments and activities for ui. The activities:
* LauncherActivity - if the user is new, routes to OnboardingActivity, else MainActivity
* OnboardingActivity - onboarding
* MainActivity - home screen

OnboardingActivity and MainActivity follows the 'single Activity multiple Fragments' pattern

## util

Helper functions declared as [object](https://kotlinlang.org/docs/reference/object-declarations.html)

## worker

Background tasks, using [CoroutineWorker](https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker)
