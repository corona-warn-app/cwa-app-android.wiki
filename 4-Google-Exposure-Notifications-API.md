# Google Exposure Notification API

## General

The Corona-Warn App uses the Exposure Notifications API from Google to realize COVID-19 contact tracing based on Bluetooth Low Energy. The API is currently included [here](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/libs) as a lib in the repository. Please have a look at the official documentation from Google for any questions regarding the capabilities and the implementation:

* [Google Exposure Notifications Overview](https://www.google.com/covid19/exposurenotifications/)
* [Android Exposure Notification API Documentation v1.3.2](https://static.googleusercontent.com/media/www.google.com/de//covid19/exposurenotifications/pdfs/Android-Exposure-Notification-API-documentation-v1.3.2.pdf)
* [iOS API Documentation](https://developer.apple.com/documentation/exposurenotification)
* [Company Announcement](https://www.blog.google/inside-google/company-announcements/apple-and-google-partner-covid-19-contact-tracing-technology/)

## Implementation

The Google Exposure Notifications API is implemented in the Corona-Warn App in the [nearby](https://github.com/corona-warn-app/cwa-app-android/tree/master/Corona-Warn-App/src/main/java/de/rki/coronawarnapp/nearby) package. The productive version is the Exposure Notification Client Wrapper that wraps the functionality of the Google API and makes it accessible from within the project. Because the Exposure Notification API uses `Tasks` to communicate the success and failure events there are functions available that will wrap the native calls to the Google API and make the available as coroutines. This ensures that we do not have to use callbacks when calling the API.
Only in the `start` and `stop` function there is additional logic included to calculate the active tracing duration.

## Permissions

For some of the functionality the user has to grant a permission specific to the Exposure Notification API. This is valid for the `start` and `getTemporaryExposureKey` functions. In case of the 
* `start` function the user has to approve each time he wants to start tracing
* `getTemporaryExposureKey` function the user has to approve once per day


## Android Sample App from Google

There is also a sample implementation from Google available on Github:
[exposure-notifications-android](https://github.com/google/exposure-notifications-android)

## Issues

Please refer to the [issues](https://github.com/google/exposure-notifications-android/issues) from the sample application from Google to resolve any issues with the Google Exposure Notifications API itself.