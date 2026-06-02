# MobX — observable · reaction · autorun

---

## 🎯 핵심 질문

1. `observable(obj)`는 객체를 *어떻게* Proxy로 래핑하는가? 클래스 인스턴스, Map, Set, Array는 각각 어떻게 처리되는가?
2. `autorun(() => ...)`은 *어떻게* 콜백 내부에서 접근된 모든 observable을 자동으로 구독하는가? — 전역 *현재 실행 중인 derivation* 스택.
3. `computed`는 어떻게 *lazy*하게 작동하는가? "dirty"/"clean"/"stale" 상태와 캐시 무효화는 언제 일어나는가?
4. `reaction(track, effect)`이 `autorun`과 다른 점은? 왜 *track*과 *effect* 두 단계를 분리하는가?
5. MobX의 내부 클래스인 `Atom`, `ObservableValue`, `Derivation`, `Reaction`은 각각 어떤 역할을 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 명시적 구독은 코드를 오염시킨다

Redux 스타일은 *명시적*이다 — `selector`를 작성하고, `useSelector`로 구독한다. Zustand도 마찬가지로 selector를 받는다. 이건 *예측 가능한 추적*이지만 보일러플레이트가 늘어난다.

```ts
// Redux/Zustand 스타일 — 명시적 selector
const name = useSelector((s: RootState) => s.user.profile.name)
const age = useSelector((s: RootState) => s.user.profile.age)
const lang = useSelector((s: RootState) => s.user.preferences.language)
// ❌ 3개 필드를 쓰면 3번의 selector 등록
```

MobX는 정반대다 — *읽으면 구독된다*.

```ts
const UserCard = observer(() => {
  return <div>
    {state.user.profile.name}        {/* 자동 구독 */}
    {state.user.profile.age}         {/* 자동 구독 */}
    {state.user.preferences.language}{/* 자동 구독 */}
  </div>
})
// ✅ 코드에 '구독'이라는 단어가 없음
```

이게 가능하려면 두 가지 메커니즘이 필요하다:

1. **모든 속성 접근을 가로채는 도구** → `Proxy` (Chapter 4-01에서 다룸)
2. **"지금 누가 읽고 있는가"를 추적하는 전역 컨텍스트** → MobX의 `globalState.trackingDerivation`

이 둘이 합쳐지면, *변수를 읽는 순간 → 현재 실행 중인 derivation이 자동 구독*하는 마법이 완성된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: observer 밖에서 읽으면 추적되지 않는다

#### ❌ 오해 1: `observer`로 감싸지 않은 컴포넌트에서 observable 사용

```tsx
import { observable } from 'mobx'
import { observer } from 'mobx-react-lite'

const state = observable({ count: 0 })

// ❌ observer 누락
function Counter() {
  return <div>{state.count}</div>
}

// state.count가 바뀌어도 리렌더 안 됨
```

`observer`가 없으면 함수 컴포넌트는 *MobX의 Reaction 컨텍스트*에서 실행되지 않는다. 접근은 일어나지만 *누가 읽고 있는지*가 등록되지 않아 구독이 안 된다.

#### ❌ 오해 2: 비동기 콜백에서 observable 접근

```ts
autorun(() => {
  fetch('/api').then(() => {
    console.log(state.count)  // ❌ 이미 autorun 추적 종료됨
  })
})
```

`autorun` 콜백이 *동기적으로 끝난* 시점에 trackingDerivation이 해제된다. `.then`은 마이크로태스크로 나중에 실행되어 추적 컨텍스트 밖이다. 결과: `state.count` 변경에도 autorun이 재실행되지 않음. 비동기 작업은 `reaction`이나 `when`을 써야 한다.

#### ❌ 오해 3: `computed`를 함수처럼 매번 호출

```ts
class Cart {
  items = observable.array<Item>([])
  // ❌ 그냥 메서드 — 매번 재계산
  total() {
    return this.items.reduce((s, i) => s + i.price, 0)
  }
}

// ✅ computed — 의존성 미변경 시 캐시 반환
class Cart {
  items = observable.array<Item>([])
  get total() {
    return this.items.reduce((s, i) => s + i.price, 0)
  }
}
// 사용 시 makeObservable(this, { total: computed })
```

`computed`는 *순수 함수*를 위한 lazy 캐시다. observer 컴포넌트가 같은 frame에서 `cart.total`을 여러 번 읽어도 단 한 번만 계산된다.

---

## ✨ 올바른 이해와 사용

### After: makeAutoObservable + observer

```tsx
import { makeAutoObservable } from 'mobx'
import { observer } from 'mobx-react-lite'

class UserStore {
  profile = { name: 'Alice', age: 30 }
  preferences = { language: 'ko' }

  constructor() {
    makeAutoObservable(this)  // 모든 속성을 observable로, getter는 computed로
  }

  get displayName() {
    return `${this.profile.name} (${this.preferences.language})`
  }

  updateName(name: string) {
    this.profile.name = name  // 직접 변경 — Proxy 트랩이 알림
  }
}

const store = new UserStore()

const UserCard = observer(() => (
  <div>
    <h1>{store.displayName}</h1>     {/* computed 구독 */}
    <p>나이: {store.profile.age}</p>  {/* 직접 구독 */}
  </div>
))

// store.profile.name = 'Bob' → displayName과 name을 읽은 컴포넌트만 리렌더
// store.profile.age = 31    → age를 읽은 컴포넌트만 리렌더
```

핵심 규칙:
- *상태 클래스*: `makeAutoObservable(this)`
- *컴포넌트*: `observer(...)` 또는 `observer` HOC
- *비동기*: `reaction`/`when`/`runInAction`
- *복잡한 파생*: `computed` (getter)

---

## 🔬 내부 동작 원리

### 1. observable의 다형성: 객체 종류별 다른 래핑

```ts
// MobX 내부 (개념 코드)
function observable<T>(value: T): T {
  if (Array.isArray(value))     return createObservableArray(value)
  if (value instanceof Map)     return createObservableMap(value)
  if (value instanceof Set)     return createObservableSet(value)
  if (isPlainObject(value))     return createObservableObject(value)
  if (typeof value === 'object') return value  // 클래스 인스턴스는 makeObservable 필요
  return new ObservableValue(value)  // 원시값은 boxed
}
```

각 컨테이너 타입은 *전용 클래스*를 가진다 — `ObservableArray`, `ObservableMap`, `ObservableSet`, `ObservableObject`. 모두 내부에 *Atom*을 들고 있다.

**Atom**은 MobX의 가장 기본 단위 — *변경 가능한 무언가*를 표현한다. 두 가지 메서드만 있다:

```ts
class Atom {
  reportObserved() {
    // 현재 실행 중인 derivation에 'this를 읽었음'을 등록
    if (globalState.trackingDerivation) {
      globalState.trackingDerivation.newObserving.add(this)
    }
  }
  reportChanged() {
    // 나를 구독하는 모든 derivation을 dirty 표시 → 다음 tick에 재실행
    this.observers.forEach(d => d.onBecomeStale())
  }
}
```

`ObservableValue.get()` → `atom.reportObserved()` 호출 → 의존성 등록.
`ObservableValue.set(v)` → 값 저장 후 `atom.reportChanged()` → 구독자 dirty.

### 2. autorun의 마법: 전역 trackingDerivation

```ts
// MobX 내부 (개념 코드 — 약 40줄로 압축)
const globalState = {
  trackingDerivation: null as Derivation | null,
  pendingReactions: [] as Reaction[],
}

class Reaction {
  observing = new Set<Atom>()      // 현재 구독 중인 atom들
  newObserving = new Set<Atom>()   // 이번 실행에서 새로 본 atom들

  track(fn: () => void) {
    const prev = globalState.trackingDerivation
    globalState.trackingDerivation = this   // 1. 자신을 스택에 push
    this.newObserving.clear()
    try {
      fn()                                  // 2. 사용자 콜백 실행
                                            //    → atom.reportObserved()가
                                            //      this.newObserving에 추가
    } finally {
      globalState.trackingDerivation = prev // 3. 스택 pop
      this.diff()                           // 4. observing ↔ newObserving 비교
                                            //    → 구독 추가/제거
    }
  }

  onBecomeStale() {
    // atom이 변경됨 → 다음 microtask에 재실행 예약
    globalState.pendingReactions.push(this)
    schedule(() => this.runReactions())
  }

  runReactions() {
    this.track(this.fn)
  }
}

function autorun(fn: () => void) {
  const reaction = new Reaction()
  reaction.fn = fn
  reaction.track(fn)  // 즉시 실행 + 의존성 수집
  return () => reaction.dispose()
}
```

핵심: **사용자 콜백 실행 중 *전역 변수*에 "지금 누가 추적 중인지" 등록 → atom의 read 시 그 변수를 확인**. 이게 자동 구독의 본질이다.

`observer(Component)`도 내부적으로 `Reaction`을 만들어 *컴포넌트 렌더 함수*를 그 Reaction의 `fn`으로 사용한다. 단지 `onBecomeStale`이 React의 `forceUpdate` 또는 `useSyncExternalStore`를 트리거하도록 연결되어 있다.

### 3. computed의 dirty 추적

`computed`는 *lazy*하고 *캐시된* derivation이다. 세 상태를 가진다:

| 상태 | 의미 |
|---|---|
| `NOT_TRACKING` | 아무도 안 봄 → 의존성 추적 안 함 |
| `UP_TO_DATE` | 캐시 유효 |
| `POSSIBLY_STALE` | 의존성 중 하나가 바뀜 → 재계산 *필요할 수도* |
| `STALE` | 재계산 필요 |

```ts
class ComputedValue<T> {
  value: T | undefined
  state = NOT_TRACKING
  derivation: () => T

  get(): T {
    this.reportObserved()  // 누군가 나를 읽음 → atom처럼 등록

    if (this.state === UP_TO_DATE) return this.value!  // ✅ 캐시 적중

    // STALE이거나 처음 → 재계산
    const prev = globalState.trackingDerivation
    globalState.trackingDerivation = this
    try {
      this.value = this.derivation()
      this.state = UP_TO_DATE
    } finally {
      globalState.trackingDerivation = prev
    }
    return this.value
  }

  onBecomeStale() {
    if (this.state === UP_TO_DATE) {
      this.state = POSSIBLY_STALE
      // 즉시 재계산하지 않음 — 다음 read까지 지연
      this.observers.forEach(o => o.onBecomeStale())
    }
  }
}
```

`a.b.total` 같은 computed가 100개 컴포넌트에서 읽혀도 *원본 의존성이 바뀌지 않으면* 재계산 0회. 의존성이 바뀌면 *처음 read하는 컴포넌트*가 재계산을 트리거하고, 나머지는 캐시를 본다.

추가 최적화: *value 비교*. 재계산 결과가 이전과 같으면 (`Object.is`) observer들에게 알리지 않는다 → 불필요한 리렌더 차단.

### 4. reaction: track과 effect의 분리

```ts
reaction(
  () => state.user.name,              // ① 추적 함수 — 의존성 수집
  (name, prevName) => {               // ② 효과 함수 — 추적 없이 실행
    analytics.send('name-changed', { name, prevName })
  },
  { fireImmediately: false }
)
```

`autorun`과의 차이:

- `autorun(fn)`: *fn 전체*에서 접근된 모든 것을 구독, 변경 시 *fn 전체* 재실행.
- `reaction(track, effect)`: *track*에서 접근된 것만 구독. *effect*는 추적 컨텍스트 *없이* 실행 — effect 내부의 observable 접근은 구독 안 됨.

왜 분리하는가? **사이드 이펙트와 의존성 수집을 분리**하기 위해서다.

```ts
// ❌ autorun이면 fetch 응답 처리에서 읽은 observable까지 구독
autorun(() => {
  fetch(`/api/user/${state.userId}`)
    .then(r => r.json())
    .then(d => { state.profile = d })  // 이 안의 state 접근도 의도치 않게 추적
})

// ✅ reaction은 명확
reaction(
  () => state.userId,                  // 이것만 구독
  async (id) => {                       // 효과는 깔끔히 분리
    const r = await fetch(`/api/user/${id}`)
    state.profile = await r.json()
  }
)
```

`when(predicate, effect)`은 *predicate가 true가 되는 *최초의* 순간*에 effect를 한 번만 실행하는 특수형이다. async/await 형태도 지원: `await when(() => state.ready)`.

---

## 💻 실전 실험

### 실험 1: 동적 의존성 — 조건부 접근

```ts
const state = makeAutoObservable({
  showAge: true,
  name: 'Alice',
  age: 30,
})

autorun(() => {
  console.log(state.name)
  if (state.showAge) console.log(state.age)
})

// 초기 출력: Alice / 30
state.age = 31         // → Alice / 31 (재실행)
state.showAge = false  // → Alice (이후 age 미구독)
state.age = 32         // → 출력 없음! age는 더 이상 추적 안 됨
state.showAge = true   // → Alice / 32 (age 다시 추적 시작)
```

`track` 메서드가 *매 실행마다* `observing`과 `newObserving`을 비교해 구독 그래프를 동적으로 재배선하기 때문이다. `useEffect`의 dependency array를 *자동으로* 계산한다고 생각하면 된다.

### 실험 2: computed 캐싱 검증

```ts
class Cart {
  items: { price: number }[] = []
  callCount = 0

  constructor() { makeAutoObservable(this) }

  get total() {
    this.callCount++   // ⚠️ computed 안에서 observable 변경 — 사실은 금지
    return this.items.reduce((s, i) => s + i.price, 0)
  }
}

const c = new Cart()
runInAction(() => { c.items = [{ price: 100 }, { price: 200 }] })

autorun(() => console.log('total:', c.total))   // total: 300, callCount: 1
console.log(c.total, c.total, c.total)           // 캐시 적중 → callCount 그대로

runInAction(() => c.items.push({ price: 50 }))  // items 변경
// autorun이 재실행 → c.total 다시 호출 → callCount 증가
```

같은 frame에서 100번 읽어도 한 번만 계산된다. 이게 MobX의 *킬러 피처*다.

### 실험 3: Spy/Trace로 디버깅

```ts
import { spy, trace } from 'mobx'

// 모든 MobX 이벤트 로깅
spy(event => {
  if (event.type === 'update') console.log('🔄', event.name, event.newValue)
  if (event.type === 'reaction') console.log('⚡ Reaction:', event.name)
})

// 특정 reaction이 *왜 트리거됐는지* 추적
autorun(() => {
  trace()  // 다음 실행 시 콘솔에 '어떤 observable 변경 때문인지' 출력
  return state.user.name
})
```

`trace()`는 디버거 분기점도 제공한다 (`trace(true)`) — 의존성 변경 시점에 자동으로 breakpoint.

---

## 📊 리렌더·번들 비교

| 비교 | MobX 6 | Zustand | Jotai | Recoil |
|---|---|---|---|---|
| 자동 구독 | ✅ Proxy + Reaction | ❌ selector 필요 | ❌ atom 분리 | ❌ atom 분리 |
| computed 캐싱 | ✅ 내장 | ❌ 직접 메모 | ✅ 파생 atom | ✅ selector |
| 번들 크기 (min+gz) | ~16KB | ~3KB | ~4KB | ~22KB |
| 클래스/함수 스타일 | 둘 다 | 함수 | 함수 | 함수 |
| TypeScript | 우수 (decorator도 가능) | 우수 | 우수 | 양호 |
| React 동시성 | useSyncExternalStore 사용 | ✅ | ✅ | ⚠️ |
| 학습 곡선 | 중-상 (개념 많음) | 낮음 | 중 | 중 |

MobX는 *번들이 크지만* 대형 도메인 모델에서 보일러플레이트를 압도적으로 줄인다 — *상태 도메인이 복잡할수록* ROI가 커진다.

---

## 🤔 트레이드오프

**장점**
- 가변 스타일 그대로 → 직관적 (`user.name = 'Bob'`).
- 자동 구독으로 selector 보일러플레이트 0.
- computed의 lazy 캐싱이 강력함.
- OOP 도메인 모델과 자연스럽게 어울림.

**단점**
- "왜 이 컴포넌트가 리렌더됐는가" 추적이 어려움 — `trace()`로도 한계.
- `observer` 누락 시 *조용히 실패* (리렌더 안 됨).
- 클래스 스타일은 React 함수 컴포넌트 트렌드와 어긋남.
- 번들이 큼.
- 비동기 액션은 `runInAction`이나 `flow` 같은 별도 도구가 필요.

---

## 📌 핵심 정리

- **observable**은 객체 종류별로 다른 클래스(`ObservableObject`, `ObservableArray` 등)로 래핑하고, 모두 내부에 *Atom*을 가진다.
- **Atom**은 `reportObserved` / `reportChanged` 두 메서드로 의존성 수집과 변경 알림을 담당한다.
- **autorun**은 전역 `trackingDerivation`을 스택처럼 push/pop해서, 콜백 실행 중 접근된 모든 atom이 자동으로 구독되도록 만든다.
- **computed**는 lazy + 캐시 + 값 비교의 3단 최적화로, 같은 frame 내 반복 호출을 1회 계산으로 줄인다.
- **reaction**은 track과 effect를 분리해 의존성 수집의 *범위*를 명확히 한다.
- **observer**는 컴포넌트 렌더 함수를 Reaction에 감싸 자동 구독을 가능케 한다.

---

## 🤔 생각해볼 문제

**Q1.** `observer` 없는 컴포넌트에서 `state.count`를 1000번 읽으면 어떤 일이 일어나는가? 메모리 누수가 발생하는가?

**Q2.** `computed`로 정의된 getter 안에서 다른 `computed`를 호출하면 의존성 그래프는 어떻게 형성되는가? 캐시는 어떻게 무효화되는가?

**Q3.** `autorun(() => state.list.forEach(x => console.log(x.name)))`에서 `state.list[0].age = 31`로 변경하면 autorun이 재실행되는가? 그 이유는?

> 💡 **해설**
>
> **Q1.** 1000번의 *읽기*가 그대로 일어난다. Atom의 `reportObserved`는 호출되지만 `globalState.trackingDerivation`이 `null`이므로 *어디에도 등록되지 않는다*. 메모리 누수도 없고 구독도 생기지 않는다 — 그저 평범한 객체 읽기와 같다. 다만 컴포넌트가 변경에 반응하지 않으므로 *조용한 버그*가 된다. 이런 silent failure를 막으려면 `configure({ enforceActions: 'observed', observableRequiresReaction: true })`를 설정한다.
>
> **Q2.** 외부 computed가 실행될 때 `trackingDerivation`이 외부 computed로 설정되어 있고, 안쪽 computed의 `get()` 호출 시 `reportObserved`가 외부 computed를 *옵저버로* 등록한다. 즉, *외부 computed가 안쪽 computed를 구독*한다. 안쪽 computed의 의존성(원본 atom)이 바뀌면 → 안쪽이 `POSSIBLY_STALE` → 외부도 `POSSIBLY_STALE`로 전파. 다음 read 시점에 안쪽 → 외부 순으로 lazy 재계산. 안쪽이 *값 비교로 미변경*이면 외부의 캐시는 유지된다 — 이게 MobX의 "값 기반 무효화"의 강력함이다.
>
> **Q3.** 두 경우로 나뉜다. (a) `state.list`가 `observable.array`로 만들어진 ObservableArray라면 `.forEach`가 *길이*와 *각 인덱스*를 추적하지만 *각 요소의 내부 속성*은 그 요소가 observable이어야 추적된다. (b) `x.name`만 읽고 `x.age`는 안 읽으므로, `x.age = 31`은 *추적되지 않은 속성의 변경* → autorun 재실행 안 됨. 이게 MobX의 정확성이다 — 읽은 만큼만 반응. 만약 `x.name`도 같이 바꿨다면 재실행된다. *깊은 구조에서도 읽지 않은 필드는 노이즈가 되지 않는다*는 보장이 MobX의 핵심 가치다.

---

<div align="center">

**[⬅️ 이전: Proxy 트랩](./01-proxy-traps.md)** | **[🏠 홈으로](../README.md)** | **[다음: Valtio — 가변 스타일 + Proxy + 스냅샷 ➡️](./03-valtio-snapshot.md)**

</div>
