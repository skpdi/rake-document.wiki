## Basics

**아래 내용을 꼭 읽기를 권장합니다**

- rake-javascript (이하 RC-JS) 는 Google Analytics (이하 GA) 와 동일하게 비동기로 로딩되어 page view 또는 custom format 로그를 전송
- (**중요**) 사용자 환경 구분을 위해 `_$RAKE_ENV` 를 입력받음

| 환경           | `_$RAKE_ENV` 값 | 
| ------------- |:--------------:|
| 상용서버로 전송   | `LIVE`         |
| 개발서버로 전송   | `DEV`          |


- [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 은 [Sentinel](http://sentinel.skplanet.com:8080/) 에서 다운받아 사용함 
- (**중요**) `device_id`, `device_model` 값은 Browser 에서 얻기 불가능하거나 어려우므로 수집하지 않음 ([플랫폼별 자동수집필드](https://github.com/skpdi/rake-document/wiki/0.-Home-(%ED%95%9C%EA%B5%AD%EC%96%B4)#2-%EA%B5%AC%EA%B8%80-%EC%8B%9C%ED%8A%B8%EC%97%90%EC%84%9C-%EC%96%B4%EB%96%A4-%ED%95%84%EB%93%9C%EB%93%A4%EC%9D%B4-%EC%9E%90%EB%8F%99%EC%88%98%EC%A7%91-%EC%BB%AC%EB%9F%BC%EC%9D%B8%EA%B0%80%EC%9A%94))

> WebView 라면 Native 와의 통신을 이용해 `device_id` 값을 가져오거나, 데이터를 Native 로 넘겨 *Android*, *iPhone* 용 Rake 를 이용해 전송할 수 있습니다. 
> 다른 방법으로는 직접 `device_id` 값을 *shuttle* 에 입력할 수 있습니다. 다만 이 경우 포맷은 `string` 이여야 올바르게 암호화가 됩니다. 예를 들어 `{"device_id_from_web": "48FFAA"}` 는 암호화를 지원하지 않습니다. 
> (*escaping* 된 값의 경우 가능하나, **권장하지 않습니다**)

- XHR을 지원하지 않는 브라우져를 위해서 XDR 을 이용해 지원합니다. 다만 [XDR Limitation](https://blogs.msdn.microsoft.com/ieinternals/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds/) 때문에 HTTPS (Rake Server) 로 전송하려면, Client 페이지 또한 HTTPS 여야 합니다.

- 비동기로 로딩되는 스크립트의 사이즈는 브라우저 종류에 따라 다르며 이는 브라우저 호환성을 맞추기 위한 Polyfill 때문입니다.

| 브라우저 종류  | 스크립트 사이즈   |  스크립트 이름         | 
| ---------- |:--------------:|:------------------:|
| Modern     | **25 KB**      | rake.bundle.js     |
| IE 9, 10   | **25 KB**      | rake.bundle-ie.js  |
| IE 8       | **47 KB**      | rake.bundle-ie8.js |

## Usage

### 1. Sentinel Shuttle

**Rake** 는 **Sentinel-Shuttle** 과 같이 사용됩니다. **Shuttle** 은 로그 디자이너가 정의한 포맷에 맞게끔 로그를 남길 수 있도록 도와주는 *POJO* (= *DTO*, *VO*) 입니다. 따라서 **Shuttle** 없이는 **Rake** 를 사용할 수 없습니다. 

[Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 을 [Sentinel](http://sentinel.skplanet.com:8080/) 에서 다운받아 `<script>` 태그를 이용해 추가합니다. 이 예제에서는 Shuttle 클래스의 이름이 `MyAppShuttle` 이라 가정하겠습니다.

### 2. Snippet
Snippet 코드를 통해서 비동기로 로딩되는 RC-JS의 동작을 제어할 수 있습니다.

#### 2-1. Snippet 사용방법
아래 Snippet 코트를 Copy하여 애플리케이션 스크립트 상단에 넣어주세요.

```javascript
// RC-JS를 비동기로 로딩하는 snippet 입니다.
<!-- start RC-JS --><script type="text/javascript">
(function () {function a(r,e,$){return e in r?Object.defineProperty(r,e,{"value":$,"enumerable":!0,"configurable":!0,"writable":!0}):r[e]=$,r}var j=function(e){return e.userAgent.toLowerCase()};var l=function(e){var r=e.userAgent;return"Netscape"===e.appName&&r.indexOf("trident")>-1||r.indexOf("msie")>-1||r.indexOf("edge")>-1};var k=function(e){return e.indexOf("msie")<0?0:parseInt(e.split("msie")[1],10)};var b="RAKE";var f="_$OPTIONS";var g="_$loaded";var i="_$cb";var c="_$RAKE_ENV";var h="_$SV";var d="_$RAKE_MODE";var m=function(e,t){var r=!(arguments.length>2&&arguments[2]!==undefined)||arguments[2],$={};for(var o in e)e.hasOwnProperty(o)&&($[o]=e[o]);for(var n in t)t.hasOwnProperty(n)&&(r?$[n]=t[n]:e[n]=t[n]);return r?$:e};var n="1.0",o="rake.bundle.js",p="rake.bundle-ie8.js",q="rake.bundle-ie.js",e=function(r,e){return{"init":function($){e[h]||(function(){var r,$=arguments.length>0&&arguments[0]!==undefined?arguments[0]:{};m(e,(a(r={},g,!1),a(r,f,$[f]||{}),a(r,d,$[d]||[]),a(r,c,$[c]||"LIVE"),a(r,h,n),a(r,i,function(){}),r),!1)}($),function(){if(!r.getElementById(b)){var $=r.createElement("script"),t=r.getElementsByTagName("script")[0];$.id=b,$.type="text/javascript",$.async=!0,$.src=function(r){var e="DEV"===r?"https://pg.rake.skplanet.com:8443/log/static/js/rake/new/current":"LIVE"===r?"https://rake.skplanet.com:8443/log/static/js/rake/new/current":"",$=window.navigator,t=$.appName,c=j($),n="".concat(e,"/").concat(o);if(l({"userAgent":c,"appName":t})){var i=k(c);8===i?n="".concat(e,"/").concat(p):i>8&&i<11&&(n="".concat(e,"/").concat(q))}return n}(e[c]),t.parentNode.insertBefore($,t)}}(),function(){if(!e[g])for(var r=["track","flush","create","remove","collect","autoTrack","setServerURL","setServerPort","excludeAutoProperties"],$=function($,t){var c=r[$];e[c]=function(){var r=Array.prototype.slice.call(arguments,0),$=[c];$=$.concat(r),e.push($)}},t=0,c=r.length;t<c;t++)$(t,c)}(),window[b]=e)}}}(document,window[b]||[]);window.snippet=e;})();
snippet.init();
</script><!-- end RC-JS -->
```
#### 2-2. Snippet 옵션
Snippet의 옵션을 통해서 RC-JS 동작을 제어합니다.

- `_$RAKE_ENV` 값을 환경에 맞게 `LIVE` 또는 `DEV` 로 설정해주세요. 기본값은 `LIVE` 입니다.
- `_$RAKE_MODE`는 RC-JS + α 의 기능을 합니다. 
- `_$OPTIONS`은 RC-JS에 Option값을 제공하여 동작에 필요한 값을 이용할 수 있습니다.

```javascript
// 아래 스니펫 코드 사용 예입니다.
snippet.init({
  _$RAKE_ENV: 'DEV'
  _$RAKE_MODE: ['DMP']
  _$OPTIONS: {
    isBeacon: true
  }
})
```

#### 2-3. Snippet 옵션을 통한 RC-JS 기능
1) DMP 기능
- `DMP` 기능을 사용하기 위해서 _$RAKE_MODE에 `DMP`를 추가합니다.
- `DMP` 모듈을 사용시 기본적으로 pixel API를 호출하여 `dmp_uid`를 발급 받습니다. 이후 getuid API를 통해서 `DMP`에서 발급된 `dmp_uid`를 localStorage에 저장합니다.
- `dmp_uid`를 헤더에 저장하여 보내기 위해서 Rake instance 생성에 반드시 `isDMP`을 넣어야 합니다. (이유: 멀티 인스턴스를 지원하기 때문)

```javascript
RAKE.create({
    token: '',
    isDMP: true
});
```
- 자체적으로 도메인의 비실명 쿠키 UID를 운영하고 쿠키 싱크를 사용하는 경우, _$OPTIONS 필드에 2가지 값을 `nid`, `uid`를 넣고, `isCookieSync`을 설정합니다.

  * isCookieSync: true // 쿠키 싱크 동작 on/off 제어
  * nid: '' // 제휴사 식별자
  * uid: '' // 제휴사가 관리하는 사용자 식별자

2) Beacon 기능
- RC-JS는 XDR, XHR을 이용하여 브라우져의 지원 사항에 맞춰서 데이터를 전송합니다.
- `Beacon`은 Page 전환 시, 전송 요청이 취소되는 브라우져의 특징을 보안하여 `Beacon` 으로 전송 시의 로그 전송을 보장합니다.
- $OPTIONS 필드에 `isBeacon`을 true로 설정하면, 기본 전송을 `Beacon` 모드로 전송합니다. true 값이지만 지원하지 않는 브라우져(IE)에서는 XDR 혹은 XHR로 전송이 됩니다.

### 3. Rake API
`app.bundle.js` 내에서 rake-javascript API 사용법을 설명하겠습니다. 
- [Shuttle](https://github.com/skpdi/sentinel-document/blob/master/Sentinel-Shuttle.md) 사용법은 [Sentinel Document](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) 을 참조해주세요.

- API 사용 전, 셔틀을 인스턴스화하여 payload를 저장합니다.
```javascript
<script src="/shuttle/MyAppShuttle.js" />

// shuttle 을 이용해 payload 를 세팅합니다
const shuttle = new MyAppShuttle(); 
shuttle.setAction('view')
shuttle.setPageId('49E-FF01')
const myPayload = shuttle.getImmutableJSONObject(); 
```

1) create
- Rake 인스턴스를 생성한다.
- Parameters

| 키    | 설명   |  필수         | 타입
| ---------- |:--------------:|:------------------:|:------------------:|
| instanceAlias     | Rake 인스턴스명       | X     |String     |
| token             | 토큰                 | O    | String     |
| isDMP             | DMP 인스턴스 유무      | X    |Boolean     |
- 예제
```javascript
RAKE.create({
    token: '',
    isDMP: true,
    instanceAlias: 'TEMP'
});
```
2) autoTrack
- 인스턴스 생성 + 전송 한다.
- Parameters

| 키    | 설명   |  필수         | 타입
| ---------- |:--------------:|:------------------:|:------------------:|
| shuttle           | 셔틀      | X     |String     |
| token             | 토큰                 | O    | String     |
| filters             | URL_INCLUDES_ALL 타입의 필더가 있습니다. 패턴에 있는 문자열과 URL 이 모두 매칭될 경우에만 전송합니다      | X    |Array     |
| converters             | URL_QUERY_TO_PAYLOAD 는 URL 에 있는 쿼리 문자열을 Header 또는 Body 에 입력합니다. COOKIE_TO_PAYLOAD 값은 쿠키값을 입력합니다.      | X    |Boolean     |

- 예제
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

3) track
- 페이로드를 메모리에 적재하고 바로 전송합니다 (track = collect + flush)
- Parameters

| 키    | 설명   |  필수         | 타입
| ---------- |:--------------:|:------------------:|:------------------:|
| payload                    | shuttle 을 이용한 payload         | O     | Object     |
| timeoutAsMillis            | 전송 waiting time      | X    | Number     |
| successCallback            | 전송이 성공했을때 콜백      | X    | Function     |
| failureCallback            | 전송이 성공했을때 콜백      | X    | Function     |

```javascript
const shuttle = new MyAppShuttle(); 
shuttle.setAction('view')
shuttle.setPageId('49E-FF01')
const myPayload = shuttle.getImmutableJSONObject(); 

// 로그 데이터를 전송하기 전에 setServerPort 로 서버의 port 를 설정할 수 있습니다.
// port 를 변경하기 원한다면 track(collect + flush) 함수를 호출하기 전(로그 데이터를 전송하기 전)에 setServerPort 를 호출해야 합니다.
// (setServerPort를 호출하지 않는다면 default port 인 8443 port 를 이용하게 됩니다.)
RAKE.setServerPort(1234)

RAKE.track({
  payload: myPayload,
  timeoutAsMillis: 15000,
  successCallback: function() { console.log('USER SUCCESS CALLBACK') },
  failureCallback: function() { console.log('USER FAILURE CALLBACK') }
})
```

4) collect
- 페이로드를 리스트 형태로 메모리에 쌓습니다
- Parameters

| 키    | 설명   |  필수         | 타입
| ---------- |:--------------:|:------------------:|:------------------:|
| instanceAlias      | Rake 인스턴스명                | X     | String     |
| payload            | shuttle 을 이용한 payload      | O    | Object     |

5) flush
- 페이로드를 서버에 전송합니다
- Parameters

| 키    | 설명   |  필수         | 타입
| ---------- |:--------------:|:------------------:|:------------------:|
| timeoutAsMillis            | 전송 waiting 시간  |  X    | Number     |
| successCallback            | 성공 시 CB        | X    | Function     |
| failureCallback            | 실패 시 CVB       | X    | Function     |

```javascript
const shuttle = new MyAppShuttle(); 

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