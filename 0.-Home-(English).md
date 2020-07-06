> This English document is deprecated. Please check the Korean document.

***

# RakeClient

_Read this in other languages: [한국어](https://github.com/skpdi/rake-document/wiki/0.-Home-(%ED%95%9C%EA%B5%AD%EC%96%B4)), [English](https://github.com/skpdi/rake-document/wiki/0.-Home-(English))_

**Rake** is a *light* library which allows to transfer logs *safely and easily* from a terminal to the server. 

Supports Android/ iOS/ Javascript

## Rake

<br/>

> **Rake:** 

> [verb used with object]
> : to gather or collect abundantly; to clear (a fire, embers) by stirring with a poker or the like, to gather, draw, or remove with a rake

<br/>

Rake is a client library that helps to transfer logs from the terminal applications (Android, iOS) and the web (WebApp, Hybrid) to the Rake server.  
Logs could be transferred easily by inserting one block of code. We adjusted the [Mixpanel](https://github.com/mixpanel), which is an opensource, as needed to implement Rake. 

Please refer to the [Shuttle API Document](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) for the **Sentinel Shuttle** instruction.
<br/>

### Why do we need to use Rake?

- **light weight:** It is light. It works on a separate thread in order not to affect the main thread. Moreover, unnecessary parts in the *mixpanel* were removed for the lightness.

- **fault-tolerant:** It is a fault-tolerant. The rake is constructed considering all the *Exceptions* including *Network Error.* All the logs are saved to the local database. If the local database is full, or the local database storage time for logs is timeout, the logs would be transferred to the server. Moreover, even though the process was failed, the logs would not be lost because they would be saved back to the local database. 

- **easy to use:** It is easy to use for developers to develop log transfer applications. The same information from all the terminals including `os`, `browser` would be automatically transferred even though a developer did not define to do so. Also, it is convenient because a developer can define fields that are always transferred to be automatically collected and transferred to the rake server using *SuperProperty*  from the application. Lastly, if you use `setBodyOf~` method, you can transfer only necessary information to the parameter without considering the log key value.  Log transferring error could be minimized because if there is not enough parameter during this process, there would be a compile error.

<br/>  
\* In the web setting, the logs *flush* immediately. This is because collected information (Javascript Object) disappears as page changes. Of course, it can be set not to *flush* immediately from the setting. 
\* The web does not support *Local Database*. This is because all the browsers do not support *local storage API*. 

<br/>

### RakeClient API Usage Guide

(1) Android

[Rake Android API Usage](https://github.com/skpdi/rake-document/wiki/1.-Rake-Android-(English))  
[Rake Android Example Project](https://github.com/skpdi/rake-android/tree/master/rake_example)

(2) iPhone

[Rake iPhone API Usage](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English))  
[Rake iPhone Example Project(Objective-C)](https://github.com/skpdi/rake-iphone/tree/master/rake-iOS-example-Objc)   
[Rake iPhone Example Project(Swift3~)](https://github.com/skpdi/rake-iphone/tree/master/rake-iOS-example-Swift)

(3) Web (Javascript)

[Rake Web API Usage](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English))  
[Rake Web Example Project](https://github.com/skpdi/rake-web/tree/master/example)

<br/>

### License

It follows **Apache V2** because Mixpanel which is used to develop Rake follows Apache V2. 
The whole document of licenses is linked below because applications which implement Rake Client using [Mixpanel](https://github.com/mixpanel) should mark whether it used library or not based on the license.
- [Apache V2](http://www.apache.org/licenses/LICENSE-2.0.html)
- [Mixpanel: iPhone](https://github.com/mixpanel/mixpanel-iphone/blob/master/LICENSE)
- [Mixpanel: Android](https://github.com/mixpanel/mixpanel-android/blob/master/LICENSE)
- [Mixpanel: JS](https://github.com/mixpanel/mixpanel-js/blob/master/LICENSE)
- [JSnappy (for prior to Rake 0.3)](https://code.google.com/p/jsnappy/source/browse/trunk/LICENCE.txt)

<br/>

### FAQ

#### 1. The logs cannot be found in Sentinel Dev Log Tailor.

-  Please check Server Response when calling `track`, `flush`. If the Server Response is `-1`, it means that a token value is wrong. 

<br/>

#### 2. In the google sheet, which fields are automated collection column? 

The fields listed below are automatically collected from the Rake based on the platform.

|Platform|Field Name|Hive Table Type|Description|Example|
|---|---|---|---|---|
|App / Web|base_time|string|Terminal standard Seoul Time|20150816231055760|
|App / Web|local_time|string|Terminal standard local Time|20150916231055760|
|App / Web|recv_time|string|Terminal standard receiving time|20150716231055760|
|App / Web|os_name|string|OS name||
|App / Web|os_verion|string|OS version||
|App / Web|resolution|string|Screen resolution(width * height)||
|App / Web|screen_width|string|Screen width||
|App / Web|screen_height|string|Screen height||
|App / Web|rake_lib|string|Rake Platform|web, android, iphone 중 1|
|App / Web|rake_lib_version|string|Rake Library version||
|App / Web|ip|string|IP||
|App / Web|recv_host|string|Log received server name||
|App / Web|token|string|Rake Token|20150716231055760|
|App / Web|log_version|string|Log schema version|15.06.23:1.5.29:9|
|App|app_release|string|Application Version||
|App|carrier_name|string|Network Provider||
|App|network_type|string|Network Type(Use wifi or not)|WIFI, NOT WIFI, UNKNOWN 중 1|
|App|language_code|string|Language code||
|App|device_id|string|Device unique ID(when dmpc is collected, device_id is excluded from auto collection)||
|App / Web|dmpc|string|AD ID for DMP|GAID or IDFA or DMP_UID|
|App|devic_model|string|Device model name|SNM-4105|
|Web|browser_name|string| Browser name | |
|Web|browser_version|string| Browser version | |
|Web|referrer|string| Former page URL | |
|Web|url|string| Current page URL | |
|Web|document_title|string| Current page Title | |  


<br/>

#### 3. What kinds of value does Device ID collect?

1. Android 

`Settings.Secure.ANDROID_ID`

> A 64-bit number (as a hex string)  is randomly generated when the user sets up the device for the first time and should remain constant for the lifetime of the user's device.  However, the value may change if a factory reset is performed on the device.

[Reference - Settings.Secure](http://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID)

The Device id value may change if a factory reset is performed on the device.

Note that before Android Oreo (8.0), ANDROID_ID was unique for each device, but from Oreo it was changed to a unique value for each app.

[Reference - Android Oreo Behavior Changes : Privacy Policy](https://developer.android.com/about/versions/oreo/android-8.0-changes#privacy-all)

2. iPhone

`UIDevice.identifierForVendor` (IDFV)

> An alphanumeric string that uniquely identifies a device to the app's vendor. (read-only)Edit

[Reference - UIDevice.identiferForVender](https://developer.apple.com/library/ios/documentation/uikit/reference/UIDevice_Class/Reference/UIDevice.html#//apple_ref/occ/instp/UIDevice/identifierForVendor)

 It returns the unique value of each device for the Vendor (e.g. it returns only the same value for an application of the package `com.skplanet..` )

3. Web

Does not collect Device ID.

<br/>

#### 4. What are the develop environment and live environment different from each other?

In short,

- In the develop environment, logs are *flush* immediately.
- There are two different types of token: a token for develop environment and a token for live environment. Therefore, it has to be set to a live token when you release the application. 
- Develop environment setting and live environment setting are different. If it is set to the develop environment, logs would be transferred to the *end-point* for develop. These logs would not be analyzed because those occur from the develop environment. On the contrary, if it is set to the live environment, logs would be transferred to the *end-point* for live.
**Therefore, if an application that is set to the develop setting is released to the market, the logs would be lost.**
  **On the other hand, if an application is developed in the live environment setting, wrong logs would be transferred to the real server so that there would be a significant error during the log analysis.** 
**Please make sure to set a token and a setting to the release/develop** 
<br/>

#### 5. Seems like big data in image or binary formats are not transferred
- Currently, there is a limit to 1 MB per one HTTP Request. Therefore, it is necessary to call `flush()` every time when you send a big pay load like the image.
<br/>

#### 6. Cannot see logs in Sentinel Dev Log Tailor
- Please confirm Server Response when you call `track`, `flush`. If the response is `-1`, you are using wrong token value.