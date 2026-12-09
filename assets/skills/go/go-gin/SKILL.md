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
    ├─ 미들웨어 ──────> Recovery, Logging, Auth 순서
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
        h.logger.ErrorContext(c.Request.Context(), "get user failed", "user_id", id, "exception_type", fmt.Sprintf("%T", err))
        c.JSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
        return
    }

    c.JSON(http.StatusOK, user)
}
```

## Router Setup

```go
// internal/handler/router.go
func SetupRouter(h *UserHandler, logger *slog.Logger) *gin.Engine {
    r := gin.New()
    r.Use(gin.Recovery())
    r.Use(LoggingMiddleware(logger))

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

    return r
}
```

## Middleware

```go
// verify 는 토큰의 사용자 ID 를 돌려준다. 키 조회 장애까지 401 로 보내지 않으려면 오류를 구분한다
func AuthMiddleware(verify func(ctx context.Context, token string) (int64, error)) gin.HandlerFunc {
    return func(c *gin.Context) {
        token, ok := strings.CutPrefix(c.GetHeader("Authorization"), "Bearer ")
        if !ok || token == "" {
            unauthorized(c)
            return
        }
        userID, err := verify(c.Request.Context(), token)
        if err != nil {
            unauthorized(c)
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

handler 마다 오류→status 분기가 늘면 handler 는 `_ = c.Error(err)` 후 return 하고, middleware 하나가 순서 있는 표로 RFC 9457 응답과 실패 로그를 만든다. 전체 코드(Gin v1.12.0 에서 실행 확인): [go-gin](https://github.com/ressKim-io/ress-claude-agents/blob/main/plugins/go/skills/go-gin/SKILL.md)

## Anti-patterns

| Mistake | Correct | Why |
|---------|---------|-----|
| `c.Abort()` without response | `c.AbortWithStatusJSON()` | 클라이언트에 응답 필요 |
| goroutine 에 `c` 를 그대로 넘김 | `c.Copy()` 또는 꺼낸 값 | handler 가 끝나면 Context 가 다음 요청에 재사용된다 |
| `gin.H{"error": err.Error()}` | 고정 문구 | binding·driver 문구(필드 경로·SQL)가 그대로 나간다 |
| `c.BindJSON`·`c.Bind` | `c.ShouldBindJSON` | 실패하면 400 상태 줄을 먼저 써서 원하는 body 를 쓸 수 없다 |
| 서비스에 `c` 를 ctx 로 넘김 | `c.Request.Context()` | `ContextWithFallback` 이 꺼져 있으면 취소가 전달되지 않는다 |
| `panic` for errors | Error response 반환 | Recovery 미들웨어 의존 금지 |
| Business logic in handler | Service 계층으로 분리 | 핸들러는 HTTP만 처리 |
