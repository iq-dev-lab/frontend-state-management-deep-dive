# 파생 원자 — 의존 그래프와 자동 계산

---

## 🎯 핵심 질문

1. `atom((get) => get(a) + get(b))`은 컴파일 시점 의존성을 선언하는가, 런타임에 의존성을 *추적*하는가?
2. read atom과 write atom(`atom(null, (get, set, arg) => ...)`)은 어떻게 같은 `atom` 함수로 표현되며, 액션은 어떻게 정의되는가?
3. 의존성이 *조건부*로 변하면(예: `if (a) get(b); else get(c);`) 의존성 그래프는 어떻게 갱신되는가?
4. Recoil의 `selector`와 Jotai의 derived atom은 동일한 모델인가, 다른 모델인가?
5. 파생 atom의 캐싱은 언제 무효화되며, 어떤 비용을 동반하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 계산된 값을 어디에 둘 것인가

장바구니를 예로 들자.

```ts
const itemsAtom = atom<CartItem[]>([]);
```

이제 *합계*가 필요하다. 선택지는 세 가지다.

1. **컴포넌트에서 계산**: `items.reduce(...)`를 매 렌더마다 실행한다. 여러 컴포넌트가 합계를 쓰면 중복 계산.
2. **상태로 저장**: `totalAtom`을 두고 `items`가 바뀔 때마다 `setTotal(...)`을 호출한다. *동기화 책임*이 개발자에게 떨어진다. 잊으면 버그.
3. **파생 atom**: `totalAtom = atom((get) => get(itemsAtom).reduce(...))`. 합계는 *언제 봐도 정확*하고, *items가 바뀔 때만 다시 계산*된다.

세 번째가 derived atom이다. *값을 저장하지 않고 관계를 저장*하는 모델이다.

```ts
const totalAtom = atom((get) =>
  get(itemsAtom).reduce((s, i) => s + i.price * i.qty, 0),
);
```

이 한 줄에 들어 있는 것은 단순한 함수가 아니라 *의존 그래프의 한 노드*다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: derived atom을 "그냥 함수"로 오해하기

#### ❌ 오해 1 — useEffect로 동기화

```tsx
// ❌ Redux 시절의 습관
function CartPage() {
  const [items] = useAtom(itemsAtom);
  const [total, setTotal] = useAtom(totalAtom);

  useEffect(() => {
    setTotal(items.reduce((s, i) => s + i.price * i.qty, 0));
  }, [items]);

  return <div>{total}</div>;
}
```

`total`을 *상태로 저장*하고 effect로 맞추는 패턴. 동기화 누락 위험, 한 프레임 지연, 컴포넌트가 마운트되어야만 동기화가 일어남. derived atom의 존재 이유가 정확히 이걸 없애는 데 있다.

#### ❌ 오해 2 — read 함수에서 외부 변수 캡처

```ts
// ❌ get으로 안 읽고 외부 변수에 의존
let discount = 0;

const discountedTotalAtom = atom((get) => {
  const items = get(itemsAtom);
  return items.reduce((s, i) => s + i.price * i.qty, 0) * (1 - discount);
});

// discount = 0.1; 로 바꿔도 discountedTotalAtom은 재계산되지 않는다
```

derived atom은 `get(...)`을 호출한 atom만 의존성으로 본다. 외부 변수 `discount`는 의존 그래프에 없으므로 *변경이 전파되지 않는다*. `discount`도 atom으로 만들고 `get(discountAtom)`으로 읽어야 한다.

#### ❌ 오해 3 — write atom에서 read와 set을 섞어 헷갈리기

```ts
// ❌ atom의 두 번째 인자를 평범한 함수처럼 작성
const addItemAtom = atom(null, (items: CartItem[], item: CartItem) => {
  // 컴파일은 되는데 동작 안 함
  items.push(item);
});
```

write atom의 시그니처는 `(get, set, ...args)`다. 첫 인자는 *현재 상태*가 아니라 *get 함수*다. push로 mutate하는 것도 atom 모델과 어긋난다(불변 갱신이어야 함).

---

## ✨ 올바른 이해와 사용

### After: read atom과 write atom으로 도메인 표현하기

```ts
// atoms/cart.ts
import { atom } from 'jotai';

type CartItem = { id: string; price: number; qty: number };

// 1) 원시 상태
export const itemsAtom = atom<CartItem[]>([]);
export const discountRateAtom = atom(0); // 0..1

// 2) 파생 (read-only)
export const subtotalAtom = atom((get) =>
  get(itemsAtom).reduce((s, i) => s + i.price * i.qty, 0),
);

export const totalAtom = atom((get) => {
  const subtotal = get(subtotalAtom);
  const rate = get(discountRateAtom);
  return Math.round(subtotal * (1 - rate));
});

// 3) 액션 (write-only)
export const addItemAtom = atom(
  null,
  (get, set, item: CartItem) => {
    const items = get(itemsAtom);
    const exists = items.find((i) => i.id === item.id);
    if (exists) {
      set(
        itemsAtom,
        items.map((i) =>
          i.id === item.id ? { ...i, qty: i.qty + item.qty } : i,
        ),
      );
    } else {
      set(itemsAtom, [...items, item]);
    }
  },
);

export const removeItemAtom = atom(
  null,
  (get, set, id: string) => {
    set(itemsAtom, get(itemsAtom).filter((i) => i.id !== id));
  },
);
```

```tsx
// CartView.tsx
import { useAtomValue, useSetAtom } from 'jotai';

function CartTotal() {
  const total = useAtomValue(totalAtom); // 읽기 전용
  return <strong>{total}원</strong>;
}

function AddButton({ item }: { item: CartItem }) {
  const addItem = useSetAtom(addItemAtom); // 쓰기 전용
  return <button onClick={() => addItem(item)}>담기</button>;
}
```

세 가지 변형이 모두 `atom()` 함수로 표현된다.

| 형태 | 시그니처 | 용도 |
|---|---|---|
| primitive | `atom(initial)` | 원시 상태 |
| read | `atom((get) => derived)` | 파생값(read-only) |
| write | `atom(null, (get, set, arg) => ...)` | 액션(write-only) |
| read+write | `atom((get) => ..., (get, set, arg) => ...)` | 둘 다 |

핵심은 *액션도 atom*이라는 점이다. action creator/dispatcher가 별도 개념이 아니라 atom의 한 변형이다.

---

## 🔬 내부 동작 원리

### 1. 의존성은 read 함수가 실행될 때 동적으로 수집된다

`atom((get) => ...)`의 read 함수가 호출되면 store는 *그 호출 동안 어떤 atom에 get이 일어났는지*를 기록한다.

```ts
// jotai 내부(요약)
function readAtomState(atom) {
  const dependencies = new Map<Atom<any>, number>();

  const get = <V>(a: Atom<V>): V => {
    const state = readAtomState(a); // 재귀: 의존 atom도 평가
    dependencies.set(a, state.n);   // epoch 함께 기록
    return state.v;
  };

  const value = atom.read(get);
  atomStateMap.set(atom, { v: value, d: dependencies, n: nextEpoch() });
  return atomStateMap.get(atom);
}
```

핵심은 *수동 선언이 아니라 호출 기반 수집*이라는 점이다. Recoil의 `selector`도 동일한 모델을 따른다. RxJS의 `combineLatest`처럼 의존 목록을 미리 적지 않는다.

### 2. 조건부 의존성은 그래프가 매번 갱신된다

```ts
const modeAtom = atom<'a' | 'b'>('a');
const a = atom(1);
const b = atom(2);

const pickAtom = atom((get) => (get(modeAtom) === 'a' ? get(a) : get(b)));
```

`modeAtom`이 `'a'`일 때 의존성은 `{modeAtom, a}`. `'b'`로 바뀌면 *재계산 시점*에 read 함수가 다시 실행되고 의존성이 `{modeAtom, b}`로 갱신된다. 이전 의존성 `a`는 unmount된다. 그래서 `a`가 변경되어도 더 이상 `pickAtom`을 깨우지 않는다.

이게 RxJS류의 정적 그래프와 가장 다른 점이다.

```
mode = 'a' 일 때:
  pickAtom ──depends──► modeAtom
           ──depends──► a

mode = 'b' 로 바뀌면:
  pickAtom ──depends──► modeAtom
           ──depends──► b
  (a는 의존 목록에서 제거)
```

### 3. 캐싱과 무효화 — epoch 비교

값이 캐싱되어 있어도 *의존 atom 중 하나라도 epoch이 변하면* 재계산이 일어난다.

```ts
// 단순화한 평가 로직
function getCached(atom) {
  const cached = atomStateMap.get(atom);
  if (!cached) return null;
  for (const [dep, depEpoch] of cached.d) {
    if (atomStateMap.get(dep)?.n !== depEpoch) {
      return null; // 무효
    }
  }
  return cached.v;
}
```

이 epoch 비교 덕분에 같은 atom을 *여러 번 읽어도* 한 번만 계산된다. 그래프가 크면 클수록 이 캐싱의 효과가 누적된다.

### 4. write atom의 set은 트랜잭션처럼 batch된다

```ts
const swapAtom = atom(null, (get, set) => {
  set(aAtom, get(bAtom));
  set(bAtom, get(aAtom)); // 이때 get(aAtom)은 갓 set한 값을 반환
});
```

`set` 호출은 즉시 store의 atomStateMap을 갱신하지만, *구독자 알림은 write atom이 끝난 뒤*에 일괄로 일어난다. 그래서 swapAtom 한 번이 "두 번의 리렌더"가 아니라 "한 번의 리렌더"가 된다. Redux의 `dispatch` 한 번 = 리렌더 한 번과 같은 모델이다.

---

## 💻 실전 실험

### 실험 1: 동적 의존성 그래프 확인

```tsx
import { atom, useAtom, useAtomValue, useSetAtom } from 'jotai';

const modeAtom = atom<'a' | 'b'>('a');
const aAtom = atom(0);
const bAtom = atom(100);

const pickAtom = atom((get) => {
  console.log('[pickAtom] read 실행');
  return get(modeAtom) === 'a' ? get(aAtom) : get(bAtom);
});

function Demo() {
  const pick = useAtomValue(pickAtom);
  const setMode = useSetAtom(modeAtom);
  const setA = useSetAtom(aAtom);
  const setB = useSetAtom(bAtom);

  return (
    <>
      <p>pick = {pick}</p>
      <button onClick={() => setMode('a')}>mode a</button>
      <button onClick={() => setMode('b')}>mode b</button>
      <button onClick={() => setA((v) => v + 1)}>a++</button>
      <button onClick={() => setB((v) => v + 1)}>b++</button>
    </>
  );
}
```

콘솔 관찰 포인트:

- mode=a 인 동안 `a++`은 pickAtom 재계산을 일으킨다. `b++`은 일으키지 않는다.
- mode=b로 바꾸면 한 번 재계산. 이후 `a++`은 무시되고 `b++`만 반응한다.

### 실험 2: 액션 atom으로 도메인 트랜잭션 표현

```ts
type Todo = { id: string; text: string; done: boolean };

export const todosAtom = atom<Todo[]>([]);

export const completedCountAtom = atom(
  (get) => get(todosAtom).filter((t) => t.done).length,
);

export const toggleAllAtom = atom(null, (get, set) => {
  const todos = get(todosAtom);
  const allDone = todos.every((t) => t.done);
  set(todosAtom, todos.map((t) => ({ ...t, done: !allDone })));
});
```

```tsx
function ToggleAllButton() {
  const toggle = useSetAtom(toggleAllAtom);
  const count = useAtomValue(completedCountAtom);
  return <button onClick={toggle}>{count}개 완료</button>;
}
```

여러 atom을 *한 번에 일관되게* 갱신하는 트랜잭션이 write atom 한 단위로 표현된다. completedCountAtom은 자동으로 한 번만 다시 평가된다.

### 실험 3: Recoil `selector`와의 비교

Recoil에서 같은 합계 계산은 다음과 같다.

```ts
import { atom, selector } from 'recoil';

const itemsState = atom<CartItem[]>({ key: 'items', default: [] });
const subtotalState = selector({
  key: 'subtotal',
  get: ({ get }) => get(itemsState).reduce((s, i) => s + i.price * i.qty, 0),
});
```

차이점:

| 항목 | Recoil selector | Jotai derived atom |
|---|---|---|
| 식별 | `key` 문자열 필요 | 객체 참조로 자동 |
| 정의 | `atom` / `selector` 분리 | 모두 `atom()` |
| async | 동일 `selector`에서 async 가능 | 동일 `atom()`에서 async 가능 |
| 캐싱 | 내부 캐시 | 내부 epoch 캐시 |
| Suspense | 자동 | 자동 |

본질 모델은 같다. 동적 의존성, 자동 캐싱, async/Suspense 통합. 인터페이스만 다르다.

---

## 📊 리렌더·번들 비교

| 시나리오 | useEffect 동기화 | derived atom |
|---|---|---|
| `items` 변경 → 합계 갱신 | items 리렌더 → effect → setTotal → 추가 리렌더(2회) | items 변경 시 자동 재평가, 1회 리렌더 |
| 합계를 5개 컴포넌트가 본다 | 각자 effect를 쓰면 5번 동기화 | 한 번 계산, 5개 컴포넌트가 같은 캐시값 구독 |
| 합계와 무관한 다른 atom 변경 | 영향 없음 | 영향 없음(의존성에 없으므로) |

derived atom의 가장 큰 이득은 *동기화 코드를 없애는 것*이다. setTotal 호출을 잊어버려서 화면이 어긋나는 부류의 버그가 구조적으로 사라진다.

---

## 🤔 트레이드오프

### 좋은 점

- **단일 진실 공급원**: 합계는 한 번만 정의된다. 어디서 보든 같은 값.
- **자동 캐싱**: 의존 atom이 변하지 않으면 재계산 없음. 의존 atom이 변해도 *값이 같으면* 다음 단계 파생은 재계산되지 않음(epoch + 값 비교 옵션).
- **선언적**: 의존 그래프가 코드에 보인다. effect 체인을 읽지 않아도 데이터 흐름을 따라갈 수 있다.

### 나쁜 점

- **간접성**: "이 값이 왜 변했는가"를 추적하려면 의존 그래프를 거슬러 올라가야 한다. 단계가 깊으면 DevTools 없이 추적이 어렵다.
- **외부 의존 캡처 실수**: read 함수에서 외부 변수에 의존하면 *조용히 stale*된다. 컴파일러는 잡아주지 않는다.
- **순환 의존**: A → B → A 같은 그래프는 즉시 에러. 처음에는 당혹스럽다.

---

## 📌 핵심 정리

- 파생 atom은 *값이 아니라 관계*를 저장한다. `useEffect`로 수동 동기화하던 코드를 구조적으로 제거한다.
- 의존성은 read 함수 실행 시 `get(...)` 호출을 기반으로 *동적으로 수집*된다. 조건부 분기로 의존성이 바뀌면 그래프가 갱신된다.
- write atom은 `atom(null, (get, set, arg) => ...)` 형태로 액션을 표현한다. 여러 set을 한 트랜잭션처럼 묶을 수 있다.
- Recoil `selector`와 Jotai derived atom은 인터페이스만 다른 같은 모델이다(동적 그래프 + epoch 캐싱).
- 캐싱은 의존 atom의 epoch이 변하지 않을 때 유효하다. 외부 변수를 캡처하면 캐시는 stale이 되지 않지만 *재계산도 일어나지 않는다*.

---

## 🤔 생각해볼 문제

**Q1.** `atom((get) => fetch(...))`처럼 read 함수에서 *side effect*를 일으키는 게 왜 위험한가? read 함수가 언제, 몇 번 호출되는지 떠올려 답해 보자.

**Q2.** 두 개의 atom A, B가 있고, A의 read에서 `get(B)`, B의 read에서 `get(A)`를 한다. 무슨 일이 일어나는가? 이것이 grade-school 함수 호출의 무한 재귀와 같은가, 다른가?

**Q3.** write atom 안에서 `set(otherWriteAtom, arg)`를 호출할 수 있다. 이것을 활용해 *명령형 액션 컴포지션*을 만들면 어떤 패턴이 가능한가? Redux의 thunk와 비교해 보자.

> 💡 **해설**
>
> **Q1.** read 함수는 *의존 atom이 변할 때마다, 그리고 첫 구독 시점에* 다시 호출된다. fetch를 넣으면 의존이 변할 때마다 새 요청이 일어나 무한 요청이나 race condition을 만들기 쉽다. async derived atom은 별도 메커니즘(Promise를 throw, 다음 문서 주제)이 있으므로 그쪽을 써야 한다.
>
> **Q2.** Jotai는 read 평가 중 같은 atom에 대한 *재귀적 get*을 감지해 에러를 throw한다. 함수 무한 재귀처럼 스택을 폭주시키지 않는다. 다만 *런타임 감지*이므로 런타임에 그 경로가 실행되어야만 발견된다. 모델링 단계에서 "한 방향의 데이터 흐름"을 유지하는 게 안전하다.
>
> **Q3.** write atom 안에서 다른 write atom을 호출하면 *액션의 액션*을 만들 수 있다. 예: `checkoutAtom`이 내부에서 `validateCartAtom`, `chargeAtom`, `clearCartAtom`을 차례로 호출. Redux thunk와 다른 점은 (1) 의존성 주입 없이 *atom 키로 직접 참조*하고 (2) write 호출은 같은 트랜잭션에 묶여 *리스너 알림이 한 번만 일어난다*는 것이다.

---

<div align="center">

**[⬅️ 이전: 원자 모델](./01-atom-model.md)** | **[🏠 홈으로](../README.md)** | **[다음: 구독 정밀도 ➡️](./03-atom-subscription-precision.md)**

</div>
