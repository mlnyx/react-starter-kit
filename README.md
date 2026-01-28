# React Starter Kit

Vite + React 19 + TypeScript 기반의 프론트엔드 Starter Kit

## 기술 스택

| 카테고리 | 라이브러리 | 설명 |
|----------|-----------|------|
| 코어 | React 19 | 최신 React |
| 빌드 | Vite | 빠른 빌드 도구 |
| 언어 | TypeScript | 타입 안전성 |
| 라우팅 | TanStack Router | 타입 안전한 라우팅 |
| 전역 상태 | Zustand | 간단한 상태 관리 |
| 서버 상태 | TanStack Query | 서버 상태 관리 |
| 스타일링 | Tailwind CSS v4 | 유틸리티 CSS |
| UI | shadcn/ui | 재사용 가능한 컴포넌트 |
| 폼 | React Hook Form + Zod | 폼 처리 및 검증 |

## 프로젝트 구조

```
src/
├── app/                    # 앱 진입점
│   ├── main.tsx
│   ├── App.tsx
│   └── router.tsx
├── components/
│   ├── ui/                 # shadcn/ui 컴포넌트
│   ├── layout/             # 레이아웃 (Header, Footer, MainLayout)
│   └── forms/              # 폼 컴포넌트 (LoginForm)
├── pages/                  # 페이지 컴포넌트
│   ├── HomePage.tsx
│   ├── AboutPage.tsx
│   └── NotFoundPage.tsx
├── hooks/                  # 커스텀 훅
├── stores/                 # Zustand 스토어
│   ├── useAuthStore.ts
│   └── useThemeStore.ts
├── lib/                    # 유틸리티
│   ├── utils.ts            # cn() 함수
│   └── queryClient.ts      # TanStack Query 설정
├── schemas/                # Zod 스키마
└── types/                  # TypeScript 타입
```

## 시작하기

### 설치

```bash
npm install
```

### 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 빌드

```bash
npm run build
```

### 프리뷰

```bash
npm run preview
```

### 린트

```bash
npm run lint
```

## 주요 기능

- **다크 모드**: 라이트/다크 테마 전환 지원
- **인증 상태 관리**: Zustand를 사용한 로그인 상태 관리
- **폼 유효성 검사**: Zod 스키마 기반 유효성 검사
- **타입 안전한 라우팅**: TanStack Router
- **반응형 UI**: Tailwind CSS 기반

## 라이선스

MIT
