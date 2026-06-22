# 13단계 — 운영 배포, 관측성, 백업과 업그레이드

> 진행 상태: **계획됨**
>
> 8단계에서 배운 운영 개념을 실제 배포 산출물과 복구 훈련으로 완성한다.

## 목표

운영용 Keycloak 이미지를 만들고 배포한 뒤 상태 관찰, 데이터 백업, 복원과 버전 업그레이드를 안전하게 수행한다.

## 예정 실습

1. 최적화된 Keycloak Containerfile 작성
2. `start-dev`에서 `start`로 전환
3. 환경별 Compose 또는 배포 Manifest 분리
4. HTTPS와 고정 Hostname 적용
5. Reverse Proxy 연결
6. Admin Console과 Management Interface 접근 제한
7. 외부 PostgreSQL과 Connection Pool 구성
8. Secret Manager 연동
9. Health Probe 구성
10. Metrics와 중앙 로그 연결
11. Login/Admin Event 감사 설정
12. DB 백업 생성
13. 별도 환경에서 복원 훈련
14. Realm Export/Import 확인
15. Keycloak 버전 업그레이드 리허설
16. 실패 시 Rollback 절차 확인

## 운영 구조 예시

```text
Internet
   │ HTTPS
   ▼
Load Balancer / Reverse Proxy
   │
   ▼
Keycloak 인스턴스
   ├── Metrics/Health → 내부 모니터링
   ├── Log/Event      → 중앙 수집
   └── PostgreSQL     → 백업/복제
```

## 반드시 작성할 운영 문서

- 배포 절차
- 환경 변수와 Secret 목록
- Client/Realm 변경 승인 절차
- Health 및 장애 판단 기준
- DB 백업과 복원 Runbook
- Keycloak 업그레이드 Runbook
- 관리자 계정 복구 절차
- 인증 장애 시 애플리케이션 영향도

## 장애 훈련

다음 상황을 의도적으로 재현하고 복구한다.

- Keycloak Container 재시작
- PostgreSQL 일시 연결 실패
- 잘못된 Hostname 또는 Proxy Header
- 만료된 TLS 인증서 가정
- 잘못된 Realm 설정 배포
- DB 백업으로 신규 환경 복원
- 업그레이드 실패 후 Rollback

## 완료 기준

- [ ] 운영용 최적화 이미지를 Build한다.
- [ ] HTTPS URL에서 issuer와 Redirect가 정확하다.
- [ ] 관리 endpoint가 외부에 불필요하게 공개되지 않는다.
- [ ] Secret이 저장소와 이미지에 포함되지 않는다.
- [ ] Health, Metrics, Log와 Event를 관찰할 수 있다.
- [ ] DB 백업으로 새 환경을 복원한다.
- [ ] 업그레이드 전후 검증과 Rollback 절차가 있다.
- [ ] 다른 팀원이 Runbook만 보고 기본 장애에 대응할 수 있다.

## 공식 문서 범위

- Configuring Keycloak for production
- Running Keycloak in a container
- Configuring the database
- Configuring the hostname
- Configuring a reverse proxy
- High availability guide
- Health checks and metrics
- Importing and exporting realms
- Upgrading Guide and Release Notes

공식 문서:

- https://www.keycloak.org/server/configuration-production
- https://www.keycloak.org/server/containers
- https://www.keycloak.org/server/db
- https://www.keycloak.org/server/hostname
- https://www.keycloak.org/server/reverseproxy
- https://www.keycloak.org/high-availability/introduction
- https://www.keycloak.org/observability/health
- https://www.keycloak.org/observability/metrics-for-troubleshooting
- https://www.keycloak.org/server/importExport
- https://www.keycloak.org/docs/latest/upgrading/

## 이후 선택 과정

프로젝트 요구에 따라 다음 주제를 별도 심화 과정으로 진행한다.

- Passkey/WebAuthn
- Keycloak Authorization Services
- Organizations 기반 B2B Multi-tenancy
- Fine-grained Admin Permissions
- Theme 개발
- Event Listener와 Custom SPI
- Kubernetes 고가용성 및 Multi-site
