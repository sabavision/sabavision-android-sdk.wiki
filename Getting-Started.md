This document details the process of integrating the Sabavision SDK with your Android application. If you have any questions, don't hesitate to email us at [info@sabavision.com](mailto:info@sabavision.com).

Here are the basic integration steps:

1. Check out the files from our repository.
2. Add our SDK (and dependencies) to your project.
3. Create ad units in your app.

## Download the Sabavision Android SDK

The Sabavision SDK is available via:

1. **Download AAR and volley.jar**

    The Sabavision SDK is also distributed as zipped aar file that you can include in your application.

    **[Sabavision Android SDK.zip](http://www.sabavision.com)**  
    _Includes everything you need to serve Sabavision ads.

3. **Cloned GitHub repository**
    
    Alternatively, you can obtain the Sabavision SDK files by cloning the git repository:
    
    `git clone git://github.com/sabavision/sabavision-android-sdk.git`

## Requirements and Dependencies

- Android 2.3.1 (API Version 9) and up
- android-support-v4.jar, r22 (**Updated in 3.7.0**)
- android-support-annotations.jar, r22 (**Updated in 3.7.0**)
- android-support-v7-recyclerview.jar, r22 (**Updated in 3.9.0**)
- Sabavision Volley Library
- **Recommended** Google Play Services 7.8.0

We strongly recommend compiling your app against the Google Play Services Library in order to use the Android Advertising ID instead of the device ID, as required by Google. Failing to correctly use the Android Advertising ID may result in your submission to the Play Store being rejected.

## Gradle Integration

### Adding as Compiled .aar
To add the Sabavision SDK as an `.aar` in your project, navigate to the Sabavision SDK in your terminal and run the following command `gradle sabavision-sdk:build`. This will build an AAR that bundles the sabavision-volley-1.1.0.jar.

Copy the `.aar` to your library directory:
`cp build/outputs/aar/sabavision-sdk.aar $MY_LIB_DIR` where `$MY_LIB_DIR` is your default library directory.

Open your project's `build.gradle` file and add the below lines:

```
repositories {
  jcenter()
  flatDir {
    dirs '$MY_LIB_DIR'
  }
}

// ...

dependencies {
  compile(name:'sabavision-sdk', ext:'aar')
  compile 'com.sabavision.volley:sabavision-volley:1.1.0:aar'
}
```

Note: If adding third party network SDKs and adapters, if you receive a dex error, you may need to enable multidexing in your build.gradle file. Please see the Android documentation [here](https://developer.android.com/tools/building/multidex.html).

```
defaulConfig {
 multiDexEnable true
}
```

## Updating your Android Manifest

Your AndroidManifest.xml will need to be updated in order to complete the SDK integration. Add the following permissions and activity declarations according to the bundle you are integrating.

  Declare the following permissions:

  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
  ```

  **Note:** `ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` are only needed if you want the device to automatically send the user's location for targeting.
`WRITE_EXTERNAL_STORAGE` is optional and only required for MRAID 2.0 storePicture ads.

  Declare the following activities in your `<application>`:

  ```xml
  <activity android:name="com.sabavision.mobileads.SabavisionActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.common.SabavisionBrowser" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.mobileads.MraidVideoPlayerActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  ```

  Add this tag to your `<application>` to use Google Play Services:
  ```xml
  <meta-data android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
```

#### Important Notes
1. **If you're compiling against APIs below 13, you should exclude `screenSize` from the manifest entries.**
2. **Make sure the `com.sabavision.mobileads.MraidVideoPlayerActivity` is added to your manifest. Without it, video ads will not work correctly.** 

## Displaying Ads

Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the [[Banner Ad|Banner Integration]] or [[Interstitial Ad|Interstitial Integration]] pages.
