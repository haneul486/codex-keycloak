# 12단계 — LDAP 및 외부 Identity Provider 연동

> 진행 상태: **계획됨**
>
> 실제 프로젝트 요구에 따라 LDAP 또는 외부 Identity Provider 중 필요한 경로를 우선 진행한다.

## 목표

Keycloak 자체 사용자만 관리하는 구조를 넘어 기존 사내 계정과 외부 로그인 시스템을 연결하는 방법을 이해한다.

## 두 가지 연동 방향

```text
User Federation
└── Keycloak이 LDAP/Active Directory의 사용자를 조회·동기화

Identity Brokering
└── Keycloak이 Google, GitHub, Microsoft 또는 다른 OIDC/SAML IDP에 인증 위임
```

## 경로 A — LDAP/Active Directory

예정 실습:

1. 테스트 LDAP 구성
2. User Federation Provider 추가
3. Connection과 Bind 인증 확인
4. Users DN과 Search Scope 설정
5. Import Users 및 Edit Mode 비교
6. 사용자 동기화
7. LDAP Mapper로 속성과 Group 연결
8. 비밀번호 검증 흐름 확인
9. LDAP 장애 시 영향 확인
10. TLS와 인증서 검증 구성

## 경로 B — 외부 Identity Provider

예정 실습:

1. 테스트용 OIDC 또는 GitHub/Google Provider 준비
2. Keycloak에 Identity Provider 등록
3. Redirect URI 등록
4. 최초 로그인 흐름 확인
5. 외부 사용자 자동 생성
6. Claim과 Attribute Mapping
7. 기존 사용자 계정 연결 정책
8. 외부 Provider Token 처리 검토
9. Broker Logout 확인

## 중요한 설계 질문

- 사용자의 원본 저장소는 어디인가?
- Keycloak에서 사용자 정보를 수정할 수 있는가?
- LDAP 장애 중 기존 사용자는 로그인 가능한가?
- 외부 계정과 기존 계정은 어떤 기준으로 연결하는가?
- 이메일 주소가 같다는 이유만으로 자동 연결해도 안전한가?
- 퇴사나 계정 정지 정보는 언제 반영되는가?

## 완료 기준

- [ ] Federation과 Brokering의 차이를 설명할 수 있다.
- [ ] 선택한 외부 저장소 또는 IDP로 로그인한다.
- [ ] 외부 속성이 Keycloak 사용자에 어떻게 매핑되는지 확인한다.
- [ ] 최초 로그인과 계정 연결 정책을 이해한다.
- [ ] 외부 시스템 장애와 사용자 비활성화 영향을 설명할 수 있다.
- [ ] TLS와 Secret을 안전하게 관리한다.

## 공식 문서 범위

- Using external storage
- LDAP and Active Directory
- Integrating identity providers
- OpenID Connect identity providers
- SAML identity providers
- First login flow
- Mapping claims and assertions

공식 문서:

- https://www.keycloak.org/docs/latest/server_admin/

## 다음 단계

13단계에서 지금까지 만든 구성을 운영 이미지, 배포, 모니터링, 백업과 업그레이드 절차로 완성한다.
