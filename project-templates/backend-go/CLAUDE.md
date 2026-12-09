# Backend Go Project - Claude Settings

## Quick Reference
- Test: `go test -race -cover ./...`
- Lint: `golangci-lint run`
- Format: `goimports -w .`
- Build: `go build -o bin/api ./cmd/api`

## Project Structure
```
cmd/api/main.go          # Entry point
internal/handler/        # HTTP handlers
internal/service/        # Business logic
internal/repository/     # Data access
internal/domain/         # Domain models, errors
pkg/                     # Public libraries
```

## CRITICAL Rules

1. **Error Wrapping** - Verify: `grep -r "return err$" internal/`
   ```go
   // Always wrap with context
   return fmt.Errorf("failed to get user %d: %w", id, err)
   ```

2. **Table-Driven Tests** - Verify: `go test -cover ./...` (80%+)
   ```go
   tests := []struct{ name string; ... }{}
   for _, tt := range tests { t.Run(tt.name, ...) }
   ```

3. **Security Context** - Verify: `grep -r "fmt.Sprintf.*SELECT" internal/`
   - Use parameterized queries only
   - No hardcoded secrets

## Common Mistakes

| Mistake | Correct | Verify |
|---------|---------|--------|
| `return err` | `return fmt.Errorf("ctx: %w", err)` | `grep "return err$"` |
| `image: latest` | `image: v1.2.3` | Check Dockerfile |
| No test | Table-driven test | `go test -cover` |
| `_ = err` | Handle or log error | `grep "_ ="` |
| `map` 동시 접근 | `sync.Map` 또는 Mutex | `go test -race` |
| MSA에서 로컬 락 | 분산 락 (Redis) | Race condition |

## Skills Reference
아래 skill 과 Commands 의 command 는 plugin 으로 설치했을 때의 호출명이다. 필요한 plugin: `go`·`architecture`·`observability`·`infra` (`/plugin install go@ress` 처럼 설치). 프로젝트에 복사해 쓰면 접두사 없이 부른다(`/go-testing`).

- `/go:go-database` - DB 라이브러리 선택 (pgx, sqlc, sqlx) 및 커넥션 풀 설정
- `/go:go-error-handling` - Error handling patterns
- `/go:go-gin` - Gin framework patterns
- `/go:go-testing` - Testing patterns
- `/go:concurrency-go` - 동시성 패턴 (Mutex, Channel, Worker Pool)
- `/architecture:distributed-lock` - MSA 분산 락 (Redis)
- `/observability:observability` - 로깅 + OpenTelemetry + 메트릭
- `/observability:observability-otel` - OpenTelemetry SDK 및 Collector 설정
- `/observability:monitoring-grafana` - Grafana 대시보드, 알림, RBAC
- `/observability:monitoring-metrics` - Prometheus 스케일링, Thanos/VictoriaMetrics
- `/observability:monitoring-logs` - Fluent Bit, Loki, 로그 필터링
- `/observability:monitoring-troubleshoot` - 알림 대응, 트러블슈팅
- `/observability:logging-compliance` - 결제/개인정보 법적 로그 (PCI-DSS, 전자금융거래법)
- `/observability:logging-security` - 봇/매크로 탐지, 보안 감사 로그
- `/observability:logging-loki` - Loki + LogQL 검색/분석 (개발팀/보안팀용)
- `/observability:logging-elk` - ELK Stack 검색/분석 (Elasticsearch, Kibana)
- `/architecture:api-design` - REST API 설계, 에러 처리 (RFC 9457)
- `/infra:docker` - Dockerfile 최적화, 멀티스테이지 빌드
- `/infra:database` - 인덱스, N+1 해결, 쿼리 최적화
- `/infra:database-migration` - Flyway, golang-migrate, 스키마 변경

## Commands
- `/go:review` - Code review
- `/go:test-gen` - Generate table-driven tests
- `/go:lint` - Run golangci-lint with fixes
- `/go:refactor` - Code quality improvements

---
*Applies with global CLAUDE.md settings*
