---
name: go-gin
description: "Gin 웹 프레임워크 — engine·middleware 순서, c.Error 로 넘긴 오류를 RFC 9457 응답과 실패 로그 한 줄로 바꾸는 middleware, panic·404·405·인증 실패·body 크기 제한, ShouldBind 바인딩, goroutine 과 context. Use when Gin 으로 Go HTTP API 의 핸들러·라우팅·미들웨어를 작성하거나 요청 바인딩·오류 응답을 구성할 때."
---

# Gin Framework Patterns

handler 는 성공 응답만 쓰고, 실패는 `c.Error(err)` 로 넘긴 뒤 return 한다. middleware 하나가 `/go:go-error-handling` 의 순서 있는 표로 status·code·reason 을 정해 RFC 9457 응답 하나와 실패 로그 한 줄을 만든다. 404·405·panic·인증 실패·body 크기 초과도 같은 길로 간다. 예제는 Gin v1.12.0 모듈에서 컴파일하고 테스트한 코드다.

## Quick Reference

```
Gin 서버 구성
    │
    ├─ engine ─────> gin.New() + HandleMethodNotAllowed (gin.Default() 의 Logger·Recovery 는 text 를 쓴다)
    ├─ client IP ──> SetTrustedProxies(앞단 proxy CIDR, 없으면 nil) + RemoteIPHeaders 는 앞단이 쓰는 header 하나
    ├─ middleware ─> request ID → problemErrors → recovery → 그룹별 인증 (바깥부터)
    ├─ handler ────> 성공은 c.JSON, 실패는 _ = c.Error(err) 후 return
    ├─ 바인딩 ─────> ShouldBindJSON + binding tag → sentinel (Bind* 는 400 상태 줄을 먼저 쓴다)
    ├─ body 크기 ──> Gin 앞의 net/http handler 에서 http.MaxBytesReader
    └─ context ────> 서비스에는 c.Request.Context(), goroutine 에는 c.Copy()
```

## Router — engine 과 middleware 순서

```go
// Routes 는 gin.New() 로 시작한다. gin.Default() 의 Logger·Recovery 는 text 를 stdout·stderr 에 쓴다.
// trustedProxies 는 앞단 proxy(load balancer 등)의 IP·CIDR 이다. 앞단이 없으면 nil 이다.
func (a *API) Routes(trustedProxies []string) (http.Handler, error) {
	r, err := newEngine(trustedProxies)
	if err != nil {
		return nil, err
	}
	r.HandleMethodNotAllowed = true // 끄면 메서드만 틀린 요청도 404 가 된다
	// problemErrors 가 recovery 바깥에 있어야 panic 을 바꾼 오류를 c.Next() 뒤에 본다.
	r.Use(withRequestID, a.problemErrors, gin.CustomRecoveryWithWriter(nil, a.recovered))
	r.NoRoute(func(c *gin.Context) { _ = c.Error(errRouteNotFound) })
	r.NoMethod(func(c *gin.Context) { _ = c.Error(errMethodNotAllowed) })

	v1 := r.Group("/api/v1", a.requireUser)
	v1.POST("/orders", a.createOrder)
	v1.GET("/orders/:id", a.getOrder)
	return limitBody(r, maxBodyBytes), nil
}

// newEngine 은 c.ClientIP() 가 믿을 주소를 정한다. 기본값은 모든 주소를 proxy 로 믿어
// 클라이언트가 보낸 X-Forwarded-For·X-Real-IP 를 그대로 쓴다.
func newEngine(trustedProxies []string) (*gin.Engine, error) {
	r := gin.New()
	if err := r.SetTrustedProxies(trustedProxies); err != nil {
		return nil, fmt.Errorf("httpapi: trusted proxies: %w", err)
	}
	r.RemoteIPHeaders = []string{"X-Forwarded-For"} // 앞단이 연결 주소를 덧붙이는 header 하나만 본다
	return r, nil
}

// limitBody 는 Gin 앞에서 body 크기를 제한한다. http.MaxBytesReader 는 받은 writer 가 서버의 원래
// writer 일 때만 한도 초과 뒤 연결을 닫게 한다. Gin 의 c.Writer 를 넘기면 그 표시가 빠져, 남은 body 가
// 256 KiB 보다 적으면 net/http 가 그것을 읽어 버리고 연결을 다시 쓴다.
func limitBody(next http.Handler, n int64) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		r.Body = http.MaxBytesReader(w, r.Body, n)
		next.ServeHTTP(w, r)
	})
}
```

- `r.Use` 는 NoRoute·NoMethod handler 앞에도 붙는다(`Use` 가 404·405 handler 목록을 다시 만든다). NoRoute·NoMethod 를 두지 않으면 Gin 이 `404 page not found` 같은 text/plain 을 쓴다.
- `HandleMethodNotAllowed` 기본값은 false 다. 켜면 Gin 이 `Allow` header 를 채운다.
- `gin.CustomRecoveryWithWriter(nil, …)` 는 writer 가 nil 이라 Gin 자체 기록을 쓰지 않는다. 끊긴 연결에서 난 panic(`EPIPE`·`ECONNRESET`)과 `http.ErrAbortHandler`(handler 를 중단하라는 net/http 의 값. `httputil.ReverseProxy` 는 응답 도중 upstream 이 끊기면 이것을 던진다)는 handle 함수를 부르지 않고 `c.Error` 로 넘기며 panic 을 멈춘다. 그대로 두면 net/http 가 연결을 끊지 못해 잘린 body 가 완결된 200 으로 끝나므로, problemErrors 가 로그를 남긴 뒤 `ErrAbortHandler` 를 다시 던진다(실측). 클라이언트 이탈(499)이 아니면 행이 없어 `unclassified` 로 기록된다.
- body 한도를 `c.Writer` 로 걸어도 413 은 같지만 연결을 닫으라는 표시가 빠진다. 남은 body 가 256 KiB(net/http 의 `maxPostHandlerReadBytes`)보다 적으면 서버가 그것을 읽어 버리고 연결을 다시 쓴다(실측).
- `c.ClientIP()`(rate limit·감사 로그의 클라이언트 주소)는 기본값이면 클라이언트가 보낸 `X-Forwarded-For` 의 맨 왼쪽 값, 없으면 `X-Real-IP` 를 돌려준다. `nil` 이면 연결 주소만 쓴다. 앞단 CIDR 을 주면 그 주소에서 온 요청만 header 를 오른쪽부터 읽어 처음 나오는 믿지 않는 주소를 쓴다(모두 실측).
- CIDR 은 앞단이 `X-Forwarded-For` 에 연결 주소를 덧붙일 때만 위조를 막는다. 그대로 넘기는 앞단 뒤에서는 클라이언트가 보낸 값이 나온다(실측). 앞단이 덮어쓰지 않는 `X-Real-IP` 도 클라이언트가 정하므로, `newEngine` 은 앞단이 쓰는 header 하나만 남긴다. 앞단이 `X-Real-IP` 를 덮어쓰면 그것으로 바꾼다.
- `TrustedPlatform`(`gin.PlatformCloudflare` 등)은 연결 주소와 상관없이 그 header 를 믿으므로(실측) 그 platform 을 거쳐야만 서버에 닿을 때만 둔다. 모든 proxy 를 믿는 기본값의 경고는 `engine.Run*` 을 debug 모드로 부를 때만 나온다. `http.Server` 로 띄우면 없다(소스).
- main 은 `gin.SetMode(gin.ReleaseMode)`(또는 `GIN_MODE=release`)를 부르고, `Routes` 가 오류(잘못된 proxy 주소)를 돌려주면 시작하지 않는다. debug 모드는 경고와 라우트 목록을 stdout 에 쓴다. `http.Server` 의 timeout·`ErrorLog` 연결은 `/go:go-error-handling` 과 같다.

## 오류 → problem 응답

```go
// problemErrors 는 c.Error 로 넘어온 마지막 오류를 응답 하나와 실패 로그 하나로 바꾼다.
func (a *API) problemErrors(c *gin.Context) {
	c.Next()
	last := c.Errors.Last()
	if last == nil {
		return
	}
	ctx := c.Request.Context()
	err := last.Err
	if errors.Is(ctx.Err(), context.Canceled) {
		err = fmt.Errorf("%w: %w", errClientGone, err)
	}
	row := classify(err)
	id := requestID(ctx)
	written := c.Writer.Written()
	sent := row.status
	if written {
		sent = c.Writer.Status() // 응답이 이미 나갔다. 로그에는 클라이언트가 받은 status 를 남긴다
	}
	a.log.RequestFailed(ctx, id, route(c), sent, row.reason, errorClass(row.status), errorKind(err), err)
	if errors.Is(err, http.ErrAbortHandler) {
		// Gin 의 recovery 는 이 panic 을 멈추고 c.Error 로 넘긴다. net/http 에 다시 던져야 연결이 끊겨,
		// 응답 도중의 중단(ReverseProxy 의 upstream 끊김 등)이 완결된 응답으로 보이지 않는다.
		panic(http.ErrAbortHandler)
	}
	if written {
		return // body 를 더 쓰면 응답이 깨진다
	}
	h := c.Writer.Header()
	h.Del("Content-Length") // handler 가 다른 body 를 위해 둔 값이다
	h.Set("Content-Type", "application/problem+json")
	h.Set("X-Content-Type-Options", "nosniff")
	if row.status == statusClientClosedRequest {
		c.AbortWithStatus(row.status) // 받을 클라이언트가 없다. status 는 바깥 기록용이다
		return
	}
	c.Status(row.status)
	body := problem{problemType(row), statusTitle(row.status), row.status, row.code, id}
	if werr := json.NewEncoder(c.Writer).Encode(body); werr != nil {
		a.log.ResponseWriteFailed(ctx, id, werr)
	}
}

// route 는 맞은 라우트를 net/http 의 r.Pattern 처럼 "POST /api/v1/orders" 로 적는다. 경로 값이 아니라
// 패턴이고, 맞은 라우트가 없으면(404·405) 빈 문자열이다.
func route(c *gin.Context) string {
	if c.FullPath() == "" {
		return ""
	}
	return c.Request.Method + " " + c.FullPath()
}
```

- `classify`·`problem`·`problemType`·`statusTitle`·`errorClass`·`errorKind`·`logevent` 는 `/go:go-error-handling` 의 것을 그대로 쓴다. net/http 판의 `fail` 과 같은 일을 하고, 응답을 보냈는지는 `c.Writer.Written()` 으로 안다. `c.Writer.Flush()` 도 header 를 먼저 쓴다.
- Gin 의 `Written()` 은 1xx 도 보낸 것으로 센다. `c.Writer` 로 103 같은 1xx 를 보낸 뒤 실패하면 problem 응답 대신 body 없는 200 이 나간다(실측). Gin handler 에서는 1xx 를 보내지 않는다.
- 실패 하나에 `c.Error` 는 한 번이다. middleware 는 마지막 오류만 본다. `c.Error(nil)` 은 panic 한다.
- handler 가 `c.Status(http.StatusCreated)` 만 부르고 실패를 넘기면, 아직 보내지 않은 상태라 problem 응답이 대신 나간다.
- 표에 Gin 경계의 sentinel 행을 더한다. `errPanicked` 는 deadline 행 바로 아래(5xx fault 자리), 나머지는 4xx 행 사이에 둔다. `errInvalidBody`·`errRequestTooLarge` 행은 `/go:go-error-handling` 에 이미 있다:

```go
var (
	errPanicked         = errors.New("httpapi: handler panicked")
	errUnauthenticated  = errors.New("httpapi: unauthenticated")
	errInvalidPath      = errors.New("httpapi: invalid path parameter")
	errInvalidBody      = errors.New("httpapi: invalid body")
	errRequestTooLarge  = errors.New("httpapi: request too large")
	errRouteNotFound    = errors.New("httpapi: route not found")
	errMethodNotAllowed = errors.New("httpapi: method not allowed")
)
```

| sentinel | status | code | reason |
|---|---|---|---|
| `errPanicked` | 500 | `internal_server_error` | `httpapi.panic` |
| `errUnauthenticated` | 401 | `unauthorized` | `httpapi.unauthenticated` |
| `errInvalidPath` | 400 | `invalid_input` | `httpapi.invalid_path` |
| `errRouteNotFound` | 404 | `not_found` | `httpapi.route_not_found` |
| `errMethodNotAllowed` | 405 | `method_not_allowed` | `httpapi.method_not_allowed` |

## panic → 500

```go
// recovered 는 panic 을 표의 500 행으로 보내고 stack 을 따로 남긴다. Gin 의 기본 Recovery 는
// text 를 stderr 에 쓰고 body 없는 500 을 보낸다.
func (a *API) recovered(c *gin.Context, rec any) {
	ctx := c.Request.Context()
	a.log.HandlerPanicked(ctx, requestID(ctx), route(c), rec, debug.Stack())
	_ = c.Error(errPanicked)
	c.Abort() // 남은 handler 를 건너뛴다. 빠뜨리면 panic 난 middleware 뒤의 handler 가 돈다
}
```

logevent 에 이벤트 하나(`var handlerPanicked = define("http.handler.panicked", slog.LevelError, "handler panicked")`)와 key 하나(`keyStacktrace = "exception_stacktrace"`)를 더한다:

```go
// HandlerPanicked 는 panic 값의 타입과 stack 을 남긴다. panic 값의 문장은 요청 값을 담을 수 있어 남기지 않는다.
func (lg *Logger) HandlerPanicked(ctx context.Context, requestID, route string, recovered any, stack []byte) {
	lg.emit(ctx, handlerPanicked, slog.String(keyRequestID, requestID), slog.String(keyRoute, route),
		slog.String(keyExceptionType, fmt.Sprintf("%T", recovered)), slog.String(keyStacktrace, string(stack)))
}
```

- panic 하나는 로그 두 줄이다. stack 이 있는 `http.handler.panicked`(`exception_type` 은 `runtime.boundsError`·`string` 같은 panic 값의 타입)와 `http.request.failed`(reason `httpapi.panic`, class `fault`)다.
- `c.Abort()` 를 빼면 panic 난 middleware 뒤의 handler 가 그대로 돈다(실측). Gin 의 `Next` 는 index 를 따라 남은 handler 를 이어 부른다.
- stack 의 파일 경로는 빌드한 machine 의 절대 경로다(`-ldflags="-s -w"` 로도 남는다). 배포 binary 를 `go build -trimpath` 로 만들면 module 경로(`example.com/shop/...`)와 표준 library 경로(`runtime/debug/stack.go`)만 남는다(실측).

## request ID 와 인증 middleware

```go
type requestIDKey struct{}

// withRequestID 는 응답 header·body·로그가 함께 쓰는 ID 를 요청마다 만든다.
func withRequestID(c *gin.Context) {
	id := rand.Text()
	c.Header("X-Request-ID", id)
	c.Request = c.Request.WithContext(context.WithValue(c.Request.Context(), requestIDKey{}, id))
	c.Next()
}

// requestID 는 withRequestID 가 context 에 둔 ID 다. 없으면 빈 문자열이다.
func requestID(ctx context.Context) string {
	id, _ := ctx.Value(requestIDKey{}).(string)
	return id
}

type userIDKey struct{}

// requireUser 는 Bearer 토큰의 사용자 ID 를 둔다. 실패하면 남은 handler 를 건너뛴다.
func (a *API) requireUser(c *gin.Context) {
	id, err := a.authenticate(c)
	if err != nil {
		c.Header("WWW-Authenticate", "Bearer") // 401 응답은 challenge 를 보내야 한다
		_ = c.Error(err)
		c.Abort()
		return
	}
	c.Set(userIDKey{}, id)
	c.Next()
}

func (a *API) authenticate(c *gin.Context) (int64, error) {
	scheme, token, ok := strings.Cut(c.GetHeader("Authorization"), " ")
	// scheme 은 대소문자를 가리지 않고(RFC 9110 §11.1), 뒤의 공백은 하나 이상일 수 있다(§11.4 의 1*SP).
	token = strings.TrimLeft(token, " ")
	if !ok || !strings.EqualFold(scheme, "Bearer") || token == "" {
		return 0, errUnauthenticated
	}
	return a.verify(c.Request.Context(), token)
}
```

- 토큰 확인 함수는 틀린 토큰이면 표에 401 행이 있는 오류를, 키 조회 실패 같은 장애면 받은 오류를 그대로 돌려준다. 모든 실패를 401 로 바꾸면 장애가 인증 실패로 보인다.
- RFC 9110 §11.6.1: 401 응답은 challenge 가 든 `WWW-Authenticate` 를 "MUST send" 하고, 다른 응답에는 "MAY generate" 한다.
- Gin v1.12 의 `c.Set`·`c.Get` 은 `any` key 를 받는다. 다른 패키지의 key 와 겹치지 않게 비공개 타입을 key 로 쓴다.

## Handler 와 바인딩

```go
// bindJSON 은 Gin 바인딩 오류를 처음 받는 곳에서 sentinel 로 바꾼다. Bind*·MustBindWith 는
// 실패하면 400 상태 줄을 먼저 써서 problem body 를 쓸 수 없다.
func bindJSON(c *gin.Context, dst any) error {
	err := c.ShouldBindJSON(dst)
	if _, tooLarge := errors.AsType[*http.MaxBytesError](err); tooLarge {
		return fmt.Errorf("%w: %w", errRequestTooLarge, err)
	}
	if err != nil {
		return fmt.Errorf("%w: %w", errInvalidBody, err)
	}
	return nil
}

type createOrderRequest struct {
	Item     string `json:"item" binding:"required,max=100"`
	Quantity int    `json:"quantity" binding:"required,min=1,max=100"`
}

func (a *API) createOrder(c *gin.Context) {
	var req createOrderRequest
	if err := bindJSON(c, &req); err != nil {
		_ = c.Error(err)
		return
	}
	owner := c.MustGet(userIDKey{}).(int64) // requireUser 를 빠뜨린 라우트면 panic → 500
	id, err := a.orders.Create(c.Request.Context(), owner, req.Item, req.Quantity)
	if err != nil {
		_ = c.Error(err)
		return
	}
	c.JSON(http.StatusCreated, gin.H{"id": id})
}

func (a *API) getOrder(c *gin.Context) {
	id, err := strconv.ParseInt(c.Param("id"), 10, 64)
	if err != nil {
		_ = c.Error(fmt.Errorf("%w: %w", errInvalidPath, err))
		return
	}
	o, err := a.orders.Get(c.Request.Context(), c.MustGet(userIDKey{}).(int64), id)
	if err != nil {
		_ = c.Error(err)
		return
	}
	c.JSON(http.StatusOK, gin.H{"id": o.ID, "status": o.Status})
}
```

- 바인딩 오류 문장(`Field validation for 'Item' failed on the 'required' tag`)은 응답에 넣지 않는다. 로그에는 `exception_type`(`validator.ValidationErrors`·`*json.SyntaxError`)만 남는다.
- `sonic`·`go_json` build tag 로 JSON 디코더를 바꾸면 `*http.MaxBytesError` 가 전달되지 않아 413 대신 400 이 된다(Gin `MustBindWith` 의 소스 주석).
- 요청마다 남기는 access log 가 필요하면 logevent 에 이벤트를 정의하고 middleware 에서 부른다. `gin.Logger()` 는 text 를 stdout 에 쓴다.

## goroutine 과 context

- 서비스·저장 계층에는 `c.Request.Context()` 를 넘긴다. `*gin.Context` 도 `context.Context` 지만 `ContextWithFallback` 이 꺼져 있으면(기본) `Done`·`Err`·`Deadline` 이 요청 context 를 보지 않는다(실측: 취소된 요청에서 `c.Err()` 는 nil).
- handler 가 끝나면 `*gin.Context` 는 pool 로 돌아가 다음 요청에 다시 쓰인다(실측). goroutine 에는 `c.Copy()` 나 꺼낸 값만 넘긴다. 요청이 끝난 뒤에도 할 일은 `context.WithoutCancel(c.Request.Context())` 로 취소를 끊는다.

## 테스트

| 테스트 | 확인하는 것 |
|---|---|
| `TestProblemResponses` | 깨진 JSON·검증 실패·잘못된 path 값·기능 오류·토큰 없음·다른 scheme·틀린 토큰·검증기 장애(504)·없는 라우트·틀린 메서드마다 status, problem 다섯 필드, `WWW-Authenticate`·`Allow`, 로그 한 줄(route 는 `POST /api/v1/orders` 모양), 원인 문장 없음 |
| `TestPanicBecomesProblem` | handler·middleware 의 panic 이 500 과 로그 두 줄이 되고, stack 에 panic 난 함수가 있고 panic 문장은 없다. middleware panic 뒤 handler 는 돌지 않는다 |
| `TestClientGone` | 취소된 요청 context 는 499, body 없음 |
| `TestErrorAfterResponseStarted` | 쓴 뒤·Flush 뒤의 오류는 body 그대로, 로그 status 는 보낸 값. `c.Status` 만 부른 뒤의 오류는 problem 응답이고 `Content-Length` 가 지워진다 |
| `TestBodyLimitClosesConnection` | `httptest.NewServer` 에 한도보다 100 KiB 큰 body 를 보내 413 과 `Connection: close` 를 받는다. `c.Writer` 로 건 한도는 100 KiB 초과면 연결을 다시 쓰고 300 KiB 초과면 닫는다 |
| `TestAbortHandlerReachesNetHTTP` | `http.ErrAbortHandler` panic 은 응답 전이든 도중이든 연결이 끊겨 클라이언트가 읽기 오류를 받는다. 로그는 한 줄 |
| `TestInformationalCountsAsWritten` | 1xx 를 보낸 뒤의 오류는 body 없는 200 이 된다 (위 1xx 설명의 근거) |
| `TestClientIPTrustsOnlyConfiguredProxies` | Gin 기본값은 보낸 `X-Forwarded-For`·`X-Real-IP` 를 믿는다. `newEngine(nil)` 은 연결 주소, CIDR 은 proxy 가 덧붙인 주소를 쓰고 `X-Real-IP` 는 읽지 않는다. 덧붙이지 않는 proxy 뒤에서는 보낸 값이 나온다(한계). `TrustedPlatform` 은 header 를 믿고, 잘못된 CIDR 은 `Routes` 오류다 |

- 표 계약·완전성 테스트(`TestCatalogMatchesContract`·`TestCatalogCoversSentinels` 등)는 `/go:go-error-handling` 의 것을 그대로 돌린다. 행 없는 sentinel 을 더하면 실패한다.
- 고의 위반 24종(recovery 를 problemErrors 바깥에 두기, `gin.Recovery()`, `c.Abort` 빼기, `BindJSON`, `Written` 검사 빼기, NoRoute 빼기, `c.Writer` 로만 body 제한, panic 문장 로그, 검증기 장애를 401 로 바꾸기, `ErrAbortHandler` 를 다시 던지지 않기, route 에 method 빼기, `SetTrustedProxies`·`RemoteIPHeaders` 빼기 등) 가운데 23종이 테스트에서 실패했다. 남은 1종(바깥 limitBody 를 둔 채 안쪽에 `c.Writer` 한도를 더함)은 동작이 같은 변이다.

## Anti-Patterns

| 실수 | 문제 | 해결 |
|---|---|---|
| `c.JSON(400, gin.H{"error": err.Error()})` | 바인딩·driver 문구(필드 경로·SQL)가 그대로 나간다 | `_ = c.Error(err)` 후 return, 응답은 표가 만든다 |
| `c.BindJSON`·`c.Bind` | 실패하면 400 상태 줄을 먼저 써서 problem body 를 못 쓴다(실측: body 없는 400, reason `unclassified`) | `ShouldBindJSON` + `bindJSON` |
| `gin.Default()` | Logger·Recovery 가 text 를 stdout·stderr 에 쓰고 panic 은 body 없는 500 이 된다 | `gin.New()` + 위 middleware |
| `SetTrustedProxies`·`RemoteIPHeaders` 없이 `c.ClientIP()` | 클라이언트가 보낸 `X-Forwarded-For`·`X-Real-IP` 가 주소가 되어 rate limit·감사 로그를 속인다(실측) | 앞단 proxy CIDR 만(없으면 `nil`), header 는 앞단이 쓰는 하나만 |
| handler 마다 `c.JSON(404, …)` | 매핑이 흩어지고 5xx 문구가 서로 달라진다 | 경계의 표 하나 |
| `c.Abort()` 만 하고 응답 없음 | 빈 200 이 나간다(실측) | `c.Error(err)` 후 `c.Abort()` |
| goroutine 에 `c` 를 그대로 넘김 | 요청이 끝나면 다른 요청이 같은 `*gin.Context` 를 쓴다 | `c.Copy()` 또는 꺼낸 값 |
| 서비스에 `c` 를 ctx 로 넘김 | 취소·deadline 이 전달되지 않는다 | `c.Request.Context()` |
| 업무 실패에 panic | 경계의 표 대신 stack 로그와 500 이 된다 | error 반환 |

## Verification Criteria

이 skill 을 적용한 결과가 다음 조건을 만족해야 한다:

1. **[기능 검증]** — 위 테스트 표의 시나리오가 `go test -race ./...` 를 통과한다. 클라이언트가 받는 실패 응답은 모두 `application/problem+json` 다섯 필드이고(499 는 body 없음), 성공 요청은 로그를 남기지 않는다
2. **[안전성]** — 응답 body·로그에 `err.Error()`·바인딩 문장·panic 값 문장이 없다. 401 응답에 `WWW-Authenticate` 가 있고, body 한도 초과는 413 과 연결 닫기다
3. **[일관성]** — 표·code·reason·로그 이벤트가 `/go:go-error-handling` 과 같고, `gofmt -l .`·`go vet ./...` 결과가 0건이다

## 참조 스킬

- [go-error-handling](../go-error-handling/SKILL.md) — 표·classify·problem·logevent · [go-microservice](../go-microservice/SKILL.md) — handler·service·repository 계층 · [go-testing](../go-testing/SKILL.md) — table-driven 테스트
- `/architecture:api-design` — RFC 9457 body · `/observability:logging-application-convention` — 로그 이벤트 카탈로그

## Sources / Verified

- [Gin v1.12.0](https://github.com/gin-gonic/gin/tree/v1.12.0) — `context.go`(`Error`·`MustBindWith`·`Copy`·`ContextWithFallback`·`ClientIP`), `gin.go`(`Use`·`serveError`·405 `Allow`·`SetTrustedProxies`·`defaultTrustedCIDRs`·`RemoteIPHeaders`·`Run*` 의 경고), `recovery.go`, `response_writer.go` — 검증일 2026-12-09 · ✅ 로컬 실측 (module cache 소스, scratch 모듈 테스트와 고의 위반) · Claude
- [net/http `MaxBytesReader`](https://pkg.go.dev/net/http#MaxBytesReader) — "If possible, it tells the ResponseWriter to close the connection after the limit has been reached." · go1.27.4 `net/http/server.go` `maxPostHandlerReadBytes = 256 << 10` — 검증일 2026-12-09 · ✅ 로컬 실측
- [`go help build`](https://pkg.go.dev/cmd/go#hdr-Compile_packages_and_dependencies) `-trimpath` — "remove all file system paths from the resulting executable." 실측: `-ldflags="-s -w"` 만 준 binary 의 stack 에는 절대 경로가 남는다 — 검증일 2026-12-09 · ✅ 로컬 실측
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) §11.1 "It uses a case-insensitive token to identify the authentication scheme" · §11.4 `credentials = auth-scheme [ 1*SP ( token68 / #auth-param ) ]` · §11.6.1 — 401 의 `WWW-Authenticate` — 검증일 2026-12-09 · ✅ verified
