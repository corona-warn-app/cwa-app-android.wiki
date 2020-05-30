# Libraries 

## Application

### Google Exposure Notification
[Dedicated wiki page](https://github.com/corona-warn-app/cwa-app-android/wiki/4-Google-Exposure-Notifications-API)

### ZXing Embeded
Barcode scanning library by https://journeyapps.com/ based on ZXing decoder.

This library is being used for embedded QR code scanning process during TAN submission to help end users of the application quickly submit their SARS-CoV-2 results without installing additional scanning software.

Licensing: [Apache License 2.0](https://github.com/journeyapps/zxing-android-embedded)

[GitHub](https://github.com/journeyapps/zxing-android-embedded)

### Joda Time
Easy to use standard date and time classes. Used for date calculations, calendar and timezone handling.

Licensing: [Apache License 2.0](https://github.com/JodaOrg/joda-time/blob/master/LICENSE.txt)

[GitHub](https://github.com/JodaOrg/joda-time)  


### Room
Room is a persistence library that provides an abstraction layer over SQLite. In contrary against the EncryptedSharedPreferences Room is used for storing more complex data.

[Documentation](https://developer.android.com/topic/libraries/architecture/room)  

### SQLCipher
Used to encrypt the Room database.

Licensing: [BSD-3](https://github.com/sqlcipher/android-database-sqlcipher/blob/master/SQLCIPHER_LICENSE)

[GitHub](https://github.com/sqlcipher/android-database-sqlcipher)  


## Build

### detekt

Licensing: [Apache License 2.0](https://github.com/detekt/detekt/blob/master/LICENSE)

[GitHub](https://github.com/detekt/detekt)  

### ktlint-gradle

Licensing: [MIT](https://github.com/JLLeitschuh/ktlint-gradle/blob/master/LICENSE.txt)

[GitHub](https://github.com/JLLeitschuh/ktlint-gradle)  


# Testing

## Mockito

Licensing: [MIT](https://github.com/mockito/mockito/blob/release/3.x/LICENSE)

[GitHub](https://github.com/mockito/mockito)  

### mockk

Licensing: [Apache License 2.0](https://github.com/mockk/mockk/blob/master/LICENSE)

[GitHub](https://github.com/mockk/mockk)  

### robolectric

Licensing: [MIT](https://github.com/robolectric/robolectric/blob/master/LICENSE)

[GitHub](https://github.com/robolectric/robolectric)  


 
# Patterns

## UI architecture

UI architecture follows the MVC pattern which is continuously used throughout the app. Views are separated into Activities, Fragments and Includes whereas an Activity can encorporate multiple Fragments, and Fragments can be built up on multiple Includes. Includes are controllerless helper-views to support reusability of UI components. 

Viewmodels and underlying repositories are used to supply views with data, e.g. provide the current tracing status to the settings view for tracing. Viewmodels are mostly split up on semantic criteria as a viewmodel per fragment with possibly static content is unreasonable. Therefore three main viewmodels are used, supplied with data from multiple repositories.
Repositories are another abstraction layer below viewmodels to move actual data handling out of the UI layer. 

Databinding is the final component to connect the various view types and viewmodels and to enable live updates based upon model data. Whenever pure databinding is insufficient and value change with n-conditions is needed, formatters are used to support this for separation of pure display logic of UI components and more sophisticated features that are done within the view controllers.
