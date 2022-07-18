# Listeners
You can also get the current status of listeners with the below method.
<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.getListenerStatus(success => {
// do something on success    
},
error => {
// do something on error
});
```

</div>

</div>

You only need to call these methods once, as these settings will be persisted across App sessions.

To listen for location updates, you can add event listeners:
```
Roam.startListener('location', (result) => {   
 // do something with location
 // access latitude with location.location.latitude
 // access longitude with location.location.longitude
 // access speed with location.location.speed
});
```
To listen for location received updates, you can add event listeners:
```
Roam.startListener('location_received', (result) => {   
 // do something with location
 // access latitude with result.location.latitude
 // access longitude with result.location.longitude
 // access speed with result.location.speed
});
```
To listen for trip status updates, you can add event listeners:
```
Roam.startListener('trip_status', (result) => {   
 // do something with trip_status
 // access latitude with result.latitude
 // access longitude with result.longitude
 // access speed with result.speed
 // access distance with result.distance
 // access duration with result.duration
 // access pace with result.pace
 // access tripId with result.tripId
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

//Stop location received updates
Roam.stopListener('location_received');  

//Stop trip updates
Roam.stopListener('trip_status');  

//Stop error updates
Roam.stopListener('error');  
```

# Toggle Event Flags

To listen to events on the server-side, you should enable events for the
user using the method
below.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.toggleEvents(geofence, trip, location, movingGeofence, success => {
// do something on success  
},
error => {
// do something on error
});
```

</div>

</div>

# Trips

Use the below code to create a trip directly from the SDK. Set
**Boolean** value `true` to create offline trip and `false` to create
online trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.createTrip(offline, success => {
// do something on success  
},
error => {
// do something on error
});
```

</div>

</div>

To get the active trips. Set **Boolean** value `true` to get offline
trips and `false` to get online trips.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.activeTrips(offline, success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

Use the below code to start the trip with the previously created trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.startTrip("TRIP-ID", "ROAM-TRIP-DESCRIPTION", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

Use the below code to pause the trip with the previously started trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.pauseTrip("TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

To resume the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.resumeTrip("TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

To stop the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.stopTrip("TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```
</div>

</div>

To get the trip summary.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
Roam.getTripSummary("TRIP-ID", success => {
// do something on success
// access distance with success.distance
// access duration with success.duration
// access total elevation gain with success.totalElevationGain
// access route array with success.route
// access activity inside route array with activity
// access altitude inside route array with altitude
// access latitude inside route array with latitude
// access longitude inside route array with activity
// access elevation gain inside route array with elevationGain
// access recorded timestamp inside route array with recordedAt
},
error => {
// do something on error
});
```

</div>

</div>

# Subscribe Trip Status

Subscribe to tripStatus using tripId to get real time trip status.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

```
//subscribe to trip status
Roam.subscribeTripStatus("Trip ID");
```
</div>
</div>

To stop receiving trip status updates, use the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

```
//unsubscribe to trip status
Roam.unSubscribeTripStatus("Trip ID");

//unsubscribe to all trip status
Roam.unSubscribeTripStatus();
```
</div>
</div>

# Accuracy Config

Set Accuracy Config

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

```
Roam.setTrackingConfig(accuracy, timeout, source, discardLocation,
success => {
console.log(JSON.stringify(success))
}, error => {
console.log(JSON.stringify(error))
)
})

//source should be set null for iOS
```
</div>
</div>

Get Accuracy Config

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

```
Roam.getTrackingConfig(success => {
console.log(JSON.stringify(success))
}, error => {
console.log(JSON.stringify(error))
})
```
</div>
</div>

Reset Accuracy Config

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

```
Roam.resetTrackingConfig(success => {
console.log(JSON.stringify(success))
}, error => {
console.log(JSON.stringify(error))
})
```
</div>
</div>









