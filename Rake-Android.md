## Rake-Android

### Basics

1. `RakeAPI` 는 싱글턴으로 설계되었습니다. `RakeAPI.getInstance()` 메소드를 통해 `Rake` 오브젝트를 얻을 수 있습니다.
2. `RakeAPI.setDebug(true)` 을 설정하면 **Logcat** 에 **Rake** 관련 디버깅 메세지를 볼 수 있습니다.
3. `RakeAPI.getInstance(this, token, willFlushIntoDevServer)` 에서 **3번째 파라미터는 매우 중요합니다.** `willFlushIntoDevServer` 가 `true` 면 개발로그 수집서버로 전송됩니다. 또한, 이 값이 참이면 `Rake.track` 만 호출해도 자동으로 `flush` 됩니다.
4. `Rake.track` 을 호출하면 로컬 스토리지 SQLite 에 저장합니다. `Rake.flush` 를 호출해야만 서버로 전송합니다. `Rake.flush` 를 호출하지 않아도, 60초 주기로 돌고있는 스케쥴러에 의해서 `flush` 될 수도 있습니다. 
5. 앱이 시작되면 * 
5. 앱이 백그라운드로 들어가는 `OnStop` 에서도 `flush` 를 호출하길 권장합니다. 만약 퍼포먼스가 문제라면, 최소한 앱이 소멸되는 `OnDestory()` 에서는 **반드시** `flush` 를 호출해야합니다. 이는 그래야만 로그가 제때 전송되어, 분석 시점에서 오차를 줄일 수 있기 때문입니다.
### Usage

### API





