# Claude FE Marketplace

React/Next.js/TypeScript 프론트엔드 개발을 위한 Claude Code 플러그인 마켓플레이스입니다.

## 설치 방법

```bash
# 마켓플레이스 추가
/plugin marketplace add ingpdw/claude-fe-marketplace

# 플러그인 설치
/plugin install pdw-fe-dev-tools@claude-fe-marketplace
```

## 포함된 플러그인

### pdw-fe-dev-tools

React, Next.js 16+, TypeScript, shadcn/ui, Vite, Vitest 기반 FE 개발 종합 도구 플러그인

#### 스킬 목록

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| 코드 리뷰 | `/pdw-fe-dev-tools:fe-code-review` | React/Next.js/TypeScript 코드 품질, 성능, 접근성, 보안 리뷰 |
| 스캐폴딩 | `/pdw-fe-dev-tools:fe-scaffold` | 컴포넌트, 페이지, API 라우트, 훅, 스토어, 폼 보일러플레이트 생성 |
| 리팩토링 | `/pdw-fe-dev-tools:fe-refactor` | 컴포넌트 분리, 커스텀 훅 추출, 디자인 패턴 적용 |
| 테스트 생성 | `/pdw-fe-dev-tools:fe-test` | Vitest + React Testing Library 기반 테스트 코드 자동 생성 |
| 접근성 검사 | `/pdw-fe-dev-tools:fe-a11y` | WCAG 2.1 AA 기준 웹 접근성 검사 및 수정 가이드 |
| 성능 최적화 | `/pdw-fe-dev-tools:fe-perf` | 번들 사이즈, 렌더링, 코드 분할, SSR/SSG 최적화 |
| 마이그레이션 | `/pdw-fe-dev-tools:fe-migrate` | Pages→App Router, JS→TS, CRA→Vite, Jest→Vitest 등 |
| 기술스택 컨벤션 | (자동 참조) | React/Next.js/TypeScript/shadcn/ui 프로젝트 컨벤션 가이드 |

## 기술스택

- **UI**: React 19+, Next.js 16+ (App Router)
- **언어**: TypeScript 5+ (strict mode)
- **컴포넌트**: shadcn/ui + Radix UI
- **스타일링**: Tailwind CSS v4
- **빌드**: Vite
- **테스트**: Vitest + React Testing Library
- **상태 관리**: Zustand, TanStack Query
- **폼**: React Hook Form + Zod

## 사용 예시

```bash
# 컴포넌트 스캐폴딩
/pdw-fe-dev-tools:fe-scaffold component UserProfile

# 코드 리뷰
/pdw-fe-dev-tools:fe-code-review src/components/Dashboard.tsx

# 테스트 생성
/pdw-fe-dev-tools:fe-test src/hooks/useAuth.ts

# 리팩토링
/pdw-fe-dev-tools:fe-refactor src/components/ProductList.tsx

# 접근성 검사
/pdw-fe-dev-tools:fe-a11y src/components/Modal.tsx

# 성능 분석
/pdw-fe-dev-tools:fe-perf bundle

# 마이그레이션
/pdw-fe-dev-tools:fe-migrate jest vitest
```

## 라이선스

MIT
