# Implementation Details

## Tracking Service
The tracking service is implemented in the *FusedLocationService* class which is part of the debug and release build variants. As the class name implies the service relies on the gms provided FusedLocationProviderClient which uses a combination of location finding technologies, when available, to provide the location of the user's device. 

The user's location is determined every 5 seconds presuming the most common usage of the app will be in a motorized vehicle. If the user is traveling at 40 miles per hour, the vehicle is then moving 59 feet per second corresponding to movement of 300 feet during the sampling period.  The higher the sampling rate the more closely the plot of the vehicle track plot will follow the road, but of course comes with more drain on the battery. See discussion on battery usage below.  

When the app is running in the foreground (the user can see the trip being plotted on the map) the location service is bound to the hosting activity and generates samples that are saved to the database and plotted on the map. If the user pauses the app using the Home Screen button without stopping the tracking function, the location service is promoted to a foreground service where location sampling continues at the 12 sample per minute sampling rate.  As a foreground service the Android OS does not restrict the sampling rate as would occur if the service remained as a background service. See [Background Location Limits](https://developer.android.com/about/versions/oreo/background-location-limits).

While the service is in the foreground a notification is posted to the device's notification tray. The notification signals that the service is running and provides a mechanism for the user to either stop the service or open the app's tracking view to see the plotted trip that is in progress.

The tracking service receives a location update from the FusedLocationProvideClient and then sends the sample to the *LocationProcessorService* where the sample is filtered, associated with a trip, used to compute trip meta-data, and saved to the database before being broadcast to be received by a plotting function if the app is in the foreground.

## Battery Monitoring  
As discussed in the README tracking the user with a high degree of accuracy consumes battery power. To ensure the device does not drain the battery completely, the battery is monitored and active tracking is aborted when the device goes into a low battery state which corresponds to 15% remaining battery capacity.  

When in a low battery state, the menu to access starting a new trip is disabled and any currently running location service is terminated. If the app is paused and the location/tracking service is running in the foreground, the tracking service is also stopped. Once the user re-opens the app to the New Trip tracking screen, the user is notified the track was aborted and the user must exit the screen.  If the battery has since been charged the user can re-start the trip tracking service.

## Mock Build Variant


## Database


## Areas For Improvement

### Material UI

### Loaders

### Foreign Keys

### Test





