작성일: 2025-07-06    
관련 서비스/영역: Spring Boot, Bean Validation, 예외 처리 구조 설계

<br>

## 📌 문제 상황
- `Bean Validation` 기반의 필드 유효성 검증(@NotBlank, @Size 등)에서 발생하는 예외를 `ErrorCode` 로 통일하여 처리하고자 했음
- 하지만 `@Valid` 기반 예외는 Spring 내부에서 `MethodArgumentNotValidException` 을 자동으로 발생시키므로 커스텀 예외로 변환하거나 에러 코드를 명시적으로 지정할 수 없음
- 그 결과 도메인별로 `ErrorCode` 를 분리하고 싶어도 `ValidationExceptionHandler` 에서 하나의 도메인만 처리가 가능했음

<br>

## 🕵️‍♂️ 발생 원인
- Spring 은 `@Valid` 검증 실패 시 `MethodArgumentNotValidException` 을 발생시키며 이 예외는 필드별 에러 메시지를 `String` 으로만 제공함
- 따라서 개발자가 직접 `ErrorCode enum` 을 명시하여 던질 수 없음
- 메시지 기반 분기는 가능하지만 **“어떤 도메인에서 발생한 유효성 에러인지”** 를 런타임에 구분할 수 없어 `CommentValidationErrorCode`, `MemberValidationErrorCode` 등 도메인별 열거형 활용이 제한됨

<br>

## ⚠️ 에러 메시지 / 로그(Optional)
~~~json
{
    "timestamp": "2025-07-07T00:00:26.005758+09:00",
    "message": "필드 검증에 실패했습니다.",
    "status": 400,
    "code": "BAD_REQUEST",
    "errors": {
        "content": "댓글 내용을 입력해주세요."
    }
}
~~~

<br>

## ✅ 해결 방안

| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. @Valid 메세지에 "도메인:코드" 형식으로 작성 후 resolver 로 enum 매핑 | 메세지를 ErrorCode enum 으로 직접 연결해 일관된 구조 유지 가능, 도메인별 코드 관리 가능 | enum 과 resolver 를 매번 확장해야 함 |
| B. 모든 유효성 검증을 커스텀 어노테이션으로 대체 | 완전한 열거형 관리 가능 | 구현 복잡도 큼, 유지보수성 떨어짐 |
| C. @Valid 메시지를 어노테이션에 직접 문자열로 작성 | 간단한 구현으로 빠르게 적용 가능 | 메시지 포맷이 일관되지 않음, 메시지 중앙 관리 불가, 도메인 구분 불가 |

~~~ java
# A 방식 사용 예시

// Dto
public record CommentRequestDto(
        @NotBlank(message = "COMMENT:CONTENT_NOT_BLANK") // 도메인:코드 형식으로 작성
        @Size(max = 100, message = "COMMENT:CONTENT_TOO_LONG")
        String content
) {
}

// Handler Method
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ErrorResponseDto> handleValidation(MethodArgumentNotValidException ex) {
    Map<String, String> errors = new HashMap<>();

    ex.getBindingResult().getFieldErrors().forEach(error -> {
        String errorField = error.getField();
        String rawCode = Objects.requireNonNull(error.getDefaultMessage(), "Validation 의 error message 가 null 입니다.");
        String resolved = ValidationErrorCodeResolver.resolve(rawCode); // resolver 를 통해 변환
        errors.put(errorField, resolved);
    });

    return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ErrorResponseDto.toDto(ValidationErrorCode.FIELD_VALIDATION_ERROR, errors));
}

// ValidationErrorCodeResolver 세부 구현
public class ValidationErrorCodeResolver {

    public static String resolve(String key) {
        if (key == null || !key.contains(":")) return "알 수 없는 유효성 검사 오류입니다.";

        String[] parts = key.split(":");
        String domain = parts[0];
        String code = parts[1];

        return switch (domain) {
            case "COMMENT" -> resolveEnum(code, CommentValidationErrorCode.values()); // 추후 다른 도메인 case 추가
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

~~~

<br>

## 🤔 결론
- C. Resolver 도입 방식을 선택
- 이유는 Spring 의 검증 로직 흐름을 유지하면서도 `enum` 으로 메시지를 관리할 수 있고 도메인별로 `ErrorCode` 를 나누어 유지보수성을 확보할 수 있기 때문
- "도메인:에러코드" 포맷을 표준화하여 메시지를 작성하고 해당 키를 통해 `ErrorCode enum` 을 동적으로 매핑하여 처리

<br>

## 🚨 후속 조치(Optional)
- 모든 `@Valid` 메세지를 `도메인:코드` 포맷으로 작성 및 포맷 문서화
- `ValidationErrorCodeResolver` 에 각 도메인별 `enum` 등록
- 새로운 도메인 추가 시 `enum + resolver` 만 확장하면 되도록 설계

<br>

## 📂 관련 링크
- [PR #32 - feat: Comment 도메인 ErrorCode 및 Validation 에러 처리 구조 설계 및 적용](https://github.com/Developer-Groo/Mobble-Server/pull/32)
- [참고한 외부 문서 또는 블로그](https://example.com)

<br>