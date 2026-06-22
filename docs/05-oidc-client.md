# 5단계 — OpenID Connect Client 등록

> 진행 상태: **예정**
>
> 선행 조건: `hands-on` Realm과 로그인 가능한 `student` 사용자가 있어야 한다.

## 이번 단계의 목표

1. Keycloak에서 Client가 무엇인지 이해한다.
2. OpenID Connect와 OAuth 2.0의 역할 차이를 이해한다.
3. 브라우저 실습용 Public Client를 등록한다.
4. Redirect URI와 Web Origin이 왜 필요한지 이해한다.
5. Client 설정을 안전하게 제한한다.

## 핵심 개념

Keycloak의 Client는 Keycloak에 인증을 요청하거나 토큰을 받아 사용하는 애플리케이션 또는 서비스다.

```text
사용자 → 애플리케이션(Client) → Keycloak
                  인증 요청 ← 로그인/토큰
```

- OAuth 2.0: API 접근 권한을 위임하는 표준
- OpenID Connect: OAuth 2.0 위에 사용자 로그인과 신원 정보를 추가한 표준

## Public Client와 Confidential Client

```text
Public Client
└── 브라우저 SPA, 모바일 앱처럼 Secret을 안전하게 숨길 수 없음

Confidential Client
└── 서버 애플리케이션처럼 Secret을 안전하게 보관할 수 있음
```

이번 단계에서는 별도 백엔드 없이 흐름을 관찰하기 위해 Public Client를 사용한다. Public Client에는 Client Secret을 넣지 않고 Authorization Code Flow와 PKCE를 조합한다.

## 실습 1 — Client 생성

Admin Console에서 Current realm이 `hands-on`인지 확인한다.

1. **Clients**
2. **Create client**
3. General Settings:

```text
Client type: OpenID Connect
Client ID: hands-on-app
```

4. Capability config:

```text
Client authentication: Off
Authorization: Off
Standard flow: On
Direct access grants: Off
Implicit flow: Off
```

5. Login settings:

```text
Root URL: http://localhost:3000
Home URL: http://localhost:3000
Valid redirect URIs: http://localhost:3000/*
Web origins: http://localhost:3000
```

UI 버전에 따라 입력 단계와 항목 위치가 조금 다를 수 있다.

## 설정 해설

### Client authentication: Off

Public Client로 사용한다는 뜻이다. 브라우저 JavaScript에 Secret을 넣으면 누구나 볼 수 있으므로 Secret으로 Client를 인증하지 않는다.

### Standard flow: On

OIDC Authorization Code Flow를 허용한다.

### Direct access grants: Off

애플리케이션이 사용자 비밀번호를 직접 받아 Token endpoint로 전달하는 방식을 끈다. 새 프로젝트에서는 브라우저 Redirect 기반 로그인을 우선한다.

### Implicit flow: Off

토큰을 브라우저 Redirect URL로 바로 반환하는 구형 흐름을 사용하지 않는다.

### Valid redirect URIs

로그인 후 Keycloak이 브라우저를 돌려보낼 수 있는 허용 목록이다. 공격자가 임의 사이트로 인증 결과를 보내지 못하게 한다.

운영 환경에서 다음처럼 광범위한 Wildcard를 사용하지 않는다.

```text
*
https://*.example.com/*
```

가능하면 정확한 Callback URL을 등록한다.

### Web origins

브라우저의 CORS 허용 출처다. Redirect URI와 역할이 다르다.

```text
Redirect URI = 브라우저를 어디로 돌려보낼 수 있는가
Web Origin   = 어느 출처의 JavaScript 요청을 허용하는가
```

## 실습 2 — PKCE 설정 확인

Client의 Advanced settings 또는 Capability 관련 영역에서 PKCE 설정을 찾는다.

가능하다면:

```text
Proof Key for Code Exchange Code Challenge Method: S256
```

PKCE는 Authorization Code를 가로챈 공격자가 토큰으로 교환하지 못하도록 일회성 검증값을 사용한다.

```text
브라우저가 code_verifier 생성
      ↓ 변환
code_challenge를 인증 요청에 포함
      ↓
토큰 교환 시 원본 code_verifier 제출
```

## 실습 3 — OIDC endpoint와 Client 연결 이해

Realm의 discovery endpoint:

```text
http://localhost:8080/realms/hands-on/.well-known/openid-configuration
```

Client ID:

```text
hands-on-app
```

애플리케이션은 보통 `issuer` 또는 discovery URL과 Client ID를 설정해 Keycloak을 연결한다.

## 완료 체크

- [ ] `hands-on-app` Client를 생성했다.
- [ ] Client authentication을 Off로 설정했다.
- [ ] Standard flow만 필요한 상태로 켰다.
- [ ] Direct access grants와 Implicit flow를 껐다.
- [ ] Redirect URI와 Web Origin의 차이를 이해했다.
- [ ] PKCE S256 설정을 확인했다.
- [ ] Public Client에 Secret을 넣지 않는 이유를 이해했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| Client 개념 | Server Administration Guide → Core concepts and terms → clients |
| OIDC Client 생성 | Managing OpenID Connect and SAML Clients → Creating an OpenID Connect client |
| Client 기본/고급 설정 | Managing OpenID Connect clients → Basic configuration / Advanced configuration |
| Authorization Code Flow | SSO protocols → OpenID Connect → OIDC auth flows |
| Redirect URI 보안 | Mitigating security threats → Unspecific redirect URIs / Open redirectors |
| PKCE | Managing OpenID Connect clients 및 Client Policies 관련 PKCE 설정 |

공식 문서:

- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Securing applications and services](https://www.keycloak.org/docs/latest/securing_apps/)

## 다음 단계

6단계에서는 Authorization Code Flow를 실제로 따라가며 Authorization Code, Access Token, ID Token과 Refresh Token의 역할 및 JWT 구조를 확인한다.
