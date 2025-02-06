## ApiInstance와 useApi 훅을 통한 API 통신 처리

*   중앙화된 API 통신 관리를 위해 ApiInstance 클래스와 useApi 커스텀 훅 구현
*   타입 안전성이 보장된 API 통신 로직 구현

### 1\. ApiInstance 클래스 구현

중앙화된 API 설정과 요청 처리를 위한 클래스 구현:

```typescript
class ApiInstance {
  private axios: AxiosInstance;
  private naverAxios: AxiosInstance;

 constructor() {
    this.axios = axios.create({
      baseURL: API_URL,
      timeout: 120000,
      withCredentials: true,
      headers: {
        "Content-Type": "application/json",
      }
    });

   this.naverAxios = axios.create({
      baseURL: NAVER_API_URL,
      timeout: 120000,
      headers: {
        "X-Naver-Client-Id": import.meta.env.NAVER_CLIENT_ID,
        "X-Naver-Client-Secret": import.meta.env.NAVER_CLIENT_SECRET,
      },
    });
  }
}
```

#### 주요 특징

1.  환경별 API URL 설정 자동화
2.  CSRF 토큰 처리
3.  타임아웃 및 인증 설정 통합 관리

### 2\. useApi 커스텀 훅 구현

컴포넌트에서 API 통신을 쉽게 처리할 수 있는 커스텀 훅 제공:

<details>
<summary>코드 예시</summary>

```typescript
export function useApi<T>(initialState?: T) {
  const [state, setState] = useState<ApiState<T>>({
    data: initialState || null,
    isLoading: false,
    error: null
  });

 const request = useCallback(async <R = T>(
    method: HttpMethod,
    endpoint: string,
    config?: {
      data?: unknown
      params?: unknown
      headers?: Record<string, string>
    },
    apiOptions?: UseApiOptions<R>
  ) => {
    setState(prev => ({ ...prev, isLoading: true, error: null }));
    // ... 요청 처리 로직
  }, []);
}
```

</details>

### 4\. 도입 효과

1.  **개발 생산성 향상**
    *   반복적인 API 설정 코드 제거
    *   일관된 에러 처리
    *   타입 안전성 보장
2.  **유지보수성 개선**
    *   API 설정의 중앙화된 관리
    *   환경별 설정 자동화
    *   명확한 에러 처리 구조
3.  **보안성 강화**
    *   CSRF 보호
    *   인증 정보 통합 관리
    *   환경변수를 통한 민감정보 관리
4.  **사용자 경험 개선**
    *   로딩 상태 자동 관리
    *   일관된 에러 피드백
    *   타임아웃 처리

주요 특징:

1.  TypeScript를 활용한 타입 안전성 보장
2.  환경별 자동 설정 적용
3.  API 요청 상태 관리 자동화
4.  중복 코드 최소화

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