---
name: api-design
description: "REST API 설계 — URL 규칙, RFC 9457 Problem Details 에러 응답, 페이지네이션, 필터링·정렬, 버저닝. Use when 새 REST 엔드포인트와 에러·페이징·버전 정책을 설계하거나 기존 API 를 리뷰할 때."
---

# REST API Design Patterns

REST API 설계 원칙, RFC 9457 에러 처리, 페이지네이션, 버저닝

## Quick Reference (결정 트리)

```
API 설계 시작
    │
    ├─ URL 설계 ──────> 명사, 복수형, 케밥케이스
    │
    ├─ 에러 응답 ─────> RFC 9457 (Problem Details)
    │
    ├─ 페이지네이션
    │   ├─ 실시간/대용량 ──> Cursor 기반 (권장)
    │   └─ 페이지 이동 필요 ─> Offset 기반
    │
    └─ 버저닝 ────────> URL Path (/v1/)
```

---

## URL 설계 원칙

| 규칙 | Good | Bad |
|------|------|-----|
| 명사 사용 | `/orders` | `/createOrder` |
| 복수형 | `/users/123` | `/user/123` |
| 케밥케이스 | `/order-items` | `/orderItems` |
| 계층 관계 | `/users/123/orders` | `/orders?userId=123` |

### HTTP 메서드

| 메서드 | 용도 | 멱등성 |
|--------|------|--------|
| GET | 조회 | ✅ |
| POST | 생성 | ❌ |
| PUT | 전체 수정 | ✅ |
| PATCH | 부분 수정 | ✅ |
| DELETE | 삭제 | ✅ |

### 비-CRUD 액션

```
# Bad
POST /orders/123/cancel

# Good: 명사화
POST /orders/123/cancellation

# Good: 상태 변경
PATCH /orders/123 { "status": "cancelled" }
```

---

## CRITICAL: RFC 9457 에러 응답

**IMPORTANT**: 모든 API 에러는 RFC 9457 형식 사용 (`Content-Type: application/problem+json`)

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 400,
  "detail": "Your balance is $30, but requires $50.",
  "instance": "/accounts/123/transactions/456",
  "code": "insufficient_funds",
  "request_id": "6S4QK2Z3PL7XN2VJ5TQW7RRB3E",
  "balance": 30
}
```

| 필드 | 설명 |
|------|------|
| `type` | 에러 유형 URI (문서 링크). 유형의 주 식별자이고 `code` 와 1:1. 일반 code 면 `about:blank` — status 말고는 의미가 없다 |
| `title` | 에러 유형 요약. 발생마다 바꾸지 않는다 |
| `status` | HTTP 상태 코드 |
| `detail` | 이번 발생에 대한 사람용 설명. 예외 메시지·stack 을 넣지 않는다 |
| `instance` | 발생 리소스 URI |
| `code` (확장) | 클라이언트가 분기하는 기계용 code — type 의 짧은 이름. 추가만 하고, 5xx 는 status 의 일반 code |
| `request_id` (확장) | 응답 header·서버 로그와 같은 ID |
| 그 밖의 확장 | 클라이언트가 읽을 값 (`balance`) — detail 문장에서 꺼내 읽게 하지 않는다 |

- type: RFC 9457 §3.1.1 — "Consumers MUST use the "type" URI (after resolution, if necessary) as the problem type's primary identifier". 그래서 code 마다 type 을 하나 두어, 어느 쪽으로 분기해도 같게 한다.
- title: §3.1.3 — "SHOULD NOT change from occurrence to occurrence of the problem, except for localization". `about:blank` 면 status 문구를 쓴다(§4.2.1).
- 확장 멤버: RFC 9457 §3.2 — "Problem type definitions MAY extend the problem details object with additional members". 클라이언트는 모르는 확장을 "MUST ignore" 한다.
- detail: §3.1.4 — "ought to focus on helping the client correct the problem, rather than giving debugging information", "Consumers SHOULD NOT parse the "detail" member for information". 그래서 분기는 `code` 로, 값은 확장 멤버로 준다.
- code 체계, 경계의 분류 표, 5xx 일반 code 규칙은 [error-catalog](../error-catalog/SKILL.md).

### HTTP 상태 코드

```
2xx 성공: 200 OK, 201 Created, 204 No Content
4xx 클라이언트: 400 Bad Request, 401 Unauthorized, 403 Forbidden,
               404 Not Found, 409 Conflict, 413 Content Too Large,
               422 Unprocessable Content, 429 Too Many Requests (RFC 6585)
5xx 서버: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable,
          504 Gateway Timeout
```

### Spring Boot 구현

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.NOT_FOUND); // detail 에 ex.getMessage() 를 넣지 않는다
        problem.setType(URI.create("about:blank"));                  // Spring 7 은 기본값이 null 이라 두지 않으면 type 이 빠진다
        problem.setProperty("code", "not_found");                    // Jackson 이 최상위 멤버로 펼친다
        problem.setProperty("request_id", MDC.get("request_id"));    // 요청 filter 가 MDC 에 넣은 값
        return problem;
    }
}
```

`ResponseEntityExceptionHandler` 가 받는 Spring MVC 예외(405 등)는 위 handler 를 거치지 않는다. body 에 `code`·`request_id` 가 없고, `detail` 에 Spring 이 만든 문장(`Method 'DELETE' is not supported.`)이 들어간다(Spring 7.0.8 실측). 모든 예외를 한 표로 분류하는 advice 는 `/java:spring-error-handling` 에 있다.

### Go 구현

```go
type ProblemDetail struct {
    Type      string `json:"type,omitempty"`
    Title     string `json:"title"`
    Status    int    `json:"status"`
    Detail    string `json:"detail,omitempty"`
    Instance  string `json:"instance,omitempty"`
    Code      string `json:"code"`       // 확장 멤버
    RequestID string `json:"request_id"` // 확장 멤버
}
```

Echo v5 의 `ProblemDetailsHTTPErrorHandler(exposeError)` 는 true 면 일반 오류와 `*HTTPError` 가 감싼 오류의 문장을 `detail` 에 넣는다. `ProblemError` 에는 확장 필드가 없어 `code`·`request_id` 를 싣지 못하므로 `HTTPErrorHandler` 를 직접 두고 위 구조체를 쓴다 (`/go:go-error-handling`).

---

## 페이지네이션

### Offset vs Cursor

| | Offset | Cursor (권장) |
|---|--------|---------------|
| 용도 | 페이지 이동 | 실시간/대용량 |
| 성능 | 큰 offset 시 느림 | 일정한 성능 |
| 데이터 변경 | 중복/누락 가능 | 안정적 |

### Cursor 기반 (권장)

```
GET /users?cursor=eyJpZCI6MTIzfQ&limit=20
```

```json
{
  "data": [...],
  "pagination": {
    "limit": 20,
    "hasNext": true,
    "nextCursor": "eyJpZCI6MTQzfQ"
  }
}
```

### 기본값 및 제한

```java
@GetMapping("/users")
public Page<User> getUsers(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int limit) {
    int safeLimit = Math.min(limit, 100);  // 최대 100 (DoS 방지)
    return userService.findAll(PageRequest.of(page, safeLimit));
}
```

---

## 필터링 & 정렬

```
# 필터링
GET /users?status=active&role=admin
GET /products?price[gte]=100&price[lte]=500

# 정렬 (- 는 DESC)
GET /users?sort=-created_at,name

# 필드 선택
GET /users?fields=id,name,email
```

---

## 응답 구조

### 단일 리소스

```json
{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "createdAt": "2025-01-24T10:30:00Z",
  "links": {
    "self": "/users/123",
    "orders": "/users/123/orders"
  }
}
```

### 컬렉션

```json
{
  "data": [...],
  "meta": { "total": 150, "page": 1, "limit": 20 },
  "links": { "self": "/users?page=1", "next": "/users?page=2" }
}
```

### 날짜/시간 (ISO 8601 + UTC)

```
"createdAt": "2025-01-24T10:30:00Z"
"scheduledAt": "2025-01-24T10:30:00+09:00"
```

---

## 버저닝

**권장: URL Path**
```
GET /v1/users
GET /v2/users
```

### Breaking Change 기준

| Breaking (버전 업) | Non-Breaking |
|-------------------|--------------|
| 필드 삭제 | 필드 추가 |
| 필드 타입 변경 | 선택적 파라미터 추가 |
| 필수 파라미터 추가 | 에러 메시지 개선 |

---

## 보안

```
# 필수 헤더
Content-Type: application/json
Authorization: Bearer <token>

# 응답 헤더 — 서버가 만든 ID. 에러 body·로그의 request_id 와 같은 값
X-Request-ID: 6S4QK2Z3PL7XN2VJ5TQW7RRB3E

# Rate Limiting 헤더
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
```

클라이언트가 보낸 `X-Request-ID` 는 신뢰하는 프록시가 붙인 것만 이어 쓴다.

**IMPORTANT**: 프로덕션 에러 응답에서 숨길 것:
- 내부 스택트레이스
- DB 쿼리
- 서버 경로

---

## Anti-Patterns

| 실수 | 올바른 방법 |
|------|------------|
| `GET /getUsers` | `GET /users` |
| `POST /users/123/delete` | `DELETE /users/123` |
| 에러에 200 반환 | 적절한 4xx/5xx |
| 에러 형식 불일치 | RFC 9457 표준 |
| `detail` 에 예외 메시지 (`ex.getMessage()`) | 클라이언트용 detail 을 직접 쓰고, 분기는 `code` 로 |
| SELECT * 응답 | 필요한 필드만 |
| 버전 없이 배포 | `/v1/` 처음부터 |

---

## 체크리스트

### URL 설계
- [ ] 명사, 복수형, 소문자, 케밥케이스
- [ ] 버전 포함 (`/v1/`)

### 에러 처리
- [ ] RFC 9457 형식
- [ ] 적절한 HTTP 상태 코드
- [ ] 클라이언트 분기는 `code` 확장 멤버 (detail 파싱 금지), type 과 code 1:1
- [ ] 프로덕션에서 내부 정보 숨김 (detail 에 예외 메시지·stack 없음)

### 페이지네이션
- [ ] 기본값 (limit=20)
- [ ] 최대값 제한 (max=100)

### 보안
- [ ] Rate Limiting
- [ ] 입력 검증

---

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — 클라이언트가 받는 4xx·5xx 응답 body 는 모두 `application/problem+json` 이고 `type`·`title`·`status`·`code`·`request_id` 를 담는다. 같은 `code` 는 늘 같은 `type`·status 다. 목록 API 는 기본 limit 20, 최대 100 이다
2. **[안전성]** — `detail` 과 body 어디에도 예외 메시지·stack·SQL·내부 주소가 없고, 5xx 는 status 의 일반 code 만 쓴다
3. **[일관성]** — URL 은 복수형 명사·케밥케이스·`/v1/` 이다. code 체계와 분류 표는 [error-catalog](../error-catalog/SKILL.md), 구현은 `/go:go-error-handling`·`/java:spring-error-handling` 과 맞는다

## 참조 스킬

- [error-catalog](../error-catalog/SKILL.md) — code·reason 체계, 경계의 순서 있는 분류 표 · [contract-first](../contract-first/SKILL.md) — OpenAPI 계약을 먼저 · [consumer-driven-contracts](../consumer-driven-contracts/SKILL.md) — 소비자 계약 테스트 · [grpc](../grpc/SKILL.md) — gRPC status 와 오류 모델 · [msa-api-gateway-patterns](../msa-api-gateway-patterns/SKILL.md) — 게이트웨이의 버저닝·인가
- `/go:go-error-handling` — Go 경계 표와 problem body · `/go:go-gin` — Gin 오류 middleware · `/java:spring-error-handling` — Spring 경계 표와 problem body · `/observability:logging-application-convention` — request_id 를 담는 실패 로그

---

## Sources / Verified

에러 응답 절의 출처·인용은 [2026-12-09 오류 카탈로그 검증 기록](https://github.com/ressKim-io/ress-claude-agents/blob/main/docs/audit/2026-12-09-error-catalog-verification.md) 에 있다.

- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) §3·§3.1.1·§3.1.3·§3.1.4·§3.2·§4.2.1 · [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) §15.5·§15.6 · [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html) §4 — 검증일 2026-12-09 · ✅ verified · subagent
- [Spring ProblemDetail](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ProblemDetail.html) · [Spring Error Responses](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html) — 검증일 2026-12-09 · ✅ verified (예시는 Spring Framework 7.0.8 로 컴파일) · subagent·Claude
- Echo v5.4.7 `rfc9457.go` — 검증일 2026-12-09 · ✅ 로컬 실측 (module cache 소스) · Claude
