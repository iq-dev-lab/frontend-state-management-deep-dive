# 미들웨어 — dispatch 파이프라인

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `applyMiddleware`는 어떻게 `dispatch` 함수를 함수 합성으로 감싸는가? 그 시그니처 `store => next => action => ...`가 왜 그 모양인가?
- `redux-thunk`는 어떻게 단 14줄로 비동기를 처리하는가?
- `redux-saga`의 generator 기반 비동기 처리는 thunk와 무엇이 다른가? (취소, 동시성)
- 로깅/크래시 리포팅 미들웨어를 직접 작성한다면 어디에 코드를 끼워 넣어야 하는가?
- `compose` 함수와 currying은 미들웨어 합성에서 어떤 역할을 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 순수 reducer로는 부족한 것들

Redux의 reducer는 순수해야 합니다. 그런데 실제 앱에서 필요한 것들 — `fetch`, 타이머, 로깅, 분석, 에러 보고 — 은 전부 **부작용**입니다. 이걸 어디다 둘 것인가?

```typescript
// ❌ 컴포넌트에서 직접 처리: 로직 흩어짐, 재사용 불가
function TodoList() {
  const dispatch = useDispatch();

  useEffect(() => {
    dispatch({ type: 'TODOS_LOADING' });
    fetch('/api/todos')
      .then(r => r.json())
      .then(data => dispatch({ type: 'TODOS_LOADED', payload: data }))
      .catch(err => dispatch({ type: 'TODOS_FAILED', payload: err.message }));
  }, []);

  // ...
}
```

이 패턴이 50개 컴포넌트에 흩어지면 어떻게 될까? 매번 같은 try/catch, 같은 로딩 dispatch... 그리고 "모든 API 호출에 인증 헤더 추가"같은 횡단 관심사를 어디다 둘까?

### 해법: dispatch 파이프라인

`dispatch(action)`을 호출했을 때, **action이 reducer에 도달하기 전과 후에 임의의 코드를 끼워 넣을 수 있는 구조**가 필요합니다. 이게 **미들웨어**입니다.

```
dispatch(action)
    │
    ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────┐
│   logger    │─►│  thunk      │─►│  promise    │─►│ reducer │
│ (전/후 로그) │  │ (함수 처리)  │  │ (Promise 처리)│  │         │
└─────────────┘  └─────────────┘  └─────────────┘  └─────────┘
```

각 미들웨어는 다음 미들웨어로 action을 넘기거나, 중간에 가로채거나, 변형하거나, 새 action을 추가로 dispatch할 수 있습니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 비동기를 reducer에 넣음

```typescript
// ❌ reducer가 부수효과를 가짐
function todosReducer(state = [], action) {
  switch (action.type) {
    case 'FETCH_TODOS':
      fetch('/api/todos').then(/* ... */);  // ← 순수성 깨짐
      return { ...state, loading: true };
  }
}
```

### Before 2: 미들웨어 시그니처 오해

```typescript
// ❌ 시그니처를 잘못 이해
const myMiddleware = (action) => {  // 한 단계만
  console.log(action);
};
applyMiddleware(myMiddleware);  // 에러
```

### Before 3: `next`를 호출하지 않아 dispatch 파이프라인 끊음

```typescript
// ❌ next를 호출 안 함 → action이 reducer까지 도달 못함
const logger = store => next => action => {
  console.log('action:', action);
  // next(action) 호출 누락! → 상태가 갱신되지 않음
};
```

### Before 4: thunk를 reducer에서 처리하려 함

```typescript
// ❌ reducer는 객체 action만 받음. 함수가 오면 에러
function reducer(state, action) {
  if (typeof action === 'function') {
    action(dispatch);  // 이러면 안 됨 — 부작용 + 순수성 깨짐
    return state;
  }
}
```

이건 thunk 미들웨어가 해줘야 할 일이지, reducer의 일이 아닙니다.

---

## ✨ 올바른 이해와 사용

### After: 미들웨어 정석 시그니처

```typescript
type Middleware<S, A> = (api: MiddlewareAPI<S, A>) =>
  (next: Dispatch<A>) =>
    (action: A | unknown) =>
      unknown;

interface MiddlewareAPI<S, A> {
  getState(): S;
  dispatch(action: A): A;
}
```

세 단계 함수 — currying된 구조입니다. 각 단계가 다른 시점에 호출됩니다.

```typescript
// 1단계: store가 만들어질 때 1회 호출 (api 전달)
// 2단계: 다음 미들웨어가 정해질 때 1회 호출 (next 전달)
// 3단계: 매 dispatch마다 호출 (action 전달)

const logger: Middleware<any, any> = (api) => (next) => (action) => {
  console.log('이전 state:', api.getState());
  console.log('action:', action);

  const result = next(action);  // ← 반드시 호출해야 다음 단계로 흐름

  console.log('다음 state:', api.getState());
  return result;
};
```

### 적용

```typescript
import { createStore, applyMiddleware, compose } from 'redux';
import thunk from 'redux-thunk';

const store = createStore(
  rootReducer,
  applyMiddleware(logger, thunk, crashReporter)
  //              왼쪽 → 오른쪽 순서로 실행
);
```

---

## 🔬 내부 동작 원리

### 1. `applyMiddleware` 구현

Redux 소스의 핵심 80줄 중 하나를 직접 봅시다.

```typescript
function applyMiddleware<S, A>(
  ...middlewares: Middleware<S, A>[]
) {
  return (createStore: CreateStore) => (reducer: Reducer<S, A>, preloadedState?: S) => {
    const store = createStore(reducer, preloadedState);

    // 1단계: 모든 미들웨어를 store API로 초기화
    // 이 시점에서 dispatch는 아직 wrapping 전이라 직접 호출하면 무한 루프 위험
    let dispatch: Dispatch<A> = () => {
      throw new Error(
        'Dispatching while constructing middleware is not allowed.'
      );
    };

    const middlewareAPI: MiddlewareAPI<S, A> = {
      getState: store.getState,
      // 클로저 변수 dispatch를 참조 — 나중에 진짜 dispatch로 교체됨
      dispatch: (action) => dispatch(action),
    };

    // 모든 미들웨어에 api 주입 → [next => action => ...] 배열
    const chain = middlewares.map(middleware => middleware(middlewareAPI));

    // 2단계: compose로 chain을 합성하고, 가장 안쪽에 store.dispatch를 둠
    // compose(f, g, h)(x) === f(g(h(x)))
    dispatch = compose<Dispatch<A>>(...chain)(store.dispatch);

    return {
      ...store,
      dispatch,  // ← 원본 store.dispatch가 미들웨어로 감싸진 버전으로 교체
    };
  };
}
```

핵심 트릭: `middlewareAPI.dispatch`가 **클로저로 dispatch 변수를 참조**합니다. 처음엔 throw하는 더미 함수지만, 나중에 진짜 wrapped dispatch가 할당되면 미들웨어들이 사용하게 됩니다. 이 덕분에 미들웨어 안에서 `dispatch(otherAction)`을 호출하면 **파이프라인의 맨 처음**으로 다시 들어갑니다.

### 2. `compose` 함수

```typescript
function compose<R>(...funcs: Function[]): (...args: any[]) => R {
  if (funcs.length === 0) return ((arg: R) => arg) as any;
  if (funcs.length === 1) return funcs[0] as any;

  return funcs.reduce((a, b) =>
    (...args: any[]) => a(b(...args))
  ) as any;
}

// compose(f, g, h)(x) === f(g(h(x)))
```

예를 들어 `applyMiddleware(logger, thunk)`라면:

```
chain = [logger(api), thunk(api)]   // 각각 (next => action => ...)
compose(logger(api), thunk(api))(store.dispatch)
  === logger(api)(thunk(api)(store.dispatch))
  === logger(api)( actionHandler_thunk )
  === actionHandler_logger
```

즉 dispatch를 부르면:
1. `logger`의 action handler가 실행
2. logger가 `next(action)` 호출 → `thunk`의 handler가 실행
3. thunk가 `next(action)` 호출 → `store.dispatch` 실행
4. `store.dispatch` → reducer 실행 → state 갱신
5. 호출 스택 되돌아오면서 thunk 다음 줄, logger 다음 줄 차례로 실행

### 3. `redux-thunk` — 14줄짜리 비동기 해결책

```typescript
// redux-thunk 전체 소스 (단순화)
function createThunkMiddleware(extraArgument?: any) {
  return ({ dispatch, getState }) => (next) => (action) => {
    if (typeof action === 'function') {
      return action(dispatch, getState, extraArgument);
    }
    return next(action);
  };
}

const thunk = createThunkMiddleware();
thunk.withExtraArgument = createThunkMiddleware;
export default thunk;
```

이게 전부입니다. action이 **함수**이면 그 함수를 실행하면서 `dispatch`, `getState`를 인자로 주입. 객체 action이면 그냥 다음으로 넘김.

```typescript
// thunk action creator
const fetchTodos = () => async (dispatch, getState) => {
  dispatch({ type: 'TODOS_LOADING' });
  try {
    const res = await fetch('/api/todos');
    const data = await res.json();
    dispatch({ type: 'TODOS_LOADED', payload: data });
  } catch (err) {
    dispatch({ type: 'TODOS_FAILED', payload: err.message });
  }
};

// 컴포넌트에서
dispatch(fetchTodos());  // thunk 미들웨어가 함수임을 보고 실행
```

장점: 단순. 비동기 로직을 일반 async/await로 쓸 수 있음.
단점: **취소가 어렵고**, 동시성 제어(debounce, throttle)가 수동.

### 4. `redux-saga` — generator로 만드는 비동기 코루틴

```typescript
// saga: generator 함수
import { call, put, takeLatest, cancel, fork } from 'redux-saga/effects';

function* fetchTodosSaga() {
  try {
    yield put({ type: 'TODOS_LOADING' });
    const data = yield call(fetch, '/api/todos');
    const json = yield call([data, 'json']);
    yield put({ type: 'TODOS_LOADED', payload: json });
  } catch (err) {
    yield put({ type: 'TODOS_FAILED', payload: err.message });
  }
}

function* rootSaga() {
  // takeLatest: 같은 action이 또 발생하면 이전 saga 자동 취소
  yield takeLatest('FETCH_TODOS', fetchTodosSaga);
}
```

`yield call(fn, ...args)`는 **"실제로 fn을 부르지 말고, '부를 의도'를 객체로 반환하라"**는 명령입니다. saga 미들웨어가 그 객체를 받아서 실제 fetch를 수행하고, 결과를 generator의 `next(value)`로 다시 주입.

```typescript
// saga effect의 정체
call(fetch, '/api/todos')
// → { type: 'CALL', fn: fetch, args: ['/api/todos'] }
```

이 간접화의 이득: **테스트에서 effect 객체만 비교하면 됨**. 실제 fetch를 mock할 필요 없음.

```typescript
const gen = fetchTodosSaga();
expect(gen.next().value).toEqual(put({ type: 'TODOS_LOADING' }));
expect(gen.next().value).toEqual(call(fetch, '/api/todos'));
```

그리고 generator는 **suspend/resume이 가능**하므로 취소가 자연스럽습니다. `takeLatest`는 새 action이 오면 이전 generator를 `return` 처리해서 중단시킵니다.

### 5. thunk vs saga 비교

| 항목 | thunk | saga |
|---|---|---|
| 코드 모양 | async/await 함수 | generator + effect |
| 학습 비용 | 낮음 | 높음 (generator 이해 필요) |
| 취소 | 수동 (AbortController) | 자동 (`takeLatest`) |
| 동시성 제어 | 수동 | `debounce`, `throttle` 빌트인 |
| 테스트 | mock 필요 | effect 객체 비교만 |
| 번들 크기 | ~1KB | ~14KB |
| 적합 사례 | 단순 fetch | 복잡한 워크플로우, 폴링, race condition |

---

## 💻 실전 실험

### 실험 1: 직접 만든 로깅 미들웨어

```typescript
const logger: Middleware<any, any> = (api) => (next) => (action) => {
  const groupName = `${action.type} @ ${new Date().toISOString()}`;
  console.groupCollapsed(groupName);
  console.log('%c prev state', 'color: gray', api.getState());
  console.log('%c action    ', 'color: blue', action);

  const start = performance.now();
  const result = next(action);
  const duration = performance.now() - start;

  console.log('%c next state', 'color: green', api.getState());
  console.log(`%c duration  : ${duration.toFixed(2)}ms`, 'color: orange');
  console.groupEnd();

  return result;
};
```

### 실험 2: 크래시 리포팅 미들웨어

```typescript
const crashReporter: Middleware<any, any> = (api) => (next) => (action) => {
  try {
    return next(action);
  } catch (err) {
    console.error('reducer가 throw했음!', err);

    // 외부 에러 추적 서비스로 보고
    Sentry.captureException(err, {
      extra: {
        action,
        state: api.getState(),
      },
    });

    throw err;  // 원래 throw 다시 던짐
  }
};
```

### 실험 3: 디바운스 미들웨어 (thunk로는 까다로움)

```typescript
const debounceMap = new Map<string, any>();

const debounceMiddleware: Middleware<any, any> = () => (next) => (action) => {
  if (action.meta?.debounce) {
    const { ms, key } = action.meta.debounce;
    clearTimeout(debounceMap.get(key));
    debounceMap.set(
      key,
      setTimeout(() => next(action), ms)
    );
    return;
  }
  return next(action);
};

// 사용
dispatch({
  type: 'SEARCH_QUERY_CHANGED',
  payload: 'react',
  meta: { debounce: { ms: 300, key: 'search' } },
});
```

300ms 안에 또 같은 key의 action이 오면 이전 것은 취소되고 새 것이 예약됩니다.

### 실험 4: thunk와 saga의 취소 동작 비교

```typescript
// thunk: 취소가 수동
const fetchWithAbort = () => async (dispatch, getState) => {
  const controller = new AbortController();
  // controller를 state에 저장하거나 외부 ref에 넣어야 취소 가능 — 번잡

  try {
    const data = await fetch('/api/x', { signal: controller.signal });
    dispatch({ type: 'LOADED', payload: data });
  } catch (err) {
    if (err.name === 'AbortError') return;
    dispatch({ type: 'FAILED' });
  }
};

// saga: 자동 취소
function* searchSaga() {
  yield takeLatest('SEARCH', function* (action) {
    // 새 SEARCH가 오면 이전 generator는 자동으로 cancel됨
    const data = yield call(api.search, action.payload);
    yield put({ type: 'SEARCH_LOADED', payload: data });
  });
}
```

타이핑이 빠른 검색창에서 thunk는 race condition 처리가 까다롭지만, saga의 `takeLatest`는 한 줄로 해결됩니다.

---

## 📊 리렌더·번들 비교

| 미들웨어 조합 | 번들 (gzip) | dispatch 오버헤드 | 비고 |
|---|---|---|---|
| 없음 | 0 | 0 | 순수 dispatch만 |
| thunk | +1KB | +0.001ms | 함수 체크 한 번 |
| thunk + logger | +1KB | +0.5ms (콘솔 비용) | dev에서만 사용 권장 |
| saga | +14KB | +0.05ms | generator 스케줄링 |
| RTK Query | +9KB | +0.1ms | 캐싱/리페치 포함 |

미들웨어 1개 추가의 비용은 dispatch당 마이크로초 수준입니다. 문제는 미들웨어가 내부에서 `console.log`나 deep clone 같은 비싼 작업을 하는 경우. 그래서 logger는 보통 `process.env.NODE_ENV === 'development'` 가드를 걸어 production에서 빼냅니다.

---

## 🤔 트레이드오프

### ✅ 미들웨어 패턴의 장점

- **횡단 관심사 분리**: 로깅, 인증, 에러 처리를 한 곳에
- **합성 가능**: 작은 미들웨어를 조립
- **순서 보장**: 등록 순서대로 파이프라인 구성
- **테스트 용이**: 각 미들웨어 단위 테스트
- **DevTools 통합**: Redux DevTools 자체가 미들웨어

### ❌ 비용

- **시그니처 진입장벽**: `store => next => action => ...` 초기에 어려움
- **디버깅 복잡**: 미들웨어 N개를 거치면 호출 스택이 깊어짐
- **순서 의존성**: 잘못 등록하면 thunk가 logger 앞에 와서 함수 action을 로깅함 등
- **`next` 호출 누락**: 흔한 실수. 사일런트로 dispatch가 안 됨

---

## 📌 핵심 정리

```
미들웨어 시그니처
─────────────────────────────────────────────────────
(store) => (next) => (action) => result
  ▲          ▲          ▲
  └ store API └ 다음 핸들러 └ 실제 dispatch된 값

applyMiddleware
─────────────────────────────────────────────────────
1. 모든 미들웨어에 store API 주입
2. compose로 next 체인 합성
3. 가장 안쪽 next = store.dispatch
4. 외부에 보이는 dispatch는 wrapping된 버전

redux-thunk (14줄)
─────────────────────────────────────────────────────
if (typeof action === 'function')
  return action(dispatch, getState)
return next(action)

redux-saga
─────────────────────────────────────────────────────
generator + effect 객체 + takeLatest/cancel
→ 취소·동시성·테스트가 thunk보다 우월
→ 그 대신 학습 비용과 번들 크기

흔한 실수
─────────────────────────────────────────────────────
- next(action) 호출 누락 → 파이프라인 단절
- thunk를 reducer에서 처리 → 순수성 파괴
- logger를 production에 남김 → 콘솔 폭탄
```

---

## 🤔 생각해볼 문제

**Q1.** `applyMiddleware`에서 미들웨어 등록 순서가 결과에 영향을 준다. `applyMiddleware(logger, thunk)`와 `applyMiddleware(thunk, logger)`는 어떻게 다르게 동작할까?

**Q2.** thunk가 단 14줄로 가능한 이유는 무엇인가? saga가 비슷한 일을 하는데 14KB가 되는 이유는?

**Q3.** 미들웨어 안에서 `dispatch(otherAction)`을 호출하면 어떤 파이프라인 위치에서 다시 시작될까? 그게 무한 루프를 만들 위험은?

> 💡 **해설**
>
> **Q1.** `applyMiddleware(logger, thunk)`의 경우: dispatch가 호출되면 **logger가 먼저** action을 받습니다. action이 함수(thunk)면 logger는 그 함수를 그대로 로깅한 뒤 `next(action)`으로 thunk에 넘기고, thunk가 함수를 실행. 즉 **함수 action 자체가 로그에 찍힘**. 반대로 `applyMiddleware(thunk, logger)`면 thunk가 먼저 받아서 함수를 실행하고, 그 함수 안에서 호출되는 `dispatch(realAction)`이 다시 파이프라인 처음으로 들어가서 logger가 진짜 action만 보게 됩니다. 일반적으로 **로깅은 가장 바깥(마지막에 dispatch 호출자 입장에서 첫 번째)**, 비동기 처리는 안쪽이 깔끔합니다.
>
> **Q2.** thunk는 "함수면 실행, 객체면 통과"라는 단순한 분기만 합니다. async/await의 모든 복잡함은 **자바스크립트 엔진**이 처리. 반면 saga는 generator의 step별 실행을 자체적으로 스케줄링해야 합니다 — effect 객체 해석, 동시 실행(`all`, `race`), 취소 전파, `takeLatest`/`takeEvery` 같은 패턴 매처, channel 추상, fork된 task tree 관리 등. 즉 saga는 사실상 **자바스크립트 위에 동시성 런타임**을 얹은 것이라 그만큼 무겁습니다.
>
> **Q3.** 미들웨어 안의 `dispatch(otherAction)`은 `middlewareAPI.dispatch`를 통해 **파이프라인의 맨 처음**부터 다시 시작됩니다 (logger → thunk → ... → reducer). 무한 루프 위험: 미들웨어가 모든 action에 대해 또 다른 action을 dispatch하도록 짜면 폭주합니다. 예를 들어 "어떤 action이 와도 'TRACK' action을 추가 발행"하는 미들웨어가 자기 자신의 TRACK도 다시 트리거해서 끝없이 반복. 해법: 트래킹용 action에는 `meta.tracked = true` 같은 플래그를 달아서 이미 처리된 것을 건너뛰거나, 무조건 `next(action)`만 호출하고 `dispatch`를 부르지 않는 것.

---

<div align="center">

**[⬅️ 이전: Redux 코어](./02-redux-core.md)** | **[🏠 홈으로](../README.md)** | **[다음: 셀렉터와 메모이제이션 ➡️](./04-selectors-memoization.md)**

</div>
