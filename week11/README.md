# 11주차 실습 — Docker 실무 활용과 Docker Compose

[전체 주차 목록](../README.md) · [10주차 실습](../week10/README.md)

10주차에는 web과 redis-db를 나누어 실행하고, 볼륨과 사용자 정의 네트워크로 방문자 카운터를 완성했습니다. 이번 주에는 같은 서비스를 **실제로 운영한다면 무엇을 더 관리해야 하는지** 직접 확인합니다. 이미지 크기, 실행 권한, 비밀 정보, 자원 한도, 로그, 자동 복구를 확인하고, 10주차 구성을 **Docker Compose로 배포한 뒤 설정 변경·데이터 유지·장애 복구**를 관찰합니다.

학습 목표: 운영에 필요한 Docker 관리 기능(이미지 경량화 · USER · 자원 제한 · 로그 관리 · restart · HEALTHCHECK)을 실행 결과로 확인하고, compose.yaml로 web + redis-db를 배포합니다.

## 먼저 알아 둘 용어

| 용어 | 한 줄 설명 |
| --- | --- |
| digest | 이미지 내용을 식별하는 값. 확인한 `이름@sha256:…` 전체 참조로 같은 이미지를 지정 |
| 베이스 이미지 | `FROM`으로 고르는 출발 이미지. 무엇을 고르느냐에 따라 크기가 크게 달라짐 |
| 멀티 스테이지 빌드 | 빌드 단계와 실행 단계를 나누어, 실행에 필요한 결과물만 최종 이미지에 담는 방법 |
| USER | 컨테이너의 실행 계정을 지정하는 Dockerfile 명령. 이번 실습에서는 일반 사용자로 지정 |
| OOM Kill | 메모리 부족으로 커널이 프로세스를 강제 종료하는 것. 종료 코드와 OOM 상태 또는 같은 컨테이너의 커널 기록으로 확인 |
| 로그 로테이션 | 로그 파일이 일정 크기가 되면 새 파일로 바꾸고 오래된 파일을 지우는 것 |
| restart 정책 | 컨테이너 종료 후 재시작 조건을 정하는 규칙. 이 실습은 오류 종료에 반응하는 `on-failure` 사용 |
| HEALTHCHECK | 컨테이너 안에서 검사 명령을 주기적으로 실행해 healthy / unhealthy를 판별 |
| Docker Compose | 여러 컨테이너 · 네트워크 · 볼륨을 `compose.yaml` 하나로 정의하고 한 번에 실행하는 도구 |

## 실습 전체 흐름

![Task 1~3에서 이미지·권한·자원 한도를 확인하고, Task 4~6에서 같은 방문자 카운터를 배포·변경·복구](images/00-overview-final.png)

Task 1~3에서는 작은 예제를 직접 만들며 개념을 확인합니다. Task 4~6에서는 **같은 방문자 카운터를 계속 사용**하여 배포, 변경, 장애와 복구를 경험합니다. 두 서비스는 네트워크로 통신하고, 볼륨은 Redis의 `/data`에 연결합니다.

| 구간 | 직접 수행할 일 | 예상 시간 |
| --- | --- | --- |
| 준비 | Docker·Compose·이미지·포트·MTU 확인 | 10분 |
| Task 1 | 같은 C 프로그램을 단일 단계·멀티 스테이지 이미지로 빌드하고 비교 | 20분 |
| Task 2 | USER 이미지와 비밀 정보가 포함된 예제 이미지를 빌드해 권한·노출 확인 | 15분 |
| Task 3 | 메모리 초과 종료와 CPU·메모리 한도 확인 | 10분 |
| Task 4 | web + redis-db를 Compose로 빌드·배포하고 두 번 접속 | 20분 |
| Task 5 | 포트 변경, 컨테이너 교체, 볼륨 보존·삭제, 로그 설정 확인 | 20분 |
| Task 6 | 검사 실패·오류 종료·시작 조건을 비교하고 서비스 복구 | 20분 |
| 기록·정리 | 관찰 결과 설명과 이번 주 자원 정리 | 5분 |

약 120분 기준이며, 이미지 다운로드와 빌드 시간에 따라 달라질 수 있습니다. **모든 명령은 SSH로 접속한 Ubuntu VM의 Bash에서**, 코드 블록 하나씩 순서대로 실행합니다. `명령 15-03`은 수업에서 “15단계 3번 명령”으로 부릅니다. 여러 줄 블록은 마지막 `EOF` 또는 `YAML`까지 함께 복사합니다.

## 준비

### 단계 01: Docker 실행 확인

**명령 01-01: Docker 실행 확인**

```bash
if systemctl is-active --quiet docker; then
  echo "Docker 실행 중"
else
  sudo systemctl start docker && echo "Docker 시작 완료"
fi
```

### 단계 02: Docker Compose 플러그인 설치

Ubuntu의 `docker.io`에는 Compose가 포함되어 있지 않을 수 있습니다. Task 4에서 사용하므로 미리 설치합니다. 이미 설치되어 있으면 그대로 넘어갑니다.

**명령 02-01: 패키지 목록 갱신**

```bash
sudo apt-get update
```

**명령 02-02: Compose 플러그인 설치**

```bash
sudo apt-get install -y docker-compose-v2
```

**명령 02-03: Compose 버전 확인**

```bash
sudo docker compose version
```

예상 출력의 형태: `Docker Compose version v2.xx.x`

> `docker-compose`(하이픈)는 지원이 끝난 구버전(V1)입니다. 이번 실습은 `docker compose`(띄어쓰기)를 사용합니다.

### 단계 03: 이번 주에 사용할 이미지 받기

**명령 03-01: Python slim 이미지 받기**

```bash
sudo docker pull python:3.12-slim
```

**명령 03-02: Python alpine 이미지 받기**

```bash
sudo docker pull python:3.12-alpine
```

**명령 03-03: Alpine 이미지 받기**

```bash
sudo docker pull alpine:3.23
```

**명령 03-04: BusyBox 이미지 받기**

```bash
sudo docker pull busybox:1.36
```

**명령 03-05: Redis 이미지 받기**

```bash
sudo docker pull redis:7.4-alpine
```

`python:3.12-slim`과 `python:3.12-alpine`은 Task 1의 크기 비교, `alpine:3.23`과 `busybox:1.36`은 멀티 스테이지 빌드, `redis:7.4-alpine`은 방문자 카운터에 사용합니다.

### 단계 04: 포트·MTU 확인과 작업 폴더 준비

이번 실습은 VM의 8080번 포트를 사용합니다.

**명령 04-01: 컨테이너의 포트 사용 현황 확인**

```bash
sudo docker ps --format '{{.Names}}  {{.Ports}}'
```

10주차의 `web`, 7주차의 `cv7-web`이 남아 있으면 8080을 사용할 수 있습니다. 다음 명령은 그중 실행 중인 것만 중지합니다.

**명령 04-02: 이전 주차 컨테이너 중지**

```bash
for name in web cv7-web; do
  if [ "$(sudo docker inspect --format '{{.State.Running}}' "$name" 2>/dev/null)" = "true" ]; then
    sudo docker stop "$name"
  fi
done
```

**명령 04-03: 8080번 포트 확인**

```bash
sudo ss -ltn | grep -E ':8080\b' || echo "8080 사용 가능"
```

`8080 사용 가능`이 나오면 다음으로 진행합니다.

[8주차에서 설정한 MTU](../week08/README.md#docker-네트워크-mtu-설정)가 유지되고 있는지 확인합니다. Task 4에서 이미지를 빌드할 때 `pip install`이 인터넷에서 패키지를 받으므로 필요합니다.

**명령 04-04: VM 네트워크 MTU 확인**

```bash
ip -o link show ens3
```

**명령 04-05: Docker 기본 브리지 MTU 확인**

```bash
ip -o link show docker0
```

두 출력의 `mtu`가 모두 **`1442`이면 설정이 완료된 상태**입니다. 아래 접힌 부분은 건너뛰고 **명령 04-09**로 진행합니다.

<details>
<summary>Docker 기본 브리지의 MTU가 1442가 아닐 때만 펼치기 — 명령 04-06~04-08</summary>

VM의 `ens3`가 `1442`인데 `docker0`의 값이 다르면 아래 명령을 실행합니다. `ens3`도 `1442`가 아니라면 먼저 담당 교수에게 VM 네트워크 설정을 확인합니다.

8주차와 동일하게 Docker 설정 파일을 작성하고 MTU 값을 `1442`로 설정합니다. 아래 명령은 기존 파일 내용을 덮어씁니다.

**명령 04-06: Docker 기본 브리지 MTU 설정**

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "mtu": 1442
}
EOF
```

**명령 04-07: Docker 재시작**

```bash
sudo systemctl restart docker
```

**명령 04-08: 적용된 Docker MTU 확인**

```bash
ip -o link show docker0
```

출력의 `mtu 1442`를 확인한 뒤 **명령 04-09**로 진행합니다.

</details>

**명령 04-09: 실습 폴더 만들기**

```bash
mkdir -p ~/week11/multistage ~/week11/user ~/week11/secret
```

**명령 04-10: 실습 폴더로 이동**

```bash
cd ~/week11
```

`~/week11`이 Task 4~6의 방문자 카운터 폴더이자, Task 4부터 Compose 프로젝트 이름(`week11`)이 됩니다.

## Task 1. 이미지 크기 비교와 멀티 스테이지 빌드

교안 연결: 「digest로 확인한 이미지를 고정하기」, 「베이스 이미지 선택과 이미지 크기」, 「실행만 할 서버에 컴파일러도 보내야 할까?」, 「멀티 스테이지 빌드(Multi-stage Build)」

### 단계 05: 베이스 이미지 크기와 digest 확인

**명령 05-01: Python 이미지 크기 확인**

```bash
sudo docker image ls python
```

예상 출력의 형태:

```text
IMAGE                ID             DISK USAGE   CONTENT SIZE
python:3.12-alpine   …              74.8MB         …
python:3.12-slim     …               179MB         …
```

위 측정 예에서는 같은 Python 3.12라도 `slim`이 `alpine`보다 큽니다. 이미지 버전·CPU 구조·Docker 저장 방식에 따라 숫자와 출력 형식은 달라집니다. 이번에는 크기만 비교하며, 실제 선택 시에는 필요한 라이브러리의 호환성도 확인합니다.

태그는 나중에 다른 이미지를 가리킬 수 있습니다. 같은 이미지를 다시 사용할 때는 레지스트리에서 확인한 **RepoDigests의 전체 참조**를 사용합니다. 목록의 짧은 `IMAGE ID`를 복사하지 않고, 레지스트리 이름이 포함된 전체 참조를 확인합니다.

![태그는 가리키는 이미지가 바뀔 수 있고 digest는 확인한 이미지 내용을 지정](images/10-digest.png)

**명령 05-02: 받은 이미지의 digest 참조 확인**

```bash
PINNED=$(sudo docker image inspect -f '{{index .RepoDigests 0}}' python:3.12-slim)
echo "$PINNED"
```

예상 출력의 형태는 `python@sha256:…`입니다. 실제 출력에는 64자리 값이 있으며, `PINNED` 변수에 전체 참조가 저장됩니다. 같은 SSH 창에서 다음 명령을 실행합니다.

**명령 05-03: 확인한 digest로 같은 이미지 받기**

```bash
sudo docker pull "$PINNED"
```

이미 같은 이미지가 있으면 최신 상태라는 메시지가 나옵니다. Dockerfile에서도 `FROM` 뒤에 **명령 05-02의 출력 전체**를 넣어 고정할 수 있습니다. 보안 패치를 반영하려면 검토한 새 digest로 갱신합니다. 이후 실습은 교안과 비교하기 쉽도록 태그 표기를 사용합니다.


**명령 05-04: 각 이미지에 개발 도구가 있는지 확인**

```bash
for img in python:3.12-slim python:3.12-alpine; do
  echo -n "$img : "
  sudo docker run --rm "$img" sh -c 'command -v gcc >/dev/null && echo "gcc 있음" || echo "gcc 없음"'
done
```

예상 출력:

```text
python:3.12-slim : gcc 없음
python:3.12-alpine : gcc 없음
```

작은 이미지에는 실행에 필요하지 않은 컴파일러가 없습니다. 크기가 작을수록 다운로드가 빠르고, 보안 점검 대상도 줄어듭니다.

### 단계 06: 단일 단계로 C 프로그램 이미지 만들기

![멀티 스테이지 빌드: 1단계에서 컴파일하고 2단계에는 결과물만 복사](images/01-multistage-final.png)

컴파일할 때는 gcc와 개발 헤더가 필요합니다. 실행 서버에도 이를 모두 보내면 이미지가 커집니다. **이번 정적 링크 예제에서는** 실행에 필요한 라이브러리를 파일 안에 포함하므로, 실행 단계에는 완성된 파일만 복사할 수 있습니다.

**명령 06-01: 멀티 스테이지 실습 폴더로 이동**

```bash
cd ~/week11/multistage
```

**명령 06-02: C 프로그램 작성**

```bash
cat > hello.c <<'EOF'
#include <stdio.h>

int main(void) {
    printf("Hello from multi-stage build\n");
    return 0;
}
EOF
```

컴파일러(`gcc`)와 C 라이브러리 헤더(`musl-dev`)를 설치하고 같은 이미지에서 컴파일과 실행을 모두 합니다. `-static`은 실행에 필요한 라이브러리를 실행 파일 안에 포함시키는 옵션입니다.

**명령 06-03: 단일 단계 Dockerfile 작성**

```bash
cat > Dockerfile.single <<'EOF'
FROM alpine:3.23
RUN apk add --no-cache gcc musl-dev
WORKDIR /src
COPY hello.c .
RUN gcc -static -O2 -o hello hello.c
CMD ["./hello"]
EOF
```

**명령 06-04: 단일 단계 이미지 빌드**

```bash
sudo docker build -f Dockerfile.single -t cv11-hello:single .
```

`-f`는 기본 이름(`Dockerfile`)이 아닌 파일을 지정하는 옵션입니다(8주차).

### 단계 07: 멀티 스테이지로 같은 프로그램 이미지 만들기

- `FROM … AS build`: 첫 번째 단계에 `build`라는 이름을 붙입니다.
- `COPY --from=build`: `build` 단계에서 만든 `/src/hello` 파일만 가져옵니다. 컴파일러와 소스 코드는 최종 이미지에 들어가지 않습니다.

**명령 07-01: 멀티 스테이지 Dockerfile 작성**

```bash
cat > Dockerfile <<'EOF'
# 1단계: 빌드 (컴파일러 포함)
FROM alpine:3.23 AS build
RUN apk add --no-cache gcc musl-dev
WORKDIR /src
COPY hello.c .
RUN gcc -static -O2 -o hello hello.c

# 2단계: 실행 (결과물만 복사)
FROM busybox:1.36
COPY --from=build /src/hello /hello
CMD ["/hello"]
EOF
```

**명령 07-02: 멀티 스테이지 이미지 빌드**

```bash
sudo docker build -t cv11-hello:multi .
```

베이스 이미지와 앞선 빌드 입력이 그대로라면 명령 06-04와 같은 설치·컴파일 단계의 캐시(`CACHED`)를 재사용할 수 있습니다.

**명령 07-03: 단일 단계 이미지 실행**

```bash
sudo docker run --rm cv11-hello:single
```

**명령 07-04: 멀티 스테이지 이미지 실행**

```bash
sudo docker run --rm cv11-hello:multi
```

두 이미지 모두 `Hello from multi-stage build`를 출력합니다. 결과는 같습니다.

### 단계 08: 두 이미지 크기 비교

**명령 08-01: cv11-hello 이미지 크기 확인**

```bash
sudo docker image ls cv11-hello
```

예상 출력의 형태:

```text
IMAGE               …   DISK USAGE   …
cv11-hello:multi        6.89MB
cv11-hello:single        290MB
```

위 측정 예에서는 같은 프로그램인데 **약 40배** 차이가 났습니다. 그림과 숫자를 맞추기보다 자신의 두 이미지 크기를 비교합니다. 멀티 스테이지 이미지는 BusyBox와 실행 파일만 담고 있습니다.

> 확인: 두 이미지의 실행 결과는 같은데 크기가 다른 이유를, 최종 이미지에 남은 파일로 설명해 봅니다.

## Task 2. USER와 비밀 정보

교안 연결: 「웹 앱에 침입하면 어떤 권한을 얻게 될까?」, 「USER로 실행 계정을 바꾸고 권한을 확인하기」, 「비밀 정보는 이미지에 넣지 않는다」

![root 실행과 일반 사용자 실행 비교](images/02-user-final.png)

앱에 취약점이 있다면 앱의 실행 계정으로 파일 변경을 시도할 수 있습니다. 이 Python 이미지는 기본 root(uid 0)입니다. 일반 사용자로 실행해 **컨테이너 내부의 `/etc` 쓰기 권한**이 줄어드는지 확인합니다. USER 설정은 취약점 자체를 고치는 기능은 아닙니다.

### 단계 09: USER를 지정한 이미지 만들기

**명령 09-01: USER 실습 폴더로 이동**

```bash
cd ~/week11/user
```

`useradd`로 UID 10001인 `appuser`를 만듭니다. `USER appuser`는 이후 `RUN`과 실행 시 `CMD`·`ENTRYPOINT`의 기본 실행 계정을 지정합니다. USER가 없으면 베이스 이미지의 사용자 설정을 이어받습니다.

**명령 09-02: USER를 지정한 Dockerfile 작성**

```bash
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
RUN useradd --create-home --uid 10001 appuser
USER appuser
WORKDIR /home/appuser
CMD ["id"]
EOF
```

**명령 09-03: 이미지 빌드**

```bash
sudo docker build -t cv11-user:v1 .
```

### 단계 10: 실행 사용자와 권한 비교

**명령 10-01: USER를 지정한 이미지 실행**

```bash
sudo docker run --rm cv11-user:v1
```

예상 출력: `uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)`

**명령 10-02: USER를 지정하지 않은 이미지 실행**

```bash
sudo docker run --rm python:3.12-slim id
```

예상 출력: `uid=0(root) gid=0(root) groups=0(root)` — 이 Python 이미지의 기본 사용자는 root입니다.

**명령 10-03: 일반 사용자로 시스템 폴더에 파일 만들기 — 의도한 오류**

```bash
sudo docker run --rm cv11-user:v1 touch /etc/test
```

의도한 오류: `touch: cannot touch '/etc/test': Permission denied` — 일반 사용자는 시스템 폴더를 바꿀 수 없습니다. 6주차 Capability와 같은 **최소 권한 원칙**입니다.

**명령 10-04: 같은 파일을 기본 root 사용자로 만들기**

```bash
sudo docker run --rm python:3.12-slim sh -c 'touch /etc/test && echo "/etc/test 생성됨"'
```

예상 출력: `/etc/test 생성됨`. 두 명령 모두 새 컨테이너 안에서 같은 파일을 만들었지만 실행 계정에 따라 결과가 달랐습니다. `--rm`으로 컨테이너와 이 파일은 실행이 끝나면 사라집니다.

### 단계 11: 이미지에 넣은 비밀번호가 보이는지 확인

![Dockerfile에 넣은 비밀 정보가 inspect와 history로 보임](images/03-secret-final.png)

**명령 11-01: 비밀 정보 실습 폴더로 이동**

```bash
cd ~/week11/secret
```

아래 `Secret123!`은 노출을 관찰하기 위한 가짜 값입니다. 이미지의 ENV에 넣은 값은 실행 전에 이미지 설정과 빌드 기록에서도 읽을 수 있습니다.

**명령 11-02: 잘못된 예 — 비밀번호를 ENV로 기록한 Dockerfile**

```bash
cat > Dockerfile <<'EOF'
FROM busybox:1.36
ENV DB_PASSWORD=Secret123!
CMD ["sleep", "3600"]
EOF
```

**명령 11-03: 이미지 빌드**

```bash
sudo docker build -t cv11-secret:bad .
```

빌더 버전에 따라 `SecretsUsedInArgOrEnv` 경고가 표시될 수 있습니다. 경고가 없어도 다음 두 명령으로 값이 이미지에 남는지 직접 확인합니다.

**명령 11-04: 이미지 설정에서 환경 변수 확인**

```bash
sudo docker image inspect -f '{{json .Config.Env}}' cv11-secret:bad
```

예상 출력: `["PATH=…","DB_PASSWORD=Secret123!"]`

**명령 11-05: 이미지를 만든 명령 기록 확인**

```bash
sudo docker history --no-trunc cv11-secret:bad | grep PASSWORD
```

예상 출력에 `ENV DB_PASSWORD=Secret123!`가 그대로 보입니다. 이미지에 접근할 수 있는 사람은 이 값을 읽을 수 있습니다. Public 저장소에 push하면 누구나 내려받아 확인할 수 있습니다.

> 확인: 비밀번호가 보인 두 위치는 어디인가요? 비밀 정보는 이미지 밖에서 전달해야 합니다. 실행 시 환경 변수로 전달해도 컨테이너 설정에 노출될 수 있으므로, 운영에서는 파일 기반 secrets나 별도 비밀 저장소를 고려합니다.

## Task 3. 자원 제한과 OOM

교안 연결: 「자원 제한: --memory와 --cpus」, 「실행 중인 컨테이너 점검: inspect · exec · stats」

![메모리 한도 64MiB를 넘으면 OOM Kill로 종료 코드 137](images/04-limits-final.png)

그림 읽기: `--memory=64m`인 컨테이너가 200MiB를 쓰려고 하면, 4주차 cgroup의 메모리 한도 때문에 커널이 프로세스를 강제 종료합니다(OOM Kill).

### 단계 12: 메모리 한도를 넘겨 OOM Kill 관찰

**명령 12-01: 64MiB 한도에서 200MiB 할당 시도**

```bash
sudo docker run --name cv11-oom --memory=64m python:3.12-slim \
  python -c "a = bytearray(200*1024*1024); print('allocated')"
```

의도한 결과: `allocated`가 출력되지 않고 바로 끝납니다.

다른 명령을 실행하기 전에 바로 다음 명령으로 종료 코드를 확인합니다.

**명령 12-02: 직전 명령의 종료 코드 확인**

```bash
echo $?
```

예상 출력: `137` — 128 + 9(SIGKILL)입니다. 강제로 종료되었다는 뜻입니다.

**명령 12-03: 종료 원인 확인**

```bash
sudo docker inspect -f 'ExitCode={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}}' cv11-oom
```

예상 출력: `ExitCode=137 OOMKilled=true` — 메모리 한도 초과로 종료되었습니다.

일반적으로 `OOMKilled=true`가 표시됩니다. 이 VM에서는 실제 메모리 초과 종료인데도 `false`가 표시되는 경우가 있습니다. 종료 코드 137만으로 원인을 단정하지 말고, 이 경우 아래에서 같은 컨테이너의 커널 기록을 확인합니다.

<details>
<summary>OOMKilled=false로 나올 때만 펼치기 — 커널의 OOM 기록 확인</summary>

**명령 12-04: 같은 컨테이너의 메모리 초과 기록 확인**

```bash
sudo journalctl -k -b --no-pager | grep -F "$(sudo docker inspect -f '{{.Id}}' cv11-oom)" | grep 'oom-kill:'
```

`constraint=CONSTRAINT_MEMCG`와 `docker-컨테이너ID.scope`가 포함된 줄을 확인합니다. 해당 컨테이너가 cgroup의 메모리 한도로 OOM 종료되었다는 기록입니다. 출력이 없으면 담당 교수에게 확인합니다.

</details>

**명령 12-05: 실험 컨테이너 삭제**

```bash
sudo docker rm cv11-oom
```

### 단계 13: 메모리 · CPU 한도 적용 확인

**명령 13-01: 메모리 128MiB, CPU 0.5개로 제한한 컨테이너 실행**

```bash
sudo docker run -d --name cv11-lim --memory=128m --cpus=0.5 busybox:1.36 sleep 600
```

**명령 13-02: 적용된 한도 확인**

```bash
sudo docker inspect -f 'Memory={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}}' cv11-lim
```

예상 출력: `Memory=134217728 NanoCpus=500000000` — 128MiB(바이트 단위)와 0.5 CPU(10억 분의 1 단위)입니다.

**명령 13-03: 자원 사용량 확인**

```bash
sudo docker stats --no-stream cv11-lim
```

`MEM USAGE / LIMIT`에 `… / 128MiB`가 보입니다. 한도를 지정하지 않으면 LIMIT은 VM 전체 메모리로 표시됩니다.

#### 연결 관찰. `--memory`와 `--cpus`는 4주차 cgroup 파일에 기록될까?

4주차에는 cgroup의 `memory.max`, `cpu.max` 파일에 값을 직접 써서 자원 한도를 정했습니다. Docker 옵션으로 지정한 한도도 같은 파일에 기록되는지 컨테이너 안에서 확인합니다.

**명령 13-04: 컨테이너의 cgroup 한도 파일 확인**

```bash
sudo docker exec cv11-lim cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max
```

예상 출력:

```text
134217728
50000 100000
```

`134217728`은 128MiB이고, `50000 100000`은 100000µs(0.1초)마다 50000µs만 CPU를 쓸 수 있다는 뜻, 즉 CPU 0.5개입니다. Docker 옵션이 결국 4주차와 같은 cgroup 설정으로 적용됩니다(7주차: Docker 옵션 → OCI `linux.resources` → cgroup).

**명령 13-05: 실험 컨테이너 삭제**

```bash
sudo docker rm -f cv11-lim
```

> 확인: 종료 코드 137만으로 OOM을 단정할 수 있나요? `OOMKilled` 또는 커널 기록으로 원인을 확인하고, 설정한 한도와 현재 사용량을 구별합니다.

## Task 4. 방문자 카운터를 Compose로 배포

교안 연결: 「Docker Compose란?」, 「compose.yaml의 항목이 만드는 실제 구성」, 「설정을 확인하고 서비스를 실행하는 흐름」

10주차에는 네트워크와 볼륨을 연결하면서 web과 Redis를 각각 실행했습니다. 이번에는 **같은 구성을 `compose.yaml`에 선언**하고 한 번에 배포합니다. Task 4~6에서 같은 프로젝트를 계속 사용합니다.

### 단계 14: 방문자 카운터 준비

**명령 14-01: 방문자 카운터 폴더로 이동**

```bash
cd ~/week11
```

`/` 요청은 Redis의 `hits`를 1 증가시키고 방문 수를 반환합니다. `/crash`는 응답하기 전에 Flask 주 프로세스를 오류 코드 1로 종료합니다.

Task 4~5에서는 `/`만 호출합니다. `/crash`는 Task 6의 재시작 확인을 위한 실습용 경로이며 실제 서비스에는 두지 않습니다.

**명령 14-02: 방문자 카운터 프로그램 작성**

```bash
cat > app.py <<'EOF'
import os
from flask import Flask
import redis

app = Flask(__name__)
r = redis.Redis(
    host=os.environ.get("REDIS_HOST", "localhost"),
    port=6379)

@app.route("/")
def index():
    count = r.incr("hits")
    return f"방문 횟수: {count}\n"

@app.route("/crash")
def crash():
    os._exit(1)   # Task 6에서 오류 종료 실험에 사용

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF
```

Task 1의 슬림 이미지와 Task 2의 일반 사용자 실행을 적용합니다. 패키지 설치를 `COPY app.py`보다 앞에 두어 소스만 바뀔 때 설치 캐시를 재사용합니다. `--no-cache-dir`는 pip 다운로드 캐시를 이미지에 남기지 않는 옵션입니다.

**명령 14-03: Dockerfile 작성**

```bash
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask redis
RUN useradd --create-home --uid 10001 appuser
COPY app.py .
USER appuser
EXPOSE 5000
CMD ["python", "app.py"]
EOF
```

이 이미지는 다음 단계에서 Compose로 빌드합니다. Flask 기본 서버는 동작 관찰용이며, 운영용 웹 서버 구성은 이번 실습 범위에 포함하지 않습니다.

`.env`는 Compose가 설정 파일의 변수를 채울 때 읽는 파일입니다. 다음 단계의 `${APP_PORT:-8080}`에 사용할 호스트 포트를 정합니다.

**명령 14-04: 처음 사용할 포트 지정**

```bash
echo 'APP_PORT=8080' > .env
```

빌드에 필요하지 않은 앞선 실험 폴더와 `.env`를 전송 대상에서 제외합니다. `.dockerignore`는 파일을 삭제하지 않으므로 Compose는 프로젝트 폴더의 `.env`를 계속 읽을 수 있습니다.

**명령 14-05: 빌드에 보내지 않을 파일 지정**

```bash
cat > .dockerignore <<'EOF'
.git/
__pycache__/
*.pyc
.env
multistage/
user/
secret/
EOF
```

### 단계 15: 여러 실행 명령을 compose.yaml로 표현

![Compose 프로젝트 안의 서비스, 네트워크, 볼륨](images/09-compose-final.png)

| 10주차의 실행 방식 | Compose의 표현 |
| --- | --- |
| `docker build -t … .` | `build: .`과 `image:` |
| `-p 호스트포트:컨테이너포트` | `ports:` |
| `-e REDIS_HOST=…` | `environment:` |
| 같은 사용자 정의 네트워크에 연결 | 프로젝트의 기본 네트워크에 자동 연결 |
| `-v 볼륨:/data` | 서비스의 `volumes:`와 최상위 `volumes:` |

web은 서비스 이름 `redis-db`로 Redis를 찾습니다. `depends_on`의 짧은 표기는 시작 순서를 정하며, Redis가 요청을 받을 준비까지 기다리는 설정은 Task 6에서 추가합니다. 접속 명령은 모두 VM 안에서 실행합니다.

`logging`은 로그 파일을 10MB씩 최대 3개로 제한합니다. `${APP_PORT:-8080}`은 `.env`의 값을 사용하고, 값이 비어 있거나 없으면 8080을 사용합니다.

**명령 15-01: compose.yaml 작성**

```bash
cat > compose.yaml <<'YAML'
services:
  web:
    build: .
    image: cv11-web:v1
    ports:
      - "127.0.0.1:${APP_PORT:-8080}:5000"
    environment:
      REDIS_HOST: redis-db
    depends_on:
      - redis-db
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
  redis-db:
    image: redis:7.4-alpine
    command: redis-server --appendonly yes
    volumes:
      - cv11-redis-data:/data

volumes:
  cv11-redis-data:
YAML
```

명령의 공통 형식은 `sudo docker compose <명령>`입니다. `compose.yaml`이 있는 `~/week11`에서 실행합니다. **`config`는 설정 확인만 하고**, `up`이 컨테이너를 생성·실행하거나 변경된 설정을 적용합니다.

**명령 15-02: 실제 적용될 설정 확인**

```bash
sudo docker compose config
```

`published: "8080"`, `name: week11_default`, `name: week11_cv11-redis-data`를 찾습니다. 폴더 이름 `week11`이 프로젝트 이름으로 사용됩니다.

`up -d --build`는 web 이미지를 빌드한 뒤 서비스들을 백그라운드로 실행합니다.

**명령 15-03: 이미지 빌드와 배포**

```bash
sudo docker compose up -d --build
```

이미지와 네트워크·볼륨이 준비되고 `week11-web-1`, `week11-redis-db-1`이 시작됩니다.

### 단계 16: 배포 결과 확인

**명령 16-01: 서비스와 포트 확인**

```bash
sudo docker compose ps
```

두 서비스가 실행 중이며 web의 포트에 `127.0.0.1:8080->5000/tcp`가 보입니다.

**명령 16-02: 첫 번째 방문**

```bash
curl -fsS http://127.0.0.1:8080/
```

새 볼륨에서 시작한 예상 응답은 `방문 횟수: 1`입니다. 기동 직후 연결 오류나 HTTP 500이 나오면 잠시 기다린 뒤 이 요청만 다시 실행합니다.

**명령 16-03: 두 번째 방문**

```bash
curl -fsS http://127.0.0.1:8080/
```

예상 응답은 `방문 횟수: 2`입니다. 이후 값은 성공한 방문 요청 수에 따라 달라집니다. 브라우저 새로고침이나 추가 요청도 방문 수를 증가시킵니다.

> 확인: 같은 요청을 두 번 보냈을 때 값이 증가했나요? 요청을 받는 web과 값을 저장하는 redis-db가 각각 어떤 역할을 하는지 설명해 봅니다.

## Task 5. 설정 변경·로그·데이터 유지

교안 연결: 「.env 치환과 컨테이너 환경 변수」, 「down과 down -v: 데이터 보존의 핵심」, 「로그 용량 관리: 로그 드라이버와 로테이션」

Task 4에서 실행한 `~/week11` 프로젝트를 그대로 사용합니다. 이번에는 소스 코드를 바꾸지 않고 호스트 포트만 바꿉니다.

### 단계 17: 포트를 바꾸면 무엇이 교체되는가?

![.env는 포트 치환에 사용되고 environment는 web 프로세스에 값을 전달](images/12-env-port.png)

**명령 17-01: 새로 사용할 8081번 포트 확인**

```bash
sudo ss -ltn | grep -E ':8081\b' || echo "8081 사용 가능"
```

사용 중인 포트가 출력되면 담당 교수에게 확인한 뒤 진행합니다.

**명령 17-02: 변경 전 컨테이너 ID 기록**

```bash
sudo docker compose ps --format 'table {{.Service}}\t{{.ID}}'
```

출력된 두 ID를 기록합니다. 포트를 바꾼 뒤 어느 ID가 바뀌는지 비교합니다.

**명령 17-03: .env의 포트 변경**

```bash
echo 'APP_PORT=8081' > .env
```

**명령 17-04: 치환된 포트 확인**

```bash
sudo docker compose config | grep published
```

예상 출력은 `published: "8081"`입니다. 아직 실행 중인 컨테이너에는 반영되지 않았습니다.

**명령 17-05: 변경된 구성 적용**

```bash
sudo docker compose up -d
```

출력에서 web의 `Recreated`와 redis-db의 `Running`을 비교합니다.

**명령 17-06: 변경 후 컨테이너 ID 비교**

```bash
sudo docker compose ps --format 'table {{.Service}}\t{{.ID}}'
```

web은 포트 매핑이 바뀌어 새 컨테이너가 되었고, Redis의 ID는 같습니다.

**명령 17-07: 새 포트에서 방문 수 확인**

```bash
curl -fsS http://127.0.0.1:8081/
```

예상 응답은 `방문 횟수: 3`입니다. web을 교체해도 Redis의 값은 이어집니다. 연결 오류가 나면 잠시 후 같은 요청을 다시 실행합니다.

**명령 17-08: web에 전달된 환경 변수 확인**

```bash
sudo docker compose exec -T web python -c 'import os; print("APP_PORT =", os.getenv("APP_PORT")); print("REDIS_HOST =", os.getenv("REDIS_HOST"))'
```

예상 출력은 `APP_PORT = None`, `REDIS_HOST = redis-db`입니다. `.env`는 Compose 설정의 값을 채우는 데 사용했고, 컨테이너에 전달할 값은 `environment`에 별도로 선언했습니다. `exec -T`는 별도의 대화형 터미널을 만들지 않고 명령을 실행합니다.

### 단계 18: down과 down -v의 결과 비교

`down`은 이 프로젝트의 컨테이너와 네트워크를 삭제합니다. 볼륨은 남기므로 다시 배포할 때 데이터를 이어 쓸 수 있습니다. `down -v`는 이 예제의 Named Volume도 삭제하므로 방문 수가 초기화됩니다.

![down은 볼륨을 유지해 카운터가 이어지고 down -v는 볼륨까지 삭제해 1부터 시작](images/13-volume-lifecycle.png)

**명령 18-01: 볼륨을 남기고 서비스 내리기**

```bash
sudo docker compose down
```

**명령 18-02: 볼륨이 남았는지 확인**

```bash
sudo docker volume ls --filter name=week11_cv11-redis-data
```

`week11_cv11-redis-data`가 남습니다.

**명령 18-03: 다시 배포**

```bash
sudo docker compose up -d
```

**명령 18-04: 보존된 방문 수 확인**

```bash
curl -fsS http://127.0.0.1:8081/
```

예상 응답은 `방문 횟수: 4`입니다. 명령 17-07의 값보다 1 증가했는지 봅니다.

**명령 18-05: 이번에는 실습 볼륨까지 삭제**

```bash
sudo docker compose down -v
```

출력에 `week11_cv11-redis-data` 볼륨의 삭제가 포함됩니다. 이 명령은 지금 실습 중인 `~/week11` 폴더에서 실행합니다.

**명령 18-06: 빈 볼륨으로 다시 배포**

```bash
sudo docker compose up -d
```

**명령 18-07: 초기화된 방문 수 확인**

```bash
curl -fsS http://127.0.0.1:8081/
```

예상 응답은 `방문 횟수: 1`입니다. 재배포 직후 연결 오류가 나면 잠시 후 해당 요청만 다시 실행합니다.

| 비교 | 컨테이너·네트워크 | 볼륨 | 재배포 후 방문 수 |
| --- | --- | --- | --- |
| `down` | 삭제 | 유지 | 이어서 증가 |
| `down -v` | 삭제 | 삭제 | 1부터 시작 |

명령 18-04와 18-07 모두 새 컨테이너에서 실행했습니다. 결과가 달라진 이유를 **연결한 볼륨**으로 설명해 봅니다.

### 단계 19: 요청 한 번을 로그와 데이터에서 확인

![web의 stderr와 Redis의 stdout을 Docker가 수집하고 compose logs로 조회](images/05-logs-final.png)

로그는 요청과 오류를 기록합니다. Redis의 `hits` 값은 실제 데이터이므로 로그와 별도로 확인합니다. 그림의 로그 문구는 흐름을 설명한 예시이며, 실제 시간·접두어·메시지는 다릅니다.

**명령 19-01: 최근 요청 로그 확인**

```bash
sudo docker compose logs --tail 5 web
```

`GET /`와 응답 코드 `200`을 찾습니다. Docker는 표준 출력(stdout)과 표준 오류(stderr)를 수집하며, 이 Flask 서버의 접근 로그는 stderr로 출력됩니다.

**명령 19-02: Redis에 저장된 값 확인**

```bash
sudo docker compose exec -T redis-db redis-cli get hits
```

추가 방문이 없으면 `1`입니다. `GET hits`는 값을 읽으므로 방문 수가 증가하지 않습니다.

**명령 19-03: Docker의 기본 로그 드라이버 확인**

```bash
sudo docker info --format '{{.LoggingDriver}}'
```

수업 VM의 예상 출력은 `json-file`입니다. 크기 제한을 따로 설정하지 않은 json-file 로그는 계속 커질 수 있습니다.

명령 15-01의 `logging` 설정이 web에 적용되었는지 확인합니다. `max-size: 10m`은 파일별 크기, `max-file: 3`은 현재 파일을 포함한 보관 개수입니다. 여기서는 대량 로그를 발생시키지 않고 적용된 설정을 확인합니다.

**명령 19-04: web에 적용한 로그 옵션 확인**

```bash
sudo docker inspect -f '{{json .HostConfig.LogConfig}}' "$(sudo docker compose ps -q web)"
```

예상 출력: `{"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}`

![로그 로테이션 설정 유무 비교](images/06-log-rotation-final.png)

**명령 19-05: Docker 디스크 사용량 확인**

```bash
sudo docker system df
```

이미지·컨테이너·볼륨·빌드 캐시의 사용량과 `RECLAIMABLE`을 확인합니다. 실습 마지막에는 이번 주 자원만 이름을 지정해 정리합니다.

> 확인: 포트 변경으로 바뀐 ID, `down` 후 남은 볼륨, web에 적용된 로그 한도를 각각 확인했나요?

## Task 6. 상태 검사·장애·복구

교안 연결: 「운영 목적에 맞는 재시작 정책 선택」, 「실습의 /crash는 무엇을 확인하나?」, 「상태 확인: HEALTHCHECK」, 「시작 순서와 준비 완료 대기」

같은 프로젝트에 상태 검사와 재시작 정책을 추가합니다. 다음 세 가지를 구별합니다.

| 설정 | 역할 |
| --- | --- |
| `healthcheck` | 검사 명령의 결과로 건강 상태를 표시 |
| `restart: on-failure` | 주 프로세스가 오류로 종료하면 Docker Engine이 재시작 |
| `depends_on: … service_healthy` | Compose로 서비스를 시작할 때 의존 서비스의 건강 상태 확인 |

### 단계 20: 기존 구성에 상태 검사와 재시작 정책 추가

![Redis 검사 성공은 healthy, 연속 실패는 unhealthy로 표시되지만 자동 재시작과는 별개](images/08-health-final.png)

추가할 부분은 두 서비스의 `restart`, Redis의 `healthcheck`, web의 `condition: service_healthy`입니다. 포트·볼륨·로그 설정은 유지합니다.

검사 명령은 평소에 `PONG` 응답을 확인합니다. 실습용 파일 `/tmp/fail-health`가 있으면 검사만 실패시킵니다. **Redis 프로세스를 고장 내는 실험은 아닙니다.** 검사 간격은 2초이고, 2회 연속 실패하면 `unhealthy`가 됩니다.

**명령 20-01: compose.yaml에 복구 설정 추가**

```bash
cat > compose.yaml <<'YAML'
services:
  web:
    build: .
    image: cv11-web:v1
    ports:
      - "127.0.0.1:${APP_PORT:-8080}:5000"
    environment:
      REDIS_HOST: redis-db
    restart: on-failure
    depends_on:
      redis-db:
        condition: service_healthy
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
  redis-db:
    image: redis:7.4-alpine
    command: redis-server --appendonly yes
    restart: on-failure
    volumes:
      - cv11-redis-data:/data
    healthcheck:
      test:
        - CMD-SHELL
        - |
          if [ -f /tmp/fail-health ]; then
            echo "probe blocked"
            exit 1
          fi
          redis-cli ping | grep -qx PONG
      interval: 2s
      timeout: 2s
      retries: 2

volumes:
  cv11-redis-data:
YAML
```

**명령 20-02: 변경된 설정 확인**

```bash
sudo docker compose config
```

**명령 20-03: 변경된 구성 적용**

```bash
sudo docker compose up -d
```

Redis가 `Healthy`가 된 다음 web이 시작됩니다. 설정 변경으로 컨테이너가 재생성되어도 같은 볼륨을 사용합니다. web이 시작된 뒤 **10초 정도 기다립니다.**

### 단계 21: 검사만 실패하면 컨테이너가 재시작할까?

**명령 21-01: Redis의 정상 상태와 ID 기록**

```bash
sudo docker inspect -f 'id={{printf "%.12s" .Id}} status={{.State.Status}} health={{.State.Health.Status}} restarts={{.RestartCount}}' "$(sudo docker compose ps -q redis-db)"
```

예상 출력: `id=… status=running health=healthy restarts=0`

**명령 21-02: web의 상태와 ID 기록**

```bash
sudo docker inspect -f 'id={{printf "%.12s" .Id}} status={{.State.Status}} restarts={{.RestartCount}}' "$(sudo docker compose ps -q web)"
```

예상 출력: `id=… status=running restarts=0`. 두 컨테이너의 ID를 기록합니다.

**명령 21-03: Redis 검사만 실패시키기**

```bash
sudo docker compose exec -T redis-db touch /tmp/fail-health
```

출력 없이 파일이 생성됩니다. **약 6초 기다린 뒤** 확인합니다.

**명령 21-04: 검사 실패 후 Redis 상태 확인**

```bash
sudo docker inspect -f 'id={{printf "%.12s" .Id}} status={{.State.Status}} health={{.State.Health.Status}} restarts={{.RestartCount}}' "$(sudo docker compose ps -q redis-db)"
```

예상 출력: `id=… status=running health=unhealthy restarts=0`. ID가 그대로이며, 검사 실패만으로 재시작하지 않습니다.

**명령 21-05: 실행 중인 web으로 접속**

```bash
curl -fsS http://127.0.0.1:8081/
```

추가 방문이 없으면 `방문 횟수: 2`입니다. Redis는 검사만 실패했으며 실제 요청은 처리합니다. `service_healthy`가 이미 실행 중인 web을 정지시키지는 않습니다. 실패 표시 파일은 그대로 둡니다.

### 단계 22: 주 프로세스가 오류로 종료되면?

이번에는 web의 `/crash`를 호출합니다. HTTP 500 응답만 반환하는 것과 달리, `os._exit(1)`로 주 프로세스가 종료됩니다. `on-failure`가 이를 감지하면 Docker Engine이 **같은 컨테이너를 다시 실행**합니다.

![web의 crash 요청이 주 프로세스를 exit 1로 종료시키고 Engine이 같은 컨테이너를 재시작](images/07-crash.png)

**명령 22-01: web을 오류 코드 1로 종료 — 의도한 오류**

```bash
curl -fsS http://127.0.0.1:8081/crash
```

예상 출력: `curl: (52) Empty reply from server` 또는 연결 재설정 오류. **한 번만 호출하고 약 3초 기다립니다.** `/crash`는 방문 수를 증가시키지 않습니다.

**명령 22-02: web의 ID와 재시작 횟수 비교**

```bash
sudo docker inspect -f 'id={{printf "%.12s" .Id}} status={{.State.Status}} restarts={{.RestartCount}}' "$(sudo docker compose ps -a -q web)"
```

예상 출력: `id=… status=running restarts=1`. 명령 21-02와 ID가 같습니다. 새 컨테이너를 만든 것이 아니라 **Docker Engine이 같은 컨테이너를 재시작**했습니다. 아직 `restarting`이면 잠시 후 확인합니다.

**명령 22-03: Redis는 여전히 검사 실패 상태인지 확인**

```bash
sudo docker inspect -f 'status={{.State.Status}} health={{.State.Health.Status}} restarts={{.RestartCount}}' "$(sudo docker compose ps -q redis-db)"
```

예상 출력: `status=running health=unhealthy restarts=0`. Engine의 자동 재시작은 Compose의 `service_healthy` 조건을 다시 검사하는 작업이 아닙니다.

### 단계 23: Compose로 시작을 요청하면?

**명령 23-01: web만 직접 정지**

```bash
sudo docker compose stop web
```

**명령 23-02: web이 정지 상태로 남는지 확인**

```bash
sudo docker compose ps -a web
```

web은 `Exited` 상태입니다. 사용자가 직접 정지시켰으므로 `on-failure`가 다시 시작시키지 않습니다.

**명령 23-03: Compose로 web 시작 요청 — 의도한 오류**

```bash
sudo docker compose up -d web
```

예상 출력: `dependency failed to start: container … is unhealthy`. 이번에는 **Compose가 Redis의 건강 상태를 확인**하여 web 시작을 막습니다.

**명령 23-04: Redis 검사 복구**

```bash
sudo docker compose exec -T redis-db rm -f /tmp/fail-health
```

**약 4초 기다린 뒤** 건강 상태를 확인합니다.

**명령 23-05: Redis의 healthy 상태 확인**

```bash
sudo docker inspect -f '{{.State.Health.Status}}' "$(sudo docker compose ps -q redis-db)"
```

예상 출력: `healthy`. 아직 `unhealthy`이면 잠시 기다린 뒤 이 명령을 다시 실행합니다.

**명령 23-06: Compose로 web 시작 재요청**

```bash
sudo docker compose up -d web
```

이번에는 의존 서비스가 `healthy`이므로 web이 시작됩니다.

**명령 23-07: 복구된 서비스의 방문 수 확인**

```bash
curl -fsS http://127.0.0.1:8081/
```

추가 방문이 없으면 `방문 횟수: 3`입니다. 연결 오류가 나면 잠시 후 같은 요청을 다시 실행합니다. Redis 프로세스와 볼륨이 유지되어 방문 수가 이어집니다.

![같은 Redis unhealthy 상태에서 Engine 자동 재시작은 진행되고 Compose 시작 요청은 건강 조건으로 차단됨](images/11-recovery-boundaries.png)

| 상황 | 관찰 결과 | 동작 주체 |
| --- | --- | --- |
| 검사만 실패 | Redis는 `running / unhealthy`, 재시작 0회 | HEALTHCHECK가 상태를 표시 |
| `/crash`로 web 오류 종료 | 같은 web ID, 재시작 1회 | Docker Engine의 `on-failure` |
| web 정지 후 `compose up` | Redis가 `unhealthy`이면 시작 실패 | Compose의 `service_healthy` |
| 검사 복구 후 `compose up` | web 시작, 방문 수 유지 | Compose가 준비 조건 확인 |

> 확인: Redis가 똑같이 `unhealthy`인데 명령 22-02와 23-03의 결과가 달랐던 이유를, 동작 주체와 검사한 조건으로 설명해 봅니다.

## 관찰 기록

예상값을 옮기지 말고 실제 출력과 이유를 한 문장씩 적습니다.

| 항목 | 기록할 질문 | 나의 관찰 |
| --- | --- | --- |
| 이미지 경량화 | 두 이미지의 크기와 실행 결과는? 정확한 이미지 고정에 사용하는 참조는? | |
| USER·비밀 정보 | 같은 `/etc/test` 생성 결과가 달랐던 이유와 ENV 값이 보인 두 명령은? | |
| 자원 제한 | OOM 종료 코드와 `OOMKilled`는? cgroup 파일에 기록된 한도는? | |
| Compose | 10주차 네트워크·볼륨·포트 옵션은 YAML 어디에 대응하는가? | |
| 설정 변경 | 포트를 바꿨을 때 어느 컨테이너 ID가 바뀌었는가? | |
| 영속성 | `down`과 `down -v` 후 방문 수가 다른 이유는? | |
| 로그 | 요청의 응답 코드와 Redis 값, 로그 용량 제한은? | |
| 상태와 복구 | Redis가 똑같이 unhealthy인데 명령 22-02와 23-03의 결과가 다른 이유는? | |

## 실습 자원 정리

### 단계 24: 이번 주에 만든 자원 정리

**명령 24-01: Compose 프로젝트 삭제 — 볼륨 포함**

```bash
cd ~/week11 && sudo docker compose down -v
```

컨테이너·네트워크와 `week11_cv11-redis-data` 볼륨이 삭제됩니다.

**명령 24-02: 실습에서 빌드한 이미지 삭제**

```bash
sudo docker image rm cv11-web:v1 cv11-hello:single cv11-hello:multi cv11-user:v1 cv11-secret:bad
```

복습용 `~/week11` 폴더는 남깁니다. 다음에 처음부터 실습하면 명령 14-04와 15-01에서 초기 포트와 구성을 다시 작성합니다.

## 자주 발생하는 문제

| 증상 | 확인할 것 |
| --- | --- |
| `'compose' is not a docker command` | 명령 02-02의 Compose 설치 |
| `port is already allocated` | 명령 04-01~04-03 또는 17-01에서 포트 점유 확인 |
| `container name … is already in use` | 이번 주 해당 실험 컨테이너가 남았는지 확인 후 이름을 지정해 정리 |
| 명령 12-01에서 `allocated` 출력 | `--memory=64m` 확인. 정확히 입력했다면 VM의 메모리·swap 설정을 교수자에게 확인 |
| curl 연결 오류·HTTP 500 | 기동 직후면 잠시 후 해당 요청만 재실행. 계속되면 `sudo docker compose logs --tail 20` 확인 |
| 방문 수가 예상보다 큼 | 성공한 추가 요청이 있었는지 확인. 직전 값과의 차이로 비교 |
| 포트가 예상과 다름 | `.env` 값과 `sudo docker compose config`의 `published` 확인 |
| `no configuration file provided` | `cd ~/week11`로 이동 |
| 명령 23-03에서 unhealthy 오류 | 의도한 결과. 검사 복구 후 명령 23-06에서 다시 시작 |
| 명령 23-06에서도 unhealthy 오류 | 명령 23-04 실행 후 23-05에서 `healthy`가 될 때까지 기다림 |
| 빌드 중 패키지 다운로드 실패 | 준비 단계의 MTU와 VM의 인터넷 연결 확인 |
| heredoc 뒤 `>`가 계속 나옴 | `Ctrl+C` 후 마지막 `EOF` 또는 `YAML`까지 다시 복사 |

## 이론과 다음 단계 연결

이미지를 작게 만들고 일반 사용자로 실행하며, 비밀 정보는 이미지에 넣지 않습니다. 자원과 로그 용량에 한도를 두고, 여러 서비스의 구성을 Compose로 선언합니다. 컨테이너 교체와 데이터 삭제, 건강 상태와 프로세스 종료, Engine의 재시작과 Compose의 시작 조건을 구별하면 실행 결과를 설명할 수 있습니다.

## 참고 자료

- 수업 교안: `클라우드가상화_11주차_개념과적용.pptx`
- 이미지 고정: [digest로 이미지 받기](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier)
- 이미지: [Building best practices](https://docs.docker.com/build/building/best-practices/), [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- 보안: [Dockerfile USER](https://docs.docker.com/reference/dockerfile/#user), [Build secrets](https://docs.docker.com/build/building/secrets/)
- 자원·로그: [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/), [JSON File logging driver](https://docs.docker.com/engine/logging/drivers/json-file/)
- Compose: [변수 치환](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/), [시작 순서와 건강 상태](https://docs.docker.com/compose/how-tos/startup-order/), [재시작 정책](https://docs.docker.com/engine/containers/start-containers-automatically/)

예상 출력은 수업 VM 기준이며, 이미지 크기·ID·시간·진행 메시지 형식은 환경에 따라 다릅니다.
