# 4단계 — User, Credential, Account Console과 Session

> 진행 상태: **예정**
>
> 선행 조건: `hands-on` Realm이 생성되어 있고 Enabled 상태여야 한다.

## 이번 단계의 목표

1. User와 Credential의 차이를 이해한다.
2. 실습 사용자를 생성하고 임시 비밀번호를 설정한다.
3. 최초 로그인 시 비밀번호 변경을 경험한다.
4. Account Console에서 자신의 계정과 세션을 확인한다.
5. 관리자가 사용자 세션을 종료해 본다.

## 핵심 개념

```text
User       = 로그인하는 사람을 나타내는 계정
Credential = 그 사람이 맞는지 증명하는 수단
Session    = 인증 성공 후 유지되는 로그인 상태
```

Credential에는 비밀번호뿐 아니라 OTP, Passkey, 인증서 등이 포함될 수 있다.

## 실습 1 — 사용자 생성

Admin Console에서 Current realm이 `hands-on`인지 확인한다.

1. **Users**
2. **Create new user**
3. 다음 값을 입력한다.

```text
Username: student
Email: student@example.com
First name: Keycloak
Last name: Student
Email verified: On
Enabled: On
```

4. **Create**

`Email verified`는 실습 편의를 위해 켠다. 실제 시스템에서는 이메일 링크를 통해 검증하는 것이 일반적이다.

## 실습 2 — 임시 비밀번호 설정

생성한 `student` 사용자의 **Credentials** 탭으로 이동한다.

1. **Set password**
2. Password와 Password confirmation 입력

```text
Password: student123!
Temporary: On
```

3. 저장

`Temporary: On`이면 사용자는 첫 로그인 때 반드시 새 비밀번호를 정해야 한다. 이것은 `Update Password` Required Action으로 이어진다.

> 이 비밀번호는 로컬 학습용이다. 운영 환경에 사용하지 않는다.

## 실습 3 — Account Console 로그인

관리자 계정과 사용자 세션이 섞이지 않도록 시크릿 창이나 다른 브라우저 프로필 사용을 권장한다.

```text
http://localhost:8080/realms/hands-on/account/
```

1. `student` / `student123!`로 로그인
2. 새 비밀번호로 변경
3. Account Console 진입 확인

확인할 메뉴:

- Personal info
- Account security
- Signing in
- Device activity
- Applications

Admin Console은 관리자를 위한 화면이고 Account Console은 일반 사용자가 자신의 계정을 관리하는 화면이다.

## 실습 4 — 세션 확인과 종료

Admin Console의 `hands-on` Realm에서:

1. **Users → student**
2. **Sessions**
3. 활성 세션과 연결된 Client 확인
4. 해당 세션을 Sign out

Account Console을 새로고침했을 때 다시 로그인이 필요하면 정상이다.

```text
인증 성공 → User Session 생성
Client 접속 → User Session 아래 Client Session 생성
관리자 Sign out → 해당 세션 무효화
```

## 선택 실습 — Required Actions 확인

`student` 사용자 상세 화면에서 **Required user actions** 또는 관련 설정을 확인한다.

대표 Required Action:

- Update Password
- Verify Email
- Configure OTP
- Update Profile

Required Action이 남아 있으면 사용자는 로그인 과정에서 해당 작업을 끝내야 한다.

## 자주 발생하는 문제

### 관리자 계정으로 Account Console에 로그인됨

URL에 `/realms/hands-on/`이 포함되어 있는지 확인하고 시크릿 창을 사용한다.

### 최초 로그인에서 비밀번호 변경 화면이 나오지 않음

사용자 Credentials에서 비밀번호를 다시 설정하고 `Temporary`를 `On`으로 했는지 확인한다.

### 이메일 입력 후 사용자 생성이 거부됨

Realm의 User Profile 설정이나 필수 필드를 확인한다. 오류 메시지가 표시한 필드를 먼저 보완한다.

## 완료 체크

- [ ] `student` 사용자를 생성했다.
- [ ] User와 Credential의 차이를 이해했다.
- [ ] Temporary 비밀번호를 설정했다.
- [ ] 최초 로그인에서 비밀번호를 변경했다.
- [ ] Account Console의 주요 메뉴를 확인했다.
- [ ] Admin Console에서 사용자 Session을 확인했다.
- [ ] 관리자 Sign out 후 재로그인이 필요한 것을 확인했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| User와 Credential 개념 | Server Administration Guide → Core concepts and terms |
| 사용자 생성 | Server Administration Guide → Managing users → Creating users |
| 비밀번호 설정 | Managing users → Defining user credentials → Setting a password for a user |
| 임시 비밀번호 | Managing users → Defining user credentials → Requesting a user reset a password |
| Required Action | Managing users → Defining actions required at login |
| 세션 관리 | Managing user sessions → Administering sessions |
| 사용자 계정 화면 | Account Console → Accessing the Account Console |

공식 문서:

- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Getting Started — Create a user](https://www.keycloak.org/getting-started/getting-started-docker#_create_a_user)

## 다음 단계

5단계에서는 애플리케이션을 나타내는 OIDC Client를 등록하고 Redirect URI, Web Origin, Client authentication과 PKCE의 의미를 학습한다.
