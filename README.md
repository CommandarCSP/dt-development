# dt-development

웹 서비스를 만드는 일을 **기획서 읽기 → 스펙 쓰기 → 코드 만들기 → 검사 → 문서·이슈 정리**까지 한 흐름으로 잇는 Claude Code 플러그인입니다.

설치하면 Claude Code에서 `/dt-`로 시작하는 명령을 쓸 수 있습니다. 명령을 부르면 Claude가 필요한 것을 묻고, 파일을 쓰기 전에 미리보기를 보여 준 뒤 확인을 받고 나서 씁니다.

- **프론트엔드(React)와 백엔드(NestJS)를 정해진 구조로 만듭니다.** 사람이 규칙을 일일이 기억하지 않아도 늘 같은 폴더 구조와 같은 품질로 나옵니다.
- **만든 코드는 자동으로 검사합니다.** 구조 규칙을 어겼는지, 테스트가 빠졌는지 보고서로 보여 줍니다.
- **팀마다 다른 것은 설정으로 고릅니다.** Jira를 쓰는지, 위키는 어디에 두는지, git 브랜치는 어떻게 합치는지 같은 것입니다. 설정 파일이 하나도 없어도 기본값으로 바로 쓸 수 있습니다.

> 이 문서는 플러그인을 **쓰는** 개발자를 위한 안내입니다. 플러그인 자체를 고치거나 기능을 더하려면 [CONTRIBUTING.md](CONTRIBUTING.md)를 보세요.

## 목차

1. [준비물](#1-준비물)
2. [설치와 업데이트](#2-설치와-업데이트)
3. [처음 시작하기](#3-처음-시작하기)
4. [상황별 따라하기](#4-상황별-따라하기)
5. [연동 준비 — Figma·Jira·Confluence·Notion](#5-연동-준비--figmajiraconfluencenotion)
6. [안전장치와 주의사항](#6-안전장치와-주의사항)
7. [명령 한눈에 보기](#7-명령-한눈에-보기)
8. [프로젝트에 생기는 파일](#8-프로젝트에-생기는-파일)
9. [설정](#9-설정)
10. [자주 묻는 질문·문제 해결](#10-자주-묻는-질문문제-해결)

---

## 1. 준비물

### 꼭 필요한 것

- **Claude Code**(터미널, VS Code·JetBrains 확장, 데스크톱 앱 중 아무것이나)
- **Node 18 이상**. 플러그인의 검사 도구가 Node로 돌아갑니다.
- **git 저장소**. 브랜치·커밋·작업 기록 기능이 git 기록을 읽습니다.

### 기능에 따라 필요한 것

| 쓰려는 기능 | 필요한 것 | 없으면 |
|---|---|---|
| Figma 디자인을 읽어 스펙 만들기 | Figma MCP | 기획 문서(PDF·Markdown·Notion 등)만으로 스펙을 만듭니다 |
| Jira에 작업 기록, Confluence에 문서 쓰기 | Atlassian MCP | 그 단계만 건너뛰고, 쓸 내용은 파일이나 대화로 남깁니다 |
| Notion 페이지를 기획서로 읽기 | Notion MCP | 공개 페이지는 웹 링크로 읽고, 아니면 PDF로 내보내거나 붙여 넣습니다 |
| 화면 e2e 테스트, 사용자 가이드·핸드북 PDF | 내 프로젝트에 Playwright | 시작할 때 설치할지 묻습니다 |
| 백엔드 e2e 테스트 | Docker(Testcontainers가 테스트용 DB를 띄움) | 백엔드 e2e만 쓸 수 없습니다 |

MCP는 Claude가 외부 서비스를 쓰게 해 주는 연결이고, 연결 방법은 [5. 연동 준비](#5-연동-준비--figmajiraconfluencenotion)에 있습니다.

### 지원하는 기술

코드를 **만들고 검사하는 기능**은 아래 범위에서만 동작합니다. 표에 없는 스택(예: Vue, Spring)이라도 스펙·문서·작업 기록처럼 코드를 만들지 않는 기능은 쓸 수 있습니다.

| 영역 | 지원 |
|---|---|
| 프론트엔드 | React + Vite. 스타일은 Tailwind(기본)·CSS 변수·SCSS |
| 백엔드 | NestJS. ORM은 Prisma(기본)·TypeORM(Drizzle은 검사 규칙만), DB는 PostgreSQL(기본)·MySQL |
| 패키지 관리자·테스트 | pnpm·npm·yarn, Vitest·Jest, e2e는 Playwright(FE)·Supertest + Testcontainers(BE) |
| 이슈 트래커 | Jira. GitHub Issues·Linear는 아직 연동하지 않습니다 |
| 위키 | Confluence, 또는 저장소 안 Markdown(`docs/wiki/`). Notion은 아직 연동하지 않습니다 |
| 기획·디자인 입력 | Figma·Notion·Confluence·PDF·Markdown·웹 링크 |
| 문서 언어 | 한국어 |

---

## 2. 설치와 업데이트

### 설치

Claude Code 대화창에 아래 두 줄을 차례로 입력합니다. 터미널이 아니라 **Claude Code 안에서** 입력하는 명령입니다.

```
/plugin marketplace add CommandarCSP/dt-development
/plugin install dt-development@dt-development
```

설치가 끝나면 Claude Code를 다시 시작합니다. 대화창에 `/dt-`를 입력했을 때 명령 목록이 뜨면 설치된 것입니다.

### 업데이트

1. `/plugin`을 입력해 메뉴를 열고 dt-development를 업데이트합니다.
2. Claude Code를 다시 시작합니다.
3. [CHANGELOG](CHANGELOG.md)에서 새 버전의 바뀐 점을 봅니다. **산출물 형식 변경**이 적혀 있으면 프로젝트에서 `/dt-migrate`를 실행합니다. 옛 형식 파일을 찾아 미리보기를 보여 주고, 확인을 받은 뒤 새 형식으로 옮깁니다.

### 삭제

`/plugin` 메뉴에서 지웁니다. 플러그인이 만든 프로젝트 파일(`docs/specs/` 등)은 지워지지 않습니다.

---

## 3. 처음 시작하기

### 1단계: 팀 설정 만들기 (선택, 1분)

프로젝트 폴더에서 Claude Code를 열고 아래 명령을 입력합니다.

```
/dt-wrap --init
```

Jira와 Confluence를 쓰는지 묻고, 답에 맞춰 공통 설정 파일 `.dt.json`을 만듭니다. 이 단계를 건너뛰어도 됩니다. 그러면 기본값(Jira·Confluence 사용, `main` 브랜치에 `--no-ff`로 합치기)을 씁니다. Jira를 쓰지 않는 팀은 이 단계에서 `tracker`를 `none`으로 정해 두면 편합니다.

### 2단계: 내 상황에 맞는 첫 명령 고르기

| 이런 상황이면 | 이 명령으로 시작 | 결과 |
|---|---|---|
| 기획서로 새 서비스를 처음부터 만든다 | `/dt-devspec <기획서·Figma 링크>` → `/dt-fullstack` | 정의서, BE·FE 스펙, 코드 |
| 화면 하나나 API 하나만 더 만든다 | `/dt-spec <소스>` → `/dt-implement`<br>`/dt-be-spec <소스>` → `/dt-be-implement` | 그 화면이나 API의 스펙과 코드 |
| 이미 만든 프로젝트를 플러그인으로 관리하고 싶다 | `/dt-adopt` | 코드에서 뽑은 정의서·스펙·결정 기록 |
| 코드가 규칙대로 짜였는지만 본다 | `/dt-review`(FE) · `/dt-be-review`(BE) | 규칙 위반·테스트 누락 보고서 |
| 작업을 마무리한다 | `/dt-wrap` | 커밋 → 위키 문서 → Jira 기록 |
| 피처 브랜치를 따거나 합친다 | `/dt-git start` · `/dt-git finish` | 브랜치 생성, 리베이스·머지·push |
| 새 개발자용 인수인계 문서가 필요하다 | `/dt-handbook` | 개발자 핸드북 PDF |
| 사용자용 설명서가 필요하다 | `/dt-guide` | 화면 캡처가 들어간 사용자 가이드 PDF |

명령 뒤에 아무것도 붙이지 않아도 됩니다. 필요한 값은 Claude가 물어봅니다.

### 알아 두면 좋은 용어

아래 낱말은 명령의 질문과 미리보기에 자주 나옵니다.

| 용어 | 뜻 |
|---|---|
| 정의서 | `docs/specs/definition.md`. FE와 BE가 각각 무엇을 맡고, 어떤 API로 주고받을지 합의한 문서입니다. 모든 스펙의 기준이 됩니다 |
| 스펙 | 화면 하나(FE)나 API 리소스 하나(BE)를 만들기 위한 설계 문서 묶음입니다. 요구사항·설계·작업 목록으로 나뉩니다 |
| EARS | 요구사항을 "~할 때, 시스템은 ~해야 한다"처럼 정해진 틀로 쓰는 방법입니다. 모호한 요구사항을 줄입니다 |
| 5계층(FE) | 화면 → 도메인 컴포넌트 → 업무 훅 → 데이터 저장소 → 유틸로 역할을 나눈 React 코드 구조입니다 |
| 계층형(BE) | Controller → Service → Repository로 역할을 나눈 NestJS 코드 구조입니다 |
| 결정 기록(PD) | "왜 이렇게 정했는가"를 남기는 문서입니다. `docs/decisions/`에 쌓입니다 |
| 원장 | e2e 테스트 시나리오 목록입니다. 사람이 승인한 시나리오만 테스트 코드가 됩니다 |

---

## 4. 상황별 따라하기

### 4-1. 기획서로 새 서비스를 처음부터 만들기

**준비할 것:** 기획서(PDF·Markdown·Notion·Confluence 링크 중 하나 이상). Figma가 있으면 함께 줍니다.

**1) 정의서를 만듭니다.**

```
/dt-devspec docs/기획서.pdf https://www.figma.com/design/...
```

Claude가 기획서를 읽고 화면 목록, API 목록, FE·BE 역할 분담을 정리합니다. 기획서에 없거나 서로 맞지 않는 내용은 지어내지 않고 사용자에게 묻습니다. 미리보기를 확인하고 승인하면 `docs/specs/definition.md`가 생깁니다.

**2) 나머지 단계를 한 번에 밟습니다.**

```
/dt-fullstack
```

아래 단계를 차례로 밟습니다. 단계가 끝날 때마다 결과를 보여 주고 다음으로 넘어갈지 묻습니다.

```mermaid
flowchart LR
  D[정의서<br/>/dt-devspec] --> BS[BE 스펙<br/>/dt-be-spec] --> BI[BE 코드<br/>/dt-be-implement]
  BI --> FS[FE 스펙<br/>/dt-spec] --> FI[FE 코드<br/>/dt-implement]
  FI --> O[선택: e2e·감사·<br/>가이드·핸드북·마무리]
```

- 백엔드를 먼저 만드는 이유는 실제 API 모양을 확정한 뒤 화면을 만들기 위해서입니다.
- 코드는 **계획 → 구현 → 단계별 검사** 순서로 만듭니다. 계획은 판단을 잘하는 모델이, 구현은 빠른 모델이 맡습니다.
- 중간에 끊겨도 괜찮습니다. 다시 `/dt-fullstack`을 실행하면 "마지막 완료: BE 코드. 이어서 할까요?"처럼 묻고 이어 갑니다.
- 일부 단계만 돌리려면 `/dt-fullstack --from fe-spec`이나 `/dt-fullstack --only be-spec,be-build`처럼 씁니다.

**3) 확인합니다.** e2e 테스트(`/dt-e2e`·`/dt-be-e2e`)로 시나리오대로 동작하는지 보고, `/dt-audit`로 스펙과 실제 코드가 어긋난 곳을 찾습니다.

### 4-2. 이미 있는 프로젝트에 붙이기

준비할 것은 없습니다. 아무 명령이나 처음 실행하면 플러그인이 `package.json`을 읽어 어떤 스택인지 확인합니다.

- `react`·`react-dom`·`next`가 있으면 프론트엔드, `@nestjs/core`가 있으면 백엔드로 보고 스택 설정(`.dt-frontend.json`·`.dt-backend.json`)을 만듭니다.
- 무엇을 어떻게 정했는지 대화창에 보여 줍니다. 모노레포처럼 소스가 `packages/web/src`에 있으면 감지가 틀릴 수 있습니다. 그때는 만들어진 파일의 `paths.src`를 고칩니다.
- 스택을 알아보지 못하면 짐작하지 않고 묻습니다.
- 코드를 만들기 전에는 내 프로젝트가 플러그인 기본 기술과 어디가 다른지 한 번 점검합니다. 다르면 어떻게 할지 묻고, 답을 결정 기록으로 남깁니다.

**이미 만든 기능을 스펙으로 정리하려면** `/dt-adopt`를 실행합니다.

1. 코드에서 화면·API·업무 규칙을 뽑습니다. 항목마다 근거(파일:줄)를 붙입니다.
2. "지금 이렇게 동작하는데, 의도한 것인가요 아니면 버그인가요?"처럼 판단이 필요한 것을 묻습니다.
3. 확인한 내용으로 정의서·스펙·결정 기록을 만듭니다.

`/dt-adopt`는 **코드를 고치지 않습니다.** 문서만 만듭니다. 이렇게 정리해 두면 이후로는 4-3처럼 화면이나 API를 하나씩 더해 갈 수 있습니다.

### 4-3. 화면 하나, API 하나 더 만들기

**화면(FE)**

```
/dt-spec https://www.figma.com/design/...?node-id=12-34
```

화면 하나의 스펙을 `docs/specs/pages/<화면>/`에 만듭니다. 버튼을 누르면 어디로 가는지, 어떤 API를 부르는지처럼 빠진 내용을 묻습니다. 스펙을 확인했으면 코드를 만듭니다.

```
/dt-implement
```

**API(BE)**

```
/dt-be-spec docs/api/openapi.yaml
/dt-be-implement
```

OpenAPI 파일, ERD·SQL, 요구사항 문서 중 있는 것을 줍니다. `docs/specs/resources/<리소스>/`에 스펙과 API 계약이 생기고, `/dt-be-implement`가 그 스펙대로 NestJS 코드를 만듭니다.

> **팁:** 정의서가 있으면 스펙이 정의서와 맞는지 자동으로 확인합니다. 정의서가 바뀌면 영향을 받는 스펙을 찾아 보여 줍니다.

### 4-4. 코드 검사만 하기

```
/dt-review          # 프론트엔드
/dt-be-review       # 백엔드
```

프로젝트 전체를 검사하고 보고서를 그대로 보여 줍니다. 예를 들어 "화면 컴포넌트에서 API를 직접 부르면 안 된다" 같은 구조 규칙 위반과, 테스트 파일이 빠진 곳을 찾습니다. 기계로 판단하기 어려운 부분은 별도 리뷰 에이전트가 봅니다. **검사만 하고 코드는 고치지 않습니다.**

특정 브랜치 이후 바뀐 파일만 보려면 `--base main`처럼 기준을 줍니다.

### 4-5. 작업 마무리하기

**브랜치를 따고 합치기**

```
/dt-git start feat/login     # origin의 최신 main에서 브랜치를 땁니다
/dt-git finish               # 리베이스 → main에 머지 → push → 피처 브랜치 정리
```

단계마다 무엇을 할지 보여 주고 승인을 받습니다. 합치는 방식(머지 커밋·squash·rebase·PR)과 기준 브랜치는 설정으로 바꿉니다.

**하루 작업 정리하기**

```
/dt-wrap
```

세 단계를 차례로 안내합니다.

1. **커밋** — 정리되지 않은 변경을 커밋합니다.
2. **위키 문서** — 이번 작업이 문서로 남길 만한지 판단하고, 필요하면 Confluence(또는 `docs/wiki/`)에 씁니다.
3. **작업 기록** — 커밋과 대화 내용을 요약해 Jira 이슈에 Story·Task·Bug로 남깁니다.

각 단계는 그 명령(`/dt-confluence`·`/dt-worklog`)을 따로 불러도 됩니다. 쓰지 않는 단계는 설정에서 빼거나 건너뜁니다.

### 4-6. 문서 만들기

만들 문서에 따라 부르는 명령이 다릅니다.

| 필요한 문서 | 명령 | 결과 |
|---|---|---|
| 신규 개발자용 인수인계서 | `/dt-handbook` | 코드 구조·데이터 흐름·주요 시나리오 호출 순서를 정리한 8장짜리 PDF(`docs/handbook/`) |
| 서비스 사용자용 설명서 | `/dt-guide` | 앱을 직접 띄워 화면을 캡처한 사용자 가이드 PDF(`docs/guide/`) |
| 회의록·작업 보고·설계 문서·운영 가이드·회고·릴리즈 노트·장애 회고 | `/dt-confluence` | 팀 양식에 맞춘 위키 문서. 관련 Jira 이슈에 링크도 겁니다 |
| 오래 유지할 결정 | `/dt-decision` | `docs/decisions/PD-*.md` 결정 기록 |
| 한국어 문장 다듬기 | `/dt-ko <파일>` | 어색한 문장을 고치기 전·후 표로 보여 주고, 승인한 것만 바꿉니다 |

---

## 5. 연동 준비 — Figma·Jira·Confluence·Notion

연동은 MCP(Claude가 외부 서비스를 쓰게 해 주는 연결)로 합니다. **쓰려는 기능에 필요한 것만** 연결하면 됩니다.

연결하는 방법은 두 가지입니다.

- **claude.ai 커넥터:** claude.ai의 설정 → 커넥터에서 서비스를 추가하고 로그인합니다. 같은 계정으로 로그인한 Claude Code에서도 쓸 수 있습니다.
- **Claude Code에 직접 추가:** 터미널에서 아래 명령으로 서버를 등록한 뒤, Claude Code에서 `/mcp`를 입력해 로그인합니다.

| 서비스 | 직접 추가 명령 |
|---|---|
| Atlassian(Jira·Confluence) | `claude mcp add --transport http -s user atlassian https://mcp.atlassian.com/v2/mcp` |
| Figma | `claude mcp add --transport http -s user figma https://mcp.figma.com/mcp` |
| Notion | `claude mcp add --transport http -s user notion https://mcp.notion.com/mcp` |

**연결됐는지 확인하기:** Claude Code에서 `/mcp`를 입력하면 연결된 서버와 상태가 보입니다.

**Jira를 처음 쓸 때:** `/dt-worklog`를 처음 실행하면 설정 위저드가 뜹니다. 사이트 정보는 자동으로 찾으므로, 사람이 고를 것은 **프로젝트 키**와 **기록 규칙**(`basic`·`org-guideline`) 두 가지뿐입니다.

**Confluence를 처음 쓸 때:** `/dt-confluence`를 처음 실행하면 스페이스 목록을 보여 주고 고르게 합니다.

> Atlassian MCP는 v1 주소(`/v1/mcp`)가 2027-03-01에 없어집니다. v1으로 연결했다면 위 v2 주소로 다시 연결하세요. 플러그인은 그날까지 둘 다 지원합니다.

연결이 안 된 상태에서 그 기능을 부르면 멈추지 않고 고르게 합니다. "연결하고 다시 시도", "그 단계만 건너뛰고 진행", "중단" 중 하나를 고르면 됩니다.

---

## 6. 안전장치와 주의사항

### 플러그인이 지키는 것

플러그인은 사람 확인 없이 파일·이슈·브랜치를 바꾸지 않습니다.

- **쓰기 전에 보여 줍니다.** 파일 생성, Jira 이슈 등록, Confluence 문서 작성은 미리보기를 보여 주고 승인을 받은 뒤에 합니다.
- **모르는 것은 묻습니다.** 기획서에 없는 API 주소나 응답 형식을 지어내지 않습니다. 추측한 내용에는 표시를 남깁니다.
- **진단만 하는 명령은 코드를 고치지 않습니다.** `/dt-review`·`/dt-be-review`·`/dt-audit`·`/dt-adopt`가 여기에 해당합니다.
- **git은 조심스럽게 다룹니다.** `/dt-git`은 단계마다 승인을 받습니다. 강제 push는 피처 브랜치에서만 `--force-with-lease`로 하고, `main`에는 하지 않습니다.
- **e2e를 실제 서버에 돌리기 전에 확인합니다.** 테스트 전용 DB인지 묻고, 운영·공유 DB에는 돌리지 않습니다.
- **알림 훅은 켜야만 동작합니다.** 정리 안 된 커밋이 쌓이면 마무리를 권하는 알림, `main`에서 구현을 시작하면 브랜치를 권하는 알림이 있습니다. `.dt.json`에 `hooks`를 넣었을 때만 뜨고, 알림만 할 뿐 아무것도 자동으로 실행하지 않습니다.

### 커밋할 파일과 하지 않을 파일

| 구분 | 파일 |
|---|---|
| **커밋합니다** (팀이 함께 씀) | `docs/` 아래 산출물, `.dt.json`, `.dt-frontend.json`, `.dt-backend.json`, `.dt-worklog.json`, `.dt-confluence.json`, `.dt-guide.json`, `.dt-handbook.json` |
| **커밋하지 않습니다** (개인 값·임시 파일) | `*.local.json`(개인 설정), `.dt-spec/`·`.dt-impl/`·`.dt-fullstack/`처럼 점으로 시작하는 `.dt-*` 폴더(작업 중 임시 파일) |

`/dt-wrap --init`, `/dt-guide`, `/dt-handbook`은 필요한 줄을 `.gitignore`에 더할지 묻습니다. 그 밖의 `.dt-*` 임시 폴더는 직접 `.gitignore`에 넣어 주세요.

### 시간과 비용

여러 에이전트를 띄우는 명령은 시간과 토큰이 많이 듭니다.

- `/dt-fullstack`, `/dt-devspec`, `/dt-adopt`, `/dt-handbook`이 여기에 해당합니다. 처음에는 화면 한두 개처럼 작은 범위로 해 보세요.
- 여러 화면이나 리소스를 동시에 처리할지 차례로 처리할지는 시작할 때 묻습니다(`team.execution`).
- 역할별 모델은 `.dt.json`의 `team.models`로 바꿀 수 있습니다. 예를 들어 구현 담당을 더 싼 모델로 바꿀 수 있습니다.

---

## 7. 명령 한눈에 보기

스킬 38개 · 에이전트 16개 · 명령 23개로 이루어져 있습니다. 사용자가 직접 부르는 것은 **명령**(`/dt-…`)뿐이고, 스킬과 에이전트는 명령이 안에서 부릅니다.

| 하는 일 | 명령 |
|---|---|
| 정의서 만들기(FE·BE 역할 분담과 API 합의) | `/dt-devspec` |
| 화면 스펙 만들기 | `/dt-spec` |
| API 스펙 만들기 | `/dt-be-spec` |
| 스펙대로 코드 만들기 | `/dt-implement`(FE) · `/dt-be-implement`(BE) |
| 스펙 없이 코드 뼈대 만들거나 넓히기 | `/dt-scaffold`(FE) · `/dt-be-scaffold`(BE) |
| 처음부터 끝까지 한 흐름으로 | `/dt-fullstack` |
| 코드 구조·테스트 검사 | `/dt-review`(FE) · `/dt-be-review`(BE) |
| e2e 테스트 쓰고 돌리기 | `/dt-e2e`(FE) · `/dt-be-e2e`(BE) |
| 스펙과 실제 구현 비교 | `/dt-audit` |
| 기존 프로젝트를 문서로 정리 | `/dt-adopt` |
| 결정 기록 | `/dt-decision` |
| 브랜치 따기·합치기 | `/dt-git` |
| 작업 마무리 | `/dt-wrap` |
| Jira 작업 기록 | `/dt-worklog` |
| 위키 문서 | `/dt-confluence` |
| 사용자 가이드 PDF | `/dt-guide` |
| 개발자 핸드북 PDF | `/dt-handbook` |
| 한국어 문장 검사 | `/dt-ko` |
| 플러그인 업데이트 뒤 파일 형식 옮기기 | `/dt-migrate` |

<!-- catalog:start -->

<details><summary>전체 목록 — 명령 23 · 스킬 38 · 에이전트 16 (자동 생성: <code>node scripts/readmeCatalog.mjs --write</code>)</summary>

**명령** — 사용자가 `/`로 부르는 입구. 절차는 따르는 스킬에 있다.

| 명령 | 하는 일 | 따르는 스킬 |
|---|---|---|
| `/dt-adopt` | 이미 만들어진 프로젝트를 정의서·스펙·결정 기록(PD)으로 들인다 | `dt-adopt` |
| `/dt-audit` | 구현된 앱을 스펙과 대조해 어긋난 곳(드리프트)을 찾는다 | `dt-audit` |
| `/dt-be-e2e` | 구현한 리소스의 시나리오 수용 e2e(Jest·Supertest·Testcontainers)를 쓰고 돌린다 | `dt-be-e2e` |
| `/dt-be-implement` | 확정된 리소스 스펙을 NestJS 코드로 만든다(dt-backend-scaffold 엔진에 맡긴다) | `dt-be-implement` |
| `/dt-be-review` | BE 아키텍처 규칙과 테스트 커버리지를 검사하고 보고서를 그대로 보인다 | `dt-backend-review` |
| `/dt-be-scaffold` | NestJS 모듈 코드를 새로 만들거나 넓힌다 | `dt-backend-scaffold` |
| `/dt-be-spec` | REST 리소스 하나의 BE 스펙(requirements·design·tasks·api-contract)을 OpenAPI·ERD/SQL·Markdown·PDF·웹 문서에서 만든다. docs/spe… | `dt-bespec-generate-spec` |
| `/dt-confluence` | 개발 작업(git/세션/Jira)을 위키 문서로 쓴다(기본 Confluence, 저장소 markdown도) | `dt-confluence-doc` |
| `/dt-decision` | 계속 유효한 결정을 프로젝트 결정(PD)·팀 정책(TP) 문서로 남기고, 찾고, 대체한다 | `dt-decision` |
| `/dt-devspec` | 프로젝트 정의서(docs/specs/definition.md)를 만든다 | `dt-devspec` |
| `/dt-e2e` | 구현한 화면의 시나리오 수용 e2e(Playwright)를 쓰고 돌린다 | `dt-e2e` |
| `/dt-fullstack` | 요구사항·UX 소스에서 풀스택 웹앱을 이름 있는 단계(definition → be-spec → be-build → fe-spec → fe-build, 선택 e2e·audit·guide·handbo… | `dt-fullstack` |
| `/dt-git` | 피처 브랜치를 팀 절차로 기준 브랜치에 통합한다(기본 main · --no-ff, .dt.json gitFlow로 develop·squash·rebase·PR 선택). start=origin 최신… | `dt-git-flow` |
| `/dt-guide` | 웹·Electron 앱의 사용자 가이드 PDF를 만든다 | `dt-guide` |
| `/dt-handbook` | 이미 있는 코드의 개발자 인수인계 핸드북 PDF를 만든다 | `dt-handbook` |
| `/dt-implement` | 확정된 화면 스펙을 FE 5계층 코드로 만든다(dt-frontend-scaffold 엔진에 맡긴다) | `dt-implement` |
| `/dt-ko` | 파일(또는 git 변경분)의 한국어 문장을 검사한다 | `dt-ko` |
| `/dt-migrate` | 플러그인을 올린 뒤 프로젝트의 dt 산출물(스펙·정의서·project-context·interactions·플랜·원장·결정·설정)이 지금 형식과 맞는지 점검하고, 옮길 수 있는 것은 미리보기 →… | `dt-migrate` |
| `/dt-review` | FE 아키텍처 규칙과 테스트 커버리지를 검사하고 보고서를 그대로 보인다 | `dt-frontend-review` |
| `/dt-scaffold` | FE 도메인 코드를 새로 만들거나 넓힌다 | `dt-frontend-scaffold` |
| `/dt-spec` | 화면(페이지) 하나의 FE 스펙(requirements·design·tasks·layout-skeleton)을 Figma·Markdown·PDF·웹 문서에서 만든다. docs/specs/pages… | `dt-spec-generate-spec` |
| `/dt-worklog` | 개발 작업(git + 세션 + 메모)을 트래커(기본 Jira)에 Story·Task·Bug로 기록한다 | `dt-worklog-sync` |
| `/dt-wrap` | 작업 마무리 루틴을 순서대로 밟는다 | `dt-wrap` |

**스킬** — 명령이 부르거나, 조건이 맞으면 모델이 스스로 부른다. 같은 이름 명령이 있는 스킬은 `/` 메뉴에 나오지 않는다.

| 스킬 | 하는 일 |
|---|---|
| `dt-adopt` (/dt-adopt) | bringing an existing (brownfield) project under dt management |
| `dt-audit` (/dt-audit) | auditing whether the implemented app (static code + running app) satisfies dt spec artifacts |
| `dt-backend-architecture` | writing or reviewing NestJS/TypeScript code in a project that contains .dt-backend.json |
| `dt-backend-coding-discipline` | writing, reviewing, or refactoring code in a project that contains .dt-backend.json |
| `dt-backend-review` | reviewing dt-backend (NestJS) project code for architecture/test rule violations, when the backend scaffold w… |
| `dt-backend-scaffold` | the user requests creating a new NestJS project following dt-backend architecture, adding a new module/resour… |
| `dt-backend-testing` | writing or reviewing tests in a NestJS project that contains .dt-backend.json |
| `dt-be-e2e` (/dt-be-e2e) | Use after /dt-be-implement to author and verify scenario-based acceptance e2e (Jest+Supertest+Testcontainers)… |
| `dt-be-implement` (/dt-be-implement) | the user wants to turn dt-bespec resource artifacts (requirements/design/tasks/api-contract in docs/specs/res… |
| `dt-bespec-analyze-datamodel` | Use within dt-bespec to analyze ERD diagrams, SQL DDL, or data-model documents and extract entities, fields,… |
| `dt-bespec-analyze-document` | Use within dt-bespec to extract intent, flows, business rules, edge cases, and endpoint candidates from Markd… |
| `dt-bespec-analyze-openapi` | Use within dt-bespec to analyze an OpenAPI/Swagger 3.x spec (yaml/json) and extract endpoints, HTTP methods,… |
| `dt-bespec-ask-missing` | Use within dt-bespec to resolve source conflicts/duplicates and fill missing endpoint details (method, path,… |
| `dt-bespec-collect-project-context` | Use within dt-bespec to collect/maintain backend project context (framework, ORM, database, cache/queue, auth… |
| `dt-bespec-generate-spec` | generating backend SDD spec documents (requirements.md/design.md/tasks.md/api-contract.md) for a REST resourc… |
| `dt-confluence-doc` | the user wants to write a wiki document (Confluence by default, or markdown in the repo) from their dev work |
| `dt-decision` (/dt-decision) | Record, list, and supersede long-lived decisions |
| `dt-devspec` (/dt-devspec) | starting a new project/feature and the team needs a project-level Source of Truth before FE/BE specs |
| `dt-e2e` (/dt-e2e) | Use after /dt-implement to author and verify scenario-based acceptance e2e (Playwright) for implemented pages |
| `dt-frontend-architecture` | writing or reviewing React/TypeScript code in a project that contains .dt-frontend.json |
| `dt-frontend-coding-discipline` | writing, reviewing, or refactoring code in a project that contains .dt-frontend.json |
| `dt-frontend-review` | reviewing dt-frontend project code for architecture/test rule violations, when scaffold workflow needs a phas… |
| `dt-frontend-scaffold` | the user requests creating a new React project following dt-frontend architecture, adding a new domain (e.g.… |
| `dt-frontend-testing` | writing or reviewing tests in a project that contains .dt-frontend.json |
| `dt-fullstack` (/dt-fullstack) | the user wants to build a full web app end-to-end from requirements/UX sources |
| `dt-git-flow` | integrating a feature branch into the base branch following the team's git workflow |
| `dt-guide` (/dt-guide) | the user wants an end-user guide (사용자 가이드·사용 설명서·매뉴얼 PDF) for a web-frontend or Electron project |
| `dt-handbook` (/dt-handbook) | the user wants a developer handbook for an existing codebase (인수인계서·코드 설명서·아키텍처 문서·핸드북 PDF) |
| `dt-implement` (/dt-implement) | the user wants to turn dt-spec page artifacts (requirements/design/tasks/layout-skeleton in docs/specs/pages/… |
| `dt-ko` (/dt-ko) | the user wants Korean prose checked or cleaned up |
| `dt-migrate` (/dt-migrate) | Check a project's dt artifacts (specs, definition, project-context, interactions, plans, e2e ledgers, decisio… |
| `dt-spec-analyze-document` | dt-spec needs to extract intent/flow/rules/API candidates AND infer UI structure from a document source (Mark… |
| `dt-spec-analyze-figma` | dt-spec needs to analyze a Figma design page (the screen the user will build), extract UI tree/components/sem… |
| `dt-spec-ask-missing` | dt-spec needs to fill missing requirements via user askQuestion |
| `dt-spec-collect-project-context` | dt-spec needs the project's overview, constraints, domain glossary, and tech stack |
| `dt-spec-generate-spec` | the user runs /dt-spec to build SDD spec documents for a page |
| `dt-worklog-sync` | a developer (FE/BE) wants to record their development work in the issue tracker (Jira by default) |
| `dt-wrap` (/dt-wrap) | wrapping up a chunk of work |

**에이전트** — 사용자가 부르지 않는다. 조율 스킬이 일을 맡긴다. 티어는 `.dt.json` `team.models`로 모델을 고르는 묶음이다.

| 에이전트 | 티어 | 하는 일 |
|---|---|---|
| `adopt-extractor` | planner | /dt-adopt 역추출 워커 |
| `auditor` | reviewer | 구현↔스펙 정합 감사 워커(track: fe\|be\|ux\|spec) |
| `be-builder` | builder | 한 리소스/모듈의 BE 계층(repository·dto·service·controller·module)을 스펙대로 한 컨텍스트에서 구현하는 일회성 워커 |
| `bespec-author` | planner | 요청 범위의 BE 리소스 스펙 전체(requirements/design/tasks/api-contract)와 크로스리소스 통합(트랜잭션 경계·cascade·스키마 관계)을 한 컨텍스트에서 홀리스틱… |
| `definition-author` | planner | 프로젝트 정의서(docs/specs/definition.md |
| `e2e-author` | planner | 수용 e2e 워커(stack: frontend\|backend) |
| `fe-builder` | builder | 한 페이지/도메인의 FE 5레이어(services·store·business·view·domain·page)를 스펙대로 한 컨텍스트에서 구현하는 일회성 워커 |
| `guide-analyst` | planner | /dt-guide analyze 워커 |
| `guide-author` | planner | /dt-guide write 워커 |
| `handbook-analyst` | planner | /dt-handbook analyze 워커 |
| `handbook-author` | planner | /dt-handbook write 워커 |
| `handbook-tracer` | planner | /dt-handbook trace 워커 |
| `ko-writing-reviewer` | reviewer | 플러그인이 생성한 한글 본문을 readable-writing.md(A·B·C 묶음)로 판정하고, 위반 문장마다 대체 문장(before→after)을 돌려주는 격리 리뷰 워커 |
| `plan-author` | planner | 한 스택(FE 전 페이지 또는 BE 전 리소스)의 확정 스펙 + interactions.md를 한 컨텍스트에서 읽고, 유닛별 코드-레벨 체크박스 플랜(plan.md)에 크로스유닛 연계 배선까지 박… |
| `reviewer` | reviewer | dt-frontend/dt-backend 코드를 review.mjs로 검사하고 verdict만 반환하는 격리 리뷰 워커 |
| `spec-author` | planner | 요청 범위의 FE 페이지 스펙 전체(requirements/design/tasks/layout-skeleton)와 크로스페이지 interactions.md를 한 컨텍스트에서 홀리스틱하게 작성하는… |

</details>

<!-- catalog:end -->

---

## 8. 프로젝트에 생기는 파일

플러그인은 내 프로젝트에 아래 파일을 남깁니다. 파일마다 쓰는 명령이 정해져 있어서, 두 명령이 같은 파일을 덮어쓰지 않습니다.

| 경로 | 내용 | 만드는 명령 |
|---|---|---|
| `docs/specs/definition.md` | 정의서 | `/dt-devspec` · `/dt-adopt` |
| `docs/specs/pages/<화면>/` | 화면 스펙과 구현 계획 `plan.md` | `/dt-spec` · `/dt-implement` |
| `docs/specs/resources/<리소스>/` | API 스펙·API 계약과 구현 계획 `plan.md` | `/dt-be-spec` · `/dt-be-implement` |
| `docs/specs/interactions.md` | 화면 사이, 리소스 사이에 주고받는 것 | 스펙 명령 |
| `docs/specs/**/*.e2e-scenarios.md` | e2e 시나리오 원장 | `/dt-e2e` · `/dt-be-e2e` |
| `docs/project-context.md` | 프로젝트 개요·기술 스택·디자인 토큰·용어 | 스펙 명령이 조금씩 채움 |
| `docs/decisions/PD-*.md` | 결정 기록 | `/dt-decision` · `/dt-adopt` |
| `docs/audits/` | 감사 보고서 | `/dt-audit` |
| `docs/handbook/` · `docs/guide/` | 핸드북·가이드 원고, 그림, PDF | `/dt-handbook` · `/dt-guide` |
| `docs/wiki/` | 위키 문서(위키를 Markdown으로 쓸 때) | `/dt-confluence` |
| `.dt-*` 폴더 | 작업 중 임시 파일. 중간에 끊겼을 때 이어 가는 데 씁니다 | 각 명령 |

---

## 9. 설정

설정은 모두 **내 프로젝트 루트**의 파일에 넣습니다. 대부분 처음 실행할 때 위저드가 만들어 주므로 직접 쓸 일은 많지 않습니다.

| 파일 | 내용 | 만드는 방법 |
|---|---|---|
| `.dt.json` | 공통 설정: 트래커·위키·git 흐름·마무리 단계·알림·모델 | `/dt-wrap --init` |
| `.dt-frontend.json` · `.dt-backend.json` | 스택 설정: 폴더 구조·패키지 관리자·테스트 도구·ORM·DB·스타일, 끌 규칙 | 필요할 때 자동으로 만듦 |
| `.dt-worklog.json` | Jira 작업 기록: 프로젝트 키·기록 규칙 | `/dt-worklog` 첫 실행 |
| `.dt-confluence.json` | Confluence: 스페이스·상위 페이지·라벨 | `/dt-confluence` 첫 실행 |
| `.dt-guide.json` · `.dt-handbook.json` | PDF: 테마 색·글꼴·로고·용지 | 없으면 기본값으로 자동 생성 |

같은 값이 여러 곳에 있으면 **개인 파일(`.local.json`) → 팀 파일(`.json`) → 실행 중 질문** 순서로 앞의 것을 씁니다. 예를 들어 `.dt.local.json`에 넣은 값은 나에게만 적용됩니다.

### `.dt.json`에서 자주 바꾸는 값

| 키 | 고를 수 있는 값 | 기본값 |
|---|---|---|
| `tracker` | `jira` · `none` (`github`·`linear`는 아직 연동 안 됨) | `jira` |
| `wiki` | `confluence` · `markdown` · `none` (`notion`은 아직 연동 안 됨) | `confluence` |
| `wrap.steps` | `/dt-wrap`이 밟을 단계: `commit`·`wiki`·`tracker` | 세 단계 모두 |
| `gitFlow.baseBranch` | 기준 브랜치 | `main` |
| `gitFlow.mergeStrategy` | 합치는 방식: `no-ff`(머지 커밋) · `squash` · `rebase` · `pr`(PR만 열기) | `no-ff` |
| `gitFlow.pushPolicy` | 머지 뒤 바로 push(`push`), 사람이 직접(`none`) | `push` |
| `team.models.planner` · `.builder` · `.reviewer` | 역할별 모델: `opus` · `sonnet` · `haiku` · `fable` | 에이전트마다 정해진 모델 |
| `team.execution` | 여러 작업을 `ask`(물어봄) · `parallel`(동시) · `sequential`(차례로) | `ask` |
| `hooks.enabled` | 마무리·브랜치 알림 켜기 | 꺼짐 |

**예시 — Jira 없이 GitHub PR로 일하는 팀**

```json
{
  "tracker": "none",
  "wiki": "markdown",
  "wrap": { "steps": ["commit", "wiki"] },
  "gitFlow": { "baseBranch": "develop", "mergeStrategy": "pr" }
}
```

모든 키는 [config-schema.md](docs/refs/config-schema.md)에, 스택 설정은 [stack-config.md](docs/refs/stack-config.md)에, PDF 설정은 [doc-output.md](docs/refs/doc-output.md)에 있습니다.

---

## 10. 자주 묻는 질문·문제 해결

**Q. Figma가 없어도 되나요?**
네. 기획 문서(PDF·Markdown·Notion·Confluence)만으로 정의서와 스펙을 만듭니다. Figma가 있으면 화면 구조를 더 정확하게 읽을 뿐입니다.

**Q. Jira를 안 씁니다.**
`.dt.json`에 `"tracker": "none"`을 넣으세요. 작업 기록 단계는 Jira에 쓰지 않고 정리한 내용을 대화에 Markdown으로 보여 줍니다. `/dt-wrap`에서도 그 단계를 건너뜁니다.

**Q. 작업이 중간에 끊겼어요.**
같은 명령을 다시 실행하세요. `.dt-*` 폴더에 남은 진행 기록을 보고 "이어서 할까요, 처음부터 할까요?"를 묻습니다. 그래서 작업 중에는 `.dt-*` 폴더를 지우지 마세요.

**Q. 스택을 잘못 알아봤어요. (모노레포 등)**
만들어진 `.dt-frontend.json`이나 `.dt-backend.json`의 `paths.src`를 실제 소스 폴더로 고치고 다시 실행하세요.

**Q. Vue·Spring 프로젝트에서도 쓸 수 있나요?**
코드를 만들고 검사하는 기능은 쓸 수 없습니다. 정의서·스펙 작성, Jira 기록, 위키 문서, 한국어 검사처럼 코드를 만들지 않는 기능은 쓸 수 있습니다.

**Q. 검사 보고서에 `Ready to merge: Unknown`이 나와요.**
검사한 소스 파일이 0개라는 뜻입니다. 위반이 없다는 뜻이 아닙니다. 스택 설정의 `paths.src`가 맞는지 확인하세요.

**Q. 팀 규칙과 맞지 않는 검사 규칙이 있어요.**
스택 설정에서 그 규칙을 끌 수 있습니다. 끌 때는 왜 끄는지 결정 기록(`/dt-decision`)을 남겨야 합니다. 그래야 나중에 다른 사람이 이유를 알 수 있습니다.

**Q. 플러그인을 업데이트했더니 "형식이 오래됐다"는 경고가 떠요.**
`/dt-migrate`를 실행하세요. 바꿀 곳을 미리 보여 주고, 확인을 받은 뒤 옮깁니다. 사람이 쓴 내용은 지우지 않습니다.

**Q. "플러그인을 업데이트하라"며 멈췄어요.**
프로젝트 파일이 지금 플러그인보다 새 형식으로 쓰여 있다는 뜻입니다. 다른 팀원이 더 새 버전을 쓰고 있을 가능성이 큽니다. 플러그인을 업데이트하세요.

**Q. Jira나 Confluence 연결이 안 된다고 나와요.**
`/mcp`에서 Atlassian 서버가 연결됐는지, 로그인이 만료되지 않았는지 확인하세요. 연결 방법은 [5. 연동 준비](#5-연동-준비--figmajiraconfluencenotion)에 있습니다.

**Q. 알림 훅을 끄고 싶어요.**
`.dt.json`에서 `hooks` 부분을 지우거나 `"enabled": false`로 바꾸세요.

**Q. 만든 문서가 어색한 한국어로 나와요.**
`/dt-ko <파일>`로 검사하세요. 고칠 문장을 전·후로 보여 주고, 승인한 것만 바꿉니다.

---

## 플러그인 개발에 참여하려면

플러그인 구조, 설계 원칙, 테스트·릴리스 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)에 있습니다. 버전별 바뀐 점은 [CHANGELOG.md](CHANGELOG.md)에 있습니다.

## 라이선스

MIT — [LICENSE](./LICENSE)를 참고하세요.
