# 다시찾음 공통 개발 컨벤션

본 문서는 `FE`, `BE`, `AI`, `DATA` 저장소에 공통으로 적용합니다.

## 1. 작업 흐름

```text
Issue 생성
    ↓
develop 최신화
    ↓
feat/{이슈번호}-{작업내용} 브랜치 생성
    ↓
개발 및 테스트
    ↓
Commit 및 Push
    ↓
develop 대상 Pull Request 생성
    ↓
Code Review 및 Squash and Merge
    ↓
작업 브랜치 삭제
```

모든 작업은 Issue를 먼저 생성한 뒤 시작합니다.

## 2. Issue 규칙

Issue는 작업 유형에 맞는 템플릿을 사용합니다.

| 유형 | 용도 | 제목 예시 |
|---|---|---|
| `FEAT` | 새로운 기능 구현 | `[FEAT] 로그인 기능 구현` |
| `BUG` | 버그 수정 | `[BUG] 이메일 인증 실패 수정` |
| `REFACTOR` | 기능 변경 없는 구조 개선 | `[REFACTOR] 인증 서비스 로직 분리` |

- Issue 제목에는 Issue 번호를 작성하지 않습니다.
- 작업 목적, 세부 내용, 완료 조건을 명확하게 작성합니다.
- 작업을 시작할 팀원을 Assignee로 지정합니다.
- API, DB Schema, AI Input/Output 등 협의가 필요한 변경은 Issue에서 먼저 공유합니다.

## 3. Branch 규칙

### Git Flow란?

Git Flow는 브랜치별로 역할을 나누어 여러 팀원이 안전하게 함께 개발하기 위한 작업 방식입니다.

다시찾음은 초보자도 쉽게 사용할 수 있도록 `main`, `develop`, `feat/*`만 사용하는 간소화된 Git Flow를 적용합니다.

```text
main
  ↑
develop
  ↑
feat/*
```

- `main`: 배포와 최종 제출에 사용하는 안정된 코드만 보관합니다.
- `develop`: 각 팀원이 완성한 기능을 합치고 함께 테스트합니다.
- `feat/*`: 개인이 Issue 단위로 코드를 작성하는 실제 작업 공간입니다.

예를 들어 로그인 기능을 만든다면 `develop`에서 `feat/12-login` 브랜치를 생성해 작업합니다. 작업이 완료되면 Pull Request와 코드 리뷰를 거쳐 `develop`에 합칩니다. 여러 기능이 `develop`에서 함께 검증되면 `main`으로 합쳐 배포합니다.

`main`과 `develop`에는 직접 Push하지 않습니다.

브랜치 이름은 다음 형식을 사용합니다.

```text
feat/{이슈번호}-{작업내용}
```

예시:

```text
feat/12-login
feat/18-search-card
feat/24-candidate-list
```

- Issue 번호에는 `#`을 넣지 않습니다.
- 작업 내용은 영문 소문자와 하이픈을 사용합니다.
- 새 브랜치는 항상 최신 `develop`에서 생성합니다.
- 기존 `feat/*` 브랜치에서 다른 작업 브랜치를 생성하지 않습니다.

```bash
git checkout develop
git pull origin develop
git checkout -b feat/12-login
```

## 4. Commit Convention

커밋 메시지는 `type: 작업 내용` 형식을 사용합니다.

| Type | 설명 |
|---|---|
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `refactor` | 기능 변경 없는 코드 개선 |
| `chore` | 문서, 테스트, 설정, 의존성 등 기타 작업 |

```text
feat: 로그인 API 구현
fix: 후보 적합도 계산 오류 수정
refactor: 수색카드 서비스 로직 분리
chore: API 명세 수정
```

하나의 커밋에는 하나의 의미 있는 작업만 포함합니다.
어떤 Type인지 헷갈린다면 다음 기준으로 판단합니다.

1. 사용자가 새로운 기능을 사용할 수 있나요? → `feat`
2. 잘못 동작하는 기능을 고치나요? → `fix`
3. 동작은 같지만 코드 구조만 개선하나요? → `refactor`
4. 그 외의 문서·테스트·설정 작업인가요? → `chore`

## 5. Pull Request 규칙

PR 제목은 `[TYPE] 작업 내용` 형식을 사용합니다.

```text
[FEAT] 로그인 기능 구현
[BUG] 이메일 인증 실패 수정
[REFACTOR] 인증 서비스 로직 분리
[CHORE] CI 설정 추가
```

- PR 제목에는 Issue 번호를 작성하지 않습니다.
- 관련 Issue는 PR 본문에 `Closes #12`로 연결합니다.
- PR 대상 브랜치는 `develop`입니다.
- PR 본문에 작업 내용, Issue 번호, 리뷰 요청 사항, 참고 사항을 작성합니다.
- `FE`와 `BE`를 혼자 개발하는 경우에는 GitHub Copilot 또는 다른 AI 코드 리뷰를 최소 1회 요청합니다.
- AI 리뷰 의견은 자동으로 정답 처리하지 않고, 작성자가 코드와 테스트를 확인한 뒤 반영 여부를 판단합니다.
- 새 커밋을 Push한 후에는 필요하면 AI 재리뷰를 요청합니다.
- API, DB Schema, 인증·보안, AI Input/Output, 배포 설정 변경은 가능하면 관련 팀원에게도 확인을 요청합니다.
- `feat/* → develop`은 Squash and Merge를 기본으로 합니다.
- Merge 후 작업 브랜치를 삭제합니다.

### GitHub Copilot 리뷰 요청

PR 오른쪽의 `Reviewers`에서 `Copilot`을 선택하여 리뷰를 요청합니다. 자동 리뷰를 사용하는 저장소는 새 Push도 다시 확인하도록 `Review new pushes`를 활성화합니다.

## 6. 변경 전 공유 필수 항목

- API Request/Response
- DB Schema
- AI API Input/Output
- 환경변수 구조
- 경찰청 API 연동 구조
- 배포 및 CI/CD 설정

위 항목은 임의로 변경하지 않고 팀원과 먼저 공유합니다.

## 7. 금지 사항

- `main`, `develop` 직접 Push
- Force Push
- 다른 팀원의 브랜치 임의 삭제
- 다른 팀원의 작업 임의 수정
- Merge된 Commit 강제 수정
- 민감 정보 커밋

## 8. Secret 관리

API Key, DB Password, JWT Secret, AWS Key 등은 코드에 하드코딩하거나 Git에 커밋하지 않습니다.

`.env`, `application-secret.yml` 등 실제 인증 정보가 담긴 파일은 `.gitignore`에 추가합니다.
