---
name: spring-patterns
description: "Spring Boot 핵심 설계 규칙 — 계층 구조, @Transactional 규칙, DTO vs Entity 분리, 예외 처리, 의존성 주입, API 설계. Use when Spring Boot 에 새 API 엔드포인트를 추가하거나 계층·트랜잭션 경계를 정할 때."
---

# Spring Boot Core Patterns

Spring Boot 프로젝트에서 반복되는 설계 결정 가이드. "이 상황에서는 이렇게 한다".

## Quick Reference — 계층 구조 결정

```
어디에 로직을 넣을까?
    │
    ├─ HTTP 파싱, 입력 검증, 응답 변환 ──> Controller
    │
    ├─ 비즈니스 로직, 트랜잭션, 조율 ────> Service
    │
    ├─ DB 접근, 쿼리 ─────────────────> Repository
    │
    └─ 순수 도메인 로직 (상태 변경, 규칙) ──> Domain Entity

Controller가 Service를 건너뛰고 Repository 호출? → 금지
Service가 HttpServletRequest 참조? → 금지 (Controller 책임)
Entity에 비즈니스 로직? → 상태 변경/규칙 검증만 허용
```

---

## CRITICAL: @Transactional 규칙

### 핵심 원칙

| 규칙 | 이유 |
|------|------|
| Service 레이어에만 선언 | Controller/Repository에 선언 시 계층 침범 |
| 클래스: `@Transactional(readOnly=true)` | 기본 읽기 전용으로 안전하게 시작 |
| 쓰기 메서드: `@Transactional` 오버라이드 | 명시적으로 쓰기 트랜잭션 열기 |
| private 메서드에 절대 금지 | AOP 프록시가 private 호출을 가로채지 못함 |
| 같은 클래스 내 호출 금지 | self-invocation은 프록시를 우회 |
| `readOnly=true` 효과 | DB 레플리카 라우팅 + Hibernate dirty checking 비활성화 |

### Bad: 흔한 실수

```java
@Service
public class OrderService {
    // BAD: private 메서드에 @Transactional — 작동 안 함
    @Transactional
    private void updateStock(Long productId, int qty) {
        // 프록시가 가로채지 못해 트랜잭션 무시됨
    }

    // BAD: 같은 클래스 내 호출 — self-invocation
    public void processOrder(Order order) {
        saveOrder(order);  // 프록시 우회 → 트랜잭션 미적용
    }

    @Transactional
    public void saveOrder(Order order) {
        orderRepository.save(order);
    }
}
```

### Good: 올바른 패턴

```java
@Service
@Transactional(readOnly = true)  // 클래스 기본: 읽기 전용
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final StockService stockService;  // self-invocation 방지: 별도 서비스

    public Order findById(Long id) {
        return orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    @Transactional  // 쓰기: readOnly 오버라이드
    public Order createOrder(CreateOrderCommand cmd) {
        stockService.decreaseStock(cmd.productId(), cmd.quantity());
        return orderRepository.save(Order.create(cmd));
    }
}

@Service
@RequiredArgsConstructor
public class StockService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void decreaseStock(Long productId, int qty) {
        // 독립 트랜잭션: 메인 롤백과 무관하게 커밋
    }
}
```

---

## CRITICAL: DTO vs Entity 분리

### 원칙

- Controller는 Entity 절대 노출 금지
- 흐름: `Request DTO → Service → Response DTO`
- 이유: API 스펙 ≠ DB 스키마, LazyInitializationException 방지, 보안

### Bad: Entity 직접 노출

```java
// BAD: Entity 그대로 반환 — 보안 위험 + API-DB 결합
@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
    return userService.findById(id);  // password 등 민감 정보 노출
}
```

### Good: Record DTO 패턴 (Java 16+)

```java
// Request DTO
public record CreateOrderRequest(
    @NotNull Long productId,
    @Positive int quantity,
    @NotBlank String shippingAddress
) {}

// Response DTO — static factory로 Entity → DTO 변환
public record OrderResponse(
    Long id, String productName, int quantity,
    BigDecimal totalPrice, String status, LocalDateTime createdAt
) {
    public static OrderResponse from(Order order) {
        return new OrderResponse(
            order.getId(), order.getProduct().getName(),
            order.getQuantity(), order.getTotalPrice(),
            order.getStatus().name(), order.getCreatedAt()
        );
    }
}

// Controller
@GetMapping("/orders/{id}")
public ResponseEntity<OrderResponse> getOrder(@PathVariable Long id) {
    Order order = orderService.findById(id);
    return ResponseEntity.ok(OrderResponse.from(order));
}
```

---

## 예외 처리 전략

도메인 예외는 HTTP 를 모른다. `@RestControllerAdvice` 하나가 순서 있는 표로 status·공개 code·내부 reason 을 함께 정하고, RFC 9457 응답(`application/problem+json`) 하나와 실패 로그 한 줄을 만든다. 표 규칙(행 순서, 5xx 일반 code, class)은 `/architecture:error-catalog`, body 멤버는 `/architecture:api-design` 을 따른다. 아래 코드는 Spring Framework 7.0.8 MockMvc 와 embedded Tomcat 11.0.22 로 실행해 확인했다.

### 도메인 예외 — 고정 문구, 값은 필드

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

### 경계 — 순서 있는 표 하나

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
        new ErrorEntry(DataAccessResourceFailureException.class, 503, "service_unavailable", "storage.unavailable"),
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
        Problem body = new Problem(problemType(row), statusTitle(row.status()), row.status(), row.code(), requestId);
        return ResponseEntity.status(row.status()).headers(headers).contentType(MediaType.APPLICATION_PROBLEM_JSON).body(body);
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

- 이름만으로 package 가 드러나지 않는 import: `org.springframework.web.ErrorResponse`(Spring MVC 예외가 status·header 를 담는 interface), `org.springframework.web.context.request.async.AsyncRequestNotUsableException`(응답을 쓰려는데 클라이언트가 떠났다), `org.springframework.dao.DataAccessResourceFailureException`(DB 연결 실패), `org.springframework.web.method.annotation` 의 `HandlerMethodValidationException`·`MethodArgumentTypeMismatchException`, Spring Security 의 `org.springframework.security.access.AccessDeniedException`·`org.springframework.security.core.AuthenticationException`, `static java.util.Map.entry`.
- `CATALOG` 행은 원인 사슬 전체에서 찾고 행 순서가 이긴다. DB 연결 실패를 원인으로 가진 `OrderNotFoundException` 은 503 이다(실측).
- `FRAMEWORK` 행은 바깥 예외만 본다. 의존 서비스가 깨진 JSON 을 주면 `RestClient` 는 원인에 `HttpMessageNotReadableException` 을 담은 예외를 던지는데, 원인까지 찾으면 클라이언트 400 이 된다(실측: 바깥만 보면 500 `unclassified`).
- `ErrorResponse` 가 아닌 Spring MVC 의 클라이언트 오류(`HttpMessageNotReadableException`·`MethodArgumentTypeMismatchException`)는 행이 있어야 한다. 없으면 500 `unclassified` 다. 넓은 `TypeMismatchException` 으로 잡으면 변환기가 없는 서버 버그(`ConversionNotSupportedException`)도 400 이 된다(실측). 없는 경로·405·415 는 `ErrorResponse` 라 마지막 프레임워크 행으로 온다. status 가 400–599 밖(303·304 를 담은 `ResponseStatusException`)이면 unclassified 다. 304 는 content 를 가질 수 없다(RFC 9110 §15.4.5).
- 인자에 `@Min` 같은 제약을 두면 Spring 이 `HandlerMethodValidationException` 을 던지고, 같은 method 의 `@Valid @RequestBody` 검증 실패도 이 예외로 바뀐다(실측). 그래서 `MethodArgumentNotValidException` 과 같은 code 로 보낸다. 반환값 검증 실패는 status 500 이라 행과 맞지 않아 프레임워크 행(500)으로 간다.
- 일반 code·문구는 `/architecture:error-catalog` 의 표를 리터럴로 둔다. `HttpStatus` 문구로 만들면 406 이 `not_acceptable` 이 되어 다른 언어 판의 `client_error` 와 갈린다.
- Spring Security 를 쓰면 `@PreAuthorize`·소유자 검사가 던진 `AccessDeniedException` 을 이 advice 가 먼저 잡아 403 이 500 이 된다(실측). 다시 던지면 `ExceptionTranslationFilter` 가 403, 익명이면 인증 진입점(401)으로 보낸다. 이 응답과 filter 단계의 401·403 은 advice 를 거치지 않는다. 같은 body·실패 로그가 필요하면 `AccessDeniedHandler`·`AuthenticationEntryPoint` 에서 같은 표와 로그 함수를 부른다.
- `@Order` 가 없으면 먼저 등록된 다른 advice 가 이긴다. `ResponseEntityExceptionHandler` 를 상속한 advice 는 Spring MVC 예외를 가져가 `"detail":"Method 'DELETE' is not supported."` 같은 body 를 쓴다(실측). Spring Boot 의 `spring.mvc.problemdetails.enabled` 가 등록하는 handler 는 `@Order(0)` 이다.
- body 는 `Problem` record 의 다섯 멤버다. `ProblemDetail` 을 쓰면 Spring 이 비어 있는 `instance` 를 요청 경로로 채워 멤버가 하나 늘고, 7.0 은 `type` 을 두지 않으면 멤버를 뺀다(실측). Content-Type 을 정해 두므로 `Accept: application/xml` 요청의 406 도 problem JSON 이다(실측).
- handler 가 다른 body 를 위해 둔 `Content-Length` 는 지운다. 남기면 Tomcat 이 그 길이에서 body 를 자르거나 클라이언트가 나머지를 기다린다(Tomcat 11.0.22 실측). Servlet 6.1 `setHeader` 는 값이 null 이면 그 header 를 지운다. MockMvc 의 응답 객체는 이 호출로 지우지 않으므로 실제 container 로 확인한다.
- 떠난 클라이언트에는 body 를 쓰지 않고 status 만 499 로 둔다. access log·metric 이 200 으로 세지 않게 한다.
- request_id 는 filter 가 요청마다 만들어 `X-Request-ID` header 와 MDC `request_id` 에 둔다. tracing 을 쓰면 trace ID 를 쓴다. 실패 로그는 `/observability:logging-application-convention` 의 이벤트 함수다. `exception_type` 은 원인 사슬의 타입 이름을 쉼표로 잇는다:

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
```

- 핸들러가 없는 404 는 DispatcherServlet 이 `org.springframework.web.servlet.PageNotFound` logger 에 WARN 을 한 줄 더 남긴다(실측). filter 처럼 DispatcherServlet 밖에서 난 예외는 이 advice 를 거치지 않는다.
- 테스트: MockMvc `standaloneSetup(controller).setControllerAdvice(new ProblemAdvice())` 로 행마다 status·body 다섯 멤버·header(405 `Allow`, 415 `Accept`, `nosniff`)·로그 한 줄(Logback `ListAppender` 의 key-value)을 확인하고, 원인 문장이 body·로그에 없는지 본다. 의존 서비스 오류(stub 서버가 깨진 JSON), 변환기 없는 인자, 인자·반환값 제약, 3xx·406·507 `ResponseStatusException`, `ExceptionTranslationFilter` 를 붙인 Security 거부(403·401)도 요청으로 본다. `Content-Length` 는 embedded Tomcat 에 raw socket 으로 요청해 확인한다. 표 규칙(이탈 행이 맨 위, 5xx 행이 4xx 행 위, 5xx 는 일반 code, code·reason 형식과 중복, 같은 code 는 같은 status)도 검사한다. 고의 위반 27종(`@Order` 삭제, 원인 사슬 안 보기, 사슬 순서 우선, 프레임워크 행이 사슬을 봄, Security 예외를 다시 던지지 않음, header 복사 삭제, committed 검사 삭제, 넓은 `TypeMismatchException` 행, status 문구로 code 만들기, `Content-Length` 남김(Tomcat 에서만 드러남), 로그에 예외 문장 등)이 모두 실패했다.

**IMPORTANT**: Controller에서 try-catch 금지. 모든 예외는 글로벌 핸들러가 처리.

---

## 의존성 주입 규칙

### 생성자 주입만 사용

```java
// GOOD: 생성자 주입 (Lombok)
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;  // 불변, 컴파일 타임 검증
    private final PaymentService paymentService;
    private final EventPublisher eventPublisher;
}

// BAD: 필드 주입 — 테스트 어렵고, 불변성 미보장
@Service
public class OrderService {
    @Autowired private OrderRepository orderRepository;  // 금지
}
```

### 순환 참조 해결

```
순환 참조 발생 시
    │
    ├─ ServiceA ↔ ServiceB 직접 참조
    │   └─ 해결: 이벤트 기반 분리 (ApplicationEventPublisher)
    │
    ├─ 공통 로직 존재
    │   └─ 해결: 공통 서비스 추출
    │
    └─ 인터페이스로 의존성 역전 (DIP)
        └─ ServiceA → InterfaceB ← ServiceB
```

**IMPORTANT**: `@Lazy`로 순환 참조 해결은 근본 원인 회피. 설계를 고쳐야 함.

---

## API 설계 패턴

### RESTful 규칙

| HTTP 메서드 | URI 패턴 | 용도 |
|-------------|----------|------|
| POST | `/api/v1/orders` | 주문 생성 |
| GET | `/api/v1/orders/{id}` | 주문 단건 조회 |
| GET | `/api/v1/orders` | 주문 목록 (+ 페이징) |
| PUT | `/api/v1/orders/{id}` | 전체 수정 |
| PATCH | `/api/v1/orders/{id}` | 부분 수정 |
| DELETE | `/api/v1/orders/{id}` | 삭제 |

### 페이징 + 검증 예시

```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
public class OrderController {
    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request) {
        Order order = orderService.createOrder(request);
        return ResponseEntity
            .created(URI.create("/api/v1/orders/" + order.getId()))
            .body(OrderResponse.from(order));
    }

    @GetMapping
    public ResponseEntity<PageResponse<OrderResponse>> list(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        Pageable pageable = PageRequest.of(page, size, Sort.by("createdAt").descending());
        Page<OrderResponse> result = orderService.findAll(pageable).map(OrderResponse::from);
        return ResponseEntity.ok(PageResponse.from(result));
    }
}
```

### 버전 관리

| 전략 | 예시 | 적합성 |
|------|------|--------|
| URI 방식 | `/api/v1/orders` | 단순 명확, 대부분 추천 |
| Header 방식 | `Accept: application/vnd.myapp.v1+json` | 깔끔하지만 테스트 불편 |
| Query 방식 | `/api/orders?version=1` | 비추천 (캐싱 문제) |

---

## 설정 관리

### @ConfigurationProperties (추천)

```java
// @Value 대신 타입 세이프한 설정 바인딩
@ConfigurationProperties(prefix = "app.payment")
public record PaymentProperties(
    @NotBlank String apiKey,
    @NotNull Duration timeout,
    @Positive int maxRetries,
    String callbackUrl
) {}

@SpringBootApplication
@ConfigurationPropertiesScan  // Record 기반 설정 활성화
public class Application { }
```

```yaml
# application.yml — 공통
app:
  payment:
    timeout: 5s
    max-retries: 3

# application-prod.yml — 프로덕션
app:
  payment:
    api-key: ${PAYMENT_API_KEY}  # 시크릿은 환경변수
    callback-url: https://api.prod.example.com/callback
```

### 환경별 프로필

| 프로필 | 용도 | 데이터소스 |
|--------|------|-----------|
| `local` | 로컬 개발 | H2 / Docker Compose |
| `dev` | 개발 서버 | 개발 DB |
| `staging` | 스테이징 | 프로덕션 유사 |
| `prod` | 프로덕션 | RDS / CloudSQL |

**IMPORTANT**: 시크릿(API 키, DB 비밀번호)은 yml에 평문 금지. 환경변수 또는 Vault 사용.

---

## 테스트 패턴

### 테스트 종류 선택

```
무엇을 테스트할까?
    │
    ├─ Controller (HTTP) ──────> @WebMvcTest + MockMvc + @MockBean
    │
    ├─ Service (비즈니스) ─────> 순수 단위 테스트 (Mockito)
    │
    ├─ Repository (쿼리) ──────> @DataJpaTest + TestEntityManager
    │
    └─ 전체 통합 (E2E) ────────> @SpringBootTest + TestRestTemplate
```

### 슬라이스 테스트 예시

```java
// Controller 슬라이스
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean OrderService orderService;

    @Test
    void 주문_생성_성공() throws Exception {
        given(orderService.createOrder(any())).willReturn(testOrder());

        mockMvc.perform(post("/api/v1/orders")
                .contentType(APPLICATION_JSON)
                .content("""
                    {"productId": 1, "quantity": 2, "shippingAddress": "서울시"}
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").value(1L));
    }
}

// Repository 슬라이스
@DataJpaTest
class OrderRepositoryTest {
    @Autowired OrderRepository orderRepository;
    @Autowired TestEntityManager em;

    @Test
    void 사용자별_주문_조회() {
        em.persist(testOrder());
        em.flush(); em.clear();
        assertThat(orderRepository.findByUserId(1L)).hasSize(1);
    }
}
```

### @MockBean vs @SpyBean

| 어노테이션 | 용도 | 동작 |
|-----------|------|------|
| `@MockBean` | 완전 대체 | 모든 메서드 stub 필요, 기본 null/0 반환 |
| `@SpyBean` | 부분 대체 | 실제 동작 유지 + 특정 메서드만 오버라이드 |

```java
@SpyBean PaymentService paymentService;

@Test
void 결제_실패_시_롤백() {
    doThrow(new PaymentException("timeout")).when(paymentService).process(any());
    // 나머지 메서드는 실제 동작 유지
}
```

---

## Anti-Patterns 표

| 실수 | 문제 | 해결 |
|------|------|------|
| Entity 직접 반환 | API-DB 결합, 보안 위험 | DTO 분리 + `from()` factory |
| @Transactional on private | 프록시 미작동 | public 메서드로 변경 |
| 필드 @Autowired | 테스트 어려움, 불변성 없음 | 생성자 주입 + final |
| Controller에서 try-catch | 예외 처리 분산 | @RestControllerAdvice |
| @Value 남용 | 타입 안전하지 않음 | @ConfigurationProperties |
| God Service (500줄+) | 단일 책임 위반 | 도메인별 서비스 분리 |
| 비즈니스 로직 in Controller | 계층 혼재 | Service로 이동 |
| yml에 시크릿 평문 | 보안 위험 | 환경변수 / Vault |
| @SpringBootTest 남용 | 느린 테스트 | 슬라이스 테스트 활용 |
| 순환 참조 @Lazy 해결 | 근본 원인 미해결 | 이벤트/인터페이스 분리 |
| Repository에서 비즈니스 로직 | 계층 침범 | Service로 이동 |
| N+1 무시 | 성능 저하 | @EntityGraph / Fetch Join |

---

## Checklist: 새 API 엔드포인트 추가 시

```
□ Request/Response DTO 생성 (Record)
□ Bean Validation 어노테이션 (@NotNull, @Valid)
□ Service에 @Transactional 적절히 설정
□ 도메인 예외(HTTP 없음, 고정 문구) + ProblemAdvice 표에 행 추가
□ Controller → Service → Repository 계층 준수
□ 단위 테스트 + @WebMvcTest 작성
□ API 버전 경로 확인 (/api/v1/...)
```

---

## 관련 스킬

| 스킬 | 용도 |
|------|------|
| `/java:spring-data` | JPA + QueryDSL 데이터 액세스 패턴 |
| `/java:spring-security` | 인증/인가, JWT, OAuth2 |
| `/java:spring-testing` | 테스트 전략 심화 (Testcontainers 등) |
| `/java:spring-cache` | Redis 캐싱 패턴 |
| `/java:spring-jooq` | jOOQ SQL 중심 개발 |
| `/java:effective-java` | Java 코드 품질 패턴 |
| `/java:refactoring-spring` | Spring 리팩토링 패턴 |
| `/architecture:error-catalog` | 오류 code 체계, `@RestControllerAdvice` 를 순서 있는 분류 표 하나로 |
| `/observability:logging-application-convention` | SLF4J fluent API 로그 이벤트 카탈로그 |
