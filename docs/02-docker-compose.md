# 2단계 — Docker Compose로 컨테이너 실행

> 진행 상태: **완료**
>
> 실습 원칙: 아래 명령은 학습자가 PowerShell에서 직접 실행한다.

## 이번 단계의 목표

1. 이미지와 컨테이너의 차이를 다시 확인한다.
2. `docker-compose.yml`의 핵심 설정을 이해한다.
3. Keycloak과 PostgreSQL 컨테이너를 실행한다.
4. 컨테이너와 서버의 정상 상태를 확인한다.
5. Keycloak 관리자 화면에 접속한다.

## 1. 현재 상태

1단계에서 다음 이미지 두 개를 다운로드했다.

```text
quay.io/keycloak/keycloak:26.6.3
postgres:17-alpine
```

이미지는 실행 원본이므로 아직 Keycloak 서버가 작동하는 것은 아니다. 2단계에서는 Docker Compose가 이 이미지들로 컨테이너를 만든다.

```text
docker-compose.yml
       │
       ├── PostgreSQL 이미지 → PostgreSQL 컨테이너
       └── Keycloak 이미지   → Keycloak 컨테이너
                                   │
브라우저 ─── http://localhost:8080 ┘
```

## 2. Docker Compose 설정의 역할

프로젝트의 `docker-compose.yml`에는 두 Service가 정의되어 있다.

### PostgreSQL Service

```yaml
postgres:
  image: postgres:17-alpine
```

- Service 이름은 `postgres`다.
- `postgres:17-alpine` 이미지를 사용한다.
- 같은 Compose 네트워크의 Keycloak은 `postgres`라는 이름으로 DB에 접근할 수 있다.

```yaml
environment:
  POSTGRES_DB: keycloak
  POSTGRES_USER: keycloak
  POSTGRES_PASSWORD: keycloak_dev_password
```

PostgreSQL 최초 실행 시 생성할 DB, 사용자, 비밀번호다. 현재 값은 로컬 학습용이며 운영 환경에서 그대로 사용하면 안 된다.

```yaml
volumes:
  - keycloak_postgres_data:/var/lib/postgresql/data
```

DB 파일을 Docker Volume에 저장한다. 컨테이너를 삭제하고 다시 만들어도 Volume이 남아 있으면 학습 데이터가 보존된다.

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready ..."]
```

PostgreSQL이 실제로 연결을 받을 준비가 되었는지 Docker가 반복해서 확인한다.

### Keycloak Service

```yaml
keycloak:
  image: quay.io/keycloak/keycloak:26.6.3
  command: start-dev
```

Keycloak 이미지를 `start-dev` 모드로 실행한다. 이 모드는 개발과 학습에 편리하지만 운영용이 아니다.

```yaml
KC_BOOTSTRAP_ADMIN_USERNAME: admin
KC_BOOTSTRAP_ADMIN_PASSWORD: admin
```

Keycloak을 처음 시작할 때 관리자 계정을 만든다.

```yaml
KC_DB: postgres
KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
```

Keycloak이 PostgreSQL을 사용하도록 지정한다.

`postgres:5432`에서 `postgres`는 `localhost`가 아니라 Compose Service 이름이다. 컨테이너 안에서 `localhost`는 자기 자신을 뜻하기 때문이다.

```yaml
ports:
  - "127.0.0.1:8080:8080"
  - "127.0.0.1:9000:9000"
```

포트 표기의 기본 구조:

```text
호스트 포트 : 컨테이너 포트
```

- `8080`: 로그인 화면과 Admin Console
- `9000`: Health와 Metrics 관리 인터페이스
- `127.0.0.1`: 현재 PC에서만 접근하도록 제한

```yaml
depends_on:
  postgres:
    condition: service_healthy
```

PostgreSQL Health Check가 성공한 후 Keycloak 컨테이너를 시작한다.

## 3. 환경 변수 파일 만들기

프로젝트 폴더에서 실행한다.

```powershell
Copy-Item .env.example .env
```

이 명령은 예제 설정을 실제 로컬 설정 파일 `.env`로 복사한다.

생성 여부 확인:

```powershell
Get-ChildItem -Force .env
```

이미 `.env`가 있다는 오류가 발생하면 덮어쓰기 전에 내용을 확인한다.

```powershell
Get-Content .env
```

현재 파일에는 학습용 비밀번호가 들어 있다. `.gitignore`에 `.env`가 등록되어 있으므로 Git 저장소에 비밀번호를 올리지 않도록 구성되어 있다.

### `.env`는 자동으로 읽는가?

별도의 `--env-file` 옵션 없이 `docker compose`를 실행하면 Compose는 프로젝트 디렉터리의 `.env`를 자동으로 읽는다.

현재 `docker-compose.yml`에는 다음과 같은 표현이 있다.

```yaml
KC_BOOTSTRAP_ADMIN_USERNAME: ${KEYCLOAK_ADMIN:-admin}
```

해석 순서:

1. `KEYCLOAK_ADMIN` 값을 찾는다.
2. 값이 있으면 그 값을 사용한다.
3. 값이 없거나 비어 있으면 `:-` 뒤의 기본값 `admin`을 사용한다.

`.env`의 값이 아무 설정 없이 컨테이너에 전부 전달되는 것은 아니다. Compose 파일에서 `${변수명}`으로 참조하거나, Service의 `env_file` 또는 `environment`로 전달해야 한다.

### 환경별 `.env` 파일 사용

파일 이름은 `.env.dev`, `.env.test`, `.env.prod`처럼 자유롭게 정할 수 있다. `.env-profile`도 가능하지만 Docker Compose의 `profiles` 기능과 혼동될 수 있어 환경 이름을 직접 쓰는 방식을 권장한다.

예:

```text
.env.dev
.env.test
.env.prod
```

`.env.dev`를 사용해 설정을 먼저 확인한다.

```powershell
docker compose --env-file .env.dev config
```

실행:

```powershell
docker compose --env-file .env.dev up -d
```

운영 환경 파일을 사용한다면:

```powershell
docker compose --env-file .env.prod up -d
```

`--env-file`을 지정하지 않을 때만 기본 `.env`가 자동 선택된다. 환경별 파일은 이름만 만들어 두는 것으로 자동 선택되지 않으며 명령에서 지정해야 한다.

여러 파일을 순서대로 적용할 수도 있다. 뒤에 적은 파일이 앞 파일의 동일 변수를 덮어쓴다.

```powershell
docker compose --env-file .env --env-file .env.dev up -d
```

이 방식은 공통값을 `.env`에 두고 개발 환경의 차이만 `.env.dev`에 둘 때 유용하다.

### `--env-file`과 Compose의 `env_file` 차이

이름이 비슷하지만 역할이 다르다.

| 구분 | 역할 |
|---|---|
| `docker compose --env-file .env.dev` | Compose 파일의 `${KEYCLOAK_PORT}` 같은 값을 치환 |
| YAML의 `env_file: .env.dev` | 파일의 환경 변수를 컨테이너 내부에 전달 |
| YAML의 `environment:` | 지정한 환경 변수를 컨테이너 내부에 전달 |

현재 구성은 `.env`의 값을 Compose가 읽고, YAML의 `environment:`가 필요한 값을 Keycloak과 PostgreSQL 컨테이너에 전달하는 구조다.

### Profile은 별개의 개념

Docker Compose의 Profile은 개발·운영 변수 세트를 선택하는 기능이 아니라 특정 Service를 실행할지 선택하는 기능이다.

예를 들어 디버깅 도구 Service만 선택적으로 실행할 때 사용한다.

```yaml
services:
  debug-tool:
    profiles: ["debug"]
```

```powershell
docker compose --profile debug up -d
```

따라서 환경별 변수는 `--env-file`, 선택적 Service는 `--profile`로 기억하면 된다.

## 4. Compose 최종 설정 확인

```powershell
docker compose config
```

이 명령은 컨테이너를 실행하지 않는다. YAML 문법과 환경 변수 치환 결과를 확인한다.

오류 없이 전체 설정이 출력되면 정상이다.

## 5. 컨테이너 실행

```powershell
docker compose up -d
```

- `up`: 필요한 네트워크, Volume, 컨테이너를 만들고 실행
- `-d`: 백그라운드에서 실행

이미지는 앞 단계에서 다운로드했으므로 일반적으로 다시 받을 필요가 없다. 다만 로컬 이미지가 없거나 설정된 버전이 달라지면 Docker가 필요한 이미지를 자동으로 다운로드할 수 있다.

## 6. 컨테이너 상태 확인

```powershell
docker compose ps
```

예상 형태:

```text
NAME                 SERVICE    STATUS
keycloak             keycloak   Up
keycloak-postgres    postgres   Up (healthy)
```

Keycloak은 시작하는 데 수십 초 정도 걸릴 수 있다. 처음에 `starting`으로 보이면 잠시 기다렸다가 다시 확인한다.

## 7. Keycloak 로그 확인

```powershell
docker compose logs -f keycloak
```

- `logs`: 컨테이너 출력 확인
- `-f`: 새 로그를 계속 따라가기
- `keycloak`: Keycloak Service의 로그만 보기

서버가 시작되었다는 내용이 나타나면 정상이다. 로그 보기를 종료하려면 `Ctrl+C`를 누른다.

`Ctrl+C`는 현재 로그 보기만 종료하며 `-d`로 실행한 컨테이너는 계속 작동한다.

최근 로그만 확인하려면:

```powershell
docker compose logs --tail 50 keycloak
```

## 8. Health Check 확인

PowerShell에서 실행한다.

```powershell
Invoke-RestMethod http://localhost:9000/health/ready
```

정상이라면 전체 상태가 `UP`으로 표시된다.

이 주소는 사용자의 로그인 상태가 아니라 Keycloak 서버가 요청을 처리할 준비가 되었는지를 검사한다.

## 9. 관리자 화면 접속

브라우저에서 다음 주소를 연다.

```text
http://localhost:8080/admin/
```

현재 학습용 기본 계정:

```text
Username: admin
Password: admin
```

로그인 후 왼쪽 위에 `master` Realm이 표시되면 정상이다. 아직 Realm이나 사용자를 변경하지 않는다. 해당 작업은 다음 단계에서 개념을 먼저 배운 뒤 진행한다.

## 종료 방법

컨테이너를 멈추고 제거하되 DB Volume은 보존한다.

```powershell
docker compose down
```

다시 실행:

```powershell
docker compose up -d
```

다음 명령은 Volume까지 삭제하므로 현재는 실행하지 않는다.

```powershell
docker compose down -v
```

`-v`를 사용하면 Realm, 사용자, Client 등 PostgreSQL에 저장한 실습 데이터가 삭제된다.

## 자주 발생하는 문제

### 포트가 이미 사용 중인 경우

오류 예:

```text
Bind for 127.0.0.1:8080 failed: port is already allocated
```

다른 프로그램이 8080 포트를 사용하고 있다는 뜻이다. 오류 전체를 확인한 뒤 `.env`의 `KEYCLOAK_PORT`를 다른 값으로 변경할 수 있다.

예:

```text
KEYCLOAK_PORT=8180
```

그 경우 접속 주소도 `http://localhost:8180`으로 바뀐다.

### Keycloak이 바로 종료되는 경우

다음 명령으로 원인을 확인한다.

```powershell
docker compose ps -a
docker compose logs --tail 100 keycloak
docker compose logs --tail 100 postgres
```

출력 내용을 임의로 고치기 전에 오류 메시지를 기록한다.

### Admin Console에 접속되지 않는 경우

확인 순서:

1. `docker compose ps`에서 두 컨테이너 상태 확인
2. Keycloak이 시작될 때까지 잠시 대기
3. `docker compose logs --tail 50 keycloak` 확인
4. `http://`를 사용했는지 확인
5. `.env`에서 포트를 변경했는지 확인

## 완료 체크

- [ ] `.env` 파일을 만들었다.
- [ ] `docker compose config`가 오류 없이 출력된다.
- [ ] `docker compose up -d`를 실행했다.
- [ ] PostgreSQL이 `healthy` 상태다.
- [ ] Keycloak이 `Up` 상태다.
- [ ] Health 응답이 `UP`이다.
- [ ] Admin Console에 로그인했다.
- [ ] `master` Realm을 확인했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| 개발 모드 실행 | Getting started → Docker → Start Keycloak |
| `start-dev` | Server → Running Keycloak in a container → Trying Keycloak in development mode |
| 최초 관리자 계정 | Server → Running Keycloak in a container → Provide initial admin credentials |
| 컨테이너 환경 변수 | Server → Running Keycloak in a container → Relevant options |
| Health와 Metrics | Observability → Health checks / Metrics |
| `.env` 자동 로드와 `--env-file` | Docker Docs → Compose → Use environment variables → Interpolation |
| 컨테이너의 `env_file` | Docker Docs → Compose → Set environment variables → Use the env_file attribute |

공식 문서:

- [Getting started with Keycloak on Docker](https://www.keycloak.org/getting-started/getting-started-docker)
- [Running Keycloak in a container](https://www.keycloak.org/server/containers)
- [Keycloak health checks](https://www.keycloak.org/observability/health)
- [Keycloak metrics](https://www.keycloak.org/observability/metrics-for-troubleshooting)
- [Docker Compose variable interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
- [Docker Compose container environment variables](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/)

## 다음 단계

Admin Console 로그인과 `master` Realm 확인이 끝나면 3단계에서 Realm의 의미를 배우고 실습 전용 Realm을 직접 생성한다.
