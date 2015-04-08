## Rake

<br/>

> **Rake:** 

> [타동사]
> : 갈퀴질하다; <불을> 헤치다; (갈퀴 등으로) 긁어모으다 ((together))

<br/>

Rake는 단말 앱(Android, iOS) 이나 웹(WebApp, Hybrid)에서 로그를 전송하는 것을 도와주는 클라이언트 라이브러리입니다. 한 블럭의 코드를 넣는것만으로도 쉽게 로그를 전송할 수 있습니다. 오픈소스인 [Mixpanel](https://github.com/mixpanel) 을 필요한만큼 수정하여 제작하였습니다.

<br/>

### 왜 Rake 를 써야 하나요?

- **light weight:** 가볍습니다. 메인스레드에 영향을 주지 않도록 별도의 스레드로 동작합니다. 또한 경량성을 위해 *mixpanel* 에서 필요 없는 부분을 제거했습니다.
- **fault-tolerant:** 견고합니다. *Network Error* 을 비롯해서 각종 *Exception* 을 고려하여 설계되었습니다. 모든 로그는 로컬 데이터베이스(sqlite) 에 저장되는데, 꽉차거나, *time-out* 이 되면 로그를 서버로 전송합니다. 만약 이 과정에서 실패했다면, 다시 로컬 데이터베이스에 저장하기 때문에 로그 유실을 막아줍니다.
- **dev friendly:** 개발이 쉽습니다. `os`, `browser` 등의 모든 단말에서 동일한 정보들은 개발자가 지정하지 않아도 자동으로 전송됩니다. 또한 해당 애플리케이션 내에서 매번 전송되는 필드를 *SuperProperty* 를 이용해서 자동으로 전송되도록 지정할 수 있습니다. 
<br/>  
\* 웹의 경우엔 즉시 *flush* 됩니다. 이는 페이지가 전환되면 가지고 있는 정보가 변하기 때문입니다. 물론 설정을 통해서 즉시 *flush* 되지 않도록 변경할 수 있습니다.  
\* 웹은 *Local Database* 를 지원하지 않습니다. 이는 모든 브라우저가 *local storage API* 를 지원하지 않기 때문입니다.


### Rake API 사용 가이드

[Android]()

[iPhone]()

[Web]()

[Java]()

### 개발환경과 실환경은 어떻게 다른가요?

- 개발환경용 토큰과, 실 환경 토큰

### 어디서부터 시작해야 하죠?

### License

**Apache V2* 를 따릅니다. 이는 개발에 사용된 [Mixpanel](https://github.com/mixpanel) 이 Apache V2 를 따르기 때문입니다. 라이센스에 따라, 이를 사용하는 앱에서는 라이브러리 사용 여부를 표시해야 하기 때문에 라이센스 전문을 링크합니다.

- [Apache V2](http://www.apache.org/licenses/LICENSE-2.0.html)
- [Mixpanel: iPhone](https://github.com/mixpanel/mixpanel-iphone/blob/master/LICENSE)
- [Mixpanel: Android](https://github.com/mixpanel/mixpanel-android/blob/master/LICENSE)
- [Mixpanel: JS](https://github.com/mixpanel/mixpanel-js/blob/master/LICENSE)
- [JSnappy (prior to 0.3)](https://code.google.com/p/jsnappy/source/browse/trunk/LICENCE.txt)

