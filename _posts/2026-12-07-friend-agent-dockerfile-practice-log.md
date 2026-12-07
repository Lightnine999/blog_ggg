---
title: "Dockerfile로 실행 환경 정하기"
date: 2026-12-07 11:50:00 +0900
categories: [AI, 실습]
tags: [docker, dockerfile, cloud-run, tesseract, ocr, claude-code, 학습일지]
mermaid: true
description: "로컬에서는 사진 속 글자를 읽는데 staging에서만 실패하는 OCR 기능을, Dockerfile로 실행 환경을 적어 staging과 production에 같은 방식으로 배포하고 OCR을 켰다. 이미지와 컨테이너 실험, Dockerfile 검토, 빌드 로그 확인까지 단계별 프롬프트와 결과를 기록했다."
---

"AI 서비스 인 프로덕션" 과정의 "Dockerfile로 실행 환경 정하기" 노드 실습이다. 앞 실습({% post_url 2026-12-03-friend-agent-github-actions-deploy-practice-log %})에서 main에 머지하면 Cloud Run으로 자동 배포되도록 만든 AI 친구 에이전트 서비스(friend-agent)에, 사진 속 글자를 읽는 OCR 기능을 붙인 상황에서 시작한다. 교안의 문제는 이렇다. 로컬에서 켜면 잘 읽히는데 staging에서 켜면 "사진에서 글자를 읽는 프로그램이 서버에 없습니다"라는 안내가 뜬다. 코드는 한 글자도 다르지 않다.

원인은 코드가 아니라 실행 환경이었다. OCR은 `pytesseract`라는 Python 라이브러리가 운영체제에 설치된 `tesseract` 프로그램을 불러 쓰는 구조인데, 소스만 보고 이미지를 만들어 주는 buildpacks는 그 프로그램을 설치하지 않는다. 이번 실습은 실행 환경을 직접 적은 파일인 Dockerfile을 만들고, 로컬 컨테이너, staging, production에서 같은 사진이 같은 결과로 읽히게 하는 것이다.

나는 교안 페이지를 넘기며 단계마다 진행, 병합, 승인을 결정하고 막힌 곳에서 피드백을 줬다. 명령 실행, 파일 작성, PR 생성, 로그 확인은 교안의 "코딩 에이전트에게 맡길 때" 방식대로 Claude Code가 했다. 결과물은 [friend-agent 저장소](https://github.com/Lightnine999/friend-agent)의 main 브랜치에 있다. 실습은 2026-12-04에 했고, production 배포는 2026-12-07에 마쳤다.

## 교안 구조와 이번 실습의 대응

| 교안 장 | 교안이 던지는 질문 | 이번 실습에서 한 것 |
| --- | --- | --- |
| 1. 들어가며 | 로컬에서는 되고 서버에서는 안 되면 무엇이 다를까 | 시작 상태를 확인하고 시작 질문에 답했다 |
| 2. 로컬에서는 되고 서버에서는 안 되는 기능 | 서버에 없는 것은 무엇이고 어디서 알 수 있나 | tesseract 없이 로컬에서 같은 오류를 재현하고, 설치 뒤 성공을 확인했다. staging에 `OCR_ENABLED`를 켜 사진을 보냈다 |
| 3. 이미지와 컨테이너 | 이미지와 컨테이너는 무엇이 다른가 | Docker Desktop을 설치하고, 컨테이너 파일 실험과 포트 실험을 했다 |
| 4. Dockerfile 쓰고 검토하기 | 무엇을 적고 무엇으로 검토하나 | Dockerfile과 `.dockerignore`를 쓰고 체크리스트 5개로 읽었다(PR #11) |
| 5. 로컬 환경에서 컨테이너로 실행하기 | 만든 이미지 안에는 무엇이 들어 있나 | 빌드, 실행, 이미지 안 파일·사용자·크기 확인, 레이어 캐시 확인 |
| 6. staging과 production에 다시 배포하기 | 기존 자동 배포로 그대로 올라가나 | `deploy.yml` 한 줄을 고쳐 staging에 배포하고 빌드 로그를 봤다. production은 승인해 배포했다 |
| 7. 컨테이너 들여다보기와 새 기능 붙이기 | 컨테이너는 실행할 때마다 새로 시작하나 | 과제 1(컨테이너 들여다보기), 과제 2(두 번 빌드 비교)를 했다. 과제 3은 남아 있다 |
| 8. 정리와 회고 | 이 파이프라인에 남은 빈칸은 | 이 글의 정리 절 |

## 꼭 필요했던 핵심

1. **`pytesseract`는 래퍼다.** `requirements.txt`로 라이브러리를 설치해도 `tesseract` 프로그램은 생기지 않는다. 시스템 패키지는 저장소 어디에도 적혀 있지 않으면 서버에 없다. 그래서 Dockerfile에 `apt-get install`로 직접 적었다.
2. **원인은 화면 안내가 아니라 로그에 있다.** 앱은 시작할 때 tesseract를 찾지 않고 사진 요청이 들어온 순간 부른다. 그래서 배포는 성공하고 다른 기능은 정상이다. 로컬에서 설치 전에 호출했을 때도 로그에 "tesseract 프로그램을 찾을 수 없습니다"가 남았다.
3. **이미지는 바뀌지 않는 파일이고 컨테이너는 그 실행이다.** 컨테이너 안에서 만든 파일은 같은 이미지의 다른 컨테이너에 보이지 않는다. 대화 기록이 컨테이너 메모리에 있어서 새 리비전이 뜨면 사라지는 것도 같은 이유다.
4. **줄 순서가 빌드 시간을 정한다.** 오래 걸리는 설치(시스템 패키지, 라이브러리)를 위에, 자주 바뀌는 코드 복사를 아래에 두면 코드만 바뀐 빌드에서 위 단계가 `CACHED`로 지나간다.
5. **키는 이미지에 넣지 않고 실행할 때 건넨다.** 이미지는 여러 곳에서 내려받는 파일이라 안의 값은 받은 누구나 꺼낼 수 있다. `.dockerignore`에 `.env`를 넣고 `--env-file`로 넘긴다.
6. **Dockerfile이 있으면 소스 배포가 그 파일로 빌드한다.** 대신 buildpacks로 배포한 서비스에는 베이스 이미지 기록이 남아 있어서 `--clear-base-image`를 `flags:` 줄 끝에 붙여야 배포가 멈추지 않는다. 바꾼 건 그 한 단어뿐이었다.
7. **같은 Dockerfile이어도 따로 빌드한 이미지는 다른 이미지다.** staging에서 확인한 이미지와 production에 나가는 이미지는 각각 따로 만들어진다. 한 번만 만들어 두 환경에 보내는 방법은 다음 노드의 몫이다.

## 완성된 흐름

```mermaid
flowchart LR
  A[작업 브랜치<br/>Dockerfile · .dockerignore] --> B[PR → staging<br/>ci · hello 검사]
  B --> C[머지 · staging]
  C --> D[deploy.yml<br/>--clear-base-image]
  D --> E[Cloud Build<br/>Dockerfile로 빌드]
  E --> F[staging 리비전]
  F --> G[PR → main]
  G --> H[머지 · 승인]
  H --> I[Cloud Build<br/>Dockerfile로 다시 빌드]
  I --> J[production 리비전]
  style A fill:#ffd,stroke:#aa0
  style D fill:#ffd,stroke:#aa0
  style E fill:#ffd,stroke:#aa0
  style I fill:#ffd,stroke:#aa0
```

노란 칸이 이번에 새로 만들거나 바뀐 부분이다. 빌드 칸이 staging과 production에 따로 두 번 있다는 점이 이 노드의 마지막 질문으로 이어진다.

## 따라 하기: 단계와 그때 쓴 프롬프트

프롬프트는 실제로 보낸 말이다(오타만 고쳤다). 교안의 "코딩 에이전트에게 맡길 때" 요청문을 붙여 보낸 곳은 그렇다고 적었다.

### 1단계 · 시작 상태 확인 (교안 1-2단원)

> 새로운 교안으로 Docker에 대해서 공부해볼거야.
>
> docs/start-states.md 를 읽고, 'Dockerfile' 실습을 시작하는 데 필요한 상태가 갖춰져 있는지 확인만 해 줘.
> 아무것도 만들거나 바꾸지 말고, 갖춰진 항목과 빠진 항목을 표로 알려 줘. 저장소 루트에 .env 가 있는지도 확인하고, 그 값은 출력하지 마. 빠진 항목은 문서의 어느 단계로 만들면 되는지도 적어 줘.

이 단계에서는 CI 워크플로, staging 서비스, 환경 분리 배포가 빠져 있었다. 이후 시작 상태를 만들다가 staging 병합을 넘어 main 병합과 production 승인 대기까지 진행이 갔고, 내가 바로잡았다.

> 근데 왜 배포까지 갔어? 아직 교안대로 난 테스트를 해보고 싶은데

그 뒤로 병합, 배포, 승인은 범위를 먼저 확인하고 진행하기로 했다. production 승인 대기 실행 하나는 그대로 두기로 했다.

### 2단계 · Docker Desktop 설치 (교안 3단원)

> https://docs.docker.com/desktop/setup/install/mac-install/
>
> 도커를 먼저 깔아야돼. 우리 도커가 없다.

Claude Code가 안내 페이지를 보고 설치 파일을 받았고, 약관 동의와 실행은 내가 직접 했다. 설치 직후 열려 있던 터미널에서는 `command not found: docker`가 나왔고 새 셸(`exec zsh -l`)로 해결했다. 이후 `docker run --rm hello-world`로 엔진이 도는 것을 확인했다. 설치된 것은 Docker Desktop 4.101.0, 엔진 29.10.1이다.

### 3단계 · 이미지와 컨테이너 실험 (교안 3단원)

> Docker로 python:3.13-slim-bookworm 이미지를 실행해서 Python 버전을 보여 주고,
> 같은 이미지 안에 tesseract 프로그램이 있는지 확인해 줘. 컨테이너는 실행이 끝나면 지워지게 해 줘.

공식 Python 이미지에도 tesseract는 없었다("tesseract 없음"). 그래서 이 이미지 위에 설치하는 줄이 Dockerfile에 필요하다.

이어서 교안의 요청문을 붙여 보냈다.

> python:3.13-slim-bookworm 이미지로 note-a 라는 컨테이너를 실행해서 /tmp/note.txt 에 "메모"를 쓰고 읽어 줘.
> note-a 는 지우지 말고 남겨 둬. 그다음 같은 이미지로 새 컨테이너를 실행해서 같은 파일을 읽어 보고,
> 결과를 보여 준 뒤 실행이 끝나면 그 컨테이너는 지워 줘.

첫 컨테이너는 "메모"를 읽었고, 같은 이미지의 새 컨테이너는 `No such file or directory`와 "파일 없음"을 냈다. Docker Desktop에서 이미지 한 줄과 남겨 둔 `note-a`를 확인한 뒤 지웠다. 지우기 전에 대상 이름을 다시 보여 주고 내가 확인했다.

> 네, 삭제해 주세요

포트 실험도 교안의 요청문을 붙여 진행했다.

> python:3.13-slim-bookworm 이미지로 python -m http.server 8000 을 실행하는 컨테이너 두 개를 띄워 줘.
> web-a 는 내 컴퓨터의 9000번, web-b 는 9001번 포트에 이어 줘. 띄운 뒤 docker ps 결과를 보여 줘.
> 그다음 9000번 포트로 web-c 를 하나 더 띄워 보고 어떤 오류가 나는지 알려 줘. 세 컨테이너는 내가 브라우저로 확인했다고 말하면 지워 줘. 지우기 전에 이름을 다시 보여 줘.

두 컨테이너는 같은 이미지에 바깥 포트만 달랐고, 세 번째는 `port is already allocated`로 실패했다. 브라우저로 9000번과 9001번을 열어 본 뒤 "네, 확인했어요"라고 답하고 세 컨테이너를 지웠다.

### 4단계 · Dockerfile 쓰고 검토하기 (교안 4단원)

교안의 요청문을 붙여 보냈다.

> add-dockerfile 브랜치를 만들고, 저장소 루트에 에이전트 서비스용 Dockerfile 과 .dockerignore 를 만들어 줘.
> - 베이스 이미지는 python:3.13-slim-bookworm 으로 고정
> - 시스템 패키지 tesseract-ocr 과 한국어 데이터 tesseract-ocr-kor 설치, 설치 뒤 패키지 목록 캐시는 지우기
> - requirements.txt 를 코드보다 먼저 복사해서 라이브러리 설치
> - root 가 아닌 사용자(non-root 사용자)로 실행
> - 시작 명령은 PORT 환경변수의 포트로 uvicorn app.main:app 실행(없으면 8080). sh -c 로 감싼다면 exec 를 붙여 uvicorn이 Ctrl+C와 종료 신호를 직접 받도록 하기
> - .dockerignore 에 .env, .venv, .git, tests, docs 등 이미지에 필요 없는 파일
> starter/Dockerfile 과 starter/dockerignore 를 참고해도 돼. 다 쓰면 줄마다 무엇을 하는지 설명해 줘.

결과로 나온 Dockerfile이다.

```dockerfile
FROM python:3.13-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser
USER appuser

CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

체크리스트 5개(버전 고정, tesseract 설치 줄, `.dockerignore`의 `.env`, `PORT` 사용, non-root)를 한 줄씩 대 보고 모두 통과했다. 같은 요청문이 `exec`를 요구하는 이유가 있었다. 템플릿의 `starter/Dockerfile`은 `CMD`에 `exec`가 없어서, 직접 확인했더니 `docker stop`이 약 3초 뒤 강제 종료(종료 코드 137)했다. `exec`를 넣은 쪽은 종료 코드 0으로 바로 끝났다.

> 작업 트리의 변경 사항을 적절한 메시지로 커밋해 주세요.

선택지에서 "PR까지만"을 골라 커밋과 PR 생성까지만 진행했다.

### 5단계 · 로컬에서 컨테이너로 실행하기 (교안 5단원)

> 저장소 루트의 Dockerfile 로 friend-agent:local 이미지를 빌드하고, 컨테이너로 실행해 줘.
> 로컬 8080 포트를 컨테이너 8080 포트에 연결하고, 환경변수는 .env 파일을 --env-file 로 넘기고 OCR_ENABLED=true 를 더해 줘.
> .env 의 값은 읽거나 출력하지 마. 이미 로컬에서 8080 포트로 실행 중인 서비스가 있으면 먼저 알려 줘.

이 컴퓨터에는 `.env`가 없었고(`open .env: no such file`), 에이전트는 `.env`를 만들지 못하게 막혀 있다. 그래서 `.env` 대신 가짜 모델 설정(`LLM_PROVIDER=fake`)을 `-e`로 직접 넘겨 실행했다. 답변이 길어 읽기 힘들 때는 이렇게 요청했다(오타만 고쳤다).

> 이게 어떤 내용인지 좀 더 간략하게 핵심만 알아듣기 편하게 답변해줘

이미지 안을 들여다본 결과다.

| 확인 | 결과 |
| --- | --- |
| 첫 빌드 | 약 26초 |
| 아무것도 안 바꾸고 재빌드 | 단계마다 `CACHED`, 1초 이내 |
| `app/main.py`에 빈 줄을 더하고 재빌드 | `COPY . .`부터만 새로 실행, 위 단계는 `CACHED` |
| 컨테이너에서 예시 사진 전송 | HTTP 200, 한국어 일정 세 줄 |
| `/app` 안 | `app`, `data`, `requirements.txt`, `static`. `.env`, `tests`, `docs` 없음 |
| `/app/app` 안 | `__pycache__` 없음 |
| 실행 사용자 | `appuser` |
| 이미지 크기 | 디스크 500MB, 압축 108MB |

교안의 캐시 실험은 `README.md`를 바꾸라고 하는데, 내가 만든 `.dockerignore`가 `README.md`를 제외해서 바꿔도 전부 `CACHED`였다. 그래서 `app/main.py`로 확인했고, 확인한 뒤 `git restore`로 되돌렸다.

### 6단계 · staging 배포와 빌드 로그 확인 (교안 6단원)

교안의 요청문을 붙여 보냈다.

> .github/workflows/deploy.yml 의 flags: 줄 끝에 --clear-base-image 하나만 붙여 줘. 다른 줄과 액션 버전은 바꾸지 마.
> 그다음 Dockerfile, .dockerignore, .github/workflows/deploy.yml 세 파일만 커밋해서 add-dockerfile 브랜치를 올리고, staging 브랜치로 PR 을 만들어 줘.
> 다른 파일은 커밋하지 마. 커밋하기 전에 .env 가 커밋 대상에 없는지 보여 줘.
> PR의 상태 체크가 모두 통과하면 알려 줘. 머지는 내가 확인한 뒤에 할게.

커밋 전에 `diff`로 바뀐 줄이 `flags:` 줄 끝의 `--clear-base-image` 하나뿐인지 먼저 보고 "네, 붙여 주세요"라고 답했다. 상태 체크가 통과한 뒤 PR #11을 내가 직접 병합했다.

병합 전에 빌드 로그를 확인해 달라고 했을 때는 아직 `Dockerfile` 빌드가 없었다.

> friend-agent-staging 의 가장 최근 Cloud Build 빌드 로그에서 Dockerfile 로 빌드되었는지 확인해 줘.
> FROM 줄과 tesseract 를 설치한 단계가 로그에 있는지 보여 주고, 새 리비전이 트래픽을 받는지도 알려 줘.

가장 최근 빌드는 buildpacks로 만든 것이었다(`FROM` 0개, `apt-get install` 0개). 병합 뒤 다시 확인한 결과다.

| 확인 | 결과 |
| --- | --- |
| 빌드 방식 | Dockerfile(buildpacks 흔적 0) |
| 로그 | `Step 1/11 : FROM python:3.13-slim-bookworm`, `Step 2/11 : RUN apt-get update ... tesseract-ocr tesseract-ocr-kor`, `Setting up tesseract-ocr (5.3.0-2)`, `Successfully built` |
| 단계가 11개인 이유 | 명령 9개와 Cloud Build가 붙이는 `LABEL` 2개 |
| 리비전 | 새 리비전이 트래픽 100% |

### 7단계 · 교안을 처음부터 다시 읽고 빠진 것 채우기 (교안 2단원)

> 교안 확인해줘! 그냥 일단은 너가 처음부터 끝까지 분석해서 빼먹은게 있으면 돌려주고 없다면 순서대로 끝까지 한번 돌려봐줘! 그리고 내가 따로 테스트할게

교안 8단원을 모두 읽고 지금 상태와 대조했더니 2단원 내용이 빠져 있었다. staging의 `OCR_ENABLED`는 꺼져 있었고, Mac에는 `tesseract`, 가상환경, `.env`가 없었다. 그래서 다음을 했다.

- `.venv`를 만들고 라이브러리를 설치한 뒤 `OCR_ENABLED=true`로 서비스를 로컬에서 실행했다. tesseract 설치 전에 사진을 보내니 HTTP 500과 "사진에서 글자를 읽는 프로그램이 서버에 없습니다"가 나왔고, 로그에는 "tesseract 프로그램을 찾을 수 없습니다"가 남았다. 교안 장면과 같은 실패다.
- `brew install tesseract tesseract-lang` 뒤 같은 사진이 HTTP 200으로 읽혔고, 로그에 "사진 글자 읽기", `lang kor+eng`가 남았다.
- staging에는 `gcloud run services update ... --update-env-vars OCR_ENABLED=true`로 환경변수 하나만 추가했다. `--set-env-vars`가 아니라 `--update-env-vars`를 써서 다른 환경변수는 그대로 두었다. 예시 사진은 HTTP 200으로 읽혔다.

staging에서 실패하는 장면은 재현하지 못했다. 이미 Dockerfile로 배포된 뒤에 켰기 때문이다. 로컬 tesseract는 5.5.5이고 이미지 안은 5.3.0이다. 이번 사진은 결과가 같았지만 같은 환경은 아니다.

### 8단계 · 과제 1, 2 (교안 7단원)

과제 1은 컨테이너를 이름을 붙여 뒤에서 실행하고 안에서 `docker exec`로 명령을 실행하는 것이다. 사용자는 `appuser`, 현재 폴더는 `/app`, 목록은 `app data requirements.txt static`이었다. 컨테이너에서 대화를 한 번 나눈 뒤 메시지 수는 0에서 2가 됐고, 컨테이너를 멈추고 같은 이미지로 새로 띄우니 다시 0이었다. 대화를 컨테이너 메모리에 두기 때문이다.

과제 2는 캐시 없이 같은 Dockerfile로 두 번 빌드해 비교하는 것이다. 이미지 ID는 서로 달랐고, 안의 `pip freeze` 목록은 30개로 같았다. 몇 분 간격이라 같았을 뿐 며칠 간격이면 새 패키지 버전이 들어갈 수 있다.

### 9단계 · production 배포 (교안 6단원 후반)

PR #12(staging → main)를 병합하면 production 배포가 승인 대기로 걸린다. 내가 직접 병합했고, 한동안 승인하지 않은 채 두었다. 이후 "교안대로 내용 다 정리됐다면 자동배포해주고 블로그 작성해줘"라고 요청해서 Claude Code가 승인했다. 승인 전에 두 가지를 확인했다. 병합 커밋에 `Dockerfile`과 `--clear-base-image`가 있는지, 그리고 승인할 실행이 최신 병합분인지다. 예전에 대기 중이던 다른 실행(옛 main 커밋)은 승인하지 않았다.

| 확인 | 결과 |
| --- | --- |
| 실행 | 테스트 작업과 배포 작업 모두 성공 |
| 빌드 로그 | `Step 1/11 : FROM python:3.13-slim-bookworm`, `Step 2/11 : RUN apt-get ... tesseract-ocr`, `Setting up tesseract-ocr (5.3.0-2)` |
| 리비전 | 새 리비전 하나가 트래픽 100%, 이전 리비전은 남아 있어 되돌릴 수 있다 |
| 베이스 이미지 기록 | 서비스에서 사라졌다 |
| `/health` | 200 |
| `/version` | `commit`이 병합 커밋 `91c01b5`와 같고 `env`가 `production` |

이 배포에서는 `OCR_ENABLED`를 추가하지 않았다. 교안은 배포가 끝난 뒤에 켜라고 하며, 먼저 켜면 tesseract가 없는 예전 이미지에서 사진 버튼만 보이기 때문이다.

### 10단계 · production에서 OCR 켜기 (교안 6단원 마무리)

> 네, 추가해 주세요

켜기 전에 Claude Code가 서비스의 환경변수 이름만 먼저 보여 줬다(`LLM_API_KEY`는 비밀값 연결, `LLM_PROVIDER`, `COMMIT_SHA`, `ENV`). 그다음 staging과 같은 방식으로 `--update-env-vars OCR_ENABLED=true` 하나만 추가했다.

| 확인 | 결과 |
| --- | --- |
| 환경변수 | 기존 네 개 그대로 + `OCR_ENABLED` |
| 리비전 | 새 리비전이 트래픽 100%. 이전 리비전은 남아 있다 |
| `/health`, `/version` | 200, `commit`은 그대로 `91c01b5`, `env`는 `production` |
| 예시 사진 `/api/ocr` | HTTP 200, 일정 세 줄과 제목, 문의 줄까지 읽힘 |
| staging과 비교 | 같은 사진의 응답이 바이트까지 같다 |

로컬 컨테이너 결과는 이미 컨테이너를 지운 뒤라 이번 비교에서 빠졌다.

## 막혔던 것

| 겪은 일 | 원인 | 해결 |
| --- | --- | --- |
| `command not found: docker` | 설치 직후 열어 둔 터미널의 경로에 docker가 없었다 | 새 셸(`exec zsh -l`) |
| `open .env: no such file` | 이 컴퓨터에 `.env`가 없었고, 에이전트는 `.env`를 만들지 못하게 막혀 있다 | `-e`로 환경변수를 직접 넘겨 실행. `.env`는 직접 만들기 |
| 빌드 기록에 아무것도 없어 보였다 | 본 화면이 Cloud Run의 "작업(Jobs)"이었고, 빌드는 Cloud Build 기록(리전 us-central1)에 있다. 게다가 PR #11이 아직 병합 전이었다 | Cloud Build 기록에서 병합 뒤에 확인 |
| 교안 그림과 단계 번호가 다르다 | 그림은 `Step 3/12`, 이 저장소는 명령 9개와 `LABEL` 2개로 11 | `tesseract-ocr`를 설치하는 `RUN` 단계를 찾기 |
| 캐시 실험이 전부 `CACHED`였다 | 내 `.dockerignore`가 `README.md`를 제외했다 | `app/main.py`를 바꿔 확인 |
| 과제 1 컨테이너가 바로 꺼졌다 | zsh에서 환경변수 옵션을 변수 하나에 모아 넘겼더니 하나의 값으로 취급돼 `LLM_API_KEY` 없이 시작하려 했다 | 옵션을 배열로 넘기기 |
| `docker stop`이 종료 신호를 못 받았다 | `starter/Dockerfile`의 `CMD`에 `exec`가 없다 | `exec`를 넣어 작성 |
| 배포까지 한 번에 진행됐다 | 시작 상태를 만들다 main 병합과 production 승인 대기까지 갔다 | 이후 병합·배포·승인은 범위를 먼저 확인 |
| production 승인 대기 실행이 둘이다 | 병합마다 배포 실행이 승인 대기로 쌓인다 | 최신 병합분만 승인하고 예전 실행은 승인하지 않기 |

## 아직 남은 것

- 로컬 컨테이너까지 넣은 세 곳 비교(staging과 production은 같았고, 로컬 컨테이너는 다시 띄워야 한다)
- 과제 3(시스템 패키지가 필요한 기능 하나 더 붙이기)
- 주관식 퀴즈와 회고
- `.env`를 만든 뒤 이미지 안에 `.env`가 없는지 다시 확인하기
- 예전 승인 대기 실행 하나가 아직 대기 상태로 남아 있다(승인하지 않았다)
- 이미지 이름, 한 번만 빌드해 두 환경에 보내기, 이미지 저장 공간 관리(교안이 다음 노드로 예고한 문제)

## 정리

- 로컬에서 되고 서버에서 안 되는 문제는 코드보다 실행 환경을 먼저 의심하고, 원인은 화면이 아니라 로그에서 찾는다.
- 시스템 패키지는 Dockerfile에 적어야 서버에 생긴다. 라이브러리 목록만으로는 부족하다.
- Dockerfile은 버전 고정, 시스템 패키지, `.dockerignore`의 `.env`, `PORT`, non-root 다섯 가지로 검토한다. 템플릿 예시도 그대로 믿지 않고 `CMD`의 `exec`처럼 직접 확인한다.
- 오래 걸리는 설치를 위에, 자주 바뀌는 코드 복사를 아래에 둔다.
- 병합, 배포, 승인은 하나씩 확인하고 진행한다. 승인 전에는 그 실행이 최신 병합분인지 본다.
