# 서버 상태는 다르다 — 원격 소유 · 비동기 · 진부화

---

## 🎯 핵심 질문

1. 서버 상태(server state)는 클라이언트 상태(client state)와 무엇이 본질적으로 다른가?
2. "진실의 원천(source of truth)"이 원격에 있다는 말은 코드 레벨에서 무엇을 의미하는가?
3. 클라이언트가 가진 데이터는 왜 항상 "캐시"이고, 캐시는 왜 반드시 stale해지는가?
4. Redux/Zustand에 서버 응답을 그냥 넣으면 무엇이 망가지는가?
5. 왜 React Query/SWR 같은 별도 라이브러리가 존재해야 했는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 클라이언트 상태의 도구로 서버 데이터를 다루는 것

리액트 생태계의 상태 관리 라이브러리는 오랫동안 "전역 상태 = 모든 공유 데이터" 라는 단순한 모델을 가졌다. Redux 초기 튜토리얼은 거의 항상 `fetch` 결과를 `dispatch` 해서 store에 넣는 패턴을 가르쳤다.

```typescript
// 전형적인 옛날 Redux 패턴
dispatch({ type: 'FETCH_USERS_START' });
fetch('/api/users')
  .then((res) => res.json())
  .then((users) => dispatch({ type: 'FETCH_USERS_SUCCESS', users }))
  .catch((err) => dispatch({ type: 'FETCH_USERS_ERROR', err }));
```

겉으로 보면 동작한다. 하지만 다음 질문에 답하려는 순간 모든 것이 무너진다.

- 이 데이터는 **언제** 가져온 것인가? 5초 전? 5분 전? 어제?
- **언제** 다시 가져와야 하는가? 사용자가 탭으로 돌아왔을 때? 다른 페이지에서 수정했을 때?
- 두 컴포넌트가 동시에 마운트되어 같은 데이터를 요청하면 **두 번** fetch 하는가?
- 사용자가 페이지를 빠르게 이동하면 이미 시작된 요청은 **취소**되는가?
- 서버에서 데이터가 바뀌었을 때 클라이언트는 그 사실을 **어떻게** 아는가?

이 질문들의 공통점은 단 하나다 — **데이터의 소유자가 우리가 아니다**. 우리는 사본(copy)을 들고 있을 뿐이고, 그 사본은 진실의 원천과 어긋날 수 있다. 클라이언트 상태는 이런 문제가 없다. 모달이 열렸는지, 폼 입력값이 무엇인지는 **우리가 진실의 원천**이기 때문이다.

### 두 상태의 본질적 차이

| 차원 | 클라이언트 상태 | 서버 상태 |
| --- | --- | --- |
| 소유자 | 클라이언트(브라우저) | 원격 서버 |
| 진실의 원천 | 메모리/스토리지 | DB/API |
| 접근 방식 | 동기 | 비동기 |
| 진부화(staleness) | 없음 | 항상 발생 |
| 다른 사용자 영향 | 없음 | 있음(공유 데이터) |
| 영속성 | 페이지 새로고침 시 휘발(또는 스토리지) | 서버에 영구 저장 |
| 실패 모드 | 거의 없음 | 네트워크/타임아웃/5xx |

이 표의 마지막 5줄은 클라이언트 상태에는 존재조차 하지 않는 차원이다. 그래서 동일한 도구로 다루려고 하면 누락이 생긴다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: Redux thunk로 서버 데이터 캐싱

```typescript
// ❌ 진부화 추적 없음, 무효화 누락
const usersSlice = createSlice({
  name: 'users',
  initialState: { data: [], isLoading: false, error: null },
  reducers: {
    fetchStart: (s) => { s.isLoading = true; },
    fetchSuccess: (s, a) => {
      s.data = a.payload;
      s.isLoading = false;
    },
    fetchError: (s, a) => {
      s.error = a.payload;
      s.isLoading = false;
    },
  },
});

// 컴포넌트에서
useEffect(() => {
  dispatch(fetchUsers()); // 매번 fetch? 한 번만? 언제 다시?
}, []);
```

문제는 명백하다. `useEffect`의 의존성 배열을 `[]`로 두면 진부한 데이터가 영원히 남고, 매번 호출하면 불필요한 요청이 폭발한다. "언제 다시 가져올 것인가"에 대한 답이 컴포넌트마다 다르다.

### Before 2: 컴포넌트 두 개가 같은 데이터를 동시에 fetch

```typescript
// ❌ 같은 마운트 사이클에 두 번 호출
function Sidebar() {
  useEffect(() => { dispatch(fetchUsers()); }, []);
  // ...
}

function MainList() {
  useEffect(() => { dispatch(fetchUsers()); }, []);
  // ...
}

// 두 컴포넌트가 같은 페이지에 있으면 /api/users가 2번 호출됨
// thunk가 in-flight 추적을 하지 않으면 중복 제거 불가능
```

### Before 3: "그냥 다시 받자" 폭탄

```typescript
// ❌ 매 렌더마다 또는 매 라우트 진입마다 무조건 다시 fetch
function UserDetail({ userId }: { userId: string }) {
  const dispatch = useDispatch();

  useEffect(() => {
    dispatch(fetchUser(userId)); // 사용자가 뒤로 가기 → 다시 들어오기 → 또 fetch
  }, [userId]);

  // 캐시가 없으니 1초 전에 받은 데이터도 또 받는다
}
```

세 패턴 모두 같은 뿌리에서 나온다 — **클라이언트 상태의 사고방식을 서버 상태에 그대로 적용**한 것이다. 클라이언트 상태에서는 "최신값"이라는 개념 자체가 무의미하다. 우리가 쓴 것이 곧 최신이다. 서버 상태에서는 정반대다. 우리가 가진 것은 **항상 과거의 어느 시점에 받은 스냅샷**이다.

---

## ✨ 올바른 이해와 사용

### After: 서버 상태를 "캐시"로 모델링

올바른 모델은 이렇다.

- 우리가 가진 데이터는 **캐시 항목**이다.
- 각 캐시 항목에는 **fetch한 시각**(`dataUpdatedAt`)이 있다.
- 각 캐시 항목은 **fresh** 또는 **stale** 둘 중 하나의 상태를 가진다.
- stale이면 다음 트리거(focus, mount, reconnect)에서 **백그라운드 재검증**(revalidate)한다.
- 같은 키(`['users']`)로 요청이 동시에 들어오면 **한 번만** fetch한다.
- 다른 곳에서 mutation이 일어나면 관련 키를 **무효화**(invalidate)한다.

```typescript
// ✨ React Query로 표현하면
import { useQuery } from '@tanstack/react-query';

function UserDetail({ userId }: { userId: string }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then((r) => r.json()),
    staleTime: 60_000, // 1분간 fresh
  });

  if (isLoading) return <Spinner />;
  if (error) return <ErrorView error={error} />;
  return <Profile user={data} />;
}
```

이 6줄짜리 훅이 위의 모든 책임을 처리한다. "언제 다시 fetch?", "중복 제거", "로딩/에러 상태", "stale 추적"이 라이브러리 안으로 들어갔다.

### "진실의 원천이 원격"이라는 것의 의미

서버 데이터를 다루는 모든 패턴은 이 한 문장에서 파생된다.

> 우리는 진실을 **소유하지 않는다**. 우리는 진실의 **사본**을 들고 있다.

이 인식이 만들어내는 결정들:

1. **로컬에서 수정해도 그건 잠정적**(optimistic)이다 → 서버 응답으로 확정해야 함.
2. **다른 사용자가 데이터를 바꿀 수 있다** → 주기적/이벤트 기반 재검증 필요.
3. **네트워크는 실패한다** → 재시도(retry), 백오프(backoff), 오류 표시 필요.
4. **같은 데이터를 여러 곳에서 본다** → 캐시 일관성 보장 필요.

클라이언트 상태에는 위 4가지 중 단 하나도 적용되지 않는다.

---

## 🔬 내부 동작 원리

### 1. 서버 상태의 라이프사이클

```
[fetching] ──fetch 성공──▶ [fresh] ──staleTime 경과──▶ [stale]
    ▲                          │                          │
    │                          │                          │
    └──────────트리거(focus/mount/reconnect)──────────────┘
```

React Query는 모든 쿼리를 `idle → fetching → success/error` 의 상태 머신으로 본다. 동시에 데이터 자체에는 `fresh ↔ stale` 의 진부화 상태가 별도로 존재한다. 이 두 차원의 직교성이 핵심이다 — 데이터가 있지만 stale일 수 있고, 데이터가 stale인 채로 백그라운드 fetching 중일 수 있다.

### 2. 캐시 키와 정규화

React Query의 `QueryCache`는 내부적으로 `Map<string, Query>`에 가깝다. 키는 `queryKey` 배열을 해시한 문자열이고, 값은 `Query` 인스턴스다.

```typescript
// @tanstack/react-query 내부 (단순화)
class QueryCache {
  private queries = new Map<string, Query>();

  build(client: QueryClient, options: QueryOptions): Query {
    const queryHash = hashKey(options.queryKey);
    let query = this.queries.get(queryHash);
    if (!query) {
      query = new Query({ cache: this, queryHash, options });
      this.queries.set(queryHash, query);
    }
    return query;
  }
}
```

같은 `queryKey`를 가진 컴포넌트는 같은 `Query` 인스턴스를 공유한다 → 중복 제거가 자동으로 일어난다.

### 3. 진부화 판정

```typescript
// Query.isStale (단순화)
isStale(): boolean {
  return this.state.dataUpdatedAt === 0 ||
         Date.now() - this.state.dataUpdatedAt >= this.options.staleTime;
}
```

`dataUpdatedAt`은 마지막 성공 시각의 타임스탬프다. `staleTime`은 "이 기간 동안은 fresh로 간주"하는 시간 윈도우다. 둘의 차이가 진부화의 정의다.

---

## 💻 실전 실험

### 실험 1: 같은 데이터를 5개의 컴포넌트가 동시에 요청

```typescript
function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <UserCard /> <UserCard /> <UserCard /> <UserCard /> <UserCard />
    </QueryClientProvider>
  );
}

function UserCard() {
  const { data } = useQuery({
    queryKey: ['user', 1],
    queryFn: () => fetch('/api/user/1').then((r) => r.json()),
  });
  return <div>{data?.name}</div>;
}
```

**관찰**: 네트워크 탭에 `/api/user/1` 요청이 **단 한 번**만 뜬다. 5개의 `useQuery`가 같은 `queryKey`를 가져서 같은 `Query` 인스턴스를 공유했기 때문이다.

### 실험 2: Redux로 같은 시나리오 재현

```typescript
function UserCard() {
  const dispatch = useDispatch();
  const user = useSelector((s) => s.user.data);

  useEffect(() => {
    dispatch(fetchUser(1)); // 5번의 useEffect, 5번의 fetch
  }, [dispatch]);

  return <div>{user?.name}</div>;
}
```

**관찰**: 명시적인 in-flight 추적을 추가하지 않으면 **5번** 요청이 발생한다. thunk 안에서 `getState().user.isLoading`을 검사하는 가드를 직접 짜야 한다 — 라이브러리가 해주지 않는다.

---

## 📊 네트워크 요청 수 비교

| 시나리오 | Redux thunk(가드 없음) | Redux thunk(가드 있음) | React Query |
| --- | --- | --- | --- |
| 같은 페이지 5개 컴포넌트 마운트 | 5회 | 1회 | 1회 |
| 페이지 떠났다가 1초 뒤 복귀 | 1회(또는 0회, 일관성 없음) | 1회 | 0회(fresh) 또는 1회(stale, 백그라운드) |
| 윈도우 포커스 복귀 | 0회(추가 코드 필요) | 0회 | 1회(refetchOnWindowFocus) |
| 네트워크 reconnect | 0회(추가 코드 필요) | 0회 | 1회(refetchOnReconnect) |
| Mutation 후 관련 데이터 갱신 | 수동 dispatch 필요 | 수동 dispatch 필요 | `invalidateQueries` 한 줄 |

---

## 🤔 트레이드오프

**서버 상태 전용 라이브러리 도입의 비용**

- 학습 곡선: 쿼리 키 설계, staleTime/gcTime 조정, mutation 패턴 학습 필요.
- 번들 크기: React Query v5 코어 약 13KB(gzip). 작은 앱에서는 부담.
- 디버깅 도구: Redux DevTools 만큼 친숙하지 않을 수 있음(별도 DevTools 존재).
- 추상화 레벨: "그냥 fetch"가 보이지 않게 됨 — 캐시 동작이 의도와 어긋나면 추적이 어려움.

**그래도 도입하는 이유**

- 위 표의 모든 시나리오를 라이브러리가 처리.
- 보일러플레이트 격감(`isLoading`, `error`, `data` 자동 제공).
- 메모리 누수 없는 캐시 GC(`gcTime`).
- 진부화 추적이 코드 한 줄(`staleTime`).

---

## 📌 핵심 정리

1. **서버 상태는 클라이언트가 소유하지 않는다** — 우리는 사본(캐시)을 든다.
2. **캐시는 반드시 stale해진다** — 진부화 추적이 필수.
3. **클라이언트 상태 도구로 서버 상태를 다루면 누락이 생긴다** — 중복 제거, 무효화, 재시도, 백그라운드 동기화가 빠진다.
4. **서버 상태는 키 기반 캐시 + 라이프사이클 + 무효화의 3요소로 모델링**한다.
5. **이걸 다 직접 짜면 React Query가 된다** — 그래서 라이브러리에 맡기는 게 합리적.

---

## 🤔 생각해볼 문제

**Q1.** "현재 로그인한 사용자 정보(`currentUser`)"는 클라이언트 상태인가, 서버 상태인가? 둘 다인 측면이 있다면 어디서 경계가 갈리는가?

**Q2.** Redux에 서버 응답을 캐싱하는 것이 합리적인 경우가 있다면 어떤 시나리오인가? React Query가 거의 항상 우월하다는 주장에 반례가 있는가?

**Q3.** "서버 상태를 클라이언트 상태와 동일하게 다루면 진부화/동기화 문제가 끝없이 발생한다"는 명제의 근본 원인을 한 문장으로 표현하라.

> 💡 **해설**
>
> **Q1.** 두 측면을 모두 가진다. 사용자의 이름/이메일/권한 같은 데이터는 명백히 서버 상태(서버 DB가 진실의 원천). 하지만 "로그인 상태"라는 부울 자체(또는 인증 토큰 유무)는 클라이언트 상태로 볼 수 있다 — 토큰을 우리가 들고 있고, 만료 여부를 클라이언트가 판단한다. 경계는 "이 데이터의 진실의 원천이 어디에 있는가"로 가른다. 토큰 자체는 클라이언트 상태, 토큰으로 조회한 사용자 정보는 서버 상태.
>
> **Q2.** 매우 드물지만 존재한다. (1) 데이터가 한 번 받으면 절대 안 바뀌는 정적 설정값 — 무효화·동기화가 의미 없다. (2) 오프라인 우선(offline-first) 앱에서 로컬이 진실의 원천에 가까운 경우 — CRDT나 PouchDB 등 별도 패러다임. (3) WebSocket으로 받은 푸시 메시지처럼 "이벤트"의 누적이 클라이언트에서 의미를 갖는 경우. 이외의 일반적인 CRUD 데이터에서는 React Query/SWR이 거의 항상 더 적은 코드로 더 많은 기능을 제공한다.
>
> **Q3.** "진실의 원천이 원격에 있어서 클라이언트가 가진 것은 항상 과거 시점의 사본이기 때문" — 사본은 시간이 지나면 진부해지고, 동시에 다른 클라이언트의 mutation으로 어긋나기 때문에 동기화 없이는 정합성이 유지되지 않는다.

---

<div align="center">

**[⬅️ 이전: 트레이드오프 — 상태 분산](../atom-based-state/05-tradeoffs-fragmentation.md)** | **[🏠 홈으로](../README.md)** | **[다음: 캐싱과 무효화 ➡️](./02-caching-invalidation.md)**

</div>
