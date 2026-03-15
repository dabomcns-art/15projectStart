# Data Schema - DevPlan Generator

## 상태 관리 구조 (Zustand Store)

> 서버 DB 없이 클라이언트 상태 + localStorage로 운영.
> 모든 데이터는 브라우저에 저장되며 서버에 전송되지 않음 (API 키 제외).

## 메인 스토어 타입 정의

```typescript
// lib/types/index.ts

// ─── Step 1: 프로젝트 개요 ───
interface ProjectOverview {
  project_name: string;
  project_purpose: string;
  target_users: TargetUser[];
  core_features: CoreFeature[];
  platform: Platform[];
  tech_preference?: string;
  budget_scale: 'mvp' | 'medium' | 'large';
  timeline: '1month' | '3months' | '6months' | '1year';
}

type Platform = 'web' | 'ios' | 'android' | 'desktop' | 'api';

interface TargetUser {
  id: string;
  label: string;        // "일반 소비자", "B2B 기업", "내부 직원" 등
  custom?: boolean;      // 직접 입력 여부
}

interface CoreFeature {
  id: string;
  title: string;
  description?: string;
  priority: 'must' | 'should' | 'nice';
}

// ─── Step 2: 벤치마킹 ───
interface BenchmarkConfig {
  type: 'clone' | 'benchmark' | 'reference';
  targets: BenchmarkTarget[];
  differentiation?: string;
  exclude_features?: string;
}

interface BenchmarkTarget {
  id: string;
  service_name: string;
  service_url?: string;
  og_image?: string;         // OG 메타 자동 추출
  og_description?: string;
  analysis_scope: AnalysisScope[];
}

type AnalysisScope = 'ui_ux' | 'features' | 'business_model' | 'tech_stack';

// ─── Step 3: 업계 조사 ───
interface ResearchData {
  status: 'idle' | 'running' | 'completed' | 'error';
  queries: ResearchQuery[];
  results: ResearchResult;
  sources: Source[];
}

interface ResearchQuery {
  id: string;
  query: string;
  status: 'pending' | 'running' | 'completed' | 'error';
  category: 'market' | 'competitor' | 'korean_market' | 'tech_trend';
}

interface ResearchResult {
  market_analysis: string;       // 마크다운
  competitor_analysis: string;
  korean_market: string;
  tech_trends: string;
  custom_results?: Record<string, string>;
}

interface Source {
  title: string;
  url: string;
  snippet: string;
}

// ─── Step 4: 생성 문서 ───
interface GeneratedDocuments {
  status: 'idle' | 'generating' | 'completed' | 'error';
  documents: DocumentFile[];
  total_tokens_used: number;
}

interface DocumentFile {
  id: string;
  filename: string;           // "claude.MD", "docs/feature-spec.md" 등
  content: string;            // 마크다운 내용
  status: 'pending' | 'generating' | 'completed' | 'error';
  tokens_used: number;
  created_at: string;         // ISO 날짜
  modified: boolean;          // 사용자가 수정했는지
}

// ─── Step 5: 디자인 ───
interface DesignData {
  status: 'idle' | 'generating' | 'completed' | 'error';
  style_preset: 'modern_minimal' | 'business_pro' | 'creative' | 'dark';
  color_palette?: string[];
  custom_prompt?: string;
  results: DesignFile[];
}

interface DesignFile {
  id: string;
  filename: string;
  url: string;                // blob URL 또는 base64
  type: 'wireframe' | 'mockup' | 'token';
}

// ─── 메인 스토어 ───
interface GeneratorStore {
  // 현재 상태
  current_step: 1 | 2 | 3 | 4 | 5 | 6;
  project_id: string;          // UUID, localStorage 키

  // 각 스텝 데이터
  overview: ProjectOverview;
  benchmark: BenchmarkConfig;
  research: ResearchData;
  documents: GeneratedDocuments;
  design: DesignData;

  // 액션
  setStep: (step: number) => void;
  updateOverview: (data: Partial<ProjectOverview>) => void;
  updateBenchmark: (data: Partial<BenchmarkConfig>) => void;
  setResearchResults: (data: ResearchResult) => void;
  addDocument: (doc: DocumentFile) => void;
  updateDocumentContent: (id: string, content: string) => void;
  setDesignResults: (files: DesignFile[]) => void;
  resetAll: () => void;

  // 영속성
  saveToLocal: () => void;
  loadFromLocal: (projectId: string) => void;
}
```

## localStorage 스키마

```typescript
// 키 구조
localStorage['devplan:projects']           // 프로젝트 목록 (ProjectMeta[])
localStorage['devplan:project:{id}']       // 개별 프로젝트 전체 데이터
localStorage['devplan:current']            // 현재 작업 중인 project_id

interface ProjectMeta {
  id: string;
  name: string;
  created_at: string;
  updated_at: string;
  current_step: number;
  status: 'in_progress' | 'completed';
}
```

## Zod 유효성 검사 스키마

```typescript
// lib/validators/schemas.ts
import { z } from 'zod';

export const projectOverviewSchema = z.object({
  project_name: z.string().min(2).max(50),
  project_purpose: z.string().min(50).max(500),
  target_users: z.array(z.object({
    id: z.string(),
    label: z.string().min(1),
  })).min(1),
  core_features: z.array(z.object({
    id: z.string(),
    title: z.string().min(2),
    priority: z.enum(['must', 'should', 'nice']),
  })).min(3).max(10),
  platform: z.array(z.enum(['web', 'ios', 'android', 'desktop', 'api'])).min(1),
  budget_scale: z.enum(['mvp', 'medium', 'large']),
  timeline: z.enum(['1month', '3months', '6months', '1year']),
});

export const benchmarkSchema = z.object({
  type: z.enum(['clone', 'benchmark', 'reference']),
  targets: z.array(z.object({
    id: z.string(),
    service_name: z.string().min(1),
    service_url: z.string().url().optional(),
    analysis_scope: z.array(
      z.enum(['ui_ux', 'features', 'business_model', 'tech_stack'])
    ).min(1),
  })).min(1).max(5),
});
```

## API 요청/응답 스키마

### POST /api/research
```typescript
// Request
{ overview: ProjectOverview, benchmark: BenchmarkConfig }

// Response (SSE stream)
event: query_start
data: { query_id: string, query: string }

event: query_result
data: { query_id: string, result: string, sources: Source[] }

event: complete
data: { total_queries: number, total_sources: number }
```

### POST /api/generate-docs
```typescript
// Request
{ overview, benchmark, research, doc_type: DocType }

// Response (SSE stream)
event: token
data: { content: string }

event: complete
data: { filename: string, tokens_used: number }
```
