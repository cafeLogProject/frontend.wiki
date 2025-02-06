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