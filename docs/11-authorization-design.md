# 11단계 — 조직과 권한 모델 설계

> 진행 상태: **계획됨**
>
> 선행 조건: Realm Role과 Client Role을 Token에서 확인할 수 있어야 한다.

## 목표

사용자별로 권한을 직접 붙이는 방식을 넘어 Group, Role과 Client Scope를 이용해 확장 가능한 권한 구조를 설계한다.

## 예정 실습

1. 업무 기능과 권한 목록 작성
2. Realm Role과 Client Role의 경계 결정
3. 부서 또는 조직을 Group 계층으로 구성
4. Group에 Role Mapping 적용
5. 사용자 Group 가입과 권한 상속 확인
6. Composite Role 구성
7. Default Role과 Default Group 검토
8. Client Scope와 Role Scope Mapping 제한
9. Protocol Mapper로 필요한 Claim 추가
10. Token 크기와 최소 권한 점검
11. 관리자 권한 위임 모델 검토

## 권장 모델링 원칙

```text
Group = 사용자가 어디에 속하는가
Role  = 사용자가 무엇을 할 수 있는가
Claim = 애플리케이션에 어떤 정보를 전달하는가
```

예시:

```text
Group
└── /departments/development

Realm Role
└── employee

Client Role: order-api
├── order-read
├── order-create
└── order-approve
```

## 산출물

- 권한 매트릭스
- Group 계층도
- Realm/Client Role 명명 규칙
- Token Claim 계약
- API endpoint별 필요 Role 목록

## 완료 기준

- [ ] 사용자에게 Role을 무작정 직접 할당하지 않는 구조가 있다.
- [ ] 조직과 권한이 Group과 Role로 구분된다.
- [ ] 애플리케이션별 권한이 Client Role로 격리된다.
- [ ] Token에 필요한 Role과 Claim만 포함된다.
- [ ] 권한 변경이 API 접근 결과에 반영된다.
- [ ] 권한 구조를 문서로 설명할 수 있다.

## 공식 문서 범위

- Assigning permissions using roles and groups
- Composite roles
- Role scope mappings
- Groups compared to roles
- Client scopes
- OIDC token mappings
- Delegating realm administration

공식 문서:

- https://www.keycloak.org/docs/latest/server_admin/

## 다음 단계

12단계에서 사내 계정 저장소나 외부 로그인 공급자를 Keycloak에 연결한다.
