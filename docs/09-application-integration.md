# 9단계 — 실제 애플리케이션과 API 연동

> 진행 상태: **계획됨**
>
> 확정 기술 스택: React + TypeScript, Spring Boot + Java, PostgreSQL, Keycloak, Docker Compose

## 프로젝트 주제

실습 프로젝트는 **주문 관리 시스템(Order Management System)**으로 구성한다.

```text
고객/직원
   ↓
React 주문 관리 화면
   ↓ Access Token
Spring Boot 주문 API
   ├── 주문 조회
   ├── 주문 생성
   ├── 주문 상태 변경
   └── 관리자 작업
```

단순 로그인 데모가 아니라 실제 업무 기능에 인증과 권한을 적용하는 것이 목표다.

## 확정 기술 스택

```text
Frontend       React + TypeScript + Vite
Backend        Spring Boot + Java
Security       Spring Security OAuth2 Resource Server
Identity       Keycloak
Application DB PostgreSQL
Infrastructure Docker Compose
Backend Test   JUnit + Spring Security Test + Testcontainers
```

현재 Keycloak 자체 DB와 주문 애플리케이션 DB는 논리적으로 분리한다. 로컬 실습에서는 하나의 PostgreSQL 서버에 별도 Database 또는 별도 Container를 사용할 수 있으며, 9단계 진입 시 구성을 확정한다.

## Java를 먼저 사용하는 이유

이번 과정의 중심은 Kotlin 문법이 아니라 다음 인증·인가 개념이다.

- Authorization Code + PKCE
- JWT 검증
- Spring Security Filter Chain
- issuer와 audience 검증
- Realm Role과 Client Role 변환
- API의 401/403 처리

Java를 사용하면 인증 문제와 새로운 언어 문법 문제를 분리할 수 있고, 실제 투입될 Java 프로젝트와도 직접 연결된다.

Kotlin은 주문 관리 시스템의 Java 구현이 안정된 뒤 별도 확장 단계에서 진행한다.

1. Java Entity, Service, Controller, Security 설정 이해
2. 일부 테스트 또는 DTO를 Kotlin으로 변환
3. Null Safety, Data Class, Extension Function 학습
4. 필요하면 백엔드 전체를 Kotlin으로 전환

이 방식은 같은 도메인과 인증 구조를 유지한 채 Java와 Kotlin의 표현 차이를 비교할 수 있다는 장점이 있다.

## 목표

Keycloak 관리 화면 실습을 넘어 실제 애플리케이션에서 로그인, 로그아웃, Token 갱신과 API 권한 검사를 구현한다.

```text
브라우저 애플리케이션
  │ Authorization Code + PKCE
  ▼
Keycloak
  │ Access Token
  ▼
백엔드 API
  ├── Signature 검증
  ├── issuer/audience/expiration 검증
  └── Role 기반 인가
```

## 확정 또는 추후 결정 항목

확정:

- React SPA는 Public Client로 구성한다.
- Authorization Code + PKCE를 사용한다.
- Spring Boot API는 Resource Server로 Access Token을 검증한다.
- 주문 API 권한은 전용 Client Role로 표현한다.

9단계 진입 시 결정:

- SPA 직접 Token 관리 방식과 BFF 방식 중 어느 구조로 확장할지
- 주문 DB를 별도 PostgreSQL Container로 분리할지
- JPA Entity와 API DTO의 상세 모델
- Refresh 및 Logout UX

## 주문 도메인 초안

주요 Entity:

```text
Order
├── id
├── orderNumber
├── customerId
├── status
├── totalAmount
├── createdAt
└── updatedAt
```

주문 상태:

```text
CREATED → PAID → PREPARING → SHIPPED → COMPLETED
    └──────────────────────────────→ CANCELLED
```

초기 API:

```text
GET    /api/orders
GET    /api/orders/{id}
POST   /api/orders
PATCH  /api/orders/{id}/status
DELETE /api/orders/{id}
GET    /api/me
```

권한 초안:

| Client Role | 허용 작업 |
|---|---|
| `order-read` | 주문 목록과 상세 조회 |
| `order-create` | 주문 생성 |
| `order-manage` | 주문 상태 변경 |
| `order-admin` | 주문 취소·삭제 및 관리자 작업 |

프론트엔드에서 버튼을 숨기는 것과 별개로 Spring Boot API가 각 endpoint의 Role을 검사한다.

## 예정 실습

1. 최소 프론트엔드와 API 실행
2. 주문 Entity, Repository, Service와 REST API 구성
3. 개발용 Client와 API Audience 구성
4. Authorization Code + PKCE 로그인
5. 로그인 사용자 정보 표시
6. Access Token으로 주문 API 호출
7. API에서 JWT 검증
8. Realm/Client Role을 Spring Authority로 변환
9. 인증 없음 `401`, 권한 부족 `403` 확인
10. 로그아웃과 Keycloak Session 종료
11. Token 만료와 갱신 동작 확인
12. 자동화된 통합 테스트 작성

## 산출물

- 실행 가능한 예제 애플리케이션
- 기술 스택별 설정 문서
- Keycloak Client 설정값
- 보호 API와 Role 검사 코드
- 로그인·로그아웃·만료 테스트 시나리오

## 완료 기준

- [ ] 사용자가 Keycloak에서 로그인한다.
- [ ] 애플리케이션이 사용자 정보를 표시한다.
- [ ] Access Token으로 보호 API를 호출한다.
- [ ] API가 Token을 신뢰하기 전에 Signature와 Claim을 검증한다.
- [ ] Role 유무에 따라 성공과 403 응답이 구분된다.
- [ ] 로그아웃 후 기존 Session을 사용할 수 없다.
- [ ] 핵심 인증 흐름에 통합 테스트가 있다.

## 공식 문서 범위

- Securing applications and services
- Server Administration Guide → Managing OpenID Connect clients
- Server Administration Guide → OIDC auth flows
- Server Administration Guide → Role mappings in the token

공식 문서:

- https://www.keycloak.org/docs/latest/securing_apps/
- https://www.keycloak.org/docs/latest/server_admin/

## 다음 단계

10단계에서 정상 동작하는 로그인 흐름에 Password Policy, Brute Force Detection과 MFA를 적용한다.
