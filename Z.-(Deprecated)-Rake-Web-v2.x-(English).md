
_Read this in other languages: [한국어](https://github.com/skpdi/rake-document/wiki/Z.-(Deprecated)-Rake-Web-v1.x-(한국어)), [English]((https://github.com/skpdi/rake-document/wiki/Z.-(Deprecated)-Rake-Web-v1.x-(English))_

***

## Rake-Java script

 This document is an instruction for the newest version of rake-javascript ([rake-javascript 2.0.0](https://github.com/skpdi/rake-javascript)).
 
<br/>

- [Basics](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#basics)
- [Usage: 1. Sentinel Shuttle](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#1-sentinel-shuttle)
- [Usage: 2-1. Snippet for Developers](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#2-1-snippet-for-developers)
- [Usage: 2-2. Snippet for GA Users](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#2-2-snippet-for-ga-users)
- [Usage: 3. API](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#3-api-usage)
- [Docs](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web#api-docs)

<br/>

## Basics

**Please read this section carefully**

- Like Google Analytics (GA), rake-javascript (RC-JS) would be loaded asynchronously and send page view logs or custom format logs to the Rake server.
- (**Important**) Enter `_$RAKE_ENV`  to classify the user environment

| Environment           | `_$RAKE_ENV` value | 
| ------------- |:--------------:|
| Send to Live server   | `LIVE`         |
| Send to Develop server   | `DEV`          |


- Download [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) from [Sentinel](https://sentinel.skplanet.com:9091/)
- (**Important**) `device_id`, `device_model` values would not be collected because it is impossible or hard to get those values from the browser ([automated collection field for each platform](https://github.com/skpdi/rake-document/wiki/0.-Home-(English)#2-in-the-google-sheet-which-fields-are-automated-collection-column))

> If it is the WebView setting, `device_id` value could be imported via communication with Native or  using *Android Rake* and *iPhone Rake* by transferring data to Native. 
> The other way is entering `device_id` value in the *shuttle* manually. In this case the format should be `string` to encrypt properly. For example, `{"device_id_from_web": "48FFAA"}` does not allow encryption. 
> (*Escaping* value could be encrypted but **not recommended**)

- IE 8/9 supports network communication between client and rake server using XDR. However, the Client page should also be HTTPS to send logs to HTTPS (Rake server) because of [XDR Limitation](https://blogs.msdn.microsoft.com/ieinternals/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds/).
- Sizes of asynchronously loaded scripts are different based on the browser types. This is because of Polyfill which is used to achieve browser compatibility. (global namespace would not be polluted because Polyfill is added using Webpack)

| Browser type | Script size  | Script name        | 
| ---------- |:--------------:|:------------------:|
| Modern     | **50 KB**      | rake.bundle.js     |
| IE 9       | **50 KB**      | rake.bundle-ie9.js |
| IE 8       | **264 KB**     | rake.bundle-ie8.js |

<br/>

## Usage

### 1. Sentinel Shuttle

**Rake** is used with **Sentinel-Shuttle**. **Shuttle** is *POJO* (= *DTO*, *VO*) which helps to leave log corresponding to a format defined by a log designer. Therefore, **Rake** cannot be used without **Shuttle**. 

Download [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) from [Sentinel](https://sentinel.skplanet.com:9091/) and add to html document using `<script>` tag. In the example below, let's suppose the name of Shuttle class is `MyAppShuttle`. 

<br/>

### 2-1. Snippet for Developers

This section is for developers. If you simply want to use Rake-javascript like GA for View Log, please read [2-2. Snippet for GA users](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#2-2-snippet-for-ga-users). 

Copy the code below and paste the snippet below in front of the application script.

Make sure to
- Set `_$RAKE_ENV` value to `LIVE` or `DEV` based on the environment. 
- Set `_$RAKE_TOKEN` value (**Check whether it is a develop token or a live token**)

```javascript
// This is the user environment value used in the snippet. Must set to 'DEV' for a develop environment and 'LIVE' for a live environment. 
var _$RAKE_ENV = 'DEV';
var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';

// This is the snippet to load RC-JS asynchronously. Copy and paste the code to the html. 
!function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);
RAKE.create({ token: _$RAKE_TOKEN });
```

For example, if the application script name is `app.bundle.js` and the shuttle file name is `MyAppShuttle.js`,

```html
<!DOCTYPE html>

<html>
  <body>
    ...
    ...

    <!-- Shuttle script loading -->
    <script src="/jquery/shuttle/MyAppShuttle.js"></script>
  
    <!-- RC-JS loading snippet-->
    <script>
    var _$RAKE_ENV = 'DEV';
    var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';
    
    !function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);
    RAKE.create({ token: _$RAKE_TOKEN });
    </script>

    <!-- Application script loading -->
    <script src="/jquery/app.bundle.js"></script>
    ...
  </body>
</html>
```

<br/>

### 2-2. Snippet for GA Users

If you want to see the View logs for each page without writing a java script, please refer to this section. For developers, please read [2-1. Snippet For Developers](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(English)#2-1-snippet-for-developers).

Copy the code below and paste the snippet below **after** Shuttle. 

Please make sure to 

- Set `_$RAKE_ENV` value to `LIVE` or `DEV` based on the environment. 
- Set `_$RAKE_TOKEN` value (**Check whether it is a develop token or a live token**) 
- `Shuttle` value of `RAKE.autoTrack` function should be the same as the Shuttle class name. For example, if the file name is `MyAppShuttle-1.59.1.js`, enter `MyAppShuttle` without the version value. 

```html
<script>

// User environment value used in the snippet. Must set to DEV for a develop environment and LIVE for a live environment. 
var _$RAKE_ENV = 'DEV';
var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';

// Snippet to load RC-JS asynchronously. Copy and paste it to the html document. 
!function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);

RAKE.autoTrack({
  token: _$RAKE_TOKEN,
  shuttle: MyAppShuttle,
});

</script>
```

For example, if the *shuttle* file name is `MyAppShuttle.js`,

```html
<!DOCTYPE html>

<html>
  <body>
    ...
    ...
  
    <!-- Shuttle script loading -->
    <script src="/jquery/shuttle/MyAppShuttle.js"></script>
    
    <!-- RC-JS loading snippet -->
    <script>
    var _$RAKE_ENV = 'DEV';
    var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';
    
    !function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);

    RAKE.autoTrack({
      token: window._$RAKE_TOKEN,
      shuttle: MyAppShuttle,
    });
    </script>

    ...
  </body>
</html>
```

In order to enter extracted cookie or query string value in Header and Body or not to transfer logs from a certain URL, you should add options to `RAKE.autoTrack` function like below. 
- **filters**: `URL_INCLUDES_ALL` type filter. Transfer the logs only if the URL match the character strings in the patterns.
- **converters**: `URL_QUERY_TO_PAYLOAD` enters query character string in URL in the Header or Body. `COOKIE_TO_PAYLOAD` enters cookie value in cookie_session field in the Header.

```javascript
RAKE.autoTrack({
  token: window._$RAKE_TOKEN,
  shuttle: MyAppShuttle,
  filters: [
    { type: 'URL_INCLUDES_ALL', patterns: ['localhost', 'index.html'] }
  ],
  converters: [
    { type: 'URL_QUERY_TO_PAYLOAD', from: 'userSession', to: '_$body.user_session' }, // Extract 'userSession' value from the QueryString in URL and insert to 'user_session' field in the body.
    { type: 'URL_QUERY_TO_PAYLOAD', from: 'userId', to: 'user_id' },                  // Extract 'userId' value from the QueryString in URL and insert 'user_id' fieled into the header.
    { type: 'COOKIE_TO_PAYLOAD', from: 'cookieSession', to: 'cookie_session' },       // Extract 'cookieSession' value from the browser cookie and insert into the 'cookie_session' field in the header
  ]
});
```

<br/>

### 3. API Usage 

This section is an instruction for using rake-javascript API within `app.bundle.js`
- Please refer to [Sentinel Document](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) for [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) instruction. 
- Please refer to [API Document](https://skpdi.github.io/rake-javascript/module-rake_Container.html) for the specific factors that each function of RC-JS receives. 


```javascript
// Set payload using Shuttle
const shuttle = new MyAppShuttle(); 
shuttle.setAction('view')
shuttle.setPageId('49E-FF01')
const myPayload = shuttle.getImmutableJSONObject(); 

// Set a server port using setServerPort before transferring the log data to the Rake server. 
// In order to change the port, call setServerPort before calling track (collect+flush) function - in other words, before sending log data. 
// (If you do not call setServerPort, 8443 port which is a default port would be used)
RAKE.setServerPort(1234)

// Transfer data using 'window.RAKE' object which was created while snippet was loaded.
// successCallback is called when transferring is successful, and failureCallback is called when transferring is failed. 
// If transfer time exceeds the time limit (millis) set by timeoutMillis value, failureCallback would be called as it would assume transferring is failed. 
RAKE.track({
  payload: myPayload,
  timeoutAsMillis: 15000,
  successCallback: function() { console.log('USER SUCCESS CALLBACK') },
  failureCallback: function() { console.log('USER FAILURE CALLBACK') }
})
```

If a network expense is too expensive, you can store the logs to memory and transfer the logs several times. 

- **track**:  Store the payload in the memory and transfer immediately (*track*=*collect*+*flush*)
- **collect**: Store the payload in the memory as a list format
- **flush**: Transfer the payload

```javascript
const shuttle = new MyAppShuttle(); 

// Set the port of address where to transfer the logs using setServerPort before transferring the logs. 
// RAKE.setServerPort(1234)

shuttle.setAction('view')
shuttle.setPageId('49E-FF01')
RAKE.collect({
  payload: myShuttle.getImmutableJSONObject(),
})

shuttle.setAction('click')
shuttle.setPageId('SIDEBAR')
RAKE.collect({
  payload: myShuttle.getImmutableJSONObject(),
})

// Transfer
RAKE.flush({
 timeoutAsMillis: 15000,
 successCallback: function() { console.log('USER SUCCESS CALLBACK') },
 failureCallback: function() { console.log('USER FAILURE CALLBACK') }
})
```

<br/>

### API Docs

- [API Docs for 2.0.0](https://skpdi.github.io/rake-javascript/module-rake_Container.html)
- [API Docs for 1.0 ~ 1.5 (old version)](https://github.com/skpdi/rake-document/wiki/Z.-(Deprecated)-Rake-Web-v1.x-(한국어))
