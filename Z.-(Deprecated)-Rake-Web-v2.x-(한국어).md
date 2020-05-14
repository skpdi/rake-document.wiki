
_Read this in other languages: [한국어](https://github.com/skpdi/rake-document/wiki/Z.-(Deprecated)-Rake-Web-v1.x-(한국어)), [English]((https://github.com/skpdi/rake-document/wiki/Z.-(Deprecated)-Rake-Web-v1.x-(English))_

***

이 문서는 [rake-javascript 2.0.0](https://github.com/skpdi/rake-javascript) 의 사용법에 대해서 설명합니다.

<br/>

- [Basics](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#basics)
- [Usage: 1. Sentinel Shuttle](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#1-sentinel-shuttle)
- [Usage: 2-1. Snippet for Developers](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-1-snippet-for-developers)
- [Usage: 2-2. Snippet for GA Users](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-2-snippet-for-ga-users)
- [Usage: 3. API](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#3-api-usage)
- [Docs](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web#api-docs)

<br/>

## Basics

**아래 내용을 꼭 읽기를 권장합니다**

- rake-javascript (이하 RC-JS) 는 Google Analytics (이하 GA) 와 동일하게 비동기로 로딩되어 page view 또는 custom format 로그를 전송
- (**중요**) 사용자 환경 구분을 위해 `_$RAKE_ENV` 를 입력받음

| 환경           | `_$RAKE_ENV` 값 | 
| ------------- |:--------------:|
| 상용서버로 전송   | `LIVE`         |
| 개발서버로 전송   | `DEV`          |


- [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 은 [Sentinel](https://sentinel.skplanet.com:9091/) 에서 다운받아 사용함 
- (**중요**) `device_id`, `device_model` 값은 Browser 에서 얻기 불가능하거나 어려우므로 수집하지 않음 ([플랫폼별 자동수집필드](https://github.com/skpdi/rake-document/wiki/0.-Home-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-%EA%B5%AC%EA%B8%80-%EC%8B%9C%ED%8A%B8%EC%97%90%EC%84%9C-%EC%96%B4%EB%96%A4-%ED%95%84%EB%93%9C%EB%93%A4%EC%9D%B4-%EC%9E%90%EB%8F%99%EC%88%98%EC%A7%91-%EC%BB%AC%EB%9F%BC%EC%9D%B8%EA%B0%80%EC%9A%94))

> WebView 라면 Native 와의 통신을 이용해 `device_id` 값을 가져오거나, 데이터를 Native 로 넘겨 *Android*, *iPhone* 용 Rake 를 이용해 전송할 수 있습니다. 
> 다른 방법으로는 직접 `device_id` 값을 *shuttle* 에 입력할 수 있습니다. 다만 이 경우 포맷은 `string` 이여야 올바르게 암호화가 됩니다. 예를 들어 `{"device_id_from_web": "48FFAA"}` 는 암호화를 지원하지 않습니다. 
> (*escaping* 된 값의 경우 가능하나, **권장하지 않습니다**)

- IE 8/9 는 XDR 을 이용해 지원합니다. 다만 [XDR Limitation](https://blogs.msdn.microsoft.com/ieinternals/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds/) 때문에 HTTPS (Rake Server) 로 전송하려면, Client 페이지 또한 HTTPS 여야 합니다.
- 비동기로 로딩되는 스크립트의 사이즈는 브라우저 종류에 따라 다르며 이는 브라우저 호환성을 맞추기 위한 Polyfill 때문입니다. (Webpack 을 이용해 Polyfill 을 추가하므로 global namespace 를 오염시키지 않음)

| 브라우저 종류 | 스크립트 사이즈   | 스크립트 이름        | 
| ---------- |:--------------:|:------------------:|
| Modern     | **50 KB**      | rake.bundle.js     |
| IE 9       | **50 KB**      | rake.bundle-ie9.js |
| IE 8       | **264 KB**     | rake.bundle-ie8.js |


웹의 경우엔 즉시 flush 됩니다. 이는 페이지가 전환되면 가지고 있는 정보(Javascript Object)가 사라지기 때문입니다. 혹은 설정을 통해서 즉시 flush 되지 않도록 변경할 수 있습니다.


<br/>

## Usage

### 1. Sentinel Shuttle

**Rake** 는 **Sentinel-Shuttle** 과 같이 사용됩니다. **Shuttle** 은 로그 디자이너가 정의한 포맷에 맞게끔 로그를 남길 수 있도록 도와주는 *POJO* (= *DTO*, *VO*) 입니다. 따라서 **Shuttle** 없이는 **Rake** 를 사용할 수 없습니다. 

[Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 을 [Sentinel](https://sentinel.skplanet.com:9091/) 에서 다운받아 `<script>` 태그를 이용해 추가합니다. 이 예제에서는 Shuttle 클래스의 이름이 `MyAppShuttle` 이라 가정하겠습니다.

<br/>

### 2-1. Snippet for Developers

이 섹션은 개발자를 위한 섹션입니다. 단순히 View Log 를 위해 GA 처럼 사용하길 원한다면, [2-2. Snippet for GA Users](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-2-snippet-for-ga-users) 를 읽어주세요.

아래 코드를 카피하고 아래의 스니펫을 애플리케이션 스크립트 앞쪽에 붙여넣기 해 주세요. 이 때,

- `_$RAKE_ENV` 값을 환경에 맞게 `LIVE` 또는 `DEV` 로 설정해주세요 
- `_$RAKE_TOKEN` 값을 세팅해주세요 (**개발토큰인지 상용토큰인지 확인하여**) 

```javascript
// snippet 에서 사용하는 사용자 환경 값입니다. 개발환경일 경우 `DEV` 상용환경일 경우 반드시 `LIVE` 를 세팅해주세요.
var _$RAKE_ENV = 'DEV';
var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';

// RC-JS 를 비동기로 로딩하는 snippet 입니다 카피해서 추가해주세요.
!function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);
RAKE.create({ token: _$RAKE_TOKEN });
```

예를 들어 애플리케이션 스크립트의 이름이 `app.bundle.js` 고 *shuttle* 파일의 이름이 `MyAppShuttle.js` 라면 

```html
<!DOCTYPE html>

<html>
  <body>
    ...
    ...

    <!-- Shuttle 스크립트 로딩 -->
    <script src="/jquery/shuttle/MyAppShuttle.js"></script>
  
    <!-- RC-JS 로딩 스니펫 -->
    <script>
    var _$RAKE_ENV = 'DEV';
    var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';
    
    !function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);
    RAKE.create({ token: _$RAKE_TOKEN });
    </script>

    <!-- Application 스크립트 로딩 -->
    <script src="/jquery/app.bundle.js"></script>
    ...
  </body>
</html>
```

<br/>

### 2-2. Snippet for GA Users

만약 Javascript 작성 없이, 페이지별로 View 로그만 보고 싶다면 이 섹션을 참고해주세요. 개발자라면 [2-1. Snippet For Developers](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-1-snippet-for-developers) 을 읽어주세요.

아래 코드를 카피하고 아래의 스니펫을 Shuttle **뒤에** 붙여넣기 해 주세요. 이 때,

- `_$RAKE_ENV` 값을 환경에 맞게 `LIVE` 또는 `DEV` 로 설정해주세요 
- `_$RAKE_TOKEN` 값을 세팅해주세요 (**개발토큰인지 상용토큰인지 확인하여**) 
- `RAKE.autoTrack` 함수의 `shuttle` 값을 Shuttle 클래스 이름과 동일하게 해주세요. 예를 들어 파일 이름이 `MyAppShuttle-1.59.1.js` 라면 버전값을 제거한 `MyAppShuttle` 을 입력해주시면 됩니다.

```html
<script>

// snippet 에서 사용하는 사용자 환경 값입니다. 개발환경일 경우 `DEV` 상용환경일 경우 반드시 `LIVE` 를 세팅해주세요.
var _$RAKE_ENV = 'DEV';
var _$RAKE_TOKEN = 'my-dev-token-instead-of-live-token';

// RC-JS 를 비동기로 로딩하는 snippet 입니다 카피해서 추가해주세요.
!function(e,t){function n(){var e=navigator.userAgent.toLowerCase();return e.indexOf("msie")!=-1&&parseInt(e.split("msie")[1])}function r(e,t){e[t]=function(){e.push([t].concat(Array.prototype.slice.call(arguments,0)))}}try{var o,s="RAKE";if("DEV"===_$RAKE_ENV)o="https://pg.rake.skplanet.com:8443/log/static/js/rake/current/";else{if("LIVE"!==_$RAKE_ENV)throw Error("Invalid $_RAKE_ENV: "+_$RAKE_ENV);o="https://rake.skplanet.com:8443/log/static/js/rake/current/"}if(window.XMLHttpRequest&&"withCredentials"in new XMLHttpRequest)o+="rake.bundle.js";else if(8==n())o+="rake.bundle-ie8.js";else{if(9!=n())throw new Error("Unsupported IE version: "+n());o+="rake.bundle-ie9.js"}var i="_$SV",a="_$cb";if(t[i])console.warn("RAKE snippet is already initialized");else{window[s]=t;var c,l,p,u;c=e.createElement("script"),c.type="text/javascript",c.async=!0,c.src=o,l=e.getElementsByTagName("script")[0],l.parentNode.insertBefore(c,l);var E=t;for(p=["create","remove","track","collect","flush"],u=0;u<p.length;u++)r(E,p[u]);t[i]=1,t[a]=function(e){window[s]=e}}}catch(e){console&&console.log&&(console.log("Failed to execute RAKE snippet due to"),console.log(e))}}(document,window[window.RAKE]||[]);

RAKE.autoTrack({
  token: _$RAKE_TOKEN,
  shuttle: MyAppShuttle,
});

</script>
```

예를 들어 *shuttle* 파일의 이름이 `MyAppShuttle.js` 라면 

```html
<!DOCTYPE html>

<html>
  <body>
    ...
    ...
  
    <!-- Shuttle 스크립트 로딩 -->
    <script src="/jquery/shuttle/MyAppShuttle.js"></script>
    
    <!-- RC-JS 로딩 스니펫 -->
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

특정 URL 에서만 로그를 전송을 하지 않거나, 쿠키나 쿼리스트링 값을 추출해서 Header, Body 에 넣고 싶다면 아래와 같이 `RAKE.autoTrack` 함수에 옵션을 추가하면 됩니다.

- **filters**: `URL_INCLUDES_ALL` 타입의 필더가 있습니다. 패턴에 있는 문자열과 URL 이 모두 매칭될 경우에만 전송합니다
- **converters**: `URL_QUERY_TO_PAYLOAD` 는 URL 에 있는 쿼리 문자열을 Header 또는 Body 에 입력합니다. `COOKIE_TO_PAYLOAD` 값은 쿠키값을 입력합니다.


```javascript
RAKE.autoTrack({
  token: window._$RAKE_TOKEN,
  shuttle: MyAppShuttle,
  filters: [
    { type: 'URL_INCLUDES_ALL', patterns: ['localhost', 'index.html'] }
  ],
  converters: [
    { type: 'URL_QUERY_TO_PAYLOAD', from: 'userSession', to: '_$body.user_session' }, // URL 에서 QueryString 중 `userSession` 값을 추출하여 body 의 `user_session` 필드에 삽입
    { type: 'URL_QUERY_TO_PAYLOAD', from: 'userId', to: 'user_id' },                  // URL 에서 QueryString 중 `userId` 값을 추출하여 header 의 `user_id` 필드에 삽입
    { type: 'COOKIE_TO_PAYLOAD', from: 'cookieSession', to: 'cookie_session' },       // 브라우저 쿠키에서 `cookieSession` 값을 추출하여 header 의 `cookie_session` 필드에 삽입
  ]
});
```

<br/>

### 3. API Usage 

이제 `app.bundle.js` 내에서 rake-javascript API 사용법을 설명하겠습니다. 
- [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 사용법은 [Sentinel Document](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) 을 참조해주세요
- RC-JS 의 각 함수가 받는 구체적인 인자는 [API Document](https://skpdi.github.io/rake-javascript/module-rake_Container.html) 를 참조해주세요


```javascript
// shuttle 을 이용해 payload 를 세팅합니다
const shuttle = new MyAppShuttle(); 
shuttle.setAction('view')
shuttle.setPageId('49E-FF01')
const myPayload = shuttle.getImmutableJSONObject(); 

// 로그 데이터를 전송하기 전에 setServerPort 로 서버의 port 를 설정할 수 있습니다.
// port 를 변경하기 원한다면 track(collect + flush) 함수를 호출하기 전(로그 데이터를 전송하기 전)에 setServerPort 를 호출해야 합니다.
// (setServerPort를 호출하지 않는다면 default port 인 8443 port 를 이용하게 됩니다.)
RAKE.setServerPort(1234)

// 스니펫이 로딩될 때 `window.RAKE` 객체가 생성되었고, 이를 이용해 데이터를 전송합니다
// successCallback 은 전송이 성공했을때 호출되고, failureCallback 은 실패했을때 호출됩니다
// timeoutMillis 값으로 지정된 시간을 초과하면 (millis) 실패로 간주되어 failureCallback 이 호출됩니다
RAKE.track({
  payload: myPayload,
  timeoutAsMillis: 15000,
  successCallback: function() { console.log('USER SUCCESS CALLBACK') },
  failureCallback: function() { console.log('USER FAILURE CALLBACK') }
})
```

만약 네트워크 비용이 아깝다면, 여러번 로그를 메모리에 적재했다가 전송할 수 있습니다. 

- **track**: 페이로드를 메모리에 적재하고 바로 전송합니다 (*track* = *collect* + *flush*)
- **collect**: 페이로드를 리스트 형태로 메모리에 쌓습니다
- **flush**: 페이로드를 전송합니다

```javascript
const shuttle = new MyAppShuttle(); 

// setServerPort 를 통해 전송하기 전, 로그를 보낼 주소의 port 를 지정할 수 있습니다.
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

// 전송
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
