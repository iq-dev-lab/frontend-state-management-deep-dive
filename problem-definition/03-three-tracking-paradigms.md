# 추적 패러다임 3분류 — 명시적 디스패치 · Proxy 자동 추적 · Signal 구독

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Redux의 `dispatch`, MobX의 `state.x = 1`, Solid의 `count()`는 *왜* 같은 일을 다르게 하는가?
- "Proxy로 자동 추적"의 실제 구현은 어떤 모양인가? (자가구현 가능 수준으로)
- Signal의 "게터 호출 시점에 의존성 등록"이 왜 정밀도와 디버깅 가능성을 동시에 주는가?
- 세 패러다임의 학습곡선·정밀도·디버깅 트레이드오프는 어떻게 다른가?
- 같은 도메인 로직을 셋으로 구현하면 코드는 어떻게 달라지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "상태가 바뀌었음을 어떻게 알 것인가" — 답은 셋뿐이다

상태 라이브러리 수십 개가 있지만 변경 추적 메커니즘은 본질적으로 셋 중 하나다.

```
┌──────────────────────────────────────────────────────────┐
│ 1. 명시적 디스패치 (Explicit Dispatch)                    │
│    사용자가 "바꿀게요"라고 알려야 한다.                    │
│    예: Redux, Zustand setState, useReducer                │
│                                                            │
│ 2. Proxy 자동 추적 (Proxy Auto-Tracking)                   │
│    객체 접근/할당을 가로채 자동 감지한다.                  │
│    예: MobX, Valtio, Vue 3 reactive                       │
│                                                            │
│ 3. Signal 구독 (Signal Subscription)                       │
│    게터 함수 호출이 곧 구독 등록이다.                       │
│    예: Solid, Preact Signals, Angular Signals             │
└──────────────────────────────────────────────────────────┘
```

이 셋의 차이는 단순한 API 차이가 아니라 "**언제 어떻게 의존성을 추적하느냐**"의 근본적 모델 차이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: Redux 스타일을 Proxy에서 흉내내기

```typescript
// ❌ Valtio에서 굳이 action 객체를 만든다
import { proxy } from 'valtio';
const state = proxy({ count: 0, history: [] as string[] });

function dispatch(action: { type: string; payload?: number }) {
  switch (action.type) {
    case 'INC':
      state.count += 1;
      state.history.push('INC');  // 한 액션 안에서 두 변이 — 의도와 무관하게 두 번 알림 트리거 가능
      break;
  }
}
dispatch({ type: 'INC' });
```

Valtio의 장점인 "변이 그대로"를 버리고 Redux 스타일을 흉내내면 두 패러다임의 단점만 합쳐진다.

### Before 2: MobX의 추적 경계를 모르고 destructure

```typescript
// ❌ observer 함수 안에서 객체가 *읽혀야* 추적된다
import { observer } from 'mobx-react-lite';

const userStore = makeAutoObservable({ user: { name: 'Kim' } });

// ❌ observer 밖에서 미리 꺼냄 → 변경 감지 끊김
const { user } = userStore;

const Profile = observer(() => {
  return <span>{user.name}</span>;
  // userStore.user.name 이 바뀌어도 갱신 안 됨 — user는 그냥 옛 객체 참조
});
```

Proxy 추적은 "어디서 읽었는가"가 핵심이다. 추적 컨텍스트 밖에서 꺼내면 그냥 평범한 값이 된다.

### Before 3: Solid에서 signal을 값으로 착각

```typescript
// ❌ count는 함수다. 그냥 count는 함수 자체.
import { createSignal } from 'solid-js';

function Counter() {
  const [count, setCount] = createSignal(0);
  return <div>총합: {count + 10}</div>;  // ❌ "function() {} + 10"
}

// ✅ count는 호출해야 값이 나오고, 호출 시점에 구독이 등록된다
return <div>총합: {count() + 10}</div>;
```

---

## ✨ 올바른 이해와 사용

### After: 셋을 그 패러다임 그대로 쓰기

```typescript
// ✅ 명시적 디스패치 — 의도가 코드에 새겨짐
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] as Item[] },
  reducers: {
    add(state, { payload }: PayloadAction<Item>) { state.items.push(payload); },
    remove(state, { payload }: PayloadAction<string>) {
      state.items = state.items.filter(i => i.id !== payload);
    },
  },
});
dispatch(cartSlice.actions.add(item));

// ✅ Proxy 자동 추적 — 변경 코드는 평범한 JavaScript
const cart = proxy({ items: [] as Item[] });
cart.items.push(item);
cart.items = cart.items.filter(i => i.id !== removeId);

// ✅ Signal — 명시적 게터/세터지만 의존성은 자동
const [items, setItems] = createSignal<Item[]>([]);
const add = (item: Item) => setItems((arr) => [...arr, item]);
const totalCount = createMemo(() => items().length);  // items 변경 시 자동 재계산
```

---

## 🔬 내부 동작 원리

### 1. 명시적 디스패치 — 단순함의 힘

```typescript
// 직접 구현하는 Redux 미니어처
type Reducer<S, A> = (state: S, action: A) => S;
type Listener = () => void;

function createStore<S, A>(reducer: Reducer<S, A>, initial: S) {
  let state = initial;
  const listeners = new Set<Listener>();

  return {
    getState: () => state,
    dispatch: (action: A) => {
      state = reducer(state, action);  // ← 명시적 변경 시점
      listeners.forEach((l) => l());
    },
    subscribe: (l: Listener) => {
      listeners.add(l);
      return () => listeners.delete(l);
    },
  };
}
```

핵심 특성:

- 변경 시점이 *코드 한 줄*로 명확하다 → DevTools에서 모든 변경을 시간순 로깅 가능
- reducer는 순수 함수 → 테스트 매우 쉬움
- 사용자가 모든 변경을 *모델링*해야 함 → 보일러플레이트 증가

### 2. Proxy 자동 추적 — 마법은 set/get trap에서

```typescript
// 직접 구현하는 MobX 미니어처 (개념만)
const reactionStack: Set<() => void>[] = [];

function reactive<T extends object>(target: T): T {
  const subscribers = new Map<string | symbol, Set<() => void>>();

  return new Proxy(target, {
    get(t, key, receiver) {
      // 현재 실행 중인 reaction이 있다면 이 key의 구독자로 등록
      const current = reactionStack[reactionStack.length - 1];
      if (current) {
        if (!subscribers.has(key)) subscribers.set(key, new Set());
        subscribers.get(key)!.add(() => current.forEach((cb) => cb()));
      }
      return Reflect.get(t, key, receiver);
    },
    set(t, key, value, receiver) {
      const result = Reflect.set(t, key, value, receiver);
      subscribers.get(key)?.forEach((cb) => cb());  // ← 변경 자동 알림
      return result;
    },
  });
}

function autorun(fn: () => void) {
  const subs = new Set<() => void>();
  reactionStack.push(subs);
  try { fn(); } finally { reactionStack.pop(); }
  // fn 안에서 읽힌 key들이 이 reaction을 구독하게 됨
}

// 사용
const obj = reactive({ name: 'Kim', age: 30 });
autorun(() => console.log(obj.name));  // name이 바뀔 때마다 자동 실행
obj.name = 'Park';  // → autorun 재실행
obj.age = 31;       // → 무시 (autorun이 age를 읽지 않음)
```

핵심 특성:

- **읽힌 key만 구독한다** → 정밀
- 자연스러운 변이 문법
- 단점: "어디서 읽혔나"가 코드 외부에선 안 보임 → 디버깅 난이도 ↑
- 함정: 중첩 객체, 비동기 callback, destructure 시 추적 경계 이해 필요

### 3. Signal — 게터 호출이 곧 등록

```typescript
// 직접 구현하는 Signal 미니어처
type Subscriber = () => void;
let currentSubscriber: Subscriber | null = null;

function createSignal<T>(initial: T) {
  let value = initial;
  const subscribers = new Set<Subscriber>();

  const read = () => {
    if (currentSubscriber) subscribers.add(currentSubscriber);  // ← 호출 시점에 등록
    return value;
  };
  const write = (next: T | ((prev: T) => T)) => {
    value = typeof next === 'function' ? (next as (p: T) => T)(value) : next;
    subscribers.forEach((s) => s());
  };
  return [read, write] as const;
}

function createEffect(fn: () => void) {
  const wrapped = () => {
    currentSubscriber = wrapped;
    try { fn(); } finally { currentSubscriber = null; }
  };
  wrapped();
}

// 사용
const [count, setCount] = createSignal(0);
createEffect(() => console.log('count:', count()));  // count() 호출 → 의존성 등록
setCount(1);  // → effect 재실행
```

핵심 특성:

- 의존성 등록이 "게터 호출"이라는 명확한 시점에 일어남
- 의존성 그래프가 컴파일러/런타임에 *정확히* 보임 → glitch-free에 유리
- Solid는 컴파일러까지 도입해 컴포넌트 함수를 한 번만 호출하고 DOM 노드 단위로 갱신

### 4. 세 패러다임의 의존성 추적 시점 비교

```
명시적:    [사용자가 알린다]
            ↓
            dispatch 호출 시 store가 모든 listener에게 알림
            → 누가 영향받는지는 listener 안의 selector가 판단

Proxy:     [get trap이 알린다]
            ↓
            reaction 안에서 obj.x 가 읽힐 때 (get trap)
            → obj.x 구독자 목록에 현재 reaction 추가
            obj.x = ... 가 호출될 때 (set trap)
            → 구독자에게 알림

Signal:    [read() 호출이 알린다]
            ↓
            effect 안에서 count() 호출 시
            → count의 구독자에 현재 effect 추가
            setCount() 호출 시
            → 구독자에게 알림
```

차이는 "**의존성을 누가 등록하나**"이다.

- 명시적: 등록 개념 자체가 없음 (모두가 모든 변경을 받고 selector로 거름)
- Proxy: 객체 자체가 등록 책임을 짐 (트랩 안에서)
- Signal: 게터 함수가 등록 책임을 짐 (호출 시점에)

### 5. 같은 도메인 로직을 셋으로

장바구니 총액 계산 예제.

```typescript
// 명시적 (Redux + reselect)
const selectTotal = createSelector(
  [(state: RootState) => state.cart.items],
  (items) => items.reduce((sum, i) => sum + i.price * i.qty, 0)
);
const total = useSelector(selectTotal);

// Proxy (Valtio + computed)
import { proxy, snapshot } from 'valtio';
import { derive } from 'derive-valtio';
const cart = proxy({ items: [] as Item[] });
const derived = derive({
  total: (get) => get(cart).items.reduce((sum, i) => sum + i.price * i.qty, 0),
});
const total = useSnapshot(derived).total;

// Signal (Solid)
const [items, setItems] = createSignal<Item[]>([]);
const total = createMemo(() =>
  items().reduce((sum, i) => sum + i.price * i.qty, 0)
);
// total() 호출 시점에 의존성 등록
```

코드의 양이 점점 줄어드는 것을 볼 수 있다. 그러나 "**무엇이 의존성이고 언제 재계산되는지**"가 점점 *덜 명시적*이 된다. 이게 트레이드오프다.

---

## 💻 실전 실험

### 실험 1: 추적 누락 재현 (MobX)

```typescript
import { makeAutoObservable } from 'mobx';
import { observer } from 'mobx-react-lite';

class Store {
  user = { name: 'Kim' };
  constructor() { makeAutoObservable(this); }
}
const store = new Store();
const { user } = store;  // ❌ 추적 끊김

const Bad = observer(() => <div>{user.name}</div>);
const Good = observer(() => <div>{store.user.name}</div>);  // ✅ 매번 store.user 읽음

// store.user = { name: 'Park' };
// → Bad는 갱신 안 됨, Good은 갱신됨
```

### 실험 2: Signal vs React의 의존성 비교

```typescript
// React: 의존성을 사용자가 명시
useEffect(() => {
  console.log('a 또는 b 바뀜:', a, b);
}, [a, b]);  // ← 직접 적어야 함, 누락 시 stale closure

// Solid: 의존성이 자동
createEffect(() => {
  console.log('a 또는 b 바뀜:', a(), b());  // 호출 시점에 자동 등록
});
```

React의 deps 배열은 사실상 "수동 signal"이다. Solid를 써본 사람이 React에서 답답해하는 이유.

### 실험 3: 같은 카운터, 세 패러다임

```typescript
// 1) Redux
const slice = createSlice({ name: 'c', initialState: 0, reducers: { inc(s) { return s + 1; } } });
function App1() {
  const value = useSelector((s: { c: number }) => s.c);
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(slice.actions.inc())}>{value}</button>;
}

// 2) Valtio
const state2 = proxy({ value: 0 });
function App2() {
  const snap = useSnapshot(state2);
  return <button onClick={() => state2.value++}>{snap.value}</button>;
}

// 3) Solid
function App3() {
  const [value, setValue] = createSignal(0);
  return <button onClick={() => setValue(v => v + 1)}>{value()}</button>;
}
```

세 코드 모두 "1씩 증가하는 버튼"이지만, 멘탈 모델은 완전히 다르다.

---

## 📊 리렌더·번들 비교

```
"같은 객체의 .name만 1000번 토글" 시나리오

라이브러리        리렌더 횟수   추적 정밀도   학습곡선
─────────────  ─────────────  ───────────  ─────────
Redux + sel      1000          중간(selector)   중
Zustand + sel    1000          중간            낮음
MobX             1000          높음(자동)       중-높음
Valtio           1000          높음            낮음-중
Solid            DOM만 1000    매우 높음        중
```

```
번들 크기 (gzip, 대략)

Redux Toolkit + react-redux   ~13kb
Zustand                       ~1kb
MobX + mobx-react-lite        ~17kb
Valtio                        ~3kb
Jotai                         ~5kb
Solid (런타임)                ~7kb
```

---

## 🤔 트레이드오프

**✅ 명시적 디스패치**

- 모든 변경이 코드에 명시 → 협업·코드리뷰 친화적
- DevTools time-travel 자연스러움
- 순수 함수 reducer → 테스트 자명

**❌ 명시적 디스패치**

- 보일러플레이트
- 깊은 객체 업데이트가 장황 (Immer로 완화)
- "한 번에 두 곳 바꾸기"가 액션 모델링 부담

**✅ Proxy 자동 추적**

- 코드량 최소, 자연스러운 변이
- 의존성 자동, 깊은 객체 자동 추적

**❌ Proxy 자동 추적**

- 추적 경계 미준수 시 *조용히* 갱신 누락
- "왜 갱신 안 되지?" 디버깅이 어렵다
- 성능 함정 (모든 get/set이 trap 통과)

**✅ Signal**

- 의존성 그래프 정밀 → glitch-free에 최적
- DOM 노드 단위 갱신 가능 (Solid)

**❌ Signal**

- `count()` 호출 문법이 React 사용자에겐 낯설다
- React 통합 시 별도 어댑터 필요

---

## 📌 핵심 정리

```
상태 변경 추적은 셋 중 하나다.

  ① 명시적 디스패치 — 사용자가 알린다
       dispatch(action)
       장: 명확, 추적 용이
       단: 보일러플레이트

  ② Proxy 자동 추적 — 객체가 알린다
       state.x = 1
       장: 자연스러움, 자동 깊은 추적
       단: 추적 경계 함정, 디버깅 난이도

  ③ Signal 구독 — 게터가 알린다
       count()
       장: 정밀한 의존성 그래프, fine-grained
       단: 함수 호출 문법, React 통합 필요

라이브러리 선택은 곧 이 셋 중 하나를 선택하는 것이다.
API의 차이는 결과일 뿐, 본질은 추적 모델이다.
```

---

## 🤔 생각해볼 문제

**Q1.** `useState`는 위 셋 중 어디에 속하는가? React의 hook은 명시적인가 signal인가?

**Q2.** Vue 3의 `ref(0)` 후 `.value`로 접근하는 패턴은 Proxy와 Signal 중 어느 쪽에 가까운가?

**Q3.** Proxy 추적의 "콜드 패스" 문제(읽힌 적 없는 경로는 추적 안 됨)는 비동기 코드에서 어떻게 드러나는가?

> 💡 **해설**
>
> **Q1.** 표면적으로는 명시적(setState 호출 필요)이지만, 컴포넌트 함수 안에서 useState로 받은 값을 *읽으면* 그 컴포넌트가 자동으로 그 state의 구독자가 된다는 점에서 signal과 비슷한 면이 있다. 다만 의존성 추적이 컴포넌트 단위(coarse)다.
>
> **Q2.** 둘의 혼합. `ref.value`는 게터/세터로 둘러싸인 Signal에 가깝지만, `reactive(obj)`로 만든 깊은 객체는 Proxy다. Vue 3는 두 모델을 모두 채택한 보기 드문 케이스.
>
> **Q3.** 예: `if (cond) console.log(obj.x); else console.log(obj.y);` 에서 cond가 처음에 true였다면 x만 구독된다. 나중에 cond가 false가 되어도 자동 재실행 시점에 다시 추적되므로 보통 문제가 없다. 그러나 *비동기 콜백* 안에서 `obj.x`를 읽으면 그 시점엔 추적 컨텍스트가 없으므로 구독이 등록되지 않는다. 이게 MobX의 유명한 "비동기 함수 안에선 reaction이 깨진다" 함정.

---

<div align="center">

**[⬅️ 이전: 핵심 난제](./02-core-problems.md)** | **[🏠 홈으로](../README.md)** | **[다음: 리렌더와 상태 ➡️](./04-state-to-rerender.md)**

</div>
