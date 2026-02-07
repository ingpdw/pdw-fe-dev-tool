# pdw-fe-dev-tool

React/Next.js/TypeScript 프론트엔드 개발을 위한 [Claude Code](https://claude.com/claude-code) 플러그인 마켓플레이스입니다.

코드 리뷰, 스캐폴딩, 리팩토링, 테스트 생성, 접근성 검사, 성능 최적화, 마이그레이션 가이드, API 통합, 디버깅, SEO, 다국어 등 12개의 전문 스킬을 제공합니다.

## 설치 방법

### 1. 마켓플레이스 추가

Claude Code에서 아래 명령어를 실행하여 마켓플레이스를 등록합니다.

```shell
/plugin marketplace add ingpdw/pdw-fe-dev-tool
```

### 2. 플러그인 설치

마켓플레이스에서 플러그인을 설치합니다.

```shell
/plugin install pdw-fe-dev-tools@pdw-fe-dev-tool
```

### 3. 설치 확인

설치된 플러그인 목록에서 확인합니다.

```shell
/plugin list
```

### 업데이트

마켓플레이스와 플러그인을 최신 버전으로 업데이트합니다.

```shell
# 마켓플레이스 업데이트
/plugin marketplace update

# 플러그인 업데이트
/plugin update pdw-fe-dev-tools@pdw-fe-dev-tool
```

### 제거

```shell
# 플러그인 제거
/plugin uninstall pdw-fe-dev-tools@pdw-fe-dev-tool

# 마켓플레이스 제거
/plugin marketplace remove pdw-fe-dev-tool
```

## 스킬 목록

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| 코드 리뷰 | `/pdw-fe-dev-tools:fe-code-review` | React/Next.js/TypeScript 코드 품질, 성능, 접근성, 보안 리뷰 |
| 스캐폴딩 | `/pdw-fe-dev-tools:fe-scaffold` | 컴포넌트, 페이지, API 라우트, 훅, 스토어, 폼 보일러플레이트 생성 |
| 리팩토링 | `/pdw-fe-dev-tools:fe-refactor` | 컴포넌트 분리, 커스텀 훅 추출, 디자인 패턴 적용 |
| 테스트 생성 | `/pdw-fe-dev-tools:fe-test` | Vitest + React Testing Library 기반 테스트 코드 자동 생성 |
| 접근성 검사 | `/pdw-fe-dev-tools:fe-a11y` | WCAG 2.1 AA 기준 웹 접근성 검사 및 수정 가이드 |
| 성능 최적화 | `/pdw-fe-dev-tools:fe-perf` | 번들 사이즈, 렌더링, 코드 분할, SSR/SSG 최적화 |
| 마이그레이션 | `/pdw-fe-dev-tools:fe-migrate` | Pages→App Router, JS→TS, CRA→Vite, Jest→Vitest 등 |
| API 통합 | `/pdw-fe-dev-tools:fe-api` | TanStack Query, fetch 패턴, Server Actions, 타입 안전한 API |
| 디버깅 | `/pdw-fe-dev-tools:fe-debug` | Error Boundary, 에러 진단, React/Next.js 트러블슈팅 |
| SEO 최적화 | `/pdw-fe-dev-tools:fe-seo` | Metadata API, Open Graph, JSON-LD, sitemap, OG 이미지 |
| 다국어 (i18n) | `/pdw-fe-dev-tools:fe-i18n` | next-intl 기반 번역, 로케일 라우팅, 날짜/숫자 포맷 |
| 기술스택 컨벤션 | `/pdw-fe-dev-tools:fe-stack` | React/Next.js/TypeScript/shadcn/ui 프로젝트 컨벤션 가이드 |

## 사용 예시

### 코드 리뷰

```shell
# 특정 파일 리뷰
/pdw-fe-dev-tools:fe-code-review src/components/Dashboard.tsx

# 디렉토리 전체 리뷰
/pdw-fe-dev-tools:fe-code-review src/components/
```

### 스캐폴딩

```shell
# 컴포넌트 생성
/pdw-fe-dev-tools:fe-scaffold component UserProfile

# 페이지 생성
/pdw-fe-dev-tools:fe-scaffold page dashboard

# API 라우트 생성
/pdw-fe-dev-tools:fe-scaffold api users

# 커스텀 훅 생성
/pdw-fe-dev-tools:fe-scaffold hook useAuth

# Zustand 스토어 생성
/pdw-fe-dev-tools:fe-scaffold store auth

# React Hook Form + Zod 폼 생성
/pdw-fe-dev-tools:fe-scaffold form login
```

### 테스트 생성

```shell
# 컴포넌트 테스트
/pdw-fe-dev-tools:fe-test src/components/Button.tsx

# 훅 테스트
/pdw-fe-dev-tools:fe-test src/hooks/useAuth.ts

# 유틸리티 테스트
/pdw-fe-dev-tools:fe-test src/lib/utils.ts
```

### 리팩토링

```shell
# 컴포넌트 리팩토링
/pdw-fe-dev-tools:fe-refactor src/components/ProductList.tsx
```

### 접근성 검사

```shell
# 컴포넌트 접근성 검사
/pdw-fe-dev-tools:fe-a11y src/components/Modal.tsx
```

### 성능 분석

```shell
# 번들 사이즈 분석
/pdw-fe-dev-tools:fe-perf bundle

# 렌더링 최적화
/pdw-fe-dev-tools:fe-perf rendering

# 전체 성능 분석
/pdw-fe-dev-tools:fe-perf
```

### 마이그레이션

```shell
# Jest → Vitest 마이그레이션
/pdw-fe-dev-tools:fe-migrate jest vitest

# Pages Router → App Router 마이그레이션
/pdw-fe-dev-tools:fe-migrate pages app

# JavaScript → TypeScript 마이그레이션
/pdw-fe-dev-tools:fe-migrate js ts
```

### API 통합

```shell
# TanStack Query 훅 생성
/pdw-fe-dev-tools:fe-api query users

# Server Action 생성
/pdw-fe-dev-tools:fe-api server-action

# API 클라이언트 설계
/pdw-fe-dev-tools:fe-api src/lib/api.ts
```

### 디버깅

```shell
# 에러 메시지로 진단
/pdw-fe-dev-tools:fe-debug "Hydration mismatch"

# 파일 에러 분석
/pdw-fe-dev-tools:fe-debug src/components/App.tsx
```

### SEO 최적화

```shell
# 전체 SEO 점검
/pdw-fe-dev-tools:fe-seo

# 사이트맵 생성
/pdw-fe-dev-tools:fe-seo sitemap

# 동적 OG 이미지 생성
/pdw-fe-dev-tools:fe-seo og-image

# 페이지별 메타데이터 최적화
/pdw-fe-dev-tools:fe-seo src/app/blog/[slug]/page.tsx
```

### 다국어 (i18n)

```shell
# next-intl 초기 설정
/pdw-fe-dev-tools:fe-i18n setup

# 페이지에 번역 적용
/pdw-fe-dev-tools:fe-i18n src/app/page.tsx

# 새 언어 추가
/pdw-fe-dev-tools:fe-i18n add-locale ja
```

## 기술스택

이 플러그인은 다음 기술스택을 기반으로 컨벤션과 가이드를 제공합니다.

| 분류 | 기술 |
|------|------|
| **UI 프레임워크** | React 19+, Next.js 16+ (App Router) |
| **언어** | TypeScript 5+ (strict mode) |
| **컴포넌트** | shadcn/ui + Radix UI |
| **스타일링** | Tailwind CSS v4 |
| **빌드 도구** | Vite |
| **테스트** | Vitest + React Testing Library |
| **상태 관리** | Zustand, TanStack Query |
| **폼** | React Hook Form + Zod |
| **패키지 매니저** | pnpm |

## 프로젝트 구조

```
pdw-fe-dev-tool/
├── .claude-plugin/
│   └── marketplace.json          # 마켓플레이스 정의
├── plugins/
│   └── pdw-fe-dev-tools/
│       ├── .claude-plugin/
│       │   └── plugin.json       # 플러그인 매니페스트
│       └── skills/
│           ├── fe-a11y/          # 접근성 검사 스킬
│           │   └── SKILL.md
│           ├── fe-api/           # API 통합 스킬
│           │   └── SKILL.md
│           ├── fe-code-review/   # 코드 리뷰 스킬
│           │   └── SKILL.md
│           ├── fe-debug/         # 디버깅 스킬
│           │   └── SKILL.md
│           ├── fe-i18n/          # 다국어 스킬
│           │   └── SKILL.md
│           ├── fe-migrate/       # 마이그레이션 스킬
│           │   └── SKILL.md
│           ├── fe-perf/          # 성능 최적화 스킬
│           │   └── SKILL.md
│           ├── fe-refactor/      # 리팩토링 스킬
│           │   └── SKILL.md
│           ├── fe-scaffold/      # 스캐폴딩 스킬
│           │   └── SKILL.md
│           ├── fe-seo/           # SEO 최적화 스킬
│           │   └── SKILL.md
│           ├── fe-stack/         # 기술스택 컨벤션 스킬
│           │   └── SKILL.md
│           └── fe-test/          # 테스트 생성 스킬
│               └── SKILL.md
├── LICENSE
└── README.md
```

## 팀 프로젝트에서 사용

프로젝트의 `.claude/settings.json`에 아래 설정을 추가하면, 팀원들이 프로젝트 폴더를 신뢰할 때 마켓플레이스가 자동으로 등록됩니다.

```json
{
  "extraKnownMarketplaces": {
    "pdw-fe-dev-tool": {
      "source": {
        "source": "github",
        "repo": "ingpdw/pdw-fe-dev-tool"
      }
    }
  },
  "enabledPlugins": {
    "pdw-fe-dev-tools@pdw-fe-dev-tool": true
  }
}
```

## 라이선스

MIT
