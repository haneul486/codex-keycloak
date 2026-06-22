# 6단계 — Authorization Code Flow와 JWT

> 진행 상태: **예정**
>
> 선행 조건: `student` 사용자와 `hands-on-app` Public Client가 구성되어 있어야 한다.

## 이번 단계의 목표

1. Authorization Code Flow의 전체 순서를 이해한다.
2. Access Token, ID Token, Refresh Token을 구분한다.
3. JWT의 Header, Payload, Signature 구조를 확인한다.
4. Token의 issuer, audience, expiration을 확인한다.
5. 브라우저 애플리케이션에서 PKCE가 필요한 이유를 이해한다.

## 전체 흐름

```text
1. 사용자 → 애플리케이션 접속
2. 애플리케이션 → Keycloak Authorization endpoint로 Redirect
3. 사용자 → Keycloak에서 로그인
4. Keycloak → Redirect URI로 Authorization Code 전달
5. 애플리케이션 → Token endpoint에서 Code를 Token으로 교환
6. 애플리케이션 → Access Token으로 API 호출
```

중요한 점은 애플리케이션이 로그인 화면에서 사용자의 비밀번호를 직접 받지 않는다는 것이다.

## Token의 역할

| Token | 주된 용도 | 주요 소비자 |
|---|---|---|
| ID Token | 로그인한 사용자의 신원 정보 | Client 애플리케이션 |
| Access Token | 보호된 API 접근 권한 | Resource Server/API |
| Refresh Token | 새 Access Token 발급 | Client 애플리케이션 |

ID Token을 API 인증용으로 사용하지 않고, Access Token을 사용자 프로필 표시만을 위한 만능 토큰처럼 사용하지 않는다.

## 실습 방식

실제 진행 시 로컬 Callback 도구 또는 작은 예제 애플리케이션을 추가해 Authorization Code + PKCE 흐름을 관찰한다. 이 단계의 코드는 6단계 시작 시 사용 기술 스택에 맞춰 만든다.

예정 Callback:

```text
http://localhost:3000/callback
```

Client의 Valid redirect URIs에도 정확히 등록한다.

## Authorization 요청에서 볼 값

```text
response_type=code
client_id=hands-on-app
redirect_uri=http://localhost:3000/callback
scope=openid profile email
state=...
code_challenge=...
code_challenge_method=S256
```

- `state`: 요청과 응답을 연결하고 CSRF 공격을 줄이는 값
- `nonce`: ID Token 재사용 공격을 방지하기 위해 사용하는 값
- `code_challenge`: PKCE 검증값
- `scope=openid`: 요청을 OIDC 로그인으로 만드는 필수 Scope

## JWT 구조

JWT는 점(`.`)으로 구분된 세 부분으로 구성된다.

```text
xxxxx.yyyyy.zzzzz
Header.Payload.Signature
```

- Header: 서명 알고리즘과 Key ID
- Payload: Claim
- Signature: 내용이 변조되지 않았음을 검증

Base64URL Decode는 암호 해독이 아니다. Payload는 토큰을 가진 사람이 읽을 수 있으므로 비밀번호나 민감한 비밀을 Claim에 넣지 않는다.

## 반드시 확인할 Claim

```text
iss   = 토큰 발행자
sub   = 사용자의 고유 식별자
aud   = 토큰 대상
azp   = 인증 요청을 시작한 Authorized Party
exp   = 만료 시각
iat   = 발급 시각
scope = 허용된 Scope
```

Keycloak Role은 설정에 따라 다음 Claim에 포함될 수 있다.

```text
realm_access.roles
resource_access.{client-id}.roles
```

## JWKS와 서명 검증

Discovery 문서의 `jwks_uri`는 공개키 목록을 제공한다. API는 JWT Header의 `kid`에 맞는 공개키를 선택해 Signature를 검증한다.

검증 시 최소한 다음을 확인해야 한다.

- Signature
- `iss`
- `aud`
- `exp`
- 허용된 알고리즘

Payload를 Decode한 것만으로 Token 검증이 끝난 것이 아니다.

## Refresh Token 실험

실제 흐름에서 Access Token 만료 전후로 Refresh Token을 사용해 새 Token을 발급하는 과정을 확인한다.

Refresh Token은 Access Token보다 오래 살아 있고 새 Token을 만들 수 있으므로 더 민감하게 취급한다. 브라우저 저장 위치와 XSS 위험을 함께 고려해야 한다.

## 완료 체크

- [ ] Authorization Code Flow의 여섯 단계를 설명할 수 있다.
- [ ] Keycloak 로그인 후 Callback으로 돌아오는 것을 확인했다.
- [ ] Code가 Token으로 교환되는 것을 확인했다.
- [ ] ID/Access/Refresh Token의 역할을 구분했다.
- [ ] JWT 세 부분을 Decode해 확인했다.
- [ ] `iss`, `sub`, `aud`, `exp`를 확인했다.
- [ ] Decode와 Signature 검증의 차이를 이해했다.
- [ ] PKCE의 code verifier/challenge 관계를 확인했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| OIDC 인증 흐름 | Server Administration Guide → SSO protocols → OpenID Connect → OIDC auth flows |
| OIDC endpoint | SSO protocols → OpenID Connect → Keycloak server OIDC URI endpoints |
| Token endpoint와 애플리케이션 연결 | Securing applications and services → OpenID Connect |
| Role Claim | Managing OpenID Connect clients → Role mappings in the token |
| Client Scope | Managing OpenID Connect and SAML Clients → Client scopes |
| Token 보안 | Mitigating security threats → Compromised access and refresh tokens / authorization code |

공식 문서:

- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Securing applications and services](https://www.keycloak.org/docs/latest/securing_apps/)

## 다음 단계

7단계에서는 Realm Role과 Client Role을 만들고 사용자에게 할당한 뒤 Access Token의 Claim이 어떻게 달라지는지 확인한다.
