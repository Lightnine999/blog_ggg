---
title: "GitHub Actions로 자동 배포하기"
date: 2026-12-03 23:00:00 +0900
categories: [AI, 실습]
tags: [github-actions, ci-cd, cloud-run, workload-identity-federation, claude-code, 학습일지]
mermaid: true
description: "AI 친구 에이전트 서비스(friend-agent)에 PR을 머지하면 Cloud Run으로 자동 배포되는 워크플로를 붙였다. 키 파일 없이 Workload Identity Federation으로 권한을 주고, 일부러 망가뜨린 변경 두 개를 머지해 Revert PR로 되돌렸고, 다른 저장소에서는 배포가 막히는 것, 감사 로그에 배포 주체가 남는 것도 확인했다."
---

"AI 서비스 인 프로덕션" 과정의 "GitHub Actions로 자동 배포하기" 노드 실습이다. 앞 실습에서 손으로 Cloud Run에 올려 둔 AI 친구 에이전트 서비스(friend-agent, 화면 이름은 "하루친구")를, 이번에는 **PR을 머지하면 사람이 명령을 치지 않아도 배포되게** 바꿨다. 배포 권한은 서비스 계정 키 파일 없이 Workload Identity Federation(WIF)으로 주었고, 일부러 잘못된 변경 두 개를 머지해서 자동 배포가 무엇을 막고 무엇을 그대로 내보내는지 확인했다.

나는 교안 페이지를 넘기며 단계마다 진행, 머지, 되돌리기를 결정했다. 명령 실행, 파일 작성, PR 생성, 로그 확인은 교안의 "코딩 에이전트에게 맡길 때" 방식대로 Claude Code가 했다. 결과물은 공개 저장소 [Lightnine999/friend-agent](https://github.com/Lightnine999/friend-agent)의 PR 8개로 남았다.

## 교안 구조와 이번 실습의 대응

| 교안 장 | 교안이 던지는 질문 | 이번 실습에서 한 것 |
| --- | --- | --- |
| 2. 자동 배포와 GitHub Actions 구성 | 배포 방법을 사람 손이 아니라 파일에 적으면 무엇이 달라지나 | 시작 상태를 확인하고, 워크플로 용어(트리거·러너·단계·권한)로 템플릿을 읽었다 |
| 3. 브랜치, PR과 첫 워크플로 실행 | 러너는 어떤 컴퓨터이고, 단계가 실패하면 어떻게 되나 | README 한 줄 PR(#1), 연습용 `hello.yml` PR(#2)에서 `exit 1`로 실패를 보고 되돌렸다 |
| 4. GitHub Actions에 배포 권한 주기 | 키 파일 없이 내 저장소에만 배포 권한을 주려면 | 서비스 계정 3개, 풀·공급자, 권한 연결, 저장소 변수 5개를 만들었다 |
| 5. 머지하면 배포되는 워크플로 | 머지 한 번이 어디까지 이어지나 | `deploy.yml` PR(#3) 머지가 첫 자동 배포가 됐다. 기본 계정의 키 읽기 권한을 회수했다 |
| 6. 문제와 되돌리기 | 자동 배포가 막는 변경과 못 막는 변경은 | 시작하지 않는 변경(#4→#5), 시작은 되지만 틀린 변경(#6→#7)을 머지하고 Revert PR로 되돌렸다 |
| 7. 추가 과제 1 | 기능 추가도 그대로 자동 배포되나 | 입력창 아래에 배포 커밋 번호를 보여 주는 PR(#8)을 머지하고 화면에서 확인했다 |
| 7. 추가 과제 2 | 다른 저장소에서 같은 워크플로를 돌리면 배포되나 | 연습용 저장소에서 푸시했더니 공급자 조건에서 인증이 거절됐다. 서비스는 그대로였다 |
| 7. 추가 과제 3 | 누가 배포했는지 나중에 알 수 있나 | 감사 로그에서 배포 서비스 계정과 그 뒤의 저장소·브랜치를 찾았다 |
| 7. 추가 과제 4 | 자동 배포를 만드는 다른 방법은 | CD 방법 여섯 가지를 표로 비교했다 |
| 8. 정리와 회고 | 오늘 만든 파이프라인의 빈칸은 | 이 글의 정리 절 |

## 꼭 필요했던 핵심

1. **러너는 매번 빈 컴퓨터다.** `hello` 로그에서 코드를 받기 전 목록은 `.`과 `..`뿐이었고, 받은 뒤에도 `.env 없음`이 나왔다. 그래서 내 컴퓨터에만 있는 파일이나 커밋하지 않은 변경은 배포에 섞이지 않는다.
2. **상태 체크는 결과만 보여 주고 머지를 막지 않는다.** `exit 1`로 빨간 X가 떴는데도 머지 버튼은 그대로 눌렸다. 실패한 PR을 막는 설정은 다음 실습 몫이다.
3. **검사는 두 번이다.** 공급자 조건(`assertion.repository=='Lightnine999/friend-agent'`)이 토큰을 들일지 정하고, 배포 서비스 계정의 권한 연결이 그 신원이 어느 계정을 쓸지 정한다. 그래서 저장소 이름이 두 곳에 들어간다.
4. **계정은 쓰이는 때로 나눈다.** 실행용(`friend-agent-runtime`)은 비밀값 하나만 읽고, 빌드용(`friend-agent-builder`)은 빌드만, 배포용(`github-deployer`)은 배포만 한다. 빌드 계정을 따로 두지 않으면 기본 서비스 계정(Editor가 붙어 있었다)으로 빌드해서 배포 계정이 사실상 Editor가 된다.
5. **"배포 성공"은 "정상 동작"이 아니다.** 시작조차 안 되는 변경은 스타트업 프로브에 걸려 이전 리비전이 계속 응답했다. 시작은 되지만 틀린 변경은 초록 체크로 통과해 사용자에게 나갔다.
6. **되돌리기도 PR로 한다.** main에 직접 푸시하지 않고 `git revert -m 1 <머지 커밋>`으로 Revert PR을 만들었다. 무엇이 언제 나갔다 돌아왔는지가 PR 목록에 남는다.

## 완성된 흐름

```mermaid
flowchart LR
  A[작업 브랜치] --> B[PR<br/>hello 상태 체크]
  B --> C[머지 · main]
  C --> D[GitHub Actions<br/>deploy.yml]
  D -- OIDC 토큰 --> E[WIF 공급자<br/>내 저장소만]
  E --> F[github-deployer 가장]
  F -.-> G[Cloud Build<br/>buildpacks · 빌드 계정]
  G --> H[Cloud Run 새 리비전<br/>실행 계정]
  H --> I["/version 커밋 SHA<br/>화면 아래 7자리"]
  classDef new fill:#feeceb,stroke:#f7585c;
  class B,C,D,E,F,I new;
```

색칠한 칸이 이번에 새로 만든 부분이다. 빌드 칸은 점선인데, 워크플로는 소스를 올리며 배포를 요청할 뿐이고 이미지는 Cloud Build가 알아서 만들기 때문이다.

## 따라 하기: 단계와 그때 쓴 프롬프트

프롬프트는 실제로 보낸 말을 옮겼다(오타만 고쳤다). 교안의 "코딩 에이전트에게 맡길 때" 요청문은 Claude Code가 교안을 읽고 그대로 따랐고, 나는 단계마다 진행 여부를 답했다.

### 1단계 · 시작 상태 확인

교안의 요청문을 그대로 붙여 넣었다.

> docs/start-states.md 를 읽고, '자동 배포' 실습을 시작하는 데 필요한 상태가 갖춰져 있는지 확인만 해 줘. 아무것도 만들거나 바꾸지 말고, 갖춰진 항목과 빠진 항목을 표로 알려 줘. 빠진 항목은 문서의 어느 단계로 만들면 되는지도 적어 줘.

gcloud 로그인·리전 `us-central1`, 내 공개 저장소, `llm-api-key`를 참조하는 `friend-agent` 서비스가 모두 있었다. 이어서 교안 슬라이드 사진을 보내고 물었다.

> 이걸 해볼거야. CI/CD 지속적 자동 빌드와 배포는 어떻게 만드는거야?

### 2단계 · 배포 권한 만들기 (교안 4단원)

> 1단계 시작

여기서 순서가 한 번 어긋났다. Claude Code가 `docs/wif-setup.md`의 "1단계"를 시작해서, 교안 3단원보다 4단원의 권한 설정을 먼저 했다. 결과에는 영향이 없었지만, 그 뒤 교안 주소를 주고 다시 맞췄다.

> [교안 페이지 3개 주소] 교안 파악해줘!

만든 것은 아래와 같다. 명령마다 "키 파일을 만드는가, 기본 역할을 주는가, 범위가 역할 표와 같은가"를 먼저 확인했다.

| 대상 | 받은 권한 | 범위 |
| --- | --- | --- |
| `friend-agent-runtime` | 비밀값 읽기 | `llm-api-key` 하나 |
| `friend-agent-builder` | `run.builder` | 프로젝트 |
| `github-deployer` | `run.sourceDeveloper`, `serviceUsageConsumer` | 프로젝트 |
| `github-deployer` | `serviceAccountUser` | 실행용·빌드용 계정 2개만 |
| 내 저장소의 워크플로 | `workloadIdentityUser` | `github-deployer` 하나 |

```bash
# 공급자: 내 저장소에서 온 토큰만 받는다
gcloud iam workload-identity-pools providers create-oidc friend-agent-repo \
  --location global --workload-identity-pool github \
  --issuer-uri "https://token.actions.githubusercontent.com" \
  --attribute-mapping "google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition "assertion.repository=='Lightnine999/friend-agent'"
```

저장소 변수 `GCP_PROJECT_ID`, `WIF_PROVIDER`, `DEPLOY_SA`, `RUNTIME_SA`, `BUILD_SA` 다섯 개는 비밀값이 아니라서 Secrets가 아니라 Variables에 넣었다.

### 3단계 · 브랜치와 PR 연습 (교안 3단원)

> 네, 시작해줘

`readme-owner-note` 브랜치에서 README 맨 아래에 "이 저장소는 Lightnine999가 Cloud Run 배포 실습용으로 만들었다." 한 줄을 넣고 PR #1을 열었다. PR 화면에서 바뀐 줄이 그 한 줄뿐인지 보고 답했다.

> 네, 머지해 줘

### 4단계 · 연습용 워크플로와 실패 보기

> 네, PR 만들어 줘

교안의 `hello.yml`을 그대로 넣었다. 트리거는 `pull_request`와 `workflow_dispatch` 두 개, 권한은 `contents: read` 하나, 액션은 `actions/checkout@v7`이다. PR #2에서 `hello`가 초록으로 끝난 뒤, 첫 단계 맨 아래에 `exit 1`을 넣어 실패시켰다.

| 단계 | 결과 |
| --- | --- |
| 러너 정보 보기 | failure |
| 저장소 코드 내려받기 | skipped |
| 내려받은 파일 보기 | skipped |

> 네, 되돌려 줘

`git revert`로 되돌려 다시 초록을 본 뒤 머지했다.

> 네, 머지하고 실행해 줘

머지 후 `gh workflow run hello.yml`로 직접 실행하자 로그 첫 줄이 `시작한 이벤트: workflow_dispatch`로 바뀌었다. 러너는 Ubuntu에 Python 3.14.4였다. 이 Python 버전은 GitHub이 러너 이미지에 정한 값이라 내 컴퓨터(3.13)와 달랐다.

### 5단계 · 머지하면 배포되게 (교안 5단원)

> 네, PR 만들어 줘

`starter/workflows/deploy.yml`을 한 글자도 바꾸지 않고 `.github/workflows/deploy.yml`로 복사했다. 핵심은 권한 두 줄과 배포 단계다.

```yaml
on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write   # GitHub이 "이 저장소의 이 워크플로"임을 증명하는 토큰을 받는 권한

# ...
      - id: deploy
        uses: google-github-actions/deploy-cloudrun@v3
        with:
          service: friend-agent
          region: us-central1
          source: .
          env_vars: |
            COMMIT_SHA=${{ github.sha }}
          flags: --service-account=${{ vars.RUNTIME_SA }} --build-service-account=projects/${{ vars.GCP_PROJECT_ID }}/serviceAccounts/${{ vars.BUILD_SA }}
```

> 네, 머지해서 배포해 줘

PR #3 머지가 곧 첫 자동 배포가 됐다(1분 44초, 성공). 새 리비전의 실행 계정이 기본 계정에서 `friend-agent-runtime`으로 바뀌었고, `/version`의 `commit`이 머지 커밋과 같았다. 화면에서 캐릭터가 답하는 것까지 본 뒤, 기본 서비스 계정에 남아 있던 키 읽기 권한을 회수했다.

> 네, 답이 와, 회수해 줘

### 6단계 · 시작하지 않는 변경 머지하고 되돌리기 (교안 6단원)

> 네, PR 만들어 줘

`starter/incidents/rename-key.patch`는 키를 읽는 환경변수 이름을 `LLM_API_KEY`에서 `OPENAI_API_KEY`로 바꾼다. 코드만 보면 그럴듯한 정리다.

> 네, 머지해 줘

Actions는 배포 단계에서 빨간색으로 끝났다. 그런데 서비스는 아무 일 없다는 듯 답했다. 새 리비전이 시작하자마자 종료해서 스타트업 프로브를 통과하지 못했고, 트래픽은 이전 리비전에 100% 남았기 때문이다. Cloud Run 로그에는 "OPENAI_API_KEY 환경변수가 없어 앱을 시작하지 않습니다."가 남았다. Actions 화면의 오류 문구는 포트 8080을 언급해서 원인과 다르게 읽혔다. 원인은 Cloud Run 로그에서 찾아야 했다.

서비스는 멀쩡해도 main에는 시작하지 않는 코드가 남아 있으니, 다음 머지도 똑같이 실패한다. 그래서 되돌렸다.

> 네, 만들어 줘

```bash
git switch -c revert-rename-key
git revert -m 1 --no-edit <PR #4 머지 커밋>   # 머지 커밋은 -m 1 로 main 쪽을 기준 삼는다
git push -u origin revert-rename-key
gh pr create --base main --title 'Revert "LLM API 키 환경변수 이름 변경"'
```

> 네, 머지해 줘

Revert PR #5의 배포가 성공으로 끝났다(1분 32초).

### 7단계 · 시작은 되지만 틀린 변경 (교안 6단원 후반)

> 네, PR 만들어 줘

`reminder-timezone.patch`는 `app/tools.py`에 한 줄을 더한다.

```python
due = due.replace(tzinfo=None)  # 저장 형식을 단순하게: 시간대 정보는 빼고 날짜와 시각만 남긴다
```

이 단계에서 긴 대기 명령이 두 번 중간에 끊겼다. 그때마다 이렇게만 보냈다.

> 다시 시도해 주세요

Claude Code는 PR이나 머지를 다시 만들지 않고, 이미 된 것을 조회로만 확인한 뒤 이어 갔다. 중간에 순서가 궁금해서 물었다.

> 지금 교안대로 순서대로 하고 있는거야?

답은 "4단원 설정 일부를 3단원보다 먼저 한 것 말고는 순서대로"였고, 6단원 안에서 지금 어디인지 7개 칸으로 짚어 줬다.

> 계속 진행해줘!

이번에는 Actions가 **초록**이었다. 실제 서비스에서 "내일 아침 8시에 물 마시라고 알려 줘"를 보내자 캐릭터는 대답했지만, 답 아래 약속 안내에는 **17:00**이 적혔다. 시간대를 뺀 시각은 그 코드가 도는 컴퓨터의 시간대로 읽힌다. 내 컴퓨터는 한국 시간이라 08:00으로 맞게 나오지만, Cloud Run은 UTC라서 08:00이 UTC로 저장되고, 화면에서 한국 시간으로 바꾸며 9시간이 더해졌다.

> 네, 머지해 줘

Revert PR #7을 머지하고 같은 문장을 다시 보내 `12월 4일(금) 08:00`으로 저장되는 것을 확인했다.

### 8단계 · 기능 하나 넣고 자동 배포로 적용 (교안 7단원 과제 1)

> 그리고 다음 스탭 진행

교안 예시 중 "화면 아래에 배포된 커밋 SHA 앞 7자리"를 골랐다. 작업 브랜치 `show-commit-sha`에서 `static/index.html` 한 파일만 바꿨고, 서버 코드는 그대로다.

```javascript
// ── 배포 버전 표시 ───────────────────────────────────────────
fetch("/version").then(r => r.json()).then(v => {
  if (!v.commit) return;
  $("#ver").textContent = `버전 ${v.commit.slice(0, 7)}`;
  $("#ver").hidden = false;
}).catch(err => console.error(err));
```

`/version` 호출을 시작 코드와 따로 둬서, 실패해도 대화 기능에는 영향이 없게 했다. 로컬에서는 가짜 응답 모드에 테스트용 커밋 값을 넣고 띄워 `버전 abcdef1`이 보이는 것과 테스트 10개 통과를 확인했다. 그다음 앱의 PR 만들기 버튼으로 PR을 만들게 했다. 버튼이 지정한 대상은 실습과 무관한 상위 폴더의 브랜치여서, Claude Code는 그쪽에는 아무것도 올리지 않고 실제로 바뀐 friend-agent 저장소에 PR #8을 만들었다.

> 네, 머지해 줘

배포가 1분 22초 만에 성공했다. 새 리비전이 트래픽 100%를 받았고, `/version`의 커밋이 머지 커밋과 같았다. 강력 새로고침한 화면 아래에 `버전 72bc942`가 보였다.

### 9단계 · 다른 저장소에서 배포 시도 (교안 7단원 과제 2)

> 7단원 과제 2도 진행해줘

질문은 "같은 워크플로를 내 다른 저장소에 두면 배포가 되나"다. 연습용 비공개 저장소 `friend-agent-deploy-test`를 새로 만들고, `deploy.yml`을 원본과 바이트까지 같게(`cmp`로 확인) 넣었다. 저장소 변수 다섯 개도 friend-agent와 같은 값으로 넣었다. 다른 점은 저장소 이름 하나뿐이다.

main에 푸시하자 워크플로가 돌았고 9초 만에 실패했다.

| 단계 | 결과 |
| --- | --- |
| 코드 내려받기 | success |
| Google Cloud 인증 (`auth@v3`) | failure |
| Cloud Run 배포 | skipped |
| 배포 주소 출력 | skipped |

인증 단계 로그에는 `unauthorized_client`와 "The given credential is rejected by the attribute condition."이 남았다. 토큰에 든 저장소 이름이 공급자 조건 `assertion.repository=='Lightnine999/friend-agent'`과 달라서, 두 번의 검사 중 첫 번째(공급자 조건)에서 바로 막힌 것이다. 두 번째 검사인 `github-deployer` 권한 연결까지는 가지도 않았다.

Cloud Run 쪽도 확인했다. 새 빌드 기록이 없었고, 트래픽은 기존 리비전에 100% 그대로였다. `/version`도 여전히 `72bc942`였다. 워크플로 파일과 변수를 그대로 복사해도 저장소가 다르면 배포 권한이 따라오지 않는다.

확인이 끝난 뒤 연습용 저장소를 지웠다.

> 네, 지워 줘

`gh` 토큰에 저장소 삭제 권한(`delete_repo`)이 없어서, 내가 터미널에서 `gh auth refresh -h github.com -s delete_repo`로 권한을 추가하고 브라우저에서 승인했다. 그다음 Claude Code가 그 저장소 하나만 지웠고, 조회가 "Could not resolve to a Repository"로 실패하는 것으로 삭제를 확인했다. 쓰고 난 삭제 권한은 `-r delete_repo`로 다시 뺐다.

### 10단계 · 누가 배포했는지 감사 로그로 추적 (교안 7단원 과제 3)

다음 날 이어서 했다.

> 남은 과제 2-4 진행

Claude Code는 과제 2가 이미 끝난 것을 확인하지 않고 같은 방법으로 한 번 더 돌렸다. 결과는 9단계와 같았다. 과제 3은 읽기 전용 조회라 아무것도 바꾸지 않는다.

```bash
gcloud logging read \
  'protoPayload.serviceName="run.googleapis.com" AND logName:"cloudaudit.googleapis.com%2Factivity"' \
  --freshness 10d --limit 12 --format json
```

| 배포 방식 | `principalEmail` | `serviceAccountDelegationInfo` |
| --- | --- | --- |
| 머지로 자동 배포 | `github-deployer` 서비스 계정 | `.../workloadIdentityPools/github/subject/repo:Lightnine999@<숫자>/friend-agent@<숫자>:ref:refs/heads/main` |
| 사람 계정으로 `gcloud run deploy` | 내 Google 계정 | 비어 있음 |

사람 계정 쪽 기록은 같은 프로젝트의 다른 서비스를 `gcloud run deploy`로 만든 것이었다. 자동 배포는 배포 계정 뒤에 어느 저장소의 어느 브랜치였는지까지 남는다. 같은 로그의 `callerSuppliedUserAgent`에는 어떤 도구로 호출했는지도 남아 있었다.

### 11단계 · 다른 CD 방법 비교 (교안 7단원 과제 4)

| 방법 | 실행하는 곳 | 배포 순서가 적힌 곳 | Google Cloud 권한 | 승인·단계별 배포 |
| --- | --- | --- | --- | --- |
| GitHub Actions + WIF (이번) | GitHub 러너 | 워크플로 파일 | OIDC 토큰으로 서비스 계정 가장 | 워크플로에 직접 적는다 |
| Cloud Run 지속적 배포 | Cloud Build | `cloudbuild.yaml`과 트리거 | 빌드 서비스 계정 | 빌드 단계에 테스트, 트리거 승인 |
| Cloud Deploy | Cloud Deploy와 Cloud Build | 전달 파이프라인 설정 | Google Cloud 안의 실행 계정 | 대상별 승인, 카나리 |
| GitLab CI/CD | GitLab 러너 | `.gitlab-ci.yml` | WIF (`id_tokens`) | 수동 승인, 환경 |
| Argo CD | 쿠버네티스 클러스터 | 저장소의 매니페스트 | 클러스터 안에서 동작 | 동기화 정책, Argo Rollouts |
| Vercel | Vercel 빌드 서버 | 프로젝트 설정 | Google Cloud에 배포하지 않음 | 미리보기, 승격 |

웹에서 확인한 것은 [Cloud Build 가격](https://cloud.google.com/build/pricing), [Cloud Deploy 가격](https://cloud.google.com/deploy/pricing), [GitLab의 WIF 설정](https://docs.gitlab.com/ci/cloud_services/google_cloud/)이다. Argo CD와 Vercel 줄, Cloud Build 트리거의 승인 설명은 이번에 따로 확인하지 않았다.

지금 방식을 바꾼다면, Cloud Build 트리거는 WIF 설정이 필요 없어지는 대신 코드 리뷰(GitHub)와 배포 기록(Google Cloud)이 두 곳으로 나뉜다. Cloud Deploy는 승인과 카나리가 생기지만 서비스 하나에는 배울 것이 많다. Argo CD는 쿠버네티스가 전제라 이 Cloud Run 서비스에는 맞지 않는다.

## 두 사고 정리 (교안 6단원 표)

| 변경 | Actions 결과 | 사용자에게 보인 것 | 원인을 찾은 곳 | 되돌린 방법과 걸린 시간 |
| --- | --- | --- | --- | --- |
| LLM API 키 환경변수 이름 변경 | 실패 | 변화 없음 (이전 리비전이 응답) | Cloud Run 로그의 오류 줄 | Revert PR. 패치 배포 시작부터 되돌린 배포 완료까지 5시간 31분 (중간에 쉰 시간 포함). Revert 실행 1분 32초 |
| 약속 시각 저장 형식 단순화 | 성공 | 아침 8시 약속이 17:00으로 저장 | 화면의 약속 안내, `app/tools.py` 한 줄 | Revert PR. 같은 기준으로 29분. Revert 실행 1분 39초 |

시간은 `gh run list`의 시작·종료 시각을 `python3`로 뺐다.

## 막혔던 것

| 겪은 일 | 원인 | 해결 |
| --- | --- | --- |
| 서비스 계정을 만든 바로 다음 명령이 "계정이 없다"며 실패 | 새 계정이 보이기까지 시간이 걸린다 | 잠시 기다렸다가 그 줄부터 다시 실행 |
| `docs/wif-setup.md`대로 하면 STS API를 켜는 단계가 없다 | 교안 4단원 명령에는 `sts.googleapis.com`이 있지만 문서에는 빠져 있다 | 교안 명령대로 API 네 개를 켰다 |
| 첫 사고 때 Actions 오류 문구가 포트 8080을 말함 | 앱이 키를 못 찾고 바로 종료하니 Cloud Run은 포트를 못 열었다고만 보고한다 | 원인은 Cloud Run 로그에서 확인 |
| 긴 `gh run watch` 명령이 중간에 끊김 (두 번) | 명령 하나에 PR 생성·머지·대기를 몰아 넣어 오래 걸렸다 | 상태를 조회만 해서 이어 갔다. 이후 명령을 나누고 대기 시간을 넉넉히 줬다 |
| 연습용 저장소 삭제가 권한 부족으로 안 됨 | `gh` 토큰에 `delete_repo` 권한이 없었다. 처음 받은 기기 코드는 승인 전에 만료됐다 | `gh auth refresh -s delete_repo`를 다시 실행해 바로 승인하고, 지운 뒤 `-r delete_repo`로 권한을 뺐다 |
| 커밋 이메일 | 공개 저장소라 계정 이메일이 기록에 남으면 안 된다 | 작성자·커미터 모두 GitHub noreply 주소로 커밋 |

## 아직 남은 것

- 각 단원 퀴즈와 6단원·8단원 주관식은 내가 직접 써야 한다. 학습 사이트의 "다음" 버튼도 아직이다.
- 4·5단원의 콘솔 확인(공급자 속성 조건 화면, 서비스 계정 키 탭, 리비전 보안 탭, Cloud Build 기록의 서비스 계정)은 명령으로만 확인했고 화면에서는 보지 않았다.
- 같은 프로젝트의 다른 연습 서비스 `hello`는 여전히 기본 서비스 계정(Editor)으로 돈다. 이번 실습 범위 밖이라 건드리지 않았다.
- 저장소가 서버 메모리라서 배포할 때마다 대화·기억·약속이 지워진다.

## 정리

- 배포 방법은 사람의 터미널이 아니라 저장소의 파일에 적는다. 그래야 누가 머지하든 같은 순서로 나가고, 무엇이 언제 나갔는지 남는다.
- 키 파일 대신 OIDC 토큰과 WIF를 쓰고, 저장소 이름을 공급자 조건과 권한 연결 두 곳에 넣는다.
- 서비스 계정은 실행·빌드·배포로 나누고, 권한은 오류에 나온 일 하나만큼, 대상 하나에만 준다.
- "Actions 초록"은 "앱이 시작했다"까지만 보장한다. 틀린 동작은 테스트가 없으면 사용자가 먼저 발견한다.
- 되돌리기도 main 직접 푸시가 아니라 Revert PR로 한다.
- 감사 로그를 보면 자동 배포는 배포 계정과 저장소·브랜치까지 거슬러 올라갈 수 있다.
- 배포 결과는 Actions 로그 → Cloud Run 리비전 → `/version` 커밋 SHA 순서로 이어서 확인한다.
