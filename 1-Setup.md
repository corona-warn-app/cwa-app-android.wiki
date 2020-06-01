This is a standard Android project built with Open Source libraries. So if you are familiar with Android development it will be a no-brainer to set up this project locally and run it on your device.

## Prerequisites

* Download [Android Studio](https://developer.android.com/studio) 3.6.3 or higher.
* Use Java Version 8 or higher. For Java 11, JXB Issues might occur.
* You are familiar with the Gradle build process and know how to trigger custom tasks.

## Server URL configuration

The default server URLs are configured in the gradle.properties file. 
For local development purposes, URLs can also be defined in the local.properties, these will override the ones in gradle.properties during build time:   
SUBMISSION_CDN_URL=https\://example1.example  
DOWNLOAD_CDN_URL=https\://example2.example  
VERIFICATION_CDN_URL=https\://example3.example  

For development purposes, the following schema can be used to start the app with URLs as parameters:

`coronawarnapp://launch?SUBMISSION_CDN_URL=<submission_url>&DOWNLOAD_CDN_URL=<download_url>&VERIFICATION_CDN_URL=<verification_url>`


## Build

For our build process, we use the usual android development workflow. As such, we make use of the IDE's standard deployment features. A standard build via build will use all of our release types which is not recommended. Thus, please make use of our dedicated gradle task `quickBuild` which will also take care of linting and Static Code Checks (done via [detekt](https://arturbosch.github.io/detekt/groovydsl.html)). If you do not make use of this and run a PR, you will fail on our integrated CircleCI check.

## Run

* AndroidStudio run
* Run `gradle quickBuild`

## Check GMS Version

```for device in $(adb devices -l | awk '/device:/{print $1}'); do echo $device; adb -s $device shell dumpsys activity provider com.google.android.gms.chimera.container.GmsModuleProvider | grep 'nearby_en'; done```