# Keycloak Hands-on

> 현재 과정: **3단계 — Realm 이해와 실습 Realm 생성**

이 저장소는 Keycloak을 Docker Compose로 실행하고, Realm·User·Client·Role·OIDC 토큰을 순서대로 실습하기 위한 학습 환경이다.

## 실습 진행 원칙

- Docker 이미지 다운로드, 컨테이너 실행, 명령어 입력, Admin Console 설정은 학습자가 직접 수행한다.
- 안내자는 명령어, 설정값, 개념, 예상 결과, 확인 방법만 설명한다.
- 안내자는 학습자의 명시적인 요청이 없는 한 명령을 대신 실행하거나 Keycloak 설정을 변경하지 않는다.
- 각 단계는 학습자가 실행 결과를 확인한 후 다음 단계로 진행한다.
- 문제가 발생하면 학습자가 오류 메시지나 화면 상태를 전달하고, 안내자는 원인과 해결 절차를 설명한다.
- 모든 단계에서 현재 진행 단계를 표시하고 관련 Keycloak 공식 문서 위치를 함께 제공한다.
- 대화에서 진행한 설명과 실습은 `docs` 디렉터리에 단계별 한국어 문서로 누적한다.
- 각 단계 문서에는 개념, 명령어, 명령어 해설, 예상 결과, 오류 대응, 공식 문서 위치를 기록한다.

## 학습 문서

| 단계 | 주제 | 상태 |
|---|---|---|
| [1단계](docs/01-docker-images.md) | Docker 기초와 Keycloak 이미지 다운로드 | 완료 |
| [2단계](docs/02-docker-compose.md) | Docker Compose로 컨테이너 실행 | 완료 |
| [3단계](docs/03-realm.md) | Admin Console과 Realm | 진행 중 |
| [4단계](docs/04-user-credential-session.md) | User, Credential, Session | 예정 |
| [5단계](docs/05-oidc-client.md) | OIDC Client 등록 | 예정 |
| [6단계](docs/06-authorization-code-jwt.md) | Authorization Code Flow와 JWT | 예정 |
| [7단계](docs/07-roles.md) | Realm Role과 Client Role | 예정 |
| [8단계](docs/08-production.md) | 운영 환경과 프로젝트 적용 | 예정 |

## 실무 확장 과정

기본 과정 이후에는 실제 프로젝트 투입을 목표로 다음 순서로 진행한다.

| 단계 | 주제 | 상태 |
|---|---|---|
| [9단계](docs/09-application-integration.md) | 주문 관리 시스템 애플리케이션과 API 연동 | 계획됨 |
| [10단계](docs/10-authentication-security.md) | 인증 보안과 MFA | 계획됨 |
| [11단계](docs/11-authorization-design.md) | 조직과 권한 모델 설계 | 계획됨 |
| [12단계](docs/12-identity-federation.md) | LDAP 및 외부 Identity Provider 연동 | 계획됨 |
| [13단계](docs/13-production-operation.md) | 운영 배포, 관측성, 백업과 업그레이드 | 계획됨 |

### 과정 완료 기준

13단계까지 완료하면 다음 작업을 직접 수행할 수 있는 상태를 목표로 한다.

- Keycloak 기반 OIDC 로그인을 애플리케이션에 연결
- API에서 JWT를 검증하고 Role 기반 접근 제어 구현
- MFA, Password Policy, Session과 Token 정책 설정
- Group, Realm Role, Client Role 기반 권한 모델 설계
- LDAP 또는 외부 로그인 연동 구조 이해
- 운영용 Keycloak 이미지 배포와 장애 복구 절차 수립

## 전체 과정

- [ ] 1단계: Docker로 Keycloak과 PostgreSQL 실행
- [ ] 2단계: Admin Console과 Realm 이해
- [ ] 3단계: User, Credential, Session 이해
- [ ] 4단계: OIDC Client 등록
- [ ] 5단계: Authorization Code Flow로 로그인
- [ ] 6단계: Access Token과 JWT 해부
- [ ] 7단계: Realm Role과 Client Role 적용
- [ ] 8단계: 운영 환경과 프로젝트 적용 포인트

## 1단계 — 실행

PowerShell에서 다음 명령을 실행한다.

```powershell
Copy-Item .env.example .env
docker compose up -d
docker compose ps
docker compose logs -f keycloak
```

로그에 서버가 시작되었다는 메시지가 보이면 `Ctrl+C`로 로그 보기만 종료한다. 컨테이너는 계속 실행된다.

- Admin Console: http://localhost:8080/admin/
- Keycloak 홈: http://localhost:8080/
- Health: http://localhost:9000/health/ready
- Metrics: http://localhost:9000/metrics
- 관리자 계정: `.env`의 `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD`

## 구성 읽기

`start-dev`는 개발과 학습을 위한 실행 모드다. HTTP 허용 등 편리하지만 안전하지 않은 기본값이 있으므로 운영에서 사용하면 안 된다.

`KC_BOOTSTRAP_ADMIN_USERNAME`과 `KC_BOOTSTRAP_ADMIN_PASSWORD`는 최초 관리자 계정을 만든다.

`KC_DB*` 설정은 Keycloak이 내부 개발용 DB 대신 PostgreSQL을 사용하게 한다. Realm, 사용자, Client 설정은 Docker 볼륨 `keycloak_postgres_data`에 보존된다.

포트 `8080`은 로그인 및 Admin Console용이고, `9000`은 health/metrics 관리 인터페이스용이다.

## 종료와 초기화

일반 종료:

```powershell
docker compose down
```

데이터까지 완전히 초기화:

```powershell
docker compose down -v
```

`-v`는 Realm과 사용자 등 실습 데이터를 삭제하므로 의도적으로 처음부터 다시 시작할 때만 사용한다.

## 공식 문서 매핑

| 실습 내용 | Keycloak 공식 가이드 |
|---|---|
| Docker로 최초 실행 | Getting started → Docker → Start Keycloak |
| `start-dev` | Server → Running Keycloak in a container → Trying Keycloak in development mode |
| 최초 관리자 환경 변수 | Server → Running Keycloak in a container → Provide initial admin credentials when running in a container |
| PostgreSQL 연결 환경 변수 | Server → Running Keycloak in a container → Relevant options (`db`, `db-url`, `db-username`, `db-password`) |
| 메모리 제한 | Server → Running Keycloak in a container → Specifying different memory settings |
| Health 및 Metrics | Server → Running Keycloak in a container → Relevant options (`health-enabled`, `metrics-enabled`) |

공식 문서:

- https://www.keycloak.org/getting-started/getting-started-docker
- https://www.keycloak.org/server/containers
- https://www.keycloak.org/guides
