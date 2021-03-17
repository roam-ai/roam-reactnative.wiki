# Check location permission

Check whether your App has location permission.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.checkLocationPermission( status => {
// do something with status
}); 
```

</div>

</div>

<div>

<div>

status will be a string, one of:

  - GRANTED

  - DENIED

</div>

</div>

# Check location services

**Android**

Check whether the device has location services enabled.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.checkLocationServices( status => {
// do something with status
}); 
```

</div>

</div>

<div>

<div>

status will be a string, one of:

  - ENABLED

  - DISABLED

</div>

</div>

# Check Background Location Permission

**Android**

Check whether your App has background location permission. Returns a
boolean, which is `true` if the background location permission has been
granted, and `false` otherwise.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.checkBackgroundLocationPermission( status => {
// do something with status
});
```

</div>

</div>

<div>

<div>

status will be a string, one of:

  - GRANTED

  - DENIED

</div>

</div>

# Request Location Permissions

Call this method to request the user to enable location permissions.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.requestLocationPermission();  
```

</div>

</div>

# Request Location Services

**Android**

Call this method to enable location services.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.requestLocationServices();
```

</div>

</div>

# Request Background Location Permission

**Android**

Call this method to request the user to enable background location
permissions.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.requestBackgroundLocationPermission();
```

</div>

</div>

# Check Location Tracking

Check whether location tracking is started or not. This method returns a
boolean value.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.isLocationTracking( status => {
    // do something with status
});
```

</div>

</div>

# Current Location

**Android**

Get the current location of the user. You can set the accuracy from 10 to
100 meters (default is 10).

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.getCurrentLocationListener(accuracy);
```

</div>

</div>

You only need to call these method once, as these settings will be persisted across App sessions.

To listen for location updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('location', (result) => {   
 // do something with location
});
```

</div>

</div>

You can also remove event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//Stop location updates
GeoSpark.stopListener('location'); 
```

</div>

</div>


Get the current location of the user in callback.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.getCurrentLocation(DesiredAccuracy, accuracy, success => { 
  // do something on success    
}, error => {
 // do something on error
});
```

</div>

</div>


<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p><strong>Parameter</strong></p></th>
<th><p><strong>Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>DesiredAccuracy</p></td>
<td><p>GeoSpark.DesiredAccuracy.<strong>HIGH</strong> or GeoSpark.DesiredAccuracy.<strong>MEDIUM</strong> or<br />
GeoSpark.DesiredAccuracy.<strong>LOW</strong></p></td>
</tr>
</tbody>
</table>

</div>

**iOS**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.updateCurrentLocationIos(accuracy);
```

</div>

</div>

# Update Current Location

**Android**

Using the `updateCurrentLocation` method, you can update the user's
current location, you can set the accuracy from 5 to 100 meters (default
is 10).

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.updateCurrentLocation(DesiredAccuracy, accuracy);
```

</div>

</div>

<div>

<div>

This method should be used only if you need to update the current
location of the device with better accuracy. Using this method
consistently will consume more battery.

The higher the accuracy the longer the response time time. In some cases
it could take up to 30 seconds depending on the GPS signal strength.

</div>

</div>

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p><strong>Parameter</strong></p></th>
<th><p><strong>Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>DesiredAccuracy</p></td>
<td><p>GeoSpark.DesiredAccuracy.<strong>HIGH</strong> or GeoSpark.DesiredAccuracy.<strong>MEDIUM</strong> or<br />
GeoSpark.DesiredAccuracy.<strong>LOW</strong></p></td>
</tr>
</tbody>
</table>

</div>

**iOS**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.getCurrentLocationIos(accuracy, success => { 
  // do something on success    
}, error => {
 // do something on error
});    
```

</div>

</div>

# Logout

Logout from GeoSpark SDK, using `logout()` method.

**NOTE :** You need to reinitialize the SDK in case you want to login
again.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.logout( success => {
// do something on success
}, error => {
// do something on error
});
```

</div>

</div>

# Notification Opened Handler

By using this method inside FirebaseMessagingService class, track the
campaign impressions and counts.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
@Override
public void onMessageReceived(RemoteMessage remoteMessage) {
   super.onMessageReceived(remoteMessage);
   NotificationManager notificationManager = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);
   ...
   intent.putExtra(GeoSpark.EXTRA, GeoSpark.notificationReceiveHandler(remoteMessage.getData()));
   ...
   notificationManager.notify(NotificationID, builder.build());
}
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ...
    GeoSpark.notificationOpenedHandler(getIntent());
}
```

</div>

</div>

# Disable Battery Optimization (android 6+)

When running the SDK on Android 6 (and higher), it is recommended to ask
the user to disable battery optimization for your application. This
ensures that location tracking continues to work when the device is in
Doze mode.

Moreover, on Android Pie, disabling battery optimization prevents
Adaptive Battery from
[bucketing](https://developer.android.com/about/versions/pie/power#buckets)
your app based on usage and [restricting background
processing](https://developer.android.com/reference/android/app/ActivityManager#isBackgroundRestricted),
which can impact the detection quality of the SDK.

After explaining the benefits of disabling battery optimization, call
the `disableBatteryOptimization()` method of the GeoSpark class.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.disableBatteryOptimization();
```

</div>

</div>

This will trigger a system dialog asking the user to allow disabling
battery optimization for your app.

# Check Battery Optimization

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.isBatteryOptimizationEnabled();
```

</div>

</div>

# Allow Mock Location

GeoSpark SDKs **reject** Mock Locations on the device by default.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.allowMockLocation(Boolean);
```

</div>

</div>

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p><strong>Parameter</strong></p></th>
<th><p><strong>Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Boolean</p></td>
<td><p><strong>false</strong> (default) -- Mock location disabled.<br />
<strong>true</strong> -- Mock location enabled</p></td>
</tr>
</tbody>
</table>

</div>

# Set Tracking in AppState

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.setTrackingInAppState(STATE);
```

</div>

</div>

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p><strong>Parameter</strong></p></th>
<th><p><strong>Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>STATE</p></td>
<td><p>GeoSpark.AppState.FOREGROUND (or)</p>
<p>GeoSpark.AppState.BACKGROUND (or)</p>
<p>GeoSpark.AppState.ALWAYS_ON</p></td>
</tr>
</tbody>
</table>

</div>

# Offline Location Tracking

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.offlineLocationTracking(Boolean);
```

</div>

</div>

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p><strong>Parameter</strong></p></th>
<th><p><strong>Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Boolean</p></td>
<td><p><strong>true</strong> (default) -- Offline location enabled.<br />
<strong>false</strong> -- Offline location disabled.</p></td>
</tr>
</tbody>
</table>

</div>

<div class="table-wrap">


# Accuracy filter
For enable accuracy filter for passive , active and reactive tracking

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.enableAccuracyEngine();
```

for disable accuracy filter

```
 GeoSpark.disableAccuracyEngine();
```

</div>

</div>


</div>