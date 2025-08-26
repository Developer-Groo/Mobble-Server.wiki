작성일: 2025-08-25  
관련 서비스/영역: Spring Boot, Spring Data JPA, DDD(도메인 설계), 테스트

<br>

## 📌 문제 상황
- 기존에는 `ClubMember`(또는 `Article`) **엔티티 내부에서** 권한 위반 시 즉시 `DomainException`을 던졌음.
- 정책 변경(리더는 타인 글 삭제 가능, 멤버는 불가 / NOTICE는 특정 역할만 가능 등)과 테스트 작성 시, **엔티티에서 예외를 바로 던지는 방식이 유연하지 않고 테스트도 취약**해짐.


`clubMember.assertCanPost(articleType)` 내부에서 예외 `throw` → 정책 분기(리더/멤버, 상황별 허용)가 늘수록 엔티티가 비대해지고 서비스/정책과 강결합.

<br>

## 🕵️‍♂️ 발생 원인
- 권한/정책 로직이 **엔티티에 과도하게 흡수**되어 책임 혼재(엔티티가 상태+정책+예외까지).
- 테스트에서 예외 분기별로 **엔티티 메서드 호출 경로**를 강제로 태워야 하므로 스텁이 복잡해지고, 체인 접근 시 NPE 위험 증가.
- 컨텍스트별(수정/삭제/조회) 정책이 서로 달라 **엔티티의 단일 메서드로 포괄하기 어려움**.

<br>

## ⚠️ 에러 메시지 / 로그(Optional)
```text
java.lang.NullPointerException: Cannot invoke "Member.getId()" 
because the return value of "ClubMember.getMember()" is null
```

<br>

## ✅ 해결 방안
| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. 엔티티에서 바로 예외 throw 유지 | 호출부 단순 | 정책 변화 대응 어려움, 테스트 취약, 결합도↑ |
| B. 엔티티는 불리언만 반환(canPost, isLeader) + 서비스에서 예외 처리 (채택) | 책임 분리(도메인은 사실 판단, 서비스는 정책 결정), 테스트 용이 | 서비스에 if/throw 분기 증가 |
| C. Policy/Specification 패턴 도입 (정책 객체화) | SRP 강화, 테스트/재사용 용이 | 설계·구현 비용 증가 |
| D. AOP/인터셉터로 권한 공통화 | 중복 제거 | 컨텍스트/인자 전달 복잡, 가시성 저하 |

해결 : B안을 적용하여 문제 해결 ( 엔티티는 불리언만 반환(canPost, isLeader) + 서비스에서 예외 처리 )

``` java
// Before: 엔티티에서 예외 던짐
public void assertCanPost(ArticleType type) {
    if (type == ArticleType.NOTICE && this.clubMemberRole == ClubMemberRole.MEMBER) {
        throw new DomainException(ArticleErrorCode.NOTICE_NO_PERMISSION);
    }
}

// After: 엔티티는 사실만 반환, 예외는 서비스에서
public boolean isLeader() {
    return this.clubMemberRole == ClubMemberRole.LEADER;
}
public boolean canPost(ArticleType articleType) {
    return articleType != ArticleType.NOTICE || this.clubMemberRole != ClubMemberRole.MEMBER;
}

// Service
private void assertCanPost(ClubMember clubMember, ArticleType articleType) {
    if (!clubMember.canPost(articleType)) {
        throw new DomainException(ArticleErrorCode.NOTICE_NO_PERMISSION);
    }
}

@Transactional
public void deleteArticle(Long articleId, Long memberId) {
    Article article = articleValidator.findArticleByArticleIdOrThrow(articleId);
    Long clubId = article.getClub().getId();
    ClubMember clubMember = clubMemberValidator.findClubMemberByClubIdAndMemberIdOrThrow(clubId, memberId);

    boolean isOwner = articleRepository.existsArticleByIdAndMemberId(articleId, memberId);
    if (!isOwner && !clubMember.isLeader()) { // 리더만 타인 글 삭제 허용
        throw new DomainException(ArticleErrorCode.NO_PERMISSION);
    }
    // ... 삭제 로직
}
```

<br>

🤔 결론
- 엔티티는 상태/불변식과 사실 판단(boolean) 에 집중, 정책 결정 및 예외는 서비스 레이어로 분리.
- 정책 변경(역할 추가, 조건 변화)에 서비스만 수정하면 되고, 테스트도 불리언 스텁만으로 간결해짐.

<br>
<!--
## 🚨 후속 조치(Optional)
- ClubMember에 isLeader, canPost 표준화, 엔티티 내부에서 예외를 던지는 메서드 제거.
- 서비스의 정책 분기를 private 메서드(예: assertDeletableBy(...))로 모아 재사용.
- 테스트 가이드 업데이트: “권한 검증은 boolean + 서비스 throw 패턴”.

<br> -->


## 📂 관련 링크
- [Issue - [Refactor] Article Service 리펙토링](https://github.com/Developer-Groo/Mobble-Server/issues/100)
- [참고한 외부 문서 또는 블로그](https://example.com)

<br>

