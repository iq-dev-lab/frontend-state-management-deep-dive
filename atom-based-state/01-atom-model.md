# 원자 모델 — 작은 상태 단위 · 상향식 구성

---

## 🎯 핵심 질문

1. `atom(initialValue)`이 만드는 *최소 상태 단위*란 무엇이고, 왜 그것을 "원자"라고 부르는가?
2. Redux의 *하향식(top-down) 단일 store*와 Jotai/Recoil의 *상향식(bottom-up) atom 조립*은 어떻게 다른가?
3. `useAtom`은 `useState`처럼 보이는데, 그 둘의 본질적 차이는 무엇인가?
4. Jotai 내부의 `AtomState` Map은 atom 값을 어떻게 저장하고 컴포넌트에 전달하는가?
5. 상태를 작은 단위로 쪼개는 일은 항상 좋은 일인가, 아니면 어떤 비용을 동반하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 단일 store는 한 가지 큰 그릇이다

Redux로 중간 규모 앱을 만들어 본 사람이라면 한 번쯤 이런 경험을 한다.

- 새 기능 하나를 추가하면 `rootReducer` 어딘가에 새 슬라이스를 끼워 넣어야 한다.
- 그 슬라이스에 대응하는 액션 타입, 액션 생성자, 셀렉터를 *별도 파일*에 만든다.
- 상태 그래프 전체가 *하나의 모양*을 가지므로, 작은 변화도 전역 변화의 일부로 다뤄야 한다.

이 모델은 *상태의 모양을 먼저 설계*하고 그 안에 컴포넌트를 끼워 맞추는 **하향식**이다. 좋은 점은 명확하다. 모든 상태가 한 곳에 있고, 직렬화·재현·디버깅이 쉽다. 나쁜 점도 명확하다. 작은 상태를 만들기 위해 큰 골격을 먼저 갖춰야 한다.

원자 기반 라이브러리(Recoil, Jotai)는 이 전제를 뒤집는다. 상태를 *처음부터 작게 정의*하고, 필요해질 때마다 *조립*한다. 가게 전체 진열대를 먼저 그리는 게 아니라, 진열대 위에 *물건 하나*를 먼저 올려 두는 식이다.

```ts
// 가게 전체 도면 없이, 그냥 '물건 하나'를 먼저 만든다
import { atom } from 'jotai';

const countAtom = atom(0);
```

이 한 줄이 chapter 5 전체의 출발점이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: atom을 "그냥 가벼운 useState"로 오해

#### ❌ 오해 1 — atom을 컴포넌트 내부에서 만들기

```tsx
// ❌ 이렇게 하면 매 렌더마다 새 atom이 만들어진다
function Counter() {
  const countAtom = atom(0); // 매번 새 atom
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

`atom()`은 *상태를 담는 그릇의 정의*이다. 컴포넌트 안에서 매번 만들면 매 렌더마다 *다른 그릇*이 되어, 이전 값이 유지되지 않는다. atom은 모듈 스코프에 한 번만 정의해야 한다.

#### ❌ 오해 2 — atom 하나에 거대 객체를 넣고 통째로 갱신

```tsx
// ❌ Redux 슬라이스를 그대로 atom으로 옮긴 형태
const userStateAtom = atom({
  profile: { name: '', email: '', avatar: '' },
  settings: { theme: 'light', locale: 'ko' },
  notifications: { unread: 0, items: [] },
});

function ThemeToggle() {
  const [user, setUser] = useAtom(userStateAtom);
  // theme만 바꾸고 싶은데 user 전체를 복제해야 한다
  return (
    <button
      onClick={() =>
        setUser({
          ...user,
          settings: { ...user.settings, theme: 'dark' },
        })
      }
    >
      {user.settings.theme}
    </button>
  );
}
```

atom의 핵심 이점은 *작게 쪼개기*인데, 단일 거대 객체로 쓰면 Redux의 단점(전체 복제, 무관한 리렌더)을 그대로 가져오면서 Redux의 장점(통합 디버깅)을 잃는다.

#### ❌ 오해 3 — atom을 import해서 직접 값을 읽으려는 시도

```tsx
// ❌ atom은 '키'일 뿐, 값을 직접 들고 있지 않다
import { countAtom } from './atoms';

function logCount() {
  console.log(countAtom.value); // undefined — 그런 속성은 없다
}
```

`countAtom`은 값을 보관하는 객체가 아니다. *어떤 상태인가를 식별하는 키*이다. 실제 값은 `Provider`(또는 기본 `store`) 내부의 `AtomState` Map에 보관된다. 값을 읽으려면 hook(`useAtomValue`)이나 명시적 `store.get(atom)`이 필요하다.

---

## ✨ 올바른 이해와 사용

### After: atom = 작은 정의 + 공유된 상태 슬롯

atom의 정신적 모델은 두 층으로 분리하면 명확해진다.

| 층 | 무엇인가 | 어디 있는가 |
|---|---|---|
| **atom 정의** | "이 상태는 이런 초깃값, 이렇게 계산된다"는 *레시피* | 모듈 스코프(import/export) |
| **atom 값** | 그 레시피로 만들어진 *실제 현재 값* | `store` 내부의 `Map<atom, atomState>` |

```tsx
// atoms.ts — 정의는 모듈 스코프에 한 번
import { atom } from 'jotai';

export const themeAtom = atom<'light' | 'dark'>('light');
export const localeAtom = atom<'ko' | 'en'>('ko');
export const unreadCountAtom = atom(0);
```

```tsx
// ThemeToggle.tsx
import { useAtom } from 'jotai';
import { themeAtom } from './atoms';

function ThemeToggle() {
  const [theme, setTheme] = useAtom(themeAtom);
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      {theme}
    </button>
  );
}
```

```tsx
// LocaleSwitch.tsx
import { useAtom } from 'jotai';
import { localeAtom } from './atoms';

function LocaleSwitch() {
  const [locale, setLocale] = useAtom(localeAtom);
  // ThemeToggle이 setTheme을 호출해도 이 컴포넌트는 리렌더되지 않는다
  return (
    <select value={locale} onChange={(e) => setLocale(e.target.value as 'ko' | 'en')}>
      <option value="ko">한국어</option>
      <option value="en">English</option>
    </select>
  );
}
```

핵심은 두 가지다.

1. **상향식 조립**: `themeAtom`, `localeAtom`, `unreadCountAtom`은 서로 무관하다. 전체 store 모양을 먼저 정의하지 않았다. 필요한 만큼만 만들고, 컴포넌트가 *자신이 쓸 atom만* 구독한다.
2. **공유된 슬롯**: `useState(0)`은 컴포넌트 인스턴스마다 *서로 다른 슬롯*을 갖지만, `useAtom(unreadCountAtom)`은 모든 호출 지점이 *같은 슬롯*을 본다. atom 하나가 곧 하나의 공유 변수다.

---

## 🔬 내부 동작 원리

### 1. atom() — 사실은 그냥 객체 하나를 만든다

Jotai 소스에서 `atom()`의 본질은 의외로 단순하다.

```ts
// jotai 내부(요약)
let keyCount = 0;

export function atom<Value>(initialValue: Value) {
  const config: Atom<Value> = {
    toString: () => `atom${++keyCount}`,
    read: (get) => get(config), // primitive atom의 기본 read
    init: initialValue,
  };
  return config;
}
```

`atom()`이 만드는 것은 *어떤 슬롯을 가리키는 키 객체*다. 값을 갖고 있지 않다. JavaScript에서 객체 자체가 고유 식별자이므로, 이 객체의 참조를 `Map`의 키로 쓰면 atom마다 별도 슬롯이 생긴다.

### 2. store — atom과 값을 잇는 Map

`createStore()`(또는 기본 store)는 내부에 두 가지 핵심 자료구조를 유지한다.

```ts
// jotai 내부(요약)
type AtomState<Value> = {
  v?: Value;           // 현재 값
  e?: unknown;         // 에러
  d: Map<Atom<any>, number>; // 이 atom이 의존하는 다른 atom들 (epoch와 함께)
  n: number;           // 변경 카운터(epoch)
};

function createStore() {
  const atomStateMap = new WeakMap<Atom<any>, AtomState<any>>();
  const mountedMap = new Map<Atom<any>, Mounted>(); // 구독 중인 atom과 리스너
  // ...
}
```

- `atomStateMap`은 atom 객체를 키로 그 atom의 *현재 값과 의존성*을 보관한다. WeakMap이므로 atom이 더 이상 참조되지 않으면 자동으로 정리된다.
- `mountedMap`은 *현재 컴포넌트가 구독 중인* atom만 추적한다. 어느 atom이 누구를 깨워야 하는지의 정보다.

```
컴포넌트 A: useAtom(themeAtom)     ┐
컴포넌트 B: useAtom(themeAtom)     ├─► mountedMap.get(themeAtom).listeners
컴포넌트 C: useAtom(localeAtom)    ┘   = [리스너A, 리스너B]
```

`themeAtom`이 변경되면 `mountedMap.get(themeAtom).listeners`만 호출된다. C는 깨어나지 않는다.

### 3. useAtom — useSyncExternalStore의 얇은 래퍼

`useAtom(themeAtom)`은 본질적으로 다음과 같다.

```ts
// 매우 단순화한 useAtom
function useAtom<V>(anAtom: Atom<V>) {
  const store = useStore(); // Provider 또는 기본 store

  const value = useSyncExternalStore(
    (onChange) => store.sub(anAtom, onChange), // 구독
    () => store.get(anAtom),                   // 현재 값
    () => store.get(anAtom),                   // 서버 값
  );

  const setValue = useCallback(
    (v: V) => store.set(anAtom, v),
    [store, anAtom],
  );

  return [value, setValue] as const;
}
```

`useSyncExternalStore`는 React 18의 외부 store 구독 hook이다. `store.sub(anAtom, onChange)`로 *해당 atom*에만 리스너를 단다. 그래서 `useAtom`은 *useState처럼 보이지만 외부 store를 구독*한다는 점이 본질적 차이다.

```
useState        : 각 컴포넌트 인스턴스 안의 fiber 내부 슬롯
useAtom         : 외부 store(Map)의 슬롯 + useSyncExternalStore 구독
```

---

## 💻 실전 실험

### 실험 1: atom 하나 = 슬롯 하나임을 확인

```tsx
// atoms.ts
import { atom } from 'jotai';
export const countAtom = atom(0);
```

```tsx
// App.tsx
import { useAtom } from 'jotai';
import { countAtom } from './atoms';

function CounterA() {
  const [c, setC] = useAtom(countAtom);
  return <button onClick={() => setC(c + 1)}>A: {c}</button>;
}

function CounterB() {
  const [c, setC] = useAtom(countAtom);
  return <button onClick={() => setC(c + 1)}>B: {c}</button>;
}

export default function App() {
  return (
    <>
      <CounterA />
      <CounterB />
    </>
  );
}
```

A의 버튼을 누르면 B의 숫자도 함께 올라간다. 같은 atom을 가리키므로 *같은 슬롯*이다. `useState(0)`이었다면 A와 B가 독립적이었을 것이다.

### 실험 2: Provider로 슬롯을 분리

같은 atom을 *서로 다른 트리에서 독립적으로* 쓰고 싶다면 `Provider`를 쓴다.

```tsx
import { Provider, useAtom } from 'jotai';
import { countAtom } from './atoms';

function Counter() {
  const [c, setC] = useAtom(countAtom);
  return <button onClick={() => setC(c + 1)}>{c}</button>;
}

export default function App() {
  return (
    <>
      <Provider>
        <Counter /> {/* store 1 */}
      </Provider>
      <Provider>
        <Counter /> {/* store 2, 독립 */}
      </Provider>
    </>
  );
}
```

같은 `countAtom`인데 두 Counter가 독립적으로 카운트된다. atom은 *키*일 뿐이고 *어느 store의 슬롯을 보느냐*는 Provider 트리가 결정한다.

### 실험 3: atom을 컴포넌트 안에서 만들면 생기는 일

```tsx
// ❌ 안티패턴 재현
function BrokenCounter() {
  const localAtom = atom(0); // 매 렌더 새 atom
  const [c, setC] = useAtom(localAtom);
  return <button onClick={() => setC(c + 1)}>{c}</button>;
}
```

버튼을 눌러도 값이 0에 머문다. setC가 호출되면 리렌더가 일어나고, 리렌더에서 *새로운 `localAtom`*이 만들어져 초깃값 0을 다시 가져오기 때문이다. 만약 의도적으로 컴포넌트 인스턴스 단위의 atom이 필요하다면 `useMemo`로 atom 자체를 메모해야 한다.

```tsx
function ScopedCounter() {
  const localAtom = useMemo(() => atom(0), []);
  const [c, setC] = useAtom(localAtom);
  return <button onClick={() => setC(c + 1)}>{c}</button>;
}
```

---

## 📊 리렌더·번들 비교

상태 3개(테마, 로케일, 미읽음 수)와 그것을 각각 쓰는 컴포넌트 3개를 가정해 보자.

| 접근 | 상태 정의 위치 | `theme` 변경 시 리렌더 |
|---|---|---|
| **Redux 단일 store** | rootReducer에 통합 | 셀렉터를 정확히 분리하면 ThemeView만 |
| **Context 객체 하나** | `{theme, locale, unread}` 통째로 Context | 세 컴포넌트 모두 |
| **atom 3개** | `themeAtom`, `localeAtom`, `unreadAtom` 따로 | ThemeView 1개만 |

번들 크기(gzip, 2026년 기준 대략치):

| 라이브러리 | 코어 |
|---|---|
| Jotai 2.x | ~3 KB |
| Recoil 0.7 (메인테넌스 모드) | ~22 KB |
| Redux Toolkit | ~12 KB(+ react-redux) |

Jotai가 작은 이유는 atom의 식별·구독·전파에 필요한 최소한만 담기 때문이다. 미들웨어, devtools, 영속화는 *옵션 패키지*로 분리되어 있다.

---

## 🤔 트레이드오프

### 좋은 점

- **점진적 도입**: 한 페이지의 한 상태부터 atom으로 옮길 수 있다. rootReducer 같은 진입 장벽이 없다.
- **자연스러운 코드 분할**: atom 정의가 그 atom을 쓰는 기능 모듈 옆에 살 수 있다. 동적 import로 atom 자체도 lazy load 가능하다.
- **공유와 격리의 양립**: 같은 atom을 전역으로 공유하다가, Provider 한 줄로 트리 단위 격리로 전환할 수 있다.

### 나쁜 점

- **단일 진실 공급원의 부재**: 어떤 atom이 존재하는지 한눈에 보이지 않는다. "이 상태가 어디 정의돼 있지?"를 찾아 다녀야 한다.
- **타입 추적의 분산**: 100개의 atom은 100개의 작은 타입이다. 도메인 모델이 한 곳에 모이지 않는다.
- **DevTools 빈약**: Redux DevTools 수준의 시간 여행·액션 로그는 옵션 패키지(jotai-devtools)에서만 부분적으로 제공된다.

---

## 📌 핵심 정리

- `atom(initialValue)`는 *값을 담지 않는 키 객체*다. 실제 값은 `store`의 `Map`에 저장된다.
- Redux가 *전체 상태의 모양을 먼저 그리는 하향식*이라면, atom 모델은 *작은 슬롯부터 만드는 상향식*이다.
- `useAtom`은 `useState`처럼 보이지만 *외부 store를 `useSyncExternalStore`로 구독*하므로 같은 atom을 쓰는 모든 컴포넌트가 *같은 슬롯*을 공유한다.
- atom은 모듈 스코프에 정의해야 한다. 컴포넌트 내부에서 매번 만들면 매 렌더마다 다른 atom이 된다.
- 분산된 정의는 유연성을 주지만, *상태의 전체 그림을 잃기 쉽다*. 이 트레이드오프는 chapter 5의 마지막 문서에서 다시 다룬다.

---

## 🤔 생각해볼 문제

**Q1.** Redux로 만든 앱을 한 번에 Jotai로 옮기지 않고 *점진적으로* 마이그레이션한다면 어떤 순서가 합리적일까? 가장 먼저 옮길 후보 상태의 특성은?

**Q2.** `useState`로 충분한 상태와 `atom`으로 만들어야 할 상태를 가르는 기준은 무엇인가? "공유"라는 한 단어 너머의 기준을 고민해 보자.

**Q3.** atom을 모듈 스코프에 export 하는 방식은 사실상 "atom = 전역 변수"다. 이게 testability에 어떤 영향을 주며, `Provider`는 그 문제를 어떻게 완화하는가?

> 💡 **해설**
>
> **Q1.** *부분 트리에서만 쓰이는 상태*, *Redux 슬라이스 안에서 다른 슬라이스와 거의 상호작용하지 않는 상태*, *서버 fetch 결과를 일시적으로 캐싱하는 상태* 순으로 옮기는 게 안전하다. 이런 상태는 단일 store 통합의 이득이 적어서 떼어내도 손해가 작다. 반대로 *여러 슬라이스가 함께 업데이트되는 도메인 트랜잭션*은 가장 마지막에 옮기는 게 좋다.
>
> **Q2.** "공유"가 필요한지 외에도 두 가지를 본다. (1) *컴포넌트 인스턴스 수명을 넘어 유지되어야 하는가?* — 페이지 이동 후 돌아왔을 때도 보존되어야 하면 atom. (2) *여러 곳에서 동시에 *써야* 하는가?* — 읽기만 한다면 props로 충분할 수도 있다. 단순히 "두 컴포넌트가 본다"만으로 atom을 만들면 분산 비용이 늘어난다.
>
> **Q3.** 모듈 스코프 atom은 테스트 간 *오염*이 일어날 수 있다. 한 테스트가 `set(countAtom, 5)`로 바꾼 값이 다른 테스트에 남는다. `Provider`로 각 테스트를 감싸면 *그 트리만의 store*가 만들어져 격리된다. 더 명시적으로는 `createStore()`로 store 인스턴스를 만들고 `Provider store={store}`로 주입하면 setup/teardown이 깔끔해진다.

---

<div align="center">

**[⬅️ 이전: 트레이드오프 — 디버깅](../proxy-based-tracking/05-tradeoffs-debugging.md)** | **[🏠 홈으로](../README.md)** | **[다음: 파생 원자 ➡️](./02-derived-atoms.md)**

</div>
