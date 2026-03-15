# Output Templates - 생성 문서 구조 정의

## 개요
Step 4에서 Claude API가 생성하는 각 문서의 구조 템플릿.
프롬프트에 이 구조를 포함하여 일관된 문서를 생성한다.

---

## 1. claude.MD (메인 프로젝트 파일)

**토큰 제한: 2,000 토큰 이내**

```markdown
# {프로젝트명}

## Project Summary
{1~3문장 요약}

## Core Features
- {기능 1}: {한 줄 설명}
- {기능 2}: {한 줄 설명}
...

## Tech Stack
- Frontend: {프레임워크}
- Backend: {프레임워크}
- Database: {DB}
- Deploy: {인프라}

## Reference Documents
| 문서 | 경로 | 설명 |
|------|------|------|
| 기능 스펙 | docs/feature-spec.md | ... |
| API 설계 | docs/api-design.md | ... |
...

## Korean Market Specifics
- 인증: {카카오/네이버}
- 결제: {PG사}
- 알림: {카카오 알림톡}

## Commands
- @docs/feature-spec.md - 기능 구현 시
- @docs/api-design.md - API 개발 시
...
```

---

## 2. docs/feature-spec.md

**토큰 제한: 6,000 토큰**

```markdown
# Feature Specification - {프로젝트명}

## 기능 목록 총괄

### 핵심 기능 (Must-Have)
| ID | 기능명 | 설명 | 우선순위 |
|----|--------|------|----------|
| F-001 | {기능명} | {설명} | P0 |
...

### 부가 기능 (Should-Have)
...

### 선택 기능 (Nice-to-Have)
...

## 기능 상세

### F-001: {기능명}
- **설명**: {상세 설명}
- **사용자 스토리**: {사용자}로서 {행동}을 하여 {목적}을 달성한다
- **입력**: {입력 데이터}
- **출력**: {출력 데이터}
- **비즈니스 로직**: {처리 흐름}
- **예외 처리**: {에러 케이스}
- **관련 화면**: {UI 참조}
...
```

---

## 3. docs/api-design.md

**토큰 제한: 5,000 토큰**

```markdown
# API Design - {프로젝트명}

## API 개요
- Base URL: /api/v1
- 인증: Bearer Token (JWT)
- 응답 형식: JSON

## 엔드포인트 목록

### 인증 (Auth)
#### POST /api/v1/auth/login
- 설명: {설명}
- Request Body: { ... }
- Response 200: { ... }
- Response 401: { ... }

### {도메인}
#### GET /api/v1/{리소스}
...
#### POST /api/v1/{리소스}
...

## 에러 코드
| 코드 | 의미 | 설명 |
|------|------|------|
| 400 | Bad Request | 입력값 오류 |
| 401 | Unauthorized | 인증 필요 |
...

## 공통 헤더
...
```

---

## 4. docs/database-schema.md

**토큰 제한: 4,000 토큰**

```markdown
# Database Schema - {프로젝트명}

## DB 선택
- RDBMS: {PostgreSQL / MySQL}
- ORM: {Prisma / Drizzle}
- 캐시: {Redis} (옵션)

## ERD 요약
{Mermaid 다이어그램 또는 텍스트 ERD}

## 테이블 정의

### users
| 컬럼 | 타입 | 필수 | 설명 |
|------|------|------|------|
| id | UUID | PK | 사용자 ID |
| email | VARCHAR(255) | UQ | 이메일 |
| name | VARCHAR(100) | ✅ | 이름 |
| provider | ENUM | ✅ | kakao/naver/google |
| created_at | TIMESTAMP | ✅ | 생성일 |
...

### {테이블명}
...

## 인덱스
...

## 마이그레이션 전략
...
```

---

## 5. docs/ui-menu-tree.md

**토큰 제한: 4,000 토큰**

```markdown
# UI Menu Tree - {프로젝트명}

## 사이트맵
{트리 구조 - docs/ui-menu-tree.md 형식 참조}

## 주요 화면 목록
| ID | 화면명 | 경로 | 설명 |
|----|--------|------|------|
| S-001 | 메인 홈 | / | ... |
| S-002 | 로그인 | /login | ... |
...

## 화면별 구성 요소
### S-001: 메인 홈
- Header: 로고, 네비, 프로필
- Hero: {주요 액션}
- Section 1: {컨텐츠 영역}
...

## 네비게이션 패턴
- GNB: {구성}
- 모바일: 하단 탭 네비게이션
- 브레드크럼: {적용 범위}

## 반응형 전략
- Mobile First
- 브레이크포인트: {sm/md/lg/xl}
```

---

## 6. docs/development-timeline.md

**토큰 제한: 3,000 토큰**

```markdown
# Development Timeline - {프로젝트명}

## 전체 일정
| Phase | 기간 | 목표 | 담당 |
|-------|------|------|------|
...

## Phase별 상세

### Phase 1: {명칭} ({기간})
#### 태스크
- [ ] {태스크 1}
- [ ] {태스크 2}
...
#### 완료 기준
- {조건 1}
...

## 리스크 관리
| 리스크 | 대응 |
|--------|------|
...
```

---

## 7. docs/tech-stack.md

**토큰 제한: 3,000 토큰**

```markdown
# Tech Stack - {프로젝트명}

## 기술 선택 요약
| 구분 | 선택 | 사유 |
|------|------|------|
| Frontend | {프레임워크} | {사유} |
| Backend | {프레임워크} | {사유} |
...

## 프로젝트 폴더 구조
{트리 구조}

## 주요 패키지
| 패키지 | 버전 | 용도 |
|--------|------|------|
...

## 환경 설정
### .env
{환경변수 목록}

### 설치 명령어
{패키지 설치 커맨드}

## 코딩 컨벤션
- {규칙 1}
- {규칙 2}
...
```

---

## 문서 생성 순서

컨텍스트 의존성을 고려한 최적 생성 순서:

```
1. claude.MD          ← overview + research 요약
2. feature-spec.md    ← overview + benchmark + research 전체
3. ui-menu-tree.md    ← feature-spec 요약
4. api-design.md      ← feature-spec 요약
5. database-schema.md ← feature-spec + api-design 요약
6. tech-stack.md      ← overview + feature-spec 요약
7. dev-timeline.md    ← 전체 문서 요약
```

각 문서 생성 시 이전 문서의 **요약(500토큰 이내)**만 컨텍스트로 전달.
