# Feature Specification - DevPlan Generator

## Step 1: 프로젝트 개요 입력

### 입력 필드
| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| project_name | text | ✅ | 프로젝트명 (영문+한글, 2~50자) |
| project_purpose | textarea | ✅ | 프로젝트 목적 및 배경 (50~500자) |
| target_users | multi-select + text | ✅ | 타겟 사용자군 (일반, B2B, 내부용 등) |
| core_features | textarea | ✅ | 핵심 기능 요약 (3~10개 항목) |
| platform | checkbox | ✅ | 웹, 모바일(iOS/Android), 데스크톱, API |
| tech_preference | select | ❌ | 선호 기술 스택 (자동 추천 가능) |
| budget_scale | select | ❌ | 프로젝트 규모 (MVP/중소/대규모) |
| timeline | select | ❌ | 목표 기간 (1개월/3개월/6개월/1년) |

### 비즈니스 로직
- 입력값 실시간 유효성 검사
- 자동 저장 (localStorage)
- AI 보조 입력: 프로젝트명 입력 시 관련 키워드 자동 제안
- "빠른 시작" 템플릿 제공 (쇼핑몰, SaaS, 커뮤니티 등)

### 출력
- `project_overview` 객체 → Step 2로 전달

---

## Step 2: 벤치마킹/클론 타겟 입력

### 입력 필드
| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| benchmark_type | radio | ✅ | 벤치마킹 / 클론 / 참고만 |
| target_services | array | ✅ | 대상 서비스 목록 (1~5개) |
| ├─ service_name | text | ✅ | 서비스명 |
| ├─ service_url | url | ❌ | 서비스 URL |
| └─ analysis_scope | multi-select | ✅ | 분석 범위 (UI/기능/비즈니스모델/기술) |
| differentiation | textarea | ❌ | 차별화 포인트 |
| exclude_features | textarea | ❌ | 제외할 기능 |

### 비즈니스 로직
- URL 입력 시 Open Graph 메타데이터 자동 추출 (서비스명, 설명, 로고)
- 인기 서비스 프리셋 제공 (배민, 토스, 당근마켓, 노션 등)
- 벤치마킹 유형별 분석 깊이 자동 조절
  - 클론: 전체 기능 1:1 분석
  - 벤치마킹: 핵심 기능 + 차별화 분석
  - 참고만: UI/UX 패턴 분석 위주

### 출력
- `benchmark_targets` 객체 → Step 3로 전달

---

## Step 3: 업계 조사 (Perplexity API)

### 자동 생성 조사 쿼리
Step 1, 2 입력값을 기반으로 다음 조사 항목 자동 생성:

1. **시장 규모 및 트렌드**
   - "{프로젝트 도메인} 한국 시장 규모 2024-2025"
   - "{프로젝트 도메인} 글로벌 트렌드"

2. **경쟁사 분석**
   - "{벤치마킹 대상} 주요 기능 목록"
   - "{벤치마킹 대상} 기술 스택 분석"
   - "{벤치마킹 대상} 사용자 리뷰 장단점"

3. **한국 시장 특성**
   - "{프로젝트 도메인} 한국 사용자 선호 특성"
   - "한국 {프로젝트 도메인} 법규 및 규제"

4. **기술 트렌드**
   - "{프로젝트 도메인} 최신 기술 스택 추천"

### 비즈니스 로직
- Perplexity API 호출 (sonar-pro 모델)
- 병렬 쿼리 실행 (최대 5개 동시)
- 조사 결과 구조화 및 요약
- 사용자 검토/수정 UI 제공 (조사 결과 편집 가능)
- 추가 조사 쿼리 직접 입력 가능

### 출력
- `research_report` 객체 → Step 4로 전달
- 조사 보고서 미리보기 (마크다운 렌더링)

---

## Step 4: 개발 계획 문서 생성 (Claude API)

### 생성 문서 목록
Claude API (claude-sonnet-4-20250514)를 사용하여 다음 문서 자동 생성:

| 문서 | 파일명 | 설명 |
|------|--------|------|
| 메인 프로젝트 파일 | `claude.MD` | 프로젝트 요약 + 참조 문서 인덱스 |
| 기능 상세 스펙 | `docs/feature-spec.md` | 전체 기능 목록, 입출력 정의 |
| API 설계 | `docs/api-design.md` | REST API 엔드포인트 정의 |
| DB 스키마 | `docs/database-schema.md` | ERD, 테이블 정의 |
| UI 메뉴 트리 | `docs/ui-menu-tree.md` | 화면 구조, 네비게이션 |
| 개발 일정 | `docs/development-timeline.md` | 스프린트 계획 |
| 기술 스택 | `docs/tech-stack.md` | 패키지, 환경 설정 |

### 비즈니스 로직
- 컨텍스트 길이 관리: claude.MD는 2,000 토큰 이내
- 각 분리 문서는 개별 API 호출로 생성 (컨텍스트 분산)
- 한국형 특성 자동 반영:
  - 네이버/카카오 로그인 연동
  - 한국어 NLP 처리
  - KG이니시스/토스페이먼츠 결제
  - 한국 호스팅/CDN 최적화
- 스트리밍 응답으로 실시간 생성 과정 표시
- 문서별 수정/재생성 가능

### 출력
- 7개 마크다운 파일 → Step 5로 전달

---

## Step 5: 디자인 생성 (Google Stitch API)

### 입력
- Step 4에서 생성된 문서 파일 업로드
- 디자인 요청 프롬프트 자동 생성:
  - 반응형 웹 디자인
  - 한국어 UI 기준
  - 모바일 퍼스트

### 비즈니스 로직
- Stitch API (stitch.withgoogle.com) 호출
- 문서 기반 디자인 자동 생성
- 생성된 디자인 미리보기
- 디자인 수정 요청 (프롬프트 재입력)

### 출력
- 디자인 파일 (Figma/이미지 포맷)
- 디자인 시스템 토큰

---

## Step 6: 프로젝트 폴더 저장

### 산출물 구조
```
{project_name}/
├── claude.MD
├── docs/
│   ├── feature-spec.md
│   ├── api-design.md
│   ├── database-schema.md
│   ├── ui-menu-tree.md
│   ├── development-timeline.md
│   └── tech-stack.md
├── research/
│   └── industry-report.md
├── design/
│   ├── wireframes/
│   └── design-tokens.json
└── README.md
```

### 비즈니스 로직
- zip 파일 자동 생성 및 다운로드
- 개별 파일 다운로드 옵션
- GitHub 리포지토리 자동 생성 (옵션, GitHub API 연동)
- 히스토리 관리 (이전 생성 프로젝트 목록)
