---
title: "한 번 만든 이미지로 배포하기. GitHub가 있는데 왜 또 저장소가 필요할까?"
date: 2026-12-09 10:30:00 +0900
categories: [AI, 실습]
tags: [docker, github-actions, artifact-registry, cloud-run, 닷츠고, 학습일지]
mermaid: true
description: "VFX에서 컨펌 난 파일을 다시 렌더 걸 이유가 있을까? Commit SHA, Tag, Digest, Revision을 구분하고 닷츠고 사진 검사 워커에 대입해 봤다."
---

## CHAPTER 1. 한 번 만든 이미지로 배포하기

**바로 보기** · [Artifact Registry에서 이미지 찾기](#artifact-registry) · [Tag와 Digest 비교](#tag-and-digest) · [실제 배포값 대조](#deployment-record)

VFX 작업을 하다 보면 `Animation_v001`, `v002`, `v003`… 계속 올라간다.

자! v003 렌더본으로 감독님 컨펌이 났다. 그럼 납품할 때 그 파일을 주면 되는데 굳이 다시 렌더를 걸어서 준다? 중간에 누가 레퍼런스 파일 하나라도 바꿔 놨으면?

[아이펠 7강 교안](https://learn.modulabs.co.kr/camp/147/courses/2343/node-version/6403/steps/32292)을 보다가 이 생각이 들었다.

**스테이징에서 확인한 그 이미지. 그걸 그대로 운영에 올리자.**

```mermaid
flowchart TD
    A["코드 수정 · GitHub에 올리기"] --> B["GitHub Actions 자동 테스트"]
    B --> C["Docker 이미지 한 번 빌드"]
    C --> D["Artifact Registry에 보관"]
    D --> E["Staging · 시험 서버에 배포"]
    E --> F{"확인해 보니 괜찮은가?"}
    F -->|수정 필요| A
    F -->|통과| G["같은 Digest로 Production 배포"]
    G --> H["실제 사용자"]
    G -->|장애 발생| I["이전 정상 리비전으로 롤백"]
    style G fill:#d5f5e6,stroke:#338466,color:#103f34
```

기존 교안에서는 소스를 넘기면 Cloud Build가 Dockerfile을 보고 이미지를 만들었다. 스테이징 따로, 운영 따로. `main`에 머지하면서 새 커밋이 생기고, 또 빌드하니 이미지의 지문도 달라졌다.

이번엔 GitHub Actions에서 먼저 만들어 놓고 운영 배포 때는 **빌드 단계를 뺀다.** 이걸 이미지 승격(Image Promotion)이라고 한다.

## CHAPTER 2. Artifact Registry — GitHub가 있는데 왜 또 저장소가 필요할까?
{: #artifact-registry }

**Artifact Registry(아티팩트 레지스트리)**는 Google Cloud에서 제공하는 소프트웨어 빌드 결과물 저장 및 관리 서비스.

쉽게 말하면 Docker로 만들어진 이미지를 버전별로 보관하는 클라우드 창고다.

| 구분 | 주요 역할 | 관리 대상 | 버전 확인 |
| --- | --- | --- | --- |
| GitHub | 소스코드 관리 | 개발 코드와 변경 이력 | Commit SHA |
| Artifact Registry | 빌드 결과물 관리 | Docker 이미지 | Tag, Digest |
| Cloud Run | 서비스 실행 | 실행 환경과 배포 버전 | Revision |

### 레지스트리 안에 또 저장소가 있다?

닷츠고 이름으로 예시 주소를 하나 만들어 봤다.

`asia-northeast3-docker.pkg.dev/dots-go/backend-images/dotsgo-api:v003`

```mermaid
flowchart TD
    A["Google Cloud 프로젝트 · dots-go"] --> B["Artifact Registry · 서울 리전"]
    B --> C["저장소 · backend-images"]
    C --> D["이미지 이름 · dotsgo-api"]
    D --> E["첫 번째 이미지"]
    D --> F["두 번째 이미지"]
    D --> G["세 번째 이미지"]
    E --- H["v001"]
    F --- I["v002"]
    G --- J["v003 · latest"]
```

여기서 저장소 이름은 `backend-images`다. `dotsgo-api`는 이미지 이름이다. 위 그림에서 태그는 네 개인데 이미지는 세 개다. 한 이미지에 이름표를 두 개 붙일 수도 있다.

### 교안에 나온 이미지 주소 읽기

`us-central1-docker.pkg.dev/my-proj/agent-images/friend-agent:3f9a2c1`

| 주소를 나눠 보면 | 이 실습에서 가리키는 것 |
| --- | --- |
| `us-central1-docker.pkg.dev` | 레지스트리 호스트. 앞부분은 리전 |
| `my-proj` | Google Cloud 프로젝트 ID |
| `agent-images` | 우리가 이미지를 올릴 Docker 저장소 |
| `friend-agent` | 그 저장소에 쌓이는 이미지 이름 |
| `:3f9a2c1` | 이 이미지에 붙인 커밋 SHA 태그의 축약 예시 |

**콘솔에서는 어디를 열지?** Google Cloud → Artifact Registry → 저장소 → `agent-images` → `friend-agent`. 버전 목록에서 찾고 싶은 커밋의 태그를 고르고, 그 줄의 `sha256:…` 값을 본다. 태그 칸이 비어 있어도 이미지 버전은 남아 있을 수 있다.

터미널에서는 아래 한 줄. `my-proj`를 내 프로젝트 ID로 바꾸면 한 이미지의 **Digest와 거기에 붙은 Tag**를 같이 볼 수 있다. [Google Cloud 이미지 관리 문서](https://docs.cloud.google.com/artifact-registry/docs/docker/manage-images)

```bash
gcloud artifacts docker images list us-central1-docker.pkg.dev/my-proj/agent-images/friend-agent --include-tags
```

### 이미지를 만들고 배포할 때 쓰는 말

| 순서 | 작업 | 뭘 하는 건지 |
| --- | --- | --- |
| ① | Build · 제작 | Dockerfile을 보고 이미지 생성 |
| ② | Tag · 이름표 붙이기 | 이미지에 버전 이름 지정. 빌드할 때 같이 해도 된다 |
| ③ | Push · 밀어 넣기 | 이미지를 Registry에 업로드 |
| ④ | Pull · 당겨오기 | Registry에서 이미지 다운로드 |
| ⑤ | Deploy · 배포 | 사용할 이미지를 지정해 서비스에 반영 |
| ⑥ | Run · 실행 | 이미지로 컨테이너 실행 |

직접 받아서 돌려 볼 때는 Pull → Run. Cloud Run에 배포할 때는 이미지 주소를 넘기면 된다. 내 맥으로 다시 받을 필요가 없다.

## CHAPTER 3. SHA란 무엇인가?

SHA(Secure Hash Algorithm)는 데이터를 일정한 길이의 해시값으로 변환하는 알고리즘이다.

- **Secure** — 안전한
- **Hash** — 데이터를 일정한 길이의 값으로 변환하는 것
- **Algorithm** — 문제를 해결하기 위한 계산 절차

쉽게 말하면 **데이터의 디지털 지문을 만들어 주는 기술**이다.

### SHA에도 종류가 있다

| 종류 | 사용 예 | 길이 | 16진수로 표기하면 |
| --- | --- | --- | --- |
| SHA-1 | 기존 Git 커밋 식별 | 160bit | 40자리 |
| SHA-256 | Docker 이미지 식별 | 256bit | 64자리 |
| SHA-512 | 데이터 무결성 검증 | 512bit | 128자리 |

### 그렇다면 Commit이란?

Commit(커밋)은 Git에서 특정 시점의 작업 상태를 기록하는 행위다. VFX 작업에 비유하면 버전별로 작업 파일을 저장하는 것과 비슷하다.

Git에서는 커밋할 때마다 자동으로 식별값을 생성한다. **이것이 바로 Commit SHA다.**

```mermaid
flowchart TD
    A["프로젝트 파일 상태"] --> E["커밋에 기록되는 정보"]
    B["이전 커밋의 SHA"] --> E
    C["작성자 · 기록자 · 시간"] --> E
    D["커밋 메시지"] --> E
    E --> F["SHA로 계산"]
    F --> G["Commit SHA · 예시 9e8d7c6…"]
```

코드가 같은데도 SHA가 다를 수 있다. 위에 있는 작성 시간이나 메시지도 같이 들어가기 때문이다. GitHub에서 자주 보이는 7자리는 앞부분만 줄여서 보여 준 것.

### 실제 Git 명령어

| 명령어 | 확인할 내용 |
| --- | --- |
| `git log` | 전체 커밋 이력 확인 |
| `git log --oneline` | 커밋 이력을 한 줄씩 확인 |
| `git show 9e8d7c6` | 해당 커밋의 변경 내용 확인 |
| `git diff f1a2b3c 9e8d7c6` | 두 커밋의 코드 차이 비교 |
| `git rev-parse HEAD` | 현재 커밋의 전체 SHA 확인 |

위의 짧은 SHA는 예시다. 내 작업에서는 `git log --oneline`에 나온 값을 넣어야 한다.

장애가 발생한 코드와 이전 정상 코드를 찾아서 비교할 수 있고 특정 시점의 소스코드도 복원할 수 있다. 그럼 그 코드로 만든 Docker 이미지는 어떻게 찾지?

## CHAPTER 4. Tag와 Digest — 이미지 이름표와 실제 배포본
{: #tag-and-digest }

| 궁금한 점 | Tag · 태그 | Digest · 다이제스트 |
| --- | --- | --- |
| 주소에서 어떻게 생겼나? | `friend-agent:v1.4.2`처럼 콜론 뒤에 이름 | `friend-agent@sha256:ab12…`처럼 골뱅이 뒤에 지문 |
| 누가 정하나? | 사람이나 빌드 도구가 붙인다 | 이미지의 매니페스트 또는 인덱스 내용으로 계산한다 |
| 다음 빌드를 올리면? | 변경 가능한 태그라면 다른 이미지로 옮길 수 있다 | 참조한 내용이 달라지면 값도 달라진다 |
| 이 교안에서는 언제 쓰나? | Git 커밋 SHA를 태그로 붙여 코드에서 이미지를 찾을 때 | 스테이징에서 통과한 이미지를 운영에 그대로 지정할 때 |

**Commit SHA와 Digest는 왜 둘 다 필요한가?** 하나는 소스코드 쪽에서, 하나는 빌드 결과물 쪽에서 계산한다. 둘을 이어 주려고 Actions가 Commit SHA를 이미지의 Tag로 붙인다.

```mermaid
flowchart TD
    A["소스 수정 · Git Commit"] --> B["Commit SHA · 9e8d7c6…"]
    B --> C["GitHub Actions · Docker Build"]
    B -->|이름표로 사용| D["Tag · 9e8d7c6…"]
    C --> E["이미지 지문 · sha256:ab12…"]
    D --> F["Artifact Registry에서 같은 이미지 찾기"]
    E --> F
    F --> G["Staging · sha256:ab12…"]
    G -->|재빌드 없이 승격| H["Production · sha256:ab12…"]
    style G fill:#d5f5e6,stroke:#338466,color:#103f34
    style H fill:#d5f5e6,stroke:#338466,color:#103f34
```

- **Commit SHA** — 어떤 커밋에서 출발했나?
- **Tag** — 이미지에 뭐라고 이름을 붙였나?
- **Digest** — 그래서 그때 만들어 놓은 이미지가 맞나?

같은 커밋으로 다시 빌드해도 베이스 이미지나 설치되는 패키지가 달라지면 Digest가 달라질 수 있다.

### Tag

**장점** — 사람이 읽고 기억하기 쉽다. `v1.2`, `latest` 등. 같은 태그명으로 새 이미지를 올려 두면 다음 배포 때 주소를 바꾸지 않고도 최신 패치를 반영할 수 있다.

**단점** — 태그 변경을 허용한 저장소에서는 언제든 덮어쓰기가 가능하다. 배포 시점마다 다른 이미지가 실행될 수 있고 의도치 않은 버전 변경을 알아채기 어렵다.

### Digest

**장점** — 이미지 내용을 기준으로 값이 정해진다. 어느 환경에서든 같은 이미지를 지정할 수 있고, 받아 온 이미지의 무결성을 확인하기 좋다.

**단점** — 긴 해시 문자열(`sha256:…`)이라 가독성이 떨어진다. 이미지가 업데이트될 때마다 배포 설정의 해시값도 새로 갱신해야 한다.

### 그럼 뭘 쓸까?

개발할 때는 `v1.4.2`나 `sha-9f8e7d`처럼 알아볼 수 있게 Tag를 붙인다. 운영에서는 CI/CD가 검증한 Digest를 기록하고, 그 값으로 배포하게 한다. 긴 해시를 사람이 일일이 복사할 필요도 없다.

**월요일에 `latest`로 배포하고 화요일에 다른 이미지를 `latest`로 올렸다. 그럼 월요일에 돌던 Cloud Run도 바뀌나?**

| 시점 | Registry에서 `latest`가 가리키는 곳 | 월요일에 만든 운영 리비전 |
| --- | --- | --- |
| 월요일 · A를 올리고 운영에 배포 | A · `sha256:aaaa…` | A 실행 |
| 화요일 · B를 같은 태그로 Push | B · `sha256:bbbb…` | 계속 A 실행 |
| 화요일 · `latest`로 새 운영 리비전 배포 | B · `sha256:bbbb…` | 기존 리비전은 A. 새 리비전은 B 실행 |

Cloud Run은 배포 시점에 태그가 가리키는 Digest를 리비전에 고정한다. 그래서 화요일에 월요일 컨펌본을 다시 배포하려면 월요일에 기록해 둔 `@sha256:aaaa…`를 지정한다. 실제 배포에는 전체 값을 쓴다. [Cloud Run 이미지 배포 문서](https://docs.cloud.google.com/run/docs/deploying)

그리고 이미지가 같아도 DB나 환경변수가 다르면 결과는 달라질 수 있다. Digest로 확인한 건 어디까지나 이미지다.

## CHAPTER 5. Docker, OCI 그리고 OCR

도커는 코드와 실행 환경을 하나로 포장하고, 그걸 저장소에 올리거나 받아서 실행할 수 있게 해 주는 도구다.

이미지를 남기는 역할(패키징·스냅샷). 도커로 빌드하면 코드와 실행에 필요한 파일들이 레이어(층) 단위로 겹겹이 쌓인다. Git이 소스코드의 수정 과정을 기록한다면 도커 이미지는 일종의 **실행 스냅샷**으로 이해했다.

여기서 단어 하나가 헷갈렸다. OCR이랑 OCI는 뭐가 다르지?

| 용어 | 의미 |
| --- | --- |
| OCI · Open Container Initiative | 컨테이너 이미지 형식, 실행, 배포에 관한 공통 규격을 만드는 프로젝트 |
| OCR · Optical Character Recognition | 이미지에서 글자를 읽는 기술 |
| Tesseract | 글자를 읽는 실제 엔진 |
| pytesseract | Python과 Tesseract를 연결하는 도구 |
| Docker | 이 모든 실행 환경을 하나로 포장하는 도구 |

예를 들어 닷츠고에서 영수증 사진으로 메뉴와 가격을 읽는 기능을 만든다고 가정해 보자.

```mermaid
flowchart TD
    A["영수증 읽는 Python 코드"] --> D["Docker로 빌드"]
    B["pytesseract · 연결 도구"] --> D
    C["Tesseract 엔진 · 한글 데이터"] --> D
    D --> E["OCI 규격으로 만든 컨테이너 이미지"]
    E --> F["Artifact Registry에 저장"]
    F --> G["Cloud Run에서 실행"]
    H["영수증 사진"] --> G
    G --> I["OCR 결과 · 김치찌개 9,000원"]
```

`pytesseract`만 설치하고 정작 글자를 읽어 줄 Tesseract가 빠져 있으면? 서버는 뜨고 대화도 되는데 글자만 못 읽는다. 이번 교안에서 **소스코드뿐만 아니라 외부 실행 프로그램까지 함께 포장해야 하는 이유**가 이거다.

### 고장 난 Dockerfile 네 가지

| 증상 | 어디부터 볼까? |
| --- | --- |
| A. 대화는 되는데 OCR만 실패 | Dockerfile에 Tesseract 설치가 빠졌는지 확인 |
| B. 내 맥에서 만든 이미지에 비밀 파일까지 들어감 | `.dockerignore`에서 `.env`가 제외됐는지 확인 |
| C. 겉으로는 멀쩡하다. 그런데 관리자 권한으로 실행 중 | Dockerfile의 `USER`와 컨테이너에서 `whoami` 확인 |
| D. 서버가 지정한 포트로 접속이 안 됨 | 포트를 고정했는지, 전달받은 `PORT`로 듣는지 확인 |

문제 파일은 로컬에서만 시험한다. 먼저 증상과 로그를 보고 원인이 뭘지 적어 본다. 그다음 원본과 비교하고, 고친 뒤 똑같이 다시 실행해 본다.

### 그럼 내 맥에서 만든 이미지를 그대로 올리면 안 되나?

① 내 맥은 Apple Silicon이라 기본으로 만들면 `arm64` 이미지가 나올 수 있다. 교안의 Cloud Run용 이미지는 `linux/amd64`로 준비한다.

② 맥에서도 규격은 맞출 수 있다. 그런데 커밋 안 한 파일까지 들어갔다면? 나중에 GitHub에서 그 커밋을 다시 받아도 똑같이 만들기 어렵다.

그래서 **내 맥에서는 테스트. 배포용 이미지는 GitHub Actions에서 만든다.**

PR을 머지하기 전에는 네 가지를 본다.

- 배포 계정에 필요한 이미지 저장소 한 곳의 쓰기 권한만 줬나?
- 이미지에 Commit SHA를 태그로 붙였나?
- API 키를 `--build-arg`로 넘기거나 이미지에 복사하지 않았나?
- 사용하던 Actions 버전이 엉뚱하게 바뀌지 않았나?

## CHAPTER 6. Version과 Revision

내가 하던 VFX 작업 파일이랑 같이 놓고 보니 좀 이해가 된다.

| VFX 작업 파일 | Cloud Run 배포 버전 예시 |
| --- | --- |
| `Animation_v001` | Revision 001 |
| `Animation_v002` | Revision 002 |
| `Animation_v003` | Revision 003 |

처음엔 Version은 결과물이라 v001, v002, v003. Revision은 수정 이력이라 001, 002, 003으로 v가 안 붙는다고 생각했다.

그런데 내가 하던 VFX 작업에서는 수정본이든 결과물이든 둘 다 v001부터 붙인다. 작업 상태는 폴더로 구분한다. 작업 중인 건 **WIP**, 컨펌 나서 내보낸 건 **PUB**.

```mermaid
flowchart TD
    A["WIP · Animation_v001"] --> B["WIP · Animation_v002"]
    B --> C["WIP · Animation_v003"]
    C -->|컨펌| D["PUB · Animation_v003"]
    C -->|수정 요청| E["WIP · Animation_v004"]
    D --> F["승인된 v003 납품"]
    style D fill:#d5f5e6,stroke:#338466,color:#103f34
```

v004가 폴더에 있다고 v004를 납품하면 안 된다. **최신본하고 컨펌 난 버전이 다를 수 있다.**

Cloud Run에서도 v가 붙고 안 붙고는 이름 짓는 방식이다. 이번 교안에서는 **Revision을 ‘배포 버전’이라고 이해하기.** 같은 이미지라도 메모리나 환경변수 같은 실행 설정을 바꾸면 새 리비전이 생길 수 있다.

### 서비스 장애가 발생하면 어떻게 할까?

닷츠고에서 갑자기 맛집 추천 기능이 작동하지 않는다고 가정해 본다. 아래는 추천 서버를 교안처럼 Cloud Run에 올렸을 경우의 확인 순서다.

| 순서 | 확인 장소 | 확인 내용 |
| --- | --- | --- |
| ① | `/version` | 서비스가 알려 주는 현재 코드 버전 |
| ② | Cloud Run → 리비전 | 실제 사용자 요청을 처리하는 배포 버전과 이미지 주소 |
| ③ | Artifact Registry | 해당 이미지의 태그와 다이제스트 |
| ④ | GitHub Actions | 어떤 코드로 빌드하고 배포했는지 |
| ⑤ | Staging · Production | 승인할 때 기록한 Digest와 실제 운영 이미지의 Digest가 같은지 |
| ⑥ | Cloud Run | 문제가 있는 배포라면 이전 정상 리비전으로 트래픽 복구 |

### 실습 기록으로 Commit SHA · Tag · Digest · Revision · /version 연결하기
{: #deployment-record }

12월 7일 `friend-agent` 실습 때 남겨 둔 연결표다. SHA와 Digest는 비교하기 쉽게 앞 12자리만 적었다.

| 환경 · 배포 방식 | 원본 Commit SHA | 이미지 Tag | 이미지 Digest 앞 12자리 | Cloud Run Revision | `/version`의 커밋 |
| --- | --- | --- | --- | --- | --- |
| Staging | `3eec7ea98c2d` | `3eec7ea98c2d…` | **`751298707563`** | `friend-agent-staging-00012-g9v` | `3eec7ea98c2d` |
| Production · 기존 소스 배포 | `91c01b5ad410` | 태그 없음 | `84d83aad780c` | `friend-agent-00020-vhh` | `91c01b5ad410` |
| Production · Actions로 승격 | `3eec7ea98c2d` | `3eec7ea98c2d…` | **`751298707563`** | `friend-agent-00021-jdq` | `3eec7ea98c2d` |
| Production · 같은 이미지로 수동 배포 | `3eec7ea98c2d` | `3eec7ea98c2d…` | **`751298707563`** | `friend-agent-00022-8tk` | `3eec7ea98c2d` |

운영 00020은 시험본과 지문이 달랐다. 승격 후 00021은 시험본과 지문이 같아졌다. 같은 이미지로 한 번 더 배포했더니 00022가 생겼다. **리비전 번호가 올라가도 이미지 자체는 같을 수 있다.**

### GitHub Actions에서 실제로 달라진 부분

| 워크플로 위치 | 하는 일 | 확인할 값 |
| --- | --- | --- |
| Staging 브랜치 | Docker 인증 → `docker build` → `docker push` | `friend-agent:<커밋 SHA>`로 Registry에 올라갔나? |
| `main` 브랜치 | 트래픽을 받는 staging 리비전에서 `status.imageDigest`와 `COMMIT_SHA` 읽기 | 운영 실행 기록에서 이미지 빌드 단계가 건너뛰어졌나? |
| Cloud Run 배포 | `image:`에 이미지 주소를 넣고 원본 `COMMIT_SHA`도 함께 전달 | 운영 리비전 상세의 Digest와 `/version`이 각각 시험본과 일치하나? |

실제 운영 워크플로를 실행한 `main` 커밋은 `49be458`이었다. 그런데 운영 앱이 돌려준 커밋은 `3eec7ea98c2d`다. 앞의 값은 **배포를 시작한 커밋**, 뒤의 값은 **시험을 통과한 이미지를 만든 커밋**이다. 이 차이까지 연결해서 보니 왜 다섯 칸을 적었는지 이해가 됐다.

한 가지 더. `/version`은 교안 앱에서 만든 확인용 주소다. 이미지만 바꾸고 버전 환경변수는 그대로 놔두면 엉뚱한 커밋이 찍힌다. 승격할 때는 이미지를 **처음 만든 커밋**을 같이 넘겨야 한다.

### 장애 대응 훈련에서 다시 볼 것

교안은 같은 장애 신고를 놓고 5분 안에 세 가지를 찾아보라고 한다.

1. 지금 무슨 코드가 돌고 있나? → `/version`과 배포 기록의 원본 SHA 대조.
2. 어디로 돌아갈 건가? → 이전 정상 리비전과 보관한 이미지 확인.
3. 내가 확인한 게 맞나? → 승인 당시와 운영 중인 이미지의 Digest 비교.

내가 보기엔 ③이 제일 간단해졌다. 예전 같으면 이미지 만든 시간부터 뒤졌을 텐데 이제는 두 값을 대조하면 된다. 다만 어떤 사진을 올려 봤고 어디까지 정상으로 판단했는지는 사람이 적어 놔야 한다.

### 이미지를 계속 보관하면 용량은?

7일 지난 건 삭제. 단, 최근 10개는 보관. 교안의 정리 정책(Cleanup Policy)이다.

이미지가 15개고 그중 6개가 7일이 지났다면? 6개를 지우면 9개밖에 안 남는다. 보관 조건이 우선이라 **5개만 삭제**된다.

먼저 Dry Run으로 삭제 대상만 확인한다. 운영 중인 이미지와 다시 배포할 정상본이 남는지 보고 실제 적용한다. 하루에 몇 번씩 배포하면 최근 10개가 며칠 치도 안 될 수 있다.

교안에서 직접 만든 이미지는 `agent-images`에, 예전 소스 배포로 쌓인 이미지는 `cloud-run-source-deploy`에 있다. 정리 정책은 저장소별로 확인한다. Dry Run을 켠 뒤 백그라운드 평가가 끝나면 삭제 예정 기록을 보고, 남기려던 정상본이 보호되는지 확인한다.

기존 리비전으로 트래픽을 돌리는 것과, 예전 이미지를 다시 꺼내 새로 배포하는 것도 구분해야 한다. 후자를 위해 Registry에 정상본을 남겨 둔다.

## CHAPTER 7. 그럼 우리 닷츠고에는 어떻게 가져갈까?

[닷츠고 사진 워커로 Dockerfile을 시험했던 글]({% post_url 2026-12-07-dotsgo-photo-worker-docker-practice-log %})을 다시 봤다. 이미 우리 서비스에 도커로 만들어서 Cloud Run에 올린 게 하나 있다. **커뮤니티 사진 검사 워커**다.

### 1. 지금 해 놓은 것

```mermaid
flowchart TD
    A["닷츠고 · 앱인토스"] --> B["자체 운영 Supabase 서버 함수"]
    B -->|맛집 조회 · 마이닷츠| C[("운영 DB")]
    B -->|커뮤니티 사진 검사 요청| D["Cloud Run · 사진 검사 워커"]
    D --> E["ClamAV 백신 검사"]
    E -->|통과| F["위치 정보 제거 · JPEG로 다시 만들기"]
    F --> G["백신 재검사 후 결과 반환"]
    G --> H["서버 함수에서 후속 처리"]
    E -->|검사 실패| I["공개 보류"]
```

교안에서 OCR을 하려면 Tesseract가 필요했다. 우리 쪽은 사진을 검사하려면 ClamAV가 필요하다. 사진 워커에 백신까지 같이 넣은 이유다. 위에서 예로 든 영수증 OCR은 이 워커의 기능이 아니다.

서버 함수와 DB 변경은 또 따로 간다. 12월 8일부터 적용한 흐름을 적어 봤다.

```mermaid
flowchart TD
    A["서버 함수 · DB 변경을 main에 머지"] --> B["Actions · 테스트와 빌드"]
    B --> C{"검사한 커밋이 아직 main 최신인가?"}
    C -->|아니오| D["반영 중지 · 후속 변경 확인"]
    C -->|예| E["스테이징에 자동 반영"]
    E --> F["운영에 바뀔 내용 미리보기"]
    F --> G{"직접 써 보고 확인했나?"}
    G -->|문제 있음| H["운영은 그대로 · 스테이징 수정 또는 복구"]
    G -->|확인 완료| I["담당자가 버튼으로 운영 반영"]
    style I fill:#d5f5e6,stroke:#338466,color:#103f34
```

여기서 헷갈리면 안 되는 게 있다. 서버 함수와 DB는 지금도 스테이징에서 먼저 확인한다. 사진 워커는 배포 문서상 소스를 보내서 빌드하는 방식이다. **스테이징이 있다는 것과 같은 이미지로 승격한다는 건 다른 얘기다.**

### 2. 사진 검사 워커부터 바꿔 본다면

```mermaid
flowchart TD
    A["내 맥 · 수정하고 로컬 테스트"] --> B["GitHub · 사진 워커 코드"]
    B --> C["Actions · 테스트 후 linux/amd64 빌드"]
    C --> D["Artifact Registry · Commit SHA 태그"]
    D --> E["Cloud Run · 시험용 워커"]
    S["시험용 설정과 비밀값"] --> E
    E --> F{"사진과 검사 결과 확인"}
    F -->|실패| A
    F -->|통과| G["승인한 Digest와 원본 SHA 기록"]
    G --> H["같은 Digest로 운영 워커 배포"]
    T["운영용 설정과 비밀값"] --> H
    H --> I["운영 서버 함수에서 사진 처리 확인"]
    I -->|장애| J["이전 정상 리비전으로 전환"]
    style G fill:#d5f5e6,stroke:#338466,color:#103f34
```

- **정상 사진** — 사진 방향은 맞는지, 위치 정보가 지워졌는지, 새 JPEG가 제대로 열리는지.
- **사진이 아닌 파일** — 확장자만 jpg로 바꿔도 걸러지는지.
- **워커가 응답하지 않을 때** — 검사 못 한 사진이 먼저 노출되지는 않는지. 다시 검사할 수 있는지.
- **설정** — 시험용과 운영용 DB는 분리한다. 워커에는 DB 키를 줄 필요가 없다. 서명용 비밀값은 환경별로 Secret Manager에서 따로 연결한다.

오전에 A 이미지를 확인했다. 그런데 점심 먹고 온 사이에 팀원이 B를 올렸다. 이때 ‘현재 스테이징에 있는 것 배포’ 버튼을 누르면 내가 확인 안 한 B가 나갈 수도 있다.

그래서 **확인한 순간의 A 이미지 Digest를 남겨 놓고 그 값을 승인**하는 쪽으로 가면 되겠다.

### 3. 앱인토스에 안드로이드와 iOS까지 붙인다면

```mermaid
flowchart TD
    A["앱인토스 · 운영 중"] --> D["닷츠고 공통 API"]
    B["Android · 확장"] --> D
    C["iOS · 확장"] --> D
    D --> E["회원 · 인증"]
    D --> F["맛집 검색 · 추천"]
    D --> G["커뮤니티 · 마이닷츠"]
    G --> H["사진 검사 워커"]
    E --> I[("회원 데이터")]
    F --> J[("매장 · 리뷰 · 방문 데이터")]
    G --> J
```

이건 앞으로 가져갈 구성이다. 세 앱에서 공통으로 쓰는 추천 로직을 바꿀 때 앱별로 서버 이미지를 세 번 만들 이유는 없다. 앱 설치 파일과 스토어 심사는 각각 진행하고, 공통 서버는 검증한 버전을 같이 쓴다.

[로드밸런서와 서버 분리 글]({% post_url 2026-12-08-dotsgo-zero-downtime-deployment %})에서 정리했듯이 회원·인증은 검색 부하에 휘말리지 않게 먼저 분리해서 가고 싶다. 다중화는 같은 기능을 여러 대에서 돌리는 것, 로드밸런서는 그쪽으로 요청을 나눠 주는 것, MSA는 기능별로 따로 배포할 수 있게 나누는 것. 각각 할 일이 다르다.

당장 우리 쪽에서 해 볼 건 하나다. **커뮤니티에 사진 한 장 올려서 확인한 워커가 실제 운영에 올라간 그 워커가 맞는지, 배포 기록 한 줄로 찾아볼 수 있게 만들기.**

VFX로 치면 결국 이거다. v004까지 작업했더라도 컨펌이 v003이면 납품은 v003으로!
