# 비동기 원자 — Suspense 연동

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `atom(async (get) => fetch(...))`가 *Promise를 throw*해서 React Suspense와 연동되는 메커니즘은 무엇인가?
- `loadable(atom)`은 비동기 atom을 `{ state: 'loading' | 'hasData' | 'hasError' }` 형태로 어떻게 변환하는가?
- Recoil의 `selector` async와 Jotai의 async atom은 무엇이 다른가? 의존성 그래프에서 비동기 노드가 어떻게 다뤄지는가?
- `useAtomValue(asyncAtom)`와 `useAtom(asyncAtom)`의 차이, 그리고 Suspense fallback과의 관계는?
- 비동기 atom을 React Query/RTK Query와 함께 쓰는 경계는 어디인가? `atomWithQuery` 통합이 해결하는 것은?

---

## 🔍 왜 이게 존재하는가

### 문제: 비동기 데이터의 로딩 상태를 컴포넌트마다 직접 다루기

```tsx
// ❌ 보일러플레이트가 폭발하는 패턴
function UserProfile({ id }: { id: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetch(`/api/users/${id}`)
      .then(r => r.json())
      .then(data => { if (!cancelled) { setUser(data); setLoading(false); } })
      .catch(err => { if (!cancelled) { setError(err); setLoading(false); } });
    return () => { cancelled = true; };
  }, [id]);

  if (loading) return <Spinner />;
  if (error) return <ErrorView error={error} />;
  if (!user) return null;
  return <Profile user={user} />;
}
```

이 패턴은 5줄짜리 UI에 30줄의 인프라가 붙은 형태입니다. 비동기 atom은 이 인프라를 *atom 정의로 흡수*합니다.

```tsx
// ✅ Jotai async atom
const userAtom = atomFamily((id: string) =>
  atom(async () => {
    const res = await fetch(`/api/users/${id}`);
    return res.json() as Promise<User>;
  })
);

function UserProfile({ id }: { id: string }) {
  const user = useAtomValue(userAtom(id));
  return <Profile user={user} />;
}

// 사용처
<Suspense fallback={<Spinner />}>
  <ErrorBoundary fallback={<ErrorView />}>
    <UserProfile id="42" />
  </ErrorBoundary>
</Suspense>
```

로딩과 에러 *분기*가 컴포넌트 본문에서 사라지고, Suspense/ErrorBoundary가 *선언적으로* 처리합니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: "비동기 atom = useEffect 대체"라고만 이해

```tsx
// ❌ 동기 atom과 비동기 atom을 같은 hook 시그니처로 가정
const dataAtom = atom(async (get) => {
  const id = get(currentIdAtom);
  const res = await fetch(`/api/${id}`);
  return res.json();
});

function View() {
  const data = useAtomValue(dataAtom);
  // ↑ 이 줄에서 컴포넌트가 *throw*된다 (Promise pending 동안)
  // → Suspense 경계가 없으면 *부모로 끝없이 throw*되어 앱 전체 깨짐
  return <div>{data.name}</div>;
}

function App() {
  return <View />;  // ❌ Suspense 없음
}
```

비동기 atom은 *반드시* 상위에 `<Suspense fallback={...}>`가 있어야 합니다. 동기 atom과 *호환되는 hook*이지만 *런타임 의미*는 다릅니다.

### Before 2: 비동기 atom을 set으로 update하려고 시도

```tsx
// ❌ 비동기 read-only atom에 set 시도
const userAtom = atom(async () => fetch('/api/user').then(r => r.json()));

function Bad() {
  const [user, setUser] = useAtom(userAtom);  // setUser가 undefined!
  setUser({ ...user, name: 'new' });  // ❌ TypeError
}
```

`atom(async (get) => ...)`은 read-only atom입니다. write가 필요하면 *write atom*을 따로 정의합니다.

### Before 3: "atomFamily는 메모리 누수 위험이 있다고 들었다"

```tsx
// ❌ atomFamily에 동적으로 변하는 키를 마구 사용
const userAtomFamily = atomFamily((id: string) =>
  atom(async () => fetch(`/api/users/${id}`).then(r => r.json()))
);

// 검색창에서 입력할 때마다 새 키
const userAtom = userAtomFamily(searchQuery);
// → 키 "a", "ab", "abc", "abcd" ... 모두 atom 인스턴스 누적
// → 메모리 누수
```

`atomFamily.remove(id)` 또는 weakref 기반 키, 또는 *완성된 키만* 인덱싱하는 디바운스가 필요합니다.

---

## ✨ 올바른 이해와 사용

### After 1: Suspense + ErrorBoundary 묶음 패턴

```tsx
// 표준 boilerplate-free 패턴
function Page() {
  return (
    <ErrorBoundary FallbackComponent={ErrorView}>
      <Suspense fallback={<Spinner />}>
        <UserProfile id="42" />
        <UserPosts id="42" />
      </Suspense>
    </ErrorBoundary>
  );
}

// UserProfile과 UserPosts가 *각각* async atom을 읽음
// → 둘이 *병렬 fetch*되고, 둘 다 끝나야 Suspense fallback이 사라짐
// → "waterfall" 없이 자연스러운 병렬화
```

### After 2: `loadable`로 fallback 없이 처리

```tsx
import { atom } from 'jotai';
import { loadable } from 'jotai/utils';

const userAtom = atom(async (get) => fetch(`/api/user`).then(r => r.json()));
const userLoadable = loadable(userAtom);

function UserProfile() {
  const state = useAtomValue(userLoadable);
  // state: { state: 'loading' } | { state: 'hasData', data: User } | { state: 'hasError', error: unknown }

  if (state.state === 'loading') return <Spinner />;
  if (state.state === 'hasError') return <div>Error</div>;
  return <Profile user={state.data} />;
}
```

`loadable`은 Promise를 throw하지 *않고* discriminated union으로 변환합니다. **Suspense 없이도** 비동기 atom을 다룰 수 있어 점진적 마이그레이션에 유용합니다.

### After 3: write atom으로 mutation 패턴

```tsx
// 비동기 read + 명령형 write 분리
const userIdAtom = atom('42');

const userAtom = atom(async (get) => {
  const id = get(userIdAtom);
  const res = await fetch(`/api/users/${id}`);
  return res.json() as Promise<User>;
});

// write atom — userIdAtom을 변경하면 userAtom이 자동 refetch
const refreshUserAtom = atom(null, (get, set, newId: string) => {
  set(userIdAtom, newId);
});

function UserView() {
  const user = useAtomValue(userAtom);
  const refresh = useSetAtom(refreshUserAtom);
  return (
    <div>
      <Profile user={user} />
      <button onClick={() => refresh('99')}>Switch to 99</button>
    </div>
  );
}
```

`userIdAtom` 변경 → `userAtom` 의존성 그래프가 dirty → 자동 refetch → 새 Promise → Suspense fallback → 새 데이터.

---

## 🔬 내부 동작 원리

### 1. Promise를 throw해서 Suspense를 트리거하는 메커니즘

React Suspense는 다음 흐름으로 동작합니다.

```
컴포넌트 렌더 중 어떤 hook이 Promise를 throw
  ↓
React가 throw를 catch
  ↓
"이 컴포넌트는 아직 렌더 불가"로 표시
  ↓
가장 가까운 <Suspense fallback={X}/>로 X를 렌더
  ↓
Promise resolved 시 컴포넌트 재시도
```

Jotai의 `useAtomValue(asyncAtom)`는 atom의 현재 값이 Promise이고 미해결 상태면 **그 Promise를 throw**합니다.

```typescript
// 의사 코드
function useAtomValue(atom) {
  const value = atomStore.get(atom);
  if (value instanceof Promise) {
    throw value;  // ← Suspense 트리거
  }
  return value;
}
```

### 2. 의존성 그래프에서 비동기 노드

```typescript
const idAtom = atom('42');                                // 동기
const userAtom = atom(async (get) => fetch(...));         // 비동기
const greetingAtom = atom((get) => `Hi ${get(userAtom).name}`);  // 동기지만 비동기에 의존

// greetingAtom 평가:
// 1. get(userAtom) → Promise<User> (혹은 cached User)
// 2. 만약 cached가 있으면 동기적으로 계산
// 3. 없으면 평가 자체가 Promise 반환 → greetingAtom도 비동기처럼 동작
```

비동기 의존성은 *전염*됩니다 — 비동기 atom에 의존하는 atom은 자신도 비동기처럼 다뤄집니다(Suspense throw).

### 3. atomFamily — 키 기반 동적 atom

```typescript
// 단순화된 구현
function atomFamily<P, A>(initialize: (param: P) => Atom<A>) {
  const atoms = new Map<P, Atom<A>>();
  return (param: P) => {
    if (!atoms.has(param)) {
      atoms.set(param, initialize(param));
    }
    return atoms.get(param)!;
  };
}

// 사용
const userAtom = atomFamily((id: string) =>
  atom(async () => fetch(`/api/users/${id}`).then(r => r.json()))
);
userAtom('42'); // Atom 인스턴스 A
userAtom('42'); // 같은 인스턴스 A (캐시 히트)
userAtom('99'); // 다른 인스턴스 B
```

캐시는 평생 유지되므로 동적 키에 주의가 필요합니다. `atomFamily.remove(param)`으로 명시적 정리하거나, weak key를 쓰는 옵션이 필요합니다.

### 4. Recoil selector vs Jotai async atom

```typescript
// Recoil
const userQuery = selector({
  key: 'userQuery',
  get: async ({ get }) => {
    const id = get(userIdState);
    return fetch(`/api/users/${id}`).then(r => r.json());
  },
});
// Recoil은 selector 캐시 + atomFamily/selectorFamily로 매개변수화

// Jotai
const userAtom = atomFamily((id: string) =>
  atom(async () => fetch(`/api/users/${id}`).then(r => r.json()))
);
```

본질적으로 *같은 모델*이지만 API가 다릅니다. Recoil은 `key`(전역 문자열 키) 필수, Jotai는 atom 참조 자체가 식별자.

### 5. atomWithQuery — React Query 통합

```typescript
import { atomWithQuery } from 'jotai-tanstack-query';

const userAtom = atomWithQuery((get) => ({
  queryKey: ['users', get(userIdAtom)],
  queryFn: async ({ queryKey: [, id] }) => {
    const res = await fetch(`/api/users/${id}`);
    return res.json();
  },
}));

// useAtomValue(userAtom) → React Query의 캐싱/dedup/refetch 모두 활용
// + Jotai의 atom 합성 가능
```

서버 상태의 캐싱·무효화는 React Query가 잘 풉니다(Ch6 참고). atom 합성과 React Query의 강점을 결합한 것이 `atomWithQuery`입니다.

---

## 💻 실전 실험

### 실험 1: Suspense 병렬 fetch 확인

```tsx
const userAtom = atom(async () => {
  console.log('user fetch start');
  await new Promise(r => setTimeout(r, 1000));
  console.log('user fetch end');
  return { name: 'IQ' };
});

const postsAtom = atom(async () => {
  console.log('posts fetch start');
  await new Promise(r => setTimeout(r, 1000));
  console.log('posts fetch end');
  return [{ id: 1, title: 'Hi' }];
});

function User() { const u = useAtomValue(userAtom); return <div>{u.name}</div>; }
function Posts() { const p = useAtomValue(postsAtom); return <div>{p.length}</div>; }

function App() {
  return (
    <Suspense fallback="loading...">
      <User />
      <Posts />
    </Suspense>
  );
}

// 콘솔:
// user fetch start
// posts fetch start
// (1초 후)
// user fetch end
// posts fetch end
// → 병렬 1초. waterfall 없음.
```

### 실험 2: loadable로 fallback 없이 처리

```tsx
import { loadable } from 'jotai/utils';

const userLoadable = loadable(userAtom);

function User() {
  const s = useAtomValue(userLoadable);
  return (
    <div>
      {s.state === 'loading' && <Spinner />}
      {s.state === 'hasError' && <span>Error</span>}
      {s.state === 'hasData' && <span>{s.data.name}</span>}
    </div>
  );
}
// Suspense 없이 동작. 점진적 마이그레이션이나 fallback이 부적절한 위치에 적합.
```

### 실험 3: 의존성 변경 시 자동 refetch

```tsx
const idAtom = atom(1);
const userAtom = atom(async (get) => {
  const id = get(idAtom);
  await new Promise(r => setTimeout(r, 500));
  return { id, name: `User${id}` };
});

function App() {
  const setId = useSetAtom(idAtom);
  return (
    <>
      <Suspense fallback="loading">
        <User />
      </Suspense>
      <button onClick={() => setId(n => n + 1)}>Next user</button>
    </>
  );
}
function User() { const u = useAtomValue(userAtom); return <div>{u.name}</div>; }

// 버튼 클릭 → idAtom 변경 → userAtom 의존성 dirty → 새 Promise → Suspense fallback → 새 데이터
```

---

## 📊 리렌더·번들 비교

```
useEffect 패턴 (직접 fetch + setState)
  코드 줄 수      : 30~40 (loading/error/cancel 포함)
  보일러플레이트  : 컴포넌트마다 반복
  리렌더 정밀도   : 부모 + 자식 (props drilling 시 더)
  캐싱            : 없음 (수동 구현 필요)
  병렬화          : 수동 (Promise.all)

Jotai async atom
  코드 줄 수      : 5~10
  보일러플레이트  : atom 정의 1회, 컴포넌트는 useAtomValue 1줄
  리렌더 정밀도   : atom 단위
  캐싱            : atom 인스턴스 단위
  병렬화          : 자연스러움 (각 atom이 독립 Promise)

Jotai + React Query (atomWithQuery)
  추가 비용       : @tanstack/react-query 12.8KB gzip
  추가 가치       : staleTime, refetch, dedup, mutation rollback 등
  적합            : 서버 상태가 풍부한 큰 앱

번들 크기 (gzip)
  jotai 코어              : 3.7KB
  jotai/utils (loadable)  : 추가 ~1KB
  jotai-tanstack-query    : 추가 ~13KB (react-query 포함)
```

---

## 🤔 트레이드오프

```
Jotai async atom만 (React Query 없이):
  ✅ 가볍고 단순. 추가 라이브러리 없음
  ✅ Suspense + ErrorBoundary와 자연스러움
  ✅ atom 합성으로 derived 데이터 자연스러움
  ❌ 캐시 무효화 수동 — refetch는 의존성 변경 시만
  ❌ stale-while-revalidate, dedup, 백그라운드 갱신 직접 구현 필요
  ❌ mutation 후 캐시 갱신도 직접

Jotai + atomWithQuery (React Query 통합):
  ✅ 서버 상태 베스트프랙티스 (Ch6)
  ✅ atom 합성 + React Query 캐싱 둘 다 활용
  ❌ 번들 +13KB
  ❌ React Query 학습 추가

Suspense vs loadable:
  Suspense  : 선언적, 분기 코드 사라짐, 병렬 fetch 자연스러움
              단, 상위 Suspense 경계 필수, RSC 환경에서 더 자연스러움
  loadable  : 명시적 분기 처리, Suspense 없이 동작, 점진적 도입

언제 useAsync hook이나 useEffect로 충분한가:
  - 비동기 데이터가 1~2곳에만 있는 작은 앱
  - 캐싱 무관 (매번 fresh fetch가 정답)
  - SSR 없는 클라이언트-only 도구

언제 React Query를 따로 쓰는 게 나은가:
  - Jotai 도입 의향 없음
  - 서버 상태가 전부, 클라이언트 전역 거의 없음
  - React Query의 풍부한 API 직접 활용
```

---

## 📌 핵심 정리

```
async atom 핵심
─────────────────────────────────────────────────────
atom(async (get) => fetch(...))
  → 평가 결과가 Promise
  → useAtomValue가 미해결 Promise를 throw
  → Suspense fallback 표시
  → 해결 시 재렌더

Suspense 트리거 메커니즘
─────────────────────────────────────────────────────
React 컴포넌트 렌더 중 Promise throw
  → 가장 가까운 <Suspense>의 fallback 렌더
  → Promise resolved → 자동 재시도

비동기 의존성 전염
─────────────────────────────────────────────────────
asyncAtom에 의존하는 atom은 자신도 비동기 동작
  → 깊은 의존성 그래프에서 Suspense는 자연스럽게 전파

write atom으로 refetch 트리거
─────────────────────────────────────────────────────
set(idAtom, newId) → userAtom 의존성 dirty → 새 Promise

loadable로 명시적 처리
─────────────────────────────────────────────────────
loadable(asyncAtom)
  → throw 안 함
  → { state: 'loading' | 'hasData' | 'hasError' } 반환
  → Suspense 없는 환경, 부분 분기 처리

atomFamily 동적 키
─────────────────────────────────────────────────────
무한히 다른 키 → 메모리 누수 가능
  → atomFamily.remove() 또는 debounce/throttle

서버 상태가 본격적이면 atomWithQuery
─────────────────────────────────────────────────────
캐싱·무효화·dedup·mutation rollback이 모두 자연스러워짐
  → React Query 학습이 필요하지만 가치 큼
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 atom에 의존하는 두 컴포넌트 A, B가 있고, A가 먼저 마운트되어 fetch가 진행 중이다. 이 상태에서 B가 마운트되면 *두 번째 fetch*가 발생하는가? 같은 Promise를 공유하는가?

**Q2.** `atom(async (get) => get(idAtom))`에서 idAtom 값이 빠르게 1 → 2 → 3으로 바뀌면, 마지막 데이터로 정확히 끝나는가? 아니면 race condition으로 *오래된 데이터*가 마지막에 도착할 수 있는가?

**Q3.** Suspense fallback과 React 18 동시성 모드(`startTransition`)는 어떻게 상호작용하는가? 비동기 atom 의존성이 변경될 때 *이전 화면을 유지하면서* 백그라운드에서 새 데이터를 가져오게 만들려면?

> 💡 **해설**
>
> **Q1.** 같은 atom 인스턴스는 *같은 Promise를 공유*한다. Jotai의 atom store는 atom별로 현재 값(Promise 포함)을 보관하며, 마운트 순서와 무관하게 같은 atom을 구독한 모든 컴포넌트가 같은 Promise를 받는다. A가 fetch 중일 때 B가 구독하면 그 *진행 중인 Promise*를 받아 같은 Suspense에 throw된다. 두 번째 fetch는 발생하지 않는다.
>
> **Q2.** Jotai는 atom 평가 시 *최신 의존성 값*만 기록한다. idAtom이 1→2→3으로 빠르게 바뀌면 각 변경마다 *새 비동기 평가*가 시작되지만, atom store는 가장 최근에 시작된 평가의 결과만 commit한다. 이전 평가는 결과가 도착해도 무시된다(stale check). 단, 이는 Jotai 내부 구현에 의존하므로 본인 손으로 race를 피하려면 `AbortController`를 fetch에 연결해 *실제 네트워크 요청을 취소*하는 게 안전하다. React Query는 이 처리를 표준으로 제공한다.
>
> **Q3.** `startTransition`으로 의존성 atom을 update하면 React는 새 Promise가 해결될 때까지 *현재 화면을 유지*하고 새 트리를 백그라운드에서 준비한다. `useTransition`의 `isPending`으로 진행 표시 가능. 핵심은 set 호출을 `startTransition(() => setId(newId))`로 감싸는 것이다. 이는 Suspense fallback을 보여주지 않고 자연스럽게 데이터 전환을 만든다. React 18의 동시성 기능과 Jotai async atom은 잘 어울리도록 설계되었다.

---

<div align="center">

**[⬅️ 이전: 구독 정밀도](./03-atom-subscription-precision.md)** | **[🏠 홈으로](../README.md)** | **[다음: 트레이드오프 — 상태 분산 ➡️](./05-tradeoffs-fragmentation.md)**

</div>
