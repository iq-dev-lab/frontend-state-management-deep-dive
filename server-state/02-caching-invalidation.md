# 캐싱과 무효화 — 쿼리 키 · stale-while-revalidate

---

## 🎯 핵심 질문

1. 쿼리 키(`queryKey`)는 왜 배열이고, 어떻게 캐시 정체성을 정의하는가?
2. `staleTime`과 `gcTime`(구 `cacheTime`)은 어떻게 다른가? 왜 두 개가 필요한가?
3. stale-while-revalidate(SWR) 패턴은 무엇이고, 왜 사용자 경험에 결정적인가?
4. `queryClient.invalidateQueries`는 정확히 무엇을 하는가? 즉시 fetch하는가?
5. 캐시 키 설계가 잘못되면 어떤 버그가 생기는가?

---

## 🔍 왜 이게 존재하는가

### 문제 1: "이 데이터는 어떤 데이터인가"를 캐시가 구분해야 한다

서버 데이터를 캐시한다는 것은 "어떤 키로 어떤 값을 저장할 것인가"를 정의하는 일이다. 같은 엔드포인트라도 파라미터가 다르면 다른 데이터이고, 같은 파라미터라도 인증된 사용자가 다르면 다른 데이터다.

```typescript
// 같은 엔드포인트, 다른 캐시 항목이어야 함
GET /api/users?role=admin     → ['users', { role: 'admin' }]
GET /api/users?role=editor    → ['users', { role: 'editor' }]
GET /api/users/42             → ['users', 42]
GET /api/users/42/posts       → ['users', 42, 'posts']
```

캐시 키는 **데이터의 정체성(identity)** 을 표현해야 한다. 키가 같으면 같은 데이터, 다르면 다른 데이터.

### 문제 2: "이 데이터가 얼마나 신선한가"를 추적해야 한다

받은 데이터가 1초 전이면 거의 확실히 신선하고, 1시간 전이면 거의 확실히 진부하다. 그 경계는 데이터의 종류에 따라 다르다.

- 사용자 프로필: 분 단위로는 변하지 않음 → `staleTime: 5분`
- 실시간 알림 수: 즉시 반영 필요 → `staleTime: 0`
- 환율/주가: 짧은 시간 → `staleTime: 30초`

진부화 임계값을 데이터마다 설정할 수 있어야 한다.

### 문제 3: "이 데이터가 보이지 않게 되면 언제 버릴 것인가"

사용자가 한 페이지를 떠나도 그 페이지의 캐시를 즉시 버리면, 뒤로 가기를 누른 순간 다시 로딩 스피너가 뜬다. 너무 오래 들고 있으면 메모리 누수. → 별도의 GC 타이머 필요. 이것이 `gcTime`이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 캐시 키에 정체성과 무관한 값 포함

```typescript
// ❌ Date.now()를 키에 넣어서 매번 새로운 캐시 엔트리 생성
const { data } = useQuery({
  queryKey: ['users', Date.now()],
  queryFn: fetchUsers,
});
// 캐시가 매 렌더마다 새로 만들어짐 → 캐시 의미 없음
```

### Before 2: `staleTime`과 `gcTime` 혼동

```typescript
// ❌ "5분간 fetch 안 하고 싶다"는 의도로 gcTime만 설정
const { data } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  gcTime: 5 * 60 * 1000, // 5분
  // staleTime 미설정 → 기본값 0 → 모든 트리거에서 즉시 stale → 재검증 발생
});
// 의도와 다르게 매 마운트마다 fetch가 일어남
```

### Before 3: invalidate가 즉시 fetch라고 오해

```typescript
// ❌ 화면에 안 보이는 컴포넌트도 invalidate 하면 즉시 fetch될 거라고 기대
useMutation({
  mutationFn: createUser,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] });
    // → 활성 옵저버가 있는 쿼리만 즉시 refetch
    // → 화면에 없는 쿼리는 "stale로 마킹"만 됨, fetch 안 함
  },
});
```

이 셋의 공통점은 **캐시의 의미론을 추상적으로 이해하지 못한 채 API만 호출**한 것이다. 캐시 키는 정체성, `staleTime`은 진부화 임계값, `gcTime`은 메모리 GC 임계값, `invalidate`는 "다시 받아라"가 아니라 "stale이라고 표시하고 활성 옵저버는 즉시 재검증"이다.

---

## ✨ 올바른 이해와 사용

### After: 쿼리 키 설계 원칙

쿼리 키는 **계층적(hierarchical) 배열**로 설계한다. 일반적인 것 → 구체적인 것 순서.

```typescript
// ✨ 계층적 키 설계
['users']                                    // 모든 사용자 목록
['users', 'list', { role: 'admin' }]         // 필터링된 목록
['users', 'detail', userId]                  // 특정 사용자 상세
['users', 'detail', userId, 'posts']         // 그 사용자의 게시물
['users', 'detail', userId, 'posts', { page: 2 }]  // 페이지네이션
```

이렇게 설계하면 `invalidateQueries({ queryKey: ['users'] })` 한 번으로 모든 사용자 관련 캐시를 한 번에 무효화할 수 있다 — 키의 접두사(prefix) 매칭이 적용되기 때문이다.

### After: `staleTime` vs `gcTime` 명확화

```typescript
const { data } = useQuery({
  queryKey: ['users', 'detail', userId],
  queryFn: () => fetchUser(userId),
  staleTime: 60 * 1000,      // 1분간 fresh로 간주, 그동안 재검증 안 함
  gcTime: 5 * 60 * 1000,     // 옵저버 0이 된 후 5분 뒤 캐시에서 제거
});
```

| 옵션 | 의미 | 기본값 |
| --- | --- | --- |
| `staleTime` | "fresh로 간주할 시간" — 이 시간 동안은 트리거가 와도 refetch 안 함 | `0`(즉시 stale) |
| `gcTime` | "옵저버가 0이 된 후 캐시 보존 시간" — 지나면 메모리에서 제거 | `5 * 60 * 1000` (5분) |

두 값은 **완전히 독립적**이다. `staleTime: Infinity`로 두면 트리거가 와도 절대 refetch 안 하지만, 컴포넌트 언마운트 후 `gcTime` 지나면 메모리에서 사라진다. 다시 마운트하면 새로 fetch.

### After: stale-while-revalidate의 정확한 동작

1. 컴포넌트 마운트 → 캐시에 데이터가 있는가?
2. **있고 fresh** → 즉시 사용, fetch 안 함.
3. **있고 stale** → 즉시 화면에 보여줌 + 백그라운드에서 재검증 시작. 새 데이터 도착하면 갱신.
4. **없음** → `isLoading: true` 로딩 상태 → fetch 완료까지 대기.

핵심은 케이스 3 — **stale이어도 즉시 화면에 보여준다**. 이게 사용자 경험에 결정적이다. 1초 전 데이터라도 안 보여주는 것보다 훨씬 낫고, 그 사이 백그라운드에서 갱신되니 정확성도 곧 회복된다.

### After: `invalidateQueries`의 정확한 의미

```typescript
queryClient.invalidateQueries({ queryKey: ['users'] });
```

이 한 줄이 하는 일은 두 가지다.

1. `['users']`로 시작하는 모든 쿼리를 **stale로 마킹**한다.
2. 그 중 **활성 옵저버**(현재 마운트된 `useQuery` 인스턴스)가 있는 쿼리는 **즉시 refetch**한다.

활성 옵저버가 없는 쿼리는 stale 마킹만 되고, 다음에 누군가 그 키로 `useQuery`를 마운트할 때 즉시 refetch가 일어난다.

---

## 🔬 내부 동작 원리

### 1. 쿼리 키 해싱

React Query는 `queryKey`를 해시 문자열로 변환해서 `Map` 키로 쓴다.

```typescript
// @tanstack/query-core/src/utils.ts (단순화)
export function hashKey(queryKey: QueryKey): string {
  return JSON.stringify(queryKey, (_, val) =>
    isPlainObject(val)
      ? Object.keys(val)
          .sort()
          .reduce((result, key) => {
            result[key] = val[key];
            return result;
          }, {} as Record<string, unknown>)
      : val,
  );
}
```

객체의 키를 정렬해서 직렬화하기 때문에 `{ a: 1, b: 2 }`와 `{ b: 2, a: 1 }`은 같은 해시를 만든다 — 순서에 구애받지 않는다.

### 2. stale 판정과 fetch 트리거

```typescript
// Query.fetch가 호출될 때 (단순화)
fetch() {
  if (this.state.fetchStatus === 'fetching') {
    return this.promise; // 이미 진행 중인 fetch가 있으면 재사용 (dedupe)
  }

  if (!this.isStaleByTime(this.options.staleTime)) {
    return Promise.resolve(this.state.data); // fresh면 fetch 스킵
  }

  // 실제 fetch 시작
  this.promise = this.options.queryFn();
  return this.promise;
}
```

### 3. `gcTime`과 옵저버 카운팅

```typescript
// Query.addObserver / removeObserver (단순화)
addObserver(observer: QueryObserver) {
  this.observers.push(observer);
  this.clearGcTimeout(); // GC 타이머 취소
}

removeObserver(observer: QueryObserver) {
  this.observers = this.observers.filter((o) => o !== observer);
  if (this.observers.length === 0) {
    this.scheduleGc(); // 옵저버 0이 되면 gcTime 후 캐시 제거 예약
  }
}
```

마지막 `useQuery`가 언마운트되어 옵저버가 0이 되면 GC 타이머가 시작된다. `gcTime` 안에 다시 마운트되면 타이머 취소 → 캐시 재사용. 안 되면 캐시 제거.

---

## 💻 실전 실험

### 실험 1: staleTime 조정 효과

```typescript
function PostList() {
  const { data, dataUpdatedAt, isFetching } = useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
    staleTime: 30_000, // 30초
  });

  return (
    <div>
      <p>마지막 갱신: {new Date(dataUpdatedAt).toLocaleTimeString()}</p>
      <p>백그라운드 fetch 중: {isFetching ? 'yes' : 'no'}</p>
      {data?.map((p) => <Post key={p.id} post={p} />)}
    </div>
  );
}
```

**관찰**: 컴포넌트 마운트 → fetch → 30초 동안은 윈도우 포커스 전환을 해도 `isFetching`이 `true`로 바뀌지 않음. 30초 경과 후 포커스 전환하면 백그라운드 fetch 발생, 화면은 이전 데이터를 그대로 보여주다가 새 데이터로 부드럽게 전환.

### 실험 2: 계층적 invalidate

```typescript
const mutation = useMutation({
  mutationFn: createPost,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['posts'] });
    // ['posts'], ['posts', 'list', ...], ['posts', 'detail', ...] 전부 invalidate
  },
});

// 더 좁게 무효화하고 싶다면
queryClient.invalidateQueries({ queryKey: ['posts', 'list'] });
// 'detail' 캐시는 그대로 유지
```

**관찰**: 게시물 작성 직후 목록을 보고 있는 화면은 즉시 refetch되어 새 게시물이 보인다. 다른 탭에서 보고 있던 상세 페이지는 stale 마킹만 되고, 그 탭으로 돌아갈 때 백그라운드 refetch.

---

## 📊 옵션별 동작 비교

| `staleTime` | `gcTime` | 마운트 시 동작 | 포커스 복귀 시 |
| --- | --- | --- | --- |
| `0` (기본) | `5min` (기본) | 캐시 있으면 즉시 표시 + 즉시 refetch | 즉시 refetch |
| `30_000` | `5min` | 30초 이내면 캐시만 사용 | 30초 이내면 skip |
| `Infinity` | `5min` | 캐시만 사용 | skip |
| `Infinity` | `0` | 매번 fetch (마지막 옵저버 사라지면 즉시 GC) | — |

---

## 🤔 트레이드오프

**staleTime을 길게 잡으면**
- 장점: 네트워크 요청 감소, 빠른 화면 전환.
- 단점: 다른 사용자가 데이터 바꿔도 늦게 반영, 정합성 위험.

**staleTime을 0으로 두면(기본)**
- 장점: 최대한 신선한 데이터, 실시간성에 가까움.
- 단점: 백그라운드 fetch가 빈번 → 서버 부하, 모바일 데이터 소모.

**gcTime을 길게 잡으면**
- 장점: 뒤로/앞으로 이동 시 로딩 없이 부드러움.
- 단점: 메모리 사용 증가.

**계층적 invalidate를 쓰면**
- 장점: mutation 후 관련 데이터 한 번에 무효화, 코드 간결.
- 단점: 키 설계를 미리 잘 해둬야 함. 잘못된 설계 시 무관한 캐시까지 무효화.

---

## 📌 핵심 정리

1. **쿼리 키는 데이터의 정체성** — 계층적 배열로 설계하면 prefix 매칭 무효화가 가능.
2. **`staleTime`은 fresh로 간주할 시간**, **`gcTime`은 옵저버 0 이후 캐시 보존 시간** — 완전히 다른 차원.
3. **stale-while-revalidate**: stale이어도 즉시 보여주고 백그라운드에서 재검증 — UX의 핵심.
4. **`invalidateQueries`는 "stale로 마킹 + 활성 옵저버 refetch"** — 화면에 없는 쿼리는 즉시 fetch하지 않음.
5. **키 설계가 곧 캐시 전략** — 무효화 단위와 데이터 정체성을 미리 그려두라.

---

## 🤔 생각해볼 문제

**Q1.** `['users', 'list', filters]`에서 `filters`가 매 렌더마다 새로 생성되는 객체이고 내용은 동일하다면, 캐시는 어떻게 동작하는가?

**Q2.** `staleTime: Infinity`로 설정한 쿼리는 어떤 경우에 다시 fetch 되는가?

**Q3.** "활성 옵저버가 있을 때만 즉시 refetch"라는 동작이 왜 합리적인가? 모든 invalidate에서 즉시 fetch하면 무엇이 문제인가?

> 💡 **해설**
>
> **Q1.** 같은 캐시 항목으로 인식된다. React Query의 `hashKey`는 `JSON.stringify`로 직렬화할 때 객체 키를 정렬하기 때문에, 참조가 달라도 내용이 같으면 같은 해시가 나온다. 즉, `{ role: 'admin', sort: 'asc' }`와 새로 만들어진 동일 내용의 객체는 같은 캐시 키를 만든다. 단, 함수나 Date 객체 같은 비직렬화 가능 값이 들어가면 동작이 달라질 수 있으니 키는 순수 데이터로만 구성하는 게 안전하다.
>
> **Q2.** (1) `queryClient.invalidateQueries`로 명시적 무효화. (2) `queryClient.refetchQueries`로 강제 refetch. (3) `queryClient.setQueryData`로 직접 캐시 갱신(이건 fetch가 아니라 캐시 덮어쓰기). (4) `gcTime`이 지나서 캐시가 GC된 후 다시 마운트. 즉, 시간 기반 트리거는 절대 발동하지 않고, 명시적 호출 또는 캐시 소실로만 다시 fetch 된다.
>
> **Q3.** 화면에 보이지 않는 데이터는 "지금 당장" 정확할 필요가 없다 — 다음에 누군가 그 화면을 다시 열 때 정확하면 충분하다. 모든 invalidate에서 즉시 fetch 하면, 예를 들어 게시물 하나 작성했을 때 사이드바, 알림, 통계, 추천 등 수십 개의 화면 밖 쿼리가 동시에 fetch되어 서버에 폭격이 들어간다. "필요한 시점까지 지연"이 자원 효율의 핵심 원리이고, React Query는 이 원리를 옵저버 카운트로 자연스럽게 구현한다.

---

<div align="center">

**[⬅️ 이전: 서버 상태는 다르다](./01-server-state-is-different.md)** | **[🏠 홈으로](../README.md)** | **[다음: 동기화 — 백그라운드 갱신 ➡️](./03-background-sync-dedup.md)**

</div>
