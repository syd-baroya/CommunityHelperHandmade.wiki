# Setting up and Building the Project
## Android Studio
As we are developing an Android Application, we are using the Android Studio IDE. Download and installation instructions for Windows, Mac, and Linux can be found at: https://developer.android.com/studio/install

## Gradle
We are using Gradle automatic build tools. Our build.gradle, the file specifing which gradle and external plugins to use, can be found here: https://github.com/syd-baroya/CommunityHelperHandmade/blob/master/app/build.gradle

## Android Virtual Device (AVD)
For development and testing, we are using the Android Virtual Device manager. Various different hardware profiles and Android versions are used to ensure compatibility across a wide range of devices.

## Travis CI
Our continuous integration solution is Travis CI. Our automatic builds can be found here: https://travis-ci.com/syd-baroya/CommunityHelperHandmade

The .travis.yml file that powers this can found here: https://github.com/syd-baroya/CommunityHelperHandmade/blob/master/.travis.yml

## Firebase
Our cloud functionality is provided through Firebase. The Firebase plugin must be added to the build.gradle file, see above file. Our console can be found here, provide you are authorized: https://console.firebase.google.com/u/0/project/handmade-17b08/overview