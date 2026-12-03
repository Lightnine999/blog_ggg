---
title: "닷츠고에 PR 자동 검사 붙이기"
date: 2026-12-03 14:10:00 +0900
categories: [AI, 실습]
tags: [github-actions, ci-cd, claude-code, vitest, deno, supabase, 닷츠고, 학습일지]
mermaid: true
description: "팀 프로젝트 닷츠고에 PR마다 lint·test·build·서버 함수 타입 검사를 자동으로 돌리는 CI를 붙이고, 머지 뒤 서버 미리보기까지 자동으로 만들었다. 머지 뒤 자동 반영은 보류했다. 점검하다가 main에서 날짜 때문에 저절로 깨진 시험 3개도 찾았다."
---

닷츠고는 토스 앱 안에서 도는 미니앱이고, 서버는 팀원의 집 서버에서 도는 셀프호스팅 Supabase다. 저장소에는 GitHub Actions 워크플로가 두 개 있었지만 **둘 다 배포용**이었고, PR이 들어올 때 코드를 검사하는 장치는 하나도 없었다. 이번에 그 빈 곳을 채웠다. PR을 올리면 GitHub가 2분 안에 대신 검사하고, 서버 파일을 머지하면 무엇이 바뀔지 미리 보여 준다.

나는 무엇을 만들지 고르고(방안 A·B·C 중 선택), 범위를 바꾸고(C 보류), 시험 PR로 빨강을 직접 보고, 머지를 결정했다. 현황 점검, 측정, 워크플로 작성, 문서 수정, 실행 확인은 Claude Code가 했다. 결과는 팀 저장소의 PR 하나로 main에 들어갔다(비공개 저장소라 링크는 걸지 않는다).

## 이번 작업이 답한 질문

교안이 있는 노드 과제가 아니라 팀 프로젝트 작업이라, 교안 대신 점검하며 던진 질문으로 지도를 그렸다.

| 점검 항목 | 던진 질문 | 고른 답 |
| --- | --- | --- |
| 워크플로 | 이미 무엇이 자동인가? | 관리자 페이지 배포는 머지하면 자동(원래 있던 것), 서버 배포는 버튼만. **PR 검사는 없음** |
| 브랜치 보호 | 빨강인 PR의 머지를 GitHub가 막게 할 수 있나? | 못 한다. 비공개 저장소 + 무료 요금제라 규칙 API가 403. 사람이 Checks를 보고 머지 |
| PR 검사 | 무엇을 검사하나? | lint → test → build(토스 번들까지) → 서버 함수 `deno check` |
| 서버 함수 | 기존 `tsc -b`로 서버 코드도 보나? | 안 본다. 서버 함수는 `npm:` import를 쓰는 Deno 코드라 `deno check`로 따로 본다 |
| 머지 뒤 서버 | 자동으로 어디까지? | 검사 → main 최신 확인 → preview까지. **apply는 보류**, 변수로 켤 수 있게만 |
| 토스 번들 | 업로드·심사도 CI로? | 안 한다. 각자 콘솔 계정으로 로그인하는 방식이라 옮길 수 없다. 빌드되는지만 CI가 확인 |

## 꼭 필요했던 핵심

1. **먼저 잰다.** 만들기 전에 main 그대로 `npm test`·`lint`·`build`를 돌렸다. 그랬더니 `npm test`가 **3개 실패**였다. CI를 붙이기 전에 main이 이미 빨강이었던 것이다. 이걸 먼저 보지 않았다면 새 검사가 첫날부터 모든 PR을 빨강으로 만들었을 것이다.
2. **실패 원인은 날짜였다.** 시험은 날짜를 `2026-11-26`으로 박아 두었고, 코드는 실제 시계와 비교해 7일 지난 목표를 지운다. 그래서 **12-03 12:00 KST가 되는 순간 저절로** 깨졌다. 앱 고장이 아니라 시험지가 낡은 것이다. 시험 안에서만 시계를 고정했다.
3. **서버 함수는 실제 런타임으로 검사한다.** `npx tsc -b`는 `supabase/functions`를 아예 보지 않는다. 서버 함수는 `npm:@supabase/supabase-js@…` 같은 import를 써서 일반 tsc로는 모듈을 못 찾는다. `deno check`로 바꾸고, 일부러 타입 오류를 넣어 `TS2322`로 잡히는 것까지 확인했다.
4. **PR 코드는 집 서버에서 돌리지 않는다.** 서버 배포는 집 서버의 셀프호스트 실행기에서 돈다. PR 검사는 GitHub 실행기(ubuntu)에서만 돌리고 비밀값도 쓰지 않는다.
5. **검사한 커밋과 반영할 커밋이 같아야 한다.** 서버 스크립트는 반영하는 순간의 main을 받는다. 검사하는 2분 사이에 다른 머지가 들어오면 검사하지 않은 코드가 들어갈 수 있다. 그래서 반영 전에 "main 최신 = 검사한 커밋"인지 확인하고, 다르면 멈추게 했다.
6. **위험한 자동화는 꺼진 채로 넣는다.** 머지 뒤 자동 apply는 코드에 넣되, 저장소 변수 `AUTO_SERVER_DEPLOY=on`일 때만 돌게 했다. 지금은 이 변수가 없어서 꺼져 있다.

## 완성된 흐름

```mermaid
flowchart LR
  A[PR 올림 · 사람] --> B[검사.yml · 자동<br/>lint → test → build → deno check]
  B -->|초록| C[머지 · 사람]
  B -->|빨강| A
  C --> D[main에서 다시 검사 · 자동]
  C --> E[관리자 페이지 배포 · 원래 자동]
  C --> F[서버 파일이면<br/>검사 → main 최신 확인 → preview · 자동]
  F --> G[apply 버튼 · 사람]
  F -.->|AUTO_SERVER_DEPLOY=on 일 때만<br/>지금은 꺼짐| H[자동 apply]
  classDef new fill:#eafaf2,stroke:#00a862,stroke-width:2px
  classDef off fill:#f3f3f3,stroke:#999,stroke-dasharray:4 3
  class B,D,F new
  class H off
```

초록 테두리가 이번에 새로 만든 부분, 점선이 넣어 두었지만 꺼 둔 부분이다.

## 따라 하기: 단계와 그때 쓴 프롬프트

인용은 내가 실제로 보낸 말이다(띄어쓰기만 고쳤다). 팀원 이름은 `[팀원]`으로 바꿨다.

### 1단계 · 이미 되어 있는 것 점검

첫 요청은 다른 Claude Code 세션이 정리해 넘겼다. 요지는 "CI/CD 지속 자동화 시스템을 만들고 싶다. 먼저 이미 되어 있는 것을 점검해서 알려 주고, 빠진 것과 방안 2-3개, 추천을 보인 뒤 결정을 받아 만들어 달라"였다.

점검한 것과 결과:

- `.github/workflows/`: 서버 배포(버튼만)와 관리자 페이지 배포(머지하면 자동) 두 개. PR 검사는 없음.
- 브랜치 보호: 설정 없음. 규칙 API는 `Upgrade to GitHub Pro or make this repository public`으로 403.
- 최근 실행 기록: 서버 배포 16-41초, 관리자 페이지 배포 48-53초, 모두 성공.

그리고 CI에 넣을 명령을 main 그대로 로컬에서 쟀다.

| 명령 | 시간 | 결과 |
| --- | --- | --- |
| `npm test` | 9초 | **3개 실패** / 3402 통과 |
| `npm run lint` | 0초 | 통과 |
| `npm run build` | 3초 | 통과(`.ait` 번들까지) |
| `deno check` 서버 함수 11개 | 2초 | 통과(아래 막혔던 것 참고) |

### 2단계 · 방안 고르기

방안은 셋이었다. A는 PR 검사만, B는 A에 더해 머지 뒤 서버 preview 자동, C는 B에 더해 머지 뒤 서버 apply까지 자동. 추천은 A였고, C는 공유 DB에 사람이 미리보기를 읽지 않은 마이그레이션이 들어가서 추천하지 않았다. 선택지를 받고 직접 적어 답했다.

> A+B+C 모두 체크해줘.

### 3단계 · 깨진 시험이 무엇인지 먼저 묻기

깨진 시험을 이번 PR에서 고칠지 묻자, 바로 고르지 않고 먼저 설명을 요청했다.

> 이 코드가 뭔지 나한테 우선 설명해줘
> 그 코드를 고치면 CI/CD 자동화 되는 건지 알려줘.
> 그리고 그 코드가 원래 CI/CD 자동화를 위해 실제 개발할 때 [팀원]이 만들어놓은 건지도 확인해줘

답은 세 가지였다. 첫째, 이 파일은 "갔나요?" 알림 저장소를 시험하는 시험지이고, 날짜를 박아 둔 탓에 7일이 지나 저절로 깨졌다. 둘째, 고친다고 자동화가 되는 것은 아니다. 새 검사가 첫날부터 빨강이 되지 않게 하는 일이다. 셋째, git 기록상 그 팀원이 만든 것이 아니었다. 11-26 내 계정으로 처음 만들어졌고, 다른 팀원이 11-30에 실제 시계를 쓰는 시험 하나를 더했다(그건 통과했다). CI용으로 만든 것도 아니었다. 그 뒤 "넣기"를 골랐다.

고친 곳은 시험 파일 하나다. 앱 코드는 그대로다.

```ts
// 저장소는 실제 시계(Date.now)와 비교해 7일 지난 목표를 지운다.
// 시계를 AT 에 맞춰 두지 않으면 2026-12-03 12:00 KST 부터 저절로 실패한다.
beforeEach(() => {
  vi.useFakeTimers({ toFake: ['Date'] })   // 타이머는 그대로 두고 Date 만
  vi.setSystemTime(AT)
})
afterEach(() => {
  vi.useRealTimers()
  resetGoalStore()
})
```

고치기 전에는 3개 실패, 고친 뒤에는 4개 모두 통과였다. Node 22와 26에서 같은 결과라 Node 버전 문제가 아닌 것도 확인했다.

### 4단계 · PR 검사 워크플로

`검사.yml`의 뼈대다. PR과 main 푸시, 그리고 서버 배포가 부를 때(`workflow_call`) 돈다.

```yaml
on:
  pull_request: { branches: [main], paths-ignore: ["docs/**", "**/*.md"] }
  push:         { branches: [main], paths-ignore: ["docs/**", "**/*.md"] }
  workflow_call:
concurrency:   # 같은 PR에 새로 푸시하면 앞 검사는 멈춘다. main은 멈추지 않는다
  group: check-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  check:
    runs-on: ubuntu-latest          # 집 서버 실행기는 쓰지 않는다
    steps:
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
      - uses: denoland/setup-deno@v2
      - run: deno check --node-modules-dir=none --no-lock supabase/functions/*/index.ts
```

### 5단계 · 머지 뒤 서버 배포, 그리고 C 보류

처음에는 A+B+C대로 "검사 → main 최신 확인 → preview → apply"를 모두 자동으로 만들었다. PR을 올리고 검사가 도는 중에 범위를 바꿨다.

> 일단 C는 보류! 모든 게 자동화된 후에 C는 개발자에게 한 번 더 묻고 진행하는 걸로 가자

코드를 지우지 않고 apply 조건만 뒤집었다. 처음에는 "변수가 `off`가 아니면 apply"였고, 바꾼 뒤에는 "`on`일 때만 apply"다.

```yaml
- name: 자동 2/2 - 실제 반영(apply, AUTO_SERVER_DEPLOY=on 일 때만)
  if: github.event_name == 'push' && vars.AUTO_SERVER_DEPLOY == 'on'
  run: sudo -n <배포 스크립트> apply "$ACTOR" "$RUN_ID"
- name: 서버에는 아직 반영되지 않음 안내
  if: github.event_name == 'push' && vars.AUTO_SERVER_DEPLOY != 'on'
```

preview와 apply를 같은 실행에서 연달아 불러도 되는지는 지난 apply 실행 기록으로 확인했다. 서버 스크립트는 실행 번호를 기록에만 쓰고, 백업 이름은 `시각_커밋`이라 겹치지 않았다. 같은 기록에서 백업 보관 개수가 문서의 3개가 아니라 30개인 것도 보여서, 문서를 실제대로 맞췄다. 팀 규칙 문서(작업 방식·AI 규칙·서버 배포 안내)도 같은 PR에서 고쳤다.

### 6단계 · 직접 돌려 보기

> 완료되면 TDD 돌려 볼 수 있게 해줘! 내가 확인할 수 있게

빨강 → 초록을 직접 재현하는 명령을 받았다. 옛 시험지로 바꿔 돌리면 3개가 실패하고, 되돌리면 4개가 통과한다.

```bash
git checkout origin/main -- src/components/mydots/goalStore.test.ts
npx vitest run src/components/mydots/goalStore.test.ts   # 3 failed
git checkout HEAD -- src/components/mydots/goalStore.test.ts
npx vitest run src/components/mydots/goalStore.test.ts   # 4 passed
```

### 7단계 · 시험 PR로 빨강 보기

로컬이 아니라 GitHub에서도 빨강이 뜨는지 보고 싶었다.

> 시험 PR로 보여줘

PR 브랜치 위에 옛 시험지를 그대로 되돌린 Draft PR을 "머지 금지" 제목으로 올렸다.

| PR | 결과 | 시간 | 멈춘 곳 |
| --- | --- | --- | --- |
| 진짜 PR | 초록 | 1분 51초 | 네 단계 모두 통과 |
| 시험 PR | 빨강 | 1분 17초 | `2) 시험`에서 실패, 빌드·서버 검사는 건너뜀 |

확인한 뒤 "닫고 지워줘"라고 해서, 시험 PR을 닫고 브랜치를 지웠다.

### 8단계 · 보고, 설명 페이지, 머지

> 자 그럼 현재 자동화된 게 뭐고 지금 뭘 해서 편하게 만든 건지, 지속적으로 언제 어떻게 뭐가 진행되는 건지 나에게 보고해줘

"언제 / 무엇이 자동으로 / 걸리는 시간 / 사람이 할 일" 표로 받았다. 이어서 "eli5 문서로 만들어줘봐"라고 해서 식당 검수대에 빗댄 한 장짜리 설명 페이지도 만들었다. 초록 칸은 저절로, 흰 칸은 사람이 하는 일로 나눴다.

> 머지 시켜줘

머지 전에 최신 커밋의 검사가 SUCCESS이고 충돌이 없는 것을 확인한 뒤 머지했다. 머지 뒤 main에서는 `검사` 하나만 돌았다. 서버 파일이 없는 머지라 서버 배포는 돌지 않았다. 결과는 **초록, 1분 32초**였다. 마지막으로 "불필요한 브랜치는 지워줘!"라고 해서 이번 작업 브랜치를 지웠다.

## 막혔던 것

| 겪은 일 | 원인 | 해결 |
| --- | --- | --- |
| `npm test` 3개 실패, 로그에 `localStorage is not available` 경고 | 경고는 Node 26의 실험 기능이라 원인이 아니었다. 진짜 원인은 날짜를 박아 둔 시험 | Node 22에서도 똑같이 실패하는 것을 보고 경고를 버렸다. 시험 안에서만 시계를 고정 |
| `deno check`: `Could not find a matching package … in the node_modules directory` | 저장소에 `package.json`·`node_modules`가 있어 Deno가 그쪽에서 찾았다 | `--node-modules-dir=none` |
| `deno check`를 돌리자 `deno.lock`이 생김 | 기본으로 잠금 파일을 쓴다 | 파일을 지우고 `--no-lock` |
| 규칙 API 403 | 비공개 + 무료 요금제 | 문서에 "사람이 Checks 보고 머지"를 적고, 막으려면 Pro가 필요하다고 남김 |
| `gh pr merge --match-head-commit 74b41f7ea` 거절 | 짧은 커밋 번호는 받지 않는다(`Could not coerce value … to GitObjectID`) | 전체 번호를 넣어야 한다. 이번에는 검사 결과를 먼저 확인하고 그냥 머지 |
| `git branch -d`: `not fully merged` | 로컬 브랜치를 옛 main과 비교했다 | `git merge-base --is-ancestor <브랜치> origin/main`으로 최신 main 포함을 확인한 뒤 `-D` |

## 아직 남은 것

- **머지 뒤 자동 apply**: 보류. 개발자에게 한 번 더 묻고 저장소 변수 `AUTO_SERVER_DEPLOY=on`으로 켠다.
- **머지 뒤 preview 경로**: 서버 파일을 바꾼 머지가 아직 없어서 실제로 돌아 본 적이 없다. 첫 서버 머지 때 확인해야 한다.
- **빨강 PR 머지 막기**: 저장소 주인이 GitHub Pro로 올려야 한다.
- **Node 20 경고**: `actions/checkout@v4`·`setup-node@v4`가 옛 Node 20용이라는 경고가 뜬다. 결과에는 영향이 없다. 나중에 `@v5`로 올린다.
- **실행 시간 비용**: 최근 30일 PR이 179개, PR당 커밋이 평균 1.9개라, 한 달에 약 900분(무료 한도 2000분)으로 어림잡았다. 재 보지는 않았다.
- **머지된 다른 브랜치들**: 원격에 이미 머지된 브랜치가 163개 남아 있다. 대부분 다른 팀원 것이라 지울지는 따로 정한다.

## 정리

- CI를 붙이기 전에 main 그대로 한 번 돌린다. 이미 빨강이면 그것부터 고치거나, 적어도 이유를 안다.
- 날짜·시계를 쓰는 시험은 시계를 고정한다. 아니면 언젠가 저절로 깨진다.
- 서버 코드는 그 코드가 실제로 도는 런타임(Deno)으로 검사하고, 일부러 틀려서 정말 잡는지 본다.
- PR 코드는 공용 실행기에서, 비밀값 없이 돌린다. 집 서버 실행기는 main 배포에만 쓴다.
- 자동 반영처럼 되돌리기 어려운 자동화는 코드에 넣되 기본을 꺼 두고, 켜는 스위치를 문서에 적는다.
- 검사가 빨강을 정말 잡는지는 일부러 틀린 시험 PR로 한 번 본다.
