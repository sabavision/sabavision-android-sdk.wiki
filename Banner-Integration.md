# Banner Integration for Android

Banner ads usually appear at the top or bottom of your app’s screen. Adding one to your app takes just a few lines of code.

## Prerequisites:
Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/sabavision/sabavision-android-sdk/wiki/Getting-Started) to create an account on Sabavision and integrate the SDK into your project.

## Sample code:
For a complete example, check out the [[sabavision-sample|https://github.com/sabavision/sabavision-android-sdk/tree/master/sabavision-sample]].  

## Load banner ads in your app

#### 1. Check your AndroidManifest.xml file

Be sure you have the following permissions:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

`ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` are only needed if you want the device to automatically send the user's location for targeting. If your app collects location from the user, we recommend passing it up, as impressions with location earn higher revenue. `WRITE_EXTERNAL_STORAGE` is optional and only required for `MRAID 2.0` store picture ads.

You’ll also need to include the following custom Activities (even though you won’t instantiate them directly):
```xml
<activity android:name="com.sabavision.mobileads.SabaVisionActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.common.SabaVisionBrowser" android:configChanges="keyboardHidden|orientation|screenSize"/>
  <activity android:name="com.sabavision.mobileads.MraidVideoPlayerActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
```
**Important Note:** If compiling against API Level below 13, exclude `screenSize` from the manifest entries.

#### 2. Define a slot for your banner ad in your layout XML

The Sabavision SDK provides a custom View subclass, SabaVision, that handles requesting and loading ads.

Start by including this XML block to your Activity’s or Fragment’s layout. The expected dimensions for a banner ad are screen width and 50dp high; these should not be modified.

```xml
<com.sabavision.mobileads.SabaVisionView
    android:id="@+id/adview"
    android:layout_width="fill_parent"
    android:layout_height="50dp"
/>
```

#### 3. Load an ad into the banner slot

Next, in your Activity or Fragment code, declare an instance variable for your SabaVisionView:

```java
private SabaVisionView SabaVisionView;
```

You should already have created an ad unit on Sabavision’s site and received an Ad Unit ID. You’ll use it now to identify that ad unit in your app and request ads from Sabavision that are relevant for your users.

In your Activity’s `onCreate()` or your Fragment’s `onCreateView()` method, set your `SabaVisionView`’s Ad Unit ID, then simply call `loadAd()` to fetch and display the ad:

```java
...
SabaVisionView = (SabaVisionView) findViewById(R.id.adview);
SabaVisionView.setAdUnitId("xxxxxxxxxxx"); // Enter your Ad Unit ID from www.sabavision.com
SabaVisionView.loadAd();
...
```
When the hosting Activity or Fragment is destroyed, be sure to also destroy the SabaVisionView by calling:
```java
SabaVisionView.destroy();
```

## Using the Listener Interface

`SabaVisionView` provides a listener interface, `BannerAdListener`, which you can use to stay informed about ad lifecycle events. `BannerAdListener` includes the following methods:

```java
// Sent when the banner has successfully retrieved an ad.
public void onBannerLoaded(SabaVisionView banner);

// Sent when the banner has failed to retrieve an ad. You can use the SabavisionErrorCode value to diagnose the cause of failure.
public void onBannerFailed(SabaVisionView banner, SabavisionErrorCode errorCode);

// Sent when the user has tapped on the banner.
public void onBannerClicked(SabaVisionView banner);

// Sent when the banner has just taken over the screen.
public void onBannerExpanded(SabaVisionView banner);

// Sent when an expanded banner has collapsed back to its original size.
public void onBannerCollapsed(SabaVisionView banner);
```

To listen for events, you’ll need to implement the listener interface:

```java
public class ExampleActivity extends Activity implements BannerAdListener {
    @Override
    public void onBannerLoaded(SabaVisionView banner) {
        Toast.makeText(getApplicationContext(), 
            "Banner successfully loaded.", Toast.LENGTH_SHORT).show();
    }

    // ... other BannerAdListener methods ...
}
```

and pass your Activity to the SabaVisionView as it’s being created (see Step 3, above):

```java
SabaVisionView.setBannerAdListener(this);
```

## Refreshing Ads

The `SabaVisionView` will automatically refresh your ad unit at a time interval that you set using the Sabavision web interface. You can also programmatically toggle auto-refresh on a particular `SabaVisionView` using the `setAutorefreshEnabled` method.

## Note

Eclipse sometimes adds an `import android.R` statement at the top of your files that use resources, especially when you ask Eclipse to sort or otherwise manage imports. This may cause your build to break; you can fix this by deleting the import statement.