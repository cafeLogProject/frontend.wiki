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

<details>
<summary>설정 예시</summary>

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
</details>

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

# Protected Route 구현

## 기본 구조

프로젝트에서는 인증이 필요한 라우트에 대해 `ProtectedRoute` 컴포넌트를 사용하여 보호

<details>
<summary>코드 예시</summary>

```typescript:src/app/routers/ProtectedRoute.tsx
import { Navigate, useLocation } from 'react-router-dom'
import { useEffect, useState } from 'react'
import { useAuthStore } from '@app/auth/useAuthStore'

interface ProtectedRouteProps {
  children: React.ReactNode
}

export const ProtectedRoute = ({ children }: ProtectedRouteProps) => {
  const [isChecking, setIsChecking] = useState(true)
  const location = useLocation()
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated)
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus)
  
  useEffect(() => {
    const check = async () => {
      try {
        await checkAuthStatus()
      } catch (error) {
        console.error('인증 확인 실패:', error)
      } finally {
        setIsChecking(false)
      }
    }
    check()
  }, [checkAuthStatus, location])

  if (isChecking) {
    return <div>인증 상태 확인 중...</div>
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />
  }

  return <>{children}</>
}
```

</details>

## 라우터 구성

Protected Route는 다음과 같이 라우터에서 사용됩니다:


```78:84:src/app/routers/appRouter.tsx
      <Route
        element={
          <ProtectedRoute>
            <Outlet />
          </ProtectedRoute>
        }
      >
```


## 주요 기능

1. **인증 상태 확인**
   - `useAuthStore`를 통해 현재 인증 상태를 확인
   - 페이지 진입 시마다 서버에 인증 상태 재확인

2. **로딩 상태 처리**
   - 인증 확인 중에는 로딩 상태 표시
   - `isChecking` 상태로 로딩 UI 제어

3. **미인증 리다이렉트**
   - 인증되지 않은 사용자는 로그인 페이지로 리다이렉트
   - `Navigate` 컴포넌트를 사용하여 리다이렉션 처리

4. **위치 추적**
   - `useLocation`을 사용하여 현재 경로 추적
   - 경로 변경 시마다 인증 상태 재확인

## 인증 상태 관리

인증 상태는 Zustand store를 통해 관리됩니다:

<details>
<summary>코드 예시</summary>

```13:50:src/app/auth/useAuthStore.ts
export const useAuthStore = create<AuthStore>((set) => ({
  isAuthenticated: false,
  
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
  
  logout: async () => {
    try {
      await apiInstance.post('/api/auth/logout')
      set({ isAuthenticated: false })
    } catch (error) {
      console.error('로그아웃 실패:', error)
    }
  },
  
  checkAuthStatus: async () => {
    const isAuth = await checkAuth()
    set({ isAuthenticated: isAuth })
  }
}))
```

</details>

## 사용 예시

Protected Route로 감싸진 컴포넌트는 인증된 사용자만 접근할 수 있습니다:

```typescript
<Route
  path="mypage"
  element={
    <ProtectedRoute>
      <MyPage />
    </ProtectedRoute>
  }
/>
```

이러한 구조를 통해 인증이 필요한 페이지들을 효과적으로 보호하고, 사용자 경험을 개선할 수 있습니다.

# OAuth 인증과 지속적인 인증 검사 흐름

## 인증 흐름 구조

현재 프로젝트의 인증 흐름은 다음과 같이 구성되어 있습니다:

### 1. OAuth 로그인 요청

<details>
<summary>코드 예시</summary>

```typescript:src/app/auth/useAuthStore.ts
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
```

</details>

이 부분에서:

- 개발/운영 환경에 따라 다른 로그인 처리
- 운영 환경에서는 OAuth 제공자의 인증 페이지로 리다이렉트

### 2. 인증 상태 확인 (checkAuth)

<details>
<summary>코드 예시</summary>

```typescript:src/shared/api/auth/auth.ts
interface AuthResponse {
  access_token_is_expired: boolean
  refresh_token_is_expired: boolean
}

export const checkAuth = async () => {
  try {
    const response = await apiInstance.get<AuthResponse>('/api/auth/check', {
      withCredentials: true
    })
    
    return !response.access_token_is_expired && !response.refresh_token_is_expired
    
  } catch (error) {
    console.error('Auth check error:', error)
    return false
  }
}
```

</details>

이 함수는:
- 토큰의 만료 여부를 확인
- `withCredentials: true`로 쿠키를 포함하여 요청
- 두 토큰이 모두 유효한 경우에만 인증된 것으로 간주

### 3. Protected Route에서의 인증 검사

<details>
<summary>코드 예시</summary>

```9:37:src/app/routers/ProtectedRoute.tsx
export const ProtectedRoute = ({ children }: ProtectedRouteProps) => {
  const [isChecking, setIsChecking] = useState(true)
  const location = useLocation()
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated)
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus)
  
  useEffect(() => {
    const check = async () => {
      try {
        await checkAuthStatus()
      } catch (error) {
        console.error('인증 확인 실패:', error)
      } finally {
        setIsChecking(false)
      }
    }
    check()
  }, [checkAuthStatus, location])

  if (isChecking) {
    return <div>인증 상태 확인 중...</div>
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />
  }

  return <>{children}</>
}
```

</details>


주요 특징:
- 페이지 진입 시마다 인증 상태 확인
- 로딩 상태 처리
- 미인증 시 로그인 페이지로 리다이렉트

### 4. OAuth 리다이렉트 처리

<details>
<summary>코드 예시</summary>

```1:18:src/app/auth/OAuthRedirect.tsx
import { useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuthStore } from './useAuthStore';

export const OAuthRedirect = () => {
  const navigate = useNavigate();
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus);

  useEffect(() => {
    const init = async () => {
      await checkAuthStatus();
      navigate('/');
    };
    init();
  }, [checkAuthStatus, navigate]);

  return <div>로그인 처리중...</div>;
};
```

</details>


이 컴포넌트는:
- OAuth 인증 성공 후 리다이렉트되는 페이지
- 인증 상태를 확인하고 메인 페이지로 이동

## 인증 상태 관리

인증 상태는 Zustand store를 통해 전역적으로 관리됩니다:

<details>
<summary>코드 예시</summary>

```6:50:src/app/auth/useAuthStore.ts
interface AuthStore {
  isAuthenticated: boolean
  login: (provider: string) => void
  logout: () => void
  checkAuthStatus: () => Promise<void>
}

export const useAuthStore = create<AuthStore>((set) => ({
  isAuthenticated: false,
  
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
  
  logout: async () => {
    try {
      await apiInstance.post('/api/auth/logout')
      set({ isAuthenticated: false })
    } catch (error) {
      console.error('로그아웃 실패:', error)
    }
  },
  
  checkAuthStatus: async () => {
    const isAuth = await checkAuth()
    set({ isAuthenticated: isAuth })
  }
}))
```

</details>


주요 기능:
- 인증 상태 저장
- 로그인/로그아웃 처리
- 인증 상태 확인 메서드 제공

## 보안 고려사항

1. **쿠키 보안**
   - HttpOnly 쿠키 사용
   - Secure 플래그 설정 (HTTPS)
   - SameSite 속성 설정

2. **CORS 설정**
   - `withCredentials: true`로 크로스 도메인 쿠키 전송
   - 백엔드의 CORS 설정과 일치하는지 확인

3. **토큰 갱신**
   - Access Token 만료 시 자동 갱신
   - Refresh Token 만료 시 재로그인 요구

## CSS Modules와 SCSS 설정

### 1. 기본 구조

```
src/
├── app/
│   └── styles/
│       ├── _variables.scss    # 전역 변수
│       ├── _mixins.scss      # 믹스인 정의
│       ├── _functions.scss   # SCSS 함수
│       └── main.scss         # 전역 스타일
├── shared/
│   └── styles/
│       └── _common.scss      # 공통 스타일
└── features/
    └── cafe/
        └── styles/
            └── search.module.scss  # 컴포넌트별 모듈
```

### 구조적 특징과 이점

#### 1. 모듈화된 스타일링 시스템

- **스타일 격리**: 각 컴포넌트의 스타일이 독립적으로 관리되어 스타일 충돌 문제 방지
- **유지보수성 향상**: 컴포넌트와 스타일이 1:1로 매핑되어 코드 추적과 수정이 용이
- **재사용성**: 모듈화된 스타일은 다른 프로젝트나 컴포넌트에서 쉽게 재사용 가능

#### 2. 디자인 토큰 시스템

- **일관된 디자인 언어**: 색상, 간격, 타이포그래피 등이 체계적으로 관리
- **테마 관리**: 다크 모드 등 테마 전환이 용이
- **브랜드 아이덴티티**: 브랜드 색상과 스타일의 일관된 적용

## 카페 검색과 카페 정보 저장

### 네이버 API를 사용한 카페 정보 최신화
- 카페 정보 최신화를 위해 검색에 네이버 지역 API를 사용(백엔드 제공)
- 프론트엔드에서는 검색된 카페가 백엔드 DB에 존재하는지 확인 후 저장 요청
- 이러한 방법으로 항상 최신화된 카페 정보를 유지

#### 전체 흐름

1. **검색 흐름**:
- 사용자가 검색어 입력 시 `CafeSearch` 컴포넌트에서 `searchByName` 호출

```172:175:src/pages/CafeSearch.tsx
  useEffect(() => {
    const name = searchParams.get("name");
    searchByName(name).then(setCafes);
  }, [searchParams]); // searchByName 의존성 제거
```


- `useCafeSearch` 훅에서 API 호출 처리

<details>
<summary>코드 예시</summary>

```24:51:src/shared/api/cafe/cafeSearch.ts
  const searchByName = async (name: string | null) => {
    if (!name) {
      return [];
    }

    try {
      const response = await get<SearchResponse>(
        '/api/cafes/search',
        {
          params: { name }
        }
      );

      if (response?.items) {
        return response.items
          .filter(item => item.category?.includes("카페"))
          .map((item, index) => ({
            ...CafeMapper.toICafeDescription(item),
            // id: index + 1 // 이 부분은 서버에서 처리하도록 변경
          }));
      }

      return [];
    } catch (error) {
      console.error('카페 검색 중 오류 발생:', error);
      throw error;
    }
  };
```

</details>


2. **카페 선택 시 흐름**:
- 사용자가 검색 결과에서 카페 선택 시 `handleCafeSelect` 실행

<details>
<summary>코드 예시</summary>

```42:85:src/pages/CafeSearch.tsx
  const handleCafeSelect = async (cafe: ICafeDescription) => {
    try {
      const { cafeId, exist } = await checkCafeExists({
        name: cafe.name,
        mapx: cafe.mapx,
        mapy: cafe.mapy,
      });

      if (typeof cafeId === "undefined") {
        console.error("카페 ID가 정의되지 않았습니다.");
        return;
      }

      let selectedCafeId = cafeId;

      if (!exist) {
        const saveResponse = await saveCafe({
          title: cafe.name,
          category: cafe.category,
          mapx: cafe.mapx,
          mapy: cafe.mapy,
          address: cafe.address,
          roadAddress: cafe.roadAddress,
          link: cafe.link,
        });

        if (saveResponse.cafeId) {
          selectedCafeId = saveResponse.cafeId;
        } else {
          console.error("카페 저장 실패");
          return;
        }
      }

      if (isFromFooter) {
        navigate(`/cafe/${selectedCafeId}`);
        return;
      }

      setSelectedCafe({ cafe, cafeId: selectedCafeId });
    } catch (error) {
      console.error("카페 선택 중 오류 발생:", error);
    }
  };
```

</details>

3. **카페 저장 프로세스**:
- 선택된 카페가 DB에 없으면 저장

```114:122:src/shared/api/cafe/cafe.ts
  const saveCafe = async (params: SaveCafeRequest): Promise<SaveCafeResponse> => {
    try {
      const response = await post<SaveCafeResponse>(`${BASE_URL}`, params);
      return response;
    } catch (error) {
      console.error('카페 저장 중 오류 발생:', error);
      throw error;
    }
  };
```


4. **리뷰 작성으로 이동**:
- 카페 저장 후 리뷰 작성 페이지로 이동

<details>
<summary>코드 예시</summary>

```87:127:src/pages/CafeSearch.tsx
  const handleNewDraft = async (cafe: ICafeDescription, cafeId: number) => {
    try {
      const response = await createDraft({
        cafeId: cafeId,
        rating: 0,
        visitDate: "",
        content: "",
        imageIds: [],
        tagIds: [],
      });

      console.log("Draft 생성:", response);

      await updateDraft({
        id: response.draftReviewId,
        cafe: {
          ...cafe,
          id: cafeId,
        },
        rating: response.rating,
        visitDate: response.visitDate,
        content: response.content,
        imageIds: response.imageIds,
        tags: {
          menu: response.tagIds.filter((id) => id >= 1 && id <= 99),
          interior: response.tagIds.filter((id) => id >= 100),
        },
      });

      // replace: true로 설정하여 현재 /search 페이지를 대체
      navigate("/review/write", {
        replace: true,
        state: { 
          from: "/search",
          preventBack: true
        }
      });
    } catch (error) {
      console.error("Draft 생성 실패:", error);
    }
  };
```

</details>

주요 특징:
1. 개발 환경에서는 더미 데이터 사용 가능
2. 카페 중복 저장 방지를 위한 존재 여부 체크
3. 리뷰 작성 중 임시저장 기능 제공

## 모바일 환경을 고려한 MainLayout 구현

### 뷰포트 높이 계산과 적용

- 모바일 환경, 특히 브라우저 주소창의 동적인 높이 변화에 대응하기 위해 정확한 뷰포트 높이 계산이 필요
- 프로젝트에서는 자바# 기술 스택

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

<details>
<summary>설정 예시</summary>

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
</details>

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

React Router를 사용한 Protected Route 구현에 대해 작성하겠습니다.

# Protected Route 구현

## 기본 구조

프로젝트에서는 인증이 필요한 라우트에 대해 `ProtectedRoute` 컴포넌트를 사용하여 보호하고 있습니다.

<details>
<summary>코드 예시</summary>

```typescript:src/app/routers/ProtectedRoute.tsx
import { Navigate, useLocation } from 'react-router-dom'
import { useEffect, useState } from 'react'
import { useAuthStore } from '@app/auth/useAuthStore'

interface ProtectedRouteProps {
  children: React.ReactNode
}

export const ProtectedRoute = ({ children }: ProtectedRouteProps) => {
  const [isChecking, setIsChecking] = useState(true)
  const location = useLocation()
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated)
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus)
  
  useEffect(() => {
    const check = async () => {
      try {
        await checkAuthStatus()
      } catch (error) {
        console.error('인증 확인 실패:', error)
      } finally {
        setIsChecking(false)
      }
    }
    check()
  }, [checkAuthStatus, location])

  if (isChecking) {
    return <div>인증 상태 확인 중...</div>
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />
  }

  return <>{children}</>
}
```

</details>

## 라우터 구성

Protected Route는 다음과 같이 라우터에서 사용됩니다:


```78:84:src/app/routers/appRouter.tsx
      <Route
        element={
          <ProtectedRoute>
            <Outlet />
          </ProtectedRoute>
        }
      >
```


## 주요 기능

1. **인증 상태 확인**
   - `useAuthStore`를 통해 현재 인증 상태를 확인
   - 페이지 진입 시마다 서버에 인증 상태 재확인

2. **로딩 상태 처리**
   - 인증 확인 중에는 로딩 상태 표시
   - `isChecking` 상태로 로딩 UI 제어

3. **미인증 리다이렉트**
   - 인증되지 않은 사용자는 로그인 페이지로 리다이렉트
   - `Navigate` 컴포넌트를 사용하여 리다이렉션 처리

4. **위치 추적**
   - `useLocation`을 사용하여 현재 경로 추적
   - 경로 변경 시마다 인증 상태 재확인

## 인증 상태 관리

인증 상태는 Zustand store를 통해 관리됩니다:

<details>
<summary>코드 예시</summary>

```13:50:src/app/auth/useAuthStore.ts
export const useAuthStore = create<AuthStore>((set) => ({
  isAuthenticated: false,
  
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
  
  logout: async () => {
    try {
      await apiInstance.post('/api/auth/logout')
      set({ isAuthenticated: false })
    } catch (error) {
      console.error('로그아웃 실패:', error)
    }
  },
  
  checkAuthStatus: async () => {
    const isAuth = await checkAuth()
    set({ isAuthenticated: isAuth })
  }
}))
```

</details>

## 사용 예시

Protected Route로 감싸진 컴포넌트는 인증된 사용자만 접근할 수 있습니다:

```typescript
<Route
  path="mypage"
  element={
    <ProtectedRoute>
      <MyPage />
    </ProtectedRoute>
  }
/>
```

이러한 구조를 통해 인증이 필요한 페이지들을 효과적으로 보호하고, 사용자 경험을 개선할 수 있습니다.

# OAuth 인증과 지속적인 인증 검사 흐름

## 인증 흐름 구조

현재 프로젝트의 인증 흐름은 다음과 같이 구성되어 있습니다:

### 1. OAuth 로그인 요청

<details>
<summary>코드 예시</summary>

```typescript:src/app/auth/useAuthStore.ts
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
```

</details>

이 부분에서:

- 개발/운영 환경에 따라 다른 로그인 처리
- 운영 환경에서는 OAuth 제공자의 인증 페이지로 리다이렉트

### 2. 인증 상태 확인 (checkAuth)

<details>
<summary>코드 예시</summary>

```typescript:src/shared/api/auth/auth.ts
interface AuthResponse {
  access_token_is_expired: boolean
  refresh_token_is_expired: boolean
}

export const checkAuth = async () => {
  try {
    const response = await apiInstance.get<AuthResponse>('/api/auth/check', {
      withCredentials: true
    })
    
    return !response.access_token_is_expired && !response.refresh_token_is_expired
    
  } catch (error) {
    console.error('Auth check error:', error)
    return false
  }
}
```

</details>

이 함수는:
- 토큰의 만료 여부를 확인
- `withCredentials: true`로 쿠키를 포함하여 요청
- 두 토큰이 모두 유효한 경우에만 인증된 것으로 간주

### 3. Protected Route에서의 인증 검사

<details>
<summary>코드 예시</summary>

```9:37:src/app/routers/ProtectedRoute.tsx
export const ProtectedRoute = ({ children }: ProtectedRouteProps) => {
  const [isChecking, setIsChecking] = useState(true)
  const location = useLocation()
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated)
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus)
  
  useEffect(() => {
    const check = async () => {
      try {
        await checkAuthStatus()
      } catch (error) {
        console.error('인증 확인 실패:', error)
      } finally {
        setIsChecking(false)
      }
    }
    check()
  }, [checkAuthStatus, location])

  if (isChecking) {
    return <div>인증 상태 확인 중...</div>
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />
  }

  return <>{children}</>
}
```

</details>


주요 특징:
- 페이지 진입 시마다 인증 상태 확인
- 로딩 상태 처리
- 미인증 시 로그인 페이지로 리다이렉트

### 4. OAuth 리다이렉트 처리

<details>
<summary>코드 예시</summary>

```1:18:src/app/auth/OAuthRedirect.tsx
import { useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuthStore } from './useAuthStore';

export const OAuthRedirect = () => {
  const navigate = useNavigate();
  const checkAuthStatus = useAuthStore((state) => state.checkAuthStatus);

  useEffect(() => {
    const init = async () => {
      await checkAuthStatus();
      navigate('/');
    };
    init();
  }, [checkAuthStatus, navigate]);

  return <div>로그인 처리중...</div>;
};
```

</details>


이 컴포넌트는:
- OAuth 인증 성공 후 리다이렉트되는 페이지
- 인증 상태를 확인하고 메인 페이지로 이동

## 인증 상태 관리

인증 상태는 Zustand store를 통해 전역적으로 관리됩니다:

<details>
<summary>코드 예시</summary>

```6:50:src/app/auth/useAuthStore.ts
interface AuthStore {
  isAuthenticated: boolean
  login: (provider: string) => void
  logout: () => void
  checkAuthStatus: () => Promise<void>
}

export const useAuthStore = create<AuthStore>((set) => ({
  isAuthenticated: false,
  
  login: async (provider: string) => {
    const isRemote: boolean = import.meta.env.VITE_APP_REMOTE
    const isProduction: boolean = import.meta.env.MODE === 'production'
    console.log('Remote mode:', isRemote)
    console.log('Production mode:', isProduction)
    if (!(isRemote || isProduction)) {
      // MSW 모드
      try {
        console.log('Sending request to MSW endpoint:', `/api/auth/${provider}/login`)
        await apiInstance.get(`/api/auth/${provider}/login`)
        set({ isAuthenticated: true })
      } catch (error) {
        console.error('로그인 실패:', error)
      }
    } else {
      // 리모트 또는 운영 모드
      console.log('Redirecting to:', `${AUTH_URL}/${provider}`)
      window.location.href = `${AUTH_URL}/${provider}`
    }
  },
  
  logout: async () => {
    try {
      await apiInstance.post('/api/auth/logout')
      set({ isAuthenticated: false })
    } catch (error) {
      console.error('로그아웃 실패:', error)
    }
  },
  
  checkAuthStatus: async () => {
    const isAuth = await checkAuth()
    set({ isAuthenticated: isAuth })
  }
}))
```

</details>


주요 기능:
- 인증 상태 저장
- 로그인/로그아웃 처리
- 인증 상태 확인 메서드 제공

## 보안 고려사항

1. **쿠키 보안**
   - HttpOnly 쿠키 사용
   - Secure 플래그 설정 (HTTPS)
   - SameSite 속성 설정

2. **CORS 설정**
   - `withCredentials: true`로 크로스 도메인 쿠키 전송
   - 백엔드의 CORS 설정과 일치하는지 확인

3. **토큰 갱신**
   - Access Token 만료 시 자동 갱신
   - Refresh Token 만료 시 재로그인 요구

## CSS Modules와 SCSS 설정

### 1. 기본 구조

```
src/
├── app/
│   └── styles/
│       ├── _variables.scss    # 전역 변수
│       ├── _mixins.scss      # 믹스인 정의
│       ├── _functions.scss   # SCSS 함수
│       └── main.scss         # 전역 스타일
├── shared/
│   └── styles/
│       └── _common.scss      # 공통 스타일
└── features/
    └── cafe/
        └── styles/
            └── search.module.scss  # 컴포넌트별 모듈
```

### 구조적 특징과 이점

#### 1. 모듈화된 스타일링 시스템

- **스타일 격리**: 각 컴포넌트의 스타일이 독립적으로 관리되어 스타일 충돌 문제 방지
- **유지보수성 향상**: 컴포넌트와 스타일이 1:1로 매핑되어 코드 추적과 수정이 용이
- **재사용성**: 모듈화된 스타일은 다른 프로젝트나 컴포넌트에서 쉽게 재사용 가능

#### 2. 디자인 토큰 시스템

- **일관된 디자인 언어**: 색상, 간격, 타이포그래피 등이 체계적으로 관리
- **테마 관리**: 다크 모드 등 테마 전환이 용이
- **브랜드 아이덴티티**: 브랜드 색상과 스타일의 일관된 적용

## 카페 검색과 카페 정보 저장

### 네이버 API를 사용한 카페 정보 최신화
- 카페 정보 최신화를 위해 검색에 네이버 지역 API를 사용(백엔드 제공)
- 프론트엔드에서는 검색된 카페가 백엔드 DB에 존재하는지 확인 후 저장 요청
- 이러한 방법으로 항상 최신화된 카페 정보를 유지

#### 전체 흐름

1. **검색 흐름**:
- 사용자가 검색어 입력 시 `CafeSearch` 컴포넌트에서 `searchByName` 호출

```172:175:src/pages/CafeSearch.tsx
  useEffect(() => {
    const name = searchParams.get("name");
    searchByName(name).then(setCafes);
  }, [searchParams]); // searchByName 의존성 제거
```


- `useCafeSearch` 훅에서 API 호출 처리

<details>
<summary>코드 예시</summary>

```24:51:src/shared/api/cafe/cafeSearch.ts
  const searchByName = async (name: string | null) => {
    if (!name) {
      return [];
    }

    try {
      const response = await get<SearchResponse>(
        '/api/cafes/search',
        {
          params: { name }
        }
      );

      if (response?.items) {
        return response.items
          .filter(item => item.category?.includes("카페"))
          .map((item, index) => ({
            ...CafeMapper.toICafeDescription(item),
            // id: index + 1 // 이 부분은 서버에서 처리하도록 변경
          }));
      }

      return [];
    } catch (error) {
      console.error('카페 검색 중 오류 발생:', error);
      throw error;
    }
  };
```

</details>


2. **카페 선택 시 흐름**:
- 사용자가 검색 결과에서 카페 선택 시 `handleCafeSelect` 실행

<details>
<summary>코드 예시</summary>

```42:85:src/pages/CafeSearch.tsx
  const handleCafeSelect = async (cafe: ICafeDescription) => {
    try {
      const { cafeId, exist } = await checkCafeExists({
        name: cafe.name,
        mapx: cafe.mapx,
        mapy: cafe.mapy,
      });

      if (typeof cafeId === "undefined") {
        console.error("카페 ID가 정의되지 않았습니다.");
        return;
      }

      let selectedCafeId = cafeId;

      if (!exist) {
        const saveResponse = await saveCafe({
          title: cafe.name,
          category: cafe.category,
          mapx: cafe.mapx,
          mapy: cafe.mapy,
          address: cafe.address,
          roadAddress: cafe.roadAddress,
          link: cafe.link,
        });

        if (saveResponse.cafeId) {
          selectedCafeId = saveResponse.cafeId;
        } else {
          console.error("카페 저장 실패");
          return;
        }
      }

      if (isFromFooter) {
        navigate(`/cafe/${selectedCafeId}`);
        return;
      }

      setSelectedCafe({ cafe, cafeId: selectedCafeId });
    } catch (error) {
      console.error("카페 선택 중 오류 발생:", error);
    }
  };
```

</details>

3. **카페 저장 프로세스**:
- 선택된 카페가 DB에 없으면 저장

```114:122:src/shared/api/cafe/cafe.ts
  const saveCafe = async (params: SaveCafeRequest): Promise<SaveCafeResponse> => {
    try {
      const response = await post<SaveCafeResponse>(`${BASE_URL}`, params);
      return response;
    } catch (error) {
      console.error('카페 저장 중 오류 발생:', error);
      throw error;
    }
  };
```


4. **리뷰 작성으로 이동**:
- 카페 저장 후 리뷰 작성 페이지로 이동

<details>
<summary>코드 예시</summary>

```87:127:src/pages/CafeSearch.tsx
  const handleNewDraft = async (cafe: ICafeDescription, cafeId: number) => {
    try {
      const response = await createDraft({
        cafeId: cafeId,
        rating: 0,
        visitDate: "",
        content: "",
        imageIds: [],
        tagIds: [],
      });

      console.log("Draft 생성:", response);

      await updateDraft({
        id: response.draftReviewId,
        cafe: {
          ...cafe,
          id: cafeId,
        },
        rating: response.rating,
        visitDate: response.visitDate,
        content: response.content,
        imageIds: response.imageIds,
        tags: {
          menu: response.tagIds.filter((id) => id >= 1 && id <= 99),
          interior: response.tagIds.filter((id) => id >= 100),
        },
      });

      // replace: true로 설정하여 현재 /search 페이지를 대체
      navigate("/review/write", {
        replace: true,
        state: { 
          from: "/search",
          preventBack: true
        }
      });
    } catch (error) {
      console.error("Draft 생성 실패:", error);
    }
  };
```

</details>

주요 특징:
1. 개발 환경에서는 더미 데이터 사용 가능
2. 카페 중복 저장 방지를 위한 존재 여부 체크
3. 리뷰 작성 중 임시저장 기능 제공

## 모바일 환경을 고려한 MainLayout 구현

### 뷰포트 높이 계산과 적용

- 모바일 환경, 특히 브라우저 주소창의 동적인 높이 변화에 대응하기 위해 정확한 뷰포트 높이 계산이 필요
- 프로젝트에서는 오래된 브라우저와의 호환성을 위해 자바스크립트를 사용하여 vh를 동적으로 계산하는 방법을 사용

### 1. 동적 뷰포트 높이 설정

MainLayout 컴포넌트에서 실제 뷰포트 높이를 계산하여 CSS 변수로 설정:

<details>
<summary>코드 예시</summary>

```typescript:src/app/layout/mainLayout/MainLayout.tsx
  useEffect(() => {
    const setViewportHeight = () => {
      const vh = window.innerHeight * 0.01;
      document.documentElement.style.setProperty("--vh", `${vh}px`);
    };
    setViewportHeight();
    window.addEventListener("resize", setViewportHeight);
    return () => {
      window.removeEventListener("resize", setViewportHeight);
    };
  }, []);
```

</details>

### 2. SCSS 모듈에서의 높이 적용

계산된 높이를 컴포넌트에 적용하기 위한 스타일링:

<details>
<summary>코드 예시</summary>

```scss:src/app/layout/mainLayout/MainLayout.module.scss
  min-height: 100vh; /* Fallback */
  min-height: calc(var(--vh, 1vh) * 100);
  height: calc(var(--vh, 1vh) * 100);
```

</details>

#### 주요 특징
- useEffect를 사용하여 뷰포트 높이를 계산하고 리사이즈 이벤트를 처리
- SCSS에서 vh 단위와 계산된 CSS 변수를 모두 사용하여 폴백을 포함한 안정적인 높이 설정을 구현

## Zustand를 사용한 네비게이션 처리 

1. **네비게이션 스토어 구조**:
```ts
interface NavigationStore {
  returnPath: string | null;      // 돌아갈 경로 저장
  isFromFooter: boolean;          // 푸터에서 시작된 네비게이션인지 여부
  setReturnPath: (path: string | null) => void;
  setIsFromFooter: (value: boolean) => void;
}
```

2. **사용 예시** - 리뷰 작성 페이지(WriteReview.tsx)에서:
```tsx
const { returnPath, setReturnPath } = useNavigationStore();

useEffect(() => {
  const from = location.state?.from;
  const searchParams = location.state?.searchParams;
  if (from) {
    const returnTo = searchParams ? `${from}${searchParams}` : from;
    setReturnPath(returnTo);
  }
}, [location.state, setReturnPath]);
```

3. **분기 처리**:
- 검색 페이지에서 접근했을 경우 (from: "/search")
- 초안 목록에서 접근했을 경우 (from: "/draft")
- 기타 경로에서 접근했을 경우 기본 경로("/")로 리다이렉션

4. **상태 보존**:
- 페이지 이동 시에도 returnPath가 유지됨
- 리뷰 작성 완료 후 원래 있던 페이지로 복귀 가능

이러한 방식으로 복잡한 네비게이션 흐름을 전역적으로 관리하면서 일관된 사용자 경험을 제공합니다.

## Zustand 상태 관리 라이브러리 활용

### 1. 주요 스토어 구성

#### 1.1 리뷰 초안 스토어
```typescript
export const useReviewDraftStore = create<ReviewDraftStore>()(
  persist(
    (set) => ({
      draft: initialDraft,
      updateDraft: (updates) => 
        set((state) => ({
          draft: { ...state.draft, ...updates }
        })),
      clearDraft: (preserveFields = []) => set((state) => ({
        draft: {
          ...initialDraft,
          ...Object.fromEntries(
            preserveFields.map(field => [field, state.draft[field]])
          )
        }
      })),
    }),
    {
      name: 'review-draft',
      storage: createJSONStorage(() => localStorage),
    }
  )
);
```

주요 특징:
- localStorage를 통한 상태 유지
- 타입 안전성 보장
- 부분 업데이트 지원
- 선택적 필드 보존 가능

#### 1.2 초안 카운터 스토어
```typescript
interface DraftCountStore {
  count: number;
  setCount: (count: number) => void;
}

export const useDraftCountStore = create<DraftCountStore>((set) => ({
  count: 0,
  setCount: (count: number) => set({ count }),
}));
```

### 2. 컴포넌트 간 상태 공유

#### 2.1 props drilling 해결
기존에는 AppRouter → MainLayout → Header → DraftCounter로 이어지는 복잡한 props 전달이 필요했으나, Zustand를 통해 직접 상태 접근이 가능해짐:

```typescript
// DraftCounter.tsx
const DraftCounter = () => {
  const count = useDraftCountStore((state) => state.count);
  return count > 0 ? <span>작성중 {count}</span> : null;
};
```

#### 2.2 실시간 상태 동기화
DraftList에서 초안 목록이 변경될 때마다 카운터가 자동으로 업데이트됨:

```typescript
// DraftList.tsx
useEffect(() => {
  if (draftListQuery.data) {
    setCount(draftListQuery.data.length);
  }
}, [draftListQuery.data, setCount]);
```

### 3. 도입 효과

1. **개발 생산성 향상**
   - 보일러플레이트 코드 최소화
   - 직관적인 상태 업데이트 API
   - TypeScript 지원

2. **성능 최적화**
   - 필요한 컴포넌트만 리렌더링
   - 불필요한 API 호출 감소
   - 효율적인 상태 업데이트

3. **코드 품질**
   - 중앙화된 상태 관리
   - 명확한 데이터 흐름
   - 컴포넌트 간 결합도 감소