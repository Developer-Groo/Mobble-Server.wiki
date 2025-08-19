작성일: 2025-08-17  
관련 서비스/영역: [Spring Boot, 중복 기능 통합 리팩토링]

<br>

## 📌 문제 상황
- ArticleLikeService, ClubLikeService, CommentLikeService 등 도메인별 좋아요 서비스가 거의 동일한 구조와 로직을 중복 구현하고 있음.
- 각 도메인마다 별도의 toggleLike()를 공통적으로 구현하고 있으며, ArticleLike 도메인에서만 getArticleLikedMembers()를 개별적으로 구현하고 있음

<br>

## 🕵️‍♂️ 발생 원인
- 중복을 고려하지 않은 채 도메인별로 좋아요 기능을 따로 구현하면서 toggleLike() 같은 메서드가 거의 동일한 형태로 반복됨.
- 이로 인해 추상화, 공통 로직 분리, 전략 패턴 등 확장 가능한 설계 방식을 고려하지 못했고, 결과적으로 코드 재사용성이 낮고 유지보수 비용이 높은 구조가 형성됨.

<br>

## ✅ 해결 방안
| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. 공통 추상 클래스(AbstractLikeService) 도입 | 중복 제거, 핵심 로직 재사용 가능 | 각 도메인에 맞는 유효성 검사 및 저장 로직은 하위 클래스에서 구현 필요 |
| B. 전략 패턴(LikeStrategy + Dispatcher) 도입 | 도메인별 처리 로직을 전략으로 분리하여 유연하게 확장 가능 | 구조가 복잡해지고 초기 설계 비용 증가 |
| C. 단일 테이블 + LikeType으로 통합 | 테이블 수 감소, 코드 단순화 | 데이터 정합성 및 쿼리 복잡도 증가 가능

~~~ java
# A 방식 사용 예시
public abstract class AbstractLikeService<T, E> implements LikeStrategy {

public LikeToggleResponseDto toggleLike(Long targetId, Long memberId) {
        Member member = memberValidator.findMemberByMemberIdOrThrow(memberId);

        T target = getTarget(targetId);

        Optional<E> existing = findExistingLike(target, member);
        boolean isLiked = existing.isEmpty();

        if (isLiked) saveLike(createLike(target, member));
        else deleteLike(existing.get());

        return LikeToggleResponseDto.toDto(targetId, isLiked);
    }

    /** 도메인별 Like 존재 조회 */
    protected abstract Optional<E> findExistingLike(T target, Member member);

    // ...
}


public class ArticleLikeService extends AbstractLikeService<Article, ArticleLike> {

    // ...

    @Override
    public LikeType getType() {
        return LikeType.ARTICLE;
    }

    @Override
    protected Article getTarget(Long targetId) {
        return articleValidator.findArticleByArticleIdOrThrow(targetId);
    }

    // ...

    public ArticleLikeMemberListResponseDto getArticleLikedMembers(Long articleId) {
        Article article = articleValidator.findArticleByArticleIdOrThrow(articleId);
        List<ArticleLike> articleLikes = articleLikeRepository.findAllByArticleId(article.getId());

        return ArticleLikeMemberListResponseDto.toDto(article.getId(), articleLikes);
    }
}


~~~

~~~ java
# B 방식 사용 예시

public interface LikeStrategy {
    LikeType getType();

    LikeToggleResponseDto toggleLike(Long targetId, Long memberId);
}


public class LikeDispatcherService {

    private final Map<LikeType, LikeStrategy> strategyMap;

    public LikeDispatcherService(List<LikeStrategy> strategies) {
        this.strategyMap = strategies.stream()
                .collect(Collectors.toMap(
                        LikeStrategy::getType,
                        Function.identity(),
                        (a, b) -> a,
                        () -> new EnumMap<>(LikeType.class)
                ));
    }

    public LikeToggleResponseDto toggleLike(LikeType likeType, Long targetId, Long memberId) {
        LikeStrategy strategy = strategyMap.get(likeType);
        if (strategy == null) {
            throw new DomainException(LikeErrorCode.NOT_SUPPORTED_TYPE);
        }
        return strategy.toggleLike(targetId, memberId);
    }
}
~~~

<br>

## 🤔 결론
- 추상클래스와 전략 패턴(LikeStrategy + LikeDispatcherService)을 조합한 구조(A+B)를 선택.
    - 추상클래스는 toggleLike()와 같은 중복 로직을 공통으로 정의하여 중복 제거 및 코드 재사용성 향상
    - 전략패턴은 도메인별 분기 로직을 유연하게 확장 가능한 구조로 분리하여 새로운 도메인 추가 시 변경을 최소화할 수 있도록 해주었다.

- 이러한 구조는 중복 제거, 확장성 확보, 유지보수 편의성 측면에서 균형 잡힌 해결책이었으며, 새로운 도메인 추가 시 변경 없이 확장 가능한 구조라는 면에서도 유리하다고 판단됨

<br>

## 📂 관련 링크
- [Issue - [Refactor] 좋아요 리팩토링](https://github.com/Developer-Groo/Mobble-Server/issues/88)
- [PR - Refactor/like refactor](https://github.com/Developer-Groo/Mobble-Server/pull/97)