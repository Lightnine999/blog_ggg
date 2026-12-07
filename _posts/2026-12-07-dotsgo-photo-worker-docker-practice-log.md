---
title: "닷츠고 사진 워커로 Dockerfile 노드 시험하기"
date: 2026-12-07 13:30:00 +0900
categories: [AI, 실습]
tags: [docker, dockerfile, clamav, cloud-run, 닷츠고, claude-code, 학습일지]
description: "Dockerfile 노드를 팀 프로젝트 닷츠고의 사진 검사 워커에 대 보았다. 이미 들어가 있던 것은 정리하고, 교안대로 되지 않은 부분은 배포 없이 내 맥에서 직접 돌려 본 출력으로 남겼다."
---

Dockerfile 노드는 friend-agent로 먼저 끝냈다({% post_url 2026-12-07-friend-agent-dockerfile-practice-log %}). 그다음 같은 교안을 팀 프로젝트 닷츠고에도 해 볼 수 있는지 물었다.

> 잠깐만! 지금 교안에 있던 걸 우리 닷츠고에 한번 테스트 가능한가?

닷츠고에서 내가 만든 도커 이미지는 하나다. 커뮤니티에 올라온 사진을 백신(ClamAV)으로 검사하고 새 JPEG로 다시 만드는 사진 검사 워커다. 11월 21일부터 Cloud Run에서 돌고 있다. 왜 따로 떼어 올렸는지는 [닷츠고 배포 정리 글]({% post_url 2026-12-03-dotsgo-deploy-cloud-run-practice-log %})에 적었다.

범위는 처음에 못 박았다.

> 배포하지는 말고 이슈 있는 것들은 우리가 만든 대시보드로 오게 되어 있다는 내용만 넣어 주면 돼. 교안 내용으로 테스트 후 블로그 작성해서 제출만 할 거야. 배포를 하거나 서버를 건드려서는 안 돼.

그래서 교안 6단원(다시 배포하기)은 하지 않았다. 나머지는 저장소 main에서 워커 폴더만 `git archive`로 임시 폴더에 꺼내, 내 맥의 Docker Desktop 안에서만 돌렸다. 비밀값은 그 자리에서 만든 시험용 값을 썼다. 명령 실행과 출력 정리는 Claude Code가 했고, 범위와 글에 넣을 것은 내가 정했다. 서버 쪽 도커는 다른 팀원 담당이라 뺐다. (프롬프트는 오타와 띄어쓰기만 고쳤다.)

## 닷츠고에 이미 들어가 있던 것

교안이 Dockerfile에 요구한 것은 워커를 처음 만들 때 대부분 들어가 있었다.

| 교안 | 닷츠고 사진 검사 워커 |
| --- | --- |
| 서버에 없는 프로그램은 Dockerfile에 적는다 | 백신 `clamav`, `clamav-daemon`, `clamav-freshclam`을 `apt-get`으로 설치. 서버 함수(메모리 256MB, CPU 2초)에서는 백신을 띄울 수 없어 컨테이너로 뺐다 |
| 베이스 이미지 버전 고정 | `node:22-bookworm-slim` |
| root가 아닌 사용자 | `USER worker` (uid 10001) |
| `PORT` 환경변수 | `ENV PORT=8080`, 서버가 `process.env.PORT`를 읽음 |
| 종료 신호를 앱이 직접 받게 | 맨 앞에 `tini`, 시작 스크립트 마지막 줄이 `exec node /app/server.mjs` |
| 키는 이미지에 넣지 않는다 | 서명용 비밀값은 Secret Manager에서 실행할 때 넣음 |
| Dockerfile이 있으면 소스 배포가 그걸로 빌드 | `gcloud run deploy --source`로 올려 Cloud Build가 이 Dockerfile로 빌드 (11월 21일) |

운영 중 문제를 아는 길도 이미 있다. 11월 27일에 워커가 11시간 반 동안 사진을 전부 거부했는데, 서버 기록에만 남아서 아무도 몰랐다. 그날 팀 관리자 대시보드에 시스템 알림을 붙였다. 1분마다 도는 예약 작업이 워커에 준비됐는지 묻고, 정해진 횟수만큼 연달아 실패하면 대시보드에 뜬다.

| 상황 | 대시보드 |
| --- | --- |
| 워커가 5분 넘게 답하지 않음 | 시스템 알림(멈춤) |
| 서버에 워커 주소가 없어 사진이 백신을 거치지 않음 | 시스템 알림(주의) |
| 백신 서명이 3일 넘게 갱신되지 않음 | 시스템 알림(주의) |
| 밀린 사진 검사를 3번 연달아 처리하지 못함 | 시스템 알림(멈춤) |
| 검사를 못 끝냈거나 차단한 사진과 닮아 멈춘 사진 | 운영 대기 사진 (다시 검사·버리기, 공개·차단) |

워커가 새로 뜨는 1-2분 동안은 알림이 뜨지 않고, 문제가 풀리면 알림도 저절로 내려간다. 아래에서 로컬로 확인한 `/ready`의 `x-dots-signature-hours`가 세 번째 알림의 근거가 되는 값이다.

## 교안대로 안 된 것, 여기서 돌려 본 결과

### `.dockerignore`에 `.env`가 없다

교안 체크리스트는 `.dockerignore`에 `.env`가 있는지 보라고 한다. 워커의 `.dockerignore`에는 없다.

```text
$ cat .dockerignore
node_modules
test
README.md
```

대신 이 Dockerfile은 `COPY . .`를 쓰지 않는다. 필요한 파일을 이름으로 하나씩 적는다. 정말 그런지 보려고 목록에 없는 파일을 하나 두고 빌드했다. (`.env`로 시험하려 했는데, 내 환경의 보호 훅이 `.env` 파일 쓰기를 막아서 다른 이름을 썼다.)

```text
$ echo hello >> not-listed.txt
$ docker build -q -t dots-photo-sanitizer:filetest .
$ docker run --rm --entrypoint sh dots-photo-sanitizer:filetest -c 'ls -A /app; ls /app/not-listed.txt'
clam.mjs
entrypoint.sh
node_modules
package-lock.json
package.json
protocol.mjs
reencode.mjs
server.mjs
ls: cannot access '/app/not-listed.txt': No such file or directory
```

`/app`에는 적어 둔 파일만 있다. `test`, `README.md`, `Dockerfile`도 없다. 체크리스트 항목은 비어 있지만 막으려는 일은 막혀 있었다.

### README를 바꿔도 캐시 실험이 안 된다

교안은 `README.md`를 고치고 다시 빌드해서 어느 단계부터 새로 도는지 보라고 한다. 해 봤더니 아홉 단계가 전부 `CACHED`였다. README는 `.dockerignore`에도 있고 `COPY` 목록에도 없다. (빌드 출력에서 단계 이름과 결과만 추렸다.)

```text
[2/9] RUN apt-get update && apt-get install ... clamav ...          CACHED
[3/9] RUN useradd --system --create-home --uid 10001 worker ...     CACHED
[4/9] COPY clamd.conf freshclam.conf /etc/clamav/                   CACHED
[5/9] WORKDIR /app                                                  CACHED
[6/9] COPY package.json package-lock.json ./                        CACHED
[7/9] RUN npm ci --omit=dev && npm cache clean --force              CACHED
[8/9] COPY server.mjs reencode.mjs clam.mjs protocol.mjs ...        CACHED
[9/9] RUN freshclam --quiet || true                                 CACHED
```

그래서 `server.mjs`에 빈 줄을 하나 더해 다시 빌드했다.

```text
[2/9] ~ [7/9]                                                       CACHED
[8/9] COPY server.mjs reencode.mjs clam.mjs protocol.mjs ...        DONE 0.0s
[9/9] RUN freshclam --quiet || true                                 DONE 28.4s
```

여기서 교안과 다른 점이 하나 더 보였다. 오래 걸리는 단계는 위에, 자주 바뀌는 코드는 아래에 두라고 배웠다. 그런데 이 워커는 백신 서명을 받는 `freshclam`이 코드 복사보다 아래에 있다. 코드 한 줄만 바꿔도 서명을 다시 받느라 재빌드가 30초 걸린다. 첫 빌드 63초 가운데 서명 받기만 31.7초였다.

```text
[1/9] FROM node:22-bookworm-slim                                    DONE 11.3s
[2/9] RUN apt-get update && apt-get install ... clamav ...          DONE 10.7s
[7/9] RUN npm ci --omit=dev && npm cache clean --force              DONE 2.8s
[9/9] RUN freshclam --quiet || true                                 DONE 31.7s
```

아무것도 안 바꾸고 다시 빌드하면 2초다.

### 다시 배포하는 대신 로컬 컨테이너로 확인했다

워커는 staging 없이 실제 서비스 하나뿐이라, 다시 배포하면 지금 올라오는 사진 검사에 바로 영향을 준다. 그래서 6단원은 건너뛰고, 같은 이미지를 내 맥에서 띄워 배포 뒤에 하는 점검을 그대로 했다.

```text
$ docker run -d --name dots-psan -p 18080:8080 -e PHOTO_WORKER_SECRET="<시험용 값>" dots-photo-sanitizer:local
$ docker logs dots-psan
{"event":"freshclam_boot","code":0}
{"event":"scanner_ready","ms":5014}
{"event":"listening","port":8080}

$ curl -s -i localhost:18080/ready | grep -i -E '^HTTP|x-dots-signature-hours'
HTTP/1.1 200 OK
x-dots-signature-hours: 22

$ curl -s -o /dev/null -w '%{http_code}\n' -X POST --data-binary 'abc' -H 'content-type: image/jpeg' localhost:18080/sanitize
401
```

띄운 뒤 `/health`가 200이 되기까지 7초 걸렸다. 서명 없이 보낸 요청은 401로 막혔다.

워커 폴더에 있는 점검 스크립트 `smoke.mjs`는 원래 배포한 주소를 찌르는 용도다. 주소만 로컬로 바꿔 돌렸다. EICAR는 백신 업계가 시험용으로 쓰는 무해한 글자열이다.

```text
$ PHOTO_WORKER_URL=http://localhost:18080 PHOTO_WORKER_SECRET_FILE=<시험용 파일> node smoke.mjs
상태 확인: 200 ok
평범한 사진(준비 확인): 200 clean 서명=true ... ClamAV 1.4.6/28203/Sun Dec  6 06:28:47 2026
위치 정보가 든 사진: 200 clean 서명=true ... → jpeg 24x40 exif=없음 기기이름=없음
EICAR 파일 그대로(백신이 잡아야 함): 200 infected 서명=true 3ms
사진 뒤에 EICAR(시험 서명은 파일 맨 앞만 봄): 200 clean 서명=true ...
사진 앞머리 + EICAR: 200 invalid 서명=true 46ms
사진이 아닌 것: 200 invalid 서명=true 3ms
틀린 비밀값으로 서명: 401 - 서명=- 1ms
서명 없이: 401

[통과] 모든 점검 항목이 기대와 같아요.
```

friend-agent 때는 컨테이너 안의 프로그램이 실제로 일하는지를 응답 글자로만 봤다. 이번에는 백신이 EICAR를 `infected`로 잡는 것까지 확인했다. 위치 정보가 든 사진은 EXIF가 지워진 새 JPEG로 나왔다.

### 이미지가 교안 예제보다 크다

```text
$ docker image ls dots-photo-sanitizer:local
IMAGE                        ID             DISK USAGE   CONTENT SIZE
dots-photo-sanitizer:local   5600a5518cc5        782MB          254MB
```

friend-agent는 500MB였다. 차이는 거의 백신과 그 서명에서 난다. 서명 폴더 `/var/lib/clamav`만 108MB다.

## 과제 1, 2

과제는 교안대로 했다.

과제 1은 돌고 있는 컨테이너 안을 들여다보는 것이다.

```text
$ docker exec dots-psan sh -c 'whoami; pwd; ls /app | tr "\n" " "; echo; ps -o pid,user,comm'
worker
/app
clam.mjs entrypoint.sh node_modules package-lock.json package.json protocol.mjs reencode.mjs server.mjs
    PID USER     COMMAND
      1 worker   tini
      7 worker   node
     12 worker   clamd
     79 worker   sh
     88 worker   ps

$ docker exec dots-psan sh -c 'echo hello > /tmp/note.txt; ls /tmp'
clamd.sock
node-compile-cache
note.txt

$ docker stop dots-psan        # 바로 끝남, 종료 코드 0
# 같은 이미지로 새 컨테이너를 띄운 뒤
$ docker exec dots-psan2 sh -c 'ls /tmp; cat /tmp/note.txt'
node-compile-cache
cat: /tmp/note.txt: No such file or directory
```

79번 `sh`와 88번 `ps`는 방금 `docker exec`로 실행한 명령이다. 시작 스크립트의 `sh`는 `exec`로 `node`에게 자리를 넘겨서 목록에 없다. 컨테이너 안에서 만든 파일은 새 컨테이너에 없다.

과제 2는 캐시 없이 같은 Dockerfile로 두 번 빌드해 비교하는 것이다. 두 이미지에서 같은 명령을 돌린 출력을 한데 모았다.

```text
빌드 a  50초  id=sha256:b818589cf2ff2d2a09c3...
빌드 b  35초  id=sha256:578a2b1886cd4bea9ef7...

npm ls 해시      a, b 모두 8797bbcf5a3bd4c345b290c4ed2bb211
clamav 패키지    a, b 모두 1.4.6+dfsg-0+deb12u1
백신 서명        a, b 모두 main 63 / daily 28203 / bytecode 339
```

이미지 ID는 달랐고 안의 내용은 같았다. 몇 분 간격이라 그렇다. 이 워커는 빌드할 때 백신 서명까지 받기 때문에, 빌드한 날이 다르면 daily 번호부터 달라질 수 있다.

## 남은 것

- 내 맥에서 만든 이미지는 arm64다. Cloud Run에서 도는 이미지는 Cloud Build가 amd64로 따로 만든다.
- `freshclam` 줄을 코드 복사 위로 올리면 재빌드는 빨라지지만, 이미지 안 서명은 더 오래된 것이 남을 수 있다. 어느 쪽이 나은지는 재 보지 않았고 Dockerfile도 그대로 두었다.
- 워커에는 staging이 없어서 배포 시험은 하지 않았다.

## 정리

운영 중인 서비스로도 교안은 따라갈 수 있었다. 배포 단원만 빼면 전부 내 맥 안에서 끝났다.

체크리스트에 빈칸이 있으면 그 항목이 막으려는 일이 실제로 막혀 있는지 돌려 보고 판단했다. `.env`가 그랬다. 줄 순서는 빌드 로그의 단계별 시간을 보면 바로 드러났다. 운영에서 생기는 문제는 관리자 대시보드의 시스템 알림으로 본다.
