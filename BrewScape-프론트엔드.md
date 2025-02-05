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

## Vite 설정

### 프록시 설정

**주요 장점**

- **보안 강화**
    - API 서버의 실제 주소가 클라이언트에 노출되지 않아 보안성 향상
    - Same-Origin Policy로 인한 CORS 이슈를 안전하게 해결
- **개발 편의성**
    - 개발/스테이징/프로덕션 환경 간 쉬운 전환 가능
    - API 요청에 대한 모니터링과 디버깅이 용이

**설정 예시**

```jsx
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')
  const isProduction = mode === 'production'
  const isRemote = env.VITE_APP_REMOTE === 'true'

  return {
    server: {
      proxy: {
        "/api": {
          target: isRemote || isProduction ? env.VITE_API_URL : "",
          changeOrigin: true,
          secure: true,
          configure: (proxy, _options) => {
            proxy.on("proxyReq", (proxyReq, req) => {
              if (req.headers.cookie) {
                proxyReq.setHeader("Cookie", req.headers.cookie);
              }
              proxyReq.setHeader("Access-Control-Allow-Credentials", "true");
            });
          },
        },
      },
    }
  }
})
```

### SSL 설정

**주요 장점**

- **데이터 보안**
    - 클라이언트-서버 간 통신 암호화로 데이터 보안
    - 쿠키 기반 인증의 안전성 보장

**로컬 개발 환경 설정**

- **mkcert를 사용한 로컬 인증서 생성**
    
    ```bash
    mkcert -install
    mkcert localhost
    ```
    

**Vite SSL 설정 예시**

```jsx
server: {
  https: !isProduction ? {
    key: process.env.SSL_KEY_PATH
      ? fs.readFileSync(process.env.SSL_KEY_PATH)
      : fs.readFileSync(path.resolve(__dirname, "localhost-key.pem")),
    cert: process.env.SSL_CERT_PATH
      ? fs.readFileSync(process.env.SSL_CERT_PATH)
      : fs.readFileSync(path.resolve(__dirname, "localhost.pem")),
  } : undefined,
}
```
