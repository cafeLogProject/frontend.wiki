## 기술 스택

### 핵심 기술

- **Framework**: React 18
- **Language**: TypeScript
- **Build Tool**: Vite
- **State Management**:
    - Zustand (전역 상태 관리)
    - TanStack Query v5 (서버 상태 관리)

### 스타일링

- SCSS Modules
    - 컴포넌트별 스코프된 스타일링
    - `*.module.scss` 파일 사용

### 테스트 및 개발 도구

- MSW (API Mocking)
- Vitest
- React Testing Library

### 인증

- OAuth2.0
    - Google
    - Facebook
    - Naver

### 주요 라이브러리

- `axios`: HTTP 클라이언트
- `js-cookie`: 쿠키 관리
- `react-router-dom`: 라우팅
- `@tanstack/react-query`: 서버 상태 관리
- `zustand`: 전역 상태 관리
- `msw`: API 모킹

### 코드 품질

- ESLint
- Prettier
- TypeScript strict 모드

### 아키텍처

- Feature-Sliced Design (FSD)
    - **app/**: 앱 실행 관련 설정 (라우팅, 진입점, 전역 스타일, 프로바이더).
    - **pages/**: 주요 페이지 및 중첩 라우팅 구성.
    - **widgets/**: 독립적으로 동작하는 대형 UI 또는 기능 컴포넌트.
    - **features/**: 재사용 가능한 비즈니스 기능 모듈.
    - **entities/**: 프로젝트의 핵심 비즈니스 엔티티
    - **shared/**: 범용적으로 재사용 가능한 기능 (비즈니스 로직과 분리될 수도 있음).