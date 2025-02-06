## 트러블슈팅: API 무한 호출 문제

### 문제 상황

카페 검색 및 정보 저장 과정에서 API가 무한히 호출되는 현상이 발생했습니다:

```typescript
// 문제가 된 코드
const CafeSearchComponent = () => {
  const [cafes, setCafes] = useState([]);
  
  const searchCafes = async (name) => {
    const response = await get(`/api/cafes/search?name=${name}`);
    setCafes(response.items);
  };

 useEffect(() => {
    searchCafes(searchParams.get("name"));
  }, [searchCafes]); // searchCafes 함수가 의존성으로 포함됨
};
```

### 원인 분석

1.  **함수 재생성 문제**
    *   컴포넌트가 리렌더링될 때마다 `searchCafes` 함수가 새로 생성됨
    *   JavaScript에서 함수는 객체로 취급되어 매번 새로운 참조값 할당
    *   useEffect의 의존성 배열에 포함된 함수의 참조가 계속 변경됨
2.  **무한 루프 발생 시나리오**:
    ```plaintext
    1. 컴포넌트 렌더링
    2. searchCafes 함수 새로 생성 (새로운 메모리 주소)
    3. useEffect가 의존성 변경 감지
    4. API 호출 및 setCafes 실행
    5. 상태 업데이트로 인한 리렌더링
    6. 1번으로 돌아가 반복
    ```

### 해결 방안

**useCallback을 통한 함수 메모이제이션**
    ```typescript
    const CafeSearchComponent = () => {
      const [cafes, setCafes] = useState([]);
      
      const searchCafes = useCallback(async (name) => {
        const response = await get(`/api/cafes/search?name=${name}`);
        setCafes(response.items);
      }, [get]); // get 함수만 의존성으로 포함
    
      useEffect(() => {
        searchCafes(searchParams.get("name"));
      }, [searchCafes]);
    };
    ```

### 추가 최적화
1.  **API 훅 최적화**
- API 호출 함수들을 custom hook으로 분리하여 관리
    ```typescript
    export const useCafeSearch = () => {
      const { get } = useApi();
    
      const searchByName = useCallback(async (name: string | null) => {
        if (!name) return [];
        
        try {
          const response = await get<SearchResponse>(
            '/api/cafes/search',
            { params: { name } }
          );
          return response?.items || [];
        } catch (error) {
          console.error('카페 검색 중 오류 발생:', error);
          throw error;
        }
      }, [get]);
    
      return { searchByName };
    };
    ```

  - API 관련 로직이 한 곳에서 관리됨
  - 재사용성이 높아짐
  - 컴포넌트의 복잡도가 감소

2.  **컴포넌트 내 effect 최적화**
- useEffect의 의존성 배열을 최소화하고 필요한 경우에만 effect가 실행
    ```typescript
    useEffect(() => {
      const name = searchParams.get("name");
      if (name) {
        searchByName(name).then(setCafes);
      }
    }, [searchParams]); // searchByName 의존성 제거
    ```

  - effect가 실제로 필요할 때만 실행됨
  - 불필요한 API 호출이 줄어듦
  - 컴포넌트의 동작이 더 예측 가능해짐