---
paths: "**/*.go"
---

# Go 코드 패턴 규칙

Go Proverbs + Effective Go + Modern Go (1.21+) 핵심 규칙.

## 인터페이스

- PREFER 파라미터는 interface로 받고, 반환값은 concrete struct로 반환
- MUST 인터페이스 메서드는 1-3개로 제한 ("The bigger the interface, the weaker the abstraction")
- MUST 인터페이스는 구현 패키지가 아닌 소비자(consumer) 패키지에 정의
- PREFER zero value가 유용하도록 struct 설계 (`var s Server`가 동작해야 함)

## 에러 처리

- MUST 에러는 항상 처리 — `_ = err` 절대 금지
- MUST 에러 래핑: 하는 일만 짧게 — `fmt.Errorf("fetch user %d: %w", id, err)`. `failed to`·`operation failed` 는 단계마다 쌓이기만 한다
- MUST 에러 비교: `errors.Is()` / `errors.As()` 사용 (직접 `==` 비교 금지)
- NEVER 라이브러리 코드에서 `panic` 사용
- PREFER 호출자가 분기할 실패는 Sentinel error: `var ErrNotFound = errors.New("user: not found")` — 문구는 `패키지: 내용`, 소문자, 마침표 없음
- NEVER HTTP 응답 body·로그에 `err.Error()` 를 그대로 넣기 — driver·library 문구에 SQL·자격 증명·요청 값이 섞인다. 오류→status 변환은 경계 한 곳의 표에서

```go
// Bad
if err != nil { return err }  // 컨텍스트 없음

// Good
if err != nil { return fmt.Errorf("fetch user %d: %w", id, err) }
```

## 동시성

- PREFER 고루틴 간 데이터 전달 → Channel 사용
- PREFER 단순 상태 보호 → `sync.Mutex` 사용
- MUST `context.Context`는 항상 첫 번째 파라미터로 전달
- NEVER struct 필드에 `context.Context` 저장
- PREFER 여러 고루틴의 에러 수집 → `golang.org/x/sync/errgroup` 사용

```go
// Bad
type Server struct { ctx context.Context }

// Good
func (s *Server) Run(ctx context.Context) error { ... }
```

## 초기화

- PREFER 선택적 옵션이 3개 이상이면 Functional Options 패턴 사용
- PREFER 필수 파라미터만 적을 때는 `NewXxx()` 생성자 함수 사용

```go
// Functional Options
type Option func(*Server)
func WithTimeout(d time.Duration) Option { return func(s *Server) { s.timeout = d } }
func NewServer(addr string, opts ...Option) *Server { ... }
```

## Modern Go (1.21+)

- MUST 구조화 로깅은 `log/slog` 사용 — `fmt.Println`, `log.Printf` 금지
- NEVER 로그에 비밀·개인정보(email·전화번호·token·password) — 식별자(`user_id`)만 남긴다
- PREFER Generics는 같은 로직을 타입만 다르게 쓸 때만 — interface로 충분하면 generic 사용하지 않음
- PREFER 10-20줄 수준의 유틸 함수는 외부 패키지 추가보다 복사(copy) 선호

```go
// Bad: 개인정보(email)를 남긴다
slog.Info("user created", "id", user.ID, "email", user.Email)

// Good: 고정 문구 + 식별자만. ctx 를 넘겨 trace 문맥이 붙게 한다
slog.InfoContext(ctx, "user created", "user_id", user.ID)
```

## 메서드 구조 (Composed Method)

비즈니스 로직은 같은 추상화 수준의 함수 호출로 구성한다 (SLAP 원칙).

- 조건문/로직 블록이 3줄 이상이면 MUST 의도를 드러내는 함수로 추출
- 1-2줄 로직은 함수 추출 대신 MUST 목적을 설명하는 인라인 주석 사용
- 한 함수는 PREFER 20-50줄 이내로 유지 (Cognitive Complexity ≤ 15 기준 병행)

```go
// Bad: 추상화 수준이 뒤섞임
func (s *Service) Reserve(ctx context.Context, userID, seatID string) error {
    seat, err := s.repo.FindSeat(ctx, seatID)
    if err != nil { return fmt.Errorf("find seat: %w", err) }
    if seat.Status != Available { return ErrSeatUnavailable }
    if seat.Blocked { return ErrSeatBlocked }
    if seat.ExpiredAt.Before(time.Now()) { return ErrSeatExpired }
    count, _ := s.repo.CountReservations(ctx, userID)
    if count >= maxLimit { return ErrLimitExceeded }
    // 예약 생성 로직 10줄...
}

// Good: Composed Method
func (s *Service) Reserve(ctx context.Context, userID, seatID string) error {
    seat, err := s.validateSeat(ctx, seatID)
    if err != nil { return err }
    if err := s.checkReservationLimit(ctx, userID); err != nil { return err }
    return s.createReservation(ctx, userID, seat)
}

// Good: 1-2줄은 주석으로 의도 표현
func (s *Service) Cancel(ctx context.Context, id string) error {
    reservation, err := s.repo.Find(ctx, id)
    if err != nil { return fmt.Errorf("find reservation: %w", err) }

    // 취소 가능 상태 확인
    if !reservation.Cancellable() { return ErrCancelNotAllowed }

    return s.repo.Cancel(ctx, reservation)
}
```

## 코드 스타일

- MUST Clear is better than clever — 영리한 코드보다 읽기 쉬운 코드
- PREFER Early return (guard clause) 으로 중첩 줄이기
- PREFER 좁은 스코프(함수 내부)에서는 짧은 변수명 (`err`, `ctx`, `req`, `resp`)
- PREFER 넓은 스코프(패키지 수준)에서는 설명적 변수명

```go
// Bad
func process(u *User) error {
    if u != nil {
        if u.Active {
            // 핵심 로직
        }
    }
    return nil
}

// Good
func process(u *User) error {
    if u == nil { return ErrNilUser }
    if !u.Active { return ErrInactiveUser }
    // 핵심 로직
    return nil
}
```

## 설정 바인딩 (Viper)

Viper로 환경변수 / 설정 파일을 바인딩할 때 **반드시 `SetDefault`를 등록**한다.

- MUST `viper.SetDefault("foo.bar", ...)` 등록한 key만 `Unmarshal` + `AutomaticEnv`가 인식한다
- MUST 환경변수 → 구조체 필드 매핑은 SetDefault에 등록되지 않은 key에서 silent skip 발생
- PREFER mapstructure tag 명시: `mapstructure:"foo_bar"`
- 신규 config 필드 추가 시 **반드시 ① 구조체 필드 ② SetDefault ③ env var 명세** 3곳 동시 갱신

```go
// BAD: SetDefault 없이 Unmarshal — 일부 env 미바인딩
viper.AutomaticEnv()
viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
var cfg Config
viper.Unmarshal(&cfg) // JWT_PRIVATE_KEY 안 들어옴

// GOOD: SetDefault 등록 후 Unmarshal
viper.SetDefault("jwt.private_key", "")
viper.SetDefault("ticketing.event_id", "")
viper.AutomaticEnv()
viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
var cfg Config
viper.Unmarshal(&cfg)
```

신규 환경변수가 dev에선 동작하다가 prod에서 zero value로 나오는 사고는 거의 SetDefault 누락이 원인이다.

---

## 참조

상세 가이드: `/go:effective-go` 스킬 참조 · 오류 정의·HTTP 경계의 오류 표·실패 로그: `/go:go-error-handling` · 로그 이벤트 규칙: `/observability:logging-application-convention`
