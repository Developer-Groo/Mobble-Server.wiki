작성일: 2025-08-25  
관련 서비스/영역: JUnit5, Mockito (MockitoExtension strictness)

<br>

## 📌 문제 상황
- 테스트 실행 시 `UnnecessaryStubbingException` 발생
- 불필요(사용되지 않는) 스텁이 남아 있을 때 Mockito가 실패 처리

<br>

## ⚠️ 에러 메시지 / 로그(Optional)

```bash
Following stubbings are unnecessary … remove unnecessary stubbings or use 'lenient' strictness.
```

<br>

## 🕵️‍♂️ 발생 원인
- 테스트 로직 변경으로 특정 스텁이 실제 호출되지 않지만 여전히 남아 있음  
  (예: 소유자 검증에서 예외가 먼저 발생하여, 이후 `getClubMemberRole()` 스텁이 사용되지 않음)
- `@ExtendWith(MockitoExtension.class)` 기본 strict 모드에서 **사용되지 않는 스텁**을 에러로 간주

<br>

## ✅ 해결 방안
| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. 사용되지 않는 스텁 제거 | 가장 깔끔, 테스트 명확성↑ | 약간의 정리 작업 필요 |
| B. 특정 스텁에만 lenient() 적용 | 최소 수정으로 통과 | 불필요 스텁 방치 위협 |
| C. 클래스/메서드 단위로 strictness 완화 | 빠른 우회 | 팀 전반 품질 저하 우려 |

예시(A안) — 제거:

```java
// ❌ 제거 대상 (예외가 먼저 발생해 실제 호출 X)
// given(mockClubMember.getClubMemberRole()).willReturn(ClubMemberRole.LEADER);
```
예시(B안) — 국지적 완화:

```java
lenient().when(mockClubMember.getClubMemberRole()).thenReturn(ClubMemberRole.LEADER);
```

<br>

🤔 결론
- 기본 원칙: 안 쓰는 스텁을 만들지 않는다.
- 이번 케이스는 스텁 한 줄 제거로 해결(A안).
- 꼭 필요한 경우에만 국지적으로 lenient() 적용.

<br>

<!-- 
## 🚨 후속 조치(Optional)
- 테스트 작성 가이드에 “불필요 스텁 금지” 명시
- PR 리뷰 시 UnnecessaryStubbingException 방지 체크
- AAA 구조 유지 + verifyNoInteractions(...)/never()로 과도한 스텁 유도 감
-->

## 📂 관련 링크
- [Issue - [Test] Article Service Test](https://github.com/Developer-Groo/Mobble-Server/issues/103)
- [Mockito Javadoc: UnnecessaryStubbingException](https://www.javadoc.io/doc/org.mockito/mockito-core/2.6.5/org/mockito/exceptions/misusing/UnnecessaryStubbingException.html)
- [Mockito Javadoc: Mockito.lenient(..) API(5.x Javadoc).](https://javadoc.io/doc/org.mockito/mockito-core/5.0.0/org/mockito/Mockito.html)

<br>
