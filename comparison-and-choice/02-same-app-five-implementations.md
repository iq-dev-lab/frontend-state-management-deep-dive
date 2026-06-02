# 같은 앱 다섯 구현 — Redux · Zustand · Jotai · Valtio · Signal

---

## 🎯 핵심 질문

1. 동일한 "Todo + 카운터 + 필터" 앱을 5가지 패러다임으로 구현하면 코드는 어떻게 달라지는가?
2. store/atom 정의 라인 수, 액션 코드 라인 수, 컴포넌트 코드 라인 수는 정량적으로 얼마나 차이나는가?
3. 같은 액션(`addTodo`, `toggleTodo`, `setFilter`)을 표현하는 문법이 패러다임을 어떻게 드러내는가?
4. "보일러플레이트가 적다"는 칭찬은 어떤 트레이드오프와 함께 오는가?
5. 다섯 구현 중 어떤 것이 "1000개 항목에서 1개만 바꿀 때" 가장 적게 리렌더되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 패러다임 비교를 *추상적인 표*만으로는 체감할 수 없다

01 문서의 표는 "추적 단위", "리렌더 정밀도" 같은 추상 개념을 비교한다. 하지만 실제로 코드를 짜보지 않으면:

- 어떤 라이브러리가 "내 손에 잘 맞는지"
- 팀원에게 가르치기 쉬운지
- 디버깅이 직관적인지

알 수 없다. 이 문서는 **동일한 도메인의 동일한 기능**을 다섯 가지로 구현하여, 코드 그 자체를 비교한다.

### 공통 도메인 — Todo 앱 스펙

```typescript
type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

interface AppState {
  todos: Todo[];
  filter: Filter;
  counter: number; // 사이드 카운터(전역 클릭 수 등)
}

// 액션: addTodo, toggleTodo, removeTodo, setFilter, incrementCounter
// 파생 값: visibleTodos (필터 적용), activeCount, completedCount
```

5가지 구현을 모두 이 동일한 스펙으로 작성한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "이 라이브러리는 짧으니까 좋다"

```typescript
// ❌ 단순 라인 수로 우열을 판단
// Valtio:  state.todos.push({ id, text, done: false })  // 1줄
// Redux:   dispatch(todosSlice.actions.addTodo({ id, text }))  // 1줄
// → 호출부 라인 수가 비슷해도, store 정의·미들웨어·DevTools 설정의 *총합*은 다르다.

// ❌ "Jotai atom 1줄이니까 무조건 Jotai" 
// → atom이 50개로 늘어나면 의존성 그래프 파악이 어려워진다.
// → 라인 수는 *작은 앱*에서만 의미 있는 지표.
```

진짜 비교는 다음을 포함해야 한다:
1. store 정의의 *총* 라인 수
2. 액션을 수행하는 코드의 *모양* (명령형/선언형)
3. 컴포넌트가 상태를 읽는 *결합도*
4. 파생 값(derived) 표현의 자연스러움

---

## ✨ 올바른 이해와 사용

### After: 같은 스펙을 5가지로 구현한다

아래 다섯 구현은 모두 동일하게 동작한다. 보조 코드(컴포넌트, 타입)는 공통화하고, **상태 관리에 관련된 부분만** 보여준다.

---

## 🔬 내부 동작 원리

### 1. Redux Toolkit 구현

**store/todosSlice.ts** (slice 정의 — 35줄)

```typescript
import { createSlice, PayloadAction, configureStore } from '@reduxjs/toolkit';
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';

type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

interface State {
  todos: Todo[];
  filter: Filter;
  counter: number;
}

const initialState: State = { todos: [], filter: 'all', counter: 0 };

const slice = createSlice({
  name: 'app',
  initialState,
  reducers: {
    addTodo: (s, a: PayloadAction<string>) => {
      s.todos.push({ id: crypto.randomUUID(), text: a.payload, done: false });
    },
    toggleTodo: (s, a: PayloadAction<string>) => {
      const t = s.todos.find(t => t.id === a.payload);
      if (t) t.done = !t.done;
    },
    removeTodo: (s, a: PayloadAction<string>) => {
      s.todos = s.todos.filter(t => t.id !== a.payload);
    },
    setFilter: (s, a: PayloadAction<Filter>) => { s.filter = a.payload; },
    incrementCounter: (s) => { s.counter += 1; },
  },
});

export const { addTodo, toggleTodo, removeTodo, setFilter, incrementCounter } = slice.actions;
export const store = configureStore({ reducer: slice.reducer });

export type RootState = ReturnType<typeof store.getState>;
export const useAppDispatch = () => useDispatch<typeof store.dispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;

// 파생 selector
export const selectVisibleTodos = (s: RootState) => {
  if (s.filter === 'active') return s.todos.filter(t => !t.done);
  if (s.filter === 'completed') return s.todos.filter(t => t.done);
  return s.todos;
};
```

**컴포넌트** (TodoList 발췌)

```typescript
function TodoList() {
  const todos = useAppSelector(selectVisibleTodos);
  const dispatch = useAppDispatch();
  return (
    <ul>
      {todos.map(t => (
        <li key={t.id} onClick={() => dispatch(toggleTodo(t.id))}>
          {t.done ? '✓' : '○'} {t.text}
        </li>
      ))}
    </ul>
  );
}

function CounterButton() {
  const counter = useAppSelector(s => s.counter);
  const dispatch = useAppDispatch();
  return <button onClick={() => dispatch(incrementCounter())}>Count: {counter}</button>;
}
```

> ⚠️ **selectVisibleTodos는 매번 새 배열 반환** → reselect로 메모이즈 필요. 1000개 todos에서 의미 있다.

---

### 2. Zustand 구현

**store/useStore.ts** (15줄)

```typescript
import { create } from 'zustand';

type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

interface Store {
  todos: Todo[];
  filter: Filter;
  counter: number;
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  removeTodo: (id: string) => void;
  setFilter: (f: Filter) => void;
  incrementCounter: () => void;
}

export const useStore = create<Store>((set) => ({
  todos: [],
  filter: 'all',
  counter: 0,
  addTodo: (text) => set((s) => ({
    todos: [...s.todos, { id: crypto.randomUUID(), text, done: false }],
  })),
  toggleTodo: (id) => set((s) => ({
    todos: s.todos.map(t => t.id === id ? { ...t, done: !t.done } : t),
  })),
  removeTodo: (id) => set((s) => ({ todos: s.todos.filter(t => t.id !== id) })),
  setFilter: (filter) => set({ filter }),
  incrementCounter: () => set((s) => ({ counter: s.counter + 1 })),
}));
```

**컴포넌트**

```typescript
function TodoList() {
  const filter = useStore(s => s.filter);
  const todos = useStore(s => s.todos);
  const toggleTodo = useStore(s => s.toggleTodo);

  const visible = filter === 'all'
    ? todos
    : todos.filter(t => filter === 'active' ? !t.done : t.done);

  return (
    <ul>
      {visible.map(t => (
        <li key={t.id} onClick={() => toggleTodo(t.id)}>
          {t.done ? '✓' : '○'} {t.text}
        </li>
      ))}
    </ul>
  );
}

function CounterButton() {
  const counter = useStore(s => s.counter);
  const inc = useStore(s => s.incrementCounter);
  return <button onClick={inc}>Count: {counter}</button>;
}
```

> ⚠️ `useStore(s => s.todos)` — todos 배열이 갱신되면 TodoList 리렌더. counter만 바뀌어도 TodoList는 리렌더 안 됨(selector 분리 덕분).

---

### 3. Jotai 구현

**atoms.ts** (20줄)

```typescript
import { atom, useAtom, useAtomValue, useSetAtom } from 'jotai';

type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

export const todosAtom = atom<Todo[]>([]);
export const filterAtom = atom<Filter>('all');
export const counterAtom = atom(0);

// 파생 atom
export const visibleTodosAtom = atom((get) => {
  const todos = get(todosAtom);
  const filter = get(filterAtom);
  if (filter === 'active') return todos.filter(t => !t.done);
  if (filter === 'completed') return todos.filter(t => t.done);
  return todos;
});

// 쓰기 전용 atom (액션처럼 사용)
export const addTodoAtom = atom(null, (get, set, text: string) => {
  set(todosAtom, [...get(todosAtom), { id: crypto.randomUUID(), text, done: false }]);
});

export const toggleTodoAtom = atom(null, (get, set, id: string) => {
  set(todosAtom, get(todosAtom).map(t => t.id === id ? { ...t, done: !t.done } : t));
});

export const incrementCounterAtom = atom(null, (get, set) => {
  set(counterAtom, get(counterAtom) + 1);
});
```

**컴포넌트**

```typescript
function TodoList() {
  const todos = useAtomValue(visibleTodosAtom);
  const toggle = useSetAtom(toggleTodoAtom);
  return (
    <ul>
      {todos.map(t => (
        <li key={t.id} onClick={() => toggle(t.id)}>
          {t.done ? '✓' : '○'} {t.text}
        </li>
      ))}
    </ul>
  );
}

function CounterButton() {
  const [counter, setCounter] = useAtom(counterAtom);
  const inc = useSetAtom(incrementCounterAtom);
  return <button onClick={inc}>Count: {counter}</button>;
}
```

> ⚠️ TodoList는 `counterAtom`을 *읽지 않으므로* counter 변경 시 리렌더되지 않음 — **자동**. atom 분해의 보상.

---

### 4. Valtio 구현

**store.ts** (15줄)

```typescript
import { proxy, useSnapshot } from 'valtio';

type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

export const state = proxy<{ todos: Todo[]; filter: Filter; counter: number }>({
  todos: [],
  filter: 'all',
  counter: 0,
});

export const actions = {
  addTodo: (text: string) => {
    state.todos.push({ id: crypto.randomUUID(), text, done: false });
  },
  toggleTodo: (id: string) => {
    const t = state.todos.find(t => t.id === id);
    if (t) t.done = !t.done;
  },
  removeTodo: (id: string) => {
    state.todos = state.todos.filter(t => t.id !== id);
  },
  setFilter: (f: Filter) => { state.filter = f; },
  incrementCounter: () => { state.counter += 1; },
};
```

**컴포넌트**

```typescript
function TodoList() {
  const snap = useSnapshot(state);
  const visible = snap.filter === 'all'
    ? snap.todos
    : snap.todos.filter(t => snap.filter === 'active' ? !t.done : t.done);
  return (
    <ul>
      {visible.map(t => (
        <li key={t.id} onClick={() => actions.toggleTodo(t.id)}>
          {t.done ? '✓' : '○'} {t.text}
        </li>
      ))}
    </ul>
  );
}

function CounterButton() {
  const snap = useSnapshot(state);
  return <button onClick={actions.incrementCounter}>Count: {snap.counter}</button>;
}
```

> ⚠️ 액션 코드의 **자연스러움** — `state.todos.push(...)`처럼 직접 변형. Valtio가 내부에서 proxy 추적으로 통지. 단, `snap.todos`를 읽기 때문에 TodoList는 todos 변경 시 리렌더(자동).

---

### 5. Signal (Preact Signals + React) 구현

**signals.ts** (20줄)

```typescript
import { signal, computed } from '@preact/signals-react';

type Todo = { id: string; text: string; done: boolean };
type Filter = 'all' | 'active' | 'completed';

export const todos = signal<Todo[]>([]);
export const filter = signal<Filter>('all');
export const counter = signal(0);

export const visibleTodos = computed(() => {
  if (filter.value === 'active') return todos.value.filter(t => !t.done);
  if (filter.value === 'completed') return todos.value.filter(t => t.done);
  return todos.value;
});

export function addTodo(text: string) {
  todos.value = [...todos.value, { id: crypto.randomUUID(), text, done: false }];
}
export function toggleTodo(id: string) {
  todos.value = todos.value.map(t => t.id === id ? { ...t, done: !t.done } : t);
}
export function setFilter(f: Filter) { filter.value = f; }
export function incrementCounter() { counter.value += 1; }
```

**컴포넌트**

```typescript
function TodoList() {
  // visibleTodos.value를 읽었으므로 visibleTodos 변경 시만 리렌더
  return (
    <ul>
      {visibleTodos.value.map(t => (
        <li key={t.id} onClick={() => toggleTodo(t.id)}>
          {t.done ? '✓' : '○'} {t.text}
        </li>
      ))}
    </ul>
  );
}

function CounterButton() {
  // counter.value만 읽음 → todos 변경에 영향 없음
  return <button onClick={incrementCounter}>Count: {counter.value}</button>;
}
```

> ⚠️ 컴포넌트가 hook을 사용하지 않는다 — `signal.value`를 읽는 것 자체가 구독. Signal 패러다임의 가장 큰 코드 변화.

---

## 💻 실전 실험

### 실험 1: 같은 기능, 다른 라인 수

위 다섯 구현의 **상태 관리 코드 총합**:

| 라이브러리 | store/atoms | 컴포넌트 읽기 라인 | 액션 호출 형태 | 총합 |
|---|---|---|---|---|
| Redux Toolkit | 35줄 (slice + selector + store + types) | `useAppSelector(selectFn)` 2줄 | `dispatch(addTodo(text))` | **~50줄** |
| Zustand | 15줄 (create + 액션 5개) | `useStore(s => ...)` selector 2줄 | `store.addTodo(text)` | **~25줄** |
| Jotai | 20줄 (atom 3 + derived 1 + writable 3) | `useAtomValue(a)` 1줄 | `setAtom(text)` | **~30줄** |
| Valtio | 15줄 (proxy + actions 객체) | `useSnapshot(state)` 1줄 | `actions.addTodo(text)` 또는 `state.x = y` | **~25줄** |
| Signal | 20줄 (signal 3 + computed 1 + 함수 5) | `signal.value` 직접 | 함수 호출 | **~28줄** |

### 실험 2: "filter만 바꿀 때" 리렌더 영향 비교

`setFilter('active')` 실행 시 각 구현에서 리렌더되는 컴포넌트(TodoList, CounterButton):

| 라이브러리 | TodoList | CounterButton | 비고 |
|---|---|---|---|
| Redux Toolkit | ✅ 리렌더 | ❌ 안 함 (selector 분리) | selectVisibleTodos 변경 |
| Zustand | ✅ 리렌더 | ❌ 안 함 | `s => s.filter` selector |
| Jotai | ✅ 리렌더 | ❌ 안 함 | visibleTodosAtom 변경 |
| Valtio | ✅ 리렌더 | ❌ 안 함 | snap.filter 읽음 |
| Signal | ✅ 리렌더 | ❌ 안 함 | visibleTodos.value 읽음 |

**결과**: 다섯 모두 정상적으로 정밀한 리렌더 수행. 차이는 **그것을 달성하기까지 개발자가 신경 쓸 양**에 있다.

### 실험 3: 액션의 *문법*이 드러내는 패러다임

| 라이브러리 | "todo 텍스트 수정" 액션 |
|---|---|
| Redux | `dispatch(editTodo({ id, text }))` (slice에 editTodo 추가) |
| Zustand | `useStore.getState().editTodo(id, text)` (store에 editTodo 추가) |
| Jotai | `setEditTodo({ id, text })` (writable atom 추가) |
| Valtio | `state.todos.find(t => t.id === id)!.text = text` (직접 변형) |
| Signal | `todos.value = todos.value.map(t => t.id === id ? { ...t, text } : t)` |

Valtio의 직접 변형은 가장 직관적이지만, "어디서 무엇이 바뀌었는지" 추적은 가장 어렵다. Redux는 가장 명시적이지만 변경 지점이 항상 slice에 모인다.

---

## 📊 리렌더·번들 비교

### 종합 비교 표

| 항목 | Redux Toolkit | Zustand | Jotai | Valtio | Signal |
|---|---|---|---|---|---|
| **상태 코드 라인** | ~50 | ~25 | ~30 | ~25 | ~28 |
| **번들 (gzip)** | ~13 KB | ~1.1 KB | ~3.5 KB | ~3.5 KB | ~4 KB |
| **filter 변경 시 리렌더** | TodoList만 | TodoList만 | TodoList만 | TodoList만 | TodoList만 |
| **1000 todos 중 1개 toggle** | TodoList 전체 리렌더 + 각 li 메모이즈 필요 | 동일 | 동일 (atomFamily로 li별 atom 분해 가능) | 자동으로 변경된 li만(deep proxy) | computed가 새 배열 → TodoList 리렌더 |
| **파생 값 표현** | reselect (외부 라이브러리) | selector 함수 (수동 메모) | derived atom (자동) | derive util (자동) | computed (자동) |
| **DevTools** | 시간여행 | redux-devtools 연결 | atom devtools | redux-devtools 연결 | 빈약 |

### "1000 todos에서 한 항목 toggle" — 진짜 차이는 여기서

| 라이브러리 | 기본 동작 | 정밀화 방법 |
|---|---|---|
| Redux | TodoList 전체 + 모든 li 재계산 | li 컴포넌트 memo + 개별 selector |
| Zustand | TodoList 전체 + 모든 li 재계산 | li 컴포넌트 memo + 개별 selector |
| Jotai | TodoList + 변경된 atom 구독자만 | `atomFamily`로 todo별 atom |
| Valtio | **변경된 todo의 li만 리렌더** | 자동 (proxy-compare) |
| Signal | 변경된 signal을 읽은 컴포넌트만 | 자동 (li별 signal 사용 시) |

Valtio/Signal의 진가는 **자동 정밀화**에 있다. Redux/Zustand는 수동 최적화 필요.

---

## 🤔 트레이드오프

- **Redux**: 가장 명시적·추적 가능 ↔ 가장 많은 코드
- **Zustand**: 가장 작은 번들 ↔ 대규모 팀의 컨벤션 강제 약함
- **Jotai**: 자동 의존성 그래프 ↔ atom이 많아지면 그래프 파악 어려움
- **Valtio**: 가장 자연스러운 변형 문법 ↔ "어디서 누가 바꿨는지" 추적 어려움
- **Signal**: 컴포넌트 코드가 가장 간결 ↔ React Hooks 멘탈모델과 분리

---

## 📌 핵심 정리

1. **같은 스펙도 패러다임에 따라 코드 모양이 근본적으로 다르다** — Redux는 명령형 action, Valtio는 직접 변형, Signal은 .value 접근.
2. **store 정의 라인 수**: Redux(50) > Jotai(30) ≈ Signal(28) > Zustand·Valtio(25).
3. **filter 변경 같은 일반적 액션의 리렌더 정밀도는 다섯 모두 OK** — 차이는 *그것을 만드는 노력*.
4. **1000 항목 중 1개 변경**처럼 진짜 큰 리스트에서 **Valtio/Signal의 자동 정밀화**가 빛난다.
5. **선택은 라인 수가 아니라 팀 컨벤션·디버깅 도구·기존 코드베이스 결과로**.

---

## 🤔 생각해볼 문제

**Q1.** Valtio 구현에서 `state.todos.find(t => t.id === id)!.text = text` 처럼 직접 변형하는 코드는 우아하지만, 같은 동작을 Redux로 짤 때 강제되는 "action 생성"이 만들어내는 부가 가치는 무엇인가?

**Q2.** Jotai의 atom 분해를 극단으로 가져가서 todo 1개당 atom을 두면(`atomFamily`), 1000개 todos는 1000개 atom이 된다. 이때 (a) 리렌더는 가장 정밀해지지만 (b) 어떤 비용이 발생하는가?

**Q3.** Signal 구현은 `useState`를 전혀 쓰지 않는다. 이 앱을 RSC(React Server Components) 환경에서 동작시키려면 어떤 부분이 가장 큰 마찰을 일으킬까?

> 💡 **해설**
>
> **Q1.** Redux의 action 객체는 (a) 시간여행 디버깅의 단위, (b) 로깅/분석의 단위, (c) 미들웨어(saga, listener)가 가로채는 단위가 된다. Valtio의 직접 변형은 "누가 언제 무엇을 바꿨는가"를 코드로 표현하지 않는다 — 그래서 큰 팀에서는 "변경 지점 검색"이 어려워진다. action은 단순한 boilerplate가 아니라 **변경의 명세서**다.
>
> **Q2.** atomFamily로 todo별 atom을 만들면 (a) 1000개의 Map 엔트리가 메모리에 상주, (b) atom 생성/조회 오버헤드, (c) 의존성 그래프 시각화가 사실상 불가능해진다. 또한 list-level 작업(예: 모두 선택 해제)은 1000번의 set 호출이 필요해서 오히려 느려질 수 있다. atom 분해는 "사용 패턴이 cell 단위일 때"만 정당화된다.
>
> **Q3.** Signal 라이브러리(@preact/signals-react 등)는 클라이언트 런타임이 필요하다 — `signal.value` 접근의 추적은 브라우저에서만 동작한다. RSC는 서버에서 props를 직렬화해 보내는 모델이므로 signal은 직렬화 불가. 결과적으로 모든 signal 사용 컴포넌트는 `"use client"`가 되어야 하며, RSC의 zero-bundle 장점이 소실된다. Signal은 SPA/Solid에는 적합하지만 RSC와는 멘탈모델이 충돌한다.

---

<div align="center">

**[⬅️ 이전: 패러다임 종합 비교](./01-paradigm-comparison.md)** | **[🏠 홈으로](../README.md)** | **[다음: 리렌더 정밀도 측정 ➡️](./03-rerender-precision-measurement.md)**

</div>
