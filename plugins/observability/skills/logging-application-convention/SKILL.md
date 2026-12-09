---
name: logging-application-convention
description: "애플리케이션 로그 이벤트 카탈로그 — 고정 이벤트 이름·문구·key, 필수 필드를 인자로 받는 기록 함수, level 규칙, 남기지 않을 데이터, 직접 로그 호출 차단, Loki 조회. Use when 서비스 코드에 로그를 추가하거나 로그 이름·필드·level 규칙을 정하거나 리뷰할 때."
---

# Application Logging Convention — 이벤트 카탈로그

로그 한 줄은 나중에 누군가 조회할 이벤트 기록이다. 이벤트마다 이름·level·고정 문구·key·필수 필드를 한 모듈에 한 번 정의하고, 코드는 logger 대신 그 이벤트의 함수를 부른다. 이름과 key 가 고정되면 문구를 고쳐도 조회·알림이 깨지지 않고, 필수 필드는 컴파일러나 테스트가 지킨다. Java·Go·Python 에 같이 적용한다.

## Quick Reference (결정 트리)

```
로그를 남기려 한다
├── 카탈로그에 이벤트가 있다 ──> 그 함수를 부른다 (필수 필드는 인자)
└── 없다 ─────────────────────> 카탈로그에 이벤트를 더한다
    ├── 이름 ──> 점으로 나눈 2단 이상 (보통 <영역>.<대상>.<동작>), 소문자, 값 없이
    ├── 문구 ──> 고정 문자열 (형식 문자열 금지)
    ├── key ───> 상수, snake_case
    └── level ─> 이벤트마다 하나

값의 종류
├── 식별자 (request_id, order_id) ──> 필드. 이름·문구·Loki label 에 넣지 않는다
├── 오류 ──────────────────────────> error_reason·error_class·exception_type (원인 문장은 기본 제외)
└── 비밀·민감 정보 ─────────────────> 남기지 않는다
```

## 이벤트 정의

| 항목 | 규칙 | 이유 |
|---|---|---|
| 이름 (`event` key) | `http.request.failed`, `payment.charge.failed`. 소문자, 점으로 namespace, 여러 단어는 `_` | OTel naming: "Names SHOULD be lowercase", 점 namespace, snake_case. OTel Events: "Event names MUST NOT include dynamic values" |
| 문구 (`msg`) | 이벤트마다 고정. `"charge failed for %s"` 금지 | 문구가 매번 다르면 문구로 세거나 찾을 수 없다 |
| key | 상수, snake_case (`order_id`, `error_reason`) | 오타 난 key 는 조회에서 조용히 빠진다 |
| 필수 필드 | 기록 함수의 인자 | 빠지면 컴파일러(Go·Java)나 테스트(Python)가 잡는다 |
| level | 이벤트마다 하나 | 같은 이벤트의 level 이 섞이면 level 필터가 의미를 잃는다 |

- 이름 하나에 필드 구성 하나다. OTel Events 도 이벤트 이름이 "uniquely identifies the event structure" 라고 한다. 필드 구성이 다르면 이름을 나눈다.
- OWASP Logging Vocabulary 는 `authn_login_fail:joebob1` 처럼 이름 뒤에 값을 붙이지만, 여기서는 값을 필드로 뺀다(`event=authn.login.failed`, `user_id=…`).
- OTel 로그 데이터 모델에는 top-level `EventName` 필드가 있다("Name that identifies the class / type of the Event"). bridge 가 `event` 속성을 이 필드로 옮기는지는 bridge 마다 다르므로 확인한다.

## 언어별 — 카탈로그 모듈 하나

**Go (`log/slog`)** — 카탈로그 패키지만 `log/slog` 를 import 하고, 이벤트마다 메서드가 하나 있다. 코드와 테스트는 `/go:go-error-handling`.

**Java (SLF4J 2.0 fluent API)**:

```java
public final class LogEvents {
    private static final Logger LOG = LoggerFactory.getLogger(LogEvents.class);

    private LogEvents() {}

    public static void paymentChargeFailed(String orderId, String reason, Throwable cause) {
        LOG.atWarn()
            .setMessage("payment charge failed")
            .addKeyValue("event", "payment.charge.failed")
            .addKeyValue("order_id", orderId)
            .addKeyValue("error_reason", reason)
            .addKeyValue("exception_type", cause.getClass().getName())
            .log();
    }
}
```

- Spring Boot 는 `logging.structured.format.console` 을 `ecs`·`gelf`·`logstash` 중 하나로 두면 JSON 으로 내보낸다. 문서: "You can also use the SLF4J fluent logging API to add key value pairs to the logged JSON object with the addKeyValue method". MDC 값도 함께 들어간다.
- `setCause(cause)` 는 예외 문구와 stack 을 남긴다. 기본으로 쓰지 않고, fault 에만 쓸지는 프로젝트가 정한다.

**Python (structlog)**:

```python
import structlog

log = structlog.get_logger()


def payment_charge_failed(order_id: str, reason: str, err: BaseException) -> None:
    exception_type = f"{type(err).__module__}.{type(err).__qualname__}"
    log.warning("payment.charge.failed", order_id=order_id, error_reason=reason, exception_type=exception_type)
```

- structlog 은 첫 위치 인자를 `event` key 에 넣는다. 그래서 이벤트 이름을 첫 인자로 쓰고 문구는 따로 두지 않는다. `event=` 를 keyword 로 또 넘기면 `TypeError` 가 난다.
- `exception_type` 은 OTel `exception.type` 처럼 모듈까지 쓴 이름이다(`builtins.TimeoutError`). Java 는 `getClass().getName()` 이 이미 그렇다.

## level

| level | 언제 | 예 |
|---|---|---|
| ERROR | 요청 밖에서 사람이 지금 봐야 한다 | 서버 중단, 오류 응답을 쓰지 못함, 배치 중단 |
| WARN | 처리는 했지만 세어 둘 실패 | 요청 실패(`http.request.failed` — class 가 fault 여도 WARN), 외부 호출 재시도 소진 |
| INFO | 상태 변화·수명 주기 | 서버 시작, 주문 생성 |
| DEBUG | 개발 중 진단 | 운영에서는 끈다 |

level 은 이벤트를 정의할 때 정한다. 같은 요청 실패라도 데이터 손상(fault)과 입력 오류(rejected)는 level 이 아니라 class 로 갈린다. 알림은 이벤트와 필드별 건수로 건다(예: `error_class="fault"`).

trace 문맥(trace_id·span_id)은 기록 함수가 context 를 넘기면 그것을 읽는 handler·OTel bridge 가 붙인다. 그래서 기록 함수는 context 를 받는다(Go 는 `ctx context.Context`, Java·Python 은 현재 span). 연결 방법은 [observability-otel](../observability-otel/SKILL.md).

## 남기지 않는 것

OWASP Logging Cheat Sheet 의 "Data to exclude" 에서 자주 걸리는 것:

- session 식별 값(필요하면 hash), access token, 비밀번호, database connection string, 암호화 키와 비밀 값
- 카드·계좌 정보, 민감한 개인정보(건강 정보·정부 식별자 등), 수집 동의를 받지 않은 정보
- 기록 전에 따로 다룰 것(마스킹·hash): 파일 경로, 내부 네트워크 이름·주소, 이름·전화번호·이메일

오류의 원인 문장도 여기에 걸린다. driver·HTTP client 문구에는 연결 문자열·SQL·요청 값이 들어갈 수 있으므로 기본으로 타입 이름만 남긴다(`/architecture:error-catalog`). 줄바꿈 주입은 구조화 encoder(JSON)로 막는다. OWASP: "Parameterized logging alone does not prevent CR/LF log injection".

## 직접 로그 호출 막기

카탈로그를 거치지 않는 로그는 import 규칙 하나로 막는다.

| 언어 | 검사 | 확인한 버전 |
|---|---|---|
| Go | `go/parser` test: logging library import 는 카탈로그 패키지와 main 패키지만, `.Logger` selector 금지 | Go 1.27 (`/go:go-error-handling`) |
| Java | ArchUnit: `noClasses().that().resideOutsideOfPackage("..logging..").should().dependOnClassesThat().haveNameMatching("org\\.slf4j\\.(Logger\|LoggerFactory)")` | ArchUnit 1.4 |
| Python | import-linter `forbidden` 계약: `source_modules` 에 기능 모듈, `forbidden_modules` 에 `logging`·`structlog`. 최상위에 `include_external_packages = True`, 계약에 `allow_indirect_imports = True` | import-linter 2.17 |

- Java 규칙은 `Logger`·`LoggerFactory` 만 막는다. `org.slf4j..` 패키지 전체를 막으면 request_id 를 넣고 읽는 `MDC` 까지 위반이 된다. Lombok `@Slf4j` 도 이 둘을 쓰므로 잡힌다.
- Python 계약에 `allow_indirect_imports` 가 없으면 카탈로그 모듈을 부르기만 해도 `orders → events → structlog` 경로가 위반으로 잡힌다.

## Loki 조회

- label 은 값이 적고 고정된 것만 둔다(서비스·환경). Loki 문서는 label 을 "ideally limited to tens of values" 로 두고, "Do not extract ephemeral values like a trace ID or an order ID into a label" 이라고 한다.
- OTLP 로 보내면 `service.name` 같은 resource attribute 가 기본 label 이 되고 점은 `_` 로 바뀐다(`service_name`). 이 변환은 structured metadata 에도 적용되므로 OTel 속성과 같은 이름을 다른 뜻으로 쓰지 않는다(`error.type` → `error_type`). 로그 attribute 는 structured metadata 로 저장되므로 parser 없이 거른다:

```logql
{service_name="orders"} | event="http.request.failed" | error_class="fault"
```

- JSON 줄을 그대로 보냈다면 `| json` 으로 필드를 꺼낸다:

```logql
sum by (error_reason) (count_over_time({service_name="orders"} | json | event="http.request.failed" [5m]))
```

## Anti-Patterns

| 실수 | 문제 | 해결 |
|---|---|---|
| 형식 문자열 문구 `"charge failed for %s"` | 로그마다 다른 문자열이라 세거나 찾을 수 없다 | 고정 문구 + 필드 |
| 이름에 값 (`login_fail:alice`) | 이름 가짓수가 끝없이 늘어난다 | 값은 필드로 |
| 계층마다 같은 오류를 로그 | 한 실패가 여러 줄이 된다 | 처리하는 곳(경계)에서 한 번 |
| 원인 문장·예외 메시지를 그대로 기록 | 비밀·개인정보 노출 | 타입 이름과 reason |
| request_id·user_id 를 Loki label 로 | stream 수가 폭증한다 | JSON 필드나 structured metadata |
| 반복문 안에서 항목마다 로그 | 로그량 폭증 | 건수를 담은 요약 이벤트 하나 |

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — 카탈로그 테스트가 통과한다: 이벤트 이름이 `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+$` 에 맞고 중복이 없다
2. **[기능 검증]** — 직접 로그 검사(Go test·ArchUnit·import-linter)가 통과하고, 기능 모듈에 logging import 를 하나 넣으면 실패한다
3. **[안전성]** — 이벤트가 남기는 필드에 위 "남기지 않는 것" 이 없고, 요청을 처리하는 이벤트에 원인 문장 key 가 없다. 원인 문장을 남기는 이벤트(서버 시작 실패처럼 요청 값이 없는 것)는 카탈로그에 이유를 적는다
4. **[일관성]** — 실패 로그 필드는 `/architecture:error-catalog`, Loki label 은 [logging-loki](../logging-loki/SKILL.md) 와 맞는다

## 참조 스킬

- `/architecture:error-catalog` — 실패 로그 필드(reason·class·kind·exception_type) · `/go:go-error-handling` — Go slog 카탈로그 패키지와 guard 테스트
- [logging-loki](../logging-loki/SKILL.md) — Loki 저장·label · [logging-security](../logging-security/SKILL.md) — 마스킹·보존 · [observability-otel](../observability-otel/SKILL.md) — OTel 로그 bridge

## Sources / Verified

출처·인용·로컬 실측의 전문은 [2026-12-09 오류 카탈로그 검증 기록](https://github.com/ressKim-io/ress-claude-agents/blob/main/docs/audit/2026-12-09-error-catalog-verification.md) 에 있다. 다음 재검증은 2027-03.

- [OTel naming](https://opentelemetry.io/docs/specs/semconv/general/naming/) · [OTel events](https://opentelemetry.io/docs/specs/semconv/general/events/) · [OTel logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) — 검증일 2026-12-09 · ✅ verified (naming·data model 은 Stable, events 는 Development) · subagent
- [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [OWASP Logging Vocabulary](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) — 검증일 2026-12-09 · ✅ verified · subagent
- [SLF4J manual](https://www.slf4j.org/manual.html) · [Spring Boot logging](https://docs.spring.io/spring-boot/reference/features/logging.html) — 검증일 2026-12-09 · ✅ verified (fluent API 는 2.0.0 부터, 예시는 slf4j-api 2.0.18 로 컴파일) · subagent·Claude
- [structlog](https://www.structlog.org/en/stable/) — 검증일 2026-12-09 · ✅ 로컬 실측 (26.1.0. 문서 사이트는 429 로 읽지 못했다) · Claude
- [ArchUnit user guide](https://www.archunit.org/userguide/html/000_Index.html) · [import-linter](https://import-linter.readthedocs.io/en/stable/contract_types.html) — 검증일 2026-12-09 · ✅ ArchUnit 은 문서 + 1.4.1 실행(`MDC` 만 쓰는 클래스는 통과, `Logger` 를 쓰는 클래스는 위반), import-linter 는 2.17 실행 (문서 사이트 429) · subagent·Claude
- [OTel exception attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/exception/) — 검증일 2026-12-09 · ✅ verified (Stable) · subagent
- [Loki labels](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/) · [structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/) · [OTLP 수집](https://grafana.com/docs/loki/latest/send-data/otel/) · [metric queries](https://grafana.com/docs/loki/latest/query/metric_queries/) — 검증일 2026-12-09 · ✅ verified (쿼리는 Loki 에서 실행하지 않았다) · subagent
