# BXYZ Auth API

여러 도메인/여러 서비스의 회원 인증을 최소 코드로 제공하는 Spring Boot 서버.

## 핵심 구성
- Spring Boot 3, Java 17, Maven
- 엔티티: `Tenant`, `ServiceApp`, `UserAccount`, `Membership`, `Role`
- 저장소: `TenantRepository`, `ServiceAppRepository`, `UserAccountRepository`, `MembershipRepository`
- 보안: Spring Security 무상태 설정, H2 콘솔 활성(`/h2-console`)
- 토큰: `JwtService`로 Access/Refresh JWT 발급/검증 (HMAC)
- API: `AuthController`의 `/api/auth/signup`, `/api/auth/login`
- 시드: `DataInitializer`로 기본 `tenant=acme`, `service=web` 생성

## 실행
```bash
mvn spring-boot:run
```

요청 예시
```http
POST /api/auth/signup
Content-Type: application/json

{"tenant":"acme","service":"web","email":"user@example.com","password":"pass1234"}
```

응답 예시
```json
{"accessToken":"...","refreshToken":"..."}
```

## 설정 메모
- 운영에서는 `app.jwt.hmac-secret`을 외부 비밀 저장소로 관리하세요.
- 기본 DB는 H2(in-memory), JPA `ddl-auto=update`.
