---
name: go-gin
description: "Use when building or extending Gin HTTP servers: route groups, middleware (logger/recover/auth), bind validators, structured error responses, graceful shutdown. Apply when go.mod imports gin-gonic/gin."
version: 1.0.0
license: MIT
applies_when:
  files_present:
    - "**/go.mod"
  files_contain:
    "**/go.mod": 'gin-gonic/gin'
  language:
    - go
  frameworks:
    - gin
portability:
  level: universal
  tested_on:
    - claude-code
    - codex
  model_dependency: none
  domain_specificity: focused
produces:
  - code
consumes:
  - api-contract
security:
  signature: ""
  sandbox: read-only
  network: none
---

# Gin Framework Patterns

Gin 웹 프레임워크 패턴 및 best practices.

## Quick Reference

```
Gin 패턴 선택
    │
    ├─ 핸들러 구조 ────> Handler struct + DI (service, logger)
    │
    ├─ 라우팅 ────────> gin.New() + Group() 기반 구조화
    │
    ├─ 미들웨어 ──────> Logging → Recovery → Auth (바깥부터)
    │
    └─ 요청 바인딩 ───> ShouldBindJSON + validator tags
```

---

## Handler Structure

```go
// internal/handler/user_handler.go
type UserHandler struct {
    userService service.UserService
    logger      *slog.Logger
}

func NewUserHandler(us service.UserService, logger *slog.Logger) *UserHandler {
    return &UserHandler{
        userService: us,
        logger:      logger,
    }
}

func (h *UserHandler) GetUser(c *gin.Context) {
    id, err := strconv.ParseInt(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user id"})
        return
    }

    user, err := h.userService.GetByID(c.Request.Context(), id)
    if err != nil {
        if errors.Is(err, domain.ErrUserNotFound) {
            c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
            return
        }
        // 오류 문장에는 SQL·입력 값이 섞일 수 있어 타입 이름만 남긴다
        h.logger.ErrorContext(c.Request.Context(), "get user failed", "user_id", id, "exception_type", exceptionType(err))
        c.JSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
        return
    }

    c.JSON(http.StatusOK, user)
}

// exceptionType 은 fmt·errors 가 감싼 껍질을 벗긴 오류 타입이다. %w 로 감싼 오류의 %T 는 늘 *fmt.wrapError 다.
// 원인 여럿을 남기려면 go-error-handling 의 exceptionTypes 를 쓴다.
func exceptionType(err error) string {
    for {
        t := fmt.Sprintf("%T", err)
        inner := errors.Unwrap(err)
        if inner == nil || (!strings.HasPrefix(t, "*fmt.") && !strings.HasPrefix(t, "*errors.")) {
            return t
        }
        err = inner
    }
}
```

## Router Setup

```go
// internal/handler/router.go
// trustedProxies 는 앞단 proxy(load balancer 등)의 IP·CIDR 이다. 앞단이 없으면 nil 이다
func SetupRouter(h *UserHandler, logger *slog.Logger, trustedProxies []string) (*gin.Engine, error) {
    r := gin.New()
    // 기본값은 모든 주소를 proxy 로 믿어 c.ClientIP() 가 클라이언트가 보낸 X-Forwarded-For·X-Real-IP 를 그대로 쓴다
    if err := r.SetTrustedProxies(trustedProxies); err != nil {
        return nil, fmt.Errorf("trusted proxies: %w", err)
    }
    r.RemoteIPHeaders = []string{"X-Forwarded-For"} // 앞단이 연결 주소를 덧붙이는 header 하나만 본다
    // 요청 로그가 바깥이라 panic 으로 끝난 요청도 500 으로 남는다. gin.Recovery() 는 panic 문장을,
    // 끊긴 연결이면 Cookie 가 든 요청 header 까지 stderr 에 쓰므로 writer 없이 타입만 남긴다
    r.Use(LoggingMiddleware(logger), gin.CustomRecoveryWithWriter(nil, func(c *gin.Context, rec any) {
        logger.ErrorContext(c.Request.Context(), "handler panicked", "route", c.FullPath(), "exception_type", fmt.Sprintf("%T", rec))
        c.AbortWithStatusJSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
    }))

    api := r.Group("/api/v1")
    {
        users := api.Group("/users")
        {
            users.GET("/:id", h.GetUser)
            users.POST("", h.CreateUser)
            users.PUT("/:id", h.UpdateUser)
            users.DELETE("/:id", h.DeleteUser)
        }
    }

    return r, nil
}
```

## Middleware

```go
// ErrInvalidToken 은 verify 가 틀리거나 만료된 토큰에 돌려준다. 키 조회 장애 같은 다른 오류는 401 이 아니다
var ErrInvalidToken = errors.New("auth: invalid token")

func AuthMiddleware(verify func(ctx context.Context, token string) (int64, error)) gin.HandlerFunc {
    return func(c *gin.Context) {
        // scheme 은 대소문자를 가리지 않고, 뒤의 공백은 하나 이상일 수 있다 (RFC 9110 §11.1·§11.4)
        scheme, token, ok := strings.Cut(c.GetHeader("Authorization"), " ")
        token = strings.TrimLeft(token, " ")
        if !ok || !strings.EqualFold(scheme, "Bearer") || token == "" {
            unauthorized(c)
            return
        }
        userID, err := verify(c.Request.Context(), token)
        if errors.Is(err, ErrInvalidToken) {
            unauthorized(c)
            return
        }
        if err != nil { // 인증 실패가 아니라 장애다
            c.AbortWithStatusJSON(http.StatusServiceUnavailable, gin.H{"error": "service unavailable"})
            return
        }
        c.Set("userID", userID)
        c.Next()
    }
}

func unauthorized(c *gin.Context) {
    c.Header("WWW-Authenticate", "Bearer") // 401 응답은 challenge 를 보내야 한다 (RFC 9110)
    c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
}

func LoggingMiddleware(logger *slog.Logger) gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()
        c.Next()
        logger.InfoContext(c.Request.Context(), "request",
            "method", c.Request.Method,
            "route", c.FullPath(), // 원본 경로 대신 라우트 패턴: id·token 이 값으로 섞이지 않는다
            "status", c.Writer.Status(),
            "latency_ms", time.Since(start).Milliseconds(),
        )
    }
}
```

## Request Binding

```go
type CreateUserRequest struct {
    Name  string `json:"name" binding:"required,min=1,max=100"`
    Email string `json:"email" binding:"required,email"`
    Age   int    `json:"age" binding:"gte=0,lte=150"`
}

func (h *UserHandler) CreateUser(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid request body"}) // 검증 문장(필드 경로·입력 값)은 넣지 않는다
        return
    }
    // ...
}
```

## Response Patterns

```go
// Success
c.JSON(http.StatusOK, user)
c.JSON(http.StatusCreated, gin.H{"id": user.ID})
c.Status(http.StatusNoContent)

// Error
c.JSON(http.StatusBadRequest, gin.H{"error": "invalid input"})
c.JSON(http.StatusNotFound, gin.H{"error": "not found"})
c.JSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
```

이 문서의 `gin.H{"error": …}` 는 짧게 보이려는 최소 형태다. 오류 응답 계약은 RFC 9457 `application/problem+json` 이다. handler 는 `_ = c.Error(err)` 후 return 하고, middleware 하나가 순서 있는 표로 problem 응답과 실패 로그를 만든다. 전체 코드(Gin v1.12.0 에서 실행 확인): [go-gin](https://github.com/ressKim-io/ress-claude-agents/blob/main/plugins/go/skills/go-gin/SKILL.md)

## Anti-patterns

| Mistake | Correct | Why |
|---------|---------|-----|
| `c.Abort()` without response | `c.AbortWithStatusJSON()` | 클라이언트에 응답 필요 |
| goroutine 에 `c` 를 그대로 넘김 | `c.Copy()` 또는 꺼낸 값 | handler 가 끝나면 Context 가 다음 요청에 재사용된다 |
| `gin.H{"error": err.Error()}` | 고정 문구 | binding·driver 문구(필드 경로·SQL)가 그대로 나간다 |
| `c.BindJSON`·`c.Bind` | `c.ShouldBindJSON` | 실패하면 400 과 header 를 먼저 써서, 뒤에 정한 status·Content-Type 이 무시된다 |
| `gin.Default()`·`gin.Recovery()` | `gin.New()` + `CustomRecoveryWithWriter(nil, …)` | panic 문장·요청 header 를 text 로 stderr 에 쓴다 |
| 서비스에 `c` 를 ctx 로 넘김 | `c.Request.Context()` | `ContextWithFallback` 이 꺼져 있으면 취소가 전달되지 않는다 |
| `panic` for errors | Error response 반환 | Recovery 미들웨어 의존 금지 |
| Business logic in handler | Service 계층으로 분리 | 핸들러는 HTTP만 처리 |
