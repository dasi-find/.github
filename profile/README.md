# 🔎 다시찾음

> AI 기반 분실물 매칭 서비스

사용자가 잃어버린 물건의 사진과 특징을 등록하면  
경찰청에 등록되는 습득물 데이터와 AI로 지속적으로 비교하여  
현재까지 가장 유사한 습득물 후보를 알려주는 서비스입니다.

---

## 🏆 성남 X KAIST AI 경진대회

다시찾음은 분실물 탐색 과정에서 사용자가 직접 수많은 습득물을 검색하고 비교해야 하는 불편을 줄이기 위한 AI 기반 서비스입니다.

단순히 분실물 목록을 검색하는 것이 아니라,

`사용자 수색카드 등록 → 경찰청 습득물 데이터 수집 → AI 유사도 분석 → 가장 유사한 후보 추천 → 사용자 알림`

의 흐름으로 동작합니다.

---

## ✨ 주요 기능

- 이메일 기반 회원가입 및 로그인
- 잃어버린 물건 수색카드 등록
- 사진 및 자연어 설명 기반 AI 분석
- 경찰청 습득물 데이터 자동 수집
- 이미지 / 텍스트 / 속성 기반 유사도 매칭
- 가장 유사한 습득물 후보 추천
- 새로운 1순위 후보 알림
- 후보 상세 및 추천 근거 확인
- 수색카드 상태 관리
- 사용자 피드백 기반 후보 제외
- 수색 종료 및 결과 관리

---

## 📦 Repositories

| Repository | Description |
|---|---|
| `frontend` | 다시찾음 사용자 웹 서비스 |
| `backend` | Spring Boot 기반 API 서버 |
| `ai` | 분실물 분석 및 AI 매칭 서버 |
| `data` | 경찰청 습득물 API 데이터 수집 및 전처리 |

---

## 🏗 Architecture

```text
User
  ↓
Frontend
  ↓
Spring Boot Backend
  ↓
MySQL
  ↘
   AI Server
      ↓
Image / Text Embedding
      ↓
Similarity Matching
      ↓
Candidate Ranking


Police Lost Item API
  ↓
Data Collector
  ↓
Preprocessing
  ↓
Database
🛠 Tech Stack
Frontend
- React
- TypeScript
Backend
- Java
- Spring Boot
- MySQL
AI
- Python
- FastAPI
- Image Embedding
- Text Embedding
- Similarity Matching
- Candidate Ranking
Data
- Python
- 경찰청 습득물 Open API
- Data Preprocessing
Infra
- Docker
- AWS
- GitHub Actions
🌿 Git Flow
모든 Repository는 동일한 Git Flow 규칙을 사용합니다.
main
  ↑
develop
  ↑
feature/*
기본 개발 흐름은 다음과 같습니다.
feature/*
   ↓
develop
   ↓
main
🌳 Branch 역할
main
실제 배포 및 최종 제출 가능한 안정적인 버전을 관리합니다.
- 직접 Push 금지
- develop 브랜치에서 Pull Request를 통해서만 Merge
- 테스트 및 검증이 완료된 코드만 반영
- 배포 가능한 상태 유지
develop
개발이 완료된 기능들이 통합되는 브랜치입니다.
- 기본 개발 브랜치
- 직접 Push 금지
- feature/* 브랜치에서 Pull Request를 통해 Merge
- 통합 테스트 진행
- 기능 간 연동 확인
feature/*
각 기능을 개발하는 브랜치입니다.
브랜치명은 아래 형식을 사용합니다.
feature/{part}-{feature-name}
예시:
feature/fe-login
feature/fe-search-card
feature/fe-candidate-list

feature/be-auth
feature/be-search-card
feature/be-notification

feature/ai-image-embedding
feature/ai-text-matching
feature/ai-candidate-ranking

feature/data-police-api
feature/data-preprocessing
🌱 Branch 생성 규칙
모든 기능 개발은 최신 develop 브랜치를 기준으로 시작합니다.
git checkout develop
git pull origin develop
git checkout -b feature/be-auth
기능 개발이 완료되면:
git add .
git commit -m "feat: 로그인 API 구현"
git push origin feature/be-auth
이후 GitHub에서 develop 브랜치로 Pull Request를 생성합니다.
✍️ Commit Convention
커밋 메시지는 아래 형식을 사용합니다.
type: 작업 내용
예시:
feat: 로그인 API 구현
fix: 후보 적합도 계산 오류 수정
refactor: 수색카드 서비스 로직 분리
docs: README 업데이트
test: 로그인 서비스 테스트 추가
style: 코드 포맷 수정
chore: 의존성 버전 업데이트
Commit Type
Type	Description
feat	새로운 기능 추가
fix	버그 수정
refactor	기능 변화 없는 코드 구조 개선
docs	문서 수정
test	테스트 코드 추가 및 수정
style	코드 포맷, 들여쓰기 등
chore	설정, 패키지, 환경 관련 수정
build	빌드 관련 수정
ci	CI/CD 관련 수정


✅ Commit 규칙
1. 하나의 Commit에는 하나의 작업만 포함합니다.
❌ Bad
feat: 로그인 구현하고 회원가입 수정하고 README 수정
✅ Good
feat: 로그인 API 구현
feat: 회원가입 API 구현
docs: API 명세 수정
2. 의미 없는 Commit 메시지는 사용하지 않습니다.
❌ Bad
수정
update
fix
123
asdf
✅ Good
fix: 이메일 인증번호 검증 오류 수정
3. 의미 있는 작업 단위로 Commit합니다.
너무 작은 단위로 Commit하지 않고,
하나의 기능 또는 의미 있는 수정이 완료됐을 때 Commit합니다.
🚀 Push 규칙
모든 기능 개발은 feature/* 브랜치에서 진행합니다.
git checkout develop
git pull origin develop
git checkout -b feature/be-search-card
작업 후:
git add .
git commit -m "feat: 수색카드 등록 API 구현"
git push origin feature/be-search-card
직접 Push 금지 브랜치
아래 브랜치에는 직접 Push하지 않습니다.
main
develop
반드시 Pull Request를 통해 Merge합니다.
🔀 Pull Request 규칙
Merge 방향
feature/*
    ↓
develop
    ↓
main
Feature 개발 완료 시
feature/be-auth
        ↓
     develop
Pull Request를 생성합니다.
배포 및 최종 제출 시
develop
   ↓
 main
서비스가 안정화되고 테스트가 완료된 경우에만 main으로 Pull Request를 생성합니다.
📋 Pull Request 제목
Commit Convention과 동일한 형식을 사용합니다.
feat: 로그인 기능 구현
fix: AI 후보 매칭 오류 수정
refactor: 수색카드 서비스 구조 개선
📝 Pull Request 내용
PR에는 최소 아래 내용을 작성합니다.
## 📌 작업 내용

- 로그인 API 구현
- JWT Access Token 발급
- 로그인 예외 처리

## 🔍 주요 변경사항

- AuthController 추가
- AuthService 추가
- JWT Provider 추가

## ✅ 테스트

- 정상 로그인 테스트
- 잘못된 비밀번호 테스트
- 존재하지 않는 이메일 테스트

## 📎 참고

관련 Issue: #12
👀 Code Review
모든 Pull Request는 최소 1명의 팀원이 확인한 후 Merge합니다.
리뷰 시 아래 내용을 확인합니다.
- 기능이 정상적으로 동작하는가
- 불필요한 코드가 없는가
- 변수명과 함수명이 이해하기 쉬운가
- 다른 기능에 영향을 주지 않는가
- API 변경사항이 공유되었는가
- DB Schema 변경사항이 공유되었는가
- AI Input / Output 변경사항이 공유되었는가
🔧 Merge 규칙
feature/* → develop Merge는 기본적으로 다음 방식을 사용합니다.
Squash and Merge
여러 개의 작은 Commit을 하나의 기능 단위 Commit으로 정리해
Git History를 깔끔하게 유지합니다.
예시:
feat: 로그인 기능 구현
feat: 수색카드 등록 기능 구현
fix: AI 후보 매칭 오류 수정
🗑 Branch 삭제
Pull Request가 Merge되면 사용이 끝난 Feature Branch는 삭제합니다.
Local Branch 삭제:
git branch -d feature/be-auth
Remote Branch도 GitHub에서 삭제합니다.
⚠️ 작업 시작 전 필수
작업을 시작하기 전에 항상 최신 develop을 반영합니다.
git checkout develop
git pull origin develop
이후 새로운 Feature Branch를 생성합니다.
git checkout -b feature/be-search-card
기존 Feature Branch에서 새로운 Feature Branch를 생성하지 않습니다.
❌ Bad
feature/be-auth
      ↓
feature/be-search-card
✅ Good
develop
   ↓
feature/be-auth

develop
   ↓
feature/be-search-card
🔥 Conflict 발생 시
다른 팀원의 코드가 먼저 develop에 Merge되었다면 먼저 최신 develop을 반영합니다.
git checkout develop
git pull origin develop

git checkout feature/be-auth
git merge develop
Conflict를 해결한 뒤:
git add .
git commit -m "chore: develop 브랜치 병합 충돌 해결"
git push origin feature/be-auth
🚨 금지 사항
아래 작업은 팀원과 공유 없이 진행하지 않습니다.
- main 직접 Push
- develop 직접 Push
- Force Push
- 다른 사람 Branch 삭제
- 다른 사람의 작업을 임의로 수정
- 이미 Merge된 Commit 강제 수정
- API Request / Response 구조 임의 변경
- DB Schema 임의 변경
- AI Input / Output 형식 임의 변경
- 배포 설정 임의 변경
반드시 공유해야 하는 변경사항
아래 내용이 변경되는 경우 팀원에게 먼저 공유합니다.
API Request / Response

DB Schema

AI API Input / Output

환경변수

외부 API 구조

배포 설정
🔐 Environment Variables
API Key, DB 비밀번호 등 민감정보는 GitHub에 Commit하지 않습니다.
예시:
.env
application-secret.yml
serviceAccountKey.json
위 파일들은 반드시 .gitignore에 추가합니다.
환경변수 예시:
POLICE_API_KEY=
DB_PASSWORD=
JWT_SECRET=
AWS_ACCESS_KEY=
AWS_SECRET_KEY=
실제 Key 값은 각자의 로컬 환경 또는 배포 환경에서 관리합니다.
📌 개발 흐름 요약
1. Issue 생성
      ↓
2. develop 최신화
      ↓
3. feature 브랜치 생성
      ↓
4. 기능 개발
      ↓
5. Commit
      ↓
6. Push
      ↓
7. Pull Request
      ↓
8. Code Review
      ↓
9. Squash and Merge → develop
      ↓
10. Feature Branch 삭제
