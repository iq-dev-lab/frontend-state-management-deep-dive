# 전역 상태에 서버 데이터 안티패턴

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Redux/Zustand에 서버 응답을 수동 캐싱하면 발생하는 *구체적 문제* 4가지는 무엇인가? (무효화 누락, 중복 요청, 진부화 추적 불가, 로딩 보일러플레이트)
- 같은 데이터를 두 컴포넌트가 동시에 fetch할 때, 일반 전역 store는 *왜 중복을 자동 제거 못하는가*?
- React Query/SWR/RTK Query가 *분리하는* 근본 이유는 무엇이며, 이들이 가져간 책임을 다시 store가 가져갈 수는 없는가?
- "클라이언트 상태만 전역 store에" 원칙은 어떤 종류의 상태에 적용되는가?
- 이미 store에 서버 데이터가 많이 쌓인 코드베이스를 점진적으로 분리하는 마이그레이션 경로는?

---

## 🔍 왜 이게 존재하는가

### 문제: store에 서버 데이터를 손으로 캐싱하는 흔한 코드

```typescript
// ❌ Redux/Zustand에 직접 서버 데이터 보관
const slice = createSlice({
  name: 'users',
  initialState: { entities: {}, loading: false, error: null },
  reducers: {
    fetchUsersStart(state) { state.loading = true; state.error = null; },
    fetchUsersSuccess(state, action) { state.entities = action.payload; state.loading = false; },
    fetchUsersError(state, action) { state.error = action.payload; state.loading = false; },
  },
});

function UsersPage() {
  const dispatch = useDispatch();
  const { entities, loading, error } = useSelector(s => s.users);

  useEffect(() => {
    dispatch(fetchUsersStart());
    api.getUsers()
      .then(data => dispatch(fetchUsersSuccess(data)))
      .catch(err => dispatch(fetchUsersError(err)));
  }, [dispatch]);

  // ... 로딩/에러/표시 분기
}
```

이 패턴은 *모든 엔티티마다* 반복됩니다. 5개 엔티티 = 5개 slice × 3개 액션 = 15개 reducer case. 그리고 다음 문제들이 *모두* 추가로 등장합니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 무효화 누락

```typescript
// ❌ 사용자가 user를 수정했는데 다른 화면이 옛 데이터
function EditUser() {
  const updateUser = async (u: User) => {
    await api.updateUser(u);
    dispatch(updateUserSuccess(u));  // ← 이 화면 user는 업데이트
    // 하지만 UserList 화면의 캐시는 옛 데이터 그대로
    // → 다른 화면 가서 새로고침해야 보임
  };
}
```

서버 변경 → 어떤 캐시를 무효화해야 하는지 *수동으로* 추적해야 합니다. 5개 엔티티 사이에 관계가 있으면 폭발합니다. (User 수정 → User 캐시 + UserList 캐시 + 해당 User가 포함된 Team 캐시 ...)

### Before 2: 중복 요청

```tsx
// ❌ 같은 페이지에 같은 데이터를 두 컴포넌트가 필요
function Header() {
  const user = useSelector(s => s.user.data);
  const dispatch = useDispatch();
  useEffect(() => { if (!user) dispatch(fetchUser()); }, []);
  // ...
}

function Sidebar() {
  const user = useSelector(s => s.user.data);
  const dispatch = useDispatch();
  useEffect(() => { if (!user) dispatch(fetchUser()); }, []);
  // ↑ 거의 동시에 마운트되면 fetch가 2번 발생할 수 있음
  // (state.user.data가 둘 다 null인 동안)
}
```

`if (!user)` 가드만으로는 race condition을 완전히 막을 수 없습니다. 진행 중 플래그(loading)까지 동기화해야 하는데, 그러면 첫 컴포넌트가 loading=true 세팅 → 두 번째 컴포넌트는 fetch 안 함 → 첫 컴포넌트의 fetch가 실패하면 두 번째도 영원히 데이터 없음 등의 코너 케이스가 줄줄이 따라옵니다.

### Before 3: 진부화 추적 불가

```typescript
// ❌ "이 데이터 얼마나 오래된 거지?" 답할 수 없음
function Dashboard() {
  const stats = useSelector(s => s.stats);
  // → stats는 5분 전 데이터? 1시간 전? 모름
  // → 자동 갱신이 필요한가? 어떤 기준으로?
  // → 백그라운드에서 다시 가져와야 하나? 언제?
  return <Stats data={stats} />;
}
```

서버 데이터의 본질(Ch6-01)은 "캐시는 항상 진부해질 수 있다"입니다. *언제 가져왔는지* 추적하지 않으면 *언제 다시 가져올지* 결정할 수 없습니다. Redux store에 timestamp를 매번 같이 넣는 것은 가능하지만, 그러면 캐시 시스템을 *손으로 다시 만드는 것*입니다.

### Before 4: 로딩/에러 보일러플레이트 폭발

```typescript
// ❌ 모든 엔티티에 같은 loading/error/lastFetchedAt 필드 반복
interface UsersState { entities: ...; loading: boolean; error: ...; lastFetchedAt: ...; }
interface PostsState { entities: ...; loading: boolean; error: ...; lastFetchedAt: ...; }
interface CommentsState { entities: ...; loading: boolean; error: ...; lastFetchedAt: ...; }
// → 같은 패턴을 N번 정의

// + 각 컴포넌트에서:
if (loading) return <Spinner />;
if (error) return <Error />;
// → N개 화면에 같은 분기
```

같은 패턴이 반복되면 추상화해야 한다는 신호입니다. React Query/RTK Query는 정확히 이 추상화입니다.

---

## ✨ 올바른 이해와 사용

### After: 서버 상태는 라이브러리에, 클라이언트 상태만 store에

```tsx
// 서버 상태 → React Query
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function UsersPage() {
  const { data: users, isLoading } = useQuery({
    queryKey: ['users'],
    queryFn: () => api.getUsers(),
  });
  if (isLoading) return <Spinner />;
  return <UserList users={users!} />;
}

function EditUser() {
  const queryClient = useQueryClient();
  const mutation = useMutation({
    mutationFn: api.updateUser,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
    // → 자동 무효화 → 모든 'users' 캐시 화면이 백그라운드 refetch
  });
  // ...
}

// 클라이언트 상태 → Zustand (예: UI 모달, 폼 진행 상태, 인증 토큰)
import { create } from 'zustand';
export const useUiStore = create<UiState>((set) => ({
  modalOpen: false,
  openModal: () => set({ modalOpen: true }),
  closeModal: () => set({ modalOpen: false }),
}));
```

| 책임 | 도구 |
|---|---|
| 서버 데이터 캐싱·동기화 | React Query / RTK Query / SWR |
| 인증 토큰, 사용자 세션 | 전역 store (Zustand/RTK) |
| UI 상태 (모달, 사이드바, 토스트 큐) | 전역 store 또는 로컬 useState |
| 폼 진행 상태 (다단계 폼) | 로컬 useState 또는 useReducer |
| URL 상태 (필터, 페이지) | URL params (router) |
| 사용자 환경설정 (테마, 언어) | 전역 store + localStorage 영속화 |

---

## 🔬 내부 동작 원리

### 1. 왜 일반 store는 중복 요청을 자동 제거 못하는가

```
일반 store가 가진 것:
  - 현재 값
  - subscribe / notify

일반 store가 갖지 않은 것:
  - "이 키로 진행 중인 Promise" 추적
  - 동일 요청 dedup
  - 캐시 timestamp
  - stale 판정

→ 이 기능을 손으로 구현하면 결국 React Query를 다시 짜는 것
```

React Query 내부에는 `QueryCache`가 있고, 같은 queryKey로 동시 요청이 오면 *진행 중인 Promise를 공유*합니다. 일반 Redux store에 이걸 만들려면 별도 미들웨어가 필요합니다.

### 2. RTK Query가 같은 문제를 푸는 방식

```typescript
// RTK Query 내부 (개념적)
class QueryCache {
  private entries = new Map<string, CacheEntry>();
  private inflight = new Map<string, Promise<any>>();

  async fetch(queryKey, fetcher) {
    if (this.inflight.has(queryKey)) {
      return this.inflight.get(queryKey);  // dedup
    }
    const promise = fetcher();
    this.inflight.set(queryKey, promise);
    try {
      const data = await promise;
      this.entries.set(queryKey, { data, fetchedAt: Date.now() });
      return data;
    } finally {
      this.inflight.delete(queryKey);
    }
  }

  isStale(queryKey, staleTime) {
    const entry = this.entries.get(queryKey);
    if (!entry) return true;
    return Date.now() - entry.fetchedAt > staleTime;
  }
}
```

RTK Query도 Redux store 위에 만들어졌지만 *별도 슬라이스 + 미들웨어*로 캐시 로직을 캡슐화합니다. 즉, "Redux에 서버 데이터를 넣지 말라"가 아니라 **"서버 데이터를 *손으로* 캐싱하지 말라, 캐시 라이브러리에 맡겨라"**가 정확한 표현입니다.

### 3. 무효화 그래프

```
React Query:
  queryClient.invalidateQueries({ queryKey: ['users'] })
  → ['users', 1], ['users', 2], ['users', 'list'] 등 prefix 매치 캐시 모두 stale 표시
  → 화면에 살아있는 (mounted) 쿼리는 즉시 백그라운드 refetch
  → 화면에 없으면 마운트 시 refetch

RTK Query:
  tagTypes + providesTags + invalidatesTags로 의존성 선언
  mutation의 invalidatesTags가 매치된 모든 캐시 무효화

수동 구현 (Redux/Zustand 직접):
  invalidate 액션 일일이 만들고
  관련 슬라이스를 일일이 reducer로 처리
  새 관계 생길 때마다 무효화 누락 가능
```

### 4. RSC(React Server Components) 환경에서의 변화

```tsx
// Next.js App Router — 서버에서 fetch
export default async function UsersPage() {
  const users = await fetch('https://api.example.com/users').then(r => r.json());
  return <UserList users={users} />;
}
```

RSC에서 첫 fetch는 서버에서 일어나고 결과가 HTML로 와서 *클라이언트에 fetch 자체가 없습니다*. 클라이언트 측 상태 라이브러리에 서버 데이터를 넣을 이유가 더더욱 줄어듭니다. mutation 이후 갱신은 `revalidatePath` / `revalidateTag`로 서버에서 처리.

이 시대에 "Redux에 서버 데이터" 패턴은 *진짜 안티패턴*이 됩니다.

### 5. 점진적 마이그레이션 경로

```
기존: store에 서버 데이터가 잔뜩 들어있는 코드베이스

Step 1. React Query 도입 (전체 Provider 래핑)
Step 2. 가장 stale 문제가 큰 화면부터 useQuery로 전환
        → Redux slice는 일단 유지 (이중 캐시 잠시 허용)
Step 3. mutation도 React Query로 전환, 관련 invalidateQueries 정리
Step 4. 옛 slice의 데이터를 더 이상 읽는 곳이 없으면 slice 제거
Step 5. 남은 slice는 진짜 클라이언트 상태인지 검토
        → UI 상태 → Context 또는 Zustand로 옮기는 것 고려
        → 인증·테마 등은 그대로

병행 도구:
  - dependency-cruiser로 옛 slice import 추적
  - 코드 리뷰에서 "이거 클라 상태 맞아요?" 질문
  - ESLint rule (커스텀)로 신규 useSelector(s => s.[서버 슬라이스])  경고
```

---

## 💻 실전 실험

### 실험 1: dedup 효과 측정

```tsx
// React Query
function App() {
  return (
    <>
      <Header /> {/* useQuery(['user'], fetchUser) */}
      <Sidebar /> {/* useQuery(['user'], fetchUser) */}
      <Footer /> {/* useQuery(['user'], fetchUser) */}
    </>
  );
}

// Network 탭 → 'user' 요청 1번
// (셋 다 같은 캐시 인스턴스 공유)

// vs 손으로 만든 store + useEffect fetch
// → 가드 잘못 들어가면 3번 요청 가능
```

### 실험 2: 무효화 동작

```tsx
const queryClient = useQueryClient();

const { mutate } = useMutation({
  mutationFn: api.deleteUser,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] });
    // 또는 더 세밀하게:
    // queryClient.setQueryData(['users'], (old) => old.filter(u => u.id !== deletedId));
  },
});

// 사용자 삭제 → users 캐시 모두 stale 표시
// → 현재 마운트된 useQuery(['users'])는 자동 refetch
// → 다른 탭/화면도 일관성 유지
```

### 실험 3: timestamp 추적과 백그라운드 refetch

```tsx
const { data, dataUpdatedAt, isStale } = useQuery({
  queryKey: ['dashboard'],
  queryFn: fetchDashboard,
  staleTime: 30_000,  // 30초 후 stale
});

console.log('마지막 fetch:', new Date(dataUpdatedAt).toLocaleString());
console.log('stale 여부:', isStale);

// 자동: stale 상태에서 윈도우 포커스/리커넥트/마운트 시 refetch
// 별도 구현 없이 자동
```

---

## 📊 리렌더·번들 비교

```
같은 화면 5개 데이터 fetch 시:

손으로 Redux 캐싱:
  코드 줄 수    : ~300줄 (slice + thunk + 컴포넌트 분기)
  중복 요청 방지: 가드 직접 구현
  무효화        : 액션 분기 직접 (관계 누락 위험)
  진부화 추적   : 없음 (수동 timestamp 필요)
  loading/error: 컴포넌트마다 반복 분기

React Query:
  코드 줄 수    : ~50줄
  중복 요청 방지: 자동 (queryKey 기반 dedup)
  무효화        : invalidateQueries 한 줄
  진부화 추적   : 자동 (staleTime/gcTime)
  loading/error: useQuery 반환값으로 통일

번들 크기 (gzip):
  @tanstack/react-query  : ~13KB
  rtk-query (RTK에 포함) : RTK 본체에 포함
  swr                    : ~5KB
```

리렌더 정밀도: 셋 다 비슷 — 해당 쿼리를 구독한 컴포넌트만 갱신.

---

## 🤔 트레이드오프

```
서버 상태를 라이브러리에 맡길 때 (권장):
  ✅ 보일러플레이트 대폭 감소
  ✅ dedup, 무효화, 진부화 처리 표준화
  ✅ stale-while-revalidate, 백그라운드 갱신, 재시도 자동
  ✅ 낙관적 업데이트 표준 패턴
  ❌ 학습 추가 (queryKey 설계, invalidation 그래프)
  ❌ 번들 추가 (~13KB)
  ❌ 디버깅 도구(Devtools)는 따로 봐야 함

전역 store에 서버 데이터를 두는 *합리적* 케이스 (예외):
  - 시간 여행 디버깅에서 서버 데이터까지 봐야 할 때
    → RTK Query (Redux store 위에서 동작)
  - 매우 작은 앱에서 fetch가 1~2번만 (라이브러리 무게 과함)
    → useSWR이나 단순 useEffect로 충분
  - 오프라인 우선 앱에서 서버 데이터를 *클라이언트 진실의 원천*으로
    삼을 때 (드물지만 존재)

React Query vs RTK Query vs SWR:
  React Query : 가장 풍부한 API, 표준에 가까움
  RTK Query   : Redux 위에 있어 기존 Redux 코드와 자연스러움
  SWR         : 가장 가벼움, 단순 케이스에 깔끔

Next.js App Router 환경:
  - 첫 fetch는 RSC에서 (서버)
  - 클라이언트 캐시는 React Query 또는 SWR로
  - "Redux + 서버 데이터" 조합은 점점 더 부자연스러움
```

---

## 📌 핵심 정리

```
서버 상태를 store에 손으로 넣을 때 4대 문제
─────────────────────────────────────────────────────
1. 무효화 누락 — 어떤 캐시를 갱신할지 일일이 추적
2. 중복 요청   — 동일 데이터 멀티 fetch 가드 어려움
3. 진부화 추적 불가 — timestamp 없으면 갱신 결정 못함
4. 로딩 보일러플레이트 — 모든 엔티티에 같은 패턴 반복

해법: 책임 분리
─────────────────────────────────────────────────────
서버 데이터 → React Query / RTK Query / SWR
클라이언트 상태 → 전역 store(작게) + 로컬 useState
URL 상태 → 라우터
환경설정 → store + 영속화

올바른 매핑
─────────────────────────────────────────────────────
useQuery       : 읽기 (캐시, dedup, 자동 refetch)
useMutation    : 쓰기 (invalidate 또는 setQueryData)
queryClient    : 캐시 조작 (외부에서 invalidate 등)

RTK Query vs React Query
─────────────────────────────────────────────────────
이미 Redux 사용 중   → RTK Query
새 프로젝트          → React Query (보통)

마이그레이션 경로
─────────────────────────────────────────────────────
1) React Query 도입 + Provider
2) 화면별로 useQuery 전환 (옛 slice 잠시 공존)
3) mutation 전환, invalidate 정리
4) 옛 slice 제거 (안 쓰이는 것 확인 후)
5) 남은 store는 진짜 클라이언트 상태인지 검토

RSC 시대
─────────────────────────────────────────────────────
첫 fetch는 서버, 클라 캐시는 React Query
"Redux에 서버 데이터" 패턴은 점점 더 안티가 됨
```

---

## 🤔 생각해볼 문제

**Q1.** RTK Query는 Redux store 위에 만들어졌다. 그렇다면 "Redux에 서버 데이터를 넣지 말라"는 표현은 부정확한가? RTK Query를 쓸 때 store에는 서버 데이터가 *없는가*?

**Q2.** Next.js App Router의 RSC가 첫 fetch를 서버에서 한다면, 클라이언트 React Query는 *언제* 필요한가? RSC만으로 충분한 경우와 그렇지 않은 경우는?

**Q3.** 인증 토큰이 새로 발급되면 토큰이 필요한 *모든* useQuery 캐시가 무효화되어야 할 수 있다. 이 시나리오를 React Query로 어떻게 처리하는가? "모든 캐시"를 무효화하는 게 적절한가?

> 💡 **해설**
>
> **Q1.** 표현이 정확하려면 "수동으로 서버 데이터를 store에 넣지 말라"라고 해야 한다. RTK Query는 Redux store에 캐시 데이터를 보관하지만, 그 캐시는 *RTK Query의 슬라이스 내부*에서 관리되며 사용자가 직접 reducer를 쓰지 않는다. queryKey 기반 dedup, tag 기반 무효화, lifecycle 자동화가 모두 라이브러리에 캡슐화된다. 즉, store에 "데이터가 있다"가 문제가 아니라 "사용자가 직접 캐시 인프라를 작성한다"가 문제였다. RTK Query는 그 인프라를 자동화한 라이브러리다.
>
> **Q2.** RSC만으로 충분한 경우: (1) 페이지 로드 후 데이터가 바뀌지 않거나 사용자가 새로고침으로 충분, (2) mutation이 거의 없는 readonly 화면, (3) `revalidatePath`/`revalidateTag`로 서버 측에서 무효화 처리. React Query가 필요한 경우: (1) *클라이언트에서* mutation 후 즉시 갱신이 필요 (낙관적 업데이트 포함), (2) 백그라운드 자동 refetch (윈도우 포커스 등), (3) 사용자 인터랙션에 따른 동적 쿼리(검색, 필터), (4) WebSocket이나 polling 등 *클라이언트 발생 변경*. 결론: RSC는 *초기 데이터*에 최적, React Query는 *클라이언트 상태로서의 서버 데이터*에 최적. 둘은 보완이지 대체가 아니다.
>
> **Q3.** 표준 패턴은 `queryClient.invalidateQueries()` 인자 없이 호출 → 모든 캐시 무효화. 단, "모든 캐시 무효화"는 *과한* 경우가 많다 — 인증과 무관한 정적 데이터도 다시 가져온다. 더 정교한 방법: queryKey에 *사용자 ID*를 포함시키면(`['users', userId, ...]`) 다른 사용자로 전환 시 이전 사용자의 캐시는 자연스럽게 무관한 것이 된다. 또는 토큰 갱신 후 무효화할 prefix 목록을 명시(`invalidateQueries({ queryKey: ['protected'] })`). React Query는 queryKey가 *데이터의 정체성*을 표현하도록 설계됐기 때문에, key 설계가 정교할수록 이런 시나리오가 깔끔해진다.

---

<div align="center">

**[⬅️ 이전: 낙관적 업데이트](./04-optimistic-updates.md)** | **[🏠 홈으로](../README.md)** | **[다음: 패러다임 종합 비교 ➡️](../comparison-and-choice/01-paradigm-comparison.md)**

</div>
