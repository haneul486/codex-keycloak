# 10단계 — 인증 보안과 MFA

> 진행 상태: **계획됨**
>
> 선행 조건: 실제 애플리케이션 로그인이 정상 동작해야 한다.

## 목표

로그인이 된다는 수준을 넘어 계정 탈취와 무차별 대입 공격에 대응하고, 중요한 사용자에게 다중 인증을 적용한다.

## 예정 실습

1. Password Policy 구성
2. Brute Force Detection 활성화
3. 실패 로그인과 잠금 동작 확인
4. TOTP Policy 확인
5. `Configure OTP` Required Action 할당
6. Authenticator 앱으로 TOTP 등록
7. 비밀번호와 OTP를 이용한 로그인
8. Recovery Code 또는 복구 정책 검토
9. Forgot Password와 이메일 발송 흐름 구성
10. Verify Email 흐름 확인
11. Session과 Token timeout 조정
12. 중요 Client에 Step-up Authentication 적용 검토

## 설계 질문

- 모든 사용자가 MFA를 사용해야 하는가?
- 관리자와 일반 사용자의 인증 강도를 다르게 할 것인가?
- 계정 잠금 시간과 실패 횟수는 얼마인가?
- 비밀번호 재설정 메일의 유효 시간은 얼마인가?
- Access Token과 SSO Session 수명은 업무 특성에 적절한가?
- 사용자의 기기 분실 시 복구 절차는 무엇인가?

## 완료 기준

- [ ] Password Policy가 요구사항대로 작동한다.
- [ ] 반복 로그인 실패 시 보호 정책이 작동한다.
- [ ] 사용자가 TOTP를 등록하고 MFA로 로그인한다.
- [ ] 이메일 검증 또는 비밀번호 재설정 흐름을 이해한다.
- [ ] Session과 Token timeout의 차이를 설명할 수 있다.
- [ ] 관리자와 일반 사용자의 인증 정책을 구분할 수 있다.

## 공식 문서 범위

- Configuring authentication → Password policies
- One Time Password policies
- Authentication flows
- Required actions
- Managing user sessions → Session and token timeouts
- Mitigating security threats → Brute force attacks

공식 문서:

- https://www.keycloak.org/docs/latest/server_admin/

## 다음 단계

11단계에서 사용자 수가 늘어나도 관리 가능한 Group과 Role 모델을 설계한다.
