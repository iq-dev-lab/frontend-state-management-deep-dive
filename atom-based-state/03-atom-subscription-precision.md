# 구독 정밀도 — atom 단위 구독으로 리렌더 축소

---

## 🎯 핵심 질문

1. `useAtom(specificAtom)`이 *해당 atom*에만 반응한다는 말은, 실제로 어떤 메커니즘으로 보장되는가?
2. Redux 단일 store + 셀렉터 방식과 atom 분산 방식은 *같은 결과*를 만드는가, *다른 리렌더 그래프*를 만드는가?
3. 1000개 항목 리스트에서 한 항목만 변경할 때, 두 방식의 리렌더 컴포넌트 수는 실측상 얼마나 차이가 나는가?
4. `atomFamily`로 동적 atom 컬렉션을 만들면 어떤 구독 패턴이 가능한가?
5. atom 단위 구독은 모든 경우에 최적인가, 아니면 *과도한 atom 분할*이 역효과를 내는 지점이 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 큰 store + 셀렉터의 한계

Redux + react-redux 환경에서 1000개 todo 리스트를 그리고, *한 항목의 텍스트만* 수정하는 시나리오를 생각해 보자.

```ts
// store
const todosSlice = createSlice({
  name: 'todos',
  initialState: [] as Todo[],
  reducers: {
    updateText(state, action: PayloadAction<{ id: string; text: string }>) {
      const t = state.find((x) => x.id === action.payload.id);
      if (t) t.text = action.payload.text;
    },
  },
});

// 컴포넌트
function TodoRow({ id }: { id: string }) {
  const text = useSelector((s: RootState) =>
    s.todos.find((t) => t.id === id)?.text ?? '',
  );
  return <input value={text} readOnly />;
}
```

`updateText`가 dispatch되면 무슨 일이 일어나는가?

1. store state가 갱신된다.
2. react-redux는 *모든 구독자*에게 "체크해 보라"고 알린다.
3. 1000개 `TodoRow`가 각자 자신의 셀렉터를 다시 실행해 *이전 결과와 비교*한다.
4. 결과가 달라진 1개만 실제로 리렌더된다.

리렌더는 1번이지만 *셀렉터 호출은 1000번*이다. 셀렉터가 `find`처럼 O(N)이면 1000 × O(N)이 일어난다. 큰 리스트에서 입력 지연이 체감된다.

atom 분산 방식은 이 부분을 다르게 푼다. *알림 자체*를 해당 atom의 구독자에게만 보낸다. 셀렉터를 1000번 돌릴 일이 없다.

```ts
// 항목마다 별도 atom — atomFamily가 동적으로 생성
import { atomFamily } from 'jotai/utils';
import { atom } from 'jotai';

const todoTextAtom = atomFamily((id: string) => atom(''));
```

```tsx
function TodoRow({ id }: { id: string }) {
  const [text, setText] = useAtom(todoTextAtom(id));
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

한 항목을 수정하면 *그 한 항목의 atom*에만 알림이 가서 *그 한 컴포넌트만* 자신을 갱신한다. 다른 999개의 셀렉터는 호출조차 되지 않는다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "atom 쓰면 자동 최적화" 신화

#### ❌ 오해 1 — 거대 객체를 atom 하나에 담고 만족

```ts
// ❌ 항목들을 atom 하나에 담아 두면 atom 분산의 이점이 없다
const todosAtom = atom<Todo[]>([]);

function TodoRow({ id }: { id: string }) {
  const [todos] = useAtom(todosAtom);
  const todo = todos.find((t) => t.id === id);
  return <input value={todo?.text ?? ''} readOnly />;
}
```

`todosAtom`이 바뀌면 *그 atom을 구독하는 모든 TodoRow*가 리렌더된다. Redux 셀렉터보다도 나쁜 결과(셀렉터 비교조차 없이 무조건 리렌더). 항목별 구독을 원했다면 atomFamily가 필요했다.

#### ❌ 오해 2 — `selectAtom` 없이 객체 atom의 필드만 보기

```ts
const userAtom = atom({ name: 'Aria', email: 'a@x.io' });

function NameLabel() {
  const [user] = useAtom(userAtom);
  return <span>{user.name}</span>;
}
```

`email`이 바뀌어도 `userAtom`이 바뀐 것이므로 NameLabel이 리렌더된다. *Proxy 기반 라이브러리(Valtio/MobX)*와는 다른 모델이다. 필드별 구독을 원하면 (a) atom을 쪼개거나 (b) `selectAtom`을 쓴다.

```ts
import { selectAtom } from 'jotai/utils';

const nameAtom = selectAtom(userAtom, (u) => u.name);
```

`nameAtom`은 *결과값이 같으면* 구독자를 깨우지 않는다.

#### ❌ 오해 3 — atomFamily를 매 렌더마다 호출하고 끝

```tsx
// ❌ atomFamily는 캐싱하지만, 키가 객체면 새 참조마다 새 atom이 만들어짐
function TodoRow({ todo }: { todo: Todo }) {
  const [text, setText] = useAtom(todoTextAtom(todo)); // todo는 객체
  // ...
}
```

`atomFamily`는 키 기반 캐시다. 키 동등성은 기본적으로 `Object.is`. 객체를 키로 쓰면 매 렌더마다 *다른 atom*이 생성된다. 문자열 ID처럼 안정적인 값을 키로 써야 한다.

---

## ✨ 올바른 이해와 사용

### After: atomFamily로 항목별 구독 만들기

```ts
// atoms/todos.ts
import { atom } from 'jotai';
import { atomFamily } from 'jotai/utils';

export type Todo = { id: string; text: string; done: boolean };

// 항목 ID 목록(작은 atom)
export const todoIdsAtom = atom<string[]>([]);

// 항목별 atom — id 기반 캐시
export const todoAtomFamily = atomFamily((id: string) =>
  atom<Todo>({ id, text: '', done: false }),
);

// 새 todo 추가
export const addTodoAtom = atom(null, (get, set, text: string) => {
  const id = crypto.randomUUID();
  set(todoAtomFamily(id), { id, text, done: false });
  set(todoIdsAtom, [...get(todoIdsAtom), id]);
});

// 삭제 — family 캐시도 정리
export const removeTodoAtom = atom(null, (get, set, id: string) => {
  set(todoIdsAtom, get(todoIdsAtom).filter((x) => x !== id));
  todoAtomFamily.remove(id);
});
```

```tsx
// TodoList.tsx
import { useAtomValue } from 'jotai';
import { todoIdsAtom } from './atoms/todos';
import TodoRow from './TodoRow';

export default function TodoList() {
  const ids = useAtomValue(todoIdsAtom);
  return (
    <ul>
      {ids.map((id) => (
        <TodoRow key={id} id={id} />
      ))}
    </ul>
  );
}
```

```tsx
// TodoRow.tsx
import { useAtom } from 'jotai';
import { todoAtomFamily } from './atoms/todos';

export default function TodoRow({ id }: { id: string }) {
  const [todo, setTodo] = useAtom(todoAtomFamily(id));
  return (
    <li>
      <input
        value={todo.text}
        onChange={(e) => setTodo({ ...todo, text: e.target.value })}
      />
      <input
        type="checkbox"
        checked={todo.done}
        onChange={(e) => setTodo({ ...todo, done: e.target.checked })}
      />
    </li>
  );
}
```

이 구조에서:

- `TodoList`는 *ID 목록*만 구독한다. 텍스트가 바뀌어도 리렌더되지 않는다.
- `TodoRow(id=X)`는 *X의 atom*만 구독한다. 다른 항목이 바뀌어도 깨어나지 않는다.
- 추가/삭제는 `todoIdsAtom`을 바꿔 TodoList를 한 번 리렌더하지만, 기존 항목들은 key 안정성 덕분에 unmount/remount되지 않는다.

---

## 🔬 내부 동작 원리

### 1. 알림 라우팅 — mountedMap 기반

이전 문서에서 본 `mountedMap`은 *어떤 atom이 어떤 리스너 집합을 깨워야 하는지*를 보관한다.

```
mountedMap:
  todoIdsAtom         → [TodoList의 리스너]
  todoAtomFamily('a') → [TodoRow(a)의 리스너]
  todoAtomFamily('b') → [TodoRow(b)의 리스너]
  ...
```

`set(todoAtomFamily('a'), newValue)`가 호출되면:

1. store는 `todoAtomFamily('a')`의 mountedMap entry를 lookup.
2. 그 리스너 집합만 호출.
3. TodoRow(a)만 `useSyncExternalStore`가 새 값을 fetch해서 리렌더.

다른 항목들은 *알림 자체를 받지 않는다*. 셀렉터를 돌릴 일이 없다. 이 O(1) 라우팅이 atom 모델의 구조적 이점이다.

### 2. atomFamily의 캐싱

```ts
// jotai/utils 내부(요약)
export function atomFamily<Param, AtomType>(
  initializeAtom: (param: Param) => AtomType,
  areEqual: (a: Param, b: Param) => boolean = Object.is,
) {
  const atoms = new Map<Param, AtomType>();

  const createAtom = (param: Param) => {
    for (const [key, value] of atoms) {
      if (areEqual(key, param)) return value;
    }
    const newAtom = initializeAtom(param);
    atoms.set(param, newAtom);
    return newAtom;
  };

  createAtom.remove = (param: Param) => {
    for (const [key] of atoms) {
      if (areEqual(key, param)) atoms.delete(key);
    }
  };

  return createAtom;
}
```

같은 키로 호출하면 같은 atom 객체를 돌려준다. 이 *참조 안정성*이 `useSyncExternalStore`의 구독 안정성에 그대로 연결된다.

### 3. selectAtom — derived atom의 "shallow check" 형태

```ts
// 단순화
function selectAtom<V, S>(
  baseAtom: Atom<V>,
  selector: (v: V) => S,
  equalityFn: (a: S, b: S) => boolean = Object.is,
) {
  let prev: S;
  return atom((get) => {
    const next = selector(get(baseAtom));
    if (prev !== undefined && equalityFn(prev, next)) return prev;
    prev = next;
    return next;
  });
}
```

기본 atom이 변해도 *셀렉터 결과가 같으면* 같은 참조를 반환한다. 그러면 의존하는 컴포넌트의 epoch이 변하지 않아 리렌더되지 않는다. Reselect의 메모이즈드 셀렉터와 같은 정신이다.

### 4. 1000개 리스트 실측 모델

| 단계 | Redux + useSelector | Jotai atomFamily |
|---|---|---|
| 알림 전파 | 모든 구독자에게 1번씩 | 해당 atom 구독자 1명에게만 |
| 셀렉터 호출 | 1000회 (각자 자신의 셀렉터) | 0회 |
| 이전 결과 비교 | 1000회 | 0회 |
| 실제 리렌더 | 1회 | 1회 |
| 총 메인 스레드 비용(개략) | O(N) | O(1) |

리렌더 횟수는 같지만, *리렌더 도달 전까지의 비용*이 다르다. N이 커질수록 그 차이가 누적된다.

---

## 💻 실전 실험

### 실험 1: 1000행 리스트 입력 지연 비교

```tsx
const N = 1000;

// Redux 버전
function ReduxRow({ id }: { id: number }) {
  const text = useSelector((s: RootState) => s.todos[id]?.text ?? '');
  const dispatch = useDispatch();
  return (
    <input
      value={text}
      onChange={(e) => dispatch(updateText({ id, text: e.target.value }))}
    />
  );
}

// Jotai 버전
const textAtomFamily = atomFamily((id: number) => atom(''));

function JotaiRow({ id }: { id: number }) {
  const [text, setText] = useAtom(textAtomFamily(id));
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

React DevTools Profiler로 한 행에 keystroke를 칠 때 *리렌더된 컴포넌트 수*와 *총 커밋 시간*을 비교한다. Redux 쪽이 셀렉터 비용으로 인해 커밋 시간이 길게 나오는 경향이 있다. 정확한 수치는 환경(머신, React 버전, 미들웨어 유무)에 따라 다르므로 *상대 비교*로 본다.

### 실험 2: selectAtom으로 객체 필드 구독 좁히기

```ts
const userAtom = atom({ name: 'Aria', email: 'a@x.io', age: 30 });
const nameAtom = selectAtom(userAtom, (u) => u.name);
const ageAtom = selectAtom(userAtom, (u) => u.age);
```

```tsx
function Name() {
  console.count('Name render');
  const name = useAtomValue(nameAtom);
  return <span>{name}</span>;
}

function Age() {
  console.count('Age render');
  const age = useAtomValue(ageAtom);
  return <span>{age}</span>;
}
```

`email`만 바꾸면 Name도 Age도 리렌더되지 않는다(셀렉터 결과 동일). `name`만 바꾸면 Name만 리렌더된다.

### 실험 3: atomFamily 메모리 누수 확인

`atomFamily`는 키별로 atom을 *영구 캐시*한다. 동적으로 생성된 키(특히 세션마다 다른 ID)를 정리하지 않으면 메모리가 쌓인다.

```ts
useEffect(() => {
  return () => {
    todoAtomFamily.remove(id); // unmount 시 정리
  };
}, [id]);
```

상황에 따라 가비지 컬렉션 친화적인 `atomFamily` 변형(예: WeakMap 기반 또는 LRU 정리)을 직접 만들기도 한다.

---

## 📊 리렌더·번들 비교

같은 1000행 시나리오, 한 행 텍스트 입력 1회.

| 방식 | 알림 받는 컴포넌트 | 셀렉터/비교 호출 | 실제 리렌더 |
|---|---|---|---|
| Redux + 잘못된 셀렉터(전체 todos 반환) | 1000 | 1000 | **1000** |
| Redux + 정밀 셀렉터(`find by id`) | 1000 | 1000 | 1 |
| Redux + memoized 셀렉터(Reselect) | 1000 | 1000 + 캐시 hit | 1 |
| Context Provider 객체 통째로 | 모든 소비자 | 0 | 모든 소비자 |
| Jotai 단일 `todosAtom` | 모든 TodoRow | 0 | 모든 TodoRow |
| Jotai `atomFamily` | 1 | 0 | 1 |

마지막 줄이 핵심이다. *알림 라우팅이 atom 단위*라는 점에서 구조적 이점이 나온다.

---

## 🤔 트레이드오프

### 좋은 점

- **알림 라우팅이 O(1)**: 큰 컬렉션에서 셀렉터 N회 호출 비용이 사라진다.
- **선언적 코드 분할**: 항목별 atom은 항목별 컴포넌트와 1:1 대응되어 정신적 모델이 명확하다.
- **부분 hydration 친화적**: 어떤 atom만 SSR에서 값을 가져와 hydrate할지 세밀하게 선택할 수 있다.

### 나쁜 점

- **atom 폭증**: 1만 행이면 1만 atom이다. 각 atom마다 `AtomState` 객체와 mountedMap entry가 만들어진다. 메모리 footprint가 셀렉터 N개와 큰 차이는 없지만, *명시적으로 관리*해야 한다.
- **family.remove를 잊으면 누수**: 동적 키 atomFamily는 명시적 정리가 필요하다.
- **항목 간 트랜잭션 복잡**: "두 항목을 동시에 갱신"은 write atom 안에서 두 family atom을 set하면 되지만, 그 트랜잭션이 어디 정의되었는지 추적이 흩어진다.

---

## 📌 핵심 정리

- atom 구독은 *알림 라우팅 자체*가 atom 단위로 일어난다. Redux 셀렉터 방식보다 구조적으로 비용이 낮다.
- `atomFamily(id => atom(...))`로 동적 atom 컬렉션을 만들면 항목별 구독이 자연스럽게 표현된다.
- 객체 atom의 일부 필드만 보고 싶으면 (a) atom을 쪼개거나 (b) `selectAtom`을 쓴다. Proxy 추적은 없다.
- 1000행 시나리오에서 atom 분산은 셀렉터 N회 호출 비용을 0으로 만든다. 리렌더 횟수는 같지만 *그 이전 비용*이 다르다.
- atomFamily는 영구 캐시이므로 동적 키는 unmount 시 `family.remove(key)`로 정리해야 한다.

---

## 🤔 생각해볼 문제

**Q1.** 1만 행 리스트에서 사용자가 텍스트 입력을 빠르게 한다. atom 모델은 keystroke마다 한 행만 리렌더한다. 그래도 입력 지연이 생긴다면 의심해야 할 다른 원인은 무엇인가?

**Q2.** "atom 하나당 컴포넌트 하나" 원칙은 어디까지 밀어붙일 수 있는가? 폼의 모든 필드를 별도 atom으로 만드는 게 항상 좋은가?

**Q3.** atomFamily 대신 *큰 Map atom 하나*(`atom<Map<string, Todo>>`)를 두고 `selectAtom(mapAtom, m => m.get(id))`로 항목별 구독을 만들 수도 있다. 이 방식과 atomFamily는 어떤 차이가 있는가?

> 💡 **해설**
>
> **Q1.** atom 모델로 리렌더는 좁아졌지만, *상위 컴포넌트의 `map(...)` 자체*는 여전히 ids 변경 때마다 1만 번 돈다. 또 `<input onChange>`의 controlled 패턴이 매 keystroke마다 state→DOM 왕복을 한다. 가상화(react-window/virtualized), 입력 debounce, key 안정성 점검 등이 다음 단계다.
>
> **Q2.** 폼 필드처럼 *한 사용자 상호작용 단위로 묶이는 상태*는 오히려 atom 하나에 묶는 게 트랜잭션 관점에서 깔끔하다. "검증을 통과해야 저장" 같은 규칙이 폼 전체에 걸리기 때문이다. 반대로 *서로 무관한 토글*은 분리하는 게 자연스럽다. 기준은 "함께 변하는가 / 함께 검증되는가".
>
> **Q3.** 큰 Map atom + selectAtom은 *값 캐싱*은 같지만 *알림 라우팅*은 다르다. 누군가 한 항목을 set하려면 Map atom 전체를 새 Map으로 교체해야 하고, 그러면 모든 selectAtom이 한 번씩 재평가된다(결과가 같으면 리렌더는 없지만 평가는 N회). atomFamily는 평가도 1회로 끝난다. 다만 atomFamily는 직렬화/스냅숏이 어려운데, Map atom 방식은 한 객체에 모든 상태가 모여 있어서 *영속화*가 쉽다.

---

<div align="center">

**[⬅️ 이전: 파생 원자](./02-derived-atoms.md)** | **[🏠 홈으로](../README.md)** | **[다음: 비동기 원자 — Suspense 연동 ➡️](./04-async-atoms-suspense.md)**

</div>
