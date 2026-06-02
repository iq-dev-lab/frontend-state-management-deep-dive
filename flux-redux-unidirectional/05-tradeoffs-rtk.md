# 트레이드오프 — 보일러플레이트 vs 예측가능성, 그리고 RTK가 줄인 것

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Redux는 보일러플레이트가 많다"는 비판은 정확히 *무엇* 때문이며, 그 비용으로 얻는 *예측가능성*이란 구체적으로 무엇인가?
- Redux Toolkit(RTK)의 `createSlice` / `createAsyncThunk` / `createEntityAdapter`는 각각 어떤 보일러플레이트를 *어떻게* 줄이는가?
- RTK가 Immer를 내장한 결과 reducer 작성 방식이 어떻게 변했고, 이 "가변처럼 보이는 코드"가 안전한 이유는?
- Redux가 *과한 도구*인 시점은 언제이며, Zustand로 대체했을 때 무엇을 잃고 무엇을 얻는가?
- 팀 규모·코드베이스 크기·도메인 복잡도 중 어떤 축이 Redux 선택의 결정적 기준인가?

---

## 🔍 왜 이게 존재하는가

### 문제: Redux의 "정직한 비용"

Redux는 4가지를 강제합니다.

```typescript
// 1. action type 상수
const ADD_TODO = 'todos/addTodo';

// 2. action creator
const addTodo = (text: string) => ({ type: ADD_TODO, payload: { text } });

// 3. reducer (불변 업데이트)
function todosReducer(state = [], action) {
  switch (action.type) {
    case ADD_TODO:
      return [...state, { id: nanoid(), text: action.payload.text, done: false }];
    default:
      return state;
  }
}

// 4. selector
const selectTodos = (s: RootState) => s.todos;
```

"1개 기능 추가 = 4곳 수정"이라는 비용이 발생합니다. CRUD 5개 엔티티 × 4종 액션 = 20개 reducer case + 20개 action creator + 20개 type 상수. 코드는 늘어나고, 새 팀원이 익히기 무겁고, 작은 기능 추가에도 큰 PR이 됩니다.

그러나 이 비용은 **공짜가 아닙니다 — 다음을 얻습니다**:

```
✅ 명시적 추적 — "이 상태가 어디서 바뀌는가?"가 grep으로 답이 나옴
✅ 시간 여행 디버깅 — action 로그가 곧 변경 이력
✅ 직렬화 가능 — 액션과 상태가 모두 JSON 가능 → DevTools, 테스트 fixture
✅ 미들웨어 훅 — 로깅·분석·낙관적 업데이트가 한 곳에서
✅ 팀 협업 — 액션 타입이 곧 도메인 어휘 (변경 계약)
```

RTK는 **"보일러플레이트는 줄이되 예측가능성은 잃지 말자"**는 목표로 등장한 공식 권장 패턴입니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 작은 앱에 풀세팅 Redux

```typescript
// ❌ 5개 컴포넌트 짜리 앱에 이 모든 보일러플레이트
// types.ts (50줄)
// actions.ts (80줄)
// reducers.ts (200줄)
// store.ts (30줄)
// selectors.ts (40줄)
// Provider 래핑 + redux-thunk + redux-logger 설정 (50줄)
// → 비즈니스 로직보다 인프라가 많음
```

작은 앱에서 Redux는 **신호 대비 잡음**이 큽니다. `useState` + props로 충분한 경우가 대부분이고, 전역이 필요해도 Zustand 정도면 됩니다.

### Before 2: "Redux는 비동기를 못 한다고 들었어요"

```typescript
// ❌ 컴포넌트에서 fetch + dispatch 수동 처리
function UserPage({ id }) {
  const dispatch = useDispatch();
  useEffect(() => {
    dispatch({ type: 'user/loading' });
    fetch(`/api/users/${id}`)
      .then(r => r.json())
      .then(user => dispatch({ type: 'user/loaded', payload: user }))
      .catch(err => dispatch({ type: 'user/error', payload: err.message }));
  }, [id]);
  // ...
}
// → 모든 컴포넌트가 같은 패턴 반복
// → 취소·중복 요청 제거·재시도 없음
// → loading/error 상태를 모든 reducer에 직접 추가
```

비동기는 Redux의 약점이 아니라 **미들웨어로 해결할 영역**입니다. RTK Query 또는 React Query가 더 적합한 영역이라는 점도 별개로 기억해야 합니다.

### Before 3: "이건 RTK 같은 거 안 쓰고 정통 Redux로 짜는 게 정석이죠"

```typescript
// ❌ 2024년에 createStore + combineReducers + 직접 미들웨어 적용
import { createStore, applyMiddleware, combineReducers, compose } from 'redux';
import thunk from 'redux-thunk';
// (RTK가 등장한 2019년 이후 권장 패턴이 명확히 바뀜)
```

Redux 공식 문서는 **"new Redux apps should use Redux Toolkit"** 을 명시합니다. "정통"이라는 인식은 옛 베스트프랙티스의 잔재이며, RTK가 정통 Redux의 *현재 형태*입니다.

---

## ✨ 올바른 이해와 사용

### After 1: createSlice — 4개를 1개로 합치기

```typescript
import { createSlice, PayloadAction, nanoid } from '@reduxjs/toolkit';

interface Todo { id: string; text: string; done: boolean; }

const todosSlice = createSlice({
  name: 'todos',
  initialState: [] as Todo[],
  reducers: {
    addTodo: {
      reducer(state, action: PayloadAction<Todo>) {
        state.push(action.payload);   // Immer 덕분에 가변처럼 작성 가능
      },
      prepare(text: string) {
        return { payload: { id: nanoid(), text, done: false } };
      },
    },
    toggleTodo(state, action: PayloadAction<string>) {
      const t = state.find(t => t.id === action.payload);
      if (t) t.done = !t.done;
    },
    removeTodo(state, action: PayloadAction<string>) {
      return state.filter(t => t.id !== action.payload);
    },
  },
});

export const { addTodo, toggleTodo, removeTodo } = todosSlice.actions;
export default todosSlice.reducer;
```

action type 상수, action creator, reducer가 **한 슬라이스 객체**에서 자동 생성됩니다. `todosSlice.actions.addTodo`는 `{ type: 'todos/addTodo', payload: ... }`을 만드는 함수이고, type은 `name`/`reducers` 키에서 자동 도출됩니다.

### After 2: createAsyncThunk — 비동기 패턴 표준화

```typescript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

export const fetchUser = createAsyncThunk(
  'user/fetch',
  async (id: string, { signal, rejectWithValue }) => {
    const res = await fetch(`/api/users/${id}`, { signal });
    if (!res.ok) return rejectWithValue(await res.text());
    return res.json() as Promise<User>;
  }
);

const userSlice = createSlice({
  name: 'user',
  initialState: { data: null, status: 'idle', error: null } as UserState,
  reducers: {},
  extraReducers: builder => {
    builder
      .addCase(fetchUser.pending, s => { s.status = 'loading'; })
      .addCase(fetchUser.fulfilled, (s, a) => { s.status = 'ok'; s.data = a.payload; })
      .addCase(fetchUser.rejected, (s, a) => { s.status = 'error'; s.error = a.payload as string; });
  },
});
```

`pending` / `fulfilled` / `rejected` 3가지 action을 자동 생성하며, 취소(`signal`)와 에러 처리(`rejectWithValue`)가 표준화됩니다.

### After 3: createEntityAdapter — CRUD 보일러플레이트 제거

```typescript
import { createEntityAdapter, createSlice } from '@reduxjs/toolkit';

const todosAdapter = createEntityAdapter<Todo>({
  sortComparer: (a, b) => a.text.localeCompare(b.text),
});

const todosSlice = createSlice({
  name: 'todos',
  initialState: todosAdapter.getInitialState(),
  reducers: {
    todoAdded: todosAdapter.addOne,
    todoUpdated: todosAdapter.updateOne,
    todoRemoved: todosAdapter.removeOne,
    todosLoaded: todosAdapter.setAll,
  },
});

export const todoSelectors = todosAdapter.getSelectors(
  (s: RootState) => s.todos
);
// → selectAll, selectById, selectIds, selectEntities, selectTotal 자동 생성
```

정규화된 `{ ids: [], entities: {} }` 구조와 표준 selector를 한 번에 얻습니다. id로 O(1) 조회가 가능해지고, RTK Query가 같은 구조를 내부에서 사용합니다.

---

## 🔬 내부 동작 원리

### 1. createSlice — action type 자동 도출

```typescript
// RTK 내부 (단순화)
function createSlice({ name, initialState, reducers }) {
  const actionCreators = {};
  const caseReducers = {};

  for (const [key, reducer] of Object.entries(reducers)) {
    const type = `${name}/${key}`;   // ← "todos/addTodo" 자동 생성
    actionCreators[key] = (payload) => ({ type, payload });
    actionCreators[key].type = type;
    caseReducers[type] = reducer;
  }

  const sliceReducer = (state = initialState, action) => {
    const caseReducer = caseReducers[action.type];
    if (!caseReducer) return state;
    return produce(state, draft => caseReducer(draft, action));
    // ← Immer가 draft를 mutate해도 새 객체로 반환
  };

  return { name, reducer: sliceReducer, actions: actionCreators };
}
```

핵심 두 가지:
- **type 자동 생성**: `${name}/${reducerKey}`
- **Immer 자동 적용**: `produce`로 reducer 호출을 감싸 가변 구문을 불변 결과로 변환

### 2. Immer가 reducer에서 가변 구문을 허용하는 원리

Immer는 reducer에 넘어가는 state를 Proxy로 감쌉니다.

```typescript
// state.push(item) 호출 시:
// → Proxy.set 트랩이 발동
// → 원본은 건드리지 않고, "변경 기록"만 남김
// → produce가 끝나면 변경된 경로만 새 객체로 교체 (structural sharing)
// → 원본은 그대로, 새 state는 변경 경로만 새 참조
```

자세한 동작은 Ch4 `04-immer-structural-sharing.md` 참고. **중요한 결론**: RTK에서 `state.x = 1`처럼 보이는 코드는 실제로는 불변 업데이트이며, 외부에서 state를 직접 mutate한 경우와는 다릅니다.

### 3. configureStore — 합리적 기본값 묶음

```typescript
import { configureStore } from '@reduxjs/toolkit';
import todosReducer from './todosSlice';

export const store = configureStore({
  reducer: { todos: todosReducer },
  // 자동 포함:
  // - redux-thunk
  // - immutability check (개발 모드: state mutate 시 에러)
  // - serializable check (개발 모드: non-serializable payload 경고)
  // - Redux DevTools 연결
});
```

`createStore` + `applyMiddleware` + `compose` + DevTools 보일러플레이트가 한 줄로 압축됩니다. 개발 모드 안전장치(가변 변경 감지, 직렬화 검증)도 자동입니다.

### 4. RTK Query — 서버 상태까지 Redux로

```typescript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const api = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  tagTypes: ['Todo'],
  endpoints: build => ({
    getTodos: build.query<Todo[], void>({
      query: () => 'todos',
      providesTags: ['Todo'],
    }),
    addTodo: build.mutation<Todo, string>({
      query: text => ({ url: 'todos', method: 'POST', body: { text } }),
      invalidatesTags: ['Todo'],
    }),
  }),
});

export const { useGetTodosQuery, useAddTodoMutation } = api;
```

서버 상태(캐싱·무효화·중복 제거·재시도)를 Redux store에 통합. React Query와 비교는 Ch6 참고. **결정 포인트**: 이미 Redux를 쓰고 있으면 RTK Query, 그렇지 않다면 React Query가 더 가볍습니다.

### 5. Zustand로 대체 시 잃는 것 / 얻는 것

```typescript
import { create } from 'zustand';

interface TodoStore {
  todos: Todo[];
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
}

export const useTodos = create<TodoStore>((set) => ({
  todos: [],
  addTodo: (text) => set(s => ({
    todos: [...s.todos, { id: nanoid(), text, done: false }]
  })),
  toggleTodo: (id) => set(s => ({
    todos: s.todos.map(t => t.id === id ? { ...t, done: !t.done } : t)
  })),
}));

// 사용
function TodoList() {
  const todos = useTodos(s => s.todos);
  const toggle = useTodos(s => s.toggleTodo);
  // ...
}
```

| 비교 | Zustand | RTK |
|---|---|---|
| 보일러플레이트 | 매우 적음 | 적음 |
| action 추적 | 함수명만 (devtools 미들웨어 필요) | 자동 (`type`이 곧 이름) |
| 시간 여행 디버깅 | 제한적 | 완전 |
| 미들웨어 생태계 | 작음 | 큼 (saga, observable 등) |
| 학습 곡선 | 30분 | 1~2일 |
| 번들 크기 | ~1.2KB | ~10KB (+ react-redux ~7KB) |
| 팀 표준화 | 자유도 큼 (양날의 검) | 규약 강제 (양날의 검) |

---

## 💻 실전 실험

### 실험 1: 같은 슬라이스를 정통 Redux vs RTK로 작성하고 줄 수 비교

```typescript
// 정통 Redux: todos slice
// types.ts (8줄)
export const ADD = 'todos/add';
export const TOGGLE = 'todos/toggle';
export const REMOVE = 'todos/remove';
export interface AddAction { type: typeof ADD; payload: { id: string; text: string }; }
// ... 생략 (3개 액션 타입)

// actions.ts (15줄)
export const addTodo = (text: string): AddAction => ({
  type: ADD, payload: { id: nanoid(), text }
});
// ... 생략

// reducer.ts (30줄)
export function todosReducer(state: Todo[] = [], action: TodoAction): Todo[] {
  switch (action.type) {
    case ADD: return [...state, { ...action.payload, done: false }];
    case TOGGLE: return state.map(t =>
      t.id === action.payload ? { ...t, done: !t.done } : t);
    case REMOVE: return state.filter(t => t.id !== action.payload);
    default: return state;
  }
}
// 총 ~53줄

// RTK 동등 코드: 위 createSlice 예제 = ~25줄
// → 약 절반 감소. 같은 정밀도, 같은 추적 가능성, 같은 DevTools.
```

### 실험 2: Redux vs Zustand로 같은 카운터

```typescript
// Redux (RTK 기준)
const counterSlice = createSlice({
  name: 'counter',
  initialState: 0,
  reducers: {
    increment: state => state + 1,
    decrement: state => state - 1,
  },
});
const store = configureStore({ reducer: counterSlice.reducer });
// 사용:
const count = useSelector(s => s);
const dispatch = useDispatch();
dispatch(counterSlice.actions.increment());

// Zustand
const useCounter = create<{ count: number; inc: () => void; dec: () => void }>((set) => ({
  count: 0,
  inc: () => set(s => ({ count: s.count + 1 })),
  dec: () => set(s => ({ count: s.count - 1 })),
}));
// 사용:
const count = useCounter(s => s.count);
const inc = useCounter(s => s.inc);
inc();
```

`Provider` 래핑 없음, action 정의 없음. 5컴포넌트 짜리 카운터에 Redux는 과합니다.

### 실험 3: configureStore의 immutability check가 잡아주는 실수

```typescript
const slice = createSlice({
  name: 'bad',
  initialState: { items: [1, 2, 3] },
  reducers: {
    // ❌ 실수로 Immer 밖에서 mutate
    badMutation(state) {
      const arr = state.items;
      setTimeout(() => arr.push(99), 0);  // produce 종료 후 mutate
    },
  },
});

// 다음 dispatch 시 콘솔에 경고:
// "A non-serializable value was detected in the state, in the path: ..."
// "Mutation detected between dispatches"
```

개발 모드에서 RTK는 이런 실수를 잡아주지만, 정통 Redux는 그냥 silent하게 잘못된 동작을 합니다.

---

## 📊 리렌더·번들 비교

번들 크기 (gzip):

```
@reduxjs/toolkit      ~10KB
react-redux           ~7.6KB
─────────────────────────────
RTK 풀세팅            ~17.6KB

zustand               ~1.2KB
jotai                 ~3.7KB
valtio                ~3.2KB
```

코드 라인 수 (5개 CRUD 엔티티 × 4 액션 = 20개 작업, TypeScript):

```
정통 Redux + reselect  : ~700줄
RTK (createSlice + adapter): ~250줄
Zustand                    : ~150줄 (단, 액션 추적 약함)
```

리렌더는 같은 셀렉터 패턴을 쓰면 RTK·Redux·Zustand 모두 동등합니다 — 패러다임은 동일(명시적 디스패치 + 셀렉터 구독).

---

## 🤔 트레이드오프

```
RTK가 적합한 경우:
  ✅ 도메인이 풍부 (5+ 엔티티, CRUD 외 복잡한 워크플로)
  ✅ 팀 규모 4명 이상 (액션 type이 곧 협업 어휘)
  ✅ 시간 여행 디버깅·로깅·테스트 fixture 가치 큼
  ✅ 미들웨어 생태계 활용 (saga, observable, persistence)
  ✅ 서버 상태도 통합 관리 (RTK Query 함께)

Zustand가 적합한 경우:
  ✅ 작은~중간 앱 (전역 store 1~3개 정도)
  ✅ 빠른 프로토타이핑, 사이드 프로젝트
  ✅ 번들 크기 민감 (모바일 웹 등)
  ✅ 팀이 작고 자유도가 협업보다 중요
  ❌ 액션 추적이 함수명에만 의존 → 큰 코드베이스에서 grep 약함

useState + Context만으로 충분한 경우:
  ✅ 컴포넌트 5~10개의 작은 앱
  ✅ 전역 상태가 1~2개 (테마, 인증 토큰 등)
  ❌ 그 이상은 리렌더 폭발

Redux + 직접 비동기 처리 → 안티패턴:
  ✅ 서버 상태는 RTK Query / React Query / SWR로 분리
  ❌ store에 loading/error 직접 두지 말 것
```

---

## 📌 핵심 정리

```
정통 Redux의 비용
─────────────────────────────────────────────────────
- action type, action creator, reducer, selector 4곳 동기화
- 작은 변경에 큰 PR
- 새 팀원 진입 장벽

정통 Redux의 가치
─────────────────────────────────────────────────────
- 명시적 추적 (action type = 도메인 어휘)
- 시간 여행 디버깅, action 로그 = 변경 이력
- 직렬화 가능 → DevTools, 테스트, 영속화
- 미들웨어 훅으로 횡단 관심사 처리

RTK가 줄인 것 (가치는 유지)
─────────────────────────────────────────────────────
createSlice         action type/creator/reducer 일체화
Immer 내장          가변 구문으로 불변 업데이트 작성
createAsyncThunk    비동기 표준화 (pending/fulfilled/rejected)
createEntityAdapter CRUD + 정규화 + selector 자동 생성
configureStore      합리적 기본값 (thunk, devtools, 안전장치)
RTK Query           서버 상태까지 한 패키지로

선택 매트릭스
─────────────────────────────────────────────────────
작은 앱      : useState + Context
중간 앱      : Zustand (또는 Jotai)
큰 앱·팀     : RTK (+ RTK Query 또는 React Query)
실험·POC     : Zustand 또는 Valtio

피해야 할 조합
─────────────────────────────────────────────────────
- 5컴포넌트 앱에 RTK 풀세팅
- 큰 팀에 Zustand만 (추적 약함)
- 서버 데이터를 Redux에 수동 캐싱 (Ch6 참고)
- 2024년에 createStore + 직접 미들웨어 적용 (RTK 권장)
```

---

## 🤔 생각해볼 문제

**Q1.** `createSlice`에서 reducer가 `state.push(item)`처럼 가변 구문으로 보이는데, 이 reducer를 두 번 호출하면 *같은* state 인스턴스가 다시 mutate되는가? 외부에서 같은 state를 참조하던 코드는 어떻게 되는가?

**Q2.** RTK Query와 React Query 둘 다 서버 상태 관리를 한다. 이미 Redux 코드베이스가 있는 팀과 새 프로젝트를 시작하는 팀에서 각각 어느 쪽을 선택해야 하나? 무엇이 결정적인가?

**Q3.** "Zustand는 미들웨어 생태계가 작다"는 단점이 자주 언급된다. 하지만 React Query/SWR이 서버 상태를, 라우터가 URL 상태를 가져간 2024년 환경에서, *클라이언트 전역 상태에* 미들웨어가 정말 필요한 영역은 무엇인가?

> 💡 **해설**
>
> **Q1.** mutate되지 않는다. Immer의 `produce(state, draft => caseReducer(draft, action))`에서 draft는 원본 state의 Proxy이지 원본이 아니다. `state.push(item)`은 draft에 기록되고, produce는 변경된 부분만 새 객체로 교체한 새 state를 반환한다. 원본 state는 그대로이며, 외부 참조도 안전하다. 단, 두 번 호출 시 각각 *새* state가 반환되므로 두 번째 호출은 *첫 번째 결과*를 입력으로 받는다. RTK reducer가 `return`하지 않아도 되는 이유는 produce가 자동으로 새 객체를 반환하기 때문이다.
>
> **Q2.** 기존 Redux 코드베이스 → RTK Query. 이유: 같은 store, 같은 DevTools, 같은 셀렉터 패턴, 같은 미들웨어 파이프라인을 공유한다. action 디스패치를 통한 캐시 무효화가 자연스럽고, 기존 Redux 슬라이스와 cross-reference하기 쉽다. 새 프로젝트 → React Query가 일반적으로 우세하다. 이유: Redux를 도입하지 않아도 서버 상태를 처음부터 분리해 가져갈 수 있고, 번들이 가볍고, 학습 자료가 많다. 결정적인 기준은 **이미 Redux로 인한 인프라 비용(Provider, store 설정, 학습)을 지불했는가**다.
>
> **Q3.** 좁아진다. 2024년 환경에서 클라이언트 전역에 남는 것은 (1) 인증 상태, (2) 테마·언어, (3) UI 모달·토스트 큐, (4) 폼 상태(전역이 필요한 경우) 정도다. 이 영역에 필요한 미들웨어는 거의 없다 — 영속화는 `zustand/middleware/persist`가 제공하고, 로깅은 devtools 미들웨어로 충분하다. 진짜 미들웨어가 필요한 영역(낙관적 업데이트, 백그라운드 동기화, 캐시 무효화)은 이미 React Query/RTK Query가 가져간 상태다. 결국 "미들웨어 생태계가 작다"는 비판은 *서버 상태도 store에 다 넣던 시대*의 잔재로 봐도 좋다.

---

<div align="center">

**[⬅️ 이전: 셀렉터와 메모이제이션](./04-selectors-memoization.md)** | **[🏠 홈으로](../README.md)** | **[다음: Signal 모델 ➡️](../signal-fine-grained-reactivity/01-signal-model.md)**

</div>
