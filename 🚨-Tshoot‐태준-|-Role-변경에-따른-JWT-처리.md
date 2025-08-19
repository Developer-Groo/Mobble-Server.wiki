작성일: 2025-08-19  
관련 서비스/영역: Spring Boot, JWT, 인증/인가

<br>

## 📌 문제 상황
- 클럽 권한(ClubMemberRole) 변경 또는 로그아웃 이후에도 기존 JWT가 유효한 상태로 남아 있어 보안 이슈 및 UX 혼란 가능성 발생
- JWT는 기본적으로 무상태(stateless)이기 때문에 기존 토큰을 서버에서 직접 폐기할 수 없음
- RefreshToken도 미도입 상태라 토큰 재발급 없이 클라이언트가 계속 기존 AccessToken을 사용하게 됨

<br>

## 🕵️‍♂️ 발생 원인
- JWT는 한번 발급되면 서버가 토큰 자체를 무효화할 수 없기 때문에, 로그아웃, 권한 변경 등 토큰이 무효화 되더라도 기존 토큰을 가지고 있으면 인증이 계속 통과됨
- 이는 권한 기반 접근 제어가 필요한 서비스(예: CLUB LEADER → MEMBER 강등 시)에 치명적일 수 있음

<br>

## ✅ 해결 방안

| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. RefreshToken 도입 | 서버가 재발급을 제어할 수 있음 | 설계 복잡도 증가, 저장소 필요 |
| B. Redis 기반 블랙리스트 | 기존 토큰을 강제로 차단 가능 | 저장소/성능 부담, TTL 관리 필요 |
| C. tokenVersion 필드 도입 | 구현 단순, 무효화 관리 가능, 성능 이점 | 클라이언트가 만료된 토큰을 계속 보낼 수 있음 (401 응답으로 안내 필요) |

~~~java
// JwtFilter 내에서 tokenVersion 비교 예시
int tokenVersionFromToken = tokenProvider.getTokenVersionByJwtToken(token);
int currentVersion = memberValidator.findMemberByMemberIdOrThrow(memberId).getTokenVersion();

if (tokenVersionFromToken < currentVersion) {
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}
~~~

~~~java
// 로그아웃 처리 시
member.increaseTokenVersion(); // 기존 모든 AccessToken 무효화
~~~

<br>

## 🤔 결론
- 현재 RefreshToken 없이 AccessToken만 사용하는 구조에서는  
  tokenVersion을 통한 JWT 무효화 전략이 가장 현실적이고 효율적인 대안임

- 로그아웃 시 tokenVersion을 증가시키면 기존 토큰은 자동으로 무효화되며,  
  다음 요청부터 401 Unauthorized가 반환되므로 보안성 확보 가능

- 클라이언트는 401 응답을 감지하여 토큰 삭제 후 로그인 페이지로 리다이렉트하는 방식으로 UX 흐름을 유지

- 또한 권한 변경(예: LEADER → MEMBER) 시에도 tokenVersion을 증가시켜  
  기존 권한 기반 토큰을 차단할 수 있음

<br>

## 📂 관련 링크
- [Issue - [Feature] 소셜로그인/회원가입 기능 구현](https://github.com/Developer-Groo/Mobble-Server/issues/5)
- [PR - Feature/login social](https://github.com/Developer-Groo/Mobble-Server/pull/85)
