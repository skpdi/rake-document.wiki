## Rake-Android

이 문서는 **Rake-Android** 최신버전 [rake-android-0.3.14.jar](https://github.com/sentinel-rake/rake-android/raw/master/release/jar/rake-android-0.3.14.jar) 의 사용법에 대해서 설명합니다.

<br/>

### Basics

1. `RakeAPI` 는 싱글턴으로 설계되었습니다. `RakeAPI.getInstance()` 메소드를 통해 `Rake` 오브젝트를 얻을 수 있습니다.

2. `RakeAPI.setDebug(true)` 을 설정하면 **Logcat** 에 **Rake** 관련 디버깅 메세지를 볼 수 있습니다.

3. `RakeAPI.getInstance(this, token, willFlushIntoDevServer)` 에서 **3번째 파라미터는 매우 중요합니다.** `willFlushIntoDevServer` 가 `true` 면 개발로그 수집서버로 전송됩니다.

4. `Rake.track` 을 호출하면 로컬 스토리지 SQLite 에 저장합니다. `Rake.flush` 를 호출해야만 서버로 전송합니다. `Rake.flush` 를 호출하지 않아도, 60초 주기로 돌고있는 스케쥴러에 의해서 `flush` 될 수도 있습니다.  만약 `willFlushIntoDevServer` 값이 참이면 `Rake.track` 만 호출해도 자동으로 `flush` 됩니다. 이는 개발 과정에서 60초나 기다려서 로그를 확인할 필요가 없기 때문입니다.

5. 앱이 백그라운드로 들어가는 `OnStop()` 에서도 `Rake.flush` 를 호출하길 권장합니다. 만약 퍼포먼스가 문제라면, 최소한 앱이 소멸되는 `OnDestory()` 에서는 **반드시** `Rake.flush` 를 호출해야합니다. 이는 그래야만 로그가 제때 전송되어, 분석 시점에서 오차를 줄일 수 있기 때문입니다.

<br/>

### Usage

**Rake** 는 **Sentinel-Shuttle** 과 같이 사용됩니다. **Shuttle** 은 로그 디자이너가 정의한 포맷에 맞게끔 로그를 남길 수 있도록 도와주는 *POJO* (= *DTO*, *VO*) 입니다. **Rake Token** 은 **Shuttle** 마다 발급되기때문에, **Shuttle** 이 없으면 **Rake** 를 사용할 수 없습니다. **Sentinel-Shuttle** 과 관련된 내용은 [TODO: 여기로]()

1. **Sentinel-Shuttle** `jar` 파일을 센티넬 사이트에서 다운받고 **Rake-Android** 최신버전 [rake-android-0.3.14.jar](https://github.com/sentinel-rake/rake-android/raw/master/release/jar/rake-android-0.3.14.jar) 을 다운받아서 클래스패스에 추가합니다.

2. 로그를 남기고자 하는 액티비티에서 다음처럼 사용합니다. 주석을 참조해주세요.

```java
public class MainActivity extends ActionBarActivity {
    // Sentinel 사이트에서 발급받은 토큰을 개발용/라이브용인지 확인해서 추가해주세요.
    // 개발중인 앱이라면, 반드시 개발용 토큰을 사용해야 합니다.
    private final static String rakeToken = "";

    // 
    private final static Boolean willFlushIntoDevServer = true;
    private RakeAPI rake = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        rake = RakeAPI.getInstance(this, rakeToken, willFlushIntoDevServer);


        // button to track a log.
        Button btnTrack = (Button) findViewById(R.id.btnTrack);
        btnTrack.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // initialize shuttle
                AppSampleSentinelShuttle shuttle = new AppSampleSentinelShuttle();

                // shuttle provides a logging method per action.
                // let action name is 'action4'
                shuttle.setBodyOfaction4("field1 value", "field3 value", "field4 value");

                // track a log. log will be saved into SQLite (local storage)
                Log.d("shuttle string", shuttle.toJSONString());
                rake.track(shuttle.toJSONObject());

                // if you need to send a log immediately, flush a log after tracking
                // rake.flush();
            }
        });

        // button to flush log.
        Button btnFlush = (Button) findViewById(R.id.btnFlush);
        btnFlush.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                rake.flush();
            }
        });
    }

    @Override
    protected void onStop() {
        // you can flush tracked logs in onStop() according to your flushing policy
        rake.flush();
        super.onStop();
    }

    @Override
    protected void onDestroy() {
        // you must flush tracked logs in onDestroy().
        rake.flush();
        super.onDestroy();
    }

    ...
    ...
}
```

### API





