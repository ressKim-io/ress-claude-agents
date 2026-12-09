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

도메인 예외는 HTTP 를 모른다. `@RestControllerAdvice` 하나가 순서 있는 표로 status·공개 code·내부 reason 을 함께 정하고, RFC 9457 `ProblemDetail` 응답 하나와 실패 로그 한 줄을 만든다. 표 규칙(행 순서, 5xx 일반 code, class)은 `/architecture:error-catalog`, body 멤버는 `/architecture:api-design` 을 따른다. 아래 코드는 Spring Framework 7.0.8 MockMvc 로 실행해 확인했다.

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
        new ErrorEntry(OrderAlreadyPaidException.class, 409, "order_already_paid", "order.already_paid"),
        new ErrorEntry(MethodArgumentNotValidException.class, 400, "invalid_input", "http.invalid_body"),
        new ErrorEntry(HttpMessageNotReadableException.class, 400, "invalid_input", "http.unreadable_body"),
        new ErrorEntry(TypeMismatchException.class, 400, "invalid_input", "http.invalid_parameter"));

    static final ErrorEntry UNCLASSIFIED = new ErrorEntry(Throwable.class, 500, "internal_server_error", "unclassified");

    @ExceptionHandler(Exception.class)
    ResponseEntity<ProblemDetail> handle(Exception ex, HttpServletRequest request, HttpServletResponse response) {
        ErrorEntry row = classify(ex);
        String requestId = MDC.get("request_id");
        boolean sent = response.isCommitted();
        LogEvents.requestFailed(requestId, route(request), sent ? response.getStatus() : row.status(),
            row.reason(), errorClass(row.status()), ex);
        if (sent || row.status() == CLIENT_CLOSED_REQUEST) {
            return null; // 응답이 이미 나갔거나 받을 클라이언트가 없다
        }
        ProblemDetail body = ProblemDetail.forStatus(row.status()); // title 은 status 문구, instance 는 Spring 이 채운다
        // type 과 code 는 1:1, 일반 code 는 about:blank. Spring 7 은 type 을 두지 않으면 멤버를 뺀다
        body.setType(URI.create(row.code().equals(genericCode(row.status())) ? "about:blank" : TYPE_BASE + row.code()));
        body.setProperty("code", row.code());
        body.setProperty("request_id", requestId);
        HttpHeaders headers = new HttpHeaders();
        if (ex instanceof ErrorResponse framework) {
            headers.addAll(framework.getHeaders()); // 405 의 Allow, 415 의 Accept
        }
        return ResponseEntity.status(row.status()).headers(headers).body(body);
    }

    // 행마다 원인 사슬을 따라가며 본다. 사슬 순서가 아니라 행 순서가 이긴다.
    static ErrorEntry classify(Throwable ex) {
        for (ErrorEntry row : CATALOG) {
            Throwable t = ex;
            for (int depth = 0; t != null && depth < 16; depth++, t = t.getCause()) { // 순환하는 사슬을 끊는다
                if (row.type().isInstance(t)) {
                    return row;
                }
            }
        }
        // Spring MVC 예외(404·405·415 등)는 status 를 가진 채 바로 던져진다. 바깥 예외만 본다.
        if (ex instanceof ErrorResponse framework) {
            int status = framework.getStatusCode().value();
            return new ErrorEntry(ex.getClass(), status, genericCode(status), "http.framework_error");
        }
        return UNCLASSIFIED;
    }

    // 일반 code 는 status 문구에서 만든다. Spring 7 의 문구는 RFC 9110 과 같다("Content Too Large").
    static String genericCode(int status) {
        HttpStatus known = HttpStatus.resolve(status);
        if (known == null) {
            return status < 500 ? "client_error" : "server_error";
        }
        return known.getReasonPhrase().toLowerCase(Locale.ROOT).replaceAll("[^a-z0-9]+", "_");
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

    private static String route(HttpServletRequest request) {
        Object pattern = request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE);
        return pattern == null ? "" : pattern.toString(); // 맞는 라우트가 없으면 빈 값
    }
}
```

- import 할 Spring 타입: `org.springframework.web.ErrorResponse`(Spring MVC 예외가 status·header 를 담는 interface), `org.springframework.beans.TypeMismatchException`, `org.springframework.web.context.request.async.AsyncRequestNotUsableException`(응답을 쓰려는데 클라이언트가 떠났다), `org.springframework.dao.DataAccessResourceFailureException`(DB 연결 실패).
- 행은 원인 사슬 전체에서 찾고 행 순서가 이긴다. DB 연결 실패를 원인으로 가진 `OrderNotFoundException` 은 503 이다(실측).
- `ErrorResponse` 를 구현하지 않는 Spring MVC 의 클라이언트 오류(`HttpMessageNotReadableException`·`TypeMismatchException`)는 행이 있어야 한다. 없으면 500 `unclassified` 다(실측). 없는 경로(`NoHandlerFoundException`·`NoResourceFoundException`)·405·415 는 `ErrorResponse` 라 프레임워크 행으로 온다.
- `@Order` 가 없으면 `ResponseEntityExceptionHandler` 를 상속한 다른 advice(Spring Boot 의 `spring.mvc.problemdetails.enabled` 가 등록하는 것 등)가 먼저 등록됐을 때 Spring MVC 예외를 가져가 `"detail":"Method 'DELETE' is not supported."` 같은 body 를 쓴다(실측).
- Spring 7 의 `ProblemDetail` 은 `type` 기본값이 null 이라 두지 않으면 멤버가 빠진다. `instance` 는 Spring 이 요청 경로로 채운다. 응답 body 는 `type`·`title`·`status`·`instance`·`code`·`request_id` 다(실측).
- request_id 는 filter 가 요청마다 만들어 `X-Request-ID` header 와 MDC `request_id` 에 둔다. tracing 을 쓰면 trace ID 를 쓴다. 실패 로그는 `/observability:logging-application-convention` 의 이벤트 함수다:

```java
// 실패 하나에 한 줄. 예외는 타입 이름만 남긴다. 문구에는 SQL·요청 값이 섞일 수 있다.
public static void requestFailed(String requestId, String route, int status, String reason, String errorClass, Throwable cause) {
    LOG.atWarn()
        .setMessage("request failed")
        .addKeyValue("event", "http.request.failed")
        .addKeyValue("request_id", requestId)
        .addKeyValue("route", route)
        .addKeyValue("status", status)
        .addKeyValue("error_reason", reason)
        .addKeyValue("error_class", errorClass)
        .addKeyValue("exception_type", cause.getClass().getName())
        .log();
}
```

- 핸들러가 없는 404 는 DispatcherServlet 이 `org.springframework.web.servlet.PageNotFound` logger 에 WARN 을 한 줄 더 남긴다(실측). filter 처럼 DispatcherServlet 밖에서 난 예외는 이 advice 를 거치지 않는다.
- 테스트: MockMvc `standaloneSetup(controller).setControllerAdvice(new ProblemAdvice())` 로 행마다 status·body·header(405 `Allow`, 415 `Accept`)·로그 한 줄(Logback `ListAppender` 의 key-value)을 확인하고, 원인 문장이 body·로그에 없는지 본다. 표 규칙(이탈 행이 맨 위, 5xx 행이 4xx 행 위, 5xx 는 일반 code, code·reason 형식, 같은 code 는 같은 status)도 검사한다. 고의 위반 14종(`@Order` 삭제, 원인 사슬 안 보기, header 복사 삭제, committed 검사 삭제, `TypeMismatchException` 행 삭제, 로그에 예외 문장, `detail` 에 메시지 등)이 모두 실패했다.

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
