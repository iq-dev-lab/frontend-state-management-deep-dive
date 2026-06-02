# Valtio — 가변 스타일 + Proxy + 스냅샷

---

## 🎯 핵심 질문

1. Valtio의 `proxy(initial)`은 *가변 객체*를 만든다. 그렇다면 React의 *불변 비교*(`===`)와는 어떻게 양립하는가?
2. `useSnapshot(state)`은 어떻게 *접근한 경로만* 구독하게 만드는가? — *접근 추적 Proxy*의 이중 사용.
3. `Object.freeze`와 *structural sharing*이 `snapshot`에서 어떤 역할을 하는가? 매 렌더마다 새 객체를 만드는가?
4. `subscribe(state, callback)`과 `subscribeKey(state, 'k', callback)`은 어떻게 다르게 작동하는가?
5. Valtio가 MobX보다 *작은 번들*(~3KB)로 같은 자동 추적을 달성한 비결은?

---

## 🔍 왜 이게 존재하는가

### 문제: 가변 편의 + React 호환을 동시에

MobX는 가변 스타일이 강력하지만 *React 동시성 모드*와 까다롭게 어울린다. 이유: React는 *렌더링이 중간에 중단/재시작*될 수 있다고 가정하는데, MobX의 Reaction은 *즉시 동기 알림*을 보낸다. 그래서 `useSyncExternalStore` 래퍼가 필요하고, 일부 까다로운 케이스(Suspense, transition)에서는 tearing(렌더링 중 일관성 깨짐) 위험이 있다.

Valtio는 *Poimandres 팀(Jotai/Zustand 제작자들)*이 이 갭을 메우기 위해 만들었다. 설계 철학:

1. *가변 스타일을 보존* — `state.x = 1` 가능.
2. *React 컴포넌트에는 불변 스냅샷* — `useSnapshot`이 매 렌더에 freeze된 객체를 줌.
3. *접근 추적* — 컴포넌트가 *읽은 경로*만 구독 → 정확한 리렌더.
4. *useSyncExternalStore* 기반 → 동시성 모드 안전.

```ts
import { proxy, useSnapshot } from 'valtio'

const state = proxy({ count: 0, name: 'Alice' })

function Counter() {
  const snap = useSnapshot(state)
  return <div>{snap.count}</div>
  // count만 읽음 → name 변경 시 리렌더 안 됨
}

// 외부에서 가변 변경
state.count++          // Counter 리렌더
state.name = 'Bob'     // Counter 리렌더 안 됨
```

핵심 통찰: **상태는 가변 Proxy, 컴포넌트가 보는 것은 불변 스냅샷.** 두 세계를 다리 놓는다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: snapshot과 state를 혼동하지 말 것

#### ❌ 오해 1: snap에 직접 쓰기

```tsx
function Counter() {
  const snap = useSnapshot(state)
  return <button onClick={() => snap.count++}>  // ❌ TypeError: read-only
    {snap.count}
  </button>
}

// ✅ 변경은 state에
function Counter() {
  const snap = useSnapshot(state)
  return <button onClick={() => state.count++}>
    {snap.count}
  </button>
}
```

snap은 `Object.freeze`된 객체다. 변경은 *원본 proxy*인 `state`에 해야 한다. 이게 Valtio의 *역할 분리*다: 읽기 = snap, 쓰기 = state.

#### ❌ 오해 2: useSnapshot 결과를 useEffect 의존성으로

```tsx
function Sync() {
  const snap = useSnapshot(state)
  useEffect(() => {
    api.sync(snap.profile)  // ⚠️ snap.profile은 매 렌더에 새 참조?
  }, [snap.profile])
}
```

structural sharing 덕분에 `snap.profile`은 *원본 `state.profile`이 안 바뀌었으면* 같은 참조다. 그래서 위 코드는 의도대로 작동한다 — 하지만 *알고 쓰는 것*과 *우연히 작동하는 것*은 다르다. 명시적으로는 `subscribeKey` 사용이 더 안전.

#### ❌ 오해 3: snap을 외부로 전달

```tsx
function Parent() {
  const snap = useSnapshot(state)
  return <Child data={snap} />   // ⚠️ Child가 snap.x를 읽으면 Child 구독이 아니라 Parent 구독
}
```

접근 추적은 *useSnapshot이 호출된 컴포넌트*에 종속된다. Child가 `snap.x`를 읽어도 *Parent의 구독*이 되어, `state.x` 변경 시 Parent 전체가 리렌더된다. Child도 정밀하게 구독하려면 `useSnapshot(state)`을 직접 호출해야 한다.

---

## ✨ 올바른 이해와 사용

### After: state는 가변, snap은 불변

```tsx
import { proxy, useSnapshot, subscribe, subscribeKey } from 'valtio'

const cartState = proxy({
  items: [] as { id: string; price: number; qty: number }[],
  coupon: null as string | null,
  get total() {
    // ✨ getter도 추적됨
    const sub = this.items.reduce((s, i) => s + i.price * i.qty, 0)
    return this.coupon === 'SALE10' ? sub * 0.9 : sub
  },
})

// 가변 액션 — 그냥 함수
const actions = {
  addItem(item: { id: string; price: number }) {
    const existing = cartState.items.find(i => i.id === item.id)
    if (existing) existing.qty++
    else cartState.items.push({ ...item, qty: 1 })
  },
  applyCoupon(code: string) { cartState.coupon = code },
}

// 컴포넌트 — useSnapshot
function CartTotal() {
  const snap = useSnapshot(cartState)
  return <div>합계: {snap.total}원</div>   // total getter만 구독
}

function ItemList() {
  const { items } = useSnapshot(cartState)   // items만 구독
  return <ul>{items.map(i => <li key={i.id}>{i.id} × {i.qty}</li>)}</ul>
}

// 외부 구독 — React 밖에서
subscribeKey(cartState, 'coupon', (newCoupon) => {
  analytics.send('coupon-applied', { code: newCoupon })
})
```

각 컴포넌트는 *자신이 읽은 경로*만 구독한다. `cartState.items.push(...)`는 `items`/`total`을 읽은 컴포넌트만 리렌더, `coupon`만 읽은 컴포넌트는 영향 없음.

---

## 🔬 내부 동작 원리

### 1. proxy(): 가변 reactive 객체

```ts
// Valtio 핵심 (개념 코드 — 50줄로 압축)
const listeners = new WeakMap<object, Set<(path: string[]) => void>>()
const proxyCache = new WeakMap<object, object>()

function proxy<T extends object>(initial: T, path: string[] = []): T {
  if (proxyCache.has(initial)) return proxyCache.get(initial) as T

  const ls = new Set<(p: string[]) => void>()
  listeners.set(initial, ls)

  const p = new Proxy(initial, {
    get(t, key, receiver) {
      const v = Reflect.get(t, key, receiver)
      // 중첩 객체는 lazy proxy
      if (typeof v === 'object' && v !== null) {
        return proxy(v, [...path, String(key)])
      }
      return v
    },
    set(t, key, value, receiver) {
      const ok = Reflect.set(t, key, value, receiver)
      const fullPath = [...path, String(key)]
      // 자신과 모든 조상에게 변경 알림
      ls.forEach(fn => fn(fullPath))
      notifyAncestors(t, fullPath)
      return ok
    },
    deleteProperty(t, key) {
      const ok = Reflect.deleteProperty(t, key)
      ls.forEach(fn => fn([...path, String(key)]))
      return ok
    },
  })

  proxyCache.set(initial, p)
  return p as T
}

function subscribe<T extends object>(p: T, cb: (ops: any[]) => void) {
  const ls = listeners.get(getRaw(p))!
  ls.add(cb)
  return () => ls.delete(cb)
}
```

MobX와 비교했을 때 *극단적으로 단순*하다 — Atom, Derivation, Reaction 같은 클래스가 없다. 그냥 *변경 경로를 listener에게 푸시*할 뿐이다.

### 2. snapshot(): 불변 스냅샷 + structural sharing

매 변경마다 *새 스냅샷*을 만들지만, *변경되지 않은 가지*는 *이전 스냅샷과 같은 참조*를 재사용한다 — *structural sharing*. Immer와 같은 원리다.

```ts
// 개념 코드
const snapshotCache = new WeakMap<object, { version: number; snap: object }>()
const versions = new WeakMap<object, number>()

function snapshot<T extends object>(p: T): Readonly<T> {
  const raw = getRaw(p)
  const currentVersion = versions.get(raw) ?? 0
  const cached = snapshotCache.get(raw)

  if (cached && cached.version === currentVersion) return cached.snap as T

  // 캐시 미스 → 새 스냅샷 빌드
  const snap: any = Array.isArray(raw) ? [] : {}
  for (const key of Object.keys(raw)) {
    const v = (raw as any)[key]
    snap[key] = typeof v === 'object' && v !== null
      ? snapshot(proxy(v))   // 재귀: 자식도 structural sharing
      : v
  }
  Object.freeze(snap)        // 🔒 변경 불가
  snapshotCache.set(raw, { version: currentVersion, snap })
  return snap
}
```

핵심 통찰: **변경된 *경로*의 객체만 새로 만들어진다.** `state.deeply.nested.value = 1`을 호출하면 `nested`와 `deeply`와 root의 *세 스냅샷 노드*만 새로 생성되고, 형제 가지(`state.other.tree`)는 *이전과 같은 참조*다. 그래서 `snap.other.tree`를 의존성으로 쓴 `useMemo`/`useEffect`는 재실행되지 않는다.

### 3. useSnapshot: 접근 추적의 두 번째 레이어

`useSnapshot`은 *스냅샷*을 또 한 번 *Proxy로 감싼다*. 이번 Proxy의 역할은 *읽은 경로 기록*.

```ts
// 개념 코드
function useSnapshot<T extends object>(p: T): Readonly<T> {
  const accessedPaths = useRef(new Set<string>()).current

  const snap = useSyncExternalStore(
    // subscribe
    (onChange) => subscribe(p, (ops) => {
      // 변경 경로 중 하나가 우리가 읽은 경로면 리렌더
      const changedPaths = ops.map(op => op.path.join('.'))
      if (changedPaths.some(cp => accessedPaths.has(cp))) {
        onChange()
      }
    }),
    // getSnapshot
    () => snapshot(p),
  )

  // 스냅샷을 추적용 Proxy로 한 번 더 감싸기
  return new Proxy(snap, {
    get(t, key) {
      accessedPaths.add(String(key))   // 경로 기록
      const v = Reflect.get(t, key)
      return typeof v === 'object' && v !== null
        ? trackProxy(v, [String(key)], accessedPaths)
        : v
    },
  }) as T
}
```

요약하면 *세 단계의 Proxy*가 작동한다:

1. **proxy(state)**: 가변 변경을 감지해 listener에게 푸시.
2. **snapshot(state)**: 불변 스냅샷 (Object.freeze + structural sharing).
3. **useSnapshot의 트래킹 Proxy**: 컴포넌트가 *어떤 경로*를 읽었는지 기록.

3번이 1번의 변경 알림과 매칭되어, *접근한 경로*가 *변경된 경로*에 포함될 때만 리렌더가 일어난다.

### 4. subscribe / subscribeKey

`subscribe(state, callback)`은 *state의 어디든* 바뀌면 콜백 호출. `callback(ops)`의 `ops`는 *변경 작업 목록*: `[{ op: 'set', path: ['user', 'name'], value: 'Bob', prevValue: 'Alice' }]`.

```ts
import { subscribe, subscribeKey } from 'valtio/utils'

// 전체 구독 — ops 검사로 필터링
const unsub1 = subscribe(state, (ops) => {
  for (const op of ops) {
    if (op.path[0] === 'user') console.log('user 변경:', op)
  }
})

// 특정 키 구독 — 더 효율적
const unsub2 = subscribeKey(state, 'count', (newCount) => {
  console.log('count:', newCount)
})

// 정리
unsub1(); unsub2()
```

내부적으로 `subscribeKey`는 `subscribe`의 thin wrapper로, *경로 필터링*을 미리 해두는 것이다. React 컴포넌트 밖에서 (e.g., analytics, persistence) 자주 쓰인다.

---

## 💻 실전 실험

### 실험 1: 정밀한 리렌더 검증

```tsx
const state = proxy({
  user: { name: 'Alice', age: 30 },
  cart: { items: [] as string[] },
})

let nameRenders = 0
let cartRenders = 0

function NameView() {
  nameRenders++
  const snap = useSnapshot(state)
  return <div>{snap.user.name}</div>
}

function CartView() {
  cartRenders++
  const snap = useSnapshot(state)
  return <div>{snap.cart.items.length}</div>
}

// 초기 렌더: nameRenders=1, cartRenders=1
state.user.name = 'Bob'       // → nameRenders=2, cartRenders=1
state.user.age = 31            // → 변화 없음 (둘 다 age 안 읽음)
state.cart.items.push('apple') // → cartRenders=2
```

`user.age`는 *아무도 읽지 않았으므로* 변경해도 어떤 컴포넌트도 리렌더되지 않는다. 이게 Valtio의 정밀도.

### 실험 2: structural sharing 직접 관찰

```ts
const state = proxy({ a: { x: 1 }, b: { y: 2 } })
const s1 = snapshot(state)
state.a.x = 99
const s2 = snapshot(state)

console.log(s1 === s2)         // false — 루트는 다름
console.log(s1.a === s2.a)     // false — a 경로가 바뀜
console.log(s1.b === s2.b)     // true  ✨ b는 안 바뀜 → 참조 공유
```

이 동작 덕분에 `useMemo([snap.b])`는 b가 안 바뀌면 *재계산 안 됨*. React.memo도 마찬가지로 자식 컴포넌트 리렌더를 차단할 수 있다.

### 실험 3: 비동기 액션도 자연스럽게

```ts
const state = proxy({ user: null as User | null, loading: false })

async function loadUser(id: string) {
  state.loading = true
  try {
    state.user = await fetch(`/api/users/${id}`).then(r => r.json())
  } finally {
    state.loading = false
  }
}

// 컴포넌트
function UserView() {
  const snap = useSnapshot(state)
  if (snap.loading) return <Spinner />
  if (!snap.user) return null
  return <div>{snap.user.name}</div>
}
```

MobX와 달리 `runInAction`이 필요 없다. *어디서든* 그냥 `state.x = v`. 비동기 흐름이 자연스럽다.

---

## 📊 리렌더·번들 비교

| 비교 | Valtio | MobX | Zustand | Immer + useState |
|---|---|---|---|---|
| 번들 (min+gz) | ~3KB | ~16KB | ~3KB | ~3KB(Immer만) |
| 자동 추적 | ✅ snap + accessedPaths | ✅ Reaction | ❌ selector | ❌ |
| 가변 변경 | ✅ proxy state | ✅ observable | ❌ set(prev → next) | ✅ draft 안에서 |
| React 동시성 | ✅ useSyncExternalStore | ⚠️ 일부 케이스 tearing | ✅ | ✅ |
| computed | getter (lazy 비교 없음) | computed 캐시 | derive 헬퍼 | ❌ |
| 외부 구독 | subscribe / subscribeKey | autorun / reaction | subscribe | ❌ |
| TypeScript | 우수 | 우수 | 우수 | 우수 |

Valtio는 *MobX의 정신을 작은 번들로*. 단, computed의 *값 비교 캐싱*은 없다 — getter는 매 snapshot마다 다시 호출된다.

---

## 🤔 트레이드오프

**장점**
- *극도로 단순한* 코드 — `proxy()`와 `useSnapshot()` 두 함수가 거의 전부.
- 가변 + 불변의 가장 깨끗한 조합.
- React 동시성 모드 안전 (useSyncExternalStore).
- 번들이 작음.

**단점**
- *computed 캐싱 없음* — 무거운 파생값은 직접 메모이제이션 필요.
- 디버깅 시 *어떤 경로 때문에 리렌더됐는지* 추적 어려움 (devtools는 있음).
- snapshot이 매 변경마다 새로 만들어지므로 (structural sharing은 있지만), 매우 큰 객체는 메모리 압박 가능.
- *SSR*: snapshot이 React 트리 외부에서 만들어지면 직렬화 시점 차이로 hydration mismatch 가능.

---

## 📌 핵심 정리

- **Valtio = proxy state + 불변 snapshot**: 가변 편의와 React 호환을 양립.
- **3-layer Proxy**: ① 가변 추적 proxy, ② 불변 snapshot, ③ accessedPaths 트래킹 proxy.
- **Structural sharing**: 변경된 경로만 새 객체, 나머지는 참조 공유 → React.memo·useMemo와 자연스럽게 호환.
- **useSyncExternalStore 기반** → React 18 동시성 모드에서 tearing 없음.
- **subscribe / subscribeKey**: React 밖 구독 — analytics, 영속화, 동기화에 사용.
- **번들 ~3KB**: MobX보다 5배 작지만, computed 캐싱은 없음.

---

## 🤔 생각해볼 문제

**Q1.** `useSnapshot(state)`을 호출한 컴포넌트가 *조건부로* 어떤 키를 읽을 때(`if (cond) snap.x`), 다음 렌더에서 `cond`가 false가 되면 `x`는 여전히 구독되는가?

**Q2.** `proxy({ list: [...] })`에서 `state.list.sort()`를 호출하면 어떤 일이 일어나는가? 모든 인덱스 변경이 알림으로 발생하는가?

**Q3.** `useSnapshot(state)`이 매 렌더마다 새 객체를 반환하면 React는 *항상* 리렌더해야 하지 않는가? 어떻게 정밀한 리렌더가 가능한가?

> 💡 **해설**
>
> **Q1.** *재구독은 매 렌더마다 재계산*된다. accessedPaths는 useRef로 보관되지만, Valtio의 실제 구현은 *useSnapshot 호출 시점*마다 새 트래킹 Proxy를 만들고 *그 렌더의 accessedPaths*를 기준으로 다음 변경 시 비교한다. 따라서 `cond`가 false가 되어 `snap.x`에 접근하지 않으면 다음번에 `state.x` 변경은 리렌더를 트리거하지 않는다. MobX의 동적 의존성 재배선과 같은 원리다. 단, 자세한 동작은 버전에 따라 다르므로 상용 코드에서는 `subscribeKey`로 명시 구독이 더 안전할 때도 있다.
>
> **Q2.** `Array.prototype.sort`는 *제자리(in-place) 정렬*이므로 인덱스마다 `set` 트랩이 호출된다. 길이가 100인 배열이면 최악의 경우 100번의 set 알림. Valtio는 *마이크로태스크 배칭*으로 한 tick 내 변경을 묶지만, listener에게는 *ops 배열*에 모두 들어간다. 만약 *원자적 교체*가 의도라면 `state.list = [...state.list].sort(...)`로 한 번의 set으로 묶는 게 더 효율적이다. 이는 Vue 3 reactivity도 동일한 트레이드오프를 가진다.
>
> **Q3.** Valtio는 `useSyncExternalStore`의 `getSnapshot`을 *snapshot 캐시*와 함께 사용한다. 상태가 *바뀌지 않았으면* `snapshot(state)`이 *이전과 동일한 참조*를 반환한다 (version 캐시). useSyncExternalStore가 그 동등성을 보고 리렌더를 건너뛴다. 상태가 *바뀌면* 새 snapshot이 만들어지지만, useSyncExternalStore + accessedPaths 매칭 로직이 *내가 읽은 경로*가 바뀐 경우에만 onChange를 호출한다 — 그래서 다른 컴포넌트가 읽은 경로 변경은 우리 컴포넌트의 subscribe 콜백 자체를 무시한다. *알림 채널은 공유하지만, 리렌더 결정은 컴포넌트별로 따로 판단*하는 게 핵심이다.

---

<div align="center">

**[⬅️ 이전: MobX](./02-mobx-internals.md)** | **[🏠 홈으로](../README.md)** | **[다음: 가변 vs 불변 — Immer의 구조 공유 ➡️](./04-immer-structural-sharing.md)**

</div>
