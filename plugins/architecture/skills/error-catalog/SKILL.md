---
name: error-catalog
description: "API 오류 카탈로그 설계 — 기능 쪽 오류 정의, 경계의 순서 있는 분류 표 하나, 공개 code·내부 reason 분리, 5xx 일반 code, RFC 9457 응답·실패 로그 필드, 표를 고정하는 계약 테스트. Use when 오류 응답 code 체계를 정하거나 흩어진 오류→status 변환을 한곳에 모으거나 리뷰할 때."
---

# Error Catalog — 정의는 기능에, 분류는 경계의 표 하나에

실패 하나를 읽는 쪽은 셋이다. 같은 프로세스의 호출 코드는 오류 값으로 분기하고, 클라이언트는 응답의 공개 code 로 분기하고, 운영자는 로그의 내부 reason 으로 센다. 기능 모듈은 전송 계층을 모르는 채 오류를 정의하고, 경계(HTTP·gRPC·worker)마다 순서 있는 표 하나가 status·code·reason 을 한꺼번에 정한다. 표가 계약이므로 테스트로 고정한다.

## Quick Reference (결정 트리)

```
이 실패를 누가 구별해야 하나?
├── 호출 코드가 분기 ─────> 기능 모듈의 오류 값 (sentinel·타입·enum variant)
│                            HTTP status·프레임워크 타입·번역 문구 없이 정의
├── 클라이언트가 분기 ────> 표의 공개 code. 고유 code 는 4xx 에만
├── 운영자만 구별 ────────> 내부 reason. 응답 code 는 같아도 된다 (not_owner → not_found)
└── 아무도 구별 안 함 ────> 원인을 감싸서 올린다. 경계에서 unclassified

경계에 온 오류 → 표를 위에서부터 → 처음 맞는 행이 (status, code, reason)
├── 맞는 행 없음 ─────────> 500 internal_server_error, reason=unclassified (예상하지 못한 실패)
├── 5xx 행 ───────────────> code 는 그 status 의 일반 code
├── 응답을 이미 보냄 ─────> 로그만 남긴다. body 를 다시 쓰지 않는다
└── 로그 ─────────────────> 요청마다 실패 이벤트 하나 (원인 문장 없음)
```

## 세 이름 — 오류 값, 공개 code, 내부 reason

| | 오류 값 | 공개 code | 내부 reason |
|---|---|---|---|
| 읽는 쪽 | 같은 프로세스의 호출 코드 | 클라이언트 프로그램 | 운영자 — 로그·metric·알림 |
| 형식 | 언어 관례 (`ErrNotOwner`, `NotOwner`) | `^[a-z][a-z0-9_]+[a-z0-9]$`, 63자 이하 | `<모듈>.<이름>` — `^[a-z][a-z0-9_]*\.[a-z][a-z0-9_]*$` |
| 예 | `order.ErrNotOwner` | `not_found` | `order.not_owner` |
| 바뀌면 | 컴파일러가 알린다 | 클라이언트가 깨진다 | 대시보드·알림이 깨진다 |
| 규칙 | 실패 원인마다 하나 | 추가만 한다 | 원인마다 하나. 바꾸면 같은 변경에서 대시보드도 고친다 |

- code 의 모양과 길이는 AIP-193 `ErrorInfo.reason`(63자 이하, `[A-Z][A-Z0-9_]+[A-Z0-9]`)과 같고 대소문자만 다르다. 소문자 snake_case 는 이 skill 의 선택이다. AIP-193 은 같은 오류에 같은 `(reason, domain)` 을 쓰고, 그 값이 "consistent over time" 이어야 한다고 한다.
- code 는 추가만 한다. 이름 변경도 삭제와 추가다. 한 code 를 둘로 나누려면 새 code 를 더하고, 옛 code 로 분기하던 클라이언트가 어떻게 되는지 확인한다.
- reason 은 응답에 넣지 않는다. 운영자에게는 숨길 것이 없으므로, 응답이 같아도 원인이 다르면 reason 을 나눈다.
- `unclassified` 는 예약된 reason 이고 `<모듈>.<이름>` 형식의 유일한 예외다. 로그에 나오면 표가 예상하지 못한 실패라는 뜻이다. 알림을 걸고 0 을 유지한다.

## 정의 — 기능 모듈이 만든다

- 호출자나 경계가 구별할 실패마다 이름 있는 오류 값을 둔다. 응답이 같아도 원인이 다르면 나눈다.
- 오류 값에 HTTP status·프레임워크 타입·사용자 문구를 넣지 않는다. 같은 기능이 HTTP·gRPC·worker 경계를 모두 만날 수 있다.
- 문구는 고정한다. 값(ID·필드 이름)은 오류 타입의 필드나 감싸는 문맥에 둔다. Uber Go 가이드도 분기가 필요하고 문구가 고정이면 패키지 변수, 분기가 필요하고 문구가 동적이면 사용자 타입을 쓰라고 한다.
- 저장소·라이브러리 오류는 처음 받는 곳(저장 계층·client 계층)에서 기능 오류로 바꾸고, 원인은 감싸서 함께 올린다. 경계는 기능 오류만 알면 되고, 원인 체인은 kind 분류(아래)에 쓴다.

| 원인 | 기능 오류 | 응답 |
|---|---|---|
| 행 없음 | `NotFound` | 404 |
| 제약 위반 — PostgreSQL `23505` unique_violation 처럼 SQLSTATE 로 판단 | `AlreadyExists`·`Conflict` | 409 |
| 연결을 맺지 못함·끊김 | `StorageUnavailable` | 503 |
| 저장된 값이 규칙에 어긋남 (모르는 enum 값) | `InvalidStoredState` | 500 |
| 그 밖 (SQL 오류·권한·타입 변환) | 바꾸지 않고 감싸기만 | unclassified 500 — 버그다 |

- 제약 위반은 문구가 아니라 code 로 판단한다. PostgreSQL 문서: "should usually test the error code, rather than looking at the textual error message".
- 모든 driver 오류를 사용 불가로 바꾸지 않는다. 재시도해도 낫지 않는 버그가 일시 장애(503)로 보인다.
- 외부 입력과 저장소에서 읽은 값을 모두 검증한다. 타입·enum 선언은 저장된 값을 제한하지 않는다.

## 분류 — 경계의 순서 있는 표

표의 행은 `(맞추는 오류, status, code, reason)` 이다. 위에서부터 검사하고, 처음 맞는 행이 셋을 함께 정한다. 맞는 행이 없으면 `(500, internal_server_error, unclassified)` 다.

| # | 맞추는 오류 | status | code | reason |
|---|---|---|---|---|
| 1 | 클라이언트가 떠남 (요청 context 취소) | 499 (프로젝트 정책) | `client_error` | `httpapi.client_gone` |
| 2 | 요청 deadline 초과 | 504 (프로젝트 정책) | `gateway_timeout` | `context.deadline_exceeded` |
| 3 | 저장된 상태 손상 | 500 | `internal_server_error` | `order.invalid_stored_state` |
| 4 | 저장소 사용 불가 | 503 | `service_unavailable` | `order.storage_unavailable` |
| 5 | 입력 검증 실패 | 400 | `invalid_input` | `order.invalid_input` |
| 6 | 주문 없음 | 404 | `not_found` | `order.not_found` |
| 7 | 남의 주문 | 404 | `not_found` | `order.not_owner` |
| 8 | 이미 결제됨 | 409 | `order_already_paid` | `order.already_paid` |
| 9 | 프레임워크 오류 (라우트 없음·메서드 불가·바인딩 실패) | 오류가 가진 status | 그 status 의 일반 code | `httpapi.framework_error` |

순서 규칙:

1. **클라이언트 이탈·deadline 이 맨 위.** 저장소 오류 안에 취소가 들어 있어도 결과는 이탈이다. 클라이언트가 연결을 끊은 일로 저장소 장애 알림이 울리지 않는다. 이탈은 오류 안의 취소 값이 아니라 요청 context 로 판단한다. errgroup 같은 내부 취소도 같은 취소 값을 내므로, 그것만 보면 실제 실패가 가려진다.
2. **5xx 행이 4xx 행보다 위, 5xx 안에서는 재시도해도 소용없는 행이 위.** 서버 쪽 실패가 섞였으면 클라이언트 탓(4xx)으로 답하지 않는다. 손상(3)과 사용 불가(4)가 함께 있으면 재시도를 권하지 않는 쪽으로 답한다. gRPC 도 INTERNAL 은 "invariants expected by the underlying system have been broken" 인 심각한 오류로, UNAVAILABLE 은 "can be corrected by retrying with a backoff" 인 일시 상태로 나눈다.
3. **구체적인 행이 일반적인 행보다 위.**
4. **프레임워크 행은 맨 아래이고 바깥 오류만 본다.** 프레임워크 오류는 감싸이지 않고 바로 온다. 트리 안까지 찾으면 의존 서비스 client 오류의 status 가 클라이언트에 새고 변환 누락이 가려진다. status 는 프레임워크 오류에서 가져오고 code 는 그 status 의 일반 code 다.
5. 한 오류가 원인 여럿을 묶고 있어도(묶은 오류, 원인 둘을 감싼 오류) 이기는 것은 **행 순서**다. 원인이 묶인 순서가 아니다. 그래서 테스트는 두 원인을 양쪽 순서로 묶어 본다.

- 떠난 클라이언트는 응답을 받지 못한다. status 는 로그·metric 에서 구별되기만 하면 되므로 nginx 의 비표준 499 를 쓴다. nginx 소스는 499 를 클라이언트가 "closed the connection before we even try to send the HTTP header" 인 상황을 기록하려고 만든 code 라고 적는다. 408 은 RFC 9110 에서 서버가 요청을 다 받지 못했다는 뜻이고 프레임워크도 쓰므로 이탈과 섞지 않는다.
- 504 는 RFC 9110 에서 gateway·proxy 가 "did not receive a timely response from an upstream server" 인 경우다. 서버 자신의 deadline 에 쓰는 것은 프로젝트 정책이고, 503 을 쓰는 곳도 있다.
- 경계가 여럿이면 경계마다 표가 하나다. gRPC 표는 같은 reason 에 gRPC code 를 붙인다(사용 불가 → UNAVAILABLE, 손상 → INTERNAL, 상태 조건 불충족 → FAILED_PRECONDITION). worker 표는 재시도·중단을 붙인다. reason 은 경계 사이에서 공유한다.

## code 규칙

- **4xx** 는 클라이언트가 다르게 행동할 수 있을 때만 고유 code(`order_already_paid`)를 둔다. 아니면 기능 사이에서 같이 쓰는 code(`invalid_input`)나 status 의 일반 code(`not_found`)를 쓴다. 한 code 는 한 status 에만 쓴다.
- **5xx** 는 언제나 status 의 일반 code 다. 클라이언트가 할 수 있는 일은 재시도와 포기뿐이고, 그것은 status 와 `Retry-After` 가 알려 준다. 어느 의존성이 실패했는지 code 로 알리면 내부 구조가 드러난다. OWASP Error Handling Cheat Sheet: "a generic response is returned by the application" / "but the error details are logged server side".
- **숨기는 구별**: 권한 없는 리소스는 없는 리소스와 같은 status·code 로 답한다. RFC 9110 §15.5.4 는 존재를 "hide" 하려는 서버가 "MAY instead respond with a status code of 404 (Not Found)" 라고 한다. 둘은 reason 에서만 갈린다.

일반 code 표 (RFC 9110 §15.5·§15.6 의 이름, 429 는 RFC 6585):

| status | code | status | code |
|---|---|---|---|
| 400 | `bad_request` | 422 | `unprocessable_content` |
| 401 | `unauthorized` | 429 | `too_many_requests` |
| 403 | `forbidden` | 500 | `internal_server_error` |
| 404 | `not_found` | 502 | `bad_gateway` |
| 405 | `method_not_allowed` | 503 | `service_unavailable` |
| 408 | `request_timeout` | 504 | `gateway_timeout` |
| 409 | `conflict` | 그 밖 4xx (499 포함) | `client_error` |
| 413 | `content_too_large` | 그 밖 5xx | `server_error` |
| 415 | `unsupported_media_type` | | |

표는 문자열로 적는다. 언어가 주는 status 문구로 만들면 옛 이름이 나온다. Go 의 `http.StatusText(413)` 은 "Request Entity Too Large", 422 는 "Unprocessable Entity" 다.

## class — status 에서 정한다

| class | status | 뜻 | 알림 |
|---|---|---|---|
| `rejected` | 499 를 뺀 4xx (408 포함) | 요청이 규칙에 맞지 않다 | 비율이 갑자기 바뀔 때만 |
| `canceled` | 499 | 클라이언트가 떠났다 | 걸지 않는다 |
| `unavailable` | 502·503·504 | 의존성 장애. 재시도할 수 있다 | 비율 |
| `fault` | 500, 그 밖 5xx | 버그·데이터 손상. 사람이 봐야 한다 | 건수 |

class 는 status 로 정해지므로 표에 따로 적지 않는다. OTel HTTP span 규약도 server span 의 4xx 는 span status 를 "MUST be left unset" 으로 두고, 취소는 "SHOULD NOT be treated as an error" 라고 한다. rejected·canceled 는 서버 오류가 아니다.

## 응답 body — RFC 9457 + code·request_id

```json
{"type": "about:blank", "title": "Not Found", "status": 404, "code": "not_found", "request_id": "6S4QK2Z3PL7XN2VJ5TQW7RRB3E"}
```

```json
{"type": "https://api.example.com/problems/order_already_paid", "title": "Conflict", "status": 409, "code": "order_already_paid", "request_id": "6S4QK2Z3PL7XN2VJ5TQW7RRB3E"}
```

- `Content-Type: application/problem+json`. `code`·`request_id` 는 확장 멤버다. RFC 9457 §3.2 는 확장을 허용하고, 모르는 확장은 클라이언트가 "MUST ignore" 한다.
- **type 과 code 는 1:1 이다.** §3.1.1: "Consumers MUST use the "type" URI (after resolution, if necessary) as the problem type's primary identifier." 그래서 일반 code 는 `about:blank`("no additional semantics beyond that of the HTTP status code")로 두고, 그 밖의 code 는 code 마다 type URI 를 하나 둔다. code 는 그 type 의 짧은 이름이라, 클라이언트가 code 로 분기해도 type 으로 분기한 것과 같다. type URI 도 code 처럼 바꾸지 않는다.
- `title` 은 유형의 고정 요약이고 발생마다 바꾸지 않는다(§3.1.3). `about:blank` 면 status 문구(RFC 9110 이름)를 쓴다(§4.2.1).
- `detail` 은 이번 발생에 대한 사람용 설명이다(§3.1.4). 클라이언트는 파싱하지 않는다 — "Consumers SHOULD NOT parse the "detail" member for information". 원인 문장·stack·SQL·파일 경로를 넣지 않는다. §4: "Problem details are not a debugging tool for the underlying implementation".
- 클라이언트에 필요한 값은 확장 멤버로 준다. RFC 9457 예시의 `balance` 가 그렇고, AIP-193 도 메시지의 동적인 부분을 metadata 에 넣으라고 한다.
- request_id 는 body·header·실패 로그에 같은 값을 쓴다. 문의 한 건에서 로그 한 줄로 바로 간다. 바깥에서 들어온 ID 는 신뢰하는 프록시가 붙인 것만 이어 쓴다.

클라이언트 규칙:

- code(또는 type)는 있으면 읽는다. 없거나 모르는 값이면 status 로 처리한다. 프록시·로드밸런서·프레임워크 기본 404 는 problem body 가 아니다.
- code 를 사용자에게 보여 주지 않는다. code 에서 화면 문구로 가는 표는 클라이언트(번역)가 갖는다.

## 실패 로그 — 요청마다 한 줄

| 필드 | 값 | 쓰임 |
|---|---|---|
| `event` | `http.request.failed` (고정) | 조회·알림의 기준 |
| `request_id` | body 와 같은 값 | 문의 → 로그 |
| `route` | 맞은 라우트 패턴 (`POST /orders`). 경로 값이 아니라 패턴 | 실패 위치 |
| `status` | 클라이언트가 받은 status. 응답을 이미 보낸 뒤의 실패면 표의 status 와 다르다 | |
| `error_reason` | 표의 reason | 무엇이 실패했나 |
| `error_class` | `rejected`·`canceled`·`unavailable`·`fault` (표의 status 로 정한다) | 알림 |
| `error_kind` | 원인 체인의 기반 시설 분류: `deadline_exceeded`·`canceled`·`network_timeout`·`network_error`·`other` | 같은 reason 안의 원인 구별 |
| `exception_type` | 오류의 언어 타입 이름. 문맥만 더하는 wrapper(Go 의 `fmt.Errorf`·`errors.Join`)는 벗기고, 여럿이면 쉼표로 잇는다 | 표에 없는 오류 추적 |

- 원인 문장(`err.Error()`, `e.getMessage()`)은 기본으로 남기지 않는다. driver·HTTP client 문구에는 SQL·연결 문자열·요청 값이 섞일 수 있다. OWASP Logging Cheat Sheet 는 session 식별 값, access token, 비밀번호, database connection string, 암호화 키, 민감한 개인정보를 로그에 직접 남기지 말라고 한다. 원인 문장이 꼭 필요하면 fault class 에만 마스킹을 거쳐 남기도록 프로젝트가 정한다.
- 실패 로그는 요청마다 하나다. 중간 계층은 감싸서 올리기만 한다. Uber Go 가이드의 "Handle Errors Once" 와 같은 원칙이다.
- `exception_type` 은 OTel `exception.type` 과 뜻이 같다. OTel 은 wrapper 가 분류에 쓸모없으면 "MAY use the type of the inner exception instead" 라고 한다. kind·type 은 값의 종류가 적다.
- OTel span 에는 5xx 와 응답 전에 끝난 요청에만 `error.type` 을 단다. server span 의 4xx 는 오류가 아니다. 값은 reason 을 쓸 수 있다 — HTTP span 규약이 허용하는 "component-specific error identifier" 다. Loki 는 OTLP 속성 이름의 점을 `_` 로 바꾸므로 `error.type` 은 `error_type` 이 된다. 로그 필드 이름을 `error_type` 으로 짓지 않는 이유다.
- level 은 이벤트를 정의할 때 정한다. 알림은 level 이 아니라 class·reason 별 건수로 건다. 이벤트 규칙은 `/observability:logging-application-convention`.

## 계약 테스트 — 표를 고정한다

| 테스트 | 막는 것 |
|---|---|
| 표 전체를 리터럴 목록과 비교 (행 순서·status·code·reason) | 모르게 바뀐 code(클라이언트)·reason(대시보드)·순서 |
| 순서 규칙: 이탈·deadline 행이 맨 위, 5xx 행이 4xx 행보다 위, fault 행이 unavailable 행보다 위, 프레임워크 행이 맨 아래 | 규칙을 어긴 순서 |
| 형식: code 정규식·63자, 한 code 는 한 status, 일반 code 는 그 status 에서만, 5xx 는 일반 code, reason 정규식·중복 없음 | 규칙을 어긴 행 |
| 모든 행 쌍: 앞 행 오류와 뒤 행 오류를 양쪽 순서로 묶어도 앞 행 | 행 순서 대신 오류 트리 순서를 따르는 분류 구현 |
| 행마다: 그대로·감싼·묶은 오류가 같은 행 (프레임워크 행은 바깥에 있을 때만) | 감싸면 빠지는 분류 |
| 완전성: 기능 모듈의 오류 정의를 소스에서 읽어 모두 표에 있는지, 문구가 겹치지 않는지, 타입 오류가 표의 오류로 이어지는지 확인. 하위 모듈까지 목록에 넣거나 제외 사유를 적는다 | 새 오류가 unclassified 500 으로 나감 |
| 응답·로그: 실제 요청으로 problem body, 로그 한 건, 원인 문장 없음. 응답이 시작된 뒤·클라이언트 이탈도 | 경계 구현의 누락 |
| 직접 로그 금지: 로그 모듈만 logging 라이브러리를 import | 이벤트 밖의 로그 |

고의 위반으로 테스트가 실제로 실패하는지 한 번 확인한다. 행 없는 오류 추가, 행 순서 교체, 5xx 고유 code, 원인 문장 로그가 각각 실패해야 한다.

## Anti-Patterns

| 실수 | 문제 | 해결 |
|---|---|---|
| handler 마다 오류→status 분기 | 매핑이 흩어져 서로 달라지고, 빠진 곳은 조용히 500 이 된다 | 경계의 표 하나 |
| 전역 enum 하나에 status·code·문구를 두고 도메인이 import | 도메인이 HTTP 를 알고, 문구 하나만 바꿔도 모든 서비스가 바뀐다 | 정의는 기능 쪽, status·code 는 경계 표 |
| 5xx 고유 code (`db_timeout`) | 내부 구조가 드러나고, 클라이언트는 어차피 재시도만 한다 | 일반 code, 구별은 reason 으로 |
| 오류 문구 비교로 분기 | 문구를 고치면 깨진다 | 오류 값·SQLSTATE·code |
| body 에 원인 문장 | SQL·경로·개인정보 노출 | problem body + code + request_id |
| 모든 type 을 `about:blank` 로 두고 code 로만 구별 | RFC 9457 클라이언트는 type 으로 유형을 가린다 | 고유 code 마다 type URI |
| 계층마다 로그 | 한 실패가 여러 줄이 되고 건수가 틀어진다 | 경계에서 한 번 |
| code 이름 변경·삭제 | 기존 클라이언트의 분기가 깨진다 | 추가만 |

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — 오류→status 변환이 경계 모듈 한 곳에만 있다. 예: 기능 모듈에서 HTTP status 상수와 웹 프레임워크 import 를 검색하면 0건이다
2. **[기능 검증]** — 계약 테스트 8종이 통과하고, 고의 위반 4종(행 없는 오류, 행 순서 교체, 5xx 고유 code, 원인 문장 로그)에서 각각 실패한다
3. **[안전성]** — 5xx 응답 body 가 `about:blank`·status 문구·status·일반 code·request_id 만 갖고, 요청 실패 로그에 원인 문장이 없다
4. **[운영]** — `error_reason="unclassified"` 건수와 처리되지 않은 예외·panic 기록에 알림이 걸려 있고 평소 값은 0 이다
5. **[일관성]** — 응답 형식은 [api-design](../api-design/SKILL.md), 로그 이벤트는 `/observability:logging-application-convention` 과 맞는다

## 참조 스킬

- [api-design](../api-design/SKILL.md) — RFC 9457 body 와 code 확장 멤버 · [hexagonal-clean-architecture](../hexagonal-clean-architecture/SKILL.md) — 도메인이 전송 계층을 모르는 구조 · [grpc](../grpc/SKILL.md) — gRPC status
- Go 구현은 go plugin 의 `go-error-handling` skill — sentinel, `errors.Is` 로 도는 표, slog 이벤트 패키지, 테스트 코드
- `/observability:logging-application-convention` — 로그 이벤트 카탈로그 · `/java:spring-patterns` — `@RestControllerAdvice` · `/rust:rust-error-handling` — axum `IntoResponse` 경계 · `/dx:negative-path-coverage` — 실패 경로 테스트 목록

## Sources / Verified

출처·인용·로컬 실측의 전문은 [2026-12-09 오류 카탈로그 검증 기록](https://github.com/ressKim-io/ress-claude-agents/blob/main/docs/audit/2026-12-09-error-catalog-verification.md) 에 있다. 다음 재검증은 2027-03.

- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) §3·§3.1.1·§3.1.3·§3.1.4·§3.2·§4·§4.2.1 — 검증일 2026-12-09 · ✅ verified · subagent
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) §15.5·§15.6 status 이름, §15.5.4, §15.6.5 · [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html) §4 — 검증일 2026-12-09 · ✅ verified (429 는 RFC 9110 에 없다) · subagent
- [AIP-193](https://google.aip.dev/193) — 검증일 2026-12-09 · ✅ verified (2024-10-18 개정) · subagent
- [gRPC status codes](https://grpc.io/docs/guides/status-codes/) — 검증일 2026-12-09 · ✅ verified · subagent
- [OTel error attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/error/) · [OTel exception attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/exception/) · [OTel HTTP spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) — 검증일 2026-12-09 · ✅ verified (`error.type`·`exception.type` 은 Stable, HTTP span 의 Status 절은 Development) · subagent
- [OWASP Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) · [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — 검증일 2026-12-09 · ✅ verified · subagent
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md) — 검증일 2026-12-09 · ✅ verified (Error Types·Handle Errors Once) · subagent
- [PostgreSQL 18 Appendix A](https://www.postgresql.org/docs/18/errcodes-appendix.html) · [nginx ngx_http_request.h](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_request.h) · [Loki OTLP 수집](https://grafana.com/docs/loki/latest/send-data/otel/) — 검증일 2026-12-09 · ✅ verified · subagent
- Go `http.StatusText` 문구 — 검증일 2026-12-09 · ✅ 로컬 실측 (go1.27.4) · Claude
