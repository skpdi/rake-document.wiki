## 2.1.3

### API 및 중요 변경사항

N/A

### New Feature

Instance 상관 없이, Retry 로직이 발생하도록 기능 추가

### Bug Fix

N/A

### Breaking Changes

N/A
## 2.1.2

### API 및 중요 변경사항

N/A

### New Feature

N/A

### Bug Fix

retry 로직 오류 수정

### Breaking Changes

N/A
## 2.1.1

### API 및 중요 변경사항

N/A

### New Feature

setServerURL API 제공

### Bug Fix

N/A

### Breaking Changes

N/A

## 2.1.0

### API 및 중요 변경사항

N/A

### New Feature

excludeAutoProperties API 제공

### Bug Fix

N/A

### Breaking Changes

N/A

## 2.0.5

### API 및 중요 변경사항

N/A

### New Feature

localstorage 사용을 통한 retry 로직 추가

### Bug Fix

N/A

### Breaking Changes

N/A

## 2.0.4

### API 및 중요 변경사항

코드 수정

### New Feature

N/A

### Bug Fix

N/A

### Breaking Changes

N/A
## 2.0.1

### API 및 중요 변경사항

- Server Port 설정 API 추가

### New Feature

- RAKE.setServerPort(Integer)

### Bug Fix

N/A

### Breaking Changes

N/A

## 2.0.0

### API 및 중요 변경사항

- snippet 및 Rake 인스턴스 생성, 데이터 전송 API 변경
- Rake API Protocol 2.0 적용
- 브라우저 지원범위 확대 (CR26+, FF16+, SF7+, IE 8+, IE8/9 는 [XDR Limitation](https://blogs.msdn.microsoft.com/ieinternals/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds/) 때문에 HTTPS -> HTTPS 전송만 지원)

### New Feature

- light user 를 위한 GA 형 로그 수집기능 제공 (autoTrack) 및 쿠키 수집, URL Query String 파싱 기능 제공
- `track`, `flush` 에 failure callback 추가

### Bug Fix

N/A

### Breaking Changes

- snippet 변경
- 인스턴스 생성시 `create` 함수 사용
- `collect`, `track`, `flush` 메소드의 인자를 named parameter 로 변경

### 기타

- [Build Status](https://travis-ci.org/skpdi/rake-javascript)
- [Documentation Status](http://inch-ci.org/github/skpdi/rake-javascript)
- [Documentation (Docs)](https://skpdi.github.io/rake-javascript)
- [User Guide](https://github.com/skpdi/rake-document/wiki/3.-Rake-Web)
