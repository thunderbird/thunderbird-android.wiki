# How to build K-9 Mail

## Introduction

K-9 Mail targets Java 8. New code is written in [Kotlin](https://kotlinlang.org/). The current development version of K-9 Mail runs on Android 5.0 (API level 21) and newer versions. 

## Requirements

Install the following via the [Android SDK Manager](http://developer.android.com/tools/help/sdk-manager.html):
* Android SDK Build-tools 29.0.2
* SDK Platform 29

## Building with Android Studio
If you want to modify K-9 Mail we highly recommend using [Android Studio](http://developer.android.com/sdk/index.html).

Use the "Import project" functionality of Android Studio to start the import wizard. Then select the directory into which you cloned the K-9 Mail repository. The rest should happen automatically.


## Building with Gradle on the command line
To create a debug build on Unix-based systems use the command:

    ./gradlew assembleDebug

On Windows open the command prompt and enter the command:

    gradlew.bat assembleDebug

## Check/fix code style
We use [ktlint](https://ktlint.github.io/) to enfore code style rules for Kotlin code. To check for code style violations use the command:

    ./gradlew ktlintCheck

To automatically fix most code style violations use the command:

    ./gradlew ktlintFormat


## Running tests

To run the tests use the command:

    ./gradlew testDebugUnitTest