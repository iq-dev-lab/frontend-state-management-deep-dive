# 무엇이 '상태'인가 — UI · 클라이언트 · 서버 · URL 상태의 구분

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "상태"라는 단어를 우리는 왜 4가지로 쪼개야 하는가?
- 서버에서 받은 데이터를 `useState`나 Redux에 넣는 것이 왜 안티패턴인가?
- URL이 상태의 한 종류라는 말은 무슨 뜻인가?
- "진실의 원천(source of truth)"이 다르다는 것이 실무에 어떤 영향을 미치는가?
- 모달이 열린 상태를 전역 store에 두면 왜 문제가 생기는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "상태"라는 단어는 너무 많은 것을 의미한다

프론트엔드에서 "상태(state)"라는 말은 마치 모든 변하는 값을 가리키는 만능 단어처럼 쓰인다. 그러나 실제로는 성격이 완전히 다른 4가지를 한 단어로 부르고 있을 뿐이다.

```
"상태" = ?
  ├─ 모달이 열렸는지 (UI 상태)
  ├─ 폼에 입력한 값 (클라이언트 상태)
  ├─ 사용자 프로필 데이터 (서버 상태)
  └─ 현재 필터가 ?status=active 인지 (URL 상태)
```

이 네 가지는 *소유자*가 다르고 *진실의 원천*이 다르다. 그래서 같은 도구로 다루면 반드시 어딘가 깨진다.

```typescript
// 모두 "상태"라는 한 단어로 묶인다. 하지만 본질은 전혀 다르다.
const [isModalOpen, setIsModalOpen] = useState(false);   // UI
const [cart, setCart] = useState<CartItem[]>([]);        // Client
const [user, setUser] = useState<User | null>(null);     // Server (잘못된 위치)
const status = new URLSearchParams(location.search).get('status'); // URL
```

위 코드에서 `user`만 유독 어색하다. 왜일까? `user`의 진실의 원천은 **서버**이지, 이 컴포넌트가 아니기 때문이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 서버 데이터를 Redux에 수동 캐싱

```typescript
// ❌ 서버 응답을 Redux에 통째로 박아 넣고 직접 동기화 시도
const usersSlice = createSlice({
  name: 'users',
  initialState: { list: [], loading: false, error: null },
  reducers: {
    fetchStart(state) { state.loading = true; },
    fetchSuccess(state, action) {
      state.list = action.payload;  // ❌ 캐시 무효화, 재검증, 중복 요청 처리 모두 직접 구현해야 함
      state.loading = false;
    },
    fetchError(state, action) { state.error = action.payload; },
  },
});

// ❌ 컴포넌트마다 fetch를 트리거. 동일 데이터를 N번 요청.
function UserList() {
  const dispatch = useDispatch();
  useEffect(() => {
    dispatch(fetchStart());
    fetch('/api/users').then(r => r.json()).then(d => dispatch(fetchSuccess(d)));
  }, []);
  // ...
}
```

이 코드의 진짜 문제는 "Redux를 쓴 것"이 아니라, **서버 상태의 본질**(원격 진실, 캐시, stale, 재검증, 동시 요청 dedup)을 우리가 직접 구현하고 있다는 점이다.

### Before 2: 모달 열림 여부를 전역 store로 끌어올림

```typescript
// ❌ 단순 UI 상태를 글로벌하게 다룸
const useUIStore = create((set) => ({
  isLoginModalOpen: false,
  isCartDrawerOpen: false,
  isSettingsPanelOpen: false,
  isNotificationPanelOpen: false,
  // ... 화면이 늘어날 때마다 한 줄씩 늘어남
  openLoginModal: () => set({ isLoginModalOpen: true }),
  closeLoginModal: () => set({ isLoginModalOpen: false }),
}));
```

문제: 모달의 *소유자*는 그 모달을 띄우는 컴포넌트다. 다른 화면에서 알 필요가 없는 정보를 전역에 두면, store는 빠르게 "잡동사니 가방"이 된다.

### Before 3: URL에 있어야 할 정보를 useState에 둠

```typescript
// ❌ 필터/정렬/페이지 같은 정보를 컴포넌트 로컬에만 둠
function ProductList() {
  const [filter, setFilter] = useState('all');
  const [sort, setSort] = useState('newest');
  const [page, setPage] = useState(1);
  // ❌ 사용자가 URL 공유 → 동일 화면 재현 불가
  // ❌ 뒤로가기 → 상태 사라짐
  // ❌ 새로고침 → 초기값으로 리셋
}
```

---

## ✨ 올바른 이해와 사용

### After: 4가지 상태를 각각 맞는 도구로 분리

```typescript
// ✅ UI 상태 — 로컬 useState
function ProductCard({ product }: { product: Product }) {
  const [isHovered, setIsHovered] = useState(false);
  return (
    <div onMouseEnter={() => setIsHovered(true)}>
      {isHovered && <QuickActions product={product} />}
    </div>
  );
}

// ✅ 클라이언트 상태 — 도메인 로직 store (Zustand/Jotai)
const useCartStore = create<CartState>((set) => ({
  items: [],
  add: (item) => set((s) => ({ items: [...s.items, item] })),
  remove: (id) => set((s) => ({ items: s.items.filter(i => i.id !== id) })),
}));

// ✅ 서버 상태 — React Query / SWR (캐시·재검증 라이브러리에 위임)
function useUser(id: string) {
  return useQuery({
    queryKey: ['user', id],
    queryFn: () => fetch(`/api/users/${id}`).then(r => r.json()),
    staleTime: 60_000,
  });
}

// ✅ URL 상태 — useSearchParams / nuqs
function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const filter = searchParams.get('filter') ?? 'all';
  const setFilter = (f: string) => setSearchParams({ filter: f });
}
```

핵심: **소유자와 진실의 원천이 다르면, 도구가 달라야 한다.**

---

## 🔬 내부 동작 원리

### 1. 진실의 원천(Source of Truth) 관점

각 상태 종류는 "그 값이 진짜로 어디에 살고 있는가"가 다르다.

| 종류 | 소유자 | 진실의 원천 | 동기화 방향 |
|------|--------|-------------|--------------|
| UI 상태 | 그 컴포넌트 | 컴포넌트 메모리 | 단방향 (없음) |
| 클라이언트 상태 | 앱 전체/도메인 모듈 | 메모리 store | 양방향 가능 |
| 서버 상태 | **서버** | 원격 DB | 서버 → 클라이언트 (캐시) |
| URL 상태 | **브라우저 URL bar** | `location.search` | 브라우저 ↔ 앱 |

서버 상태를 `useState`에 넣는 순간, 우리는 *서버가 가진 진실*의 *복사본*을 손에 들고 있다. 그 복사본이 언제 stale 해지는지, 누가 invalidate 하는지를 직접 구현해야 한다.

### 2. UI 상태가 로컬이어야 하는 이유

UI 상태는 보통 "이 화면 이 컴포넌트만 아는" 정보다. 전역으로 끌어올리면 두 가지 비용이 발생한다.

- **리렌더 범위 폭발**: 글로벌 store의 한 필드가 바뀌면 그 store를 구독하는 모든 컴포넌트가 다시 평가된다.
- **컴포넌트 재사용성 파괴**: `LoginModal`이 글로벌 `isLoginModalOpen`을 읽는 순간, 한 화면에 두 개를 띄울 수 없다.

```typescript
// ✅ UI 상태는 그 컴포넌트가 소유
function Modal({ children }: { children: ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);
  // 한 페이지에 여러 개 — 각자 독립적으로 동작
}
```

### 3. 서버 상태의 특수성

서버 상태는 클라이언트 상태와 본질이 다르다.

- **비동기**: 가져오는 데 시간이 걸린다.
- **stale 됨**: 내가 들고 있는 값이 더 이상 정답이 아닐 수 있다.
- **공유됨**: 다른 사용자가 같은 데이터를 바꾸고 있다.
- **중복 요청 위험**: 여러 컴포넌트가 동시에 같은 데이터를 요청.

```typescript
// React Query가 해주는 일을 직접 만든다면...
class ServerCache {
  private cache = new Map<string, { data: unknown; ts: number }>();
  private inflight = new Map<string, Promise<unknown>>();
  private subscribers = new Map<string, Set<() => void>>();

  async fetch(key: string, fn: () => Promise<unknown>, staleTime: number) {
    const cached = this.cache.get(key);
    if (cached && Date.now() - cached.ts < staleTime) return cached.data;
    if (this.inflight.has(key)) return this.inflight.get(key); // dedup
    const p = fn().then((data) => {
      this.cache.set(key, { data, ts: Date.now() });
      this.inflight.delete(key);
      this.subscribers.get(key)?.forEach((cb) => cb());
      return data;
    });
    this.inflight.set(key, p);
    return p;
  }
}
```

이 정도를 매번 손으로 만드는 것이 비효율적이라는 것이 React Query/SWR의 존재 이유다.

### 4. URL 상태의 본질

URL은 사실상 **브라우저가 관리해주는 무료 전역 store**다.

- 새로고침에도 살아남음
- 공유 가능 (URL을 복사해서 다른 사람에게 보내면 같은 화면)
- 뒤로/앞으로 가기와 자연스럽게 연동

```typescript
// URL을 진실의 원천으로 두면, 컴포넌트는 단순히 그것을 읽는 함수가 됨
function useFilterState() {
  const [params, setParams] = useSearchParams();
  return {
    filter: params.get('filter') ?? 'all',
    sort: params.get('sort') ?? 'newest',
    setFilter: (f: string) => {
      params.set('filter', f);
      setParams(params);
    },
  };
}
```

### 5. 4가지 상태가 만나는 지점

실제 앱에서는 이 네 가지가 섞인다. 예: "URL의 필터에 따라 서버에서 데이터를 가져와서, UI 상태로 모달을 띄워 편집한다."

```typescript
function Page() {
  const [params] = useSearchParams();           // URL
  const filter = params.get('filter') ?? 'all';

  const { data: items } = useQuery({            // Server
    queryKey: ['items', filter],
    queryFn: () => fetchItems(filter),
  });

  const [editingId, setEditingId] = useState<string | null>(null); // UI
  const addToCart = useCartStore((s) => s.add); // Client
}
```

각 줄이 각자의 도구를 쓴다. 이것이 정상이다.

---

## 💻 실전 실험

### 실험 1: 서버 상태를 useState에 두었을 때 발생하는 N+1 요청

```typescript
function UserAvatar({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  useEffect(() => {
    fetch(`/api/users/${userId}`).then(r => r.json()).then(setUser);
  }, [userId]);
  return <img src={user?.avatarUrl} />;
}

function CommentList({ comments }: { comments: Comment[] }) {
  // 같은 userId가 10번 등장하면 동일한 API를 10번 호출
  return comments.map(c => <UserAvatar key={c.id} userId={c.userId} />);
}
```

DevTools Network 탭에서 동일 URL 호출 횟수를 확인. React Query로 바꾸면 1회로 dedup 됨.

```typescript
function UserAvatar({ userId }: { userId: string }) {
  const { data: user } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then(r => r.json()),
  });
  return <img src={user?.avatarUrl} />;
}
```

### 실험 2: 전역 UI 상태가 부르는 리렌더 폭발

```typescript
const useUIStore = create<{ hoveredId: string | null; setHovered: (id: string | null) => void }>((set) => ({
  hoveredId: null,
  setHovered: (id) => set({ hoveredId: id }),
}));

function Card({ id }: { id: string }) {
  const setHovered = useUIStore((s) => s.setHovered);
  const isHovered = useUIStore((s) => s.hoveredId === id);
  return <div onMouseEnter={() => setHovered(id)}>{isHovered && 'HOVER'}</div>;
}
```

React DevTools Profiler 켜고 마우스를 움직여 보면, hover가 바뀔 때마다 1000개의 Card가 모두 평가된다. `isHovered`를 로컬 `useState`로 옮기면 해당 카드 1개만 리렌더된다.

### 실험 3: URL 상태 vs useState — 새로고침 테스트

```typescript
function FilterDemo() {
  const [local, setLocal] = useState('all');
  const [params, setParams] = useSearchParams();
  const urlVal = params.get('filter') ?? 'all';
  // ... 새로고침 후 local은 'all'로 리셋, urlVal은 유지
}
```

---

## 📊 리렌더·번들 비교

```
서버 데이터를 Redux 수동 캐싱 vs React Query

                    Redux 수동       React Query
요청 dedup           직접 구현(없음)   자동
재검증(refetch)      직접 구현        자동 (focus/interval)
캐시 키 관리          slice별 수동     queryKey 자동
optimistic update    수동             onMutate 헬퍼
번들 크기             redux+toolkit    @tanstack/react-query
                     ~13kb            ~13kb
                    BUT 보일러플레이트  BUT 거의 0
```

```
글로벌 모달 store vs 로컬 모달

                    글로벌            로컬
한 페이지 여러 개      불가             가능
리렌더 범위           store 구독자     모달 자신
컴포넌트 재사용성     낮음             높음
store 크기 증가율    화면당 +N        0
```

---

## 🤔 트레이드오프

**✅ 4가지를 분리했을 때**

- 각 도구가 자기 영역의 문제(캐시·URL 싱크·범위 격리)를 가장 잘 푼다.
- 코드가 "어디서 왔는가"를 읽기만 해도 본질이 보인다.
- 상태 라이브러리의 store가 비대해지지 않는다.

**❌ 분리하지 않았을 때**

- Redux/Zustand store에 서버 데이터·UI 플래그·URL 미러가 뒤섞임.
- "이 값을 누가 언제 업데이트하지?"가 코드 추적의 핵심 작업이 됨.
- 캐시 무효화, 재검증, dedup 같은 비기능 요구사항을 매번 손으로 구현.

**✅ 한 도구에 몰빵했을 때 (모든 것 Redux)**

- 학습 모델이 단순. "모두 action으로 흐른다."
- 단일 DevTools로 모든 변화를 볼 수 있음.

**❌ 한 도구에 몰빵했을 때**

- 서버 상태 캐싱을 직접 다 만들어야 함 → 결국 RTK Query 같은 보조 도구가 생김.
- URL 동기화 누락 → 새로고침 시 상태 손실.

---

## 📌 핵심 정리

```
"상태"는 한 단어지만 실제로는 4가지다.

  UI 상태       소유자: 컴포넌트       도구: useState
  클라이언트     소유자: 도메인 모듈    도구: Zustand/Jotai/Redux
  서버 상태     소유자: 원격 서버      도구: React Query/SWR
  URL 상태      소유자: 브라우저       도구: useSearchParams/nuqs

판단 기준:
  - 새로고침해도 살아 있어야 하나? → URL
  - 다른 사람과 공유돼야 하나?     → URL 또는 Server
  - 서버가 진실의 원천인가?       → Server (캐시 라이브러리)
  - 여러 화면이 동시에 보나?       → Client store
  - 그 외 (이 컴포넌트만 아는 것)  → 로컬 useState

황금 규칙:
  "이 값의 진실의 원천이 어디에 사는가?" 를 먼저 묻고
  그 위치에 맞는 도구를 선택한다.
```

---

## 🤔 생각해볼 문제

**Q1.** 다크 모드 토글은 4가지 중 어디에 속하는가? 만약 새로고침에도 유지되어야 한다면 어디에 둘 것인가?

**Q2.** "장바구니"는 클라이언트 상태인가 서버 상태인가? 비로그인 사용자와 로그인 사용자에서 같은 답인가?

**Q3.** 검색창의 입력 값은 UI 상태인가 URL 상태인가? Debounce를 거쳐 URL에 넣는다면 어떤 트레이드오프가 생기는가?

> 💡 **해설**
>
> **Q1.** 본질적으로는 UI 상태(테마 표시 방식)지만, 사용자 선호이므로 영속화가 필요하다. 옵션 A: `localStorage` + Context. 옵션 B: 로그인 사용자라면 서버에 저장 → Server state. 둘 다 한다면 "서버를 진실의 원천으로, localStorage는 hydration 캐시"로 다루는 패턴이 일반적이다.
>
> **Q2.** 비로그인은 클라이언트(브라우저 storage), 로그인은 서버. 그래서 많은 e-commerce가 로그인 시 "로컬 카트 → 서버 카트 머지" 로직을 둔다. 두 진실의 원천이 충돌할 때의 해결 정책을 명시해야 한다.
>
> **Q3.** 사용자가 타이핑하는 *중*에는 UI 상태(매 keystroke를 URL에 넣으면 history가 폭발), 검색이 *확정*된 시점에 URL로 승격. 트레이드오프: 디바운스 동안 새로고침하면 입력 중인 값이 사라진다. 큰 폼이라면 sessionStorage로 백업하기도 한다.

---

<div align="center">

**[🏠 홈으로](../README.md)** | **[다음: 핵심 난제 — 변경 추적·리렌더 범위·일관성 ➡️](./02-core-problems.md)**

</div>
