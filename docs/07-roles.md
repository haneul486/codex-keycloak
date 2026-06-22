# 7단계 — Realm Role과 Client Role

> 진행 상태: **예정**
>
> 선행 조건: Access Token을 발급하고 Claim을 확인할 수 있어야 한다.

## 이번 단계의 목표

1. 인증과 인가의 차이를 이해한다.
2. Realm Role과 Client Role을 구분한다.
3. 사용자에게 Role을 할당한다.
4. Access Token의 Role Claim을 확인한다.
5. Group과 Role의 사용 목적을 구분한다.

## 인증과 인가

```text
인증(Authentication) = 누구인가?
인가(Authorization)  = 무엇을 할 수 있는가?
```

로그인 성공은 인증이다. `admin` Role을 가진 사용자만 관리 API를 호출하게 하는 것은 인가다.

## Realm Role과 Client Role

```text
Realm Role
└── Realm 전반에서 의미가 있는 역할

Client Role
└── 특정 Client/Application 안에서만 의미가 있는 역할
```

예:

```text
Realm Role: employee
hands-on-api Client Role: order-read, order-write
admin-console Client Role: user-manage
```

모든 권한을 Realm Role로 만들면 애플리케이션 경계가 흐려질 수 있다. 특정 API의 권한은 해당 Client Role로 표현하는 편이 명확하다.

## 실습 1 — Realm Role 생성

`hands-on` Realm에서:

1. **Realm roles**
2. **Create role**
3. Role name:

```text
member
```

4. 저장

## 실습 2 — Client Role 생성

`hands-on-app` Client에서:

1. **Clients → hands-on-app**
2. **Roles**
3. 다음 Role을 각각 생성

```text
profile-read
profile-write
```

## 실습 3 — 사용자에게 Role 할당

`student` 사용자에서:

1. **Role mapping**
2. **Assign role**
3. `member` Realm Role 할당
4. `hands-on-app`의 `profile-read` Client Role 할당

`profile-write`는 아직 할당하지 않는다.

## 실습 4 — Token Claim 확인

새로 로그인해 Access Token을 다시 발급한다. 이미 발급된 Token은 Role을 변경해도 내용이 자동 갱신되지 않는다.

예상 Claim 형태:

```json
{
  "realm_access": {
    "roles": ["member"]
  },
  "resource_access": {
    "hands-on-app": {
      "roles": ["profile-read"]
    }
  }
}
```

기본 Role이나 내부 Role이 함께 표시될 수 있다.

`profile-write`가 Token에 없는 것을 확인한 뒤 사용자에게 할당하고 새 Token에서 추가되는지 비교한다.

## Role Scope Mapping

사용자에게 Role이 있다고 해서 모든 Client의 모든 Token에 무조건 포함되는 것은 아니다. Client Scope와 Role Scope Mapping이 Token에 노출할 Role 범위를 제어한다.

```text
사용자가 가진 Role
        ∩
Client가 요청/허용한 Role Scope
        =
Token에 포함될 Role
```

이는 최소 권한 원칙과 Token 크기 제한에 중요하다.

## Group과 Role 비교

```text
Role  = 권한 또는 책임의 이름
Group = 사용자를 조직적으로 묶는 단위
```

예:

```text
Group: /departments/development
Group에 연결된 Role: member, profile-read
```

사용자를 Group에 넣으면 Group의 Role Mapping을 상속받게 할 수 있다. 사용자 수가 많을 때 Role을 개별 할당하는 것보다 관리하기 쉽다.

## 애플리케이션 인가 원칙

API는 Access Token의 서명과 표준 Claim을 먼저 검증한 뒤 필요한 Role을 확인한다.

```text
Token 검증 실패 → 401 Unauthorized
Token은 유효하지만 Role 부족 → 403 Forbidden
```

프론트엔드에서 버튼을 숨기는 것만으로 권한을 보호할 수 없다. 최종 권한 검사는 반드시 서버/API에서도 수행한다.

## 완료 체크

- [ ] 인증과 인가의 차이를 설명할 수 있다.
- [ ] `member` Realm Role을 생성했다.
- [ ] Client Role 두 개를 생성했다.
- [ ] `student`에게 일부 Role을 할당했다.
- [ ] 새 Access Token에서 Role Claim을 확인했다.
- [ ] 기존 Token이 자동 변경되지 않는 것을 이해했다.
- [ ] Group과 Role의 차이를 이해했다.
- [ ] 401과 403의 차이를 이해했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| Role 개념 | Server Administration Guide → Core concepts and terms → roles |
| Realm Role 생성 | Assigning permissions using roles and groups → Creating a realm role |
| Client Role | Assigning permissions using roles and groups → Client roles |
| 사용자 Role 할당 | Assigning permissions using roles and groups → Assigning role mappings |
| Role Scope | Assigning permissions using roles and groups → Role scope mappings |
| Group 비교 | Assigning permissions using roles and groups → Groups → Groups compared to roles |
| Token Role Claim | Managing OpenID Connect clients → Role mappings in the token |

공식 문서:

- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)

## 다음 단계

8단계에서는 현재 `start-dev` 구성을 운영 환경으로 가져갈 때 필요한 HTTPS, Hostname, Reverse Proxy, Secret, DB, Health, Backup과 Realm Export를 정리한다.
