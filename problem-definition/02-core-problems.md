# 핵심 난제 — 변경 추적 · 리렌더 범위 · 일관성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Redux·MobX·Jotai·Zustand·Recoil·Solid가 결국 같은 3개의 문제를 푼다는 말은 무슨 뜻인가?
- "변경을 어떻게 알 것인가"라는 질문이 왜 라이브러리마다 다른 답을 내놓는가?
- 컴포넌트 단위 리렌더와 DOM 노드 단위 리렌더의 비용 차이는 어디서 오는가?
- 다이아몬드 의존성에서 발생하는 "glitch" 현상이란 정확히 무엇인가?
- 동시 업데이트 일관성을 보장하지 못하는 라이브러리는 어떤 증상을 보이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 라이브러리는 많지만 푸는 문제는 셋뿐이다

상태 관리 라이브러리를 비교할 때 우리는 "API가 더 깔끔하다, 보일러플레이트가 적다" 같은 표면적인 차이에 시선이 간다. 그러나 모든 라이브러리는 결국 세 가지 같은 문제와 싸운다.

```
┌─────────────────────────────────────────────────────────┐
│ 모든 상태 라이브러리가 풀어야 하는 3대 문제              │
├─────────────────────────────────────────────────────────┤
│ 1. 변경을 어떻게 감지할 것인가?                          │
│    (dispatch / Proxy 가로채기 / signal subscribe)        │
│                                                          │
│ 2. 변경 시 누가 다시 그려져야 하나?                      │
│    (전체 트리 / 구독자 / 의존하는 DOM 노드)              │
│                                                          │
│ 3. 동시 업데이트의 일관성을 어떻게 보장하나?             │
│    (배치, topological 정렬, glitch-free)                 │
└─────────────────────────────────────────────────────────┘
```

이 세 문제를 어떻게 푸느냐가 라이브러리의 정체성을 결정한다. API의 차이는 그 결과로 따라오는 것일 뿐이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: "리렌더가 잦아요 → 라이브러리를 바꾸면 해결될 줄 알았다"

```typescript
// ❌ Redux → Zustand 마이그레이션. 그런데 리렌더는 그대로다.
const useStore = create<{ user: User; cart: CartItem[] }>(() => ({
  user: defaultUser,
  cart: [],
}));

function Header() {
  const store = useStore();  // ❌ 전체 상태를 통째로 구독
  return <span>{store.user.name}</span>;
}
```

라이브러리를 바꿔도 "**범위 지정 방식**"을 이해하지 못하면 같은 문제를 반복한다. Zustand에서도 `useStore((s) => s.user.name)` 같이 selector를 쓰지 않으면 store 전체를 구독한 것과 다름없다.

### Before 2: "변경을 감지하는 방법은 다 똑같지 않나?"

```typescript
// ❌ MobX에서 변경을 추적하려면 observable이 *읽혀야* 한다
import { makeAutoObservable } from 'mobx';

class Counter {
  count = 0;
  constructor() { makeAutoObservable(this); }
}
const c = new Counter();

// ❌ observer 밖에서 destructure → 추적 끊김
const { count } = c;
return <div>{count}</div>;  // count는 더 이상 변경에 반응하지 않음
```

Redux는 "명시적 디스패치"라서 이런 함정이 없지만, Proxy 기반 라이브러리는 *언제 어디서 읽었는가*가 추적의 핵심이다. 그것을 모르면 "왜 갱신이 안 되지?"가 시작된다.

### Before 3: 다이아몬드 의존성을 무시한 derived state

```typescript
// ❌ a → b, a → c, b+c → d 의존 구조
const aAtom = atom(1);
const bAtom = atom((get) => get(aAtom) * 2);
const cAtom = atom((get) => get(aAtom) * 3);
const dAtom = atom((get) => get(bAtom) + get(cAtom));

// a가 1 → 2로 바뀔 때
// 잘못 구현된 라이브러리는:
//   1. b 갱신 → d 갱신 (b의 새 값 + c의 *옛* 값) ← 일시적 글리치!
//   2. c 갱신 → d 갱신 (b의 새 값 + c의 새 값)
// 사용자는 잘못된 중간값을 볼 수 있다.
```

---

## ✨ 올바른 이해와 사용

### After: 3대 문제를 인지하고 라이브러리를 선택

```typescript
// ✅ 변경 감지: 명시적 디스패치 (Redux)
dispatch({ type: 'CART_ADD', payload: item });

// ✅ 변경 감지: Proxy 자동 추적 (Valtio)
state.cart.push(item);  // 그냥 변경 — Proxy가 감지

// ✅ 변경 감지: signal (Solid/Preact)
setCount((c) => c + 1);  // signal 호출이 곧 구독 트리거

// ✅ 리렌더 범위: selector로 좁히기
const itemCount = useStore((s) => s.cart.length);

// ✅ 일관성: batch
ReactDOM.unstable_batchedUpdates(() => {
  setA(1);
  setB(2);
});  // → 한 번의 리렌더로 합쳐짐
```

---

## 🔬 내부 동작 원리

### 1. 문제 ①: 변경을 어떻게 감지하나

상태가 바뀌었다는 사실을 라이브러리는 어떻게 알아채는가? 가능한 방법은 정확히 3가지뿐이다.

```
A. 명시적 통지 — "내가 바꿨다"고 사용자가 알린다
   dispatch(action), setState(value)
   → 라이브러리 입장에서 확실, 사용자가 명시적

B. 가로채기(Interception) — 객체 접근 자체를 가로챈다
   new Proxy(target, { set(t, k, v) { notify(); ... } })
   → 자연스러운 변이 문법(state.x = 1)을 그대로 쓸 수 있음

C. 함수 호출 — 값을 읽으려면 함수를 호출해야 한다
   const value = count();  // 호출 시점에 의존성 등록
   → 의존성 추적이 가장 정밀
```

각 방법은 다음 트레이드오프를 가진다.

| 방식 | 학습 곡선 | 추적 정밀도 | 디버깅 | 대표 |
|------|---------|-----------|--------|------|
| 명시적 | 낮음 (개념 단순) | 사용자 책임 | 쉬움 (action log) | Redux |
| Proxy | 중간 (마법 같음) | 자동, 깊음 | 어려움 (어디서 읽었지?) | MobX, Valtio |
| Signal | 중간 | 자동, 의존성 그래프 명확 | 중간 | Solid, Preact Signals |

### 2. 문제 ②: 리렌더 범위 — 얼마나 좁게 칠 것인가

"무언가 바뀌었다" 다음 질문은 "**누가** 그것을 다시 그려야 하나"이다.

```
범위 단위 비교
┌──────────────────────────────────────────────────────────┐
│ 전체 트리 리렌더 (early React, naive Context)            │
│   App → Header → Nav → ... 모두 평가                     │
│                                                           │
│ 구독자 컴포넌트 단위 (Redux + react-redux)               │
│   useSelector 한 컴포넌트만 평가                          │
│                                                           │
│ 의존하는 hook/atom 단위 (Jotai, Zustand selector)        │
│   해당 atom 구독자만 평가                                 │
│                                                           │
│ DOM 노드 단위 (Solid, Svelte runes)                      │
│   변경된 텍스트 노드 하나만 갱신, 컴포넌트 함수는 0번 호출│
└──────────────────────────────────────────────────────────┘
```

React 모델의 한계: 컴포넌트가 곧 리렌더 단위다. `<span>{count}</span>` 한 글자가 바뀌어도 컴포넌트 함수 전체가 재실행된다. Solid는 이걸 컴파일러로 풀어 텍스트 노드만 갱신한다.

### 3. 문제 ③: 일관성 — 다이아몬드 의존성과 glitch

여러 derived 값이 같은 원천에서 파생될 때, 한 번의 원천 변경이 모든 derived 값을 *동시에* 갱신해야 한다.

```
       a
      / \
     b   c
      \ /
       d  ← b + c 에 의존

a를 1 → 2로 바꿨을 때
  Naïve 구현: b 먼저 갱신 → d 평가(새 b + 옛 c) → c 갱신 → d 평가(새 b + 새 c)
              ↑ 중간에 잘못된 d가 한 번 노출 (= glitch)

  올바른 구현: a 변경 → 영향받는 노드 집합 계산 → 위상정렬 → 한 번에 갱신
              → d는 단 한 번, 올바른 값으로만 갱신
```

이를 "glitch-free propagation"이라고 부른다. MobX는 transaction 안에서, Solid는 fine-grained scheduler가, Jotai는 atom dependency graph가 이걸 보장한다. 단순 pubsub만 구현하면 이 일관성이 깨지기 쉽다.

### 4. React가 풀어주는 부분과 풀어주지 못하는 부분

React는 ②와 ③ 일부를 풀어준다.

- **Batching**: 같은 이벤트 핸들러 안 여러 `setState`를 한 번의 렌더로 묶음 (React 18부터 자동 확장).
- **Reconciliation**: 컴포넌트 재실행 결과를 비교해 실제 DOM 변경은 최소화.
- **Concurrent rendering**: 우선순위에 따라 렌더링을 중단/재개.

하지만:

- React는 "이 컴포넌트에 영향이 있나"를 *자동으로* 알지 못한다. 그래서 외부 store는 `useSyncExternalStore`로 명시적 구독을 요구한다.
- React는 컴포넌트 단위 이상의 정밀도가 불가능. 이게 Solid 같은 fine-grained 모델이 매력적인 이유.

### 5. 3가지 문제와 라이브러리의 정체성

| 라이브러리 | ① 변경 감지 | ② 리렌더 범위 | ③ 일관성 보장 |
|-----------|------------|-------------|--------------|
| Redux | dispatch | useSelector + shallow eq | reducer 순차 적용 |
| Zustand | setState | selector | listener 순차 호출 |
| Jotai | atom set | atom 구독자 | 의존성 그래프 |
| Recoil | atom set | selector graph | snapshot |
| MobX | Proxy | reaction | transaction |
| Valtio | Proxy | snapshot diff | microtask batch |
| Solid | signal | DOM node | fine-grained scheduler |

이 표를 외울 필요는 없다. 핵심은 **모든 칸이 채워진다**는 사실이다.

---

## 💻 실전 실험

### 실험 1: 같은 코드, 다른 변경 감지

```typescript
// Redux
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: { inc(s) { s.value += 1; } },  // Immer로 변이처럼 쓰지만 실제로는 새 객체
});
dispatch(counterSlice.actions.inc());  // ✅ 명시적

// Valtio
const state = proxy({ value: 0 });
state.value += 1;  // ✅ Proxy가 set trap에서 알아챔

// Solid
const [value, setValue] = createSignal(0);
setValue((v) => v + 1);  // ✅ setter 호출이 곧 구독자 알림
```

세 코드 모두 "value를 1 늘린다"인데, 라이브러리가 *어떻게* 그것을 알아채는지가 다르다.

### 실험 2: 리렌더 범위 측정

```typescript
function App() {
  console.count('App');
  return (
    <>
      <Counter />
      <ExpensiveTree />  {/* count와 무관 */}
    </>
  );
}

function Counter() {
  const count = useStore((s) => s.count);  // selector
  console.count('Counter');
  return <button onClick={() => useStore.setState((s) => ({ count: s.count + 1 }))}>{count}</button>;
}
```

count가 바뀔 때 콘솔에 `Counter`만 1씩 늘어나고 `App`은 그대로여야 한다. selector를 빼면 App부터 다시 호출된다(부모가 store 전체를 구독했다면).

### 실험 3: 다이아몬드 의존성 glitch 관찰

```typescript
// Jotai로 다이아몬드 구성
const aAtom = atom(1);
const bAtom = atom((get) => get(aAtom) * 2);
const cAtom = atom((get) => get(aAtom) * 3);
const dAtom = atom((get) => {
  const b = get(bAtom);
  const c = get(cAtom);
  console.log('d computed:', b, c);
  return b + c;
});

function App() {
  const [a, setA] = useAtom(aAtom);
  const d = useAtomValue(dAtom);
  return <button onClick={() => setA((x) => x + 1)}>{a} → d={d}</button>;
}
```

a를 한 번 클릭하면 `d computed:`가 정확히 **한 번**만 찍혀야 한다. 두 번 찍힌다면 glitch가 발생한 것.

---

## 📊 리렌더·번들 비교

```
다이아몬드 의존성에서 d가 평가되는 횟수 (a 1회 변경 시)

라이브러리                 평가 횟수    glitch 노출?
─────────────────────────  ──────────  ──────────────
naive pubsub               2회         있음 (중간값 표시)
Redux + useSelector        1회         없음 (단일 store)
Jotai                      1회         없음 (의존성 그래프)
Recoil                     1회         없음 (snapshot)
MobX (transaction 안)      1회         없음
Valtio (microtask batch)   1회         없음
Solid                      1회         없음 (scheduler)
```

```
리렌더 범위 비교: 1000개 카드에서 1개의 hover 토글

라이브러리/패턴            리렌더된 컴포넌트 수
─────────────────────────  ────────────────────
전역 store + 전체 구독      1000
전역 store + selector       1 (해당 카드)
로컬 useState               1 (해당 카드)
Solid signal               0 (컴포넌트 함수 호출 없음, DOM만)
```

---

## 🤔 트레이드오프

**✅ 명시적 디스패치 (Redux)**

- 변경 흐름을 시간순으로 따라가기 쉬움 (DevTools time travel)
- 테스트 용이 (reducer는 순수 함수)

**❌ 명시적 디스패치**

- 보일러플레이트 (action type, action creator, reducer)
- 모든 변경을 사용자가 일일이 모델링해야 함

**✅ Proxy 자동 추적 (MobX/Valtio)**

- 자연스러운 변이 문법
- 추적이 매우 깊고 자동

**❌ Proxy 자동 추적**

- "왜 갱신이 안 되지?" 디버깅이 어려움 (어디서 읽혔는지가 핵심)
- 콜드 패스(읽힌 적 없는 경로) 추적 누락

**✅ Signal**

- 의존성 그래프가 가장 정밀
- DOM 노드 단위 갱신 가능 (Solid)

**❌ Signal**

- React의 컴포넌트 모델과 충돌 (별도 통합 필요)
- "값을 함수로 읽어야 한다"는 부자연스러움

---

## 📌 핵심 정리

```
라이브러리는 다 달라 보이지만, 모두 같은 3개의 문제를 푼다.

  ① 변경 감지
      명시적 | Proxy | Signal

  ② 리렌더 범위
      트리 전체 | 컴포넌트 | DOM 노드

  ③ 일관성
      배치 / topological sort / glitch-free

라이브러리 선택은 곧 세 칸에 어떤 값을 넣느냐의 선택이다.

라이브러리를 바꿔도:
  - 범위를 좁히지 않으면 ②가 해결되지 않는다
  - 의존성 그래프를 무시하면 ③에서 glitch가 발생한다
  - 변경 감지 방식을 모르면 "왜 안 되지?"가 시작된다
```

---

## 🤔 생각해볼 문제

**Q1.** Context API는 위 3대 문제 중 어느 것을 풀고, 어느 것을 풀지 못하는가?

**Q2.** "리렌더 범위가 좁다"는 말은 항상 더 좋은가? Solid처럼 DOM 노드 단위로 가는 것이 항상 React보다 빠른가?

**Q3.** Glitch-free를 위해 모든 derived 계산을 한 batch로 묶으면 화면이 늦게 갱신될 수 있다. 이 트레이드오프는 어떻게 다룰까?

> 💡 **해설**
>
> **Q1.** Context는 ① "변경"을 알리는 메커니즘은 있지만 ② "어느 소비자만 갱신할지"를 좁힐 수 없다 (value 참조가 바뀌면 모든 소비자 리렌더). ③ 일관성은 React의 batch에 의존. 즉 Context는 변경 *전달* 채널일 뿐, 라이브러리가 아니다. use-context-selector 같은 기법이 ②를 우회한다.
>
> **Q2.** 항상은 아니다. DOM 노드 단위는 fine-grained scheduler를 유지해야 하므로 메타 비용이 있고, 의존성 그래프가 폭발할 수 있다. 매우 많은 작은 노드 갱신이 빈번하면 유리하지만, 큰 트리를 통째로 갈아끼우는 시나리오에선 React의 diff가 더 효율적이기도 하다.
>
> **Q3.** 우선순위 기반 스케줄러로 해결한다. React Concurrent는 user-blocking vs transition을 구분해 시급한 갱신은 즉시, 무거운 갱신은 양보(yield)하며 처리. Solid도 createDeferred로 동일 개념을 제공.

---

<div align="center">

**[⬅️ 이전: 무엇이 '상태'인가](./01-what-is-state.md)** | **[🏠 홈으로](../README.md)** | **[다음: 추적 패러다임 3분류 ➡️](./03-three-tracking-paradigms.md)**

</div>
