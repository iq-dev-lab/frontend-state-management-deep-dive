# 리렌더와 상태 — 상태 변경이 어떻게 리렌더로 이어지나

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `setState(1)`을 호출한 순간부터 DOM이 갱신될 때까지 React 내부에서는 정확히 무슨 일이 벌어지는가?
- Fiber의 "dirty 표시 → schedule → reconcile → commit" 4단계는 각각 무엇을 의미하는가?
- 외부 store(Zustand, Redux)가 React 컴포넌트를 어떻게 리렌더시키는가? `useSyncExternalStore`가 왜 필요해졌는가?
- React 18의 자동 batching·concurrent rendering이 상태 라이브러리에게 의미하는 바는?
- "리렌더는 비싸지 않다, 의미 없는 리렌더가 비싸다"는 말의 진짜 의미는?

---

## 🔍 왜 이게 존재하는가

### 문제: setState 한 줄에 가려진 4단계 파이프라인

```typescript
setCount(count + 1);  // 한 줄
```

이 한 줄 뒤에서 React는 다음 일을 한다.

```
setCount(count + 1)
    │
    ▼
 ┌─────────────────────────────────────────┐
 │ 1. 해당 Fiber 노드를 "dirty"로 표시       │
 │ 2. 다음 tick으로 갱신을 scheduling        │
 │ 3. Reconciliation (가상 트리 비교)        │
 │ 4. Commit phase에서 DOM 변경 적용         │
 └─────────────────────────────────────────┘
    │
    ▼
 useEffect / layoutEffect 실행
```

상태 라이브러리는 이 파이프라인의 **입구**(1단계 — dirty 표시)를 어떻게 트리거하느냐에 따라 React와의 통합 방식이 결정된다. `useState`는 React 자체 trigger고, 외부 store는 `useSyncExternalStore`로 입구를 인공적으로 두드린다.

> 더 깊은 내부 동작은 `react-internals-deep-dive` 레포의 Fiber·Scheduler 챕터에서 다룬다. 이 문서는 "상태 라이브러리 관점에서 알아야 할 만큼"만 다룬다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 외부 store를 useState/useEffect로 어설프게 연결

```typescript
// ❌ React 18 + concurrent rendering에서 tearing 발생 가능
function useExternalCount() {
  const [count, setCount] = useState(externalStore.getCount());

  useEffect(() => {
    return externalStore.subscribe(() => {
      setCount(externalStore.getCount());  // ❌ 렌더 사이클과 동기화 안 됨
    });
  }, []);

  return count;
}
```

문제: concurrent rendering이 한 렌더 도중에 양보(yield)했다가 재개될 때, 외부 store가 그 사이에 바뀌면 같은 렌더 안에서 두 다른 값을 보게 된다 (= tearing).

### Before 2: setState가 동기적이라 착각

```typescript
// ❌ 함수 호출 직후 새 값이 바로 반영될 거라 기대
function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log(count);  // ❌ 여전히 0
    // count는 클로저에 잡힌 옛 값. 함수형 업데이트가 필요.
  };
}

// ✅
const handleClick = () => {
  setCount((c) => c + 1);
  setCount((c) => c + 1);
  setCount((c) => c + 1);
};
```

### Before 3: 리렌더 = 즉시 DOM 변경이라 착각

```typescript
// ❌ "리렌더가 많으니 DOM 변경도 많을 것이다"
function App({ data }: { data: { id: number; name: string } }) {
  console.count('render');
  return <div>{data.name}</div>;
}
```

리렌더는 컴포넌트 함수가 다시 호출되는 일일 뿐이다. React는 그 결과를 이전과 비교(reconciliation)해서 **실제로 바뀐 부분만** DOM에 반영한다. `name`이 같으면 DOM은 한 글자도 안 바뀐다. 비싼 건 함수 본문이 무거울 때다.

---

## ✨ 올바른 이해와 사용

### After 1: 외부 store는 useSyncExternalStore로 연결

```typescript
// ✅ tearing-safe
function useExternalCount() {
  return useSyncExternalStore(
    externalStore.subscribe,         // (listener) => unsubscribe
    () => externalStore.getCount(),  // getSnapshot — 매 렌더 동기적으로 호출
    () => externalStore.getCount(),  // getServerSnapshot (SSR)
  );
}
```

React가 렌더 중에 직접 store에서 최신값을 읽으므로 같은 렌더 안에서 항상 일관된 값이 보장된다.

### After 2: setState는 비동기적·배치된 큐다

```typescript
// ✅ 함수형 업데이트로 클로저 함정 회피
setCount((c) => c + 1);

// ✅ 같은 이벤트 안 여러 setState는 React 18부터 자동 배치
function handleClick() {
  setA(1);
  setB(2);
  setC(3);  // → 한 번의 리렌더
}
```

### After 3: "의미 있는 리렌더만" 남기는 게 목표

```typescript
// ✅ memo + selector로 의미 있는 리렌더만 통과시킴
const Item = memo(({ item }: { item: Item }) => {
  console.count('Item render');
  return <li>{item.name}</li>;
});
```

---

## 🔬 내부 동작 원리

### 1. 1단계 — Fiber dirty 표시

React는 컴포넌트 트리를 Fiber 노드 트리로 관리한다. `setState`는 다음을 한다.

```typescript
// 개념적 의사 코드
function setState(fiber: Fiber, update: Update) {
  // 1) update를 fiber의 updateQueue에 push
  fiber.updateQueue.push(update);

  // 2) fiber와 그 조상들에 "lane" 표시 (작업 우선순위 비트마스크)
  markFiberDirty(fiber);

  // 3) 스케줄러에 "다시 그릴 일이 있음" 알림
  scheduleUpdate(fiber);
}
```

여기서 핵심은 **즉시 렌더가 일어나지 않는다는 점**이다. 스케줄러에 일감만 등록한다.

### 2. 2단계 — Scheduler

React 18의 스케줄러는 다음을 한다.

- 우선순위(lane)에 따라 작업을 정렬
- 메인 스레드를 양보(yield)하며 5ms 단위로 작업
- 더 높은 우선순위 작업이 들어오면 진행 중인 렌더를 폐기하고 재시작

```
ImmediatePriority  user-blocking 입력
UserBlocking       클릭, 입력
Normal             일반 setState
Low                네트워크 응답 후
Idle               백그라운드
```

`useTransition`은 명시적으로 낮은 우선순위 lane을 할당하는 API다.

### 3. 3단계 — Reconciliation (재조정)

스케줄된 작업이 시작되면 React는 dirty fiber부터 시작해 트리를 순회한다.

```
[Render phase] — 순수 함수 단계, 중단 가능
  - dirty fiber: 컴포넌트 함수 재실행
  - 자식 props 비교 → 변경 없으면 bailout, 있으면 자식도 재실행
  - 새 element 트리 생성 → 이전과 diff
  - 변경 사항(side effect)을 effect list에 기록
```

여기서 "**bailout**"이 핵심이다. `React.memo`, `useMemo`, `useCallback`이 만드는 참조 안정성은 이 bailout을 발동시키기 위한 것.

```typescript
// memo bailout 원리
const Child = memo(({ value }: { value: number }) => <div>{value}</div>);

// 부모 리렌더 시:
// 1. Child element는 새로 만들어진다 (createElement)
// 2. memo가 prev.props vs next.props 얕은 비교
// 3. 같으면 자식 fiber 재사용 → 함수 호출 생략 (bailout)
```

### 4. 4단계 — Commit

Render phase가 끝나면 effect list를 들고 DOM을 실제로 변경한다.

```
[Commit phase] — 동기, 중단 불가
  Before mutation:
    - getSnapshotBeforeUpdate
  Mutation:
    - DOM appendChild / removeChild / textContent 변경 등
    - ref 설정/해제
  After mutation:
    - useLayoutEffect 실행 (동기)
  Browser paint
    - useEffect 실행 (비동기, paint 이후)
```

이 단계가 길어지면 사용자는 jank를 느낀다. Concurrent 모드는 render phase만 양보 가능하고 commit은 여전히 동기다.

### 5. 외부 store와 useSyncExternalStore

`useSyncExternalStore`는 React 18에 새로 추가됐다. 이전 패턴(useState + useEffect)이 concurrent rendering에서 tearing을 일으켰기 때문.

```typescript
// React가 useSyncExternalStore를 처리하는 개념적 흐름
function useSyncExternalStore(subscribe, getSnapshot) {
  // 1) 컴포넌트 마운트/리렌더 시: getSnapshot()을 *동기적으로* 호출해 현재 값을 사용
  const value = getSnapshot();

  // 2) 마운트 후: subscribe()로 listener 등록
  useEffect(() => {
    const listener = () => {
      // store가 바뀌었음을 React에 알리고
      // React는 이 컴포넌트를 dirty 표시 → 위 1)부터 다시
      forceUpdate();
    };
    return subscribe(listener);
  }, [subscribe]);

  return value;
}
```

핵심:

- 매 렌더마다 `getSnapshot`을 호출하므로 concurrent rendering 도중에도 값이 일관됨
- `Object.is`로 값을 비교해 변경 없으면 bailout
- 모든 외부 store 라이브러리(Zustand, Redux, Jotai)가 이 hook을 어댑터로 사용

```typescript
// Zustand의 실제 구현 (간략화)
function useStore<T, U>(selector: (s: T) => U): U {
  return useSyncExternalStore(
    api.subscribe,
    () => selector(api.getState()),
    () => selector(api.getState()),
  );
}
```

### 6. 자동 batching과 동시성

React 17까지는 React 이벤트 핸들러 안에서만 배치됐다. setTimeout이나 Promise.then 안에서는 setState 하나당 리렌더.

```typescript
// React 17
setTimeout(() => {
  setA(1);  // 리렌더 1
  setB(2);  // 리렌더 2
}, 0);

// React 18 — 자동 배치
setTimeout(() => {
  setA(1);
  setB(2);  // → 둘 합쳐 리렌더 1번
}, 0);
```

상태 라이브러리도 이 영향을 받는다. Zustand가 한 액션 안에서 `set()`을 두 번 호출해도 React는 한 번만 렌더한다.

---

## 💻 실전 실험

### 실험 1: setState → Commit까지의 단계를 Profiler로 보기

```typescript
function App() {
  const [count, setCount] = useState(0);

  console.log('render');  // render phase

  useLayoutEffect(() => {
    console.log('layoutEffect');  // commit 안, paint 전
  });

  useEffect(() => {
    console.log('effect');  // paint 후
  });

  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

클릭 시 콘솔 순서:
```
render
layoutEffect
effect
```

React DevTools Profiler에서 클릭을 기록하면 commit duration, render duration이 분리되어 보인다.

### 실험 2: tearing 재현 시도

```typescript
// React 17 패턴
let external = 0;
const listeners = new Set<() => void>();
function setExternal(v: number) {
  external = v;
  listeners.forEach((l) => l());
}

function useExternal_BAD() {
  const [v, setV] = useState(external);
  useEffect(() => {
    listeners.add(() => setV(external));
    return () => listeners.delete(() => setV(external));
  }, []);
  return v;
}

// useTransition으로 느린 렌더를 만들고 그 사이에 setExternal 호출
// 부모와 자식이 동시에 useExternal_BAD를 쓸 때 서로 다른 값을 볼 수 있음
```

useSyncExternalStore로 바꾸면 같은 렌더 안에서는 항상 동일한 값이 보장된다.

### 실험 3: bailout 확인

```typescript
const Child = memo(({ value }: { value: number }) => {
  console.count('Child');
  return <div>{value}</div>;
});

function App() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  return (
    <>
      <button onClick={() => setA(a + 1)}>a={a}</button>
      <Child value={b} />  {/* b가 안 바뀌면 Child는 호출되지 않음 */}
    </>
  );
}
```

`a`만 늘리면 `Child` 카운트가 늘지 않아야 한다. `<Child value={{ b }} />` 같이 매 렌더 새 객체를 넘기면 bailout이 깨지고 매번 호출된다.

### 실험 4: 자동 batching 확인

```typescript
function App() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);

  console.count('render');

  return (
    <button onClick={() => {
      Promise.resolve().then(() => {
        setA((x) => x + 1);
        setB((x) => x + 1);
      });
    }}>{a}/{b}</button>
  );
}
```

React 18에선 한 번만 render 카운트가 증가해야 한다.

---

## 📊 리렌더·번들 비교

```
setState 한 번 ─→ DOM 변경 한 번? — NO

setState 호출
   │
   ▼
[Schedule] (즉시 0ms, 다음 microtask까지 모음)
   │
   ▼ (같은 이벤트의 다른 setState들과 batch)
[Render]  컴포넌트 함수 호출, 5ms 단위 yield 가능
   │
   ▼
[Reconcile] element 트리 diff
   │
   ▼
[Commit]  실제 DOM 변경, 동기
   │
   ▼
[Paint]   브라우저 그림
   │
   ▼
[useEffect 실행]
```

```
외부 store ↔ React 통합 방식 비교

방식                          tearing-safe   bailout  SSR
─────────────────────────  ─────────────  ──────────  ───
useState + useEffect          ❌            수동       어려움
useSyncExternalStore           ✅            자동(Object.is)  ✅ (getServerSnapshot)
Context (value 비교 없음)      ✅            ❌ 항상 리렌더    ✅
```

---

## 🤔 트레이드오프

**✅ React의 reconciliation 모델**

- 선언적 — "이 상태일 때 이렇게 보인다"만 쓰면 됨
- DOM 변경 최소화 자동
- Concurrent rendering으로 우선순위 기반 응답성

**❌ React의 reconciliation 모델**

- 리렌더 단위가 컴포넌트 — 한 줄 변경에도 함수 전체 재실행
- Bailout이 깨지면 트리가 통째로 다시 평가됨
- 외부 store와의 동기화에 useSyncExternalStore 같은 별도 메커니즘 필요

**✅ useSyncExternalStore**

- Tearing 안전
- 모든 외부 store가 통일된 인터페이스로 React에 통합
- 자동 bailout (Object.is)

**❌ useSyncExternalStore**

- getSnapshot은 매 렌더 호출되므로 반드시 동일한 참조 반환 (불변성 강제)
- selector 결과가 매번 새 객체면 무한 루프 위험 → `useSyncExternalStoreWithSelector`로 보완

---

## 📌 핵심 정리

```
setState 한 줄의 진짜 모습:

  1. Dirty 표시 — Fiber에 update 큐 적재
  2. Schedule  — 다음 tick에 작업 예약
  3. Reconcile — 컴포넌트 재실행 + diff (중단 가능)
  4. Commit    — DOM 적용 (동기, 중단 불가)

외부 store는 입구(1번)를 어떻게 두드리느냐가 본질:
  - useState + useEffect → tearing 위험 (구식)
  - useSyncExternalStore → tearing-safe (표준)

리렌더의 비용은:
  - 컴포넌트 함수 실행 비용 (대부분 싸다)
  - + diff 비용 (싸다)
  - + commit 비용 (변경 없으면 0)

진짜 비용:
  - 함수 본문에서 무거운 계산을 매번 함
  - bailout이 깨져 의미 없는 리렌더가 깊이 전파됨
  - 외부 store가 매번 새 selector 결과를 만들어 무한 갱신

→ react-internals-deep-dive 레포에서 더 깊이 다룸
```

---

## 🤔 생각해볼 문제

**Q1.** "리렌더가 100번 일어났는데 DOM은 한 글자도 안 바뀌었다." 이게 가능한 시나리오를 그려보라.

**Q2.** useSyncExternalStore의 `getSnapshot`이 매번 새 객체를 반환하면 어떤 일이 벌어지나? 이걸 막는 표준 패턴은?

**Q3.** React Concurrent에서 진행 중인 렌더를 폐기(throw away)하는 것이 가능하다는 사실은 상태 라이브러리 설계에 어떤 제약을 만드나?

> 💡 **해설**
>
> **Q1.** 부모가 매 렌더 같은 JSX를 만들고 모든 자식이 memo + 같은 props라면 리렌더는 부모 함수 호출 100번뿐, 자식 트리는 모두 bailout, commit phase에서 변경할 DOM 없음. "리렌더 = DOM 변경"이 아니라는 가장 명확한 증거.
>
> **Q2.** Object.is로 비교했을 때 매번 false → 컴포넌트가 무한히 리렌더된다. 표준 패턴: ① 캐시(메모이즈)된 결과를 반환, ② `useSyncExternalStoreWithSelector`로 selector + equality 함수 직접 지정. Zustand의 `shallow` 비교가 이 용도.
>
> **Q3.** 렌더 중에 side effect를 일으키면 그게 폐기될 때 부작용이 남는다. 그래서 render phase는 순수해야 한다. 외부 store가 렌더 중에 "구독 추가" 같은 일을 직접 하면 안 되고, useEffect로 미뤄야 한다. useSyncExternalStore가 subscribe를 hook 내부에서 미루는 이유.

---

<div align="center">

**[⬅️ 이전: 추적 패러다임 3분류](./03-three-tracking-paradigms.md)** | **[🏠 홈으로](../README.md)** | **[다음: prop drilling과 Context의 한계 ➡️](./05-context-rerender-problem.md)**

</div>
