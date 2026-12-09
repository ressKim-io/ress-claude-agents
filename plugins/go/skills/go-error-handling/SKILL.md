---
name: go-error-handling
description: "Go 오류 처리 — sentinel·타입 오류 정의, 저장 계층 변환과 %w, HTTP 경계의 순서 있는 오류 표와 errors.Is 분류, RFC 9457 응답, slog 이벤트 패키지, 표 누락·순서·직접 로그를 막는 테스트. Use when Go 서비스의 오류를 정의·변환하거나 HTTP 오류 응답과 실패 로그를 만들거나 리뷰할 때."
---

# Go Error Handling — sentinel, 경계의 표, 이벤트 로그

`/architecture:error-catalog` 의 Go 구현이다. 기능 패키지는 `errors.New` sentinel 과 그것을 `Unwrap` 하는 타입 오류를 정의한다. 저장 계층은 driver 오류를 처음 받는 곳에서 sentinel 로 바꾼다. HTTP 패키지의 순서 있는 표 하나가 `errors.Is` 로 status·code·reason 을 정하고, 응답은 RFC 9457 body 다. 로그는 `log/slog` 를 import 하는 유일한 패키지의 이벤트 메서드로만 남긴다. 코드는 Go 1.26+ (`errors.AsType`) 기준이고, scratch module 에서 `go vet`·`go test -race` 를 통과한 파일에서 잘라 왔다.

## Quick Reference (결정 트리)

```
오류를 만든다
├── 호출자가 분기 + 고정 문구 ──> 패키지 변수 errors.New("order: not found")
├── 호출자가 분기 + 값이 필요 ──> 타입 오류. Unwrap() 이 sentinel 을 돌려준다
├── 분기 없음 ──────────────────> errors.New("...") · fmt.Errorf("... %d", v)
├── 하위 오류를 올린다 ─────────> fmt.Errorf("find order %d: %w", id, err)
└── driver·library 오류 ────────> 처음 받는 곳에서 fmt.Errorf("%w: find order: %w", ErrX, err)

경계 (handler 밖 한 곳)
├── 요청 context 취소 ──> errClientGone 을 붙인다 (499, body 없음)
├── classify(err) ──────> 표를 위에서부터 errors.Is, 처음 맞는 행
├── 응답 전 ────────────> application/problem+json {type, title, status, code, request_id}
├── 응답 후 ────────────> 로그만 남긴다. status 는 이미 보낸 값
└── 로그 ───────────────> logevent 의 RequestFailed 한 번 (원인 문장 없음)
```

## 기능 패키지 — sentinel 과 타입 오류

```go
// Package order 는 주문 규칙과 호출자가 분기할 오류를 정의한다. net/http 를 import 하지 않는다.
package order

var (
	ErrNotFound           = errors.New("order: not found")
	ErrNotOwner           = errors.New("order: not owner")
	ErrAlreadyPaid        = errors.New("order: already paid")
	ErrInvalidInput       = errors.New("order: invalid input")
	ErrStorageUnavailable = errors.New("order: storage unavailable")
	ErrInvalidStoredState = errors.New("order: invalid stored state")
)

// ValidationError 는 고칠 필드를 알려 준다. Unwrap 이 ErrInvalidInput 을 돌려주므로
// 경계는 sentinel 로 분류하고, handler 는 errors.AsType 으로 Field 를 읽는다.
type ValidationError struct{ Field string }

func (e *ValidationError) Error() string { return "order: invalid " + e.Field }
func (e *ValidationError) Unwrap() error { return ErrInvalidInput }
```

| 규칙 | 근거 |
|---|---|
| 분기 필요 + 고정 문구 → 패키지 변수 `errors.New`, 분기 필요 + 동적 → 타입 오류, 분기 없음 → `errors.New`(고정)·`fmt.Errorf`(동적) | Uber Go Style Guide §Error Types 의 4칸 표 |
| 하위 오류는 `%w` 로 감싸 올린다. 문맥은 짧게 — `"find order: %w"`, `failed to` 없이 | Uber §Error Wrapping: "failed to" 는 쌓이기만 한다 |
| 문구는 `패키지: 내용`. 소문자로 시작하고 마침표 없이 | Code Review Comments §Error Strings. 표준 `sql.ErrNoRows` 도 "sql: no rows in result set" |
| sentinel 은 `errors.New("<패키지>: literal")` 로만, 타입 오류는 `Unwrap() error` 로 sentinel 을 돌려준다 | 완전성 테스트가 문구로 표의 행을 찾고, Unwrap 없는 타입 오류를 막는다 |

`errors.AsType[E error](err error) (E, bool)` 는 Go 1.26 에 들어왔다("a generic version of As. It is type-safe, faster"). 1.25 이하는 `var v *order.ValidationError` 를 선언하고 `errors.As(err, &v)` 를 쓴다.

## 저장 계층 — 처음 받는 곳에서 바꾼다

```go
func (s *Orders) Find(ctx context.Context, id int64) (order.Order, error) {
	var o order.Order
	var status string
	err := s.db.QueryRowContext(ctx, `SELECT id, owner_id, status FROM orders WHERE id = $1`, id).
		Scan(&o.ID, &o.Owner, &status)
	switch {
	case errors.Is(err, sql.ErrNoRows):
		return order.Order{}, order.ErrNotFound
	case connectionFailure(err):
		return order.Order{}, fmt.Errorf("%w: find order: %w", order.ErrStorageUnavailable, err)
	case err != nil: // SQL·권한·scan 오류는 버그다. 감싸기만 하면 경계에서 unclassified 500 이 된다
		return order.Order{}, fmt.Errorf("find order: %w", err)
	}
	if o.Status, err = order.ParseStatus(status); err != nil {
		return order.Order{}, fmt.Errorf("%w: order %d: %w", order.ErrInvalidStoredState, id, err)
	}
	return o, nil
}

// connectionFailure 는 연결을 맺지 못했거나 끊긴 오류다. 재시도로 나을 수 있는 이것만 503 이다.
// 요청 취소·deadline 은 바꾸지 않는다. 경계의 표가 context 오류를 먼저 찾는다.
func connectionFailure(err error) bool {
	_, netErr := errors.AsType[*net.OpError](err)
	return netErr || errors.Is(err, driver.ErrBadConn)
}
```

- `%w` 여러 개와 `errors.Join` 은 Go 1.20 부터다. `Errorf` 는 "an error that unwraps to the list of all arguments to %w" 를 돌려준다.
- `errors.Is`·`As` 는 오류 자신, 그리고 `Unwrap() error`·`Unwrap() []error` 로 얻는 트리를 depth-first 로 본다. sentinel 과 driver 오류가 한 오류 안에 있어도 둘 다 찾으므로, 어느 쪽이 이기는지는 표의 행 순서가 정한다.
- 연결 실패를 `net.Error` 로 묻지 않는다. `syscall.Errno` 도 `net.Error` 를 구현해서 `ENOENT` 같은 파일 오류까지 잡힌다.
- pgx 의 제약 위반은 `errors.AsType[*pgconn.PgError](err)` 로 꺼낸 `Code`(SQLSTATE)로 판단한다. `"23505"`(unique_violation) → `ErrAlreadyExists`. `PgError.Error()` 문구(`Severity + ": " + Message + " (SQLSTATE " + Code + ")"`)는 비교하지 않는다.
- `order.ParseStatus` 는 column 에서 읽은 문자열이 정의된 상태인지 검사한다. Go 의 타입·상수는 저장된 값을 제한하지 않는다.
- `connectionFailure` 는 단위 테스트로 확인했고, `Find` 는 실제 PostgreSQL 에서 실행하지 않았다.

## HTTP 경계 — 순서 있는 표

```go
// statusClientClosedRequest 는 nginx 의 비표준 code 다. 떠난 클라이언트는 이 응답을 받지 못한다.
const statusClientClosedRequest = 499

// errClientGone 은 요청 context 가 취소됐을 때 경계가 붙인다. 오류 안의 context.Canceled 만으로는
// 클라이언트가 떠났는지 알 수 없다. errgroup 같은 내부 취소도 같은 오류를 낸다.
var errClientGone = errors.New("httpapi: client gone")

// errorCatalog 는 순서가 있다. 처음 맞는 행이 status·code·reason 을 함께 정한다.
var errorCatalog = []errorEntry{
	{errClientGone, statusClientClosedRequest, "client_error", "httpapi.client_gone"},
	{context.DeadlineExceeded, http.StatusGatewayTimeout, "gateway_timeout", "context.deadline_exceeded"},
	{order.ErrInvalidStoredState, http.StatusInternalServerError, "internal_server_error", "order.invalid_stored_state"},
	{order.ErrStorageUnavailable, http.StatusServiceUnavailable, "service_unavailable", "order.storage_unavailable"},
	{order.ErrInvalidInput, http.StatusBadRequest, "invalid_input", "order.invalid_input"},
	{order.ErrNotFound, http.StatusNotFound, "not_found", "order.not_found"},
	{order.ErrNotOwner, http.StatusNotFound, "not_found", "order.not_owner"}, // 없는 주문과 같은 응답
	{order.ErrAlreadyPaid, http.StatusConflict, "order_already_paid", "order.already_paid"},
	{errInvalidBody, http.StatusBadRequest, "invalid_input", "httpapi.invalid_body"},
	{errRequestTooLarge, http.StatusRequestEntityTooLarge, "content_too_large", "httpapi.request_too_large"},
	{nil, 0, "", "httpapi.framework_error"},
}

var unclassified = errorEntry{status: http.StatusInternalServerError, code: "internal_server_error", reason: "unclassified"}

// statusCoder 는 Echo *HTTPError 처럼 상태를 가진 프레임워크 오류다.
type statusCoder interface{ StatusCode() int }

func classify(err error) errorEntry {
	for _, row := range errorCatalog {
		if row.target != nil {
			if errors.Is(err, row.target) {
				return row
			}
			continue
		}
		// 프레임워크 오류는 감싸이지 않고 바로 온다. 바깥 오류만 보므로 의존 서비스 client 오류가
		// StatusCode 를 가져도 그 status 가 클라이언트에 새지 않고 unclassified 로 드러난다.
		if sc, ok := err.(statusCoder); ok {
			if s := sc.StatusCode(); s >= 400 && s <= 599 {
				return errorEntry{status: s, code: genericCode(s), reason: row.reason}
			}
		}
	}
	return unclassified
}
```

- `errorEntry` 는 `{target error; status int; code, reason string}` 이다. `target` 이 nil 인 행이 프레임워크 행이다.
- `statusNames` 는 status 마다 일반 code 와 RFC 9110 문구(`{"content_too_large", "Content Too Large"}`)를 담은 리터럴 map 이다. `genericCode`·`statusTitle` 이 이 map 을 읽는다. `http.StatusText` 로 만들면 413 은 "Request Entity Too Large", 422 는 "Unprocessable Entity" 가 나온다.
- `problemType(row)` 은 일반 code 면 `about:blank`, 아니면 `problemTypeBase + code` 다. type 과 code 가 1:1 이 된다.
- `errorClass(status)`: 499 → `canceled`, 나머지 4xx → `rejected`, 502·503·504 → `unavailable`, 그 밖 → `fault`.
- `errorKind(err)`: `context.DeadlineExceeded` → `deadline_exceeded`, `context.Canceled` → `canceled`, `*net.OpError` 는 `Timeout()` 에 따라 `network_timeout`·`network_error`, 그 밖 → `other`.
- library 의 타입 오류도 처음 받는 곳에서 sentinel 로 바꾼다. 표에 타입 행을 늘리지 않는다:

```go
func decodeJSON(r *http.Request, dst any) error {
	err := json.NewDecoder(r.Body).Decode(dst)
	if _, tooLarge := errors.AsType[*http.MaxBytesError](err); tooLarge {
		return fmt.Errorf("%w: %w", errRequestTooLarge, err)
	}
	if err != nil {
		return fmt.Errorf("%w: %w", errInvalidBody, err)
	}
	return nil
}
```

## 응답 쓰기 — net/http 와 프레임워크

```go
// handle 은 fn 의 오류를 분류된 응답 하나와 실패 로그 하나로 바꾼다.
func (a *API) handle(fn apiFunc) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		r.Body = http.MaxBytesReader(w, r.Body, maxBodyBytes) // 원래 writer 라야 한도를 넘을 때 연결을 닫는다
		tw := &trackingWriter{ResponseWriter: w}
		if err := fn(tw, r); err != nil {
			a.fail(tw, r, err)
		}
	})
}

func (a *API) fail(w *trackingWriter, r *http.Request, err error) {
	if errors.Is(r.Context().Err(), context.Canceled) {
		err = fmt.Errorf("%w: %w", errClientGone, err)
	}
	row := classify(err)
	id := requestID(r.Context())
	sent := row.status
	if w.status != 0 {
		sent = w.status // 응답이 이미 나갔다. 로그에는 클라이언트가 받은 status 를 남긴다
	}
	a.log.RequestFailed(r.Context(), id, r.Pattern, sent, row.reason, errorClass(row.status), errorKind(err), err)
	if w.status != 0 {
		return // body 를 더 쓰면 응답이 깨진다
	}
	h := w.Header()
	h.Del("Content-Length") // handler 가 다른 body 를 위해 둔 값이다
	h.Set("Content-Type", "application/problem+json")
	h.Set("X-Content-Type-Options", "nosniff")
	w.WriteHeader(row.status)
	if row.status == statusClientClosedRequest {
		return // 받을 클라이언트가 없다. status 는 바깥 middleware 의 기록용이다
	}
	body := problem{problemType(row), statusTitle(row.status), row.status, row.code, id}
	if werr := json.NewEncoder(w).Encode(body); werr != nil {
		a.log.ResponseWriteFailed(r.Context(), id, werr)
	}
}
```

- `problem` 은 `type`·`title`·`status`·`code`·`request_id` 다섯 필드의 구조체다. `code`·`request_id` 는 RFC 9457 확장 멤버다.
- `trackingWriter` 는 handler 가 보낸 status 를 기억한다(1xx 는 빼고). `FlushError`·`Hijack` 은 보낸 것을 기록한 뒤 원래 writer 로 넘긴다. `Unwrap` 만 두면 `http.NewResponseController` 가 이 writer 를 건너뛰어, Flush 로 200 이 나간 뒤에도 JSON 을 덧붙인다(실측). `w.(http.Flusher)` 같은 type assertion 은 false 이므로 handler 는 `ResponseController` 를 쓴다.
- route 는 `r.Pattern`(Go 1.23+, 맞은 `ServeMux` 패턴)이다. request ID 는 가장 바깥 middleware 가 `crypto/rand.Text()`(Go 1.24+)로 만들고 `X-Request-ID` header·body·로그에 같은 값을 쓴다:

```go
type requestIDKey struct{}

// withRequestID 는 응답 body·header·로그가 함께 쓰는 ID 를 요청마다 만든다.
func withRequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id := rand.Text()
		w.Header().Set("X-Request-ID", id)
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), requestIDKey{}, id)))
	})
}

func requestID(ctx context.Context) string {
	id, _ := ctx.Value(requestIDKey{}).(string)
	return id
}

// Routes 는 handler 를 연결한다. 맞는 라우트가 없으면 ServeMux 가 text/plain 404·405 로 직접 답한다.
func (a *API) Routes() http.Handler {
	mux := http.NewServeMux()
	mux.Handle("POST /orders", a.handle(a.createOrder))
	return withRequestID(mux)
}
```

| | 오류가 경계로 오는 길 | 응답을 이미 보냈는지 | 프레임워크 자체 오류 |
|---|---|---|---|
| net/http | handler 가 error 를 돌려주는 adapter (`handle`) | `trackingWriter.status` | `ServeMux` 가 text/plain 404·405 로 직접 답한다. 클라이언트는 status 로 처리한다 |
| Echo v5 | `e.HTTPErrorHandler = func(c *echo.Context, err error)` | `echo.UnwrapResponse(c.Response())` 의 `Committed` | 라우트 없음·메서드 불가·바인딩 실패가 `StatusCode()` 를 가진 오류로 바로 온다 → 프레임워크 행. handler 가 감싸서 반환하면 unclassified 500 |
| Gin | handler 는 `_ = c.Error(err)` 후 return, middleware 는 `c.Next()` 뒤 `c.Errors.Last()` | `c.Writer.Written()` | 기본은 text/plain. `r.NoRoute`·`r.NoMethod`(+ `HandleMethodNotAllowed = true`)에서 `c.Error` 에 `StatusCode()` 오류나 행이 있는 sentinel 을 넘긴다 |

- Gin 바인딩은 `ShouldBind*` 를 쓴다. `Bind*`·`MustBindWith` 는 `AbortWithError` 로 400 상태 줄을 먼저 써서 middleware 는 로그만 남길 수 있다(실측: body 없는 400).
- Echo 의 `ProblemDetailsHTTPErrorHandler(exposeError bool)` 는 true 면 일반 오류의 문장과 `*HTTPError` 가 감싼 오류의 문장(binder 의 `ErrBadRequest.Wrap(err)`)을 `Detail` 에 넣는다. `ProblemError` 에는 확장 필드가 없어 `code` 를 실을 수 없으므로 `HTTPErrorHandler` 를 직접 둔다. 이 handler 는 "does not log errors" 다.
- Echo 는 `c.Logger()` 와 `Echo.Logger` 필드로 `*slog.Logger` 를 준다. import 없이 로그를 남기는 길이므로 guard 테스트가 `.Logger` selector 를 막는다.

## 실패 로그 — slog 이벤트 패키지

```go
// Package logevent 만 log/slog 를 import 한다. 이벤트마다 이름·level·고정 문구가 있고,
// 이벤트별 메서드의 인자가 그 이벤트의 필수 필드다.
package logevent

type event struct {
	name    string // 소문자·점 구분, 값을 넣지 않는다
	level   slog.Level
	message string // 고정 문구, 형식 문자열 금지
}

var events []event // 정의한 모든 이벤트. 형식 테스트가 돈다

func define(name string, level slog.Level, message string) event {
	e := event{name, level, message}
	events = append(events, e)
	return e
}

var (
	requestFailed       = define("http.request.failed", slog.LevelWarn, "request failed")
	responseWriteFailed = define("http.response.write_failed", slog.LevelError, "write error response")
	serverListening     = define("http.server.listening", slog.LevelInfo, "HTTP listening")
	serverError         = define("http.server.error", slog.LevelError, "") // 문구는 net/http 가 쓴다
	serverStopped       = define("http.server.stopped", slog.LevelError, "HTTP server stopped")
)

func (lg *Logger) emit(ctx context.Context, e event, attrs ...slog.Attr) {
	lg.l.LogAttrs(ctx, e.level, e.message, append([]slog.Attr{slog.String(keyEvent, e.name)}, attrs...)...)
}

// RequestFailed 는 분류된 실패 하나를 남긴다. err 는 타입 이름만 남긴다.
// driver·프레임워크 문구에는 자격 증명·SQL·요청 값이 섞일 수 있다.
func (lg *Logger) RequestFailed(ctx context.Context, requestID, route string, status int, reason, class, kind string, err error) {
	lg.emit(ctx, requestFailed,
		slog.String(keyRequestID, requestID), slog.String(keyRoute, route), slog.Int(keyStatus, status),
		slog.String(keyErrorReason, reason), slog.String(keyErrorClass, class),
		slog.String(keyErrorKind, kind), slog.String(keyExceptionType, exceptionTypes(err)))
}

// exceptionTypes 는 err 의 타입 이름이다. fmt.Errorf·errors.Join 이 만든 wrapper 는 분류에 쓸모가 없어
// 벗기고, 감싼 오류가 여럿이면 쉼표로 잇는다. 다른 타입은 Unwrap 이 있어도 그 자리에서 멈춘다.
func exceptionTypes(err error) string {
	var types []string
	var walk func(error)
	walk = func(e error) {
		if standardWrapper(e) {
			if multi, ok := e.(interface{ Unwrap() []error }); ok {
				for _, inner := range multi.Unwrap() {
					walk(inner)
				}
				return
			}
			if inner := errors.Unwrap(e); inner != nil {
				walk(inner)
				return
			}
		}
		if t := fmt.Sprintf("%T", e); !slices.Contains(types, t) {
			types = append(types, t)
		}
	}
	if err != nil {
		walk(err)
	}
	return strings.Join(types, ",")
}

// standardWrapper 는 fmt·errors 패키지가 만든 오류인지 본다. errors.New 값은 Unwrap 이 없어 그대로 남는다.
func standardWrapper(e error) bool {
	t := reflect.TypeOf(e)
	if t.Kind() == reflect.Pointer {
		t = t.Elem()
	}
	return t.PkgPath() == "fmt" || t.PkgPath() == "errors"
}
```

- `Logger` 는 `*slog.Logger` 하나를 감싼 구조체다. 필수 필드는 메서드 인자라 빠뜨리면 컴파일되지 않는다. key 는 상수(`keyEvent = "event"`, `keyExceptionType = "exception_type"` 등)이고 문구는 고정이다.
- `exceptionTypes` 는 `fmt.Errorf("%w: find: %w", sentinel, dialErr)` 에 `*errors.errorString,*net.OpError` 를, `*order.ValidationError` 를 감싼 오류에 `*order.ValidationError` 를 돌려준다. OTel 도 `exception.type`·`error.type` 에서 wrapper 가 분류에 쓸모없으면 안쪽 타입을 쓸 수 있다고 하고, "in Go, errors created with `fmt.Errorf` using `%w` MAY be unwrapped" 라고 예를 든다.
- `http.Server{ErrorLog: lg.ServerErrorLog()}` 로 net/http 의 기록에도 이벤트 이름을 단다(`slog.NewLogLogger(handler.WithAttrs(event), slog.LevelError)`). handler 가 panic 하면 net/http 가 recover 해 "logs a stack trace to the server error log" 하고 연결을 닫는다(HTTP/2 는 stream 을 끊는다). stack 의 파일 경로는 빌드한 machine 의 절대 경로라 배포 binary 는 `go build -trimpath` 로 만든다(실측: module 경로만 남는다). 이 기록은 `http.server.error` 이벤트로만 남으므로 그 건수에도 알림을 건다. 업무 실패에 panic 을 쓰지 않는다.
- `ServerStopped` 는 오류 문장을 남기는 유일한 이벤트다. 요청 값이 아니라 설정·OS 에서 온 오류(`bind: address already in use`)다.
- golangci-lint 를 쓰면 sloglint 의 `static-msg`·`no-raw-keys`·`key-naming-case: snake` 로 문구·key 규칙을 보탤 수 있다. 도구 도입은 따로 정한다.

## 테스트 — 표를 계약으로

| 테스트 | 방법 | 고의 위반 → 실패 확인 |
|---|---|---|
| `TestCatalogMatchesContract` | 표를 리터럴 `[]errorEntry` 와 행마다 `==` 로 비교한다. sentinel 은 문구가 아니라 값으로 비교된다 | 행 순서 교체, 프레임워크 행 삭제 |
| `TestCatalogOrderRules` | 이탈·deadline 행이 맨 위, 5xx 행이 4xx 행보다 위, fault 행이 unavailable 행보다 위, 프레임워크 행이 맨 아래 | 500·503 교체, 4xx 행을 5xx 위로 |
| `TestCatalogFormats` | code `^[a-z][a-z0-9_]+[a-z0-9]$`·63자, 같은 code 는 같은 status, 일반 code 는 그 status 에서만, 5xx 는 `genericCode`, reason 형식·중복 | 5xx 고유 code, 64자 code, reason 중복 |
| `TestCatalogPrecedence` | 모든 행 쌍을 `errors.Join` 양쪽 순서와 `%w` 두 개로 묶어도 앞 행 | 행 순서 대신 오류 트리 순서로 찾는 `classify` |
| `TestClassifyEachRow`·`TestClassifyUnknown` | 행마다 그대로·`%w`·`Join`. 프레임워크 오류는 바깥에 있을 때만 맞고, 감싼 의존 서비스 status 는 unclassified | 프레임워크 행을 트리 전체에서 찾기 |
| `TestCatalogCoversSentinels` | `go/parser` 로 `internal` 아래를 하위 패키지까지 돈다. 오류 변수는 `errors.New("<패키지>: literal")`·문구 중복 없음·표에 행, 타입 오류는 `Unwrap` | 행 없는 sentinel·`ErrorX` 이름, `fmt.Errorf` sentinel, 문구 중복, Unwrap 없는 타입, 목록에 없는 하위 패키지 |
| `TestFailWritesBodyAndOneLog`·`TestClientGone` | `httptest` + `slog.NewJSONHandler(&buf, nil)`: problem body 다섯 필드, header, 로그 한 건, 원인 문장 없음. 요청 context 취소만 499 | `err.Error()` 로그, `Content-Length` 남김, 오류 안의 취소로 판단 |
| `TestFailAfterResponseStarted`·`TestFailAfterFlush` | 응답을 쓴 뒤·Flush 뒤의 오류: body 그대로, 로그 status 는 보낸 값 | `status` 검사 삭제, `FlushError` 삭제 |
| `TestOnlyLogeventLogs` | 비테스트 파일의 import 에 `log`·`log/slog`·zap·zerolog·logrus 가 없다(logevent·main 패키지 제외). `.Logger` selector 도 없다 | slog import, `.Logger()` 호출, `.Logger` 필드 |

- 그 밖에 `TestErrorKind`(파일 오류는 `other`), `TestConnectionFailure`(`ENOENT`·scan 오류는 503 아님), `TestExceptionTypes`, `TestEventNames` 가 있다. 고의 위반 33종이 모두 해당 테스트에서 실패했다.
- 완전성 테스트는 `parser.ParseFile` 로 파일마다 읽는다. `parser.ParseDir` 는 build tag 를 보지 않아 deprecated 다. 검사 목록은 `sentinelPackages = []string{"order", "httpapi"}` 처럼 명시하고, 나머지 패키지는 하위 패키지까지 `sentinelSkipped` 에 제외 사유를 적는다.
- import 검사가 놓치는 것: logevent 가 돌려준 `*log.Logger` 를 다른 곳에서 쓰는 것, `fmt.Fprint(os.Stderr, …)`, library 에 logger 를 넘기는 것. 이런 연결은 main 에만 두고 리뷰로 지킨다.

## Anti-Patterns

| 실수 | 문제 | 해결 |
|---|---|---|
| handler 마다 `if errors.Is(...) { c.JSON(404, ...) }` | 매핑이 흩어지고 5xx 문구가 서로 달라진다 | 경계의 표 하나 |
| `c.JSON(400, gin.H{"error": err.Error()})` | binding·driver 문구가 그대로 나간다 | problem body + code, 원인은 로그의 type·kind |
| `err.Error() == "..."`, `strings.Contains(err.Error(), ...)` | 문구를 고치면 깨진다 | `errors.Is`·`errors.AsType`·SQLSTATE |
| 오류 타입에 HTTP status (`AppError{Status: 404}`) | 기능 패키지가 net/http 를 안다 | 경계의 표 |
| 로그를 남기고 오류도 반환 | 한 실패가 여러 줄이 된다 | 경계에서 한 번 (Uber "Handle Errors Once") |
| 모든 driver 오류를 503 sentinel 로 | SQL·scan 버그가 재시도 가능한 장애로 보인다 | 연결 실패만 sentinel, 나머지는 감싸기만 |
| 오류 안의 `context.Canceled` 로 클라이언트 이탈 판단 | 내부 취소가 실제 실패를 가린다 | `r.Context().Err()` |
| 업무 실패에 panic | 경계 표를 건너뛰고 연결이 끊긴다 | error 반환 |

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — `go test ./...` 에서 위 표의 테스트가 모두 통과한다
2. **[기능 검증]** — 고의 위반(행 없는 sentinel, 행 순서 교체, 5xx 고유 code, 기능 패키지의 `log/slog` import, 응답 시작 검사 삭제, 원인 문장 로그)마다 해당 테스트가 실패하는 것을 한 번 확인했다
3. **[안전성]** — 기능 패키지에서 `rg -n '"net/http"'` 결과가 0건이고, 경계 패키지의 비테스트 파일에서 `rg -n 'err\.Error\(\)'` 결과가 0건이다
4. **[일관성]** — `gofmt -l .`·`go vet ./...` 결과가 0건이다. code·reason 형식은 `/architecture:error-catalog`, 이벤트 규칙은 `/observability:logging-application-convention`, body 는 `/architecture:api-design` 과 맞는다

## 참조 스킬

- [effective-go](../effective-go/SKILL.md) — errors are values, wrapping 기초 · [go-microservice](../go-microservice/SKILL.md) — handler·service·repository 계층 · [go-gin](../go-gin/SKILL.md) — Gin handler · [go-database](../go-database/SKILL.md) — 저장 계층 · [go-testing](../go-testing/SKILL.md) — table-driven 테스트
- `/architecture:error-catalog` — 언어와 무관한 규칙(세 이름, 행 순서, class, 계약 테스트) · `/architecture:api-design` — RFC 9457 body · `/observability:logging-application-convention` — 로그 이벤트 카탈로그

## Sources / Verified

출처·인용·로컬 실측의 전문은 [2026-12-09 오류 카탈로그 검증 기록](https://github.com/ressKim-io/ress-claude-agents/blob/main/docs/audit/2026-12-09-error-catalog-verification.md) 에 있다. 기준은 Go stable 1.27.5(2026-12-09 조회)이고 로컬 실측은 go1.27.4 다. 다음 재검증은 2027-03.

- [Go 1.20 release notes](https://go.dev/doc/go1.20) · [Go 1.26 release notes](https://go.dev/doc/go1.26) · [Go downloads](https://go.dev/dl/) — 검증일 2026-12-09 · ✅ verified · subagent
- [errors](https://pkg.go.dev/errors) · [net/http](https://pkg.go.dev/net/http) · [log/slog](https://pkg.go.dev/log/slog) · [go/parser](https://pkg.go.dev/go/parser) · [crypto/rand](https://pkg.go.dev/crypto/rand) — 검증일 2026-12-09 · ✅ 로컬 실측 (`go doc`·소스, 도입 버전은 `$GOROOT/api`) · Claude
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md) · [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) — 검증일 2026-12-09 · ✅ verified · subagent
- [OTel error attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/error/) · [OTel exception attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/exception/) — 검증일 2026-12-09 · ✅ verified (Stable) · subagent
- [Echo v5.4.7](https://github.com/labstack/echo/tree/v5.4.7) · [Gin v1.12.0](https://github.com/gin-gonic/gin/tree/v1.12.0) · [pgx v5.13.0 pgconn](https://github.com/jackc/pgx/blob/v5.13.0/pgconn/errors.go) — 검증일 2026-12-09 · ✅ 로컬 실측 (module cache 소스, Echo·Gin 은 scratch adapter 실행) · Claude
- [PostgreSQL 18 Appendix A](https://www.postgresql.org/docs/18/errcodes-appendix.html) — 검증일 2026-12-09 · ✅ verified · subagent
- [sloglint](https://github.com/go-simpler/sloglint) — 검증일 2026-12-09 · ✅ verified (README 만, 실행 안 함) · subagent
