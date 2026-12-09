# 오류 카탈로그·로그 이벤트 자산 사실 검증 기록 (2026-12-09)

오류 정의·분류·응답·실패 로그를 다루는 자산이 기대는 외부 사실을 1차 출처와 로컬 실행으로 확인한 기록이다. 대상은 새 skill `architecture/error-catalog`·`go/go-error-handling`, 다시 쓴 `observability/logging-application-convention`, `architecture/api-design` 의 에러 응답 절, 그리고 Go·Java·Rust skill 과 Go review command 에 더한 참조 줄이다. 자산은 이 기록 다음 PR 들에서 차례로 추가되므로, 여기서는 자산을 일반 텍스트 이름으로만 적는다. 판단을 좌우하는 사실만 남겼다.

| 항목 | 값 |
|---|---|
| 검증일 | 2026-12-09 |
| 검증 방법 | web-fetch subagent 가 원문 문장을 그대로 인용(요약 금지, 없으면 "not found") → 자산 작성 중 로컬 실행(Go scratch module, Echo·Gin adapter, javac·java, Python venv) → 독립 리뷰(사실·출처 / Go 정확성·레포 규격)의 지적을 코드로 재현한 뒤 고침 |
| toolchain | go1.27.4 (최신 stable 은 1.27.5), OpenJDK 25.0.5.1, Python 3.15 venv |
| 라이브러리 | Echo v5.4.7·Gin v1.12.0 (둘 다 2026-12-09 기준 최신), pgx v5.13.0 소스, slf4j-api 2.0.18, Spring Framework 7.0.8 (문서는 7.1.0), ArchUnit 1.4.1 (문서는 1.5.1), structlog 26.1.0, import-linter 2.17 |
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
| Spring `ProblemDetail` 의 JSON 출력 | 컴파일만 했다. 확장 멤버가 최상위로 나오는 것은 javadoc 문장이 근거다 | ⚠️ unverified (문서 근거 ✅) |
| Spring Boot structured logging 출력 | 실행하지 않았다 | ⚠️ unverified (문서 근거 ✅) |
| OTel log bridge 가 `event` 속성을 `EventName` 으로 옮기는지 | bridge 마다 다르다. skill 은 확인하라고만 적었다 | ⚠️ unverified |
| sloglint 실행 | skill 은 도입을 권하지 않는다 | ⚠️ unverified |
| structlog·import-linter 문서 | 문서 사이트가 HTTP 429 로 응답했다. 로컬 실행과 설치된 소스로 대신했다 | ✅ 로컬 실측 |
