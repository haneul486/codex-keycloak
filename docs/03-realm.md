# 3단계 — Realm 이해와 실습 Realm 생성

> 진행 상태: **진행 중**
>
> 실습 원칙: Admin Console 조작과 확인은 학습자가 직접 수행한다.

## 이번 단계의 목표

1. Realm이 무엇인지 설명할 수 있다.
2. `master` Realm의 용도를 이해한다.
3. 실습 전용 Realm을 생성한다.
4. Realm별 사용자와 설정이 격리되는 것을 확인한다.
5. Realm의 OpenID Connect endpoint를 확인한다.

## 1. Realm이란?

Realm은 사용자, 인증 정보, Role, Group, Client와 인증 정책을 관리하는 **독립된 보안 영역**이다.

공식 Getting Started 문서는 Realm을 Tenant에 대응되는 개념으로 설명한다. 하나의 Keycloak 서버 안에 여러 Realm을 만들 수 있지만 각 Realm의 데이터와 인증 영역은 서로 격리된다.

```text
Keycloak 서버
├── master Realm
│   └── Keycloak 서버 관리용 관리자
├── hands-on Realm
│   ├── 사용자
│   ├── 애플리케이션(Client)
│   ├── Role과 Group
│   └── 로그인 및 토큰 정책
└── 다른 Realm
    └── 별도의 사용자와 설정
```

예를 들어 같은 `alice`라는 이름의 사용자가 Realm A와 Realm B에 각각 존재할 수 있다. 두 사용자는 이름만 같을 뿐 서로 다른 계정이다.

## 2. `master` Realm의 역할

Keycloak을 처음 실행하면 `master` Realm이 기본으로 존재한다. 현재 로그인한 `admin` 계정도 `master` Realm의 관리 계정이다.

`master` Realm은 다음 용도로 사용한다.

- Keycloak 서버 전체 관리
- 다른 Realm 생성 및 관리
- 서버 수준 관리자 계정 관리

일반 애플리케이션의 사용자와 Client를 `master` Realm에 넣지 않는다. Keycloak 공식 Getting Started 가이드도 `master`는 Keycloak 관리 용도로만 사용하라고 안내한다.

```text
master = Keycloak을 관리하는 영역
hands-on = 우리가 만들 애플리케이션의 인증 영역
```

## 3. 실습 Realm 생성

브라우저에서 Admin Console을 연다.

```text
http://localhost:8080/admin/
```

로그인이 풀렸다면 다음 학습용 관리자 계정으로 로그인한다.

```text
Username: admin
Password: admin
```

화면에서 다음 순서로 진행한다.

1. 왼쪽 위의 현재 Realm이 `master`인지 확인한다.
2. 왼쪽 메뉴에서 **Manage realms**를 선택한다.
3. **Create realm**을 선택한다.
4. Realm name에 다음 값을 입력한다.

```text
hands-on
```

5. **Enabled**가 `On`인지 확인한다.
6. **Create**를 선택한다.

공식 Getting Started 문서는 예제 이름으로 `myrealm`을 사용한다. 이 실습에서는 학습 자료와 구분하기 쉽도록 `hands-on`을 사용한다. 이름만 다르고 개념과 절차는 같다.

## 4. 생성 결과 확인

생성 후 왼쪽 위 Current realm이 다음처럼 표시되어야 한다.

```text
hands-on
```

브라우저 주소에도 Realm 이름이 포함될 수 있다.

```text
.../admin/master/console/#/hands-on/...
```

여기서 URL의 `master`는 Admin Console에 로그인한 관리자 계정의 Realm이고, `hands-on`은 현재 관리 중인 대상 Realm이다. 둘이 함께 보여도 오류가 아니다.

## 5. Realm 격리 확인

`hands-on` Realm에서 왼쪽 메뉴의 **Users**를 연다.

새 Realm에는 우리가 만든 사용자가 없으므로 사용자 목록이 비어 있는 것이 정상이다. `master` Realm의 `admin` 사용자가 보이지 않는 것도 정상이다.

다시 왼쪽 위 Realm 선택기를 이용해 `master`로 이동하고 **Users**를 확인하면 관리 계정이 존재한다.

확인 후 다시 `hands-on` Realm으로 돌아온다.

이 실습으로 다음을 확인할 수 있다.

```text
master의 admin 사용자
        ≠
hands-on Realm의 사용자
```

Realm마다 사용자, Role, Group, Client와 인증 설정이 독립적으로 관리된다.

## 6. Realm Settings 둘러보기

`hands-on` Realm에서 **Realm settings**를 연다. 이번 단계에서는 값을 변경하지 않고 위치만 확인한다.

확인할 항목:

- **General**: Realm 이름, Enabled 상태
- **Login**: 사용자 등록, 비밀번호 찾기, Remember Me
- **Email**: 인증 메일 발송을 위한 SMTP
- **Themes**: 로그인 및 계정 화면의 모양
- **Localization**: 다국어 지원
- **Tokens**: 토큰과 인증 코드의 유효 시간
- **Sessions**: 사용자 세션의 유효 시간
- **Keys**: 토큰 서명과 검증에 사용하는 Key
- **Events**: 로그인 및 관리자 작업 감사 기록

현재는 기본값을 유지한다. 각 설정은 관련 실습 단계에서 목적을 이해한 후 변경한다.

## 7. OpenID Connect endpoint 확인

Keycloak은 Realm마다 서로 다른 OIDC endpoint를 제공한다.

PowerShell에서 다음 조회 명령을 실행한다.

```powershell
Invoke-RestMethod http://localhost:8080/realms/hands-on/.well-known/openid-configuration
```

이 명령은 데이터를 변경하지 않고 Realm이 공개하는 OIDC 설정 정보를 조회한다.

결과에서 다음과 같은 필드를 확인한다.

```text
issuer
authorization_endpoint
token_endpoint
userinfo_endpoint
end_session_endpoint
jwks_uri
```

핵심 URL 구조:

```text
http://localhost:8080/realms/{realm-name}
```

`hands-on`의 issuer는 다음과 같다.

```text
http://localhost:8080/realms/hands-on
```

애플리케이션은 이 issuer와 endpoint 정보를 이용해 어느 Keycloak Realm을 신뢰하고 로그인할지 결정한다.

## 8. Realm Enabled 실험

이번에는 동작 원리를 확인하기 위해 Realm을 잠시 비활성화했다가 복구한다.

1. `hands-on`의 **Realm settings → General**로 이동한다.
2. **Enabled**를 `Off`로 변경하고 저장한다.
3. 다음 명령을 다시 실행한다.

```powershell
Invoke-RestMethod http://localhost:8080/realms/hands-on/.well-known/openid-configuration
```

Realm이 비활성화되면 정상적인 인증 Realm으로 사용할 수 없다는 오류 응답이 발생한다.

실험 후 반드시:

1. `master` Realm으로 전환한다.
2. `hands-on` Realm의 Realm settings로 이동한다.
3. **Enabled**를 다시 `On`으로 변경한다.
4. OIDC 설정 조회가 다시 성공하는지 확인한다.

Realm을 비활성화한 상태에서는 해당 Realm을 통한 로그인이 막히므로 복구를 잊지 않는다.

## 자주 발생하는 문제

### `hands-on`이 아니라 `master`에 설정하고 있음

설정을 변경하기 전 항상 왼쪽 위의 Current realm을 확인한다.

```text
Current realm: hands-on
```

### Realm을 비활성화한 뒤 관리할 수 없음

`master` Realm의 관리자 계정으로 로그인했으므로 Realm 선택기에서 `master`로 돌아간 뒤 비활성화된 Realm을 다시 활성화할 수 있다.

### OIDC 설정 조회 실패

확인 순서:

1. Realm 이름 철자가 정확히 `hands-on`인지 확인
2. Realm의 Enabled가 `On`인지 확인
3. `docker compose ps`에서 Keycloak이 실행 중인지 확인
4. URL이 `/realms/hands-on/.well-known/openid-configuration`인지 확인

## 완료 체크

- [ ] Realm과 Tenant의 관계를 이해했다.
- [ ] `master` Realm을 애플리케이션용으로 사용하지 않는 이유를 이해했다.
- [ ] `hands-on` Realm을 생성했다.
- [ ] Current realm이 `hands-on`인지 확인했다.
- [ ] `master`와 `hands-on`의 사용자 목록이 격리된 것을 확인했다.
- [ ] Realm settings의 주요 메뉴를 둘러봤다.
- [ ] OIDC discovery endpoint를 조회했다.
- [ ] Enabled 실험 후 Realm을 다시 활성화했다.

## Keycloak 공식 문서 대응

| 학습 내용 | Keycloak 공식 가이드 위치 |
|---|---|
| Realm을 Tenant로 이해 | Getting started → Docker → Create a realm |
| `master` Realm 용도 | Getting started → Docker → Create a realm |
| Realm 핵심 개념과 격리 | Server Administration Guide → Core concepts and terms → realms |
| Realm 생성 | Server Administration Guide → Configuring realms → Creating a realm |
| Realm 관리 화면 | Server Administration Guide → Configuring realms → Using the Admin Console |
| Realm별 OIDC endpoint | Server Administration Guide → SSO protocols → OpenID Connect → Keycloak server OIDC URI endpoints |

공식 문서:

- [Getting started with Keycloak on Docker — Create a realm](https://www.keycloak.org/getting-started/getting-started-docker#_create_a_realm)
- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)

## 다음 단계

Realm 생성과 OIDC endpoint 확인이 끝나면 4단계에서 `hands-on` Realm에 사용자를 만들고 Password, Temporary credential, Account Console, Session을 실습한다.
