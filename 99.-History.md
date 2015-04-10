# History

## Stable (2015.04.10)

- **Rake-Android:** 0.3.14
- **Rake-iPhone:** 1.7.5 
- **Rake-JS:** 1.3

## Current 



## Previous (Before 2015.04.06)

- (2014-11-19) android 0.3.14 버전에서 sentinel_meta 항목을 확장할 수 있도록 변경했습니다.
- (2014-09-17) android 0.3.13 버전에서 MDN 필드를 제거했습니다. (기존에는 빈 값이었음)
- (2014-06-10) android 0.3.10 버전부터 MDN 자동 수집 대상에서 제외했습니다. (CV추진팀 요구 사항)
- (2014-05-30) iOS client 1.7.5, android client 0.3.9 버전부터 sentinel shuttle 활용할 수 있도록 변경되었습니다.
- (2014-04-29) iOS client 1.7.0, android client 0.3.3 버전부터 Mixpanel클래스가 Rake클래스로 변경되었습니다.
- (2014-04-29) iOS client 1.7.0, android client 0.3.3 버전부터 자동 수집 필드들의 형식이 camelCase에서 snake_case로 변경되었습니다.
- (2014-04-10) 최신 버전부터 track 함수 인자에서 event가 제외되고 dictionary(ios)/JSONObject(android)만 받도록 변경되었습니다.

### iOS

- (2014-05-30) rake-0.5.0-client-1.7.5 (latest)
- (2014-04-29) rake-0.5.0-client-1.7.0 (camelCase -> snake_case로 변경)
- (2014-04-10) rake-0.5.0-client-1.6

### Android

- (2014-11-19) rake-0.5.0-client-0.3.14 (latest) (stable)
- (2014-12-04) rake-0.5.0-client-0.1.4 TSports 전용 (예전코드)
- (2014-09-17) rake-0.5.0-client-0.3.13 (mdn 필드 제거)
- (2014-08-29) rake-0.5.0-client-0.3.12 (multi-thread tested)
- (2014-07-28) rake-0.5.0-client-0.3.11 (rake server 지정 API (setRakeServer()))
- (2014-06-10) rake-0.5.0-client-0.3.10 (mdn 자동수집 제외)
- (2014-06-10) rake-0.5.0-client-0.3.10-smartwallet 스마트월렛 용 (mdn, device_id 자동수집 제외)
- (2014-05-30) rake-0.5.0-client-0.3.9
- (2014-04-29) rake-0.5.0-client-0.3.3 (camelCase -> snake_case로 변경)
- (2014-04-23) rake-0.5.0-client-0.3.3-pick1 (pick1용 - deviceId 수집 제외, camelCase --> snake_case로 변경)
- (14-04-10) rake-0.5.0-client-0.3.2
- deprecated rake-0.5.0-client-0.1.2
- deprecated rake-0.4.1-client-0.1.0