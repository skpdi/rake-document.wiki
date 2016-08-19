## Rake-Web

이 문서는 **Rake-Web** 최신버전 [rake-web 1.5](https://github.com/skpdi/rake-web) 의 사용법에 대해서 설명합니다. 예제 프로젝트는 [Rake Web Example](https://github.com/skpdi/rake-web/tree/master/example) 을 참조해주세요.

<br/>

### Basics

1. **Rake-Web** 은 다운받아 사용하지 않습니다. CDN 형식으로 링크해서 사용합니다. **Shuttle** 은 [센티넬 홈페이지](http://sentinel.skplanet.co.kr:8080/)에서 다운받아 사용합니다.

2. **[중요]** `token` 은 개발용인지, 라이브용인지 확인해서 세팅해주세요.

3. **[중요]** `config.env` 변수가 `rake.DEV` 면 개발 로그 수집서버로 전송하고, `rake.LIVE` 면 라이브 로그 수집 서버로 전송합니다. **반드시 확인하여 세팅해주세요**. 라이브 로그 수집 서버로 로그를 전송하면, 분석 과정에서 많은 노이즈가 생깁니다.

4. `rake.track` 을 호출하면 로컬 스토리지에 저장하지 않고 바로 전송합니다. 이는 페이지 리로딩이 있을 수 있기 때문입니다.

5. 아래 Usage 에서 **시나리오 1, 페이지 뷰 시나리오는 항상 사용하길 권장**합니다. 즉, 사용자가 페이지에 들어오면 셔틀을 만들고 `track` 을 호출해주세요. 이는 사용자가 세션을 언제 빠져나갈지 알 수 없으므로, 최대한 필요한 정보를 미리 전송하기 위함입니다.

6. **[중요** `device_id`, `device_model` 값은 자바스크립트에서 얻을 수 없으므로 수집하지 않습니다. ([플랫폼별 자동수집필드](user-content-2-구글-시트에서-어떤-필드들이-자동수집-컬럼인가요)).
따라서 WebView 라면 Native 와의 통신을 이용해 `device_id` 값을 가져오거나, 아니면 데이터를 Native 로 넘겨 *Android*, *iPhone* 용 Rake 를 이용해 전송할 수 있습니다. 추가적으로 *Web* 용 Rake 에서는 직접 `device_id` 값을 입력할 수 있습니다. 이 경우 포맷은 스키마에 나와있는 것처럼 `string` 이여야 올바르게 암호화가 됩니다. 예를 들어 `{"device_id_from_web": "48FFAA"}` 는 암호화를 지원하지 않습니다. (*escaping* 된 값의 경우 가능하나, **권장하지 않음.**)

7. **[중요]** `rake.track` 은 *synchronous* 로 동작하기 때문에, 서버의 Response 가 오기전 까지 기다립니다. 혹시 모를 무한대기를 방지하려면 `setTimeout` 을 이용해 하기처럼 코딩해주세요. (Promise 형태의 API 는 추후 제공할 예정입니다.)
```javascript
setTimeout(failureCallback, timeoutAsMillis);
rake.track(shuttle.toImmutableJSONObject(), successCallback);
```


<br/>

### Usage: jQuery

**Notice: 전체 소스코드는 [Rake Web Example](https://github.com/skpdi/rake-web/tree/master/example) 을 참조해주세요.**

<br/>

**Rake** 는 **Sentinel-Shuttle** 과 같이 사용됩니다. **Shuttle** 은 로그 디자이너가 정의한 포맷에 맞게끔 로그를 남길 수 있도록 도와주는 *POJO* (= *DTO*, *VO*) 입니다. **Rake** 에서 사용하는 **Token** 은 **Shuttle** 마다 하나씩 발급받기 때문에, **Shuttle** 없이는 **Rake** 를 사용할 수 없습니다. 

만약 **Sentinel-Shuttle** 과 관련된 내용은 [여기](https://github.com/sentinel-rake/sentinel-document/wiki/Sentinel-Shuttle)를 참조해주세요.

(1) **Sentinel-Shuttle** `js` 파일을 *Sentinel* 사이트에서 다운받아 사용하고자 하는 HTML 에 추가합니다.

(2) 그리고 해당 HTML 에 **Rake-Web** 를 동적으로 추가하는 다음 코드를 HTML 윗부분에 삽입해주세요.

```html
<!DOCTYPE html>

<html>
  <head>
    <meta charset="UTF-8"/>
    <title>rake-web-example</title>
    
    <body>
    ...
    ...
    </body>

    <!-- Rake 초기화 부분입니다.
    브라우저에 rake 자바스크립트 코드를 동적으로 삽입하고 mixpanel 인스턴스를 만듭니다.
    이 과정은 비동기적으로 일어나기 때문에, 다른 스크립트의 로딩을 Blocking 하지 않습니다.
    이후에 window.rake이 전역변수로 등록됩니다. 사용 방법은 `script.js` 를 참조해주세요.
    -->

    <script src="https://rake.skplanet.com:8443/log/resources/js/rake-install.js"></script>

    ...
    <script src="/jquery/shuttle/AppSample_JSSentinelShuttle-0.1.59.js"></script>
    <script src="/jquery/script.js"></script>
    ...
    ...
```

<br/>

(3) 그러고 나면, 다음처럼 사용할 수 있습니다. 아래는 jQuery 예제입니다. AngularJS 예제는 [rake-web-example/client/angular](https://github.com/skpdi/rake-web/tree/master/example/client/jquery) 를 참고해주세요.

```javascript

// <script src="https://rake.skplanet.com:8443/log/resources/js/rake-install.js"> 를 로딩하면,
// 전역변수로 `window.rake` 가 등록됩니다. 아래처럼 설정값을 넣어서 초기화 할 수 있습니다.
// 이 로딩은 비 동기로 진행되기 때문에, rake.install 의 위치는, rake.track 을 사용하기 전이라민 어디든지 상관 없으나
// Shuttle 도 같이 로딩되야 하기때문에, 가급적 빠른 시점에서 rake.install 호출을 권장합니다.

// 개발 시 `rake.DEV`, 사용, 실 환경 배포시 `rake.LIVE` 로 변경해주세요.
// 개발환경 사용시 개발토큰을, 라이브 환경에선 반드시 라이브토큰을 사용해주세요.
// 이 두 설정값은 매 배포시마다 꼭 확인하셔야 합니다. 개발 로그가, 라이브 클러스터에 쌓일 수 있어요!
rake.install({
  token: "your rake token",
  env: rake.DEV // or rake.LIVE
});

$(document).ready(function() {
  
  // 시나리오 1. 페이지에 접속하면, 로그 전송하기 (PageView)
  // 셔틀을 생성합니다.
  var shuttle = new AppSampleSentinelShuttle();

  // 셔틀에서 제공하는 `setBodyOf~` 로 시작하는 메소드를 이용하여, 해당 액션에서 필요로하는 값을 편리하게 저장합니다.
  // 이 시나리오에서는 `action3` 에서 필요로하는 컬럼인 `field3` 를 채웁니다.
  shuttle.setBodyOfaction3("field3 value");

  // 헤더값의 경우에는 set + 대문자로 시작하는 헤더 컬럼 이름, 함수로 값을 세팅할 수 있습니다.
  // 예를 들어 auth_key, session_id 헤더 값을 세팅하려면
  shuttle.setAuth_key("example auth key");
  shuttle.setSession_id("example session id");

  // 셔틀에 자동수집필드를 채워넣고(browser, os 등) 서버로 '바로' 전송합니다.
  // 만약 HTML 페이지에서 설정한 `isDev` 변수가 `true` 면 개발로그 수집서버로, `false` 면 라이브로그 수집서버로 전송됩니다.
  rake.track(shuttle.getImmutableJSONObject());
  
  // 시나리오 2. 특정 버튼을 클릭했을때, 로그 전송하기
  $('#trackButton').click(function() {
    console.log("track button clicked");
    
    // 셔틀을 생성합니다.
    var shuttle = new AppSampleSentinelShuttle();
    // 이 시나리오에서는 `action4` 에서 필요로하는 컬럼인 `field1`, `field3`, `field4` 를 채웁니다.
    shuttle.setBodyOfaction4("field1 value", "field3 value", "field4 value");

    rake.track(shuttle.get());
  });

  // 시나리오 3. `track` 과 동시에 리다이렉션이 필요한 경우
  $('#reloadButton').click(function() {
    console.log("reload button clicked");

    // 셔틀을 생성합니다.
    var shuttle = new AppSampleSentinelShuttle();
    // 셔틀에 값을 채우고
    shuttle.setBodyOfaction2("field2 value", "field4 value");

    // 전송합니다.
    rake.track(shuttle.get(), function() {
      // `track` 후 페이지를 변경하는 함수를 콜백으로 줍니다. 이 함수는 서버로부터 응답이 온 뒤 자동으로 실행됩니다.
      window.location.href = "/";
    });
  });
});
```

<br/>

### Current API (1.4)

* `rake.install(config)` 

`config.token` - 개발 또는 라이브 토큰을 지정합니다.  
`config.env` - 개발 환경인지 라이브 환경인지에 따라, `rake.DEV`, `rake.LIVE` 를 입력합니다.  

* `rake.track(shuttle, successCallback)`

`shuttle` - 사용하는 Shuttle 에서, `get()` 함수를 호출하여 전달합니다.  
`successCallback` - 로그를 전송 한 뒤 실행할 콜백함수를 전달합니다. 서버의 응답이 돌아오면 콜백 함수를 실행합니다. *failure* 콜백은 추후 제공할 예정입니다. 

타임아웃을 지정하려면, 아래와 같이 사용해주세요. 

```javascript
setTimeout(failureCallback, timeoutAsMillis);
rake.track(shuttle.toImmutableJSONObject(), successCallback);
```

<br/>

### Deprecated API (1.0 ~ 1.3)

* `mixpanel.track(event, jsonData, callback)`

`event` -  현재 사용되지 않습니다. `""` 로 채워주세요.  
`jsonData` - `shuttle.get()` 을 통해 얻은 값을 말합니다.  
`callback` - 서버로 로그가 전송된 뒤에 수행할 함수를 넣어주세요. 서버의 응답을 기다린 뒤에야 콜백이 실행됩니다.  

<br/>