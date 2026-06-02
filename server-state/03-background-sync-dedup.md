# 동기화 — 백그라운드 갱신 · 중복 제거 · 재시도

---

## 🎯 핵심 질문

1. 동일 쿼리 키로 동시에 호출이 들어올 때 React Query는 어떻게 단 한 번의 fetch로 합치는가?
2. 윈도우 포커스 복귀, 네트워크 reconnect 같은 트리거가 왜 기본값으로 켜져 있는가?
3. 지수 백오프(exponential backoff) 재시도는 어떻게 동작하고, 왜 필요한가?
4. `QueryObserver`와 `QueryCache`의 역할 분담은 무엇인가?
5. 자동 동기화가 너무 공격적이라고 느낄 때 어떤 옵션을 끄거나 조정해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제 1: 동일 데이터 동시 요청 → 자원 낭비

```typescript
function Page() {
  return (
    <>
      <UserAvatar userId={1} />
      <UserName userId={1} />
      <UserBadge userId={1} />
    </>
  );
}
```

세 컴포넌트가 모두 `useQuery({ queryKey: ['user', 1] })`를 호출하면, 라이브러리 도움 없이는 세 번의 HTTP 요청이 나간다. 동일한 응답을 세 번 받는 것은 명백한 낭비고, 응답 시점이 미세하게 달라지면 상태가 어긋난다.

### 문제 2: "잠깐 다른 탭 갔다 왔는데 화면이 옛날 데이터"

사용자가 탭을 30분 비웠다가 돌아왔다. 그 동안 데이터가 변했을 가능성이 매우 높다. 별도 처리 없이는 새로고침을 누를 때까지 옛날 데이터를 보게 된다. SPA에서는 페이지 리로드가 강제되지 않으므로 이 문제가 더 심각하다.

### 문제 3: 네트워크는 가끔 실패한다

5xx 오류, 일시적 타임아웃, 모바일 셀룰러 끊김 — 한 번 실패했다고 영구적으로 실패한 것은 아니다. 즉시 사용자에게 에러를 보여주면 새로고침을 강요하게 되는데, 보통 다시 시도하면 성공한다.

### 문제 4: 너무 공격적인 재시도는 서버를 죽인다

서버가 진짜로 다운된 경우, 모든 클라이언트가 즉시 재시도하면 thundering herd 문제 발생. 백오프 없이 무한 재시도는 안 된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 수동으로 in-flight 추적 짜기

```typescript
// ❌ thunk 내부에서 직접 중복 방지
let inFlight: Promise<User> | null = null;

const fetchUser = (id: number) => async (dispatch, getState) => {
  if (inFlight) return inFlight;
  dispatch({ type: 'FETCH_USER_START', id });
  inFlight = api.getUser(id);
  try {
    const user = await inFlight;
    dispatch({ type: 'FETCH_USER_SUCCESS', user });
    return user;
  } finally {
    inFlight = null;
  }
};
```

이걸 모든 thunk에 일일이 짜야 하고, id별로 분리해서 추적해야 하고(`inFlight: Map<number, Promise>`), 캐시 무효화 시점을 추적해야 하고, 에러도 처리해야 한다. 라이브러리 한 줄로 끝나는 일을 매번 수십 줄.

### Before 2: 윈도우 포커스 처리 안 함

```typescript
// ❌ 사용자가 30분 자리 비웠다 돌아와도 옛날 데이터
useEffect(() => {
  fetchUsers();
}, []); // 마운트 한 번만, 끝
```

### Before 3: 무한 재시도, 백오프 없음

```typescript
// ❌ 실패하면 즉시 무한 재시도
useEffect(() => {
  let cancelled = false;
  const tryFetch = async () => {
    while (!cancelled) {
      try {
        const data = await fetch('/api/users');
        setData(data);
        return;
      } catch (e) {
        // 즉시 다시 시도 — 서버에 폭격
      }
    }
  };
  tryFetch();
  return () => { cancelled = true; };
}, []);
```

---

## ✨ 올바른 이해와 사용

### After: 자동 중복 제거(dedupe)

```typescript
function UserAvatar({ userId }: { userId: number }) {
  const { data } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => api.getUser(userId),
  });
  return <img src={data?.avatar} />;
}

function UserName({ userId }: { userId: number }) {
  const { data } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => api.getUser(userId),
  });
  return <span>{data?.name}</span>;
}
```

같은 `queryKey`라면 두 컴포넌트가 같은 `Query` 인스턴스를 공유하고, 그 안의 `promise` 필드를 공유한다 → fetch는 **한 번**.

### After: 자동 백그라운드 재검증

```typescript
const { data, isFetching } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  refetchOnWindowFocus: true,    // 기본값 true
  refetchOnReconnect: true,      // 기본값 true
  refetchOnMount: true,          // 기본값 true (stale일 때만)
});
```

세 옵션 모두 기본값이 `true`다. 단, 발동 조건은 "트리거 + stale" 둘 다 만족할 때. `staleTime`을 길게 잡으면 트리거가 와도 fetch하지 않는다.

### After: 지수 백오프 재시도

```typescript
const { data } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  retry: 3,                                    // 기본값 3
  retryDelay: (attemptIndex) =>
    Math.min(1000 * 2 ** attemptIndex, 30_000), // 기본 공식
});
// 1차 실패 → 1초 후 2차 시도
// 2차 실패 → 2초 후 3차 시도
// 3차 실패 → 4초 후 4차 시도
// 4차 실패 → 에러 상태로 진입
```

`retry: false`로 끄거나, `retry: (failureCount, error) => boolean`으로 조건부 재시도 가능(예: 4xx는 재시도 안 함).

### After: 자동 동기화가 너무 공격적일 때

```typescript
// 1) 데이터가 거의 변하지 않을 때
const { data } = useQuery({
  queryKey: ['site-config'],
  queryFn: fetchSiteConfig,
  staleTime: 60 * 60 * 1000, // 1시간
  refetchOnWindowFocus: false, // 포커스마다 갱신 불필요
});

// 2) 전역 기본값 변경
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
});
```

---

## 🔬 내부 동작 원리

### 1. `QueryCache`와 `QueryObserver`의 역할 분담

```
┌──────────────────────────────────────────────────┐
│  QueryClient                                     │
│  ┌────────────────────────────────────────────┐  │
│  │  QueryCache (Map<hash, Query>)             │  │
│  │  ┌──────────────────────────────────────┐  │  │
│  │  │  Query { queryKey, state, promise,   │  │  │
│  │  │          observers: [...] }          │  │  │
│  │  └──────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
            ▲                      ▲
            │ 구독                  │ 구독
            │                      │
   ┌────────────────┐    ┌────────────────┐
   │ QueryObserver  │    │ QueryObserver  │
   │ (useQuery #1)  │    │ (useQuery #2)  │
   └────────────────┘    └────────────────┘
       │                       │
   <UserAvatar>            <UserName>
```

- `QueryCache`: 모든 `Query`를 보관하는 저장소.
- `Query`: 특정 키의 데이터 + 상태 + in-flight promise를 보유. 옵저버 목록을 가짐.
- `QueryObserver`: `useQuery` 호출 하나당 하나. `Query`를 구독하고 상태 변화에 따라 컴포넌트 리렌더 트리거.

같은 `queryKey`의 `useQuery` N개 → N개의 `QueryObserver` → 그러나 **`Query`는 한 개**, **`promise`도 한 개**.

### 2. 자동 중복 제거의 구현

```typescript
// Query.fetch (단순화)
async fetch(): Promise<TData> {
  if (this.state.fetchStatus === 'fetching' && this.promise) {
    return this.promise; // ◀── 이게 dedupe의 본질
  }

  this.state.fetchStatus = 'fetching';
  this.promise = this.options.queryFn(this.context);

  try {
    const data = await this.promise;
    this.setData(data);
    return data;
  } catch (error) {
    this.setError(error);
    throw error;
  } finally {
    this.state.fetchStatus = 'idle';
    this.promise = undefined;
  }
}
```

같은 시점에 여러 옵저버가 `fetch()`를 호출해도 첫 번째 호출이 만든 `this.promise`를 재사용한다.

### 3. 윈도우 포커스/리커넥트 리스너

```typescript
// @tanstack/query-core/src/focusManager.ts (단순화)
class FocusManager {
  private cleanup?: () => void;
  private listeners = new Set<() => void>();

  constructor() {
    this.setEventListener((handleFocus) => {
      const onVisibilityChange = () => {
        if (document.visibilityState === 'visible') handleFocus();
      };
      document.addEventListener('visibilitychange', onVisibilityChange);
      return () => document.removeEventListener('visibilitychange', onVisibilityChange);
    });
  }

  subscribe(listener: () => void) {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }
}
```

`OnlineManager`는 `navigator.onLine` 변화를 감지. 두 매니저가 변화 발생 시 모든 `Query`에게 알려서 stale인 쿼리를 refetch 시킨다.

### 4. 지수 백오프

```typescript
// retryer.ts (단순화)
async function retry<T>(
  fn: () => Promise<T>,
  options: { retry: number; retryDelay: (n: number, e: Error) => number }
): Promise<T> {
  let attempt = 0;
  while (true) {
    try {
      return await fn();
    } catch (error) {
      if (attempt >= options.retry) throw error;
      const delay = options.retryDelay(attempt, error);
      await sleep(delay);
      attempt++;
    }
  }
}
```

기본 `retryDelay`는 `Math.min(1000 * 2 ** attemptIndex, 30_000)` — 1s, 2s, 4s, 8s, ... 최대 30s에서 cap.

---

## 💻 실전 실험

### 실험 1: 동시 fetch 중복 제거 확인

```typescript
function App() {
  return (
    <>
      <UserComponent /> <UserComponent /> <UserComponent />
    </>
  );
}

function UserComponent() {
  const { data } = useQuery({
    queryKey: ['user', 1],
    queryFn: async () => {
      console.log('fetch 호출됨', performance.now());
      return fetch('/api/user/1').then((r) => r.json());
    },
  });
  return <span>{data?.name}</span>;
}
```

**관찰**: 3개의 컴포넌트가 동시에 마운트되지만 콘솔에는 `fetch 호출됨` 이 **단 한 번**만 찍힌다. 네트워크 탭에도 요청 1개.

### 실험 2: 윈도우 포커스 트리거

```typescript
const { data, dataUpdatedAt, isFetching } = useQuery({
  queryKey: ['posts'],
  queryFn: fetchPosts,
  staleTime: 10_000, // 10초
});
```

**관찰**: 마운트 직후 fetch 1회. 5초 후 다른 탭으로 갔다가 돌아오면 `isFetching` 변화 없음(아직 fresh). 15초 후 다시 같은 동작을 하면 `isFetching: true`로 잠깐 바뀌고 `dataUpdatedAt` 갱신.

### 실험 3: 재시도 동작

```typescript
const { data, failureCount, error } = useQuery({
  queryKey: ['flaky'],
  queryFn: async () => {
    throw new Error('서버 죽음');
  },
  retry: 3,
});

console.log({ failureCount, error });
```

**관찰**: 첫 실패 직후 `failureCount: 1`, 1초 뒤 재시도 → `failureCount: 2`, 2초 뒤 → `failureCount: 3`, 4초 뒤 → `failureCount: 4` 그리고 `error`가 노출되고 재시도 중단.

---

## 📊 네트워크 요청 수 비교

| 시나리오 | 라이브러리 없음 | React Query (기본값) |
| --- | --- | --- |
| 같은 페이지 5개 컴포넌트 동시 마운트 | 5회 | 1회 |
| 30분 자리 비웠다 복귀 | 0회(데이터 진부) | 1회(자동 재검증) |
| 5xx 오류 1회 발생 | 1회 후 사용자에게 에러 노출 | 최대 4회 시도 후 에러 |
| WiFi 끊겼다 다시 연결 | 0회 | 진행 중이던 쿼리 재시도 + 활성 쿼리 재검증 |
| 1초 사이 3번 같은 호출 | 3회 | 1회 |

---

## 🤔 트레이드오프

**자동 재검증을 켜는 것의 장점**
- 사용자 경험: 데이터가 항상 최신.
- 코드 간결: 명시적 refetch 호출 줄어듦.

**단점**
- 서버 부하: 모든 사용자가 포커스 복귀 때마다 fetch.
- 모바일 데이터: 셀룰러 환경에서 신경 쓰임.
- 디버깅 혼란: "왜 갑자기 fetch가 일어났지?" 의 답이 라이브러리 안에 있음.

**조정 가이드**

| 데이터 종류 | 권장 staleTime | refetchOnWindowFocus |
| --- | --- | --- |
| 사용자 프로필 | 5분 | true |
| 실시간 알림 카운트 | 0~10초 | true |
| 정적 설정/메타데이터 | 1시간 이상 | false |
| 대시보드 통계 | 1분 | true |
| 무한 스크롤 페이지 | Infinity (페이지 이동만 트리거) | false |

---

## 📌 핵심 정리

1. **동일 키 = 동일 Query 인스턴스 = 동일 promise** → 자동 중복 제거.
2. **`refetchOnWindowFocus`, `refetchOnReconnect`, `refetchOnMount`** 가 백그라운드 동기화의 3대 트리거. 모두 기본 ON.
3. **지수 백오프 재시도**가 기본 3회, 1s/2s/4s 지연. 4xx는 일반적으로 재시도 안 하도록 조건부 설정 권장.
4. **`QueryCache`(저장소) + `Query`(데이터+promise) + `QueryObserver`(구독자)** 의 3층 구조가 동기화의 기반.
5. **자동 동기화가 부담스러우면** `staleTime` 늘리고 `refetchOnWindowFocus`/`refetchOnReconnect` 끄라.

---

## 🤔 생각해볼 문제

**Q1.** 같은 `queryKey`로 호출하는 두 컴포넌트의 `queryFn`이 다르다면 어떻게 되는가? (예: 하나는 `() => fetch('/a')`, 다른 하나는 `() => fetch('/b')`)

**Q2.** 5xx 오류는 재시도하고 4xx 오류는 재시도하지 않으려면 어떻게 설정하는가? 왜 그렇게 구분하는가?

**Q3.** `staleTime`을 적절히 조정하면 `refetchOnWindowFocus`를 끌 필요 없이도 서버 부하를 통제할 수 있다는 주장에 동의하는가?

> 💡 **해설**
>
> **Q1.** React Query는 쿼리 키를 정체성의 기준으로 삼기 때문에, 같은 키의 두 `useQuery`는 같은 `Query` 인스턴스를 공유한다. 먼저 마운트된 쪽의 `queryFn`이 등록되고, 나중 컴포넌트의 `queryFn`은 무시될 수 있다(버전에 따라 경고). 같은 키로 다른 fetch 로직을 쓰는 것은 **버그**다 — 키와 fetch 로직은 1:1 대응이어야 하며, 다른 데이터라면 키를 다르게 설계해야 한다.
>
> **Q2.** `retry: (failureCount, error) => { if (error.status >= 400 && error.status < 500) return false; return failureCount < 3; }` 같은 함수로 설정. 4xx(400, 401, 403, 404 등)는 "클라이언트의 요청 자체가 잘못된 경우" 이므로 재시도해도 결과가 같다 — 인증 실패, 권한 부족, 존재하지 않는 리소스 등. 반면 5xx는 서버 일시적 문제일 가능성이 있어 재시도가 의미 있다. 자원 낭비 + 사용자 대기 시간을 줄이려면 4xx는 즉시 에러 처리.
>
> **Q3.** 부분적으로 동의한다. `staleTime`만으로도 "포커스 트리거가 와도 staleTime 안이면 fetch 안 함" 이라는 행동을 얻을 수 있다. 하지만 두 옵션은 직교 관계 — `staleTime`은 "fresh로 간주할 시간", `refetchOnWindowFocus`는 "트리거를 받을 것인가". 모바일 환경에서는 백그라운드 → 포어그라운드 전환이 빈번해서 트리거 자체를 줄이는 것이 의미 있을 수 있고, 어떤 데이터(예: 정적 설정)는 staleTime 만료가 와도 굳이 포커스 때 갱신할 필요가 없다. 두 옵션을 의미적으로 분리해서 조정하는 게 권장된다.

---

<div align="center">

**[⬅️ 이전: 캐싱과 무효화](./02-caching-invalidation.md)** | **[🏠 홈으로](../README.md)** | **[다음: 낙관적 업데이트 ➡️](./04-optimistic-updates.md)**

</div>
