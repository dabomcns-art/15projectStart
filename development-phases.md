# Development Phases - DevPlan Generator

## 전체 일정 개요

| Phase | 기간 | 목표 |
|-------|------|------|
| Phase 0 | 1주 | 환경 설정, 프로젝트 초기화 |
| Phase 1 | 2주 | 핵심 UI + Step 1~2 (입력 폼) |
| Phase 2 | 2주 | Perplexity API 연동 (Step 3) |
| Phase 3 | 3주 | Claude API 문서 생성 (Step 4) - 핵심 |
| Phase 4 | 1주 | Stitch API 디자인 (Step 5) |
| Phase 5 | 1주 | 내보내기 + 마무리 (Step 6) |
| Phase 6 | 1주 | 테스트, 배포, 최적화 |
| **총** | **~11주** | **MVP 완성** |

---

## Phase 0: 프로젝트 초기화 (Week 1)

### 태스크
- [ ] Next.js 14 프로젝트 생성 (App Router, TypeScript)
- [ ] Tailwind CSS + shadcn/ui 설정
- [ ] 폴더 구조 생성 (`docs/tech-stack.md` 참조)
- [ ] Zustand 스토어 기본 구조 설정
- [ ] 환경변수 설정 (.env.local)
- [ ] Vercel 프로젝트 연결 + 자동 배포 설정
- [ ] ESLint + Prettier 설정
- [ ] 공통 레이아웃 (Header, Footer, Step Navigation)

### 완료 기준
- `pnpm dev`로 로컬 실행, 기본 레이아웃 렌더링
- Vercel에 빈 프로젝트 배포 성공

---

## Phase 1: 입력 폼 UI (Week 2~3)

### 태스크

#### Step 1 - 프로젝트 개요 폼
- [ ] `ProjectOverviewForm` 컴포넌트
- [ ] React Hook Form + Zod 유효성 검사 연결
- [ ] 빠른 시작 템플릿 기능
- [ ] 핵심 기능 동적 리스트 (추가/삭제/정렬)
- [ ] 자동 저장 (localStorage, 디바운스 1초)
- [ ] 폼 완료 상태에 따른 [다음] 버튼 활성화

#### Step 2 - 벤치마킹 폼
- [ ] `BenchmarkForm` 컴포넌트
- [ ] 벤치마킹 유형 라디오 선택
- [ ] 서비스 카드 동적 추가/삭제 (1~5개)
- [ ] URL 입력 시 OG 메타 추출 API Route
- [ ] 인기 서비스 프리셋 그리드
- [ ] 분석 범위 체크박스

#### 공통
- [ ] Step Navigation 상태 관리 (완료/현재/미완료)
- [ ] 스텝 간 데이터 전달 (Zustand)
- [ ] 반응형 레이아웃 (모바일/태블릿/데스크톱)
- [ ] 로딩/에러 상태 UI

### 완료 기준
- Step 1, 2 폼 입력 → 데이터가 Zustand 스토어에 저장
- 페이지 새로고침 후에도 데이터 유지
- 모바일에서 정상 동작

---

## Phase 2: Perplexity API 연동 (Week 4~5)

### 태스크
- [ ] `/api/research` API Route 구현
- [ ] Perplexity API 클라이언트 (`lib/api/perplexity.ts`)
- [ ] 조사 쿼리 자동 생성 로직 (`lib/prompts/research-queries.ts`)
- [ ] SSE 스트리밍 응답 구현
- [ ] `ResearchViewer` 컴포넌트
  - [ ] 쿼리별 진행 상태 표시
  - [ ] 결과 탭 UI (시장/경쟁사/한국/기술)
  - [ ] 마크다운 렌더링
  - [ ] 출처 링크 표시
- [ ] 결과 편집 기능 (인라인 에디터)
- [ ] 추가 조사 쿼리 입력
- [ ] 에러 핸들링 (Rate Limit, Timeout)
- [ ] 조사 결과 localStorage 캐싱

### 완료 기준
- Step 1~2 입력 기반으로 자동 조사 실행
- 실시간 진행 상태 표시
- 조사 결과 탭별 마크다운 렌더링

---

## Phase 3: Claude API 문서 생성 (Week 6~8) ⭐ 핵심

### 태스크

#### API 연동
- [ ] `/api/generate-docs` API Route 구현
- [ ] Claude API 클라이언트 (`lib/api/claude.ts`)
- [ ] Vercel AI SDK 스트리밍 설정
- [ ] 문서별 프롬프트 설계 (`lib/prompts/doc-prompts.ts`)
  - [ ] claude.MD 프롬프트 (2K 토큰 제한)
  - [ ] feature-spec.md 프롬프트
  - [ ] api-design.md 프롬프트
  - [ ] database-schema.md 프롬프트
  - [ ] ui-menu-tree.md 프롬프트
  - [ ] development-timeline.md 프롬프트
  - [ ] tech-stack.md 프롬프트
- [ ] 컨텍스트 관리 전략 구현 (문서 간 요약 전달)

#### UI
- [ ] `DocumentGenerator` 컴포넌트
  - [ ] 문서 목록 사이드바 (상태 표시)
  - [ ] 마크다운 미리보기 (실시간 스트리밍)
  - [ ] 타이핑 효과 애니메이션
  - [ ] 토큰 사용량 표시
- [ ] 문서 편집 패널
  - [ ] 마크다운 에디터 (코드미러 or textarea)
  - [ ] 개별 문서 재생성
  - [ ] 추가 지시사항 입력

#### 한국형 특성 반영
- [ ] 프롬프트에 한국 시장 특성 자동 포함
- [ ] 네이버/카카오 로그인 연동 제안
- [ ] 한국 결제 시스템 반영
- [ ] 한국 법규/규제 사항 포함

### 완료 기준
- 7개 문서 순차 생성 완료
- 실시간 스트리밍으로 생성 과정 표시
- 개별 문서 편집/재생성 가능
- 한국형 특성이 문서에 자연스럽게 반영

---

## Phase 4: Stitch API 디자인 (Week 9)

### 태스크
- [ ] `/api/generate-design` API Route 구현
- [ ] Stitch API 클라이언트 (`lib/api/stitch.ts`)
- [ ] 디자인 프롬프트 자동 생성
- [ ] `DesignPreview` 컴포넌트
  - [ ] 디바이스 전환 프리뷰
  - [ ] 스타일 프리셋 선택
  - [ ] 수정 요청 채팅
- [ ] Fallback: Stitch API 미사용 시 Claude로 HTML 와이어프레임 생성

### 완료 기준
- 문서 기반 디자인 자동 생성
- 디자인 미리보기 및 수정 요청

---

## Phase 5: 내보내기 (Week 10)

### 태스크
- [ ] `ExportPanel` 컴포넌트
- [ ] 파일 트리 뷰 (클릭 시 미리보기)
- [ ] JSZip으로 ZIP 파일 생성
- [ ] README.md 자동 생성
- [ ] 개별 파일 다운로드
- [ ] 프로젝트 히스토리 페이지 (/history)
- [ ] 프로젝트 요약 통계 카드

### 완료 기준
- ZIP 다운로드 정상 동작
- 파일 트리에서 개별 파일 미리보기/다운로드

---

## Phase 6: 테스트 & 배포 (Week 11)

### 태스크
- [ ] 전체 플로우 E2E 테스트 (수동)
- [ ] API 에러 핸들링 점검
- [ ] 반응형 레이아웃 점검 (Chrome DevTools)
- [ ] Lighthouse 성능 점검 (목표: 90+)
- [ ] SEO 메타 태그 설정
- [ ] Vercel 프로덕션 배포
- [ ] 커스텀 도메인 연결 (옵션)
- [ ] README.md 작성

### 완료 기준
- Vercel 프로덕션 배포 완료
- 전체 6스텝 플로우 정상 동작
- 모바일/데스크톱 반응형 정상

---

## 리스크 & 대응

| 리스크 | 가능성 | 영향 | 대응 |
|--------|--------|------|------|
| Stitch API 베타 불안정 | 높음 | 중 | Claude HTML 와이어프레임 fallback |
| Perplexity API Rate Limit | 중 | 중 | 큐 시스템 + 캐싱 |
| 문서 품질 불일치 | 중 | 높 | 프롬프트 반복 개선, 사용자 편집 |
| 컨텍스트 초과 | 낮 | 높 | 문서별 독립 생성, 요약 전달 |
