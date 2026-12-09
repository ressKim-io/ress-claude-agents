---
name: go-errors
description: "Use when handling errors in Go: errors.Is, errors.As, error wrapping with fmt.Errorf %w, sentinel errors, typed error trees, panic/recover boundaries. Apply to .go files that return error or import the errors package."
version: 1.0.0
license: MIT
applies_when:
  files_contain:
    "**/*.go": '(errors\.(Is|As|New|Unwrap)|fmt\.Errorf.*%w)'
  language:
    - go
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
  - code
security:
  signature: ""
  sandbox: read-only
  network: none
---

# Go Error Handling Patterns

Go 에러 처리 패턴 및 best practices.

## Quick Reference

```
에러 처리 패턴
    │
    ├─ 에러 래핑 ────> fmt.Errorf("context: %w", err)
    │
    ├─ 에러 체크 ────> errors.Is() / errors.As()
    │
    ├─ Sentinel ────> var ErrNotFound = errors.New("패키지: 내용")
    │
    ├─ Custom Type ─> Error() + Unwrap() 으로 sentinel
    │
    └─ HTTP 경계 ──> 순서 있는 표 하나 → RFC 9457 응답 (err.Error() 금지)
```

---

## Error Wrapping

컨텍스트를 추가하여 에러 추적을 용이하게 합니다.

```go
// Good - 컨텍스트 추가
if err != nil {
    return fmt.Errorf("get user %d: %w", userID, err) // 하는 일만. "failed to" 는 단계마다 쌓인다
}

// Bad - 컨텍스트 없음
if err != nil {
    return err
}
```

## Error Checking

```go
// errors.Is: 특정 에러 값 체크
if errors.Is(err, sql.ErrNoRows) {
    return nil, ErrUserNotFound
}

// errors.As: 에러 타입 체크
var validationErr *ValidationError
if errors.As(err, &validationErr) {
    return nil, validationErr
}
```

## Sentinel Errors

```go
// internal/domain/errors.go — 문구는 "패키지: 내용", 소문자, 값 없이
var (
    ErrUserNotFound = errors.New("domain: user not found")
    ErrInvalidInput = errors.New("domain: invalid input")
    ErrUnauthorized = errors.New("domain: unauthorized")
)
```

## Custom Error Types

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return "domain: invalid " + e.Field // 입력 값은 넣지 않는다
}

// Unwrap 이 sentinel 을 돌려주면 경계는 errors.Is(err, ErrInvalidInput) 하나로 분류한다
func (e *ValidationError) Unwrap() error { return ErrInvalidInput }

// 사용 예시
func ValidateUser(u *User) error {
    if u.Email == "" {
        return &ValidationError{Field: "email", Message: "required"}
    }
    return nil
}
```

## HTTP 경계

- 오류 → status 는 경계 한 곳의 순서 있는 표에서 정한다. 처음 맞는 행(`errors.Is`)이 status·공개 code·내부 reason 을 함께 정하고, 표에 없는 오류는 500 `internal_server_error`(reason `unclassified`)다.
- 응답은 RFC 9457 `application/problem+json` 이다. 응답·로그에 `err.Error()` 를 넣지 않고, 로그에는 오류 타입 이름만 남긴다. 전체 코드·테스트: [go-error-handling](https://github.com/ressKim-io/ress-claude-agents/blob/main/plugins/go/skills/go-error-handling/SKILL.md)

## Anti-patterns

| Mistake | Correct | Why |
|---------|---------|-----|
| `_ = err` | `if err != nil { ... }` | 에러 무시 금지 |
| `return err` | `return fmt.Errorf("context: %w", err)` | 컨텍스트 추가 |
| `err.Error() == "..."` | `errors.Is(err, target)` | 문자열 비교 금지 |
| `err.(*MyError)` | `errors.As(err, &target)` | 래핑된 에러도 처리 |
| `gin.H{"error": err.Error()}` | 고정 문구 + code | driver·binding 문구(SQL·입력 값)가 응답에 나간다 |
| 오류 타입에 HTTP status | 경계의 표 | 기능 패키지가 HTTP 를 알게 된다 |
| 로그를 남기고 오류도 반환 | 경계에서 한 번 | 한 실패가 여러 줄이 된다 |
