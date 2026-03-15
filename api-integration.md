# API Integration Specification

## 1. Perplexity API (업계 조사)

### 엔드포인트
```
POST https://api.perplexity.ai/chat/completions
```

### 설정
- Model: `sonar-pro` (웹 검색 포함, 고품질 조사)
- Max Tokens: 4,096
- Temperature: 0.3 (사실 기반 조사이므로 낮게)
- 인증: Bearer Token (환경변수 `PERPLEXITY_API_KEY`)

### 내부 API Route
```
POST /api/research
```

#### Request Body
```typescript
interface ResearchRequest {
  project_overview: ProjectOverview;
  benchmark_targets: BenchmarkTarget[];
  custom_queries?: string[];   // 사용자 추가 쿼리
}
```

#### Response (Streaming)
```typescript
interface ResearchResponse {
  market_analysis: string;       // 시장 분석 마크다운
  competitor_analysis: string;   // 경쟁사 분석 마크다운
  korean_market: string;         // 한국 시장 특성
  tech_trends: string;           // 기술 트렌드
  sources: Source[];             // 출처 목록
}
```

### 쿼리 생성 로직
```typescript
function generateQueries(overview: ProjectOverview, targets: BenchmarkTarget[]): string[] {
  const domain = overview.project_purpose;
  const targetNames = targets.map(t => t.service_name).join(', ');
  
  return [
    `${domain} 한국 시장 규모 및 성장 전망 2024-2025`,
    `${targetNames} 주요 기능 전체 목록 상세 분석`,
    `${targetNames} 기술 스택 및 아키텍처`,
    `${targetNames} 사용자 리뷰 및 평가 장단점`,
    `${domain} 한국 사용자 특성 및 선호 UX 패턴`,
    `한국 ${domain} 관련 법규 규제 사항`,
    `${domain} 최신 기술 트렌드 및 추천 스택`,
  ];
}
```

### 에러 처리
- Rate Limit (429): 지수 백오프 재시도 (최대 3회)
- Timeout: 30초 타임아웃, 부분 결과 반환
- 실패 쿼리: 사용자에게 수동 조사 안내

---

## 2. Anthropic Claude API (문서 생성)

### 엔드포인트
```
POST https://api.anthropic.com/v1/messages
```

### 설정
- Model: `claude-sonnet-4-20250514`
- Max Tokens: 8,192 (문서별 조절)
- Temperature: 0.4 (구조화된 문서 생성)
- Streaming: enabled
- 인증: x-api-key 헤더 (환경변수 `ANTHROPIC_API_KEY`)

### 내부 API Route
```
POST /api/generate-docs
```

#### Request Body
```typescript
interface DocGenerateRequest {
  project_overview: ProjectOverview;
  benchmark_targets: BenchmarkTarget[];
  research_report: ResearchResponse;
  doc_type: DocType;             // 생성할 문서 종류
  custom_instructions?: string;  // 사용자 추가 지시
}

type DocType = 
  | 'claude_md'           // 메인 프로젝트 파일
  | 'feature_spec'        // 기능 상세 스펙
  | 'api_design'          // API 설계
  | 'database_schema'     // DB 스키마
  | 'ui_menu_tree'        // UI 메뉴 트리
  | 'dev_timeline'        // 개발 일정
  | 'tech_stack';         // 기술 스택
```

### 문서별 프롬프트 전략

#### claude.MD 생성 프롬프트 구조
```
System: 당신은 시니어 소프트웨어 아키텍트입니다. 
Claude Code에서 사용할 프로젝트 메인 문서를 생성합니다.
컨텍스트 제한: 반드시 2,000 토큰 이내로 작성하세요.

User: 
[프로젝트 개요]
[벤치마킹 분석 요약]
[업계 조사 요약]

다음 구조로 claude.MD를 생성하세요:
1. 프로젝트 요약 (3줄 이내)
2. 핵심 기능 목록 (5~10개)
3. 기술 스택 요약
4. 참조 문서 인덱스 테이블
5. 한국형 특성 요약
6. Claude Code 명령어
```

#### 분리 문서 생성 시 컨텍스트 관리
- 각 문서 생성은 독립적 API 호출
- 이전 문서의 요약만 컨텍스트로 전달 (전문 X)
- 문서 간 참조 관계는 파일 경로로 연결

### 스트리밍 구현
```typescript
// Next.js API Route (App Router)
export async function POST(req: Request) {
  const body = await req.json();
  
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY!,
      'anthropic-version': '2023-06-01',
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 8192,
      stream: true,
      messages: buildMessages(body),
    }),
  });

  return new Response(response.body, {
    headers: { 'Content-Type': 'text/event-stream' },
  });
}
```

---

## 3. Google Stitch API (디자인 생성)

### 엔드포인트
```
POST https://stitch.withgoogle.com/api/v1/generate
```
> ⚠️ Stitch API는 현재 베타 단계. 정식 출시 시 엔드포인트 변경 가능.

### 내부 API Route
```
POST /api/generate-design
```

#### Request Body
```typescript
interface DesignRequest {
  documents: {
    filename: string;
    content: string;      // 마크다운 문서 내용
  }[];
  design_prompt: string;  // 디자인 요청 프롬프트
  options: {
    responsive: boolean;  // 반응형 (기본 true)
    language: 'ko' | 'en';
    style_preset?: string; // 디자인 스타일 프리셋
  };
}
```

### 디자인 프롬프트 자동 생성
```typescript
function buildDesignPrompt(overview: ProjectOverview, uiTree: string): string {
  return `
    프로젝트: ${overview.project_name}
    목적: ${overview.project_purpose}
    플랫폼: ${overview.platform.join(', ')}
    
    UI 메뉴 트리를 기반으로 반응형 웹사이트를 디자인해주세요.
    - 한국어 UI 기준
    - 모바일 퍼스트 반응형
    - 모던하고 깔끔한 디자인
    - 접근성 WCAG 2.1 AA 준수
    
    UI 구조:
    ${uiTree}
  `;
}
```

### Fallback 전략
- Stitch API 미사용 시: Claude API로 HTML/CSS 와이어프레임 직접 생성
- 디자인 토큰만 생성하여 수동 디자인 가이드 제공

---

## 4. 공통 설정

### 환경변수
```env
# .env.local
PERPLEXITY_API_KEY=pplx-xxxx
ANTHROPIC_API_KEY=sk-ant-xxxx
GOOGLE_STITCH_API_KEY=xxxx          # 베타 키
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Rate Limiting
| API | 제한 | 대응 |
|-----|------|------|
| Perplexity | 50 req/min | 큐 시스템 + 지수 백오프 |
| Claude | 50 req/min (Sonnet) | 순차 생성 + 캐싱 |
| Stitch | TBD (베타) | 재시도 3회 + fallback |

### 비용 추정 (프로젝트 1건 생성 기준)
| API | 호출 수 | 예상 비용 |
|-----|---------|----------|
| Perplexity (sonar-pro) | 7회 | ~$0.35 |
| Claude (Sonnet) | 8회 | ~$0.80 |
| Stitch | 1회 | TBD |
| **합계** | **16회** | **~$1.15+** |
