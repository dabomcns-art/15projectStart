# Tech Stack Detail

## 프레임워크 & 런타임

| 구분 | 선택 | 버전 | 사유 |
|------|------|------|------|
| Framework | Next.js | 14.x | App Router, API Routes, 서버 컴포넌트 |
| Language | TypeScript | 5.x | 타입 안정성, 문서 생성 로직 복잡도 관리 |
| Runtime | Node.js | 20 LTS | Vercel 호환, 안정성 |
| Package Manager | pnpm | 8.x | 빠른 설치, 디스크 효율 |

## Frontend

| 구분 | 선택 | 사유 |
|------|------|------|
| 스타일링 | Tailwind CSS 3.x | 빠른 프로토타이핑, 반응형 |
| UI 컴포넌트 | shadcn/ui | 커스터마이징 자유, 접근성 내장 |
| 상태 관리 | Zustand | 경량, 스텝 간 데이터 공유 |
| 폼 관리 | React Hook Form + Zod | 유효성 검사, 타입 안전 |
| 마크다운 렌더링 | react-markdown + remark-gfm | 문서 미리보기 |
| 코드 하이라이팅 | Shiki | 생성 문서 내 코드 블록 |
| 아이콘 | Lucide React | shadcn/ui 호환 |
| 애니메이션 | Framer Motion | 스텝 전환, 로딩 |
| 토스트/알림 | Sonner | 경량, 미려한 UI |

## Backend / API

| 구분 | 선택 | 사유 |
|------|------|------|
| API | Next.js Route Handlers | 서버리스, 프론트엔드 통합 |
| AI SDK | Vercel AI SDK | 스트리밍 응답, 멀티 프로바이더 |
| 파일 처리 | JSZip | 클라이언트 측 zip 생성 |
| HTTP Client | ky | 경량, 재시도 내장 |
| 유효성 검사 | Zod | API 요청/응답 스키마 |

## 인프라 & 배포

| 구분 | 선택 | 사유 |
|------|------|------|
| 호스팅 | Vercel | Next.js 최적화, 무료 티어 |
| 파일 저장 | Vercel Blob | 임시 파일 저장 (24시간 TTL) |
| 환경변수 | Vercel Environment | API 키 관리 |
| 도메인 | 커스텀 도메인 (옵션) | - |
| 모니터링 | Vercel Analytics | 기본 제공 |

## 프로젝트 폴더 구조
```
devplan-generator/
├── app/
│   ├── layout.tsx                 # 루트 레이아웃
│   ├── page.tsx                   # 랜딩 페이지
│   ├── generator/
│   │   ├── layout.tsx             # 생성기 레이아웃 (스텝 네비게이션)
│   │   ├── page.tsx               # Step 1: 프로젝트 개요
│   │   ├── benchmark/
│   │   │   └── page.tsx           # Step 2: 벤치마킹 입력
│   │   ├── research/
│   │   │   └── page.tsx           # Step 3: 업계 조사
│   │   ├── documents/
│   │   │   └── page.tsx           # Step 4: 문서 생성
│   │   ├── design/
│   │   │   └── page.tsx           # Step 5: 디자인 생성
│   │   └── export/
│   │       └── page.tsx           # Step 6: 내보내기
│   └── api/
│       ├── research/
│       │   └── route.ts           # Perplexity API 프록시
│       ├── generate-docs/
│       │   └── route.ts           # Claude API 문서 생성
│       ├── generate-design/
│       │   └── route.ts           # Stitch API 디자인 생성
│       └── export/
│           └── route.ts           # zip 파일 생성
├── components/
│   ├── ui/                        # shadcn/ui 컴포넌트
│   ├── steps/                     # 스텝별 폼 컴포넌트
│   │   ├── project-overview-form.tsx
│   │   ├── benchmark-form.tsx
│   │   ├── research-viewer.tsx
│   │   ├── document-generator.tsx
│   │   ├── design-preview.tsx
│   │   └── export-panel.tsx
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── step-navigation.tsx
│   │   └── footer.tsx
│   └── shared/
│       ├── markdown-preview.tsx
│       ├── loading-skeleton.tsx
│       └── file-tree.tsx
├── lib/
│   ├── api/
│   │   ├── perplexity.ts          # Perplexity API 클라이언트
│   │   ├── claude.ts              # Claude API 클라이언트
│   │   └── stitch.ts              # Stitch API 클라이언트
│   ├── prompts/
│   │   ├── research-queries.ts    # 조사 쿼리 생성
│   │   ├── doc-prompts.ts         # 문서 생성 프롬프트
│   │   └── design-prompts.ts      # 디자인 프롬프트
│   ├── store/
│   │   └── generator-store.ts     # Zustand 스토어
│   ├── types/
│   │   └── index.ts               # 전체 타입 정의
│   ├── utils/
│   │   ├── zip.ts                 # zip 생성 유틸
│   │   └── markdown.ts            # 마크다운 유틸
│   └── validators/
│       └── schemas.ts             # Zod 스키마
├── public/
│   └── templates/                 # 빠른 시작 템플릿 JSON
├── .env.local                     # 환경변수
├── tailwind.config.ts
├── tsconfig.json
├── next.config.js
└── package.json
```

## 주요 패키지 설치 명령어
```bash
pnpm create next-app devplan-generator --typescript --tailwind --app --src-dir=false

cd devplan-generator

# UI
pnpm add @radix-ui/react-dialog @radix-ui/react-select @radix-ui/react-checkbox
pnpm add class-variance-authority clsx tailwind-merge
pnpm add lucide-react framer-motion sonner

# 상태 & 폼
pnpm add zustand react-hook-form @hookform/resolvers zod

# AI & API
pnpm add ai @ai-sdk/anthropic ky

# 마크다운 & 파일
pnpm add react-markdown remark-gfm shiki jszip file-saver

# 개발
pnpm add -D @types/file-saver
```
