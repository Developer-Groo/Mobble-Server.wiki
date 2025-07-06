> **이 문서는 일관된 코드 스타일을 유지하기 위해 작성되었습니다. 모든 팀원은 아래 규칙을 따라 개발해주세요.**

## ✅ Build System
- **Build Tool:** Gradle
<img width="300" src="https://github.com/user-attachments/assets/7586d062-d751-4a13-9e6e-62ed1351ea6a" />

<br>

## ✅ Code Style
- **Code Style:** Default IDE Style 사용
<img width="300" src="https://github.com/user-attachments/assets/a8a301bd-1664-4993-b391-61107ae0ce7b" />

- 코드 포멧팅은 단축키 사용
    - **Mac:** ⌘ + Option + L
    - **Window:** Ctrl + Alt + L
- 커밋 전 반드시 코드 포맷팅을 적용
- 불필요한 import 제거 (Optimize Imports)
- Pull Request 시점에서 코드 스타일 검토

<br>

## ✅ 생성자

### `@RequiredArgsConstructor` 사용
- `final` 필드나 `@NonNull` 필드만을 포함하는 생성자는 Lombok 의 `@RequiredArgsConstructor`로 자동 생성

~~~java
@RequiredArgsConstructor
@Service
public class UserService {

    private final UserRepository userRepository;

}
~~~

<br>

### Entity 기본 생성자
- JPA Entity는 **기본 생성자**가 필수입니다.
- 외부 생성을 막기 위해 `@NoArgsConstructor(access = AccessLevel.PROTECTED)` 사용

```java
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
}
```

<br>

### Entity 커스텀 생성자

- **정적 팩토리 메서드 + 빌더 패턴**
- Custom 생성자는 `create[Entity이름]()` 네이밍 사용
- 외부에서는 정적 팩토리 메서드만 사용하도록 유도 (필수값 누락, 잘못된 조합 등을 방지)
- 내부에서는 빌더 패턴 사용 (가독성과 확장성 확보)
- `@Builder(access = AccessLevel.PRIVATE)` 사용으로 외부에서 빌더 패턴 사용 금지 강제
- **생성자 직접 호출 금지**

```java
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Entity
public class Post {

    private final String title;
    private final String content;
    
    @Builder(access = AccessLevel.PRIVATE)
    private Post(String title, String content) {
        this.title = title;
        this.content = content;
    }

    public static Post createPost(String title, String content) {
        return Post.builder()
            .title(title)
            .content(content)
            .build(); 
    }
}
```

<br>

## ✅ Entity 필드 타입: Primitive vs Wrapper
- null 허용 필드 → Wrapper 사용
- 식별자(@Id) → 반드시 Wrapper 사용
- null 불가한 기본 필드 → primitive 사용

```java
@Entity
public class Product {

    // ID는 래퍼 클래스
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // ex. 수량은 null이 될 일이 없으므로 primitive
    private int stockQuantity;

    // ex. 기본 상태는 false → primitive
    private boolean isAvailable;

    // ex. 별도로 설정되지 않으면 null 가능 → 래퍼 클래스
    private Integer reviewScore;

    // ex. soft delete용 → null 허용 → 래퍼
    private Boolean isDeleted;
}
```

<br>

## ✅ DTO 설계

### DTO 는 `record` 사용
- DTO는 `record`를 기본 구조로 사용하며, 생성은 `toDto()`, `toEntity()`로 정의
- 리소스를 생성하는 RequestDto 의 경우 서비스로직에서 Dto 객체를 받기 때문에 인스턴스 메서드 권장     
  (Dto 내부의 데이터를 기반으로 도메인 생성)
- 나머지는 최대한 정적 팩토리 메서드 사용 권장

```java
public record PostRequestDto(String title, String content) {
    public Post toEntity() {
        return Post.createPost(this.title, this.content);
    }
}
```
```java
public record PostResponseDto(String title, String content) {
    public static Post toDto(Post post) {
        return new PostResponseDto.toDto(post.getTitle, post.getContent);
    }
}

```

<br>

## ✅ 컨트롤러 응답 방식

### `ResponseEntity.status()` 사용
- `ResponseEntity.ok()` 대신 **명시적으로 status(HttpStatus.XXX)** 를 사용
- `.body()`는 줄바꿈하여 가독성 확보

```java
@GetMapping("/posts")
public ResponseEntity<List<PostDto>> getPosts() {
    List<PostDto> posts = postService.findAll();

    return ResponseEntity.status(HttpStatus.OK)
            .body(posts);
}
```

<br>

## ✅ 트랜잭션 처리

### 클래스 단위 기본은 `@Transactional(readOnly = true)`
- 읽기 전용이 기본이며, 쓰기 작업이 필요한 경우 메서드 단위로 `@Transactional` 지정

```java
@Transactional(readOnly = true)
@Service
public class PostService {

    private final PostRepository postRepository;

    @Transactional
    public void createPost(PostDto dto) {
        postRepository.save(Post.toEntity(dto.title(), dto.content()));
    }
}
```

<br>

## ✅ 파라미터 줄바꿈 스타일

### 메서드 또는 생성자 파라미터 줄바꿈 기준
- 메서드 또는 생성자 정의 시, **파라미터가 4개 이상**일 경우 줄바꿈  
- 그 외는 한 줄로 작성
- 메서드 또는 생성자 호출 시, **파라미터가 4개 이상이여도 줄바꿈 하지 않음**

```java
// 4줄 이상일 경우
public Post toEntity(
        String title,
        String content,
        String category,
        String writer
) {
    return new Post(title, content, category, writer);
}

// 3줄 이하
public PostDto toDto(String title, String content, String writer) {
    return new PostDto(title, content, writer);
}
```

<br>

### 컨트롤러 메서드 줄바꿈 기준
- 컨트롤러 메서드의 경우 대부분 파라미터에 어노테이션을 사용하기 때문에 파라미터 갯수에 상관없이 **무조건 줄바꿈**

```java
@GetMapping("/{article-id}/comments")
    public ResponseEntity<List<CommentListResponseDto>> getCommentList(
            @PathVariable("article-id") @Positive Long articleId
    ) {
        return ResponseEntity.status(HttpStatus.OK)
                .body(commentService.getCommentListByArticle(articleId));
    }
``` 

<br>

## ✅ return 키워드 위치

### return 키워드는 한 줄 띄우고 작성

```java
public List<PostDto> getAllPosts() {
    List<Post> posts = postRepository.findAll();

    return posts.stream()
            .map(PostDto::toDto)
            .toList();
}
```

### return 키워드만 있는 경우 줄바꿈 ❌

```java
public PostDto getPost(Long id) {
    return postRepository.findById(id);
}
```

<br>

## ✅ 에러 처리 방식

### 공통 에러 처리 정책
- 도메인별로 `ErrorCode` 를 구현한 `enum` 으로 정의
- `@Valid` 검증 실패 시에도 도메인별 에러 메세지를 `enum` 으로 관리
- 모든 에러 응답은 `ErrorResponseDto` 를 통해 일관된 포맷으로 반환됨

### Domain 에러 처리
- 각 도메인에서 발생하는 비즈니스 예외는 `[도메인이름]ErrorCode` `enum` 에 정의
- 해당 `enum` 은 `ErrorCode` 인터페이스를 반드시 구현
- 모든 도메인 비즈니스 에러는 `DomainException` 으로 감싸서 던짐

```java
public enum CommentErrorCode implements ErrorCode {
    NOT_FOUND(HttpStatus.NOT_FOUND, "댓글을 찾을 수 없습니다."),
    NO_PERMISSION(HttpStatus.FORBIDDEN, "댓글에 대한 권한이 없습니다.");

    private final HttpStatus status;
    private final String message;

    // ...생성자, getter 생략
}

throw new DomainException(CommentErrorCode.NOT_FOUND);
```

### @Valid 유효성 검증 에러 처리
- `@Valid` 유효성 검증용 에러 코드는 `[도메인이름]ValidationErrorCode` `enum` 에 정의
- 해당 `enum` 도 `ErrorCode` 인터페이스를 구현
- `@Valid` 어노테이션에서 `ErrorCode` 를 문자열로 삽입
    - `"COMMENT:CONTENT_NOT_BLANK"` [도메인명] + [:] + [열거형 상수명]

```java
public enum CommentValidationErrorCode implements ErrorCode {
    CONTENT_NOT_BLANK(HttpStatus.BAD_REQUEST, "댓글 내용을 입력해주세요."),
    CONTENT_TOO_LONG(HttpStatus.BAD_REQUEST, "댓글은 100자 이내여야 합니다.");

    // ...생성자, getter 생략
}

public record CommentRequestDto(
    @NotBlank(message = "COMMENT:CONTENT_NOT_BLANK")
    @Size(max = 100, message = "COMMENT:CONTENT_TOO_LONG")
    String content
) {}
```

### ValidationErrorCodeResolver 에 @Valid 에러가 발생하는 도메인 추가
- `@Valid` 검증 실패 시, 메시지를 `COMMENT:CONTENT_NOT_BLANK` 처럼 `enum` 으로 해석하여 `ErrorCode` 의 메시지를 가져오는 역할
- 도메인 추가 시 `switch` 문에 `case` 를 추가하여 해당 도메인의 `ValidationErrorCode` `enum` 을 연결해줘야 함

```java
public class ValidationErrorCodeResolver {

    public static String resolve(String key) {
        if (key == null || !key.contains(":")) return "알 수 없는 유효성 검사 오류입니다.";

        String[] parts = key.split(":");
        String domain = parts[0];
        String code = parts[1];

        return switch (domain) {
            case "COMMENT" -> resolveEnum(code, CommentValidationErrorCode.values());
            // TODO: 다른 도메인 케이스도 추가
            default -> "알 수 없는 도메인 메세지입니다.";
        };
    }

    private static <E extends Enum<E> & ErrorCode> String resolveEnum(String code, E[] values) {
        return Arrays.stream(values)
                .filter(e -> e.name().equals(code))
                .findFirst()
                .map(ErrorCode::message)
                .orElse("존재하지 않는 ErrorCode 입니다.");
    }
}
```

### @PathVariable 검증 필수
- 모든 `@PathVariable` 은 `@Positive` 로 검증
- `class` 레벨에 `@Validated` 어노테이션 적용

```java
@Validated
@RestController
@RequiredArgsConstructor
public class CommentController { }

@PostMapping("/{article-id}/comments")
    public ResponseEntity<CommentResponseDto> createRootComment(
            @PathVariable("article-id") @Positive Long articleId, // @Positive 적용
            @RequestBody @Valid CommentRequestDto dto
    ) {
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(commentService.createRootComment(memberId, articleId, dto));
    }
```

<br>