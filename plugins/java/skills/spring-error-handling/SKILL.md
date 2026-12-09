---
name: spring-error-handling
description: "Spring MVC 앱의 예외를 순서 있는 표 하나로 분류해 RFC 9457 응답과 실패 로그 한 줄로 바꾼다 — 도메인 예외, 원인 사슬, 프레임워크 예외, 저장소 장애, Security 401·403, filter 예외. Use when Spring API 의 예외 응답·status·실패 로그를 만들거나 @ExceptionHandler·AuthenticationEntryPoint 를 리뷰할 때."
---

# Spring Error Handling

도메인 예외는 HTTP 를 모른다. `@RestControllerAdvice` 하나가 순서 있는 표로 status·공개 code·내부 reason 을 함께 정하고, RFC 9457 응답(`application/problem+json`) 하나와 실패 로그 한 줄을 만든다. 표 규칙(행 순서, 5xx 일반 code, class)은 `/architecture:error-catalog`, body 멤버는 `/architecture:api-design` 을 따른다. advice 밖에서 끝나는 실패(Spring Security 의 401·403, filter 의 예외)도 같은 표·body·로그 함수를 쓴다. 아래 코드는 Spring Framework 7.0.8·Spring Security 7.1.0 MockMvc, embedded Tomcat 11.0.22, Spring Boot 4.1.0 앱으로 실행해 확인했다.

## Quick Reference

```
예외가 응답이 되는 길
    │
    ├─ 도메인 예외 ─────> HTTP 를 모른다. 문구는 고정, 값은 필드
    ├─ 저장소 장애 ─────> 저장 계층·transaction manager 가 자기 예외로 바꾼다
    ├─ Security 예외 ──> advice 는 다시 던진다 → ProblemResponses 가 401·403
    ├─ filter 의 예외 ─> 가장 바깥 RequestBoundaryFilter 가 같은 표로
    ├─ 분류 ───────────> CATALOG(원인 사슬) → FRAMEWORK(바깥 예외만) → 400–599 status → unclassified 500
    ├─ 응답이 이미 나감 ─> 실패 로그만. status 는 보낸 값
    ├─ 클라이언트 이탈 ──> 실패 로그 + body 없이 status 499
    └─ 그 밖 ──────────> 실패 로그 한 줄 + Problem record 다섯 멤버
```

## 도메인 예외 — 고정 문구, 값은 필드

```java
// 도메인 예외는 HTTP 를 모른다. 문구는 고정하고, 값은 문구가 아니라 필드에 둔다.
public class OrderNotFoundException extends RuntimeException {
    private final long orderId;

    public OrderNotFoundException(long orderId) {
        super("order not found");
        this.orderId = orderId;
    }

    public long orderId() {
        return orderId;
    }
}
```

- 예외에 HTTP status 를 두지 않는다(`NotFoundException(404)`·`@ResponseStatus`·`ResponseStatusException` 대신 도메인 이름). status 는 경계의 표가 정한다.
- 문구에 id·입력 값을 넣지 않는다. 응답·로그에는 문구가 나가지 않고, 값이 필요하면 필드로 꺼낸다.

## 경계 — 순서 있는 표 하나

```java
// 모든 예외를 이 advice 하나가 받는다. 다른 advice 보다 먼저 고르도록 순서를 준다.
@RestControllerAdvice
@Order(Ordered.HIGHEST_PRECEDENCE)
public class ProblemAdvice {
    static final int CLIENT_CLOSED_REQUEST = 499; // nginx 의 비표준 code. 떠난 클라이언트는 받지 못한다
    static final String TYPE_BASE = "https://api.example.com/problems/";

    // code 는 공개 계약이라 바꾸거나 지우지 않는다. reason 은 로그·metric 용이다.
    record ErrorEntry(Class<? extends Throwable> type, int status, String code, String reason) {}

    // 순서가 있다. 처음 맞는 행이 status·code·reason 을 함께 정한다. 이탈이 맨 위, 5xx 가 4xx 보다 위다.
    static final List<ErrorEntry> CATALOG = List.of(
        new ErrorEntry(AsyncRequestNotUsableException.class, CLIENT_CLOSED_REQUEST, "client_error", "http.client_gone"),
        new ErrorEntry(StorageUnavailableException.class, 503, "service_unavailable", "storage.unavailable"),
        new ErrorEntry(InvalidOrderException.class, 400, "invalid_input", "order.invalid_input"),
        new ErrorEntry(OrderNotFoundException.class, 404, "not_found", "order.not_found"),
        new ErrorEntry(NotOrderOwnerException.class, 404, "not_found", "order.not_owner"), // 없는 주문과 같은 응답
        new ErrorEntry(OrderAlreadyPaidException.class, 409, "order_already_paid", "order.already_paid"));

    // Spring MVC 가 요청을 읽다가 던지는 예외. CATALOG 다음에 보고, 바깥 예외만 본다.
    static final List<ErrorEntry> FRAMEWORK = List.of(
        new ErrorEntry(MethodArgumentNotValidException.class, 400, "invalid_input", "http.invalid_body"),
        new ErrorEntry(HandlerMethodValidationException.class, 400, "invalid_input", "http.invalid_argument"),
        new ErrorEntry(HttpMessageNotReadableException.class, 400, "invalid_input", "http.unreadable_body"),
        new ErrorEntry(MethodArgumentTypeMismatchException.class, 400, "invalid_input", "http.invalid_parameter"));

    static final ErrorEntry UNCLASSIFIED = new ErrorEntry(Throwable.class, 500, "internal_server_error", "unclassified");

    // RFC 9457 body. Spring 의 ProblemDetail 은 instance 를 요청 경로로 채워 멤버가 하나 늘어난다.
    record Problem(String type, String title, int status, String code, String request_id) {}

    static Problem problem(ErrorEntry row, String requestId) {
        return new Problem(problemType(row), statusTitle(row.status()), row.status(), row.code(), requestId);
    }

    @ExceptionHandler(Exception.class)
    ResponseEntity<Problem> handle(Exception ex, HttpServletRequest request, HttpServletResponse response) throws Exception {
        // Spring Security 를 쓰지 않으면 이 if 와 import 두 줄을 지운다. 여기서 잡으면 403·401 이 500 이 된다.
        if (ex instanceof AccessDeniedException || ex instanceof AuthenticationException) {
            throw ex; // ExceptionTranslationFilter 가 403 또는 인증 진입점(401)으로 보낸다
        }
        ErrorEntry row = classify(ex);
        String requestId = MDC.get("request_id");
        boolean sent = response.isCommitted();
        LogEvents.requestFailed(requestId, route(request), sent ? response.getStatus() : row.status(),
            row.reason(), errorClass(row.status()), errorKind(ex), ex);
        if (sent) {
            return null; // 응답이 이미 나갔다. body 를 더 쓰면 응답이 깨진다
        }
        if (row.status() == CLIENT_CLOSED_REQUEST) {
            response.setStatus(CLIENT_CLOSED_REQUEST); // 받을 클라이언트가 없다. status 는 access log·metric 용이다
            return null;
        }
        response.setHeader(HttpHeaders.CONTENT_LENGTH, null); // handler 가 다른 body 를 위해 둔 값을 지운다
        HttpHeaders headers = new HttpHeaders();
        if (ex instanceof ErrorResponse framework) {
            headers.addAll(framework.getHeaders()); // 405 의 Allow, 415 의 Accept
        }
        headers.set("X-Content-Type-Options", "nosniff");
        return ResponseEntity.status(row.status()).headers(headers).contentType(MediaType.APPLICATION_PROBLEM_JSON).body(problem(row, requestId));
    }

    static ErrorEntry classify(Throwable ex) {
        for (ErrorEntry row : CATALOG) {
            if (causedBy(ex, row.type())) { // 원인 사슬까지 본다. 사슬 순서가 아니라 행 순서가 이긴다
                return row;
            }
        }
        // Spring MVC 예외는 바깥 예외만 본다. 원인까지 찾으면 의존 서비스 client 가 감싼 같은 타입(RestClient 의
        // 응답 파싱 실패 등)이 클라이언트 400 이 된다. status 가 행과 다르면(반환값 검증 실패는 500) 아래로 간다.
        int status = ex instanceof ErrorResponse framework ? framework.getStatusCode().value() : 0;
        for (ErrorEntry row : FRAMEWORK) {
            if (row.type().isInstance(ex) && (status == 0 || status == row.status())) {
                return row;
            }
        }
        if (status >= 400 && status <= 599) { // 없는 경로·405·415 등. 3xx 를 담은 ResponseStatusException 은 unclassified
            return new ErrorEntry(ex.getClass(), status, genericCode(status), "http.framework_error");
        }
        return UNCLASSIFIED;
    }

    // ex 와 그 원인 가운데 types 의 인스턴스가 있는지 본다. 사슬 깊이는 16 까지만 본다.
    static boolean causedBy(Throwable ex, Class<?>... types) {
        Throwable t = ex;
        for (int depth = 0; t != null && depth < 16; depth++, t = t.getCause()) {
            for (Class<?> type : types) {
                if (type.isInstance(t)) {
                    return true;
                }
            }
        }
        return false;
    }

    // 원인 사슬의 기반 시설 분류. 같은 reason 안에서 원인을 가른다.
    static String errorKind(Throwable ex) {
        if (causedBy(ex, TimeoutException.class)) {
            return "deadline_exceeded";
        }
        if (causedBy(ex, CancellationException.class, InterruptedException.class, AsyncRequestNotUsableException.class)) {
            return "canceled";
        }
        if (causedBy(ex, SocketTimeoutException.class, HttpTimeoutException.class)) {
            return "network_timeout";
        }
        if (causedBy(ex, SocketException.class, UnknownHostException.class)) {
            return "network_error";
        }
        return "other";
    }

    record StatusName(String code, String title) {}

    // 일반 code 와 RFC 9110 문구. 리터럴로 적는다: HttpStatus 문구에서 만들면 표에 없는 code(406 의
    // not_acceptable)가 나가고, 416·418 처럼 RFC 9110 이름과 다른 문구도 있다.
    static final Map<Integer, StatusName> STATUS_NAMES = Map.ofEntries(
        entry(400, new StatusName("bad_request", "Bad Request")),
        entry(401, new StatusName("unauthorized", "Unauthorized")),
        entry(403, new StatusName("forbidden", "Forbidden")),
        entry(404, new StatusName("not_found", "Not Found")),
        entry(405, new StatusName("method_not_allowed", "Method Not Allowed")),
        entry(408, new StatusName("request_timeout", "Request Timeout")),
        entry(409, new StatusName("conflict", "Conflict")),
        entry(413, new StatusName("content_too_large", "Content Too Large")),
        entry(415, new StatusName("unsupported_media_type", "Unsupported Media Type")),
        entry(422, new StatusName("unprocessable_content", "Unprocessable Content")),
        entry(429, new StatusName("too_many_requests", "Too Many Requests")),
        entry(500, new StatusName("internal_server_error", "Internal Server Error")),
        entry(502, new StatusName("bad_gateway", "Bad Gateway")),
        entry(503, new StatusName("service_unavailable", "Service Unavailable")),
        entry(504, new StatusName("gateway_timeout", "Gateway Timeout")));

    static String genericCode(int status) {
        StatusName name = STATUS_NAMES.get(status);
        if (name != null) {
            return name.code();
        }
        return status < 500 ? "client_error" : "server_error";
    }

    // 표에 없는 status 만 Spring 의 문구를 쓴다.
    static String statusTitle(int status) {
        StatusName name = STATUS_NAMES.get(status);
        if (name != null) {
            return name.title();
        }
        HttpStatus known = HttpStatus.resolve(status);
        return known == null ? "" : known.getReasonPhrase();
    }

    // type 과 code 는 1:1 이다. 일반 code 는 about:blank(status 말고는 의미가 없다).
    static String problemType(ErrorEntry row) {
        return row.code().equals(genericCode(row.status())) ? "about:blank" : TYPE_BASE + row.code();
    }

    // 실패 status 를 묶는다: 떠난 클라이언트, 거절된 요청, 의존성 장애, 결함.
    static String errorClass(int status) {
        if (status == CLIENT_CLOSED_REQUEST) {
            return "canceled";
        }
        if (status < 500) {
            return "rejected";
        }
        return status == 502 || status == 503 || status == 504 ? "unavailable" : "fault";
    }

    // 맞은 라우트를 "GET /api/v1/orders/{id}" 로 적는다. 경로 값이 아니라 패턴이고, 맞은 라우트가 없으면 빈 값이다.
    static String route(HttpServletRequest request) {
        Object pattern = request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE);
        return pattern == null ? "" : request.getMethod() + " " + pattern;
    }
}
```

- 이름만으로 package 가 드러나지 않는 import: `org.springframework.web.ErrorResponse`(Spring MVC 예외가 status·header 를 담는 interface), `org.springframework.web.context.request.async.AsyncRequestNotUsableException`(응답을 쓰려는데 클라이언트가 떠났다), `org.springframework.web.method.annotation` 의 `HandlerMethodValidationException`·`MethodArgumentTypeMismatchException`, Spring Security 의 `org.springframework.security.access.AccessDeniedException`·`org.springframework.security.core.AuthenticationException`, `static java.util.Map.entry`.
- `CATALOG` 행은 원인 사슬 전체에서 찾고 행 순서가 이긴다. 저장소 장애(`StorageUnavailableException`)를 원인으로 가진 `OrderNotFoundException` 은 503 이다(실측).
- `FRAMEWORK` 행은 바깥 예외만 본다. 의존 서비스가 깨진 JSON 을 주면 `RestClient` 는 원인에 `HttpMessageNotReadableException` 을 담은 예외를 던지는데, 원인까지 찾으면 클라이언트 400 이 된다(실측: 바깥만 보면 500 `unclassified`).
- `ErrorResponse` 가 아닌 Spring MVC 의 클라이언트 오류(`HttpMessageNotReadableException`·`MethodArgumentTypeMismatchException`)는 행이 있어야 한다. 없으면 500 `unclassified` 다. 넓은 `TypeMismatchException` 으로 잡으면 변환기가 없는 서버 버그(`ConversionNotSupportedException`)도 400 이 된다(실측). 없는 경로·405·415 는 `ErrorResponse` 라 마지막 프레임워크 행으로 온다. status 가 400–599 밖(303·304 를 담은 `ResponseStatusException`)이면 unclassified 다. 304 는 content 를 가질 수 없다(RFC 9110 §15.4.5).
- 인자에 `@Min` 같은 제약을 두면 Spring 이 `HandlerMethodValidationException` 을 던지고, 같은 method 의 `@Valid @RequestBody` 검증 실패도 이 예외로 바뀐다(실측). 그래서 `MethodArgumentNotValidException` 과 같은 code 로 보낸다. 반환값 검증 실패는 status 500 이라 행과 맞지 않아 프레임워크 행(500)으로 간다.
- Spring Security 를 쓰면 `@PreAuthorize`·소유자 검사가 던진 `AccessDeniedException` 을 이 advice 가 먼저 잡아 403 이 500 이 된다(실측). 다시 던지면 `ExceptionTranslationFilter` 가 403, 익명이면 인증 진입점(401)으로 보낸다. 이 응답과 filter 단계의 401·403 은 advice 를 거치지 않으므로 아래 `ProblemResponses` 를 진입점·거부 handler 로 건다.
- `@Order` 가 없으면 먼저 등록된 다른 advice 가 이긴다. `ResponseEntityExceptionHandler` 를 상속한 advice 는 Spring MVC 예외를 가져가 `"detail":"Method 'DELETE' is not supported."` 같은 body 를 쓴다(실측). Spring Boot 의 `spring.mvc.problemdetails.enabled` 가 등록하는 handler 는 `@Order(0)` 이다. 이 설정을 켠 Spring Boot 4.1.0 앱에서도 이 advice 가 405 를 받았다(실측).
- body 는 `Problem` record 의 다섯 멤버다. `ProblemDetail` 을 쓰면 Spring 이 비어 있는 `instance` 를 요청 경로로 채워 멤버가 하나 늘고, 7.0 은 `type` 을 두지 않으면 멤버를 뺀다(실측). Content-Type 을 정해 두므로 `Accept: application/xml` 요청의 406 도 problem JSON 이다(실측).
- handler 가 다른 body 를 위해 둔 `Content-Length` 는 지운다. 남기면 Tomcat 이 그 길이에서 body 를 자르거나 클라이언트가 나머지를 기다린다(Tomcat 11.0.22 실측). Servlet 6.1 `setHeader` 는 값이 null 이면 그 header 를 지운다. MockMvc 의 응답 객체는 이 호출로 지우지 않으므로 실제 container 로 확인한다.
- request_id 는 아래 `RequestBoundaryFilter` 가 요청마다 만들어 `X-Request-ID` header 와 MDC `request_id` 에 둔다. 실패 로그는 `/observability:logging-application-convention` 의 이벤트 함수다. `exception_type` 은 원인 사슬의 타입 이름을 쉼표로 잇는다:

```java
// 실패 하나에 한 줄. 예외는 타입 이름만 남긴다. 문구에는 SQL·요청 값이 섞일 수 있다.
public static void requestFailed(String requestId, String route, int status, String reason, String errorClass,
                                 String errorKind, Throwable cause) {
    LOG.atWarn()
        .setMessage("request failed")
        .addKeyValue("event", "http.request.failed")
        .addKeyValue("request_id", requestId)
        .addKeyValue("route", route)
        .addKeyValue("status", status)
        .addKeyValue("error_reason", reason)
        .addKeyValue("error_class", errorClass)
        .addKeyValue("error_kind", errorKind)
        .addKeyValue("exception_type", exceptionTypes(cause))
        .log();
}

// 원인 사슬의 타입 이름을 쉼표로 잇는다. 감싼 예외(ServletException 등) 뒤의 원래 타입이 보인다.
static String exceptionTypes(Throwable cause) {
    Set<String> types = new LinkedHashSet<>();
    Throwable t = cause;
    for (int depth = 0; t != null && depth < 16; depth++, t = t.getCause()) {
        types.add(t.getClass().getName());
    }
    return String.join(",", types);
}
```

- 핸들러가 없는 404 는 DispatcherServlet 이 `org.springframework.web.servlet.PageNotFound` logger 에 WARN 을 한 줄 더 남긴다(실측).
- 테스트: MockMvc `standaloneSetup(controller).setControllerAdvice(new ProblemAdvice())` 로 행마다 status·body 다섯 멤버·header(405 `Allow`, 415 `Accept`, `nosniff`)·로그 한 줄(Logback `ListAppender` 의 key-value)을 확인하고, 원인 문장이 body·로그에 없는지 본다. 의존 서비스 오류(stub 서버가 깨진 JSON), 변환기 없는 인자, 인자·반환값 제약, 3xx·406·507 `ResponseStatusException`, `ExceptionTranslationFilter` 를 붙인 Security 거부(403·401)도 요청으로 본다. `Content-Length` 는 embedded Tomcat 에 raw socket 으로 요청해 확인한다. 표 규칙(이탈 행이 맨 위, 5xx 행이 4xx 행 위, 5xx 는 일반 code, code·reason 형식과 중복, 같은 code 는 같은 status)도 검사한다. 고의 위반 27종(`@Order` 삭제, 원인 사슬 안 보기, 사슬 순서 우선, 프레임워크 행이 사슬을 봄, Security 예외를 다시 던지지 않음, header 복사 삭제, committed 검사 삭제, 넓은 `TypeMismatchException` 행, status 문구로 code 만들기, `Content-Length` 남김(Tomcat 에서만 드러남), 로그에 예외 문장 등)이 모두 실패했다.

## 저장소 장애 — 처음 받는 곳에서 자기 예외로

표는 Spring·driver 예외 타입을 모른다(`/architecture:error-catalog`: 저장소 오류는 처음 받는 곳에서 바꾼다). 저장 계층은 연결 실패 `DataAccessResourceFailureException`(`JdbcClient`·`JdbcTemplate` 이 연결을 얻지 못한 `CannotGetJdbcConnectionException` 포함)을 잡아 `throw new StorageUnavailableException(e)` 로 바꾸고, 표에는 이 예외의 행을 둔다. `@Transactional` 은 저장 계층보다 먼저 연결을 얻으므로 transaction manager 도 감싼다.

```java
// 저장소에 닿지 못했다. 저장 계층이 Spring·driver 예외를 받는 곳에서 이것으로 바꾼다.
public class StorageUnavailableException extends RuntimeException {
    public StorageUnavailableException(Throwable cause) {
        super("storage unavailable", cause);
    }
}

// @Transactional 은 adapter 보다 먼저 연결을 얻는다. 거기서 난 연결 실패도 같은 예외로 바꾼다.
public class StorageTransactionManager implements PlatformTransactionManager {
    private final PlatformTransactionManager delegate;

    public StorageTransactionManager(PlatformTransactionManager delegate) {
        this.delegate = delegate;
    }

    @Override
    public TransactionStatus getTransaction(TransactionDefinition definition) {
        try {
            return delegate.getTransaction(definition);
        } catch (CannotCreateTransactionException e) {
            throw new StorageUnavailableException(e);
        }
    }

    @Override public void commit(TransactionStatus status) { delegate.commit(status); }
    @Override public void rollback(TransactionStatus status) { delegate.rollback(status); }
}

// Spring Boot 의 transaction manager 를 대신한다. customizer 로 spring.transaction.* 설정을 그대로 적용한다.
@Bean
PlatformTransactionManager transactionManager(DataSource dataSource, ObjectProvider<TransactionManagerCustomizers> customizers) {
    JdbcTransactionManager delegate = new JdbcTransactionManager(dataSource);
    customizers.ifAvailable(c -> c.customize(delegate));
    return new StorageTransactionManager(delegate);
}
```

- `@Transactional` 시작의 연결 실패는 `CannotCreateTransactionException`(원인은 driver 의 `SQLException`)이다. `DataAccessException` 이 아니고 원인에도 `DataAccessResourceFailureException` 이 없어서 저장 계층의 catch 도 그 타입의 표 행도 잡지 못해 500 `unclassified` 가 된다(실측). 감싸면 503 이고 commit·rollback 은 그대로 delegate 로 간다(실측). JPA 면 `JpaTransactionManager` 를 감싼다(실행하지 않았다).
- 이 bean 이 있으면 Spring Boot 는 transaction manager 를 따로 만들지 않는다. customizer 를 부르지 않으면 `spring.transaction.default-timeout` 같은 설정이 빠진다(Spring Boot 4.1.0 실측). import: `org.springframework.boot.transaction.autoconfigure.TransactionManagerCustomizers`(Spring Boot 4), `org.springframework.jdbc.support.JdbcTransactionManager`, `org.springframework.transaction.CannotCreateTransactionException`.

## advice 밖의 실패 — Security 401·403, filter 의 예외

Spring Security 의 401·403(advice 가 다시 던진 거부 포함)과 다른 filter 가 던진 예외는 DispatcherServlet 밖에서 끝나 advice 를 거치지 않는다. 기본 처리에 맡기면 body 형식이 다르고 실패 로그가 없다. Security 의 기본 401 은 body 가 없고 `WWW-Authenticate` 의 `error_description` 에 token 검증 문장을 싣는다. filter 의 예외는 Tomcat 단독이면 예외 문장·stack·server 정보가 든 HTML 이 되고, Spring Boot 면 `/error` 의 JSON 이 나가며 Tomcat 이 예외 문장과 stack 을 자기 logger 에 남긴다(모두 실측). 진입점·거부 handler 하나와 가장 바깥 filter 하나가 advice 의 표·body·로그 함수를 함께 쓴다.

```java
// advice 밖의 실패(Spring Security 의 401·403, filter 의 예외)도 advice 와 같은 body 와 실패 로그로 쓴다.
@Component
public class ProblemResponses implements AuthenticationEntryPoint, AccessDeniedHandler {
    static final ErrorEntry UNAUTHENTICATED = new ErrorEntry(AuthenticationException.class, 401, "unauthorized", "auth.unauthenticated");
    static final ErrorEntry ACCESS_DENIED = new ErrorEntry(AccessDeniedException.class, 403, "forbidden", "auth.access_denied");

    private final JsonMapper json;

    public ProblemResponses(JsonMapper json) {
        this.json = json;
    }

    // 자격 증명이 없거나 틀리면 401 이다. 인증 서버·저장소 장애(AuthenticationServiceException)는 표가 정한다.
    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException ex) throws IOException {
        ErrorEntry row = ex instanceof AuthenticationServiceException ? ProblemAdvice.classify(ex) : UNAUTHENTICATED;
        if (row == UNAUTHENTICATED) {
            response.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer"); // 401 은 challenge 를 보내야 한다. 검증 문장은 싣지 않는다
        }
        write(request, response, row, ex);
    }

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response, AccessDeniedException ex) throws IOException {
        write(request, response, ACCESS_DENIED, ex);
    }

    void write(HttpServletRequest request, HttpServletResponse response, ErrorEntry row, Throwable ex) throws IOException {
        String requestId = MDC.get("request_id");
        boolean sent = response.isCommitted();
        LogEvents.requestFailed(requestId, ProblemAdvice.route(request), sent ? response.getStatus() : row.status(),
            row.reason(), ProblemAdvice.errorClass(row.status()), ProblemAdvice.errorKind(ex), ex);
        if (sent) {
            return; // 응답이 이미 나갔다
        }
        response.resetBuffer(); // 안쪽에서 쓰다 만 body 를 지운다. header(CORS 등)는 남는다
        response.setHeader(HttpHeaders.CONTENT_LENGTH, null);
        response.setStatus(row.status());
        response.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        response.setHeader("X-Content-Type-Options", "nosniff");
        byte[] body = json.writeValueAsBytes(ProblemAdvice.problem(row, requestId));
        try {
            response.getOutputStream().write(body);
        } catch (IllegalStateException writerInUse) { // 안쪽이 이미 getWriter() 를 불렀다. body 는 ASCII 다
            response.getWriter().write(new String(body, StandardCharsets.UTF_8));
        }
    }
}

// 가장 바깥 filter. 요청마다 ID 를 만들고, DispatcherServlet 밖(다른 filter)에서 난 예외도
// advice 와 같은 body 와 실패 로그로 바꾼다. 그대로 두면 container 의 오류 처리로 간다.
public class RequestBoundaryFilter extends OncePerRequestFilter {
    private final ProblemResponses problems;

    public RequestBoundaryFilter(ProblemResponses problems) {
        this.problems = problems;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String id = UUID.randomUUID().toString(); // tracing 을 쓰면 trace ID 를 쓴다
        response.setHeader("X-Request-ID", id);
        MDC.put("request_id", id);
        try {
            chain.doFilter(request, response);
        } catch (ServletException | IOException | RuntimeException ex) {
            problems.write(request, response, ProblemAdvice.classify(ex), ex);
        } finally {
            MDC.remove("request_id");
        }
    }
}

// SecurityFilterChain bean 안에서. 인증 방식마다 진입점이 따로 있어 resource server 에도 건다.
http.exceptionHandling(e -> e.authenticationEntryPoint(problems).accessDeniedHandler(problems))
    .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()).authenticationEntryPoint(problems));

@Bean
FilterRegistrationBean<RequestBoundaryFilter> requestBoundaryFilter(ProblemResponses problems) {
    FilterRegistrationBean<RequestBoundaryFilter> bean = new FilterRegistrationBean<>(new RequestBoundaryFilter(problems));
    bean.setOrder(Ordered.HIGHEST_PRECEDENCE + 2); // HTTP observation filter(+1) 안쪽, Spring Security(-100) 바깥
    return bean;
}
```

- `exceptionHandling` 만 걸면 token 없음·권한 부족은 이 handler 로 오지만 틀린 token 은 resource server 의 기본 진입점이 받는다(실측). `httpBasic` 같은 다른 인증 방식을 쓰면 그 진입점에도 같은 객체를 건다.
- `AuthenticationServiceException` 은 401 이 아니라 표가 정한다. 인증 저장소 장애(원인이 `StorageUnavailableException` 인 `InternalAuthenticationServiceException`)는 503 이다. resource server 는 JWK set 을 받지 못한 `JwtException` 을 `AuthenticationServiceException` 으로 감싸 chain 밖으로 다시 던지고, 가장 바깥 filter 가 받아 500 `unclassified` 다(모두 실측).
- import: `tools.jackson.databind.json.JsonMapper`(Jackson 3, Spring Boot 4 가 bean 으로 둔다), `org.springframework.security.web.AuthenticationEntryPoint`, `org.springframework.security.web.access.AccessDeniedHandler`, `org.springframework.security.authentication.AuthenticationServiceException`, `org.springframework.boot.web.servlet.FilterRegistrationBean`.
- 테스트: `webAppContextSetup` MockMvc 에 이 filter·`springSecurityFilterChain`·예외를 던지는 filter 를 차례로 붙여 token 없음·틀린 token·권한 부족·소유자 검사·filter 예외·JWK set 장애·인증 저장소 장애·`@Transactional` 시작의 연결 실패를 요청으로 본다. 쓰다 만 body·CORS header·`getWriter()` 뒤의 예외와 filter 가 없을 때의 기본 응답은 embedded Tomcat, auto-configuration 과의 연결(Spring Boot 의 problem handler 를 켠 채 advice 순서, transaction manager 대체와 customizer, filter 순서)은 Spring Boot 4.1.0 앱에 HTTP 로 요청해 본다.

## Anti-Patterns

| 실수 | 문제 | 해결 |
|---|---|---|
| Controller 에서 try-catch | 예외 처리가 흩어지고 응답 형식이 갈린다 | 예외를 던지고 advice 하나가 받는다 |
| 예외에 HTTP status (`NotFoundException(404)`·`@ResponseStatus`·`ResponseStatusException`) | 도메인이 HTTP 를 알게 되고 status 가 흩어진다 | 도메인 이름의 예외 + 경계의 표 |
| 표가 받는 도메인 예외의 문구에 id·입력 값 | 문구는 응답·로그에 나가지 않아 값을 볼 곳이 없다 | 값은 예외의 필드 |
| `ProblemDetail` 을 body 로 반환 | Spring 이 `instance` 를 채워 멤버가 여섯이 된다 | `Problem` record |
| `@Order` 없는 advice | 먼저 등록된 advice(`ResponseEntityExceptionHandler` 상속)가 Spring MVC 예외를 가져가 문장을 `detail` 에 쓴다 | `@Order(Ordered.HIGHEST_PRECEDENCE)` |
| 실패 로그에 `e.getMessage()`·stack | 문구에 SQL·요청 값이 섞인다 | 원인 사슬의 타입 이름만 (`exception_type`) |
| 표에 Spring·driver 예외 타입 (`DataAccessResourceFailureException`) | `@Transactional` 시작의 연결 실패(`CannotCreateTransactionException`)를 놓쳐 500 이 된다 | 저장 계층과 transaction manager 가 `StorageUnavailableException` 으로 바꾼다 |
| Security 의 401·403 과 filter 의 예외를 기본 처리에 맡김 | 401 body 가 없고 header 에 token 검증 문장이 실린다. filter 예외는 container 의 오류 응답이 되고 실패 로그가 없다 | `ProblemResponses` 를 진입점·거부 handler 로, 가장 바깥에 `RequestBoundaryFilter` |

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — 표의 행마다 MockMvc 요청으로 status·body 다섯 멤버(499 는 body 없음)·header(405 `Allow`, 415 `Accept`, `nosniff`)·실패 로그 한 줄을 확인한다
2. **[기능 검증]** — handler 가 둔 `Content-Length` 가 지워지는지는 embedded Tomcat 같은 실제 container 로 확인한다. MockMvc 의 응답 객체는 `setHeader(name, null)` 로 header 를 지우지 않는다
3. **[기능 검증]** — Security 의 401·403(token 없음, 틀린 token, 권한 부족)과 filter 가 던진 예외가 advice 와 같은 body·실패 로그이고, DB 에 닿지 못한 `@Transactional` 요청이 503 이다
4. **[안전성]** — 원인 문장(`getMessage()`)과 stack 이 응답 body·실패 로그·`WWW-Authenticate` 에 없다
5. **[일관성]** — 표 규칙(이탈 행이 맨 위, 5xx 행이 4xx 행 위, 5xx 는 일반 code, 같은 code 는 같은 status)을 테스트가 검사한다. code·reason 형식은 `/architecture:error-catalog`, body 는 `/architecture:api-design`, 로그 이벤트는 `/observability:logging-application-convention` 과 맞는다

## 압축 후보

400줄을 넘는다. 줄이려면 "저장소 장애"·"advice 밖의 실패" 두 절을 경계 연결 skill 로 나누거나, `STATUS_NAMES`·`errorKind` 처럼 `/architecture:error-catalog` 의 표를 옮긴 부분을 공통 class 로 뺀다.

## 참조 스킬

- [spring-patterns](../spring-patterns/SKILL.md) — 계층·트랜잭션·DTO · [spring-security](../spring-security/SKILL.md) — SecurityFilterChain, Method Security · [spring-testing](../spring-testing/SKILL.md) — MockMvc 슬라이스 테스트
- `/architecture:error-catalog` — 표 규칙·일반 code·class · `/architecture:api-design` — RFC 9457 body · `/observability:logging-application-convention` — 로그 이벤트 카탈로그

## Sources / Verified

출처와 로컬 실측의 전문은 [2026-12-09 오류 카탈로그 검증 기록](https://github.com/ressKim-io/ress-claude-agents/blob/main/docs/audit/2026-12-09-error-catalog-verification.md) §7.2·§8 에 있다.

- Spring Framework 7.0.8 (`spring-web`·`spring-webmvc`·`spring-jdbc`·`spring-tx`) · Spring Security 7.1.0 · Spring Boot 4.1.0 · Tomcat 11.0.22 — 검증일 2026-12-09 · ✅ 로컬 실측 (MockMvc 고의 위반 27종, Security·filter·저장소 경계 MockMvc, Spring Boot 앱 HTTP 요청, embedded Tomcat raw socket) · Claude
- Spring Boot v4.2.0 `WebMvcAutoConfiguration` — `spring.mvc.problemdetails.enabled` 의 handler 가 `@Order(0)` — 검증일 2026-12-09 · ✅ verified (소스) · Claude
- ⚠️ unverified — Tomcat 의 committed 응답·클라이언트 이탈(499), Jetty·Undertow 의 `setHeader(name, null)`·`getWriter()` 뒤 처리, JPA transaction manager 감싸기, `httpBasic` 진입점
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) · [RFC 9110 §15.4.5](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) — 304 는 content 를 갖지 않는다 · [§15.5.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.2) — 401 은 `WWW-Authenticate` 를 보내야 한다 · [Servlet 6.1 `HttpServletResponse.setHeader`](https://jakarta.ee/specifications/servlet/6.1/apidocs/jakarta.servlet/jakarta/servlet/http/HttpServletResponse.html) "Passing `null` as the value removes all headers with the given name" — 검증일 2026-12-09 · ✅ verified · Claude
