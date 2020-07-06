> This English document is deprecated. Please check the Korean document.

***

_Read this in other languages: [한국어](https://github.com/skpdi/rake-document/wiki/1.-Rake-Android-(%ED%95%9C%EA%B5%AD%EC%96%B4))_

# Rake-Android

This document is an instruction for the newest **Rake-Android** version ([rake-android-0.7.0.jar](https://github.com/skpdi/rake-android/blob/master/release/jar/rake-android-0.7.0.jar)).

## Prerequisites
- Rake android is jar library.
- Rake android uses SQLite DB.
- Ensure that your Android app:
  - Targets API level 14 (ICS) or later
  - Obfuscation : When obfuscating the Android APK, Shuttle must be excluded from the obfuscation objects.

    `-keep class com.skplanet.pdp.sentinel.shuttle.** { *; }`

## Step 1: Include shuttle jar file

Download the **Sentinel-Shuttle**`jar` file from the _Sentinel_ website and add the file to `libs` folder. Please refer to [here](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) for the Shuttle instruction.

## Step 2: Include rake android library

Download the newest **Rake-Android** version and add that to `libs` folder. Please refer to [here](https://github.com/skpdi/rake-android/tree/master/release/jar) for the Rake android jar library.

## Step 3: Add permission

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## Option : How to collect AD ID automatically for DMP analysis

When using Google Advertising ID automatic collection function for SK Planet DMP analysis, the following additional settings should be made.

If the Shuttle library used with Rake has a field called dmpc, and you want to collect a log with the Google Advertising ID value automatically filled in the field, do the following:

- Additional Obfuscation : When obfuscating the Android APK, identifier class must be excluded from the obfuscation objects.

  `-keep public class com.google.android.gms.ads.identifier.** { *; }`

- Add library : Install the [Google Play Services SDK](https://developers.google.com/android/guides/setup) and import it into your project to collect the Google Advertising ID. If you’re using Gradle, you may choose to add identifier library to your dependencies:

   `implementation "com.google.android.gms:play-services-ads-identifier:17.0.0"`

## Step 4: Usage


**Rake** is used with **Sentinel-Shuttle**. **Shuttle** is _POJO_ (= _DTO_, _VO_) which helps to leave log corresponding to the format defined by a log designer. Since a **Token** used in **Rake** is given for each **Shuttle**, **Rake** cannot be used without **Shuttle**.

The example below describes how to use RakeAPI Instance at the Component such as Activity, Service where to leave the log. The following example is written in Activity for convenience reason but, when writing the real application source code, it is recommended to create Instance by calling `RakeAPI.getInstance()` from a class where `Application` is inherited from.

####  Java Example
When you are using Rake-Android on Java environment, you should implement like below. If you need a full example project, please refer to [Rake Android Example (Java)](https://github.com/skpdi/rake-android/tree/master/rake_example_java). 
 
```java
public class MainActivity extends AppCompatActivity implements View.OnClickListener {
    // Define Rake Token. You can get it from Sentinel site. Check if it is for DEV or LIVE.
    private final static String rakeToken = "your_rake_token";
    private RakeAPI rake = null;

...

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Create Rake Instance
        rake = RakeAPI.getInstance(getApplicationContext(),
                rakeToken,
                RakeAPI.Env.DEV /* or RakeAPI.Env.LIVE */,
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */);
        rake.setDmpMode(); // Use this method to activate DMP mode.
...
    }

    @Override
    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.button_track: 

                // Create your Shuttle instance.
                DiRakeClientTestAndroidSentinelShuttle shuttle = new DiRakeClientTestAndroidSentinelShuttle();

                // Add data to the shuttle.
                shuttle.ab_test_group("A");

                // Call track() to store your data.
                rake.track(shuttle.toJSONObject());
                break;
            case R.id.button_flush:
                // Call flush() to send stored data to a server.
                rake.flush();
                break;
            default:
                break;
        }
    }

    @Override
    protected void onPause() {
        // Calling flush() is recommended before your app get into background.
        rake.flush();

        super.onPause();
    }
}
```

#### Kotlin Example
When you are using Rake-Android on Kotlin environment, you should implement like below. If you need a full example project, please refer to [Rake Android Example (Kotlin)](https://github.com/skpdi/rake-android/tree/master/rake_example_kotlin). 
```kotlin
class MainActivity : AppCompatActivity(), View.OnClickListener {

    private var rake: RakeAPI? = null
    // Define Rake Token. You can get it from Sentinel site. Check if it is for DEV or LIVE.
    private val rakeToken = "your_rake_token"
...
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Create Rake Instance
        rake = RakeAPI.getInstance(applicationContext,
                rakeToken,
                RakeAPI.Env.DEV, /* or RakeAPI.Env.LIVE */
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */)
        rake.setDmpMode() // Use this method to activate DMP mode.

...
    }

    override fun onClick(v: View) {
        when (v.id) {
            R.id.button_track -> {
                // Create your Shuttle instance.
                val shuttle = DiRakeClientTestAndroidSentinelShuttle()

                // Add data to the shuttle.
                shuttle.ab_test_group("A")

                // Call track() to store your data.
                rake?.track(shuttle.toJSONObject())
            }

            R.id.button_flush -> {
                // Call flush() to send stored data to a server.
                rake?.flush()
            }

            else -> {
                return
            }
        }
    }

    override fun onPause() {
        // Calling flush() is recommended before your app get into background.
        rake?.flush()

        super.onPause()
    }
}
```


## Option : Use Multi rake instances

If you use multiple Rake Token to declare a multi-instance, use the following:

### Java Rake Multi instance
```java
public class MainActivity extends AppCompatActivity implements View.OnClickListener{
...
    private final static String rakeToken1 = "rake_token_1";
    private final static String rakeToken2 = "rake_token_2";
    private RakeAPI rake1 = null;
    private RakeAPI rake2 = null;
...
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        rake1 = RakeAPI.getInstance(getApplicationContext(),
                rakeToken1,
                RakeAPI.Env.DEV /* or RakeAPI.Env.LIVE */,
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */);

        rake2 = RakeAPI.getInstance(getApplicationContext(),
                rakeToken2,
                RakeAPI.Env.DEV /* or RakeAPI.Env.LIVE */,
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */);
      ...
   }
...
}
```

### Kotlin Rake Multi instance
```kotlin
class MainActivity : AppCompatActivity(), View.OnClickListener {
...
    private val rakeToken1 = "rake_token_1"
    private val rakeToken2 = "rake_token_2"
    private var rake1: RakeAPI? = null
    private var rake2: RakeAPI? = null
...
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        rake1 = RakeAPI.getInstance(applicationContext,
                rakeToken1,
                RakeAPI.Env.DEV, /* or RakeAPI.Env.LIVE */
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */)
        rake2 = RakeAPI.getInstance(applicationContext,
                rakeToken2,
                RakeAPI.Env.DEV, /* or RakeAPI.Env.LIVE */
                RakeAPI.Logging.ENABLE /* or RakeAPI.Logging.DISABLE */)
      ...
   }
...
}
```


## Next steps

**Principle:**

If `RakeAPI.track()` is called, log would be saved to SQLite DB. There are three ways that `flush` happens which are by explicitly calling `flush()`, by a scheduler running periodically(Default: 60 seconds), and when number of logs saved to DB is already more than a certain number at the moment of `track`. (Under the develop environment, `flush` is done as soon as `track`.)

**Example projects:**
- [Rake Android Example (Java)](https://github.com/skpdi/rake-android/tree/master/rake_example_java) 
- [Rake Android Example (Kotlin)](https://github.com/skpdi/rake-android/tree/master/rake_example_kotlin) 

**0.7.0 API guide:**
 - [0.7.0 Rake Android guide](http://skpdi.github.io/rake-android/0.7.0/com/rake/android/rkmetrics/RakeAPI.html)