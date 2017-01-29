This document details the process of integrating the Sabavision SDK with your Android application. If you have any questions, don't hesitate to email us at [info@sabavision.com](mailto:info@sabavision.com).

Here are the basic integration steps:

1. Check out the files from our repository.
2. Add our SDK (and dependencies) to your project.
3. Create ad units in your app.

## Download the Sabavision Android SDK

The Sabavision SDK is available via:

1. **jCenter AAR (Recommended)**
    
    [ ![Download](https://api.bintray.com/packages/sabavision/sabavision-android-sdk/sabavision-android-sdk/images/download.svg)](https://bintray.com/sabavision/sabavision-android-sdk/sabavision-android-sdk/_latestVersion)  
    The Sabavision SDK is available as an AAR via jCenter. To add the sabavision-sdk dependency, open your project's `build.gradle` and update the `repositories` and `dependencies` blocks as follows:
    
    ```groovy
    repositories {
        // ... other project repositories
        jcenter()
    }
    
    // ...

    dependencies {
    // ... other project dependencies
        compile('com.sabavision:sabavision-sdk:4.9.0@aar') {
            transitive = true
        }
    }
    ```

    ***SDK Modularization***

    With the modular SDK, you can choose to include specific formats to decrease overall SDK footprint in your app. To do so, include the line for any combination of components that you want in your `build.gradle` file as follows:

    ```groovy
    repositories {
        // ... other project repositories
        jcenter()
    }
    // ...

    dependencies {
        // ... other project dependencies

        // For banners
        compile('com.sabavision:sabavision-sdk-banner:4.9.0@aar') {
            transitive = true
        }
        
        // For interstitials
        compile('com.sabavision:sabavision-sdk-interstitial:4.9.0@aar') {
            transitive = true
        }

        // For rewarded videos. This will automatically also include interstitials
        compile('com.sabavision:sabavision-sdk-rewardedvideo:4.9.0@aar') {
            transitive = true
        }

        // For native static (images).
        compile('com.sabavision:sabavision-sdk-native-static:4.9.0@aar') {
            transitive = true
        }

        // For native video. This will automatically also include native static
        compile('com.sabavision:sabavision-sdk-native-video:4.9.0@aar') {
            transitive = true
        }
    }
    ```

     **To continue integration using the sabavision-sdk AAR, please continue to [Updating your Android Manifest](https://github.com/sabavision/sabavision-android-sdk/wiki/Getting-Started#updating-your-android-manifest) section.**


2. **Zipped Source**

    The Sabavision SDK is also distributed as zipped source code that you can include in your application.

    **[Sabavision Android SDK.zip](http://bit.ly/YUdWhH)**  
    _Includes everything you need to serve Sabavision ads.  No third party ad networks are included._

3. **Cloned GitHub repository**
    
    Alternatively, you can obtain the Sabavision SDK source by cloning the git repository:
    
    `git clone git://github.com/sabavision/sabavision-android-sdk.git`

## Requirements and Dependencies

- Android 2.3.1 (API Version 9) and up
- android-support-v4.jar, r22 (**Updated in 3.7.0**)
- android-support-annotations.jar, r22 (**Updated in 3.7.0**)
- android-support-v7-recyclerview.jar, r22 (**Updated in 3.9.0**)
- Sabavision Volley Library (sabavision-volley-1.1.0.jar - available on JCenter) (**Updated in 3.6.0**)
- **Recommended** Google Play Services 7.8.0

We strongly recommend compiling your app against the Google Play Services Library in order to use the Android Advertising ID instead of the device ID, as required by Google. Failing to correctly use the Android Advertising ID may result in your submission to the Play Store being rejected.

## (Non-jCenter) Gradle Integration

### Adding as Source
To include the Sabavision SDK as source in your project, copy the SDK source into your project as a module. To do this on OS X and Linux, do the following:

```
$MY_PROJECT_DIR $ mkdir sabavision-sdk
$MY_PROJECT_DIR $ cp -R $MOPUB_DIR/sabavision-android-sdk/sabavision-sdk sabavision-sdk
```

Next, open your project's ```settings.gradle``` file and make sure the Sabavision SDK is included as a module:

```
include ':app', ':sabavision-sdk'
```

Open your project's ```build.gradle``` file and add jcenter as a repository and the Sabavision SDK as a dependency:

```groovy
repositories {
    jcenter()
}

// ...

dependencies {
compile project(':sabavision-sdk')
    // ...
}
```

This is required in order to resolve the Sabavision SDK's compile time dependency on ```com.sabavision.volley:sabavision-volley:1.1.0```.

***SDK Modularization***

Modularization is also possible from the source code directly. Open your project's ```settings.gradle``` file and add these modules in addition to your ```app```.

```
include ':app', ':sabavision-sdk', ':sabavision-sdk:sabavision-sdk-base', ':sabavision-sdk:sabavision-sdk-banner',
        ':sabavision-sdk:sabavision-sdk-interstitial', ':sabavision-sdk:sabavision-sdk-rewardedvideo',
        ':sabavision-sdk:sabavision-sdk-native-static', ':sabavision-sdk:sabavision-sdk-native-video'
```

Open your project's ```build.gradle``` file and add jcenter as a repository and whichever ad formats you want as a dependency:

```groovy
    repositories {
        jcenter()
    }
    // ...

    dependencies {
        // ... other project dependencies

        // For banners
        compile project(':sabavision-sdk:sabavision-sdk-banner')
        
        // For interstitials
        compile project(':sabavision-sdk:sabavision-sdk-interstitial')

        // For rewarded videos. This will automatically also include interstitials
        compile project(':sabavision-sdk:sabavision-sdk-rewardedvideo')

        // For native static (images).
        compile project(':sabavision-sdk:sabavision-sdk-native-static')

        // For native video. This will automatically also include native static
        compile project(':sabavision-sdk:sabavision-sdk-native-video')
    }
```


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

## Maven Integration

The Sabavision Android SDK comes with a full set of POM files. For depending on these files in Maven we recommend running
```
$ mvn clean install -DskipTests=true
``` 
inside the sabavision-sdk directory.

The sabavision-sdk POM includes dependencies on android-support-v4.aar & android-support-annotations.jar. It relies on the presence of the ANDROID_HOME environment variable. You should have this variable set to the root directory of your Android SDK installation. 

On OS X & Linux this often looks like
```
export ANDROID_HOME “/Users/user/android-sdk-macosx”
```
in your .bashrc file

On Windows you can add:
```
ANDROID_HOME,  C:\<installation location>\android-sdk-windows
```
to your environment variables.

Once you’ve installed the Sabavision SDK in your local maven repository you can depend on the project by adding this dependency declaration:
```
  <dependency>
    <groupId>com.sabavision.mobileads</groupId>
    <artifactId>sabavision-sdk</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <type>aar</type>
  </dependency>
```

Remember that if you're using Maven you'll also need to have your Android platform libraries installed in your local Maven repository. The [Maven Android SDK Deployer](https://github.com/mosabua/maven-android-sdk-deployer) is one popular tool for using Maven to build Android projects.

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
