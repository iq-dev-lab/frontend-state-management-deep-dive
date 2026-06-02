# 셀렉터와 메모이제이션 — 리렌더 최소화

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `useSelector`는 store 변경을 어떻게 감지하고, 어떤 컴포넌트만 골라 리렌더시키는가? (구독 모델)
- 셀렉터의 기본 비교는 `===` 얕은 비교다. 그래서 발생하는 "같은 데이터 새 참조" 함정이란?
- `reselect`의 `createSelector`는 어떻게 의존성 기반 메모이제이션을 구현하는가?
- `useSelector` vs `useSelector` with `shallowEqual` vs `createSelector` — 언제 무엇을 쓰는가?
- 셀렉터 구조를 잘못 짜면 리렌더 범위가 어떻게 폭발하는가? 실측 어떻게?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 dispatch에 모든 컴포넌트가 리렌더된다면?

Redux store는 dispatch될 때마다 **모든 구독자에게 알림**을 보냅니다. 1000개 컴포넌트가 store를 구독하고 있다면, dispatch 1번에 1000개 모두 깨워야 합니다.

```typescript
// createStore 안에서
function dispatch(action) {
  currentState = reducer(currentState, action);
  currentListeners.forEach(listener => listener());
  //  ↑ 모든 구독자 호출
}
```

그렇다면 1000개 컴포넌트가 매번 리렌더되는가? 그러면 Redux는 쓸 수 없습니다. 그래서 **셀렉터**라는 중간 레이어가 존재합니다.

> "이 컴포넌트는 store 전체가 아니라, store에서 추출한 특정 *값*만 본다. 그 값이 같으면 리렌더하지 않는다."

### 셀렉터의 기본 원리

```typescript
function useSelector<T>(selector: (state: RootState) => T): T {
  // 1. 컴포넌트가 마운트되면 store에 구독
  // 2. dispatch 알림이 오면 새 state로 selector 실행
  // 3. 결과가 이전과 다르면 (=== 비교) 컴포넌트 강제 리렌더
  // 4. 같으면 무시 (리렌더 안 함)
}
```

이 단순한 메커니즘이 Redux의 리렌더 효율의 전부입니다. 그리고 모든 함정도 여기서 나옵니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 매번 새 객체/배열 반환

```typescript
// ❌ map/filter로 매번 새 배열 생성
function TodoList() {
  const visibleTodos = useSelector((s: RootState) =>
    s.todos.filter(t => !t.done)   // ← dispatch마다 새 배열
  );
  return <List items={visibleTodos} />;
}
```

문제: store에 무관한 action (예: `USER_LOGGED_IN`) 이 dispatch돼도 `useSelector`가 다시 실행되고, `filter`는 **내용은 같지만 새 참조의 배열**을 반환합니다. `prev === next` 비교가 실패 → 리렌더.

```typescript
// ❌ 객체로 묶어서 반환
function UserCard() {
  const { name, email } = useSelector((s: RootState) => ({
    name: s.user.name,
    email: s.user.email,
  }));
  return <div>{name} / {email}</div>;
}
```

같은 문제: 매 dispatch마다 `{name, email}` 객체가 새로 생성됨 → 무조건 리렌더.

### Before 2: 셀렉터에 인자

```typescript
// ❌ 셀렉터를 인라인에서 생성
function TodoItem({ id }: { id: string }) {
  const todo = useSelector((s: RootState) =>
    s.todos.find(t => t.id === id)
  );
  // id가 컴포넌트마다 다르므로 셀렉터 인스턴스도 매번 다름
  // memoization이 의미 없음
  return <div>{todo?.text}</div>;
}
```

### Before 3: state 전체를 가져옴

```typescript
// ❌ state 전체 구독
function Counter() {
  const state = useSelector((s: RootState) => s);
  return <span>{state.counter}</span>;
}
// 다른 슬라이스 변경에도 리렌더됨
```

---

## ✨ 올바른 이해와 사용

### After 1: 원시값만 추출

```typescript
// ✅ 원시값은 === 비교가 안정적
function TodoList() {
  const todoCount = useSelector((s: RootState) =>
    s.todos.filter(t => !t.done).length   // number 반환
  );
  return <div>{todoCount}개 남음</div>;
}
```

원시값(number, string, boolean)은 `===` 비교가 값 비교로 동작하므로 함정 없음.

### After 2: 객체/배열은 reselect로 메모이즈

```typescript
import { createSelector } from 'reselect';

const selectTodos = (s: RootState) => s.todos;

const selectVisibleTodos = createSelector(
  [selectTodos, (s: RootState) => s.ui.filter],
  (todos, filter) => {
    switch (filter) {
      case 'active': return todos.filter(t => !t.done);
      case 'completed': return todos.filter(t => t.done);
      default: return todos;
    }
  }
);

function TodoList() {
  const visibleTodos = useSelector(selectVisibleTodos);
  // todos나 filter가 안 바뀌면 이전 배열 참조 그대로 반환
  return <List items={visibleTodos} />;
}
```

### After 3: 여러 값은 `shallowEqual` 또는 개별 selector

```typescript
import { useSelector, shallowEqual } from 'react-redux';

// 옵션 A: shallowEqual 비교
function UserCard() {
  const { name, email } = useSelector(
    (s: RootState) => ({ name: s.user.name, email: s.user.email }),
    shallowEqual  // 키별로 === 비교
  );
  return <div>{name} / {email}</div>;
}

// 옵션 B: 각각 따로 (더 명시적)
function UserCard() {
  const name = useSelector((s: RootState) => s.user.name);
  const email = useSelector((s: RootState) => s.user.email);
  return <div>{name} / {email}</div>;
}
```

### After 4: 파라미터 있는 셀렉터는 인스턴스 분리

```typescript
import { createSelector } from 'reselect';

// 팩토리로 인스턴스를 분리
const makeSelectTodoById = () =>
  createSelector(
    [(s: RootState) => s.todos, (_: RootState, id: string) => id],
    (todos, id) => todos.find(t => t.id === id)
  );

function TodoItem({ id }: { id: string }) {
  // useMemo로 컴포넌트 인스턴스마다 selector 1개 유지
  const selectTodoById = useMemo(makeSelectTodoById, []);
  const todo = useSelector((s: RootState) => selectTodoById(s, id));
  return <div>{todo?.text}</div>;
}
```

---

## 🔬 내부 동작 원리

### 1. `useSelector` 내부 (react-redux v8/v9)

react-redux는 React 18의 `useSyncExternalStore`를 사용합니다. 그 위에 selector 비교가 얹혀 있습니다.

```typescript
// react-redux/src/hooks/useSelector.ts (단순화)
function useSelector<S, T>(
  selector: (state: S) => T,
  equalityFn: (a: T, b: T) => boolean = Object.is
): T {
  const store = useStore();  // Context에서 store 꺼냄

  // store에 구독하고 변경 시 새 snapshot을 가져옴
  const selectedState = useSyncExternalStoreWithSelector(
    store.subscribe,           // 구독 함수
    store.getState,            // snapshot getter
    store.getServerState,      // SSR snapshot
    selector,                  // selector
    equalityFn,                // 비교 함수
  );

  return selectedState;
}
```

### 2. `useSyncExternalStoreWithSelector`의 구독 로직

이 hook이 실제로 하는 일:

```typescript
function useSyncExternalStoreWithSelector(
  subscribe, getSnapshot, getServerSnapshot, selector, isEqual
) {
  // 이전 selector 결과를 기억
  const lastSelectedRef = useRef<T | null>(null);

  function getSnapshotMemoized() {
    const state = getSnapshot();
    const nextSelected = selector(state);

    // 비교: 같으면 이전 참조 반환 (리렌더 안 함)
    if (lastSelectedRef.current !== null &&
        isEqual(lastSelectedRef.current, nextSelected)) {
      return lastSelectedRef.current;
    }

    lastSelectedRef.current = nextSelected;
    return nextSelected;
  }

  // React 18의 useSyncExternalStore가 구독/언마운트/SSR 처리
  return useSyncExternalStore(subscribe, getSnapshotMemoized);
}
```

핵심: dispatch가 일어날 때마다 `getSnapshotMemoized`가 호출되고, selector가 실행됩니다. 결과가 `isEqual`(기본은 `Object.is === ===` 거의 동일)로 같으면 **이전 참조를 반환**해서 React가 리렌더를 스킵.

### 3. 구독 모델의 흐름

```
dispatch(action)
    │
    ▼
store가 currentListeners.forEach(l => l()) 호출
    │
    ▼
모든 useSelector가 자기 selector 재실행
    │
    ▼
각 컴포넌트별로 결과 비교
    │
    ├── 같음 → 리렌더 안 함
    └── 다름 → React에 dirty 표시 → 다음 commit에 리렌더
```

여기서 보이는 함정: **selector 자체는 모든 dispatch에 매번 실행됩니다**. selector가 무겁다면 그 자체가 비용. 그래서 `createSelector`로 memoize하는 게 중요합니다.

### 4. `reselect`의 `createSelector` 내부

```typescript
// reselect의 핵심 (단순화)
function createSelector<S, I extends any[], R>(
  inputSelectors: { [K in keyof I]: (s: S) => I[K] },
  resultFn: (...inputs: I) => R
): (s: S) => R {
  let lastInputs: I | null = null;
  let lastResult: R;

  return function memoizedSelector(state: S): R {
    // 1. 모든 input selector 실행
    const inputs = inputSelectors.map(sel => sel(state)) as I;

    // 2. 이전 inputs와 === 비교
    if (lastInputs !== null && inputs.every((v, i) => v === lastInputs![i])) {
      return lastResult;  // 캐시 히트
    }

    // 3. 캐시 미스: resultFn 실행
    lastInputs = inputs;
    lastResult = resultFn(...inputs);
    return lastResult;
  };
}
```

**입력 selector가 같은 값을 반환하면 result 함수를 다시 실행하지 않는다**. 그리고 같은 result를 반환하면 useSelector의 비교도 통과해서 리렌더가 일어나지 않습니다. 이중 캐싱.

### 5. 함정의 본질: filter/map은 항상 새 배열

```typescript
const arr = [1, 2, 3];
arr.filter(x => x > 0) === arr.filter(x => x > 0)  // false
// 같은 입력, 같은 술어, 같은 결과지만 — 새 배열 인스턴스
```

이게 `useSelector`에 그대로 들어가면 매 dispatch마다 리렌더. createSelector가 이 문제를 해결하는 이유: input selector가 같은 참조(`s.todos === s.todos`)일 때 result 함수를 **아예 안 부르고** 이전 결과 참조를 반환.

---

## 💻 실전 실험

### 실험 1: 셀렉터 함정을 React Profiler로 측정

```tsx
// App.tsx
function App() {
  return (
    <Provider store={store}>
      <Profiler id="app" onRender={onRenderCallback}>
        <UnrelatedCounter />
        <TodoListBad />
        <TodoListGood />
      </Profiler>
    </Provider>
  );
}

function onRenderCallback(
  id: string,
  phase: 'mount' | 'update',
  actualDuration: number,
) {
  console.log(`[${id}] ${phase} took ${actualDuration.toFixed(2)}ms`);
}

// 의도적으로 자주 dispatch되는 카운터
function UnrelatedCounter() {
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(incrementUnrelated())}>+1</button>;
}

// ❌ 새 배열 반환
function TodoListBad() {
  console.count('TodoListBad render');
  const todos = useSelector((s: RootState) =>
    s.todos.filter(t => !t.done)
  );
  return <div>{todos.length}개</div>;
}

// ✅ createSelector 사용
const selectActiveTodos = createSelector(
  [(s: RootState) => s.todos],
  todos => todos.filter(t => !t.done)
);

function TodoListGood() {
  console.count('TodoListGood render');
  const todos = useSelector(selectActiveTodos);
  return <div>{todos.length}개</div>;
}
```

`+1` 버튼을 10번 누른 결과:

```
TodoListBad render: 11   (초기 1 + 클릭마다 1)
TodoListGood render: 1   (초기 1만, 이후 리렌더 없음)
```

`UnrelatedCounter`의 dispatch는 todos와 무관하지만, **Bad는 매번 새 배열을 반환해서 리렌더**됩니다.

### 실험 2: 객체 반환 시 shallowEqual 효과

```tsx
function UserCardNaive() {
  console.count('Naive render');
  const { name, email } = useSelector((s: RootState) => ({
    name: s.user.name,
    email: s.user.email,
  }));
  return <div>{name} / {email}</div>;
}

function UserCardShallow() {
  console.count('Shallow render');
  const { name, email } = useSelector(
    (s: RootState) => ({ name: s.user.name, email: s.user.email }),
    shallowEqual
  );
  return <div>{name} / {email}</div>;
}
```

무관한 action을 100번 dispatch:

```
Naive render: 101
Shallow render: 1
```

### 실험 3: createSelector 캐시 동작 검증

```typescript
const selector = createSelector(
  [(s: RootState) => s.todos, (s: RootState) => s.ui.filter],
  (todos, filter) => {
    console.log('result fn 실행됨');
    return todos.filter(t => filter === 'all' || (filter === 'active' ? !t.done : t.done));
  }
);

const state1 = store.getState();
selector(state1);  // result fn 실행됨 (캐시 미스)
selector(state1);  // 출력 없음 (캐시 히트)
selector(state1);  // 출력 없음

store.dispatch(setFilter('active'));
const state2 = store.getState();
selector(state2);  // result fn 실행됨 (filter 변경)

store.dispatch(unrelatedAction());
const state3 = store.getState();
selector(state3);  // 출력 없음 (todos, filter 모두 동일 참조)
```

### 실험 4: 파라미터 셀렉터의 인스턴스 공유 문제

```tsx
// ❌ 모든 TodoItem이 selector 인스턴스 공유 → 캐시 폭주
const selectTodoById = createSelector(
  [(s: RootState) => s.todos, (_: RootState, id: string) => id],
  (todos, id) => todos.find(t => t.id === id)
);
// id가 바뀔 때마다 캐시 무효화 → 100개 TodoItem이 서로 캐시를 깨뜨림

function TodoItemBad({ id }: { id: string }) {
  const todo = useSelector(s => selectTodoById(s, id));
  return <div>{todo?.text}</div>;
}

// ✅ 컴포넌트마다 selector 인스턴스 보유
function TodoItemGood({ id }: { id: string }) {
  const selectMyTodo = useMemo(
    () => createSelector(
      [(s: RootState) => s.todos],
      todos => todos.find(t => t.id === id)
    ),
    [id]
  );
  const todo = useSelector(selectMyTodo);
  return <div>{todo?.text}</div>;
}
```

reselect v5는 `createSelectorCreator`로 캐시 사이즈를 늘리거나 LRU를 쓸 수 있어 이 문제를 완화하지만, 기본 동작은 캐시 사이즈 1입니다.

---

## 📊 리렌더·번들 비교

**시나리오**: 100개 TodoItem이 렌더링 중. 무관한 action을 1번 dispatch.

| 패턴 | 리렌더된 컴포넌트 수 | 총 selector 실행 횟수 | 비고 |
|---|---|---|---|
| 인라인 filter (Bad) | 100 + parent | 101 | 새 배열마다 |
| 원시값만 추출 | 0 | 101 (값 비교 통과) | length만 |
| createSelector | 0 | 101 (캐시 히트) | 가장 효율 |
| state 전체 구독 | 100 + parent | 101 | 안티패턴 |

**시나리오**: todo 1개 추가.

| 패턴 | 리렌더된 컴포넌트 수 |
|---|---|
| TodoList 전체 + 모든 TodoItem | 1 + 100 = 101 |
| TodoList(목록) + 새 TodoItem만 | 1 + 1 = 2 (React key 활용 시) |

번들 크기:
- reselect: 1.2KB gzip
- react-redux: 7.6KB gzip
- 두 비용 모두 무시 가능. 리렌더 절약이 훨씬 큰 이득.

---

## 🤔 트레이드오프

### ✅ 셀렉터 패턴의 장점

- **리렌더 정밀 제어**: 정말 바뀐 값만 컴포넌트에 전달
- **계산 캐싱**: 비싼 derived state를 reselect로 메모이즈
- **재사용**: 같은 selector를 여러 컴포넌트에서
- **테스트 용이**: selector는 순수 함수
- **로직 분리**: state shape과 view 분리

### ❌ 비용

- **셀렉터 자체가 매 dispatch마다 실행됨** (memoize 안 하면 그대로 비용)
- **인스턴스 관리**: 파라미터 selector는 컴포넌트별로 인스턴스 필요
- **함정 학습**: filter/map 새 배열, 객체 리터럴 새 참조 등
- **createSelector 디버깅**: 캐시 미스 원인 추적이 까다로움

---

## 📌 핵심 정리

```
useSelector 동작
─────────────────────────────────────────────────────
1. store에 구독 (useSyncExternalStore)
2. dispatch 시 selector 실행
3. prev === next 비교 (또는 equalityFn)
4. 다르면 리렌더, 같으면 무시

함정 3가지
─────────────────────────────────────────────────────
- filter/map → 매번 새 배열
- { a, b } → 매번 새 객체
- state 전체 → 모든 변경에 반응

해법
─────────────────────────────────────────────────────
원시값 추출 (가능하면)
shallowEqual (객체 분해)
createSelector (배열/계산 결과)
파라미터 selector → useMemo로 인스턴스 분리

createSelector 동작
─────────────────────────────────────────────────────
input selector들의 === 비교
모두 같으면 → 캐시된 result 반환
하나라도 다르면 → result fn 재실행 + 캐시 갱신

측정 도구
─────────────────────────────────────────────────────
React DevTools Profiler — 실제 리렌더 횟수
Why Did You Render — 무엇 때문에 리렌더됐는지
Redux DevTools — selector 캐시 히트율 (잘 안 보이긴 함)
```

---

## 🤔 생각해볼 문제

**Q1.** `useSelector((s) => s.todos.length)`와 `useSelector((s) => s.todos)`를 비교해보자. todos에 새 항목이 추가될 때 어느 쪽이 리렌더되고, 무관한 action이 dispatch될 때는 어떤가? selector 실행과 컴포넌트 리렌더는 다른 개념임에 주의.

**Q2.** `createSelector`의 기본 캐시 사이즈는 1이다. 그래서 같은 selector를 여러 ID로 호출하면 캐시가 계속 깨진다. 이 문제를 해결하는 3가지 방법은?

**Q3.** `useSelector`가 `Object.is`로 비교한다면, `NaN === NaN`은 `false`이지만 `Object.is(NaN, NaN)`은 `true`다. 이 차이가 실제로 문제가 되는 상황이 있을까?

> 💡 **해설**
>
> **Q1.** **selector 실행**은 모든 dispatch에서 매번 일어납니다 — 무관한 action이어도 selector 함수는 호출됩니다. 차이는 **결과 비교**입니다. (a) `s.todos.length`: todos에 항목 추가 시 length(number)가 변하므로 `===` 실패 → 리렌더. 무관한 action 시 length는 같은 숫자 → `===` 성공 → 리렌더 안 함. (b) `s.todos`: todos 추가 시 새 배열 → 리렌더. 무관한 action 시 todos는 같은 참조(combineReducers 최적화) → 리렌더 안 함. 결론: 두 경우 모두 무관한 dispatch에는 리렌더 안 됨. 하지만 (a)는 length만 필요한 컴포넌트에 적합하고, (b)는 todos 자체가 필요할 때 사용.
>
> **Q2.** (1) **컴포넌트별 selector 인스턴스 생성** — `useMemo(makeSelectXxx, [id])`로 각 컴포넌트가 자기 캐시를 가짐. (2) **`createSelectorCreator` + 큰 캐시** — reselect v5는 `createSelectorCreator({ memoize: lruMemoize, memoizeOptions: { maxSize: 100 } })`로 LRU 캐시 가능. (3) **파라미터를 state에 합쳐서 키로 사용** — `entities` 패턴: `state.todos.byId[id]`로 직접 접근하면 selector 인자가 불필요해짐 (RTK의 `createEntityAdapter`가 제공).
>
> **Q3.** 실무에서 NaN을 selector로 반환하는 경우는 드물지만, 가능한 시나리오: 수치 평균을 계산하는 selector에서 배열이 비었을 때 `0/0 = NaN`을 반환. 비어있는 상태가 유지되는 동안 selector가 매번 NaN을 반환하는데, `NaN === NaN`은 false이므로 이전 결과와 항상 "다르다"고 판정 → **매 dispatch마다 리렌더**가 발생합니다. `Object.is(NaN, NaN) === true`라서 react-redux의 `Object.is` 비교는 이 문제를 피합니다. 직접 만든 셀렉터 시스템에서 단순 `===`를 쓰면 이 함정에 빠질 수 있으니 `Object.is`나 명시적 NaN 체크 필요.

---

<div align="center">

**[⬅️ 이전: 미들웨어](./03-middleware-pipeline.md)** | **[🏠 홈으로](../README.md)** | **[다음: 트레이드오프 — RTK ➡️](./05-tradeoffs-rtk.md)**

</div>
