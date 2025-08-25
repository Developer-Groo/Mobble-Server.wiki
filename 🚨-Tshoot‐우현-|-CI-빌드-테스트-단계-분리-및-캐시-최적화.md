작성일: 2025-08-26     
관련 서비스/영역: GitHub Actions (CI), Gradle  

<br>

## 📌 문제 상황
- 기존 CI에서 `./gradlew build`와 `./gradlew test`를 각각 실행해 빌드와 테스트를 분리하려 했으나, `build` 자체에 이미 `test`가 포함되어 있어 테스트가 중복 실행됨
- CI에서 수행하는 작업이 단순한 "프로젝트 빌드 + 테스트"임에도 속도가 매우 느림

<br>

## 🕵️‍♂️ 발생 원인
- Gradle의 `build` task 는 내부적으로 `assemble`, `test` 등 모든 작업을 수행하므로, 이후에 다시 `test`를 실행하면 동일한 테스트가 중복 실행됨
- GitHub Actions 환경에서 매번 새로운 VM 인스턴스를 실행하므로, Gradle 의존성과 wrapper 파일을 매번 다운로드하게 되어 성능 저하
- Gradle Daemon 비활성화는 없었지만, 캐시가 없거나 잘못 설정된 경우 Gradle 캐시가 재활용되지 않아 빌드 시간이 불필요하게 증가

<br>

## ⚠️ 에러 메시지 / 로그(Optional)
~~~text
> Task :test
BUILD SUCCESSFUL in 3m 42s

> Task :test
BUILD SUCCESSFUL in 3m 35s

# 동일한 테스트가 두 번 실행됨
~~~

<br>

## ✅ 해결 방안

| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. 기존처럼 `build`와 `test` 분리 유지 | 명확한 단계 분리 | 테스트 중복 실행, CI 시간 증가 |
| B. `assemble`과 `test`로 분리하여 실행 | 테스트 중복 제거, 목적에 맞는 분리 | 다소 번거로울 수 있음 |
| C. `build` 하나만 사용 + 로그 강화 | 구성 간단, 중복 없음 | 테스트만 빠르게 검증하기 어려움 |
| ✅ D. B 방식 + 캐시 적용 + `--no-daemon` | 성능 개선 + 테스트 분리 + 안정성 확보 | 초기에 구조 분석 필요 |

~~~yaml
# 선택된 방식 (D) 적용 예시:

- name: Assemble project
  run: ./gradlew assemble --no-daemon

- name: Run tests
  run: ./gradlew test --no-daemon --info

# Gradle 캐시 적용
with:
  cache: gradle
~~~

<br>

## 🤔 결론
- `assemble` + `test` 방식으로 분리하여 테스트 중복 문제를 제거함으로써, 빌드 및 테스트 단계의 목적을 명확히 구분
- `cache: 'gradle'` 옵션을 통해 Gradle 의존성 캐시를 재사용하여 CI 속도 최적화
- `--no-daemon` 옵션으로 데몬 상태 공유로 인한 간헐적 이슈를 사전에 차단하여 안정성 확보
- 결과적으로 "기능 분리" 목적과 "속도 최적화"라는 두 문제를 동시에 해결함

<br>

## 📂 관련 링크
- [PR #113 - refactor: CI 구성 리팩토링 및 빌드/테스트 단계 분리](https://github.com/Developer-Groo/Mobble-Server/pull/113)