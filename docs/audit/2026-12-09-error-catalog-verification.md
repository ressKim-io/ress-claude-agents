# 오류 카탈로그·로그 이벤트 자산 사실 검증 기록 (2026-12-09)

오류 정의·분류·응답·실패 로그를 다루는 자산이 기대는 외부 사실을 1차 출처와 로컬 실행으로 확인한 기록이다. 대상은 새 skill `architecture/error-catalog`·`go/go-error-handling`, 다시 쓴 `observability/logging-application-convention`, `architecture/api-design` 의 에러 응답 절, 그리고 Go·Java·Rust skill 과 Go review command 에 더한 참조 줄이다. 자산은 이 기록 다음 PR 들에서 차례로 추가되므로, 여기서는 자산을 일반 텍스트 이름으로만 적는다. 판단을 좌우하는 사실만 남겼다.

| 항목 | 값 |
|---|---|
| 검증일 | 2026-12-09 |
| 검증 방법 | web-fetch subagent 가 원문 문장을 그대로 인용(요약 금지, 없으면 "not found") → 자산 작성 중 로컬 실행(Go scratch module, Echo·Gin adapter, javac·java, Python venv) → 독립 리뷰(사실·출처 / Go 정확성·레포 규격)의 지적을 코드로 재현한 뒤 고침 |
| toolchain | go1.27.4 (최신 stable 은 1.27.5), OpenJDK 25.0.5.1, Python 3.15 venv |
| 라이브러리 | Echo v5.4.7·Gin v1.12.0 (둘 다 2026-12-09 기준 최신), pgx v5.13.0 소스, slf4j-api 2.0.18, Spring Framework 7.0.8 (문서는 7.1.0), ArchUnit 1.4.1 (문서는 1.5.1), structlog 26.1.0, import-linter 2.17. §7 은 Spring Security 7.1.0·embedded Tomcat 11.0.22 를 더했다 |
| 검증자 | subagent·Claude. 표의 검증자 칸: `verify`(원문 인용), `writer`(자산 작성 중 로컬 실측) |
| 환경 제약 | 로컬 PostgreSQL·Loki·OTel Collector 가 없다. 저장 코드·LogQL·span export 는 실행하지 않았다 (§6) |
| 인용 규칙 | 따옴표 안은 원문 문자열이다. 긴 문장은 125자 이하 조각으로 나눠 인용했다 |
| 다음 재검증 | 2027-03. Go 1.28 출시, OTel HTTP span Status 절·Events(Development) 안정화, Echo·Gin 의 major 변경 때는 그 전에 |

상태 표기: ✅ verified (원문 대조) / ✅ 로컬 실측 / ⚠️ unverified (사유 1줄) / house rule (외부 사실이 아니라 이 레포의 선택).

---

## 0. 설계 판단

오류 처리 설계 세 가지를 비교했다. A·B 는 흔히 쓰이는 방식이고, 자산은 C 를 따른다.

| 방식 | 정의 위치 | 응답 | 로그 | 한계 |
|---|---|---|---|---|
| A. 전역 enum | 공통 모듈의 enum 하나에 status·code·사용자 문구 | enum 의 code·문구 | 자유 형식 문구 + 동작 접두어 | 도메인이 HTTP status 를 import 한다. 5xx 도 고유 code 를 가진다. 문구 하나만 바꿔도 모든 서비스가 바뀐다 |
| B. 서비스별 enum | 서비스마다 enum 에 code·고정 문구·HTTP status·gRPC status | RFC 9457 + code | 이벤트 enum 이 필수 속성을 선언 | 선언한 필수 속성을 아무것도 강제하지 않는다. enum 이 여전히 전송 계층 status 를 가진다 |
| C. 기능별 정의 + 경계 표 | 기능 모듈은 오류 값만 | 경계의 순서 있는 표가 status·code·reason | 이벤트별 함수, 필수 필드는 인자 | 표와 완전성 테스트를 유지해야 한다 |

| 결정 | 버린 대안 | 이유 | 상태 |
|---|---|---|---|
| 정의는 기능 쪽, status·code 는 경계 표 | A·B 처럼 enum 에 status | 기능이 전송 계층을 모르고, 경계(HTTP·gRPC·worker)마다 다른 표를 둘 수 있다 | house rule |
| 공개 code 와 내부 reason 을 나눈다 | code 하나 | 숨기는 구별(남의 리소스 → 404)과 운영 구별을 함께 하려면 이름이 둘 필요하다. AIP-193 의 `(reason, domain)` 처럼 기계용 식별자를 따로 둔다 | house rule |
| 표는 순서가 있고 처음 맞는 행이 이긴다. 이탈·deadline → 5xx(fault → unavailable) → 4xx → 프레임워크 | 오류 트리 순서, 행마다 우선순위 숫자 | 원인 여럿을 묶은 오류도 결과가 하나로 정해지고, 서버 쪽 실패가 4xx 로 가려지지 않는다. 트리 순서 구현은 테스트가 잡는다 (§4) | house rule |
| 5xx 는 status 의 일반 code | 5xx 고유 code | 클라이언트는 재시도·포기만 한다. 고유 code 는 내부 구조를 드러낸다 (§1 OWASP) | house rule |
| code 는 소문자 snake_case 63자, 추가만 | AIP-193 의 UPPER_SNAKE | 모양·길이는 AIP-193 과 같게 두고 JSON API 에서 흔한 소문자를 택했다 | house rule |
| 응답 body 는 RFC 9457 하나, type 과 code 는 1:1 (일반 code 는 `about:blank`) | 자체 `{code, message}` body, 모든 type 을 `about:blank` 로 | RFC 9457 클라이언트는 type 을 유형의 주 식별자로 쓴다 (§1 §3.1.1). code 는 type 의 짧은 이름이 된다 | house rule (근거 ✅ verified) |
| 클라이언트 이탈은 요청 context 로 판단해 499, body 없음 | 오류 안의 `context.Canceled` → 499, 408 | errgroup 같은 내부 취소도 같은 오류를 내 실제 실패가 가려진다 (§4). 408 은 서버가 요청을 다 받지 못한 경우다 (§1) | house rule |
| 서버 자신의 deadline 은 504 | 503 | 504 는 RFC 9110 에서 gateway·proxy 용이므로 프로젝트 정책으로 둔다 (§1). Echo 의 timeout middleware 는 503 이다 (§3) | house rule |
| 프레임워크 행은 바깥 오류만 본다 | 오류 트리 전체에서 `StatusCode()` 를 찾는다 | 의존 서비스 client 오류의 status 가 클라이언트에 새고 변환 누락이 가려진다 (§4) | house rule |
| 저장소 오류는 연결 실패만 503 sentinel, 나머지는 감싸기만 | 모든 driver 오류를 503 | SQL·권한·scan 버그가 재시도할 수 있는 장애로 보인다. `net.Error` 로 물으면 `syscall.Errno` 파일 오류도 잡힌다 (§3) | house rule + ✅ 로컬 실측 |
| class 는 status 에서 계산 | 행마다 class | 같은 정보를 두 번 적지 않는다 | house rule |
| 원인 문장은 기본으로 로그에서 뺀다 | 마스킹 후 전부 기록 | 마스킹 누락이 곧 유출이다. fault 만 마스킹해 남기는 정책은 프로젝트 선택으로 남겼다 | house rule |
| `exception_type` 은 fmt·errors wrapper 를 벗긴 타입 이름, 여럿이면 쉼표 | 바깥 `%T`, 원인 트리 끝 타입 | 바깥 `%T` 는 거의 `*fmt.wrapError` 이고, 트리 끝까지 가면 타입 오류가 감싼 sentinel 의 `*errors.errorString` 만 남는다. OTel 도 wrapper 를 벗겨도 된다고 한다 (§2) | ✅ 로컬 실측 |
| 로그 필드 이름은 `exception_type` | `error_type` | Loki 는 OTLP 속성 이름의 점을 `_` 로 바꾼다 (§2). reason 을 담는 OTel `error.type` 과 타입 이름이 같은 `error_type` 이 된다 | house rule (근거 ✅ verified) |
| 이벤트마다 함수, 필수 필드는 인자 | 이벤트 정의에 필수 속성 목록을 두고 실행 중 검사 | 빠진 필드를 컴파일 시점에 잡는다 | house rule |
| Go 의 직접 로그 검사는 import + `.Logger` selector | 메서드 이름으로 호출 검사 | import 는 정확하게 판정된다. 프레임워크가 주는 logger(`c.Logger()`, `Echo.Logger`)는 selector 로 막는다 | house rule (빈틈은 §4) |
| Java 의 직접 로그 검사는 `Logger`·`LoggerFactory` 만 | `org.slf4j..` 전체 | request_id 를 넣고 읽는 `MDC` 까지 위반이 된다 (§5) | ✅ 로컬 실측 |
| level 은 이벤트마다 고정, 알림은 class·reason 건수 | class 별 level | 이벤트 정의가 단순해지고 알림 기준이 하나가 된다 | house rule |

## 1. 응답·code — error-catalog, api-design

| 사실 | URL | 검증일 | 검증자 | 상태 |
|---|---|---|---|---|
| RFC 9457 §3.1.1: "Consumers MUST use the "type" URI (after resolution, if necessary) as the problem type's primary identifier." type URI 를 열면 "SHOULD provide human-readable documentation", 소비자는 "SHOULD NOT automatically dereference the type URI", "The type URI is allowed to be a non-resolvable URI." | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) | 2026-12-09 | verify | ✅ verified |
| §3.1.3: title 은 "SHOULD NOT change from occurrence to occurrence of the problem, except for localization" | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| §3.1.4: detail 은 "a human-readable explanation specific to this occurrence of the problem", "ought to focus on helping the client correct the problem," "rather than giving debugging information.", "Consumers SHOULD NOT parse the "detail" member for information;" | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| §3.2: "Problem type definitions MAY extend the problem details object with additional members", "Clients consuming problem details MUST ignore any such extensions that they don't recognize;" | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| §4: "Problem details are not a debugging tool for the underlying implementation". §5 는 권고다: "Generators providing links to occurrence information are encouraged to avoid" / "making implementation details such as a stack dump available through the HTTP interface". "stack trace" 라는 낱말은 없다 | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| §3: JSON 형식은 "application/problem+json". out-of-credit 예시의 `balance` 는 확장 멤버다 | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| §4.2.1: `about:blank` 는 "no additional semantics beyond that of the HTTP status code", "When "about:blank" is used, the title SHOULD be the same as the recommended HTTP status phrase for that code" | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| RFC 9110 §15.5.4: 존재를 "hide" 하려는 서버는 "MAY instead respond with a status code of 404 (Not Found)" | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) | 2026-12-09 | verify | ✅ verified |
| RFC 9110 이름: 408 Request Timeout(§15.5.9), 413 Content Too Large(§15.5.14), 415 Unsupported Media Type(§15.5.16), 422 Unprocessable Content(§15.5.21), 500(§15.6.1)·502(§15.6.3)·503(§15.6.4)·504(§15.6.5). 429 는 §15 에 없다 | 같은 곳 | 2026-12-09 | verify | ✅ verified (§15 대조, 다른 절 일부는 길이 한도로 미대조) |
| §15.5.9: "The 408 (Request Timeout) status code indicates that the server did not receive a complete request message" / "within the time that it was prepared to wait." §15.6.5: 504 는 서버가 "while acting as a gateway or proxy, did not receive a timely response from an upstream server" | 같은 곳 | 2026-12-09 | verify | ✅ verified |
| RFC 6585 §4: "429 Too Many Requests", "The 429 status code indicates that the user has sent too many requests in a given amount of time" | [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html) | 2026-12-09 | verify | ✅ verified |
| Go `http.StatusText`: 413 "Request Entity Too Large", 422 "Unprocessable Entity" (408·415·429 는 RFC 이름과 같다) | 로컬 go1.27.4 | 2026-12-09 | writer | ✅ 로컬 실측 |
| AIP-193: reason 은 "at most 63 characters and match a regular expression of [A-Z][A-Z0-9_]+[A-Z0-9]", "Error reasons are unique within a particular domain", "The reason and domain need to be consistent over time", 동적인 부분은 "must be included as metadata". 설명은 "a short snake_case description" 이라고 한 뒤 "(This is UPPER_SNAKE_CASE, without leading or trailing underscores, and without leading digits.)" 를 덧붙인다. 페이지 날짜는 2019-07-26, changelog 최신은 2024-10-18 개정 | [AIP-193](https://google.aip.dev/193) | 2026-12-09 | verify | ✅ verified |
| gRPC: UNAVAILABLE 은 "most likely a transient condition, which can be corrected by retrying with a backoff", INTERNAL 은 "some invariants expected by the underlying system have been broken", FAILED_PRECONDITION 은 "should not retry until the system state has been explicitly fixed" | [gRPC status codes](https://grpc.io/docs/guides/status-codes/) | 2026-12-09 | verify | ✅ verified |
| OWASP Error Handling: "The outcome being that when an unexpected error occurs then a generic response is returned by the application" / "but the error details are logged server side for investigation, and not returned to the user." stack trace 를 금지하는 문장은 따로 없고 나쁜 예로만 나온다 | [OWASP Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) | 2026-12-09 | verify | ✅ verified |
| nginx `#define NGX_HTTP_CLIENT_CLOSED_REQUEST 499`, 주석: HTTP 에 해당 code 가 없어 "a client has closed the connection before we even try to send the HTTP header" 인 상황을 기록하려고 만들었다 | [ngx_http_request.h](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_request.h) | 2026-12-09 | verify | ✅ verified |
| Spring `ProblemDetail` 은 6.0 부터. `setProperty`: "When Jackson JSON is present on the classpath, any properties set here are rendered as top level key-value pairs". MVC 문서: Jackson codec 은 "application/problem+json" 을 쓴다 | [ProblemDetail](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ProblemDetail.html), [Error Responses](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html) | 2026-12-09 | verify·writer | ✅ verified + 7.0.8 컴파일 |
| Echo v5.4.7 `rfc9457.go`: `ProblemError` 필드는 Type·Title·Status·Detail·Instance 뿐이다. 주석: "For *HTTPError, Detail is set to its Message, further extended with the wrapped error's message when exposeError is true." "For any other error, Detail is only populated (with err.Error()) when exposeError is true." "does not log errors" | 로컬 module cache | 2026-12-09 | writer | ✅ 로컬 실측 |

## 2. 분류·로그 — error-catalog, logging-application-convention

| 사실 | URL | 검증일 | 검증자 | 상태 |
|---|---|---|---|---|
| OTel `error.type`(Stable): "The `error.type` SHOULD be predictable, and SHOULD have low cardinality." `_OTHER` 는 fallback 값. "If the recorded error type is a wrapper that is not meaningful for failure classification," / "instrumentation MAY use the type of the inner error instead." "For example, in Go, errors created with `fmt.Errorf` using `%w` MAY be unwrapped" / "when the wrapper type does not help classify the failure." | [error attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/error/) | 2026-12-09 | verify | ✅ verified |
| OTel `exception.type`(Stable): "The type of the exception (its fully-qualified class name, if applicable)." 같은 각주: "If the recorded exception type is a wrapper that is not meaningful for failure classification," / "instrumentation MAY use the type of the inner exception instead." | [exception attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/exception/) | 2026-12-09 | verify | ✅ verified |
| HTTP span Status 절(Development): 4xx 는 "span status MUST be left unset in case of `SpanKind.SERVER`", 5xx 는 "SHOULD be set to `Error`". "When instrumentation detects such errors it SHOULD set span status to Error and SHOULD set the error.type attribute". 취소는 "the cancellation SHOULD NOT be treated as an error", "error.type SHOULD NOT be set". "Instrumentations that have additional context about a specific request MAY use this context". 각주의 `error.type` 값: "the status code number (represented as a string)," "an exception type (if thrown) or a component-specific error identifier." | [HTTP spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) | 2026-12-09 | verify | ✅ verified |
| OTel Events(Development): "Event names MUST NOT include dynamic values.", 이벤트 이름은 "uniquely identifies the event structure" | [events](https://opentelemetry.io/docs/specs/semconv/general/events/) | 2026-12-09 | verify | ✅ verified |
| OTel logs data model(Stable): top-level `EventName` — "Name that identifies the class / type of the Event." | [logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) | 2026-12-09 | verify | ✅ verified |
| OTel naming(Stable): "Names SHOULD be lowercase.", "Delimit the namespaces using a dot character.", 여러 단어는 "use snake_case". 모두 SHOULD | [naming](https://opentelemetry.io/docs/specs/semconv/general/naming/) | 2026-12-09 | verify | ✅ verified |
| OWASP Logging "Data to exclude": session 식별 값(hash 고려), access token, 민감한 개인정보, 비밀번호, database connection string, 암호화 키, 카드·계좌 정보 등. 따로 다룰 것: 파일 경로, 내부 네트워크 이름·주소, 이름·전화·이메일. "Parameterized logging alone does not prevent CR/LF log injection" | [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | 2026-12-09 | verify | ✅ verified |
| OWASP Logging Vocabulary: 접두어 + 값 형식 `authn_login_fail:joebob1` | [Logging Vocabulary](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) | 2026-12-09 | verify | ✅ verified (앞 39,909자 원문 대조) |
| Uber Go Error Types 표: 분기 불필요·고정 → `errors.New`, 분기 불필요·동적 → `fmt.Errorf`, 분기 필요·고정 → `errors.New` 를 담은 top-level `var`, 분기 필요·동적 → 사용자 error 타입. "failed to" 는 "state the obvious and pile up". "Handle Errors Once" 절이 있다 | [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md) | 2026-12-09 | verify | ✅ verified (61,737자 중 앞 39,938자 원문, 인용은 그 안) |
| PostgreSQL 18: `23505` unique_violation, `23503` foreign_key_violation. "should usually test the error code, rather than looking at the textual error message" | [Appendix A](https://www.postgresql.org/docs/18/errcodes-appendix.html) | 2026-12-09 | verify | ✅ verified |
| Loki label: "ideally limited to tens of values", "Do not extract ephemeral values like a trace ID or an order ID into a label" | [label best practices](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/) | 2026-12-09 | verify | ✅ verified |
| Loki OTLP: 기본 index label 에 `service.name` 등 17개, "`service.name` in OTLP would become `service_name` in Loki", "Dots (.) are converted to underscores (_).", "The unsupported characters are replaced with an `_` while converting Attributes to Index Labels or Structured Metadata.", "By default, Loki stores OpenTelemetry log attributes as structured metadata." | [OTLP 수집](https://grafana.com/docs/loki/latest/send-data/otel/) | 2026-12-09 | verify | ✅ verified |
| structured metadata 는 parser 없이 label filter 로 거른다: `{job="example"} \| pod="myservice-abc1234-56789"` | [structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/) | 2026-12-09 | verify | ✅ verified |
| metric query: `count_over_time({job="mysql"}[5m])`, `sum by (host) (rate({job="mysql"} \|= "error" != "timeout" \| json \| duration > 10s [1m]))` | [metric queries](https://grafana.com/docs/loki/latest/query/metric_queries/) | 2026-12-09 | verify | ✅ verified |
| SLF4J fluent API 는 2.0.0 부터. 예: `logger.atDebug().setMessage("Temperature changed.").addKeyValue("oldT", oldT)…log()`. `setCause(Throwable)` 는 manual 인용에 없어 2.0.18 `javap` 로만 확인했다 | [SLF4J manual](https://www.slf4j.org/manual.html) | 2026-12-09 | verify·writer | ✅ verified + 2.0.18 `javap`·컴파일 |
| Spring Boot structured logging: ECS·GELF·Logstash, `logging.structured.format.console`, "You can also use the SLF4J fluent logging API to add key value pairs to the logged JSON object with the addKeyValue method.", MDC 값도 들어간다. 도입 버전은 문서에 없다 | [Spring Boot logging](https://docs.spring.io/spring-boot/reference/features/logging.html) | 2026-12-09 | verify | ✅ verified |
| structlog: 첫 위치 인자가 `event` key 가 된다. `event=` 를 keyword 로 또 넘기면 `TypeError: … got multiple values for argument 'event'` | 로컬 structlog 26.1.0 | 2026-12-09 | writer | ✅ 로컬 실측 (문서 사이트 HTTP 429) |
| ArchUnit: `noClasses().that().resideInAPackage("..source..").should().dependOnClassesThat().resideInAPackage("..foo..")`, JUnit 5 는 `@AnalyzeClasses`·`@ArchTest`. `resideOutsideOfPackage`·`haveNameMatching` 은 읽은 문서 범위에 없어 1.4.1 컴파일·실행으로 확인했다 (§5) | [ArchUnit user guide](https://www.archunit.org/userguide/html/000_Index.html) | 2026-12-09 | verify·writer | ✅ verified + 로컬 실측 |
| import-linter `forbidden` 계약: `include_external_packages = True` 면 표준 `logging` 도 잡힌다. `allow_indirect_imports` 기본값은 False 라 `orders → events → structlog` 경로도 위반이다 | 로컬 import-linter 2.17 (`contracts/forbidden.py`) | 2026-12-09 | writer | ✅ 로컬 실측 (문서 사이트 HTTP 429) |
| sloglint: `static-msg`, `no-raw-keys`, `key-naming-case` (snake·kebab·camel·pascal) | [sloglint](https://github.com/go-simpler/sloglint) | 2026-12-09 | verify | ✅ verified (실행 안 함) |

## 3. Go — go-error-handling

| 사실 | URL | 검증일 | 검증자 | 상태 |
|---|---|---|---|---|
| Go 1.20: "The new function errors.Join returns an error wrapping a list of errors.", `Errorf` 는 "an error that unwraps to the list of all arguments to `%w`" | [Go 1.20](https://go.dev/doc/go1.20) | 2026-12-09 | verify | ✅ verified |
| Go 1.26: "The new AsType function is a generic version of As. It is type-safe, faster, and, in most cases, easier to use." | [Go 1.26](https://go.dev/doc/go1.26) | 2026-12-09 | verify | ✅ verified |
| 최신 stable go1.27.5, 그다음 go1.26.12 | [go.dev/dl](https://go.dev/dl/?mode=json) | 2026-12-09 | verify | ✅ verified |
| `errors.Is`: 트리는 `Unwrap() error`·`Unwrap() []error` 로 얻고, 여러 오류를 감싸면 "a depth-first traversal of its children" 로 본다. `errors.Unwrap` 은 "does not unwrap errors returned by Join" | `go doc errors` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `go/parser.ParseDir` 는 "Deprecated: ParseDir does not consider build tags" | `go doc go/parser.ParseDir` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `http.Handler`: panic 하면 서버가 recover 해 "logs a stack trace to the server error log" 하고 연결을 닫거나 HTTP/2 RST_STREAM 을 보낸다 | `go doc net/http.Handler` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `ResponseWriter.WriteHeader` 주석: "Any number of 1xx headers may be written, followed by at most one 2xx-5xx header" | `net/http/server.go` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `http.Error` 는 `Content-Length` 를 지우고 `X-Content-Type-Options: nosniff` 를 붙인다 | `net/http/server.go` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `MaxBytesReader` 는 한도를 넘으면 `l.w.(requestTooLarger)` 일 때만 응답 뒤 연결을 닫도록 표시한다. 감싼 writer 를 넘기면 이 표시가 빠진다 | `net/http/request.go` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `ServeMux.Handler`: 맞는 handler 가 없으면 “page not found”·“method not supported” handler 와 빈 pattern. scratch 에서 404 text/plain, 405 + `Allow` 확인 | `go doc`, scratch test | 2026-12-09 | writer | ✅ 로컬 실측 |
| 도입 버전: `crypto/rand.Text` 1.24, `http.Request.Pattern` 1.23 (proposal #66405), `http.MaxBytesError` 1.19, `http.NewResponseController` 1.20, `slog.NewLogLogger` 1.21 | `$GOROOT/api/go1.*.txt` | 2026-12-09 | writer | ✅ 로컬 실측 |
| `syscall.Errno` 는 `Timeout()`·`Temporary()` 를 가져 `net.Error` 를 구현한다. `ENOENT` 도 `errors.AsType[net.Error]` 에 잡힌다 | `syscall/syscall_unix.go`, scratch test | 2026-12-09 | writer | ✅ 로컬 실측 |
| `sql.ErrNoRows` 는 `errors.New("sql: no rows in result set")` | `go doc database/sql.ErrNoRows` | 2026-12-09 | writer | ✅ 로컬 실측 |
| Code Review Comments: "Error strings should not be capitalized (unless beginning with proper nouns or acronyms) or end with punctuation" | [CodeReviewComments](https://go.dev/wiki/CodeReviewComments) | 2026-12-09 | verify | ✅ verified |
| pgx v5.13.0 `PgError.Error()` 는 `Severity + ": " + Message + " (SQLSTATE " + Code + ")"`, `Code` 는 SQLSTATE 문자열 (v5.11.0 도 같다) | [pgconn/errors.go](https://github.com/jackc/pgx/blob/v5.13.0/pgconn/errors.go) | 2026-12-09 | writer | ✅ 로컬 실측 (module cache) |
| Echo v5.4.7: `type HTTPErrorHandler func(c *Context, err error)`, `UnwrapResponse(rw http.ResponseWriter) (*Response, error)`, `Response.Committed`, `func (c *Context) Logger() *slog.Logger`, `Echo.Logger *slog.Logger` 필드. binder 는 `ErrBadRequest.Wrap(err)` 를 돌려준다(`bind.go`). `middleware/context_timeout.go` 는 deadline 을 `echo.ErrServiceUnavailable.Wrap(err)` 로 돌려주고, `ErrRequestTimeout`(408)은 정의만 있다 | module cache 소스 | 2026-12-09 | writer | ✅ 로컬 실측 + 실행 |
| Gin v1.12.0: `c.Error(err)`, `c.Next()`, `c.Errors.Last()`, `c.Writer.Written()`. `AbortWithStatus` 는 `c.Writer.WriteHeaderNow()` 를 부르고, `AbortWithError` 는 `AbortWithStatus` 를 부르며, `MustBindWith` 는 실패하면 `AbortWithError(400 또는 413, err)` 를 부른다. 기본 404 는 text/plain "404 page not found". `NoRoute`·`NoMethod`(+ `HandleMethodNotAllowed = true`)에서 `c.Error` 를 부르면 middleware 를 거치고 `Allow` header 도 붙는다 | module cache 소스 (`context.go`) | 2026-12-09 | writer | ✅ 로컬 실측 + 실행 |

## 4. 로컬 실측 — Go scratch module

module `example.com/shop`(go 1.26 directive): `internal/order`·`internal/storage`·`internal/httpapi`·`internal/logevent`·`cmd/server`. go-error-handling 본문의 Go 코드 블록은 이 파일들에서 잘라 왔다. 블록의 줄마다 원본 파일에 그대로 있는지 스크립트로 대조했다(6개 블록, 없는 줄 0).

- `gofmt -l .` 0건, `go vet ./...` 통과, `go test -count=1 -race ./...` 통과. 최상위 테스트 22개(httpapi 18, logevent 3, storage 1)
- Echo·Gin adapter 는 공개하지 않은 scratch 코드다. 어느 행이 골라지는지와 응답 시작 여부만 보려고 body 를 단순하게 썼다.
  - Echo v5.4.7: handler 오류 404 → 표의 행. 없는 라우트 404·`POST` 405·바인딩 실패 400 → 프레임워크 행. handler 가 감싸서 반환한 프레임워크 오류 → unclassified 500. 응답을 쓴 뒤의 오류 → body 유지
  - Gin v1.12.0: `c.Error` → middleware 가 분류. `NoMethod` 405 + `Allow: GET`. `NoRoute` 에 sentinel → 404 `not_found`. `ShouldBindJSON` 실패 → 400 JSON. `Bind`(`MustBindWith`) 실패 → body 없는 400(상태 줄이 먼저 나간다). 응답을 쓴 뒤의 오류 → body 유지

고의 위반 33종을 module 사본에 하나씩 넣고 테스트를 돌렸다. 모두 실패했다.

| 고의 위반 | 실패한 테스트 |
|---|---|
| order 에 행 없는 sentinel · `fmt.Errorf` 로 만든 sentinel · `ErrorX` 이름의 행 없는 오류 · 문구 접두 없는 sentinel · 같은 문구의 sentinel 둘 · Unwrap 없는 타입 오류 · 목록에 없는 하위 패키지 · 목록에 없는 새 패키지 (8종) | `TestCatalogCoversSentinels` |
| 500·503 행 순서 교체 · 이탈 행을 deadline 아래로 · 4xx 행을 5xx 행 위로 · 프레임워크 행 삭제 (4종) | `TestCatalogMatchesContract`, `TestCatalogOrderRules` |
| 503 행 code 를 `storage_down` 으로 · reason 중복 · 64자 code (3종) | `TestCatalogFormats`, `TestCatalogMatchesContract` |
| 일반 code 를 다른 status 에 · 같은 code 를 두 status 에 (2종) | `TestCatalogFormats`, `TestCatalogMatchesContract`, `TestCreateOrderErrors` |
| 행 순서 대신 오류 트리 순서로 분류 | `TestCatalogPrecedence` |
| 프레임워크 행을 트리 전체에서 찾기 | `TestClassifyEachRow`, `TestClassifyUnknown` |
| `errorKind` 를 `net.Error` 로 | `TestErrorKind` |
| `connectionFailure` 를 `net.Error` 로 | `TestConnectionFailure` |
| 요청 context 대신 오류 안의 취소로 판단 | `TestClientGone` |
| 응답 시작 검사 삭제 | `TestFailAfterFlush`, `TestFailAfterResponseStarted` |
| `FlushError` 삭제 | `TestFailAfterFlush` |
| `Content-Length` 를 지우지 않음 · 로그에 `err.Error()` (2종) | `TestFailWritesBodyAndOneLog` |
| order 에 `log/slog` import · httpapi 에서 `.Logger()` 호출 · `.Logger` 필드 · 빌드되지 않는 파일의 zap import (4종) | `TestOnlyLogeventLogs` |
| 이벤트 이름에 값 (`http.server.listening:8080`) | `TestEventNames` |
| `exceptionTypes` 의 여러 원인 처리 삭제 · wrapper 아닌 타입도 벗기기 (2종) | `TestExceptionTypes` |

import 검사의 빈틈: logevent 가 돌려준 `*log.Logger` 를 다른 곳에서 쓰는 것, `fmt.Fprint(os.Stderr, …)`, library 에 logger 를 넘기는 것은 잡지 못한다. skill 은 이런 연결을 main 에만 두고 리뷰로 지키라고 적었다.

## 5. 로컬 실측 — Java·Python

- javac (OpenJDK 25.0.5.1): `LogEvents`(slf4j-api 2.0.18, `exception_type` key), `@RestControllerAdvice`·`ProblemDetail.forStatus`·`setProperty`·`MDC.get`(spring-web·spring-webmvc 7.0.8), ArchUnit 규칙(1.4.1)을 컴파일했다. 본문의 Java 예제는 이 소스와 줄마다 같다.
- ArchUnit 실행: `haveNameMatching("org\\.slf4j\\.(Logger|LoggerFactory)")` 규칙은 `..logging..` 밖에서 `Logger`·`LoggerFactory` 를 부른 클래스만 위반으로 잡고, `MDC.get` 만 쓰는 클래스는 통과시켰다. `resideInAPackage("org.slf4j..")` 규칙은 `MDC` 를 쓰는 클래스도 위반으로 잡았다.
- Python 3.15 venv: structlog 26.1.0 의 이벤트 함수가 `{"event": "payment.charge.failed", "exception_type": "builtins.TimeoutError", …}` 를 내고, 사용자 예외는 `__main__.GatewayError` 였다. 원인 문장은 없었다. import-linter 2.17 계약은 직접 `import logging` 을 위반으로 잡았고, `allow_indirect_imports = True` 가 없을 때는 카탈로그 모듈을 거친 `structlog` 경로도 위반으로 잡았다.

## 6. 검증하지 못한 것

| 항목 | 이유 | 상태 |
|---|---|---|
| 저장 코드 실행 (`Find`, pgx SQLSTATE 분기) | 로컬 PostgreSQL 이 없다. 컴파일과 `connectionFailure` 단위 테스트(dial 거부·`driver.ErrBadConn`·scan·취소·`ENOENT`)만 했다 | ⚠️ unverified |
| 499 가 실제 proxy·load balancer 뒤에서 기록되는 방식 | 실행 환경이 없다. nginx 정의와 `httptest` 의 요청 취소만 확인했다 | ⚠️ unverified |
| OTel span 에 `error.type` 을 5xx 에만 다는 계측 | Collector 가 없다. 규약 문장만 대조했다 | ⚠️ unverified (규약 근거 ✅) |
| LogQL 쿼리 실행 | Loki 가 없다. 문법은 문서 예시와 대조했다 | ⚠️ unverified |
| Spring `ProblemDetail` 의 JSON 출력 | §7.2 에서 MockMvc 로 실행했다 | ✅ 로컬 실측 (§7.2) |
| Spring Boot structured logging 출력 | 실행하지 않았다 | ⚠️ unverified (문서 근거 ✅) |
| OTel log bridge 가 `event` 속성을 `EventName` 으로 옮기는지 | bridge 마다 다르다. skill 은 확인하라고만 적었다 | ⚠️ unverified |
| sloglint 실행 | skill 은 도입을 권하지 않는다 | ⚠️ unverified |
| structlog·import-linter 문서 | 문서 사이트가 HTTP 429 로 응답했다. 로컬 실행과 설치된 소스로 대신했다 | ✅ 로컬 실측 |

## 7. 후속 검증 — Gin·Spring·Cursor 자산

위 자산을 merge 한 뒤 같은 날 고친 자산의 근거다. 대상은 `go/go-gin` 의 오류·panic·인증·body 제한 절, `java/spring-patterns` 의 예외 처리 절, Cursor 규칙의 원본 `assets/skills/go/{go-errors,go-gin}`, `architecture/api-design` 의 검증 기준 절이다. 세 자산을 함께 본 독립 리뷰의 지적은 고친 뒤 아래 표에 넣었다.

### 7.1 Gin v1.12.0 — 소스와 scratch module

go-gin 본문의 Go 코드는 §4 의 module 에 `internal/httpapi/gin.go` 를 더해 잘라 왔다. go1.27.4 에서 `go vet ./...`, `go test -race -count=1 ./...` 통과.

| 사실 | 근거 | 상태 |
|---|---|---|
| `c.Error(nil)` 은 panic 한다 | `context.go` `Error` | ✅ 로컬 실측 |
| `Bind`·`BindJSON`(`MustBindWith`)은 실패하면 `AbortWithError` 로 400 과 header 를 먼저 쓴다. 뒤의 middleware 는 body 를 쓸 수 없다 | `context.go`. 실측: body 없는 400 | ✅ 로컬 실측 |
| `CustomRecoveryWithWriter(nil, h)` 는 Gin 의 로그를 쓰지 않는다. broken pipe·ECONNRESET·`http.ErrAbortHandler` panic 은 `h` 를 부르지 않고 `c.Error` 로 넘기며 panic 을 멈춘다 | `recovery.go` | ✅ 로컬 실측 |
| 멈춘 `http.ErrAbortHandler` 를 다시 던지지 않으면 응답 도중의 중단이 잘린 body 의 완결된 200 으로 끝난다. 다시 던지면 응답 전이든 도중이든 클라이언트가 읽기 오류를 받는다 | 실측 (`TestAbortHandlerReachesNetHTTP`) | ✅ 로컬 실측 |
| `httputil.ReverseProxy` 는 header 를 쓴 뒤 upstream body 복사가 실패하면 `http.ErrAbortHandler` 로 panic 한다 | go1.27.4 `net/http/httputil/reverseproxy.go` 609–615 | ✅ 로컬 실측 (소스) |
| recovery handler 가 `c.Abort()` 를 하지 않으면 middleware 의 panic 뒤에 남은 handler 가 실행된다 | 고의 위반 | ✅ 로컬 실측 |
| `HandleMethodNotAllowed` 기본값은 false 라 메서드만 틀린 요청도 404 다. true 면 405 와 `Allow` | `gin.go` | ✅ 로컬 실측 |
| `Use` 는 NoRoute·NoMethod chain 을 다시 만든다 | `gin.go` `Use` | ✅ 로컬 실측 (소스) |
| `ContextWithFallback` 이 꺼져 있으면(기본) `c.Err()` 은 요청이 취소돼도 nil 이다 | `context.go` | ✅ 로컬 실측 |
| Context 는 pool 에서 다시 쓰인다. goroutine 에는 `c.Copy()` 나 꺼낸 값을 넘긴다 | `gin.go` `ServeHTTP` | ✅ 로컬 실측 (소스) |
| `Written()` 은 1xx 도 보낸 것으로 센다. 103 을 보낸 뒤 실패하면 body 없는 200 이 나간다 | 실측 (`TestInformationalCountsAsWritten`) | ✅ 로컬 실측 |
| `http.MaxBytesReader` 는 서버가 준 원래 writer 를 받을 때만 연결을 닫는다. Gin 의 `c.Writer` 로 감싸면 413 은 같지만, 남은 body 가 256 KiB 보다 적으면 서버가 읽어 버리고 연결을 다시 쓴다 | net/http 문서 "If possible, it tells the ResponseWriter to close the connection after the limit has been reached." · go1.27.4 `server.go` `maxPostHandlerReadBytes = 256 << 10`. 실측: 한도 + 100 KiB 는 연결이 남고 + 300 KiB 는 닫힌다 | ✅ 로컬 실측 |
| 인증 scheme 은 대소문자를 가리지 않고, scheme 뒤 공백은 하나 이상이다 | RFC 9110 §11.1 "It uses a case-insensitive token to identify the authentication scheme", §11.4 `credentials = auth-scheme [ 1*SP ( token68 / #auth-param ) ]` | ✅ verified |
| 401 응답은 `WWW-Authenticate` 를 보내야 한다 | RFC 9110 §11.6.1·§15.5.2 | ✅ verified |

고의 위반 22종을 module 사본에 하나씩 넣었다. 21종이 실패했고, 남은 1종은 동등 변이다.

| 고의 위반 | 실패한 테스트 |
|---|---|
| `HandleMethodNotAllowed` 끄기 · `NoRoute` 삭제 · route 에 URL 경로 · route 에 method 없음 · title 에 오류 문장 · `ShouldBindJSON` 대신 `BindJSON` · `WWW-Authenticate` 삭제 · verifier 오류를 모두 401 로 (8종) | `TestProblemResponses` |
| recovery 를 problemErrors 바깥에 · `gin.Recovery()` 로 · panic 뒤 `Abort` 삭제 · 로그에 panic 값 · stack 삭제 (5종) | `TestPanicBecomesProblem` |
| `Written` 검사 삭제 · `Content-Length` 를 지우지 않음 (2종) | `TestErrorAfterResponseStarted` (`Written` 검사는 `TestInformationalCountsAsWritten` 도) |
| `ErrAbortHandler` 를 다시 던지지 않음 · 응답 뒤에만 다시 던짐 (2종) | `TestAbortHandlerReachesNetHTTP` |
| 요청 취소를 보지 않음 | `TestClientGone` |
| scheme 대소문자 구분 · 공백 하나만 허용 (2종) | `TestSuccessHasNoLog` |
| 바깥 제한 없이 `c.Writer` 로 `MaxBytesReader` | `TestBodyLimitClosesConnection` |
| 바깥 제한을 둔 채 안쪽에 `c.Writer` 제한을 더함 | 실패 없음 — 바깥 제한이 먼저 걸려 동작이 같다 (동등 변이) |

### 7.2 Spring Framework 7.0.8 — MockMvc·Security·Tomcat

spring-patterns 본문의 Java 코드는 scratch 소스에서 package·import 만 빼고 그대로 넣었다. MockMvc standalone(Jackson 3.1.5, Hibernate Validator 9.1.0, Logback 1.5.34, OpenJDK 25.0.5.1)에 Spring Security 7.1.0 의 `ExceptionTranslationFilter` 를 붙이고, `Content-Length` 는 embedded Tomcat 11.0.22 에 raw socket 으로 요청했다. §6 의 "Spring `ProblemDetail` 의 JSON 출력" 은 여기서 실측으로 바뀌었다.

| 사실 | 근거 | 상태 |
|---|---|---|
| `setProperty` 한 확장 멤버(`code`·`request_id`)는 JSON 최상위에 나온다 | 실측 | ✅ 로컬 실측 |
| `ProblemDetail` 의 `type` 기본값은 null 이라, 두지 않으면 JSON 에 `type` 이 없다 | 실측 | ✅ 로컬 실측 |
| `instance` 는 Spring 이 요청 경로로 채운다. 그래서 다섯 멤버 body 는 record 로 쓴다 | 실측 | ✅ 로컬 실측 |
| `HttpStatus` 문구는 413·422 는 RFC 9110 이름이지만 416 은 `Requested range not satisfiable`, 418 은 `I'm a teapot` 이다. 일반 code·문구는 리터럴 표로 둔다 | 실측 | ✅ 로컬 실측 |
| `@Order` 가 없으면 먼저 등록된 `ResponseEntityExceptionHandler` advice 가 Spring MVC 예외를 받아 `detail` 에 Spring 의 문장을 쓴다 | 실측: `"detail":"Method 'DELETE' is not supported."` | ✅ 로컬 실측 |
| `HttpMessageNotReadableException`·`MethodArgumentTypeMismatchException` 은 `ErrorResponse` 가 아니고, 라우트 없음·405·415 예외는 `ErrorResponse` 다 | 실측 | ✅ 로컬 실측 |
| `ConversionNotSupportedException` 은 `TypeMismatchException` 의 하위 타입이라, 넓은 `TypeMismatchException` 행은 변환기가 없는 서버 버그도 400 으로 만든다 | 실측: 변환기 없는 인자 | ✅ 로컬 실측 |
| `RestClient` 는 응답 JSON 을 읽지 못하면 `HttpMessageNotReadableException` 을 원인으로 담은 `RestClientException` 을 던진다. Spring MVC 행이 원인까지 보면 의존 서비스 장애가 400 이 된다 | 실측: 깨진 JSON 을 주는 stub 서버 | ✅ 로컬 실측 |
| `HandlerMethodValidationException` 은 인자 검증 실패면 400, 반환값 검증 실패면 500 이다. 같은 method 에 인자 제약(`@Max` 등)이 있으면 `@Valid @RequestBody` 실패도 이 예외가 된다 | 실측 | ✅ 로컬 실측 |
| `@ExceptionHandler(Exception.class)` 가 `AccessDeniedException` 을 잡으면 500 이 된다. 다시 던지면 `ExceptionTranslationFilter` 가 로그인 상태는 403, 익명은 인증 진입점(401)으로 보내고 advice 로그는 없다 | 실측 (Spring Security 7.1.0) | ✅ 로컬 실측 |
| 3xx 를 담은 `ResponseStatusException` 은 problem 응답에 맞지 않는다. 304 는 content 를 가질 수 없다 | RFC 9110 §15.4.5 "A 304 response is terminated by the end of the header section; it cannot contain content or trailers." 실측: 303 → 500 `unclassified` | ✅ 로컬 실측 |
| Content-Type 을 정한 `ResponseEntity` 라 `Accept: application/xml` 요청의 406 도 problem JSON 이다 | 실측 | ✅ 로컬 실측 |
| handler 가 둔 `Content-Length` 가 남으면 Tomcat 은 그 길이에서 body 를 자르거나 클라이언트가 나머지를 기다린다. `setHeader(name, null)` 이 지운다 | [Servlet 6.1 `HttpServletResponse.setHeader`](https://jakarta.ee/specifications/servlet/6.1/apidocs/jakarta.servlet/jakarta/servlet/http/HttpServletResponse.html) "Passing `null` as the value removes all headers with the given name." 실측: Tomcat 11.0.22, `Content-Length` 5·4000 | ✅ 로컬 실측 |
| MockMvc 의 `MockHttpServletResponse` 는 `setHeader(name, null)` 로 header 를 지우지 않는다 | 실측 | ✅ 로컬 실측 |
| handler 가 없는 404 는 `org.springframework.web.servlet.PageNotFound` logger 에 WARN 을 한 줄 더 남긴다 | 실측 | ✅ 로컬 실측 |
| `-parameters` 없이 컴파일하면 이름을 적지 않은 `@PathVariable` 이 실패한다 | 실측 | ✅ 로컬 실측 |
| Spring Boot `spring.mvc.problemdetails.enabled` 는 `@ConditionalOnMissingBean(ResponseEntityExceptionHandler.class)`·`@Order(0)` 인 `ProblemDetailsExceptionHandler`(`@ControllerAdvice`)를 등록한다 | Spring Boot v4.2.0 `WebMvcAutoConfiguration` 소스 | ✅ verified (소스) |

고의 위반 27종이 모두 실패했다. 26종은 MockMvc 검사, `Content-Length` 를 남기는 1종은 Tomcat 검사가 잡았다: `@Order` 삭제 · 원인 사슬 안 보기 · 사슬 순서 우선 · 프레임워크 행이 사슬을 봄 · Security 예외를 다시 던지지 않음 · header 복사 삭제 · committed 검사 삭제 · 이탈·type mismatch·`HandlerMethodValidationException`·프레임워크 행 삭제 · 넓은 `TypeMismatchException` 행 · 400–599 검사 삭제 · 행의 status 무시 · status 문구로 code · 로그에 예외 문장 · 바깥 타입만 로그 · `error_kind` 삭제 · 5xx 고유 code · 4xx 행을 5xx 위로 · `about:blank` type 생략 · title 에 예외 문장 · route 에 URI · route 에 method 없음 · 499 생략 · `nosniff` 삭제 · `Content-Length` 남김.

### 7.3 Cursor 자산·api-design

- `assets/skills/go/{go-errors,go-gin}` 의 Go 블록을 작은 stub 과 함께 Gin v1.12.0 module 로 모아 `go vet`·테스트를 돌렸다. 검증 실패 응답에 검증 문장이 없다. 500 로그에 DB 주소가 없고 `exception_type` 은 `%w` 껍질 아래의 타입이다. handler panic 은 500 이고 stderr 는 비어 있으며 요청 로그(500)와 panic 로그가 남는다. 토큰 없음·틀린 토큰·다른 scheme 은 401 과 `WWW-Authenticate: Bearer`, verifier 장애는 503, `bearer`·공백 두 칸은 200 이다.
- 고친 동작 5가지를 하나씩 되돌리면 각각 테스트가 실패했다: `gin.Recovery()` 로 교체(stderr 에 panic 문장이 찍힌다), recovery 를 요청 로그 바깥에, 장애를 401 로, scheme 대소문자 구분, 바깥 `%T`.
- `.cursor/rules` 는 control-plane adapter 로 다시 만들었고 control-plane 테스트 93개가 통과했다.
- api-design 의 Spring 예시와 그 아래 문단은 7.2 의 하네스로 확인했다.

### 7.4 검증하지 못한 것 (추가)

| 항목 | 이유 | 상태 |
|---|---|---|
| Spring Boot 애플리케이션 실행 (auto-configuration 과 advice 순서) | §8.3 에서 Spring Boot 4.1.0 앱으로 실행했다 | ✅ 로컬 실측 (§8.3) |
| Tomcat 에서의 committed 응답·클라이언트 이탈(499) | Tomcat 에서는 `Content-Length` 만 실행했다. 나머지는 MockMvc 다 | ⚠️ unverified |
| Jetty·Undertow 의 `setHeader(name, null)` | Tomcat 만 실행했다 | ⚠️ unverified (Servlet 6.1 문서 근거 ✅) |
| Gin `sonic`·`go_json` build tag 에서의 `MaxBytesError` | tag 로 빌드하지 않았다. skill 은 Gin 소스 주석을 근거로 적었다 | ⚠️ unverified |
| HTTP/2 에서의 body 한도·연결 처리 | HTTP/1.1 로만 실행했다 | ⚠️ unverified |
| Go 언어 rule(`.claude/rules/lang/go.md`)의 감싸기·로그 예시 줄 | 짧은 예시라 실행하지 않았다. 문서 게이트만 통과했다 | ⚠️ unverified |

## 8. 후속 정리 — 같은 날의 후속 후보

§7 까지 쓰며 찾은 후속 후보를 PR 하나에 한 묶음씩 고친 근거다. 절은 merge 한 순서로 붙였다.

### 8.1 `@MockitoBean` — Spring Boot 4 에서 컴파일되는 test 예시

대상은 `java/spring-patterns`·`java/spring-testing` 의 test 예시, `.claude/rules/lang/spring.md`·`.claude/rules/process/testing.md`, `dx/backend-test-gen` command 다. spring-patterns 의 `@WebMvcTest`·spy 예시를 Spring Boot 4.1.0(Spring Framework 7.0.8, Mockito 5.23.0, JUnit Jupiter 6.0.3) test class 로 옮겨 JUnit Platform launcher 로 실행했다.

| 사실 | 근거 | 상태 |
|---|---|---|
| Spring Boot 의 `@MockBean`·`@SpyBean` 은 3.4.0 에서 삭제 예정으로 deprecated 됐다 | spring-boot-test 3.4.0 소스 `@Deprecated(since = "3.4.0", forRemoval = true)` | ✅ verified (소스) |
| Spring Boot 4.0.0·4.1.0 의 spring-boot-test 에는 둘 다 없다 | 두 jar 의 `org/springframework/boot/test/mock/mockito/` 목록 | ✅ verified (jar) |
| `@MockitoBean`·`@MockitoSpyBean` 은 Spring Framework 6.2 에 생겼다 | spring-test 6.2.0 소스 `@since 6.2`. 6.1.0 jar 에는 없다 | ✅ verified (소스) |
| `@WebMvcTest` 에서 `@MockitoBean` 으로 바꾼 service 의 stub 이 MockMvc 응답에 나온다 | 실측 | ✅ 로컬 실측 |
| stub 하지 않은 메서드는 빈 값을 돌려준다: `String` null, `int`·`Integer` 0, `boolean` false, `List` 빈 목록, `Optional` empty | 실측: Mockito 5.23.0 `mock()` | ✅ 로컬 실측 |
| `@MockitoSpyBean` 은 stub 한 메서드만 바꾸고 나머지는 실제 메서드를 부른다 | 실측 | ✅ 로컬 실측 |
| 감쌀 bean 이 없으면 `@MockitoSpyBean` 은 context 를 띄우지 못한다. `@SpyBean` 은 새로 만들었다 | 실측: "Unable to select a bean to wrap: there are no beans of type". spring-boot-test 3.4.0 `SpyBean` javadoc "If no existing bean is defined a new one will be added." | ✅ 로컬 실측 |
| mock 구성이 같은 test class 는 cache 된 context 를 같이 쓰고, mock 을 하나 더한 class 는 context 를 새로 만든다 | 실측: 세 class 의 `ApplicationContext` 동일성 | ✅ 로컬 실측 |

### 8.2 Gin proxy 신뢰·request ID·`-trimpath` — Go 자산

대상은 `go/go-gin` 의 Router 절, `go/go-error-handling` 의 request ID 코드, `go/go-performance` 의 rate limit 설명, `go/go-microservice`·`infra/docker` 의 빌드 줄, Cursor 규칙의 원본 `assets/skills/go/{go-gin,go-microservice}` 다. §7.1 의 module 에 `newEngine` 과 `TestClientIPTrustsOnlyConfiguredProxies` 를 더했다. Cursor 판 `SetupRouter` 는 stub 과 함께 별도 module 에 두었다. 같은 module 에 두면 skill 의 sentinel·로그 guard 테스트가 그 package 까지 검사하기 때문이다. go1.27.4 에서 두 module 과 §4 의 net/http module 모두 `go vet ./...`, `go test -race -count=1 ./...` 를 통과했다.

| 사실 | 근거 | 상태 |
|---|---|---|
| `gin.New()` 는 모든 주소를 proxy 로 믿는다. 그래서 `c.ClientIP()` 는 클라이언트가 보낸 `X-Forwarded-For` 의 맨 왼쪽 값, 없으면 `X-Real-IP` 다 | Gin v1.12.0 `gin.go` `defaultTrustedCIDRs`·`RemoteIPHeaders: []string{"X-Forwarded-For", "X-Real-IP"}`, `context.go` `ClientIP`. 실측 | ✅ 로컬 실측 |
| `SetTrustedProxies(nil)` 이면 header 를 읽지 않고 연결 주소를 쓴다 | 실측 | ✅ 로컬 실측 |
| CIDR 을 주면 그 주소에서 온 요청만 header 를 오른쪽부터 읽어 처음 나오는 믿지 않는 주소를 쓴다. 앞단이 덧붙이지 않고 넘긴 `X-Forwarded-For` 는 클라이언트가 보낸 값 그대로다 | `gin.go` `validateHeader`. 실측 | ✅ 로컬 실측 |
| `RemoteIPHeaders` 를 `X-Forwarded-For` 하나로 두면 proxy 를 거쳐 온 `X-Real-IP` 를 읽지 않는다 | 실측 | ✅ 로컬 실측 |
| `TrustedPlatform` 의 header 는 연결 주소와 상관없이 믿는다. 잘못된 CIDR 은 `SetTrustedProxies` 오류다 | 실측 | ✅ 로컬 실측 |
| 모든 proxy 를 믿는다는 경고는 `Run*` 함수의 `debugPrint` 에만 있다. `http.Server` 로 띄우면 나오지 않는다 | `gin.go` `Run`·`RunTLS`·`RunUnix`·`RunFd`·`RunQUIC`·`RunListener` | ✅ verified (소스) |
| net/http 판 `withRequestID` 가 만든 ID 는 `X-Request-ID` header·problem body·실패 로그에서 같다 | 실측 | ✅ 로컬 실측 |
| `-ldflags="-s -w"` 만 준 binary 도 `debug.Stack()` 에 빌드한 machine 의 절대 경로(Go 설치 경로와 소스 checkout)를 남긴다. `-trimpath` 를 더하면 `runtime/debug/stack.go:26`·`example.com/shop/cmd/stackpath/main.go:11` 만 남는다 | `go help build` "remove all file system paths from the resulting executable". 실측: 같은 program 을 세 방식으로 빌드 | ✅ 로컬 실측 |

고의 위반 4종이 모두 실패했다. skill 의 `newEngine` 에서 `SetTrustedProxies` 를 빼면 `nil`·CIDR·잘못된 CIDR 단언이, `RemoteIPHeaders` 를 빼면 `X-Real-IP` 단언이 실패한다. Cursor 판 `SetupRouter` 에서 같은 두 줄을 빼도 각각 실패한다. go-gin 이 적은 고의 위반 수는 §7.1 의 22종에 skill 쪽 2종을 더한 24종이다.

### 8.3 Spring — advice 밖의 실패·저장소 장애

대상은 `java/spring-error-handling` 의 "저장소 장애"·"advice 밖의 실패" 절과 `java/spring-security-review` 의 HARDENED 예시다. §7.2 의 하네스에 세 가지를 더했다. 첫째, Spring Security resource server(JWT)의 `springSecurityFilterChain` 과 경계 filter 를 붙인 MockMvc. 둘째, filter 예외를 보는 embedded Tomcat. 셋째, Spring Boot 4.1.0 앱이다. 버전은 Boot 4.1.0 이 관리하는 Spring Framework 7.0.8, Spring Security 7.1.0, Tomcat 11.0.22, Logback 1.5.34 그대로이고, 여기에 Nimbus JOSE+JWT 10.9 와 Jackson 3.1.5 를 썼다. skill 의 Java 코드는 scratch 소스에서 package·import 만 빼고 그대로 넣었다. 독립 리뷰가 다섯 가지를 지적했다. transaction 시작 실패를 바꾸는 범위, async 요청의 request_id, JWK set 장애, challenge, 인증 저장소 장애 문장의 범위다. 모두 코드로 재현한 뒤 고쳤다.

| 사실 | 근거 | 상태 |
|---|---|---|
| resource server 의 기본 401 은 body 가 없고, `WWW-Authenticate` 의 `error_description` 에 decoder 의 문장을 싣는다 | 실측: `Bearer error="invalid_token", error_description="<decoder 문장>", error_uri=…` | ✅ 로컬 실측 |
| `exceptionHandling` 에만 진입점을 걸면 token 없음·권한 부족만 그 handler 로 온다. 틀린 token 은 resource server 의 기본 진입점이 받는다 | 실측 | ✅ 로컬 실측 |
| advice 가 다시 던진 `AccessDeniedException` 은 로그인 상태면 거부 handler(403), 익명이면 진입점(401)으로 간다 | 실측 | ✅ 로컬 실측 |
| `ExceptionTranslationFilter` 를 거쳐 진입점에 온 `InternalAuthenticationServiceException` 은 원인이 `StorageUnavailableException` 이면 표가 503 을 준다 | 실측 | ✅ 로컬 실측 |
| resource server 는 `AuthenticationServiceException` 을 진입점에 넘기지 않고 다시 던진다. decoder 가 던진 그 밖의 `RuntimeException` 도 chain 밖으로 나온다 | `AuthenticationEntryPointFailureHandler` 소스. 실측 | ✅ 로컬 실측 |
| `NimbusJwtDecoder` 는 JWK set 을 받지 못하면 원인이 `com.nimbusds.jose.RemoteKeySourceException` 인 `JwtException` 을 던진다. 연결 거부·HTTP 500·깨진 JWK set 이 모두 그렇다. 틀린 token 은 `BadJwtException` 이다 | 실측: 세 경우의 stub 과 닫힌 port | ✅ 로컬 실측 |
| decoder 를 감싸 JWK set 장애만 `TokenVerifierUnavailableException` 으로 바꾸면 503 `auth.verifier_unavailable` 이다. 감싸지 않으면 500 `unclassified` 다 | 실측: MockMvc·Spring Boot 앱 | ✅ 로컬 실측 |
| 인증 정보가 없는 요청에는 error code 를 싣지 않는다. 실패한 token 에는 `error` 를 싣고, `error_description` 은 선택이다 | RFC 6750 §3.1 "If the request lacks any authentication information" … "the resource server SHOULD NOT include an error code or other error information." §3 "the resource server SHOULD include the "error" attribute" · "the resource server MAY include the "error_description" attribute" | ✅ verified |
| `OncePerRequestFilter` 는 기본으로 ASYNC dispatch 를 건너뛴다. `Callable` 의 예외는 ASYNC dispatch 에서 advice 로 가므로, 건너뛰면 header 에는 ID 가 있어도 body·로그의 `request_id` 는 null 이다 | 실측: MockMvc `asyncDispatch`·Spring Boot 앱 | ✅ 로컬 실측 |
| 경계 filter 가 없으면 filter 가 던진 예외의 응답이 다르다. Tomcat 단독은 예외 문장·stack·server 정보가 든 HTML 500 이다. Spring Boot 는 `/error` 의 JSON 을 보내고, Tomcat 이 예외 문장·stack 을 JUL 로 남긴다 | 실측 | ✅ 로컬 실측 |
| `resetBuffer` 는 쓰다 만 body 만 지우고 header(CORS 등)는 남긴다. 안쪽이 `getWriter()` 를 불렀으면 `getOutputStream()` 은 `IllegalStateException` 이다 | 실측: embedded Tomcat | ✅ 로컬 실측 |
| firewall 의 거절은 `sendError(400)` 이다. CORS 거절은 body `Invalid CORS request` 의 403 이다. 둘 다 경계 filter 가 예외로 받지 않아 실패 로그가 없다 | 실측 | ✅ 로컬 실측 |
| `@Transactional` 시작의 연결 실패는 `CannotCreateTransactionException` 이다. 저장 계층의 catch 와 `DataAccessException` 행이 받지 못한다 | 실측 | ✅ 로컬 실측 |
| 같은 예외가 NESTED 미지원(`NestedTransactionNotSupportedException`)과 격리 수준 설정 실패도 담는다 | 실측: `nestedTransactionAllowed=false` 의 NESTED, `setTransactionIsolation` 실패 | ✅ 로컬 실측 |
| JDBC 는 SQLState class `08` 을 연결 예외로 둔다(`SQLTransientConnectionException`·`SQLNonTransientConnectionException`). HikariCP 7.0.2 의 pool 시간 초과는 `SQLTransientConnectionException` 이다 | JDK 25 javadoc "SQLState class value '08'" · HikariCP `HikariPool.createTimeoutException` bytecode | ✅ verified (소스) |
| 원인 사슬에 연결 실패가 있을 때만 바꾸면 시간 초과·SQLState `08001` 은 503 이다. 연결 밖의 SQLState(`28P01`)·격리 수준 거부·NESTED 는 500 으로 남는다. commit·rollback 은 delegate 로 간다 | 실측 | ✅ 로컬 실측 |
| `PlatformTransactionManager` bean 을 두면 Spring Boot 는 자기 것을 만들지 않는다. `TransactionManagerCustomizers` 를 부르지 않으면 `spring.transaction.default-timeout` 이 빠진다 | 실측: Spring Boot 앱, customizer 를 부르면 7, 빼면 -1 | ✅ 로컬 실측 |
| `spring.mvc.problemdetails.enabled=true` 인 Spring Boot 앱에서도 `@Order(HIGHEST_PRECEDENCE)` advice 가 405 를 받는다 | 실측 | ✅ 로컬 실측 |
| Spring Boot 의 HTTP observation filter 는 `HIGHEST_PRECEDENCE + 1`, Spring Security 는 -100(`spring.security.filter.order`)이다. 경계 filter 를 `+2` 에 두면 둘 사이다 | Spring Boot 4.1.0 소스 | ✅ verified (소스) |

고친 동작 셋은 고치기 전 형태와 함께 실행해 차이를 확인했다. ASYNC dispatch 를 건너뛰는 filter 는 body·로그의 `request_id` 가 null 이다. decoder 를 감싸지 않은 설정은 JWK set 장애가 500 `unclassified` 다. 진입점 없이 resource server 기본값을 쓰면 401 body 가 없고 decoder 문장이 header 에 실린다. `spring-security-review` 의 HARDENED 예시는 로그 줄만 이벤트 key 형태로 바꿨고 실행하지 않았다. 같은 `addKeyValue` 형태는 §7.2 에서 실행했다.

검증하지 못한 것: `JpaTransactionManager` 감싸기, `httpBasic` 진입점과 그 challenge, filter 에서 난 Tomcat `ClientAbortException`, Jetty·Undertow 의 `getWriter()` 뒤 처리(모두 ⚠️ unverified). §7.4 의 Tomcat committed 응답·499 도 그대로다.
