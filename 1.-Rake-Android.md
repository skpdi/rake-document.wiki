## Rake-Android

이 문서는 **Rake-Android** 최신버전 [rake-android-0.3.14.jar](https://github.com/sentinel-rake/rake-android/raw/master/release/jar/rake-android-0.3.14.jar) 의 사용법에 대해서 설명합니다.

<br/>

### Basics

1. `RakeAPI` 는 싱글턴으로 설계되었습니다. `RakeAPI.getInstance()` 메소드를 통해 `Rake` 오브젝트를 얻을 수 있습니다.

2. `RakeAPI.setDebug(true)` 을 설정하면 **Logcat** 에 **Rake** 관련 디버깅 메세지를 볼 수 있습니다.

3. `RakeAPI.getInstance(this, token, willFlushIntoDevServer)` 에서 **3번째 파라미터는 매우 중요합니다.** `willFlushIntoDevServer` 가 `true` 면 개발로그 수집서버로 전송됩니다.

4. `Rake.track` 을 호출하면 로컬 스토리지 SQLite 에 저장합니다. `flush` 를 호출해야만 서버로 전송합니다. `flush` 를 호출하지 않아도, 60초 주기로 돌고있는 스케쥴러에 의해서 `flush` 될 수도 있습니다.  만약 `willFlushIntoDevServer` 값이 참이면 `track` 만 호출해도 자동으로 `flush` 됩니다. 이는 개발 과정에서 60초나 기다려서 로그를 확인할 필요가 없기 때문입니다.

5. 앱이 백그라운드로 들어가는 `OnStop()` 에서도 `flush` 를 호출하길 권장합니다. 만약 퍼포먼스가 문제라면, 최소한 앱이 소멸되는 `OnDestory()` 에서는 **반드시** `flush` 를 호출해야합니다. 이는 그래야만 로그가 제때 전송되어, 분석 시점에서 오차를 줄일 수 있기 때문입니다.

<br/>

### Usage

**Rake** 는 **Sentinel-Shuttle** 과 같이 사용됩니다. **Shuttle** 은 로그 디자이너가 정의한 포맷에 맞게끔 로그를 남길 수 있도록 도와주는 *POJO* (= *DTO*, *VO*) 입니다. **Rake** 에서 사용하는 **Token** 은 **Shuttle** 마다 하나씩 발급받기 때문에, **Shuttle** 없이는 **Rake** 를 사용할 수 없습니다. 

만약 **Sentinel-Shuttle** 과 관련된 내용은 [여기](https://github.com/sentinel-rake/sentinel-document/wiki/Sentinel-Shuttle)를 참조해주세요.

1. **Sentinel-Shuttle** `jar` 파일을 *Sentinel* 사이트에서 다운받고 **Rake-Android** 최신버전 [rake-android-0.3.14.jar](https://github.com/sentinel-rake/rake-android/raw/master/release/jar/rake-android-0.3.14.jar) 을 다운받아서 클래스패스에 추가합니다.

2. 로그를 남기고자 하는 액티비티에서 다음처럼 사용합니다. 주석을 참조해주세요.

```java
public class MainActivity extends ActionBarActivity {
    // Sentinel 사이트에서 발급받은 토큰을 개발용/라이브용인지 확인해서 추가해주세요.
    // 개발중인 앱이라면, 반드시 개발용 토큰을 사용해야 합니다.
    private final static String rakeToken = "";

    // 로그를 개발로그 수집서버로 전송할것인지(true), 
    // 라이브로그 수집서버로 전송할 것인지(false) 를 선택해주세요.
    // 마찬가지로 개발앱이라면 반드시 개발로그 수집서버로 전송되야 합니다.
    private final static Boolean willFlushIntoDevServer = true;

    private RakeAPI rake = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Rake 인스턴스를 `getInstance` 메소드로 얻습니다. (싱글톤)
        rake = RakeAPI.getInstance(this, rakeToken, willFlushIntoDevServer);

        // 누르면 `track` 을 실행하는 버튼입니다.
        Button btnTrack = (Button) findViewById(R.id.btnTrack);
        btnTrack.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                // 로그를 만들기 위해 Shuttle 을 생성하고
                AppSampleSentinelShuttle shuttle = new AppSampleSentinelShuttle();

                /* Shuttle 에 로그 필드를 채워 넣습니다. 
                   이 예제에서 사용된 액션은 `action4` 이기 때문에
                   Shuttle 이 제공하는 setBodyOfaction4 메소드를 이용했습니다. 

                   shuttle.field1("field1 value").field3("field3 value) 등의 체이닝을 이용할 수도 있지만,
                   로그를 실수로 빼먹을수도 있기 때문에
                   Shuttle 이 제공하는 setBodyOf 메소드를 이용하길 **강력히** 권장합니다.
                */ 
                shuttle.setBodyOfaction4("field1 value", "field3 value", "field4 value");

                // 로그가 제대로 작성되었는지 Shuttle 이 제공하는 `toJSONString()` 을 이용해 확인할 수 있습니다.
                Log.d("shuttle string", shuttle.toJSONString());
       
                // 로컬 스토리지(SQLite) 에 로그를 저장합니다. 이 로그는 스케쥴러에 의해 자동으로 flush 되거나
                rake.track(shuttle.toJSONObject());

                // 필요에 따라 직접 flush 할 수 있습니다 (real-time)
                // rake.flush();
            }
        });

        // `flush` 를 위한 버튼입니다.
        Button btnFlush = (Button) findViewById(R.id.btnFlush);
        btnFlush.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // `track` 되어 로컬 스토리지에 저장된 로그를 서버로 전송합니다.
                rake.flush();
            }
        });
    }

    @Override
    protected void onStop() {
        // 앱이 백그라운드로 들어간다면, 로그를 전송하길 권장합니다.
        rake.flush();
        super.onStop();
    }

    @Override
    protected void onDestroy() {
        // 최소한 앱이 종료되기 전에는 반드시 로그를 전송해야 합니다.
        rake.flush();
        super.onDestroy();
    }

    ...
    ...
}
```

### RakeAPI

#### Static Methods

  
- `public static RakeAPI getInstance(Context ctx, String token, boolean willFlushIntoDevServer)`

`token`: **Rake** 토큰
`willFlushIntoDevServer`: 개발로그 수집서버로 전송할 것인지(`true`) 라이브 서버로 전송할 것인지(`false`)

<br/>

- `public static void setFlushInterval(Context ctx, long milliseconds)`

<br/>

- `public static void setDebug(boolean enableLogging)`

`enableLogging`: 로그캣에 로그를 남길것인지(`true`) 의 여부

<br/>

#### Instance Methods

  
- `public void track(JSONObject shuttle)`

<br/>

- `public void flush()`

<br/>

- `public void registerSuperProperties(JSONObject superProperties)`

**SuperProperty** 란 앱 내에서 매번 전달되는 필드를 지칭하는 단어입니다. 매번 전달해야하고, 그 값이 같다면 인자로 넘기기 귀찮기 때문에 이 `registerSuperProperties` 메소드를 이용해서 자동으로 전송되도록 할 수 있습니다. 

이 메소드는 `JSONObject` 를 순회하면서 `Key`, `Value` 를 얻어 **RakeAPI** 에 등록하고, 이후에 `track` 될 때 마다 이 값들을 자동으로 기록합니다. 같은 `Key` 에 대해 여러번 요청하면, 덮어씌워지기 때문에 (*overwrite*) 여러번 호출하더라도 한번만 세팅하길 원한다면 `registerSuperPropertiesOnce` 를 이용하면 됩니다. 아래는 사용 예제입니다.

```java
JSONObject jsonObj = new JSONObject();
jsonObj.put("userId", "10491940");
rake.registerSuperProperties(jsonObj); // 항상 모든 로그에 자동으로 추가됩니다.

JSONObject jsonObj2 = new JSONObject();
jsonObj2.put("purchaseId", "pc-1029ADZ");
jsonObj2.put("currentPage", "Card List");

// track()함수 호출시 jsonObj2 는 물론 SuperProperty 로 지정한 jsonObj2 도 저장됩니다.
rake.track(jsonObj2);  
```

<br/>

- `public void registerSuperPropertiesOnce(JSONObject superProperties)`

`registerSuperProperties` 와 같습니다. 다만, 이미 넣어진 값에 대해서 덮어쓰지 않습니다. (*don't overwrite*)

<br/>

- `public void unregisterSuperProperties(String key)`

`Key` 를 받아 해당하는 *Super Property* 를 제거합니다.

<br/>

- `public synchronized void clearSuperProperties()`

모든 *Super Property* 를 제거합니다.

<br/>

