# DevPlan Generator - 프로젝트 개발 계획서 자동 생성 플랫폼

## Project Summary

AI 기반 프로젝트 개발 계획서 및 관련 문서를 자동 생성하는 웹 애플리케이션. 사용자가 개발하려는 프로그램의 개요와 벤치마킹 대상을 입력하면, AI가 업계 조사 → 기능 분석 → 한국형 기획 문서 → UI 디자인까지 자동 생성한다.

## Core Workflow (6 Steps)

1. **프로젝트 개요 입력** - 프로그램명, 목적, 타겟 사용자, 핵심 기능 요약
2. **벤치마킹/클론 타겟 입력** - 참고 서비스 URL, 분석 범위 선택
3. **업계 조사 (Perplexity API)** - 시장 분석, 경쟁사 분석, 트렌드 리포트
4. **개발 계획 문서 생성 (Claude API)** - claude.MD + 분리 참조 문서 + UI 메뉴 트리
5. **디자인 생성 (Google Stitch API)** - 반응형 웹 디자인 파일 자동 생성
6. **프로젝트 폴더 저장** - 전체 산출물 zip 다운로드

## Tech Stack

- **Frontend**: Next.js 14 (App Router) + TypeScript + Tailwind CSS
- **Backend**: Next.js API Routes (serverless)
- **AI APIs**: Perplexity API, Anthropic Claude API, Google Stitch API
- **Storage**: Vercel Blob (임시 파일) / 로컬 zip 다운로드
- **Deploy**: Vercel

## Reference Documents

컨텍스트 절약을 위해 상세 스펙은 아래 분리 문서를 참조한다. 필요한 문서만 선택적으로 로드할 것.

| 문서 | 경로 | 설명 |
| --- | --- | --- |
| 기능 상세 스펙 | `docs/feature-spec.md` | 각 스텝별 입출력, 비즈니스 로직 |
| API 연동 스펙 | `docs/api-integration.md` | Perplexity, Claude, Stitch API 연동 |
| 기술 스택 상세 | `docs/tech-stack.md` | 패키지, 폴더 구조, 설정 |
| DB/데이터 구조 | `docs/data-schema.md` | 상태 관리, 데이터 모델 |
| UI 메뉴 트리 | `docs/ui-menu-tree.md` | 전체 화면 구조, 네비게이션 |
| 개발 단계 | `docs/development-phases.md` | 스프린트 계획, 마일스톤 |
| 한국형 특성 | `docs/korean-localization.md` | 한국 시장 맞춤 기능, UX |
| 산출물 템플릿 | `docs/output-templates.md` | 생성되는 문서들의 구조 정의 |

## Key Design Decisions

- **문서 분리 전략**: Claude Code 컨텍스트 128K 토큰 제한 고려, 메인 파일은 2K 토큰 이내 유지
- **선택적 로딩**: `@docs/파일명.md`로 필요한 참조 문서만 로드
- **한국어 우선**: UI/UX 전체 한국어, 생성 문서는 한국어 기본 (영문 옵션)
- **Serverless 아키텍처**: API Route 기반으로 서버 관리 불필요
- **스트리밍 응답**: Claude API 스트리밍으로 문서 생성 과정 실시간 표시

## Commands (Claude Code용)

- `@claude.MD` - 프로젝트 전체 맥락 로드
- `@docs/feature-spec.md` - 기능 구현 시 참조
- `@docs/api-integration.md` - API 연동 작업 시 참조
- `@docs/ui-menu-tree.md` - UI 컴포넌트 개발 시 참조