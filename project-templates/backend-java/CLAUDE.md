# Backend Java/Kotlin Project - Claude Settings

## Quick Reference
- Test: `./gradlew test` or `mvn test`
- Build: `./gradlew build` or `mvn package`
- Lint: `./gradlew checkstyleMain` or `mvn checkstyle:check`

## Project Structure
```
src/main/java/com/example/
├── controller/      # REST endpoints
├── service/         # Business logic
├── repository/      # Data access
├── domain/          # Entities, DTOs
└── config/          # Configuration
```

## CRITICAL Rules

1. **Test Coverage** - Verify: `./gradlew jacocoTestReport` (80%+)
   ```java
   @Test
   void should_returnUser_when_validIdProvided() {
       // Given-When-Then pattern
   }
   ```

2. **API Documentation** - Verify: Check Swagger UI
   ```java
   @Operation(summary = "Get user", description = "...")
   @GetMapping("/{id}")
   public UserResponse getUser(@PathVariable Long id) { }
   ```

3. **No N+1 Queries** - Verify: Enable SQL logging
   ```java
   @EntityGraph(attributePaths = {"orders"})
   Optional<User> findById(Long id);
   ```

## Common Mistakes

| Mistake | Correct | Verify |
|---------|---------|--------|
| N+1 queries | fetch join/@EntityGraph | SQL log |
| No validation | @Valid + DTO constraints | Controller tests |
| Hardcoded secrets | @Value + env vars | `grep "password"` |
| No transaction | @Transactional | Service layer |
| JWT secret hardcoded | Environment variable | `grep -r "secret"` |
| No cache for reads | @Cacheable on hot paths | Response time |
| 동시 수정 무시 | @Version + @Retryable | Lost Update 방지 |
| MSA에서 로컬 락 | 분산 락 (Redis) | Race condition |

## Technology Stack

| 분야 | 기본 | 고급 |
|------|------|------|
| Data Access | Spring Data JPA | + QueryDSL |
| Caching | Spring Cache | + Redis |
| Security | Spring Security | + OAuth2, JWT |
| Testing | JUnit, Mockito | + Testcontainers |

## Skills (상세 패턴)
아래 skill 과 Commands 의 command 는 plugin 으로 설치했을 때의 호출명이다. 필요한 plugin: `java`·`architecture`·`observability`·`infra`·`dx` (`/plugin install java@ress` 처럼 설치). 프로젝트에 복사해 쓰면 접두사 없이 부른다(`/spring-testing`).

- `/java:spring-data` - JPA, QueryDSL 패턴 및 조합
- `/java:spring-cache` - Redis 캐싱 전략
- `/java:spring-security` - Security 기본 설정, Method Security
- `/java:spring-oauth2` - OAuth2, JWT 토큰 발급/검증
- `/java:spring-testing` - JUnit, Mockito 단위 테스트
- `/java:spring-testcontainers` - Testcontainers, REST Assured 통합 테스트
- `/java:concurrency-spring` - 동시성 문제 해결 (락킹, 데드락 방지)
- `/architecture:distributed-lock` - MSA 분산 락 (Redis, Redisson)
- `/observability:observability` - 로깅 기본, 메트릭 (RED Method)
- `/observability:observability-otel` - OpenTelemetry 설정 및 Collector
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
- `/infra:database-migration` - Flyway, Liquibase, 스키마 변경

## Commands
- `/dx:backend-review` - Code review
- `/dx:backend-test-gen` - Generate tests
- `/dx:backend-api-doc` - Add OpenAPI annotations
- `/dx:backend-refactor` - Code quality improvements

---
*Applies with global CLAUDE.md settings*
