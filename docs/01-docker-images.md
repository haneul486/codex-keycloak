# 1단계 — Docker 기초와 Keycloak 이미지 다운로드

> 진행 상태: **완료**
>
> 실습 원칙: 아래 명령은 학습자가 PowerShell에서 직접 실행한다.

## 이번 단계의 목표

이번 단계가 끝나면 다음 내용을 이해하고 확인할 수 있다.

1. Docker 이미지와 컨테이너의 차이
2. Docker Desktop과 Docker Engine의 역할
3. `docker pull` 명령의 의미
4. Keycloak과 PostgreSQL 이미지 다운로드
5. 로컬에 저장된 Docker 이미지 확인

## 1. Docker 기본 개념

### Image

Docker 이미지는 프로그램 실행에 필요한 파일을 묶어 둔 실행 원본이다. 일반적인 프로그램의 설치 파일이나 템플릿과 비슷하다.

이미지를 다운로드한 것만으로 프로그램이 실행되지는 않는다.

### Container

컨테이너는 이미지를 바탕으로 실제 실행된 프로세스다. 하나의 이미지로 여러 컨테이너를 만들 수도 있다.

```text
Keycloak 이미지 ──실행──> Keycloak 컨테이너
PostgreSQL 이미지 ─실행─> PostgreSQL 컨테이너
```

### Docker Compose

Docker Compose는 여러 컨테이너의 설정과 실행 관계를 YAML 파일 하나로 관리하는 도구다.

이번 실습에서는 다음 두 컨테이너를 함께 관리한다.

- Keycloak: 로그인, 인증, 권한 관리
- PostgreSQL: Realm, 사용자, Client 등 Keycloak 데이터 저장

## 2. Docker Desktop 실행

Windows 시작 메뉴에서 Docker Desktop을 실행한다.

화면에 `Engine running`과 유사한 상태가 나타날 때까지 기다린다. Docker Desktop이 열려 있어도 Engine 시작이 끝나지 않았다면 Docker 명령이 실패할 수 있다.

## 3. 프로젝트 폴더로 이동

PowerShell을 열고 다음 명령을 실행한다.

```powershell
cd C:\sky\project\codex-keyclock
Get-Location
```

예상 결과:

```text
Path
----
C:\sky\project\codex-keyclock
```

`cd`는 현재 작업 디렉터리를 변경한다. 이후의 Docker Compose 명령은 이 폴더의 `docker-compose.yml`을 찾는다.

## 4. Docker 작동 확인

```powershell
docker version
```

정상이라면 결과에 `Client`와 `Server` 영역이 모두 나타난다.

- Client: 사용자가 입력한 명령을 Docker Engine에 전달
- Server: 이미지와 컨테이너를 실제로 관리하는 Docker Engine

`Client`만 나오고 Server 연결 오류가 발생한다면 Docker Desktop이 완전히 실행되었는지 확인한다.

Compose도 확인한다.

```powershell
docker compose version
```

예상 형태:

```text
Docker Compose version v2.x.x
```

## 5. Keycloak 이미지 다운로드

```powershell
docker pull quay.io/keycloak/keycloak:26.6.3
```

이미지 이름의 구조:

```text
quay.io / keycloak / keycloak : 26.6.3
Registry   조직       이미지명     버전 태그
```

- `quay.io`: 이미지를 보관하는 Registry
- 첫 번째 `keycloak`: 이미지 소유 조직
- 두 번째 `keycloak`: 이미지 이름
- `26.6.3`: 다운로드할 버전 태그

여러 `Pull complete` 메시지가 나타날 수 있다. Docker 이미지는 여러 Layer로 구성되며 Docker가 각 Layer를 내려받는 과정이다.

성공 결과 예:

```text
Status: Downloaded newer image for quay.io/keycloak/keycloak:26.6.3
```

이미 다운로드한 이미지가 최신이라면 다음과 비슷하게 표시될 수 있다.

```text
Image is up to date
```

두 결과 모두 정상이다.

## 6. PostgreSQL 이미지 다운로드

```powershell
docker pull postgres:17-alpine
```

- `postgres`: PostgreSQL 공식 이미지
- `17`: PostgreSQL 메이저 버전
- `alpine`: 비교적 작은 Alpine Linux 기반 변형

Keycloak 공식 Docker 시작 예제는 빠른 체험을 위해 내장 개발 DB를 사용할 수 있다. 이 실습에서는 컨테이너를 다시 만들어도 학습 데이터가 보존되도록 PostgreSQL을 함께 사용한다.

## 7. 다운로드한 이미지 확인

```powershell
docker image ls
```

목록에 다음 이미지가 있어야 한다.

```text
REPOSITORY                    TAG
quay.io/keycloak/keycloak     26.6.3
postgres                      17-alpine
```

이 시점에는 이미지 원본만 다운로드했으며 Keycloak과 PostgreSQL 컨테이너는 아직 실행하지 않았다.

## 자주 발생하는 문제

### Docker Engine 연결 오류

오류 예:

```text
error during connect
```

확인 순서:

1. Docker Desktop이 실행 중인지 확인
2. Engine 시작이 완료될 때까지 기다리기
3. `docker version`을 다시 실행해 `Server` 영역 확인

### 이미지 Registry 연결 오류

`timeout`, `connection refused`, DNS 관련 오류가 나타나면 인터넷 연결, 회사 VPN 또는 프록시 정책을 확인한다.

### `401 UNAUTHORIZED`와 이미지 이름 오타

다음처럼 `keyclock`을 사용하면 존재하지 않는 이미지 경로에 접근하게 된다.

```powershell
# 잘못된 명령
docker pull quay.io/keyclock/keyclock:26.6.3
```

오류 예:

```text
401 UNAUTHORIZED
```

제품명과 공식 이미지 경로는 `keyclock`이 아니라 `keycloak`이다.

```powershell
# 올바른 명령
docker pull quay.io/keycloak/keycloak:26.6.3
```

문자열을 비교하면 다음과 같다.

```text
잘못됨: keyclock
올바름: keycloak
              ^^
```

이 경우에는 `docker login`을 실행할 필요가 없다. 먼저 이미지 주소의 철자와 버전 태그를 확인한다.

### 디스크 공간 부족

이미지는 여러 Layer를 저장하므로 충분한 디스크 공간이 필요하다. 다음 명령으로 Docker가 사용하는 공간을 확인할 수 있다.

```powershell
docker system df
```

이 명령은 상태만 조회하며 데이터를 삭제하지 않는다.

## 완료 체크

- [ ] Docker Desktop의 Engine이 실행 중이다.
- [ ] `docker version`에 Client와 Server가 표시된다.
- [ ] `docker compose version`이 정상 출력된다.
- [ ] Keycloak `26.6.3` 이미지를 다운로드했다.
- [ ] PostgreSQL `17-alpine` 이미지를 다운로드했다.
- [ ] `docker image ls`에서 두 이미지를 확인했다.

## Keycloak 공식 문서 대응

| 학습 내용 | 공식 가이드 위치 |
|---|---|
| Docker 사전 준비 | Getting started → Docker → Before you start |
| Keycloak 컨테이너 이미지 | Getting started → Docker → Start Keycloak |
| 컨테이너에서 Keycloak 실행 | Server → Running Keycloak in a container |
| PostgreSQL 사용 방향 | Getting started → Docker → Taking the next step |

공식 문서:

- [Getting started with Keycloak on Docker](https://www.keycloak.org/getting-started/getting-started-docker)
- [Running Keycloak in a container](https://www.keycloak.org/server/containers)
- [Keycloak Downloads](https://www.keycloak.org/downloads)

## 다음 단계

`docker image ls`에서 두 이미지를 확인하면 2단계에서 `docker-compose.yml`을 한 줄씩 읽고 Keycloak과 PostgreSQL 컨테이너를 직접 실행한다.
