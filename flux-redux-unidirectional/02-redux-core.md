# Redux 코어 — 단일 store · 순수 reducer · 불변 업데이트

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 Redux는 Store를 **하나**로 강제하는가? 그 제약이 가능하게 만든 기능은?
- reducer가 **순수 함수**여야 하는 이유는? `Math.random()`을 reducer 안에서 호출하면 어떤 일이 일어나는가?
- **불변 업데이트**는 왜 단순한 mutation보다 비싼가, 그럼에도 왜 채택했는가?
- `createStore`의 `getState`/`dispatch`/`subscribe`는 내부적으로 어떻게 구현되어 있는가? (클로저)
- `combineReducers`가 reducer 트리를 합성하는 방식은? key가 곧 상태 트리의 슬라이스 이름이 되는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 원본 Flux의 한계

원본 Flux는 단방향 흐름 문제는 해결했지만, 여전히 몇 가지 문제가 남아 있었습니다.

```typescript
// 원본 Flux Store: 내부 mutation
class ChatStore extends EventEmitter {
  private _unreadCount = 0;  // ← 내부 가변 상태

  handleAction(action) {
    if (action.type === 'MESSAGE_RECEIVED') {
      this._unreadCount += 1;  // mutation
      this.emit('change');
    }
  }

  getUnreadCount() {
    return this._unreadCount;
  }
}
```

이 코드는 다음 문제를 가집니다.

1. **Store가 여러 개** → 전체 앱 상태를 한 시점에 스냅샷으로 찍기 어려움 (각 Store를 따로 직렬화해야 함)
2. **내부 mutation** → 이전 상태를 보존할 수 없음. "5분 전 상태로 되돌리기" 불가능
3. **`waitFor` 의존성 관리** → Store 간 명시적 dependency declaration 필요. 휴먼 에러 발생
4. **테스트 어려움** → Store가 stateful하므로 테스트마다 reset 필요

### Dan Abramov의 통찰 (2015)

Redux를 만든 Dan Abramov는 React Europe 2015 발표 ["Live React: Hot Reloading with Time Travel"](https://youtu.be/xsSnOQynTHs)에서 다음과 같은 질문을 던집니다.

> "만약 상태가 함수의 결과라면? 그리고 그 함수가 순수하다면?"

이 한 줄 통찰이 Redux의 모든 것입니다.

```typescript
// 함수의 결과로서의 상태
nextState = reducer(currentState, action);
```

- `currentState`는 불변. 이전 상태는 그대로 남아 있음 → **시간 여행**
- `reducer`는 순수. 같은 입력 → 같은 출력 → **테스트 가능 + replay 가능**
- 상태가 단 하나 → 전체 트리를 한 번에 직렬화 → **SSR + 영속화**

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: reducer 안에서 부작용

```typescript
// ❌ 잘못: reducer가 순수하지 않음
function todosReducer(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return [...state, {
        id: Math.random(),       // ← 순수성 깨짐. 같은 입력에 다른 출력
        createdAt: Date.now(),    // ← 시간 의존
        text: action.payload.text,
      }];

    case 'FETCH_TODOS':
      fetch('/api/todos')         // ← 비동기 부작용
        .then(r => r.json())
        .then(data => dispatch({ type: 'TODOS_LOADED', payload: data }));
      return state;
  }
}
```

이 코드의 문제: replay가 불가능합니다. Action 로그를 다시 적용해도 ID가 매번 달라지므로 같은 상태에 도달하지 못합니다.

### Before 2: 직접 mutation

```typescript
// ❌ 잘못: 상태를 직접 변경
function todosReducer(state = [], action) {
  switch (action.type) {
    case 'TOGGLE_TODO':
      const todo = state.find(t => t.id === action.payload.id);
      todo.done = !todo.done;  // ← state 안의 객체를 mutate
      return state;             // ← 같은 참조 반환
  }
}
```

이 코드의 문제: `useSelector`가 얕은 비교(`===`)로 변경을 감지하므로, **같은 참조를 반환하면 리렌더가 일어나지 않습니다**. UI가 갱신되지 않는 버그.

### Before 3: state 트리에 직접 접근해서 변경

```typescript
// ❌ 잘못: store.getState()로 받은 객체를 mutate
const state = store.getState();
state.user.name = 'Hacked';  // ← Redux 외부에서 mutation
store.dispatch({ type: 'NOOP' });
// → 다른 컴포넌트가 stale data를 보거나, devtools time travel이 어긋남
```

---

## ✨ 올바른 이해와 사용

### After: 순수 reducer + 불변 업데이트

```typescript
// ✅ 순수: 부작용은 reducer 밖에서 (action creator나 미들웨어)
function todosReducer(state: Todo[] = [], action: TodoAction): Todo[] {
  switch (action.type) {
    case 'ADD_TODO':
      // ID와 timestamp는 action 안에 이미 들어있음
      return [...state, action.payload];

    case 'TOGGLE_TODO':
      return state.map(t =>
        t.id === action.payload.id
          ? { ...t, done: !t.done }  // ← 새 객체
          : t
      );

    default:
      return state;
  }
}

// ID 생성은 action creator에서
const addTodo = (text: string) => ({
  type: 'ADD_TODO' as const,
  payload: {
    id: crypto.randomUUID(),
    text,
    done: false,
    createdAt: Date.now(),
  },
});
```

### 단일 store + combineReducers

```typescript
// ✅ 전체 앱이 단 하나의 store
import { combineReducers, createStore } from 'redux';

const rootReducer = combineReducers({
  todos: todosReducer,
  user: userReducer,
  ui: uiReducer,
});

type RootState = ReturnType<typeof rootReducer>;
// {
//   todos: Todo[],
//   user: User,
//   ui: UIState,
// }

const store = createStore(rootReducer);
```

이 구조의 힘:

```typescript
// 전체 상태를 한 번에 직렬화 (영속화, SSR, 디버깅)
const snapshot = JSON.stringify(store.getState());

// 복원
const restoredStore = createStore(rootReducer, JSON.parse(snapshot));
```

---

## 🔬 내부 동작 원리

### 1. `createStore` 미니 구현

Redux의 `createStore`는 사실 50줄도 안 되는 클로저 기반 함수입니다. 직접 만들어 봅시다.

```typescript
type Reducer<S, A> = (state: S | undefined, action: A) => S;
type Listener = () => void;

interface Store<S, A> {
  getState(): S;
  dispatch(action: A): A;
  subscribe(listener: Listener): () => void;
}

function createStore<S, A extends { type: string }>(
  reducer: Reducer<S, A>,
  preloadedState?: S
): Store<S, A> {
  let currentState = preloadedState as S;
  let currentListeners: Listener[] = [];
  let isDispatching = false;

  // 초기 상태를 얻기 위해 더미 action을 한 번 dispatch
  // (실제 Redux는 type: '@@INIT' 사용)
  function getState(): S {
    if (isDispatching) {
      throw new Error('dispatch 중에는 getState를 호출할 수 없습니다');
    }
    return currentState;
  }

  function dispatch(action: A): A {
    if (isDispatching) {
      throw new Error('Reducers may not dispatch actions.');
    }

    try {
      isDispatching = true;
      currentState = reducer(currentState, action);
    } finally {
      isDispatching = false;
    }

    // 모든 구독자에게 알림
    currentListeners.forEach(listener => listener());
    return action;
  }

  function subscribe(listener: Listener): () => void {
    if (isDispatching) {
      throw new Error('dispatch 중에는 subscribe할 수 없습니다');
    }

    let isSubscribed = true;
    currentListeners.push(listener);

    // unsubscribe 함수 반환
    return function unsubscribe() {
      if (!isSubscribed) return;
      isSubscribed = false;

      if (isDispatching) {
        // 구독자 리스트를 복사 — 순회 중 변경 방지
        currentListeners = currentListeners.slice();
      }

      const index = currentListeners.indexOf(listener);
      currentListeners.splice(index, 1);
    };
  }

  // 초기화: 더미 action으로 reducer의 default 케이스 실행
  dispatch({ type: '@@INIT' } as A);

  return { getState, dispatch, subscribe };
}
```

**관찰**: `currentState`, `currentListeners`, `isDispatching`이 모두 **클로저 변수**입니다. 외부에서는 `getState`/`dispatch`/`subscribe` 세 함수로만 접근 가능. 캡슐화는 객체지향이 아니라 **함수형 클로저**로 달성됩니다.

### 2. `combineReducers` — 리듀서 합성

```typescript
function combineReducers<S>(reducers: {
  [K in keyof S]: Reducer<S[K], any>;
}): Reducer<S, any> {
  const reducerKeys = Object.keys(reducers) as (keyof S)[];

  return function combinedReducer(state: S = {} as S, action) {
    let hasChanged = false;
    const nextState = {} as S;

    for (const key of reducerKeys) {
      const reducer = reducers[key];
      const previousStateForKey = state[key];
      const nextStateForKey = reducer(previousStateForKey, action);

      if (nextStateForKey === undefined) {
        throw new Error(
          `Reducer "${String(key)}" returned undefined`
        );
      }

      nextState[key] = nextStateForKey;
      hasChanged = hasChanged || nextStateForKey !== previousStateForKey;
    }

    // 어느 슬라이스도 안 바뀌었으면 같은 참조 반환 (최적화)
    return hasChanged ? nextState : state;
  };
}
```

**핵심**: `hasChanged` 플래그를 통해 **하나도 안 바뀌었으면 기존 state 객체를 그대로 반환**합니다. 이 덕분에 `useSelector(s => s)` 같은 셀렉터가 불필요한 리렌더를 일으키지 않습니다.

### 3. 순수 reducer가 보장하는 것

순수 함수의 정의: **(1) 같은 입력 → 같은 출력, (2) 외부 상태를 변경하지 않음**.

이로부터 따라오는 것들:

- **메모이제이션 가능**: `(state, action)` 쌍을 캐싱하면 reducer를 재실행할 필요 없음
- **테스트 단순**: 입력만 주면 출력이 결정됨. mock 불필요
- **시간 여행**: Action 배열을 처음부터 다시 적용하면 같은 상태에 도달
  ```typescript
  let state = undefined;
  for (const action of actionLog) {
    state = reducer(state, action);
  }
  // → 항상 같은 결과
  ```
- **Hot reload**: reducer 코드가 바뀌어도, 같은 action log를 재실행하면 새 reducer 버전으로 상태 재구성

### 4. 불변 업데이트의 동작과 비용

```typescript
// 깊은 트리에서 한 필드 변경
const next = {
  ...state,
  users: {
    ...state.users,
    [userId]: {
      ...state.users[userId],
      profile: {
        ...state.users[userId].profile,
        avatar: newUrl,  // ← 이것만 바꾸고 싶음
      },
    },
  },
};
```

비용: 경로 위의 모든 객체가 새로 만들어집니다. 그러나 **경로 밖의 객체는 같은 참조를 공유**합니다 (structural sharing).

```
        old state ─── {users: ..., todos: A, ui: B}
                       │
        new state ─── {users: ..., todos: A, ui: B}
                          │
                          └─ 변경된 path만 새 객체, 나머지는 참조 공유
```

이게 왜 중요한가? `useSelector(s => s.todos)`가 얕은 비교 시 **같은 참조이므로 리렌더 안 함**. 즉 불변성은 단순히 "안전한 데이터"가 아니라 **변경 감지 최적화의 기반**입니다.

---

## 💻 실전 실험

### 실험 1: 미니 Redux로 시간 여행 구현

```typescript
// time-travel.ts
type Action = { type: string; payload?: any };

function createTimeTravelStore<S>(reducer: Reducer<S, Action>) {
  const history: { state: S; action: Action }[] = [];
  let currentIndex = -1;

  const store = createStore(reducer);

  // dispatch를 가로채서 history에 기록
  const originalDispatch = store.dispatch;
  store.dispatch = (action: Action) => {
    originalDispatch(action);
    // 현재 위치 이후의 히스토리는 잘라냄 (브라우저 forward 동작과 동일)
    history.splice(currentIndex + 1);
    history.push({ state: store.getState(), action });
    currentIndex = history.length - 1;
    return action;
  };

  return {
    ...store,
    undo() {
      if (currentIndex <= 0) return;
      currentIndex -= 1;
      // 처음부터 currentIndex까지 reducer 재실행
      let s = undefined as any;
      for (let i = 0; i <= currentIndex; i++) {
        s = reducer(s, history[i].action);
      }
      return s;
    },
    redo() {
      if (currentIndex >= history.length - 1) return;
      currentIndex += 1;
      return history[currentIndex].state;
    },
    getHistory: () => history,
  };
}

// 사용
const store = createTimeTravelStore(todosReducer);
store.dispatch(addTodo('우유 사기'));
store.dispatch(addTodo('빵 사기'));
store.dispatch(toggleTodo('id-1'));

console.table(store.getHistory().map(h => h.action));
// type        | payload
// ADD_TODO    | { id: 'id-1', text: '우유 사기' }
// ADD_TODO    | { id: 'id-2', text: '빵 사기' }
// TOGGLE_TODO | { id: 'id-1' }

store.undo();  // 빵만 추가된 상태로 복원
store.undo();  // 빈 상태로
store.redo();  // 우유 추가된 상태
```

이 30줄짜리 구현이 **Redux DevTools의 시간 여행 기능과 본질적으로 동일**합니다. 가능한 이유: reducer가 순수하기 때문에 action 시퀀스만으로 어떤 시점이든 재구성 가능.

### 실험 2: mutation을 일부러 일으켜 본다

```typescript
const store = createStore(todosReducer);
store.dispatch({ type: 'ADD_TODO', payload: { id: 1, text: 'a', done: false } });

const state1 = store.getState();
console.log('state1:', state1);  // [{ id: 1, text: 'a', done: false }]

// 외부에서 mutate
state1[0].done = true;

store.dispatch({ type: 'NOOP' });
const state2 = store.getState();
console.log('state2:', state2);  // [{ id: 1, text: 'a', done: true }] ← 새 객체인가?

console.log('동일한 참조?', state1 === state2);  // true ← 같은 참조
console.log('done 값:', state2[0].done);          // true ← mutation이 그대로 반영됨
```

리액트 컴포넌트가 `useSelector(s => s.todos)`로 구독 중이라면 — **리렌더가 안 일어납니다**. 참조가 같기 때문. UI는 done=false인 채로 stale.

### 실험 3: React DevTools Profiler로 단일/분할 selector 비교

```tsx
// SingleSelector: 전체 state를 가져옴
function TodoCounter_Bad() {
  const state = useSelector((s: RootState) => s);
  // state.user가 바뀌어도 이 컴포넌트가 리렌더됨
  return <div>{state.todos.length}</div>;
}

// SplitSelector: 필요한 슬라이스만
function TodoCounter_Good() {
  const count = useSelector((s: RootState) => s.todos.length);
  // s.todos.length가 바뀔 때만 리렌더
  return <div>{count}</div>;
}
```

Profiler에서 user 정보를 변경해보면 — `TodoCounter_Bad`는 리렌더, `TodoCounter_Good`은 리렌더 안 함. (자세한 selector 동작은 4번 문서에서.)

---

## 📊 리렌더·번들 비교

| 항목 | 직접 mutation | 불변 업데이트 |
|---|---|---|
| 변경 감지 방식 | 깊은 비교 (느림) 또는 명시적 dirty flag | 얕은 비교 `===` (즉시) |
| 5단계 깊이 객체 업데이트 비용 | O(1) — 한 필드 대입 | O(depth) — 경로 복사 |
| 변경 감지 비용 | O(전체 트리 크기) | O(1) 참조 비교 |
| 시간 여행 가능 | ❌ 이전 상태 손실 | ✅ 모든 스냅샷 보존 |
| 메모리 | 적음 | structural sharing으로 비교적 효율 |

**실측 (10,000개 todos 배열에 1개 추가)**:
- mutation: 0.001ms (push)
- spread `[...arr, newTodo]`: ~0.5ms (배열 전체 복사)
- 비용은 있지만, 그 대신 변경 감지가 `===` 한 번으로 끝남

---

## 🤔 트레이드오프

### ✅ Redux 코어의 장점

- **예측 가능성**: 같은 action 시퀀스 → 같은 상태 (수학적 보장)
- **시간 여행/replay**: DevTools, 버그 재현
- **SSR**: 단일 트리 직렬화/복원
- **테스트 용이**: 순수 함수
- **변경 감지 비용**: `===` 한 번
- **영속화**: `JSON.stringify(state)` 한 줄

### ❌ 비용

- **보일러플레이트**: action types, creators, reducers, 모든 레이어
- **불변 업데이트의 verbosity**: 깊은 객체일수록 spread 지옥
- **러닝커브**: 순수성/불변성 개념을 이해해야 함
- **작은 앱에 과함**

(이 비용을 줄이는 RTK 이야기는 5번 문서에서.)

---

## 📌 핵심 정리

```
Redux 3원칙
─────────────────────────────────────────────────────
1. Single source of truth     — 앱 전체가 하나의 store 트리
2. State is read-only         — 변경은 action을 통해서만
3. Changes are pure functions — reducer는 (state, action) => newState

createStore 내부
─────────────────────────────────────────────────────
let currentState, currentListeners, isDispatching;
getState()   → currentState 반환
dispatch(a)  → currentState = reducer(currentState, a) → listeners 호출
subscribe(l) → listeners 추가, unsubscribe 함수 반환

combineReducers
─────────────────────────────────────────────────────
각 key에 reducer 매핑 → 각 슬라이스 독립 갱신
모두 동일 참조면 기존 state 반환 (최적화)

순수성이 가능하게 만든 것
─────────────────────────────────────────────────────
- 시간 여행 디버깅
- Hot reload + state 보존
- SSR + hydration
- Action replay
- 단위 테스트
```

---

## 🤔 생각해볼 문제

**Q1.** `Math.random()`을 reducer 안에서 호출하면 정확히 어떤 기능이 깨질까? 시간 여행 디버깅 관점에서 설명해보자.

**Q2.** `combineReducers`는 모든 슬라이스 reducer를 매 action마다 호출한다. 1000개의 슬라이스가 있다면 성능 문제가 되지 않을까? 왜 Redux는 이 설계를 채택했을까?

**Q3.** 불변 업데이트는 메모리를 더 많이 쓴다. 그럼에도 채택된 본질적 이유는 단순히 "안전성"이 아니라 무엇인가?

> 💡 **해설**
>
> **Q1.** Action log를 처음부터 재실행해서 현재 상태를 재구성하려고 할 때, `Math.random()`이 매번 다른 값을 반환하므로 **같은 action으로도 다른 상태**가 만들어집니다. 예: `ADD_TODO` action이 reducer 안에서 random id를 생성하면, replay 시 ID가 달라져서 이후 `TOGGLE_TODO` action이 어느 todo를 찾지 못하게 됨. 결국 DevTools의 "Skip" 기능, undo/redo, 버그 재현이 모두 신뢰성을 잃습니다. 그래서 비결정성은 action creator나 미들웨어로 밀어내고, reducer는 action.payload에 이미 들어있는 값만 사용해야 합니다.
>
> **Q2.** 실측상 1000개 reducer라도 각 reducer가 단순 switch + default 반환이면 마이크로초 단위로 끝납니다 (대부분이 `default: return state`). 더 중요한 이유는 **단순성**입니다. "어느 reducer가 이 action에 관심 있는지" 라우팅 메커니즘을 만들면 (a) 어디서 처리되는지 찾기 어려워지고 (b) 여러 슬라이스가 같은 action에 반응하는 패턴(cross-cutting)을 막아버립니다. 모든 reducer가 모든 action을 보는 게 단순하고, 자기 관심사가 아니면 그냥 default로 state 반환. 성능 문제는 reducer 내부 로직(예: 큰 배열 정렬)이지 reducer 개수가 아닙니다.
>
> **Q3.** 본질적 이유는 **"변경 감지"의 비용을 O(트리 크기)에서 O(1)로 떨어뜨리기 위함**입니다. 가변 상태로는 "뭐가 바뀌었는지" 알려면 트리 전체를 비교하거나(deep equal), 모든 setter를 가로채야 합니다(observer 패턴). 불변이면 그저 `prev === next`. React의 `useSelector`, `React.memo`, `useMemo` 등 모든 메모이제이션이 이 등호 비교를 전제로 동작합니다. 즉 불변성은 "안전"이 아니라 **참조 동일성을 의미 있게 만들기 위한 약속**입니다.

---

<div align="center">

**[⬅️ 이전: Flux 아키텍처](./01-flux-architecture.md)** | **[🏠 홈으로](../README.md)** | **[다음: 미들웨어 — dispatch 파이프라인 ➡️](./03-middleware-pipeline.md)**

</div>
