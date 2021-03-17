The Roam React Native SDK makes it quick and easy to build a
location tracker for your React Native app. We provide powerful and
customizable tracking modes and features that can be used to collect
your users location updates.

Here’s a link to our example app :
[https://github.com/geosparks/geospark-react-native-example](https://github.com/geosparks/geospark-react-native-example)

**Install the module**
======================


In your project directory, install from npm, and then link it.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
$ npm install react-native-roam --save
$ react-native link react-native-roam
```

**Installation** 
================


**iOS**

Install using Cocoapods, open `podfile` and add SDK to file.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
pod 'GeoSpark'
```

Once you have updated your `podfile`, run `pod install` in your
terminal.

**Configure project**

To configure the location services, add following entries to the
**Info.plist** file.

![](https://gblobscdn.gitbook.com/assets%2F-LSIY5fR7w61d6wHf6iI%2F-LWA3HF19_HBBEZj1hrU%2F-LWA55gjYBsLYYd8f_Oi%2F4.png?alt=media&token=4feb38a5-d013-43ab-81a6-7b69f96e09c4)

Then, in your project settings, go to `Capabilities > Background Modes`
and turn on background fetch, location updates, remote-notifications.

![](https://gblobscdn.gitbook.com/assets%2F-LSIY5fR7w61d6wHf6iI%2F-LWA3HF19_HBBEZj1hrU%2F-LWA5AepQh8EoHoIB3xS%2F3.png?alt=media&token=9436cc91-33b6-4126-8629-c610d80bb281)

Then, go to Build Settings in the project targets and change 'Always
Embed Swift Standard Libraries' to 'Yes'.

**Manual Linking**

1.  Open the iOS module files, located inside
    `node_modules/react-native-geospark/ios/`.

2.  Open the app workspace file `(AppName.xcworkspace)` in Xcode.

3.  Move the `RNRoam.h` and `RNRoam.m` files to your project.
    When shown a popup window, select Create groups.

**Android**

Install the SDK to your project via `Gradle` in Android Studio, add the maven below in your `project build.gradle` file.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: groovy; gutter: false; theme: Confluence" data-theme="Confluence"}
repositories { 
    maven { 
        url 'https://com-geospark-android.s3.amazonaws.com/' 
    } 
} 
```
add the dependencies below in your `app build.gradle` file.
``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: groovy; gutter: false; theme: Confluence" data-theme="Confluence"}
dependencies {
 implementation 'com.geospark.android:geospark:3.1.4'
}
```

**Initialize SDK** 
==================


Import the module in `App.js` file

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
import Roam from 'react-native-roam'; 
```

**Android**

Initialize the SDK with your `publishable key`.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
//In onCreate method of your Application class include the code below.
public class MainApplication extends Application implements ReactApplication {
  @Override   
  public void onCreate() {        
    super.onCreate();        
    SoLoader.init(this, /* native exopackage */ false);     
    GeoSpark.initialize(this, "PUBLISH_KEY");   
  }
};    
```

**iOS**

Import GeoSpark into your `AppDelegate` file.

**Objective-C**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
#import <GeoSpark/GeoSpark.h>
```

Initialize the SDK in your `AppDelegate` class before calling any other
GeoSpark methods under this `application:didFinishLaunchingWithOptions:`

**Objective-C**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {    
   [GeoSpark intialize:@"PUBLISHABLEKEY" :nil :nil :nil :nil :AWSRegionUnknown];  
    return YES;
}
```


**Request Permissions** 
=======================


Get location permission from the App user on the device. Also check if
the user has turned on location services for the device. In addition,
get motion permission for iOS.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
// Call this method to check Location Permission for Android & iOS
Roam.checkLocationPermission( status => {    
// do something with status
});

​// Call this method to request Location Permission for Android & iOS
Roam.requestLocationPermission();
```

**Android**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
// Call this method to check Location services for Android
Roam.checkLocationServices( status => {    
// do something with status
}); 
​// Call this method to request Location services for Android
Roam.requestLocationServices();
```

To start tracking the location above Android 10

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
// Call this method to check background location permission for Android
Roam.checkBackgroundLocationPermission( status => {        
// do something with status
});
// Call this method to request background location Permission for Android
Roam.requestBackgroundLocationPermission();
```

Location Tracking 
=================


### Start Tracking 

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
Roam.startSelfTracking(TrackingMode);
```

Use the tracking modes while you use the startTracking method
`Roam.startSelfTracking`

### **Tracking Modes** 

Roam has three default tracking modes along with a custom version.
They differ based on the frequency of location updates and battery
consumption. The higher the frequency, the higher is the battery
consumption. Android you must use [foreground
service](https://developer.android.com/about/versions/oreo/background-location-limits)
for continuous tracking.

<div class="table-wrap">

|          |                   |                    |                                |
| -------- | ----------------- | ------------------ | ------------------------------ |
| **Mode** | **Battery usage** | **Updates every**  | **Optimised for/advised for**  |
| Active   | 6% - 12%          | 25 ~ 250 meters    | Ride Hailing / Sharing         |
| Balanced | 3% - 6%           | 50 ~ 500 meters    | On Demand Services             |
| Passive  | 0% - 1%           | 100 ~ 1000 meters  | Social Apps                    |

</div>

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
//active tracking
Roam.startSelfTracking(Roam.TrackingMode.ACTIVE);
// balanced tracking
Roam.startSelfTracking(Roam.TrackingMode.BALANCED);
// passive tracking
Roam.startSelfTracking(Roam.TrackingMode.PASSIVE);
```

### Custom Tracking Modes 

The SDK also allows you define a custom tracking mode that allows you to
customize and build your own tracking modes.

**Android**

<div class="table-wrap">

| **Type**          | **Unit** | **Unit Range** |
| ----------------- | -------- | -------------- |
| Distance Interval | Meters   | 1m ~ 2500m     |
| Time Interval     | Seconds  | 10s ~ 10800s   |

</div>

**Distance between location updates example code:**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
//Update location based on distance between locations.
Roam.startSelfTrackingDistanceInterval("DISTANCE IN METERS", "STATIONARY DURATION IN SECONDS", Roam.DesiredAccuracy.HIGH);
```

**Time between location updates example code:**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
//Update location based on time interval.
Roam.startSelfTrackingTimeInterval("INTERVAL IN SECONDS", Roam.DesiredAccuracy.HIGH);
```

**iOS**

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
Roam.startSelfTrackingCustom(allowBackground, pauseAutomatic, activityType,
                              desiredAccuracy, showBackIndicator, distanceFilter, accuracyFilter);
```

Example

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
Roam.startSelfTrackingCustom(true, true, Roam.ActivityType.FITNESS,
          Roam.DesiredAccuracyIOS.BEST,true,10,10);
```

You may see a delay if the user's device is in low power mode or has
connectivity issues.

**Listeners**

To listen to location updates you only need to call these methods once, as these settings will be persisted across App sessions.

To listen for location updates, you can add event listeners:
```
Roam.startListener('location', (result) => {   
 // do something with location
});
```

To listen for error updates, you can add event listeners:
```
Roam.startListener('error', (result) => {   
 // do something with error
});
```

Add event listeners outside of your component lifecycle (e.g., outside of componentDidMount) if you want them to work when the app is in the background.
You can also remove event listeners:
```
//Stop location updates
Roam.stopListener('location'); 

//Stop error updates
Roam.stopListener('error');  
```

Stop Tracking 
-------------

To stop the tracking use the below method.

``` {.syntaxhighlighter-pre data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"}
Roam.stopSelfTracking();
```



