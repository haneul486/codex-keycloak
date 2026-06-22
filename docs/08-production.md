# 8단계 — 운영 환경과 프로젝트 적용

> 진행 상태: **예정**
>
> 이 단계의 목적은 로컬 실습 구성을 그대로 운영에 배포하지 않도록 차이를 이해하는 것이다.

## 이번 단계의 목표

1. `start-dev`와 운영 모드의 차이를 이해한다.
2. HTTPS, Hostname, Reverse Proxy 설정의 필요성을 이해한다.
3. 관리자 계정과 DB 비밀번호를 안전하게 관리한다.
4. Health, Metrics, Log와 Event 감사 항목을 구분한다.
5. DB 백업과 Realm Export의 차이를 이해한다.
6. 실제 프로젝트 통합 체크리스트를 만든다.

## 개발 구성과 운영 구성 비교

| 항목 | 현재 실습 | 운영 권장 방향 |
|---|---|---|
| 실행 모드 | `start-dev` | 최적화 Build 후 `start` |
| HTTP | localhost HTTP | 외부 HTTPS |
| Hostname | 동적/로컬 | 명시적 공개 Hostname |
| DB | 단일 로컬 PostgreSQL | 관리형 또는 HA PostgreSQL |
| 비밀번호 | `.env` 학습값 | Secret Manager/Vault |
| Admin Console | 로컬 접근 | 별도 Hostname 또는 접근 제한 |
| 백업 | Docker Volume | DB 정기 백업과 복구 훈련 |
| 관측성 | 로컬 Health/Metrics | 모니터링과 중앙 로그 연동 |

## 1. `start-dev`를 운영에서 사용하지 않는 이유

개발 모드는 빠른 시작을 위해 안전하지 않거나 느슨한 기본값을 사용한다. 운영에서는 Keycloak의 Build 단계에서 DB Vendor와 기능을 최적화한 이미지로 만든 뒤 `start`로 실행한다.

개념적인 Containerfile:

```dockerfile
FROM quay.io/keycloak/keycloak:26.6.3 AS builder
ENV KC_DB=postgres
WORKDIR /opt/keycloak
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:26.6.3
COPY --from=builder /opt/keycloak/ /opt/keycloak/
ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]
CMD ["start"]
```

실제 운영 파일은 인프라 환경과 배포 방식을 확정한 뒤 작성한다.

## 2. HTTPS와 Hostname

OIDC Token의 `iss`, Redirect URI, Cookie 보안은 공개 URL과 밀접하게 연결된다.

운영 예:

```text
https://auth.example.com
```

Keycloak에 외부에서 보이는 Hostname을 명확히 알려야 한다.

```text
KC_HOSTNAME=https://auth.example.com
```

TLS를 Keycloak에서 직접 종료할지, Load Balancer/Reverse Proxy에서 종료할지 결정해야 한다.

## 3. Reverse Proxy

일반적인 운영 구조:

```text
사용자
  ↓ HTTPS
Load Balancer / Reverse Proxy
  ↓ 내부 네트워크
Keycloak
  ↓
PostgreSQL
```

Proxy Header 설정을 잘못하면 잘못된 Redirect URL, HTTPS 혼합, Origin 검증 실패 또는 보안 문제가 발생할 수 있다. 사용하는 Proxy가 전달하는 `Forwarded` 또는 `X-Forwarded-*` 형식에 맞춰 설정한다.

Admin Console과 관리 endpoint를 인터넷에 불필요하게 공개하지 않는다. 관리 인터페이스 포트 `9000`도 외부 공개 대상이 아니다.

## 4. Secret 관리

운영에서 Git에 저장하지 않을 값:

- Bootstrap 관리자 비밀번호
- DB 비밀번호
- Confidential Client Secret
- SMTP 비밀번호
- 외부 Identity Provider Secret
- Key Store 비밀번호

`.env`는 로컬 개발 편의 기능이지 운영 Secret Manager의 대체품이 아니다. 배포 플랫폼의 Secret 기능, Vault 또는 클라우드 Secret Manager를 사용한다.

## 5. DB와 Connection Pool

운영 DB에서는 다음을 결정한다.

- DB 인스턴스 크기와 고가용성
- Connection Pool 크기
- 최대 Connection 수
- TLS 연결
- 백업 주기와 보관 기간
- 장애 복구 목표(RPO/RTO)
- Keycloak 업그레이드 전 Snapshot

Keycloak Container와 DB의 생명주기를 분리한다. Keycloak Pod/Container가 교체되어도 DB 데이터는 유지되어야 한다.

## 6. Health, Metrics, Log, Event

```text
Health  = 프로세스가 살아 있고 요청 준비가 되었는가
Metrics = 성능과 상태 수치를 관찰
Log     = 서버 동작과 오류 기록
Event   = 로그인 및 관리자 작업 감사 기록
```

운영에서는:

- Startup/Liveness/Readiness Probe 구분
- Metrics 수집 시스템 연결
- 중앙 로그 수집과 민감 정보 마스킹
- Login Event 및 Admin Event 보존 정책
- 실패 로그인과 Brute Force 탐지

를 검토한다.

## 7. 백업과 Realm Export

### DB 백업

사용자, Credential, Session 관련 영속 데이터와 전체 서버 상태를 복구하기 위한 주된 수단이다.

### Realm Export

Realm 설정을 코드처럼 보관하거나 다른 환경으로 옮기는 데 유용하다.

```text
DB Backup   = 운영 장애 복구 중심
Realm Export = 설정 이동·초기화·버전 관리 중심
```

Realm Export만을 전체 운영 백업으로 간주하지 않는다. Credential과 사용자 Export 정책에는 보안 및 규모 제약도 고려한다.

## 8. 환경 분리

환경마다 별도의 Realm만 둘지, Keycloak 인스턴스 자체를 분리할지 결정한다.

권장 출발점:

```text
개발 Keycloak 인스턴스
테스트 Keycloak 인스턴스
운영 Keycloak 인스턴스
```

운영과 비운영을 같은 Keycloak 인스턴스에 Realm만 나눠 넣으면 장애 범위, 관리자 권한, 리소스와 변경 관리가 결합된다.

환경별 설정 예:

```text
.env.dev
.env.test
.env.prod
```

운영 Secret은 파일로 커밋하지 않는다.

## 9. 실제 프로젝트 통합 체크리스트

### Keycloak/인프라

- [ ] 공개 Hostname과 HTTPS 방식 결정
- [ ] Reverse Proxy 및 Proxy Header 설정
- [ ] 운영 DB와 백업/복구 절차
- [ ] Secret 관리 방식
- [ ] Admin Console 접근 제한
- [ ] Health, Metrics, Log 수집
- [ ] Upgrade와 Rollback 절차

### Client

- [ ] Client 유형(Public/Confidential) 결정
- [ ] 정확한 Redirect URI 등록
- [ ] Web Origin 최소화
- [ ] Authorization Code + PKCE 사용
- [ ] 불필요한 Flow 비활성화
- [ ] Logout Redirect URI 검토

### API

- [ ] JWT Signature 검증
- [ ] Issuer 검증
- [ ] Audience 검증
- [ ] Expiration 검증
- [ ] Realm/Client Role 기반 인가
- [ ] 401/403 응답 구분

### 브라우저 애플리케이션

- [ ] Token 저장 위치와 XSS 위험 검토
- [ ] Refresh Token 정책
- [ ] 로그인/로그아웃 및 세션 만료 UX
- [ ] 프론트엔드 표시 제어 외에 API 권한 검사

## 완료 체크

- [ ] `start-dev`가 운영용이 아닌 이유를 설명할 수 있다.
- [ ] 공개 Hostname과 HTTPS의 중요성을 이해했다.
- [ ] Reverse Proxy와 관리 포트 공개 범위를 이해했다.
- [ ] `.env`와 운영 Secret Manager의 차이를 이해했다.
- [ ] DB 백업과 Realm Export의 차이를 이해했다.
- [ ] Health, Metrics, Log, Event를 구분했다.
- [ ] 실제 프로젝트의 Client/API 통합 항목을 정리했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| 운영 전 필수 설정 | Server Guide → Configuring Keycloak for production |
| 최적화 이미지 | Server Guide → Running Keycloak in a container → Writing your optimized Keycloak Containerfile |
| DB | Server Guide → Configuring the database |
| Hostname | Server Guide → Configuring the hostname |
| Proxy | Server Guide → Configuring a reverse proxy |
| Health/Metrics | Observability → Health checks / Metrics |
| Realm Import/Export | Server Guide → Importing and exporting realms |
| 보안 위협 | Server Administration Guide → Mitigating security threats |
| Event 감사 | Server Administration Guide → Configuring auditing to track events |

공식 문서:

- [Configuring Keycloak for production](https://www.keycloak.org/server/configuration-production)
- [Running Keycloak in a container](https://www.keycloak.org/server/containers)
- [Configuring the database](https://www.keycloak.org/server/db)
- [Configuring the hostname](https://www.keycloak.org/server/hostname)
- [Configuring a reverse proxy](https://www.keycloak.org/server/reverseproxy)
- [Importing and exporting realms](https://www.keycloak.org/server/importExport)
- [Keycloak health checks](https://www.keycloak.org/observability/health)
- [Keycloak metrics](https://www.keycloak.org/observability/metrics-for-troubleshooting)
- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)

## 과정 완료 후 확장 학습

- TOTP 또는 Passkey 기반 MFA
- LDAP/Active Directory User Federation
- Google/GitHub Identity Brokering
- Client Scope와 Protocol Mapper
- Fine-grained Admin Permissions
- Keycloak Authorization Services
- Theme과 SPI 확장
