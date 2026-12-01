# 11주차 실습 — Docker 실무 활용과 Docker Compose

[전체 주차 목록](../README.md) · [10주차 실습](../week10/README.md)

10주차에는 web과 redis-db를 나누어 실행하고, 볼륨과 사용자 정의 네트워크로 방문자 카운터를 완성했습니다. 마지막 주차인 이번 주에는 교안에서 배운 운영 기능을 **항목마다 명령 몇 개로 간단히 확인**합니다. 이미지·보안·자원·로그·재시작·상태 검사를 먼저 `docker` 명령으로 확인하고, 마지막에 같은 설정을 **Docker Compose로 묶어 배포**합니다.

학습 목표: 운영에 필요한 Docker 관리 기능(이미지 경량화 · USER · 자원 제한 · 로그 관리 · restart · HEALTHCHECK)을 실행 결과로 확인하고, compose.yaml로 web + redis-db를 배포합니다.

## 먼저 알아 둘 용어

| 용어 | 한 줄 설명 |
| --- | --- |
| digest | 이미지 내용을 식별하는 값. 확인한 `이름@sha256:…` 전체 참조로 같은 이미지를 지정 |
| 멀티 스테이지 빌드 | 빌드 단계와 실행 단계를 나누어, 실행에 필요한 결과물만 최종 이미지에 담는 방법 |
| USER | 컨테이너의 실행 계정을 지정하는 Dockerfile 명령. 이번 실습에서는 일반 사용자로 지정 |
| OOM Kill | 메모리 한도를 넘어 커널이 프로세스를 강제 종료하는 것. 종료 코드 137과 OOM 상태로 확인 |
| 로그 로테이션 | 로그 파일이 일정 크기가 되면 새 파일로 바꾸고 오래된 파일을 지우는 것 |
| restart 정책 | 컨테이너 종료 후 재시작 조건을 정하는 규칙. 이 실습은 오류 종료에 반응하는 `on-failure` 사용 |
| HEALTHCHECK | 컨테이너 안에서 검사 명령을 주기적으로 실행해 healthy / unhealthy를 표시 |
| Docker Compose | 여러 컨테이너 · 네트워크 · 볼륨을 `compose.yaml` 하나로 정의하고 한 번에 실행하는 도구 |

## 실습 전체 흐름

![준비부터 이미지 관리, 컨테이너 보안, 자원 제한, 로그·재시작·상태 검사, Docker Compose 배포와 정리까지의 실습 흐름](images/00-task-overview.png)

교안 순서대로 Task 1~4에서 `docker` 명령으로 각 기능을 확인하고, Task 5에서 앞에서 사용한 실행 옵션을 `compose.yaml`로 옮겨 배포합니다. 각 Task는 결과를 확인하는 데 필요한 명령만 실행합니다.

| 구간 | 교안 | 직접 확인할 것 | 예상 시간 |
| --- | --- | --- | --- |
| 준비 | — | Docker·Compose·이미지·포트·MTU 확인 | 10분 |
| Task 1 | ① 이미지 관리 | 이미지 크기와 digest, 멀티 스테이지 빌드의 크기 차이 | 15분 |
| Task 2 | ② 컨테이너 보안 | USER로 바뀐 실행 계정, 이미지에 남은 비밀번호 | 10분 |
| Task 3 | ③ 자원 제한 | 메모리 초과 종료(137)와 cgroup에 기록된 한도 | 10분 |
| Task 4 | ④ 로그 · ⑤ 재시작과 상태 검사 | 로그 옵션, healthy 표시, 오류 종료 후 자동 재시작, 직접 정지 | 20분 |
| Task 5 | ⑥ Compose 배포 | 같은 설정을 compose.yaml로 배포, down 후 데이터 유지 | 15분 |
| 정리 | — | 이번 주에 만든 자원 삭제 | 5분 |

약 85분 기준이며, 이미지 다운로드와 빌드 시간에 따라 달라질 수 있습니다. **모든 명령은 SSH로 접속한 Ubuntu VM의 Bash에서**, 코드 블록 하나씩 순서대로 실행합니다. `명령 11-03`은 수업에서 “11단계 3번 명령”으로 부릅니다. 여러 줄 블록은 마지막 `EOF` 또는 `YAML`까지 함께 복사합니다.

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

Ubuntu의 `docker.io`에는 Compose가 포함되어 있지 않을 수 있습니다. Task 5에서 사용하므로 미리 설치합니다. 이미 설치되어 있으면 그대로 넘어갑니다.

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

### 단계 04: 컨테이너 중지·MTU 확인과 작업 폴더 준비

이번 실습은 VM의 8080번 포트를 사용합니다.

**명령 04-01: 컨테이너의 포트 사용 현황 확인**

```bash
sudo docker ps --format '{{.Names}}  {{.Ports}}'
```

다음 명령은 실습 VM에서 실행 중인 모든 컨테이너를 중지합니다.

**명령 04-02: 실행 중인 모든 컨테이너 중지**

```bash
sudo docker ps -q | xargs -r sudo docker stop
```

`docker ps -q`는 실행 중인 컨테이너의 ID만 출력합니다. `xargs -r`은 ID가 있을 때만 `docker stop`을 실행합니다. 컨테이너를 삭제하지는 않습니다.

[8주차에서 설정한 MTU](../week08/README.md#docker-네트워크-mtu-설정)가 유지되고 있는지 확인합니다. Task 4에서 이미지를 빌드할 때 `pip install`이 인터넷에서 패키지를 받으므로 필요합니다.

**명령 04-03: VM 네트워크와 Docker 기본 브리지 MTU 확인**

```bash
ip -o link show | awk '$2 == "ens3:" || $2 == "docker0:"'
```

`ens3`와 `docker0` 두 줄이 표시되고, 두 줄의 `mtu`가 모두 **`1442`이면 설정이 완료된 상태**입니다. 아래 접힌 부분은 건너뛰고 **명령 04-07**로 진행합니다.

<details>
<summary>Docker 기본 브리지의 MTU가 1442가 아닐 때만 펼치기 — 명령 04-04~04-06</summary>

VM의 `ens3`가 `1442`인데 `docker0`의 값이 다르면 아래 명령을 실행합니다. `ens3`도 `1442`가 아니라면 먼저 담당 교수에게 VM 네트워크 설정을 확인합니다.

8주차와 동일하게 Docker 설정 파일을 작성하고 MTU 값을 `1442`로 설정합니다. 아래 명령은 기존 파일 내용을 덮어씁니다.

**명령 04-04: Docker 기본 브리지 MTU 설정**

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "mtu": 1442
}
EOF
```

**명령 04-05: Docker 재시작**

```bash
sudo systemctl restart docker
```

**명령 04-06: 적용된 Docker MTU 확인**

```bash
ip -o link show docker0
```

출력의 `mtu 1442`를 확인한 뒤 **명령 04-07**로 진행합니다.

</details>

**명령 04-07: 실습 폴더 만들기**

```bash
mkdir -p ~/week11/multistage ~/week11/user ~/week11/secret
```

**명령 04-08: 실습 폴더로 이동**

```bash
cd ~/week11
```

`~/week11`이 Task 4~5의 방문자 카운터 폴더이자, Task 5에서 Compose 프로젝트 이름(`week11`)이 됩니다.

## Task 1. 이미지 관리

### 단계 05: 베이스 이미지 크기와 digest 확인

**명령 05-01: Python 이미지 크기 비교**

```bash
sudo docker image ls python
```

예상 출력의 형태:

```text
IMAGE                ID             DISK USAGE   CONTENT SIZE
python:3.12-alpine   …              74.8MB         …
python:3.12-slim     …               179MB         …
```

같은 Python 3.12라도 베이스에 따라 크기가 다릅니다. 숫자와 출력 형식은 환경에 따라 다를 수 있습니다.

![태그는 가리키는 이미지가 바뀔 수 있고 digest는 확인한 이미지 내용을 지정](images/10-digest.png)

**명령 05-02: 받은 이미지의 digest 참조 확인**

```bash
sudo docker image inspect -f '{{index .RepoDigests 0}}' python:3.12-slim
```

예상 출력의 형태: `python@sha256:…` (64자리 값). 태그는 나중에 다른 이미지를 가리킬 수 있지만, 이 전체 참조는 확인한 이미지 내용 그대로를 가리킵니다. `docker pull`이나 Dockerfile의 `FROM`에 이 값을 그대로 쓰면 같은 이미지로 고정됩니다.

**명령 05-03: 확인한 digest로 이미지 받기**

```bash
sudo docker pull "$(sudo docker image inspect -f '{{index .RepoDigests 0}}' python:3.12-slim)"
```

`$(...)`는 명령 05-02에서 확인한 전체 digest 참조를 `docker pull`에 전달합니다. 태그가 가리키는 최신 이미지가 아니라 **현재 로컬 이미지에서 확인한 digest의 이미지**를 받습니다. 이미 같은 이미지가 있으므로 최신 상태라는 메시지가 나올 수 있습니다.

### 단계 06: 멀티 스테이지 빌드로 이미지 크기 줄이기

![멀티 스테이지 빌드: 1단계에서 컴파일하고 2단계에는 결과물만 복사](images/01-multistage-final.png)

같은 C 프로그램을 **컴파일러가 남는 단일 단계 이미지**와 **결과물만 담은 멀티 스테이지 이미지**로 만들어 크기를 비교합니다.

**명령 06-01: 실습 폴더로 이동**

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

**명령 06-03: 단일 단계 Dockerfile 작성 — 컴파일러가 최종 이미지에 남음**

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

**명령 06-04: 멀티 스테이지 Dockerfile 작성 — 결과물만 복사**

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

`-static`은 실행에 필요한 라이브러리를 실행 파일 안에 포함하는 옵션입니다. 그래서 2단계에는 완성된 파일만 복사해도 실행됩니다.

**명령 06-05: 두 이미지 빌드**

```bash
sudo docker build -f Dockerfile.single -t cv11-hello:single . && sudo docker build -t cv11-hello:multi .
```

두 번째 빌드는 같은 설치·컴파일 단계의 캐시(`CACHED`)를 재사용하므로 빨리 끝납니다.

**명령 06-06: 멀티 스테이지 이미지 실행**

```bash
sudo docker run --rm cv11-hello:multi
```

예상 출력: `Hello from multi-stage build`

**명령 06-07: 두 이미지 크기 비교**

```bash
sudo docker image ls cv11-hello
```

예상 출력의 형태:

```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
cv11-hello:multi     9ec138ccc461       6.89MB         2.24MB
cv11-hello:single    b781a1f9ea19        290MB         78.7MB
```

위 수치는 실제 실습 출력 예시입니다. 이미지 ID와 크기는 베이스 이미지 및 빌드 시점에 따라 달라질 수 있습니다.

> 확인: 같은 프로그램인데 크기가 크게 다른 이유를, 최종 이미지에 남은 파일(컴파일러 유무)로 설명해 봅니다.

## Task 2. 컨테이너 보안

### 단계 07: USER로 실행 계정 바꾸기

![root 실행과 일반 사용자 실행 비교](images/02-user-final.png)

**명령 07-01: 실습 폴더로 이동**

```bash
cd ~/week11/user
```

**명령 07-02: 기본 이미지의 root 실행 계정 확인**

```bash
sudo docker run --rm python:3.12-slim id
```

예상 출력: `uid=0(root) gid=0(root) groups=0(root)`

기본 이미지에서 실행되는 프로세스가 root임을 확인합니다. 호스트에서 붙인 `sudo`는 Docker 실행 권한을 위한 것이며, 컨테이너 내부의 실행 계정은 이미지의 USER 설정 또는 `docker run --user`로 결정됩니다.

**명령 07-03: root로 시스템 폴더에 파일 만들기 — 성공 확인**

```bash
sudo docker run --rm python:3.12-slim sh -c 'touch /etc/test && ls -l /etc/test'
```

`/etc/test` 파일이 생성되고 소유자가 `root`인 파일 정보가 표시됩니다. 뒤의 일반 사용자 이미지에서도 같은 `touch /etc/test`를 실행하여 결과를 비교합니다. 이 파일은 컨테이너 내부에만 생성되며, `--rm`으로 컨테이너가 종료될 때 함께 사라집니다.

**명령 07-04: USER를 지정한 Dockerfile 작성**

```bash
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
RUN useradd --create-home --uid 10001 appuser
USER appuser
WORKDIR /home/appuser
CMD ["id"]
EOF
```

**명령 07-05: 이미지 빌드**

```bash
sudo docker build -t cv11-user:v1 .
```

**명령 07-06: 실행 계정 확인**

```bash
sudo docker run --rm cv11-user:v1
```

예상 출력: `uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)` — USER를 지정하지 않은 `python:3.12-slim`은 root(uid 0)로 실행됩니다.

**명령 07-07: 시스템 폴더에 파일 만들기 — 의도한 오류**

```bash
sudo docker run --rm cv11-user:v1 touch /etc/test
```

의도한 오류: `touch: cannot touch '/etc/test': Permission denied` — 앱에 취약점이 있어도 일반 사용자 권한으로는 시스템 파일을 바꿀 수 없어 피해 범위가 줄어듭니다.

### 단계 08: 이미지에 넣은 비밀번호가 보이는지 확인

![Dockerfile에 넣은 비밀 정보가 inspect와 history로 보임](images/03-secret-final.png)

아래 `Secret123!`은 노출을 관찰하기 위한 가짜 값입니다.

**명령 08-01: 실습 폴더로 이동**

```bash
cd ~/week11/secret
```

**명령 08-02: 잘못된 예 — 비밀번호를 ENV로 기록한 Dockerfile**

```bash
cat > Dockerfile <<'EOF'
FROM busybox:1.36
ENV DB_PASSWORD=Secret123!
CMD ["sleep", "3600"]
EOF
```

**명령 08-03: 이미지 빌드**

```bash
sudo docker build -t cv11-secret:bad .
```

빌더 버전에 따라 `SecretsUsedInArgOrEnv` 경고가 표시될 수 있습니다.

**명령 08-04: 이미지 설정과 빌드 기록에서 비밀번호 찾기**

`docker history`는 **Docker 이미지의 레이어 구성, 생성 명령어 및 각 레이어의 크기를 확인하는 명령어**입니다.

```bash
sudo docker image inspect -f '{{json .Config.Env}}' cv11-secret:bad
sudo docker history --no-trunc cv11-secret:bad | grep PASSWORD
```

두 출력 모두에 `DB_PASSWORD=Secret123!`가 보입니다. 컨테이너를 실행하지 않아도, 이미지를 받은 사람은 누구나 이 값을 읽을 수 있습니다.

> 확인: 비밀번호가 보인 두 위치는 어디인가요? 비밀 정보는 이미지가 아니라 실행 환경에서 전달해야 합니다.

## Task 3. 자원 제한

![메모리 한도 64MiB를 넘으면 OOM Kill로 종료 코드 137](images/04-limits-final.png)

### 단계 09: 메모리 한도를 넘기면?

**명령 09-01: 64MiB 한도에서 200MiB 할당 시도**

```bash
sudo docker run --name cv11-oom --memory=64m python:3.12-slim \
  python -c "a = bytearray(200*1024*1024); print('allocated')"
```

의도한 결과: `allocated`가 출력되지 않고 바로 끝납니다. 다른 명령을 실행하기 전에 바로 다음 명령을 실행합니다.

**명령 09-02: 직전 명령의 종료 코드 확인**

```bash
echo $?
```

예상 출력: `137` — 128 + 9(SIGKILL), 즉 강제로 종료되었다는 뜻입니다.

**명령 09-03: 컨테이너의 커널 OOM 기록 확인**

```bash
sudo journalctl -k -b --no-pager | grep -F "$(sudo docker inspect -f '{{.Id}}' cv11-oom)" | grep 'oom-kill:'
```

해당 컨테이너의 기록에 `constraint=CONSTRAINT_MEMCG`가 보이면 **cgroup의 메모리 한도 초과로 OOM 종료된 것**입니다. 종료 코드 `137`만으로는 OOM을 단정할 수 없으며, 기록이 없으면 이 명령만으로 원인을 확인할 수 없습니다.

### 단계 10: 한도는 cgroup 파일에 기록될까?

**명령 10-01: 메모리 128MiB, CPU 0.5개로 제한한 컨테이너에서 cgroup 파일 읽기**

```bash
sudo docker run --rm --memory=128m --cpus=0.5 busybox:1.36 \
  cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max
```

예상 출력:

```text
134217728
50000 100000
```

`134217728`은 128MiB이고, `50000 100000`은 0.1초마다 0.05초만 CPU를 쓸 수 있다는 뜻, 즉 CPU 0.5개입니다. Docker 옵션이 4주차에 직접 쓴 cgroup 파일과 같은 곳에 기록됩니다.

> 확인: 종료 코드 137만으로 OOM이라고 단정할 수 있나요? 어떤 커널 기록을 함께 확인했나요?

## Task 4. 로그·재시작·상태 검사

10주차처럼 방문자 카운터를 `docker` 명령으로 실행하되, 교안에서 배운 **상태 검사·재시작·로그 옵션**을 함께 지정합니다. 이 폴더와 이미지는 Task 5에서 그대로 사용합니다.

### 단계 11: 방문자 카운터 이미지 만들기

**명령 11-01: 방문자 카운터 폴더로 이동**

```bash
cd ~/week11
```

`/` 요청은 Redis의 `hits`를 1 증가시키고, `/crash`는 재시작 실험을 위해 주 프로세스를 오류 코드 1로 종료합니다. `/crash`는 실습용 경로이며 실제 서비스에는 두지 않습니다.

**명령 11-02: 방문자 카운터 프로그램 작성**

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
    os._exit(1)   # 재시작 실험용: 주 프로세스를 오류 코드 1로 종료

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF
```

Task 1의 slim 이미지, Task 2의 일반 사용자, 교안의 빌드 최적화(패키지 설치를 소스 복사보다 앞에, `--no-cache-dir`)를 적용합니다.

**명령 11-03: Dockerfile 작성**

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

**명령 11-04: 빌드에 보내지 않을 파일 지정**

```bash
cat > .dockerignore <<'EOF'
.env
multistage/
user/
secret/
EOF
```

`.dockerignore`는 앞의 실습 폴더와 Task 5에서 만들 `.env`를 빌드 컨텍스트에서 제외합니다.

**명령 11-05: 이미지 빌드**

```bash
sudo docker build -t cv11-web:v1 .
```

### 단계 12: 상태 검사·재시작·로그 옵션을 지정해 실행

**명령 12-01: 사용자 정의 네트워크 만들기**

```bash
sudo docker network create cv11-net
```

**명령 12-02: Redis의 PING 응답 확인**

임시 컨테이너 안에서 Redis 서버를 실행한 뒤 `redis-cli ping`으로 응답을 확인합니다.

```bash
sudo docker run --rm redis:7.4-alpine \
  sh -c 'redis-server --daemonize yes --logfile /dev/null && redis-cli ping'
```

예상 출력:

```text
PONG
```

`--logfile /dev/null`은 임시 Redis 서버의 로그를 표시하지 않도록 합니다. `PONG`은 Redis 서버가 요청에 응답하고 있다는 뜻입니다. 확인 후 임시 컨테이너는 자동으로 삭제됩니다. 다음 명령에서는 이 응답을 상태 검사에 사용합니다.

**명령 12-03: 상태 검사를 지정해 Redis 실행**

```bash
sudo docker run -d --name cv11-redis --network cv11-net \
  --health-cmd 'redis-cli ping | grep -q PONG' \
  --health-interval 2s --health-retries 2 \
  redis:7.4-alpine
```

`--health-cmd`의 명령이 2초마다 컨테이너 안에서 실행되고, 종료 코드가 0이면 healthy입니다.

**명령 12-04: 상태 검사의 PING 요청을 실시간으로 확인**

```bash
sudo docker exec -it cv11-redis redis-cli monitor
```

`docker exec -it`는 실행 중인 컨테이너 안에서 명령을 실행합니다. `redis-cli monitor`로 Redis가 받는 요청을 실시간으로 확인합니다.

출력 예시:

```text
OK
1796089000.123456 [0 127.0.0.1:45010] "ping"
1796089002.234567 [0 127.0.0.1:45024] "ping"
1796089004.345678 [0 127.0.0.1:45038] "ping"
```

약 **2초마다 `"ping"`이 나타나면 상태 검사가 주기적으로 실행되고 있는 것**입니다. 시간과 포트 번호는 실행할 때마다 달라집니다. 여기에는 요청이 표시되며, 응답인 `PONG`은 표시되지 않습니다.

몇 번 확인한 뒤 **Ctrl+C로 관찰을 종료하고 다음 명령으로 진행합니다.** Redis 컨테이너와 상태 검사는 계속 실행됩니다.

**명령 12-05: 재시작 정책과 로그 로테이션을 지정해 web 실행**

```bash
sudo docker run -d --name cv11-web --network cv11-net \
  -e REDIS_HOST=cv11-redis -p 127.0.0.1:8080:5000 \
  --restart on-failure \
  --log-opt max-size=10m --log-opt max-file=3 \
  cv11-web:v1
```

**명령 12-06: 상태 확인**

Redis의 첫 검사가 끝나도록 **약 5초 기다린 뒤** 실행합니다.

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
```

예상 출력의 형태:

```text
NAMES        STATUS
cv11-web     Up 5 seconds
cv11-redis   Up 8 seconds (healthy)
```

`(health: starting)`이면 몇 초 뒤 다시 실행합니다. 상태 검사를 지정한 Redis에만 건강 상태가 표시됩니다.

![Redis 검사 성공은 healthy, 연속 실패는 unhealthy로 표시되지만 자동 재시작과는 별개](images/08-health-final.png)

검사 결과는 **상태 표시**에 쓰입니다. 단독 Docker에서는 unhealthy가 되어도 컨테이너를 자동으로 재시작하지 않습니다.

**명령 12-07: 방문**

```bash
curl -fsS http://127.0.0.1:8080/
```

예상 응답: `방문 횟수: 1`. 연결 오류가 나면 잠시 후 다시 실행합니다.

### 단계 13: 로그 확인

**명령 13-01: 최근 로그 확인**

```bash
sudo docker logs --tail 3 cv11-web
```

`"GET / HTTP/1.1" 200`이 포함된 줄을 찾습니다. Docker는 앱이 표준 출력·표준 오류로 내보낸 내용을 모아 보여 줍니다.

![로그 로테이션 설정 유무 비교](images/06-log-rotation-final.png)

**명령 13-02: 로그 드라이버와 적용된 로테이션 옵션 확인**

```bash
sudo docker info --format '{{.LoggingDriver}}'
sudo docker inspect -f '{{json .HostConfig.LogConfig}}' cv11-web
```

예상 출력:

```text
json-file
{"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}
```

기본 드라이버 `json-file`은 크기 제한이 없지만, 이 컨테이너의 로그는 10MB 파일 3개(약 30MB)를 넘지 않습니다.

**명령 13-03: 실제 로그 파일 경로와 크기 확인**

```bash
ci_log_path=$(sudo docker inspect -f '{{.LogPath}}' cv11-web) &&
sudo ls -lh "$ci_log_path"
```

Docker가 사용하는 실제 로그 파일의 경로와 현재 크기를 확인합니다. 처음부터 10MB 파일이나 파일 3개가 생성되는 것은 아닙니다.

**명령 13-04: 실제 로그 파일의 최근 3줄 확인**

```bash
sudo tail -n 3 "$ci_log_path"
```

각 줄에서 로그 메시지(`log`), 출력 종류(`stream`), 기록 시간(`time`)을 확인합니다.

### 단계 14: 오류 종료와 직접 정지 비교

![web의 crash 요청이 주 프로세스를 exit 1로 종료시키고 Engine이 같은 컨테이너를 재시작](images/07-crash.png)

**명령 14-01: web을 오류 코드 1로 종료 — 의도한 오류**

```bash
curl -fsS http://127.0.0.1:8080/crash
```

예상 출력: `curl: (52) Empty reply from server`. **한 번만 호출하고 약 3초 기다립니다.**

**명령 14-02: 재시작 횟수와 재시작 후 경과 시간 확인**

```bash
sudo docker inspect -f 'status={{.State.Status}} restarts={{.RestartCount}}' cv11-web
```

예상 출력: `status=running restarts=1` — 오류로 종료되자 `on-failure` 정책에 따라 Docker가 같은 컨테이너를 다시 시작했습니다.

```bash
sudo docker ps
```

`cv11-web` 행의 `STATUS`를 확인합니다. `Up 3 seconds`처럼 표시되면 **최근 시작(이번에는 자동 재시작) 이후 약 3초가 지났다는 뜻**입니다. 실행 시점에 따라 표시되는 시간은 달라집니다. `CREATED`는 컨테이너를 처음 생성한 시점이므로 재시작 시점을 확인할 때는 `STATUS`를 봅니다.

**명령 14-03: 이번에는 관리자가 직접 정지**

```bash
time sudo docker stop -t 10 cv11-web
```

`-t 10`은 SIGKILL을 보내기 전에 기다릴 시간(초)으로, 교안의 기본값 10초를 그대로 적은 것입니다. 출력의 `real`이 약 10초입니다. Docker는 먼저 SIGTERM으로 종료를 요청했지만, 이 앱이 10초 안에 끝나지 않아 SIGKILL로 강제 종료했습니다.

**명령 14-04: 정지한 컨테이너의 Exited 상태 확인**

```bash
sudo docker ps -a
```

`cv11-web` 행의 `STATUS`가 `Exited (...) ...`로 표시되는 것을 확인합니다. `-a`는 정지한 컨테이너도 함께 보여 줍니다. 직접 정지한 `cv11-web`은 `on-failure` 정책이 있어도 자동으로 다시 시작하지 않습니다.

> 확인: 명령 14-01과 14-03은 모두 web을 멈췄는데, 한쪽만 자동으로 다시 시작한 이유는 무엇인가요?

지금까지 사용한 `docker ps` → `docker logs` → `docker inspect` 순서가 교안의 장애 진단 기본 절차입니다.

**명령 14-05: Task 4 컨테이너와 네트워크 삭제**

```bash
sudo docker rm -f -v cv11-web cv11-redis && sudo docker network rm cv11-net
```

`-v`로 Redis의 `/data`에 자동 생성된 익명 볼륨도 함께 삭제합니다. Named Volume은 이 옵션으로 삭제되지 않습니다. 이미지 `cv11-web:v1`은 Task 5에서 사용하므로 남깁니다.

## Task 5. Docker Compose로 배포

Task 4에서 `docker` 명령으로 하나씩 입력한 네트워크·포트·환경 변수·재시작·로그·상태 검사 설정을 `compose.yaml` 하나에 선언합니다.

![Compose 프로젝트 안의 서비스, 네트워크, 볼륨](images/09-compose-final.png)

### 단계 15: 앞의 실행 옵션을 compose.yaml로 옮기기

| Task 4의 실행·확인 | compose.yaml |
| --- | --- |
| `network create cv11-net` | 생략 — 프로젝트 기본 네트워크 자동 생성 |
| `-p 127.0.0.1:8080:5000` | `ports:` (포트 번호는 `.env`에서 치환) |
| `-e REDIS_HOST=…` | `environment:` |
| `--restart on-failure` | `restart: on-failure` |
| `--log-opt max-size=10m …` | `logging:` |
| `--health-cmd …` | `healthcheck:` |
| web 실행 후 Redis 상태 확인 | `depends_on: … condition: service_healthy` — Redis 준비 완료 후 web 시작 |

Task 4에서는 실행 후 상태를 확인했습니다. Compose에서는 Redis가 `healthy`가 될 때까지 기다린 뒤 web을 시작하도록 설정합니다.

**명령 15-01: 프로젝트 폴더 확인**

```bash
cd ~/week11
```

**명령 15-02: 포트 값을 .env에 기록**

```bash
echo 'APP_PORT=8080' > .env
```

**명령 15-03: compose.yaml 작성**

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
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    depends_on:
      redis-db:
        condition: service_healthy
  redis-db:
    image: redis:7.4-alpine
    command: redis-server --appendonly yes
    volumes:
      - cv11-redis-data:/data
    healthcheck:
      test: redis-cli ping | grep -q PONG
      interval: 2s
      retries: 2

volumes:
  cv11-redis-data:
YAML
```

**명령 15-04: .env 값이 채워진 최종 설정 확인**

`sudo docker compose config`는 **Compose 파일을 해석하여 실제 적용할 최종 설정을 출력하는 명령**입니다.

```bash
sudo docker compose config
```

출력된 전체 설정에서 `published: "8080"`을 찾아 `.env`의 포트 값이 반영되었는지 확인합니다. 이 명령은 컨테이너를 생성하거나 실행하지 않습니다.

**명령 15-05: 배포**

```bash
sudo docker compose up -d
```

Task 4에서 만든 `cv11-web:v1` 이미지를 사용합니다. Redis가 `Healthy`가 된 다음 web이 시작되는 것을 출력에서 확인합니다.

### 단계 16: 배포 결과 확인

**명령 16-01: 서비스 상태 확인**

```bash
sudo docker compose ps
```

컨테이너 이름이 `week11-web-1`, `week11-redis-db-1`처럼 **프로젝트명-서비스명-번호**로 만들어지고, redis-db에 `(healthy)`가 보입니다.

**명령 16-02: 방문**

```bash
curl -fsS http://127.0.0.1:8080/
```

예상 응답: `방문 횟수: 1` — 새 볼륨에서 시작했습니다. 연결 오류가 나면 잠시 후 다시 실행합니다.

![APP_PORT=8080은 포트 설정을 채우고 REDIS_HOST=redis-db는 web 프로세스에 전달](images/12-env-values-8080.png)

**명령 16-03: web에 전달된 환경 변수 확인**

```bash
sudo docker compose exec web python -c 'import os; print("APP_PORT =", os.getenv("APP_PORT")); print("REDIS_HOST =", os.getenv("REDIS_HOST"))'
```

예상 출력은 `APP_PORT = None`, `REDIS_HOST = redis-db`입니다. 이번 설정에서 `.env`의 `APP_PORT`는 호스트 포트를 `8080`으로 채우는 데 쓰이고, web의 환경 변수로 자동 전달되지는 않습니다. `REDIS_HOST`는 `environment`에 지정했으므로 web 프로세스에서 읽을 수 있습니다.

**명령 16-04: 서비스 이름으로 로그 확인**

```bash
sudo docker compose logs --tail 3 web
```

Task 4의 `docker logs 컨테이너이름` 대신 서비스 이름 `web`으로 같은 로그를 봅니다.

### 단계 17: down 후에도 데이터가 남을까?

![방문 횟수 1에서 down 후 볼륨이 유지되고 다시 배포해 방문하면 2로 이어짐](images/13-volume-persistence-1-to-2.png)

**명령 17-01: 서비스 내리기**

```bash
sudo docker compose down
```

컨테이너와 네트워크가 삭제됩니다.

**명령 17-02: 볼륨이 남았는지 확인**

```bash
sudo docker volume ls --filter name=week11_cv11-redis-data
```

`week11_cv11-redis-data`가 남아 있습니다.

**명령 17-03: 다시 배포하고 방문**

```bash
sudo docker compose up -d && sleep 5 && curl -fsS http://127.0.0.1:8080/
```

예상 응답: `방문 횟수: 2` — 컨테이너는 새로 만들어졌지만 볼륨의 값이 이어졌습니다. 연결 오류가 나면 `curl -fsS http://127.0.0.1:8080/`만 다시 실행합니다.

다음 정리 단계의 `down -v`는 볼륨과 그 안의 방문 데이터를 함께 삭제합니다.

> 확인: Task 4에서 여러 줄로 입력한 실행 옵션이 compose.yaml의 어느 항목이 되었나요?

## 관찰 기록

예상값을 옮기지 말고 실제 출력과 이유를 한 문장씩 적습니다.

| 항목 | 기록할 질문 | 나의 관찰 |
| --- | --- | --- |
| 이미지 관리 | 두 hello 이미지의 크기는? 이미지를 고정할 때 쓰는 참조는? | |
| 보안 | appuser로 `/etc/test`를 만들 때의 결과와, 비밀번호가 보인 두 명령은? | |
| 자원 제한 | OOM 종료 코드와 `OOMKilled`는? cgroup 파일에 기록된 한도는? | |
| 로그 | web 로그의 응답 코드와 적용된 로그 옵션은? | |
| 재시작·상태 검사 | `/crash`와 `docker stop` 후의 재시작 횟수와 종료 코드는? Redis의 건강 상태는? | |
| Compose | `down` 후 다시 배포했을 때 방문 수가 이어진 이유는? | |

## 실습 자원 정리

### 단계 18: 이번 주에 만든 자원 정리

**명령 18-01: Compose 프로젝트 삭제 — 볼륨 포함**

```bash
cd ~/week11 && sudo docker compose down -v
```

컨테이너·네트워크와 `week11_cv11-redis-data` 볼륨이 삭제됩니다. 방문 데이터도 함께 사라집니다.

**명령 18-02: 볼륨 삭제 확인**

```bash
sudo docker volume ls --filter name=week11_cv11-redis-data
```

예상 출력:

```text
DRIVER    VOLUME NAME
```

제목 행만 출력되고 `week11_cv11-redis-data`가 목록에 없으면 볼륨이 삭제된 것입니다.

**명령 18-03: 실습에서 빌드한 이미지 삭제**

```bash
sudo docker image rm cv11-web:v1 cv11-hello:single cv11-hello:multi cv11-user:v1 cv11-secret:bad
```

복습용 `~/week11` 폴더는 남깁니다.

## 자주 발생하는 문제

| 증상 | 확인할 것 |
| --- | --- |
| `'compose' is not a docker command` | 명령 02-02의 Compose 설치 |
| `port is already allocated` | 명령 04-01~04-02에서 실행 중인 컨테이너 확인·중지. Task 4 컨테이너가 남았다면 명령 14-05 실행. 계속 충돌하면 `sudo ss -ltnp 'sport = :8080'`으로 호스트 프로그램의 점유 확인 |
| `container name … is already in use` | 같은 명령을 두 번 실행한 경우. `sudo docker rm -f 이름`으로 삭제 후 다시 실행 |
| `network with name cv11-net already exists` | 명령 12-01을 다시 실행한 경우이므로 그대로 진행 |
| 명령 09-01에서 `allocated` 출력 | `--memory=64m` 확인. 정확히 입력했다면 담당 교수에게 확인 |
| `(health: starting)`이 계속 보임 | 몇 초 기다린 뒤 명령 12-06 재실행 |
| curl 연결 오류·HTTP 500 | 기동 직후면 잠시 후 재실행. 계속되면 `sudo docker logs --tail 20 cv11-web` 또는 `sudo docker compose logs --tail 20` 확인 |
| `no configuration file provided` | `cd ~/week11`로 이동 |
| 빌드 중 패키지 다운로드 실패 | 준비 단계의 MTU와 VM의 인터넷 연결 확인 |
| heredoc 뒤 `>`가 계속 나옴 | `Ctrl+C` 후 마지막 `EOF` 또는 `YAML`까지 다시 복사 |

## 이론과 다음 단계 연결

이미지는 작게 만들어 고정하고, 일반 사용자로 실행하며, 비밀 정보는 이미지에 넣지 않습니다. 자원과 로그 용량에 한도를 두고, 재시작 정책과 상태 검사로 장애를 드러내고 복구합니다. Compose는 이 설정을 새로 만드는 도구가 아니라 **같은 설정을 파일로 선언해 반복 적용**하는 도구이며, 이 선언형 방식은 Kubernetes로 이어집니다.

## 참고 자료

- 수업 교안: `클라우드가상화_11주차.pptx`
- 이미지: [digest로 이미지 받기](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier), [Building best practices](https://docs.docker.com/build/building/best-practices/), [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- 보안: [Dockerfile USER](https://docs.docker.com/reference/dockerfile/#user), [Build secrets](https://docs.docker.com/build/building/secrets/)
- 자원·로그: [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/), [JSON File logging driver](https://docs.docker.com/engine/logging/drivers/json-file/)
- 재시작·상태 검사: [재시작 정책](https://docs.docker.com/engine/containers/start-containers-automatically/), [HEALTHCHECK](https://docs.docker.com/reference/dockerfile/#healthcheck)
- Compose: [변수 치환](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/), [시작 순서와 건강 상태](https://docs.docker.com/compose/how-tos/startup-order/)

예상 출력은 수업 VM 기준이며, 이미지 크기·ID·시간·진행 메시지 형식은 환경에 따라 다릅니다.
