# Project Rubric

## Common Project Requirements
[ ] Conforms to Android Nanodegree General Guidelines   *(Reviewer Discretion)*

[X] Written solely in Java.

[X] Utilizes stable release versions of all libraries.

## Core Platform Development
[X] Integrates a third-party library.

&nbsp;&nbsp;&nbsp;Timber  
&nbsp;&nbsp;&nbsp;ButterKnife  
&nbsp;&nbsp;&nbsp;MaterialDateRangePicker  
&nbsp;&nbsp;&nbsp;GSON  
&nbsp;&nbsp;&nbsp;Stetho  
&nbsp;&nbsp;&nbsp;Crashlytics  

[X] App validates all input from servers and users.  

[X] App includes support for accessibility.  (App uses Content descriptions)

[X] App keeps all strings in strings.xml.   

[X] App provides a widget for the home screen.  
 
## Google Play Services
[X] App integrates two or more Google services.  
&nbsp;&nbsp;&nbsp; Location     
&nbsp;&nbsp;&nbsp; Maps   
[X] If Location used the app uses the device's location.
[X] App does not use Admob.  
[X] Analytics not used.  
[X] Maps is used and provides compass rose and dynamic zoom levels.  
[X] Identity is not used. 

## Material Design  
[X] App them extends AppCompat.    
[X] App uses an app bar and associated toolbars. (Up button navigation and menus)  
[X] App uses standard transitions between activities. (Animated slide in/out)  

## Building  
[X] App builds from a clean repository with no additional configuration.  
[X] App builds and deploys using installRelease Gradle task.  
[X] App is equipped with signing configuration, and the keystore and passwords are included in the repository. Keystore is referred to by a relative path.  (*TODO* add keystore to github repo)  
[X] All app dependencies are managed by Gradle.  

## Data Persistence  
[X] App stores data locally by implementing a ContentProvider. No third party frameworks or persistence libraries are used.  

***

Must implement at least one of the these three:

[ ] If app regularly pulls or sends data to/from a web srvice or API, app updates data in its cache using a SyncAdapter or JobDispatcher.  

[X] If app needs to pull or send data to/from a web service or API only once, or on a per request basis the app uses an **IntentService** to do so.  
&nbsp;&nbsp;&nbsp; App uses three services:  
 &nbsp;&nbsp;&nbsp;(1) FusedLocationService which is not an Intent Service but binds to an activity when the app is started and unbinds and promotes to a foreground service when the app is paused with tracking enabled.  
&nbsp;&nbsp;&nbsp;(2) **LocationProcessorService is an Intent Service** which processes raw location samples received from the FusedLocationService.  
&nbsp;&nbsp;&nbsp;(3) **TrackMeWidgetService an Intent Service** that is updated when the user starts or stops tracking.  
 
[X] Short on demand requests are implemented using AsyncTasks.  
&nbsp;&nbsp;&np; **App uses AsyncTasks** for:  
&nbsp;&nbsp;&nbsp;(1) Deleting trips  
&nbsp;&nbsp;&nbsp;(2) Emailing (sharing) trip log and trip plot data.  
&nbsp;&nbsp;&nbsp;(3) Updating database when user marks a trip as favorite.  

***

[X] App uses a Content Provider and Loaders to move data into its view.  

[X] Room is not used.  



