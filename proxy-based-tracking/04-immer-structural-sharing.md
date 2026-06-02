# 가변 vs 불변 — Immer의 구조 공유

---

## 🎯 핵심 질문

1. `produce(state, draft => { draft.x = 1 })`는 *어떻게* 원본을 보존하면서도 가변 코드를 허용하는가? Proxy가 변경을 *기록*만 한다는 것은 무슨 뜻인가?
2. *Structural sharing*이란 무엇인가? 변경된 경로의 객체와 미변경 경로의 객체는 메모리에서 어떻게 다른가?
3. `Object.freeze`와 *copy-on-write*가 어떻게 결합되는가? *base*, *draft*, *modified* 객체의 상태 전이.
4. Proxy 생성·트랩 비용 vs deep clone 비용 — 어느 시점에 Immer가 이득이고, 어느 시점에 손해인가?
5. Redux Toolkit이 reducer에 Immer를 *내장*한 이유는? 가변 reducer가 어떻게 불변 업데이트가 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 불변 업데이트는 *맞지만 끔찍하게* 보일러플레이트

React/Redux의 원칙: *상태는 불변*. 변경하려면 *새 객체*를 만들어야 한다. 깊은 객체에서 한 필드만 바꿔도 모든 조상을 복제해야 한다.

```ts
// 손으로 쓴 불변 업데이트 — 깊을수록 끔찍
const next = {
  ...state,
  user: {
    ...state.user,
    profile: {
      ...state.user.profile,
      address: {
        ...state.user.profile.address,
        city: 'Seoul',
      },
    },
  },
}
```

깊이 4의 한 필드를 바꾸려고 *4번의 스프레드*. 실수로 한 단계 빼먹으면 의도치 않은 *공유 변경*이 일어난다. 배열은 더 끔찍: `[...arr.slice(0, i), { ...arr[i], x: 1 }, ...arr.slice(i + 1)]`.

Immer는 이걸 *가변 문법*으로 바꿔준다:

```ts
import { produce } from 'immer'

const next = produce(state, draft => {
  draft.user.profile.address.city = 'Seoul'
})
// next는 새 객체, state는 그대로
// state.user.profile.preferences는 next에서도 같은 참조 (structural sharing)
```

핵심 통찰: **`draft`는 가짜 가변 객체다 — Proxy로 변경을 *기록*만 하고, 마지막에 *변경된 경로만* 복제해 새 불변 객체를 만든다.** 변경되지 않은 가지는 원본과 *같은 참조*를 공유한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: draft의 정체를 오해하면 함정

#### ❌ 오해 1: draft를 produce 밖으로 가져가기

```ts
let escaped: any
const next = produce({ x: 1 }, draft => {
  escaped = draft
  draft.x = 2
})
// produce 종료 후
escaped.x        // ❌ Error: Cannot perform 'get' on a proxy that has been revoked
```

produce가 끝나면 draft Proxy는 *revoke* 된다 (`Proxy.revocable`로 만들어졌기 때문). 이후 접근은 에러. *draft는 produce 안에서만 살아 있는 임시 객체*다.

#### ❌ 오해 2: 비동기에서 draft 사용

```ts
const next = produce(state, async (draft) => {
  draft.loading = true
  const data = await fetch('/api')
  draft.data = await data.json()   // ❌ revoke 됨
})
```

`produce` 콜백이 *동기적으로 반환*해야 한다. 비동기는 `produce`의 *async 모드*를 써야 한다:

```ts
const next = await produce(state, async (draft) => {
  draft.loading = true
  draft.data = await fetch('/api').then(r => r.json())
})
// async produce는 promise를 반환, draft는 await 동안 유효
```

#### ❌ 오해 3: 원본 객체 변경

```ts
const next = produce(state, draft => {
  draft.x = 1
  state.x = 999   // ❌ 원본을 직접 변경 — Immer 우회
})
// next.x === 1 이지만 state.x도 999가 되어 불변 약속 깨짐
```

Immer가 만드는 보장은 *draft를 통해서만 변경하면 원본이 안전하다*는 것. 원본을 직접 만지면 그 보장이 무효화된다.

---

## ✨ 올바른 이해와 사용

### After: produce로 깔끔한 가변 스타일

```ts
import { produce } from 'immer'

interface AppState {
  user: { name: string; profile: { age: number; address: { city: string } } }
  cart: { items: { id: string; qty: number }[] }
}

// 단순 업데이트
const next1 = produce(state, draft => {
  draft.user.profile.address.city = 'Busan'
})

// 배열 push/splice/sort — 가변 메서드 그대로
const next2 = produce(state, draft => {
  draft.cart.items.push({ id: 'apple', qty: 1 })
  draft.cart.items.sort((a, b) => a.id.localeCompare(b.id))
})

// 조건부 업데이트
const next3 = produce(state, draft => {
  const item = draft.cart.items.find(i => i.id === 'apple')
  if (item) item.qty++
})

// curried — partial application
const incrementAge = produce((draft: AppState) => {
  draft.user.profile.age++
})
const next4 = incrementAge(state)
```

`produce`는 *Redux reducer*에 자연스럽게 들어맞는다 — 액션마다 `produce`로 감싸면, *명령형 코드*로 *불변 업데이트*를 얻는다. 이게 Redux Toolkit의 `createSlice`가 reducer를 이렇게 작성하게 하는 이유다.

---

## 🔬 내부 동작 원리

### 1. produce의 3단계: snapshot → draft → finalize

```ts
// 개념 코드
function produce<T>(base: T, recipe: (draft: T) => void): T {
  // 1. base를 *수정하지 않고* draft Proxy로 감싸기
  const scope = createScope(base)
  const draft = createProxy(base, scope)

  try {
    // 2. recipe 실행 — draft에 가해진 변경이 scope에 기록됨
    const result = recipe(draft)
    if (result !== undefined) {
      // recipe가 새 값을 반환하면 그게 next
      return result as T
    }

    // 3. scope에 기록된 변경을 토대로 next 만들기
    return finalize(scope, draft) as T
  } finally {
    revokeAll(scope)  // draft Proxy revoke
  }
}
```

핵심은 *scope*: produce가 추적하는 *모든 draft 노드의 상태*. 노드마다 다음 정보를 가진다:

```ts
interface DraftState {
  base: object              // 원본 참조
  copy: object | null       // 복사본 (lazy)
  modified: boolean         // 이 노드가 변경됐는가
  parent: DraftState | null // 부모 노드
  revoke: () => void        // Proxy 해제 함수
}
```

### 2. Copy-on-Write — 변경 시점에만 복사

처음에는 *복사 안 함*. `draft.user.profile.x = 1`처럼 *쓰기*가 일어날 때 비로소 *변경된 노드*만 복사한다.

```ts
// set 트랩 (개념 코드)
function setTrap(state: DraftState, key: string, value: unknown) {
  if (!state.modified) {
    // 처음 변경 — 얕은 복사 만들고 modified 표시
    state.copy = shallowCopy(state.base)
    state.modified = true
    // 부모도 modified로 전파 (조상도 결국 새 객체가 되어야 하므로)
    markParentModified(state)
  }
  (state.copy as any)[key] = value
  return true
}

// get 트랩 (개념 코드)
function getTrap(state: DraftState, key: string) {
  const source = state.copy ?? state.base
  const value = (source as any)[key]
  if (isObject(value)) {
    // 자식도 lazy proxy로
    return createChildProxy(value, state, key)
  }
  return value
}
```

이 패턴이 *copy-on-write*. 변경되지 않은 *형제 가지*는 끝까지 복사되지 않고, 최종 next 객체에서 *원본과 같은 참조*로 포함된다.

### 3. Finalize: structural sharing의 실현

```ts
// 개념 코드
function finalize(scope: Scope, draft: DraftState): unknown {
  if (!draft.modified) return draft.base  // ✨ 미변경 → 원본 반환

  const result = draft.copy as any
  // 자식들도 재귀적으로 finalize
  for (const key of Object.keys(result)) {
    const child = result[key]
    if (isDraft(child)) {
      result[key] = finalize(scope, getState(child))
    }
  }
  Object.freeze(result)   // 🔒 결과는 freeze
  return result
}
```

핵심 동작:
- `modified === false`인 노드: *base를 그대로 반환* → 부모의 copy에서 *원본과 같은 참조* 보존.
- `modified === true`인 노드: copy를 finalize하고 freeze.

**결과: 변경 경로만 새 객체, 미변경 가지는 참조 공유.**

### 4. 메모리/성능 그림

```
        original (state)
           /  \
          a    b
         / \   |
        x   y  z

state.a.x = 99 변경 시:

        original           next
           /  \           /    \
          a    b────────→b      a'    ← a'는 새 객체
         / \              \    / \
        x   y──┐           ↓   x'  y  ← x'는 새 값
              └────────────y      ↑
                              (같은 참조)
```

수정된 가지(a, x)만 새 객체. 형제(b, z, y)는 next에서 *원본과 같은 참조*. 부모 체인(루트)도 새 객체 (구성이 달라졌으므로).

### 5. 성능 트레이드오프

| 시나리오 | 손 작성 spread | deep clone (lodash.cloneDeep) | Immer |
|---|---|---|---|
| 깊은 객체 1필드 변경 | 빠름 (필요한 곳만 복사) | 느림 (전체 복사) | 빠름 (변경 경로만) |
| 얕은 객체 1필드 변경 | 매우 빠름 | 빠름 | Proxy 오버헤드로 *느릴 수 있음* |
| 배열 10개 항목 push | 직접 spread는 N번 복사 | 매번 deep | 한 번의 copy-on-write |
| 메모리 (next 크기) | 변경 경로만 새 객체 | 전체 새 객체 | 변경 경로만 새 객체 |
| 가독성 | ❌ | ⚠️ | ✅ |

벤치마크: 작은 상태에서는 Immer의 Proxy 비용이 손 작성 spread보다 *느릴 수 있다*. 중간~큰 상태와 복잡한 변경 패턴에서는 Immer가 빠르고 깔끔하다.

Immer에는 *autoFreeze* 옵션이 있다 — 기본 활성. 결과 객체를 freeze해 *우연한 가변 변경*을 막는다. 프로덕션에서 freeze 비용이 부담되면 `setAutoFreeze(false)`로 끈다.

---

## 💻 실전 실험

### 실험 1: structural sharing 직접 확인

```ts
const state = {
  a: { x: 1, y: 2 },
  b: { z: 3, list: [10, 20] },
}

const next = produce(state, draft => {
  draft.a.x = 99
})

console.log(next === state)           // false  — 루트는 다름
console.log(next.a === state.a)       // false  — a 변경됨
console.log(next.a.y === state.a.y)   // true   — y는 그대로
console.log(next.b === state.b)       // true ✨ — b 미변경, 참조 공유
console.log(next.b.list === state.b.list)  // true ✨
```

`next.b === state.b`가 true라는 점이 핵심. React.memo로 감싼 `<B data={state.b} />`는 *리렌더 안 됨*. 이게 Immer의 React 친화성.

### 실험 2: Redux Toolkit 스타일

```ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit'

interface CartState {
  items: { id: string; qty: number }[]
  coupon: string | null
}

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [], coupon: null } as CartState,
  reducers: {
    // ⬇️ 가변 스타일! 내부적으로 Immer가 감싸줌
    addItem(state, action: PayloadAction<{ id: string }>) {
      const existing = state.items.find(i => i.id === action.payload.id)
      if (existing) existing.qty++
      else state.items.push({ id: action.payload.id, qty: 1 })
    },
    applyCoupon(state, action: PayloadAction<string>) {
      state.coupon = action.payload
    },
    clear(state) {
      state.items = []
      state.coupon = null
    },
  },
})
```

Redux Toolkit은 *Redux의 불변 약속*을 깨지 않으면서도 *명령형 코드*로 reducer를 쓰게 해준다. Immer 없이는 reducer가 50줄짜리 스프레드 지옥이 된다.

### 실험 3: original / current 헬퍼

```ts
import { produce, original, current } from 'immer'

produce(state, draft => {
  draft.user.name = 'Bob'

  console.log(original(draft.user))   // { name: 'Alice', ... } — base 그대로
  console.log(current(draft.user))    // { name: 'Bob', ... }   — 현재 draft 스냅샷

  // current는 *non-Proxy* plain object — 외부 라이브러리에 안전하게 넘길 수 있음
  externalLib.process(current(draft.user))
})
```

`original`은 *원본 base*에 접근, `current`는 *현재 draft 상태의 일반 객체 스냅샷*. 외부 라이브러리(JSON 직렬화, 비교 함수 등)에 draft를 넘기면 Proxy로 인해 동작이 깨질 수 있는데, `current`로 변환하면 안전.

---

## 📊 리렌더·번들 비교

| 관점 | Immer | structuredClone | spread 직접 작성 |
|---|---|---|---|
| 번들 | ~3KB (gzip) | 0 (네이티브) | 0 |
| 가독성 | ✅ | ⚠️ deep copy | ❌ 깊으면 끔찍 |
| structural sharing | ✅ | ❌ 전체 복사 | ⚠️ 작성자 책임 |
| Date/Map/Set 지원 | enableMapSet 필요 | ✅ | 수동 |
| Class 인스턴스 | immerable 마커 필요 | ❌ 프로토타입 손실 | 수동 |
| 비동기 | async produce | ✅ | ✅ |

Immer는 *불변 업데이트 작성기*다. *읽기 측*에는 영향 없음 — React.memo, useMemo의 `===` 비교는 structural sharing 덕분에 잘 작동.

---

## 🤔 트레이드오프

**장점**
- 가장 깔끔한 *불변 업데이트* 작성 방법.
- structural sharing으로 React.memo와 자연스럽게 호환.
- Redux Toolkit, Zustand의 `immer` 미들웨어로 광범위하게 사용.
- TypeScript 추론 우수 (draft 타입 = 원본 타입).

**단점**
- Proxy 오버헤드 — 매우 작은 상태에서는 손 작성 spread보다 느릴 수 있음.
- draft 외부 유출 시 revoke 에러 — 함정.
- Class 인스턴스, Map, Set 등 비표준 타입은 마커/플러그인 필요.
- autoFreeze로 인한 *우연한 freeze된 객체 변경 시도* 디버깅 어려움.
- 결과 객체가 freeze되어 있어 다른 라이브러리와 충돌 가능.

---

## 📌 핵심 정리

- **Immer는 가변 문법으로 불변 객체를 만든다** — draft Proxy가 변경을 *기록*하고, 마지막에 변경된 경로만 복사.
- **Copy-on-write**: 처음에는 복사 안 함, *쓰기 시점*에 해당 노드만 얕은 복사.
- **Structural sharing**: 미변경 가지는 next에서도 원본과 같은 참조 → React.memo·useMemo와 친화.
- **3 헬퍼**: `original(draft)` (base 접근), `current(draft)` (plain 스냅샷), `produce.curry` (partial application).
- **Redux Toolkit이 내장한 이유**: reducer의 보일러플레이트를 90% 제거하면서도 불변 약속을 깨지 않음.
- **트레이드오프**: Proxy 비용 vs 가독성 — 중간~큰 상태에서 거의 항상 이득.

---

## 🤔 생각해볼 문제

**Q1.** `produce`로 만든 next 객체에 *외부에서* `next.x = 99`를 하면 어떤 일이 일어나는가? autoFreeze 설정에 따라 결과가 달라지는가?

**Q2.** `produce(state, draft => { draft.a = draft.b })`처럼 *draft 내부의 값을 다른 곳에 대입*하면 어떤 일이 일어나는가? a와 b가 같은 참조를 공유하는가?

**Q3.** Immer가 `Map`, `Set`을 기본 지원하지 않는 이유는? `enableMapSet()`은 내부적으로 무엇을 활성화하는가?

> 💡 **해설**
>
> **Q1.** autoFreeze가 켜져 있으면(기본값) `next`는 `Object.freeze`되어 있으므로 strict mode에서 *TypeError*, non-strict에서는 *조용히 무시*된다. autoFreeze가 꺼져 있으면 변경이 적용되지만 *불변 약속이 깨진다* — 다른 곳에서 next를 *base로 다시 produce*했을 때 변경된 가지가 의도와 다를 수 있다. 권장: autoFreeze는 켠 채로 두고, 변경이 필요하면 *다시 produce*를 호출.
>
> **Q2.** draft 내부에서 `draft.a = draft.b`를 하면, Immer는 *draft.b의 base 객체*를 a의 새 값으로 설정한다 — 즉 a와 b가 *같은 원본 객체*를 가리킨다. 이후 `draft.b.x = 1`로 변경하면 *Immer가 draft.b만 modified로 표시하고 새 copy를 만든다*. 그래서 next.b는 새 객체, next.a는 *원본 b*가 된다 (참조 분기). 다만 이건 직관과 다를 수 있어 위험한 패턴. 명시적으로 의도하려면 `current(draft.b)`로 plain 객체를 복사해 대입하는 게 안전.
>
> **Q3.** Map과 Set은 *Proxy로 트랩하기 까다롭다* — `get`/`has`/`set` 같은 메서드 호출이 모두 *프로토타입의 메서드*를 통해 일어나므로 단순 트랩으로는 작동하지 않는다. `Map.prototype.get.call(proxy, key)`처럼 내부적으로 `this`가 Proxy여야 하는데, 메서드 호출 자체가 *`get` 트랩으로 메서드를 가져온 뒤 분리된 호출*이 되어 `this`가 Proxy가 아닌 *target*이 되는 함정이 있다. `enableMapSet()`은 Map/Set 전용 *대체 Proxy 핸들러*를 등록해, 메서드를 *바인딩된 wrapper*로 감싸 반환한다. 그래서 기본 비활성 — 번들 크기를 늘리지 않으려는 의도.

---

<div align="center">

**[⬅️ 이전: Valtio](./03-valtio-snapshot.md)** | **[🏠 홈으로](../README.md)** | **[다음: 트레이드오프 — 디버깅 ➡️](./05-tradeoffs-debugging.md)**

</div>
