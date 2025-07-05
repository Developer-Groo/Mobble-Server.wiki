# 🔧 @ExceptionHandler 가 구체 예외보다 Exception.Class 를 먼저 타는 문제
작성일: 2025-07-05  
관련 서비스/영역: Spring Boot, 예외 처리, Bean Lifecycle

<br>

## 📌 문제 상황
- `@Valid` 검증 실패 시 `MethodArgumentNotValidException` 에 대한 핸들러가 호출되지 않고 더 포괄적인 `Exception.class` 핸들러가 먼저 호출됨
- `@RestControllerAdvice` 에 각각 `Global`, `Validation`, `Domain` 관련 예외 핸들러를 정의해 두었고 `MethodArgumentNotValidException` 을 처리하는 핸들러가 동작하지 않음

<br>

## 🕵️‍♂️ 발생 원인
- Spring 은 예외가 발생했을 때 가장 구체적인 핸들러를 선택하지만 여러 `@ControllerAdvice` 클래스가 있을 경우 클래스 간 우선순위에 따라 처리 순서가 결정됨
- `Exception.class` 를 처리하는 핸들러가 더 높은 우선순위로 등록되어 있어, 구체적인 예외인 `MethodArgumentNotValidException` 도 포괄적으로 먼저 처리되고 있었음
- 디버깅을 통해 다음 사항을 확인함:
    - `@PostConstruct` 를 사용해 예외 핸들러 클래스가 정상적으로 빈으로 등록되고 있는지 확인
    - `Exception.class` 핸들러에서 발생한 예외 타입을 로그로 출력해보니 `MethodArgumentNotValidException` 가 정상적으로 발생하고 있음을 확인
    - 즉 예외는 발생했지만 우선순위 때문에 구체적인 핸들러가 호출되지 않은 것

<br>

## ⚠️ 에러 메시지 / 로그(Optional)
~~~text
2025-07-05T16:49:35.646+09:00  INFO 10317 --- [Mobble-Server] [nio-8080-exec-6] c.m.m.g.e.h.GlobalExceptionHandler       : ex: org.springframework.web.bind.MethodArgumentNotValidException
~~~

<br>

## ✅ 해결 방안

| 해결 방법 | 장점 | 단점 |
|-----------|------|------|
| A. 모든 예외 핸들러를 하나의 `@ControllerAdvice` 에 통합 | 우선순위 문제 없음 | 클래스가 커질 수 있음, 유지보수 어려움 |
| B. `@Order` 를 사용해 구체적인 예외 핸들러의 우선순위를 높게 지정 | 클래스 분리 유지 가능 | 우선순위 관리 필요 |

~~~ java
# B 방식 사용 예시

// 우선순위 높게 지정
@Order(1)
@RestControllerAdvice
public class SpecificExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponseDto> handleValidation(MethodArgumentNotValidException ex) {
        // ...
    }
}

// 우선순위 낮게 지정
@RestControllerAdvice
@Order(3)
public class GlobalExceptionHandler {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponseDto> handleException(Exception ex) {
        // ...
    }
}
~~~

<br>

## 🤔 결론
- `@Order` 를 통해 구체적인 예외 핸들러 클래스의 우선순위를 높게 설정하는 방식(B) 을 선택함.
- 클래스를 분리해서 관리할 수 있고 예외별 책임 분리도 명확해짐.
- 이 방식은 프로젝트 규모가 커질수록 유지보수 측면에서도 유리하다고 판단됨.

<br>

## 🚨 후속 조치(Optional)
- 모든 `@ControllerAdvice` 클래스에 대해 @Order 명시
- 예외 종류별로 `handler` 분리 시 반드시 우선순위 고려

<br>

## 📂 관련 링크
- [Spring 공식 문서 - Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)

<br>