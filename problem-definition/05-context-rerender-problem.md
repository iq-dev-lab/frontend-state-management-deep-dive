# prop drilling과 Context — 왜 전역 상태가 필요해지나

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- prop drilling이 진짜로 문제인 이유는 "타이핑이 귀찮음"이 아니다 — 무엇인가?
- `useContext`로 받은 값이 바뀌면 *왜* 모든 소비자가 리렌더되는가? 얕은 비교는 왜 없는가?
- `use-context-selector`는 어떻게 이 문제를 우회하며, 그 한계는 무엇인가?
- Context를 잘게 쪼개는 방법으로 어디까지 갈 수 있고, 어디서 무너지는가?
- 결국 Context가 Zustand/Redux/Jotai의 대체가 될 수 없는 구조적 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제 1: prop drilling — 중간 컴포넌트가 짐꾼이 된다

```typescript
// ❌ user를 쓰는 곳은 깊은 곳의 Avatar지만, 모든 중간 컴포넌트가 user를 들고 다님
function App() {
  const [user, setUser] = useState<User | null>(null);
  return <Layout user={user} />;
}
function Layout({ user }: { user: User | null }) {
  return <Header user={user} />;
}
function Header({ user }: { user: User | null }) {
  return <UserMenu user={user} />;
}
function UserMenu({ user }: { user: User | null }) {
  return <Avatar src={user?.avatarUrl} />;
}
```

문제는 단순히 타이핑이 아니다.

- **중간 컴포넌트의 시그니처가 오염됨** — Layout/Header는 user를 *모르고 싶었지만* 강제로 안다.
- **재사용성 파괴** — Header를 다른 곳에서 쓰려면 user를 어디서든 만들어 넣어야 함.
- **리렌더 전파** — user가 바뀌면 Layout → Header → UserMenu → Avatar 모두 리렌더 (각 단계 props 변경).
- **타입 변경 시 N단계 수정** — user 타입이 바뀌면 모든 중간 시그니처 수정.

### 문제 2: Context로 해결되는 줄 알았다

```typescript
// ✅ prop drilling은 해결
const UserContext = createContext<User | null>(null);

function App() {
  const [user, setUser] = useState<User | null>(null);
  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}
function Avatar() {
  const user = useContext(UserContext);
  return <img src={user?.avatarUrl} />;
}
```

그런데 다음 문제가 생긴다.

```typescript
const AppContext = createContext<{
  user: User | null;
  theme: 'light' | 'dark';
  notifications: Notification[];
  cart: CartItem[];
}>(null!);

function CartIcon() {
  const { cart } = useContext(AppContext);  // ❌ theme이 바뀌어도 리렌더됨
  return <span>{cart.length}</span>;
}
```

Context는 value가 바뀌면 **모든 소비자**를 리렌더한다. value 안의 어떤 필드를 읽었는지 React는 모른다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 큰 Context 하나에 모든 것을 우겨넣기

```typescript
// ❌ App 전체 상태를 한 Context에
const AppContext = createContext<AppState>(null!);

function AppProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const [cart, setCart] = useState<CartItem[]>([]);

  // ❌ 매 렌더 새 객체 → 모든 소비자 매번 리렌더
  return (
    <AppContext.Provider value={{ user, setUser, theme, setTheme, cart, setCart }}>
      {children}
    </AppContext.Provider>
  );
}
```

### Before 2: useMemo로 감싸면 해결될 거라 믿기

```typescript
// ❌ 절반만 맞다
const value = useMemo(
  () => ({ user, setUser, theme, setTheme, cart, setCart }),
  [user, theme, cart],
);
// ✅ 객체 참조 안정성은 확보. 하지만 cart 하나가 바뀌면 여전히 user만 읽는 컴포넌트도 리렌더.
```

useMemo는 "value 객체 자체"의 안정성을 줄 뿐, "그 안의 어떤 필드를 누가 읽었는가"를 React가 알게 해주지 않는다.

### Before 3: Context를 Zustand처럼 selector로 쓰려는 시도

```typescript
// ❌ Context value를 가공해 일부만 반환 — 그래도 리렌더는 막을 수 없음
function useCartCount() {
  const { cart } = useContext(AppContext);
  return cart.length;  // ❌ Context value가 바뀌면 이 hook도 다시 호출됨 (당연)
}
```

`useContext`는 **value 참조 변경**을 기준으로 소비자를 리렌더한다. value 안에서 무엇을 꺼냈는지는 무관하다.

---

## ✨ 올바른 이해와 사용

### After 1: Context를 도메인별로 쪼개기

```typescript
// ✅ 변경 주기가 다른 것은 다른 Context로
const UserContext = createContext<User | null>(null);
const ThemeContext = createContext<'light' | 'dark'>('light');
const CartContext = createContext<CartItem[]>([]);

// theme이 바뀌어도 UserContext 소비자는 영향 없음
```

이게 가장 정직한 정답이지만, Context 개수가 많아지면 Provider hell이 생긴다.

```typescript
<UserProvider>
  <ThemeProvider>
    <CartProvider>
      <NotificationProvider>
        <ToastProvider>
          ...
```

### After 2: state와 dispatch를 분리

```typescript
// ✅ 자주 바뀌는 state는 따로, 안정적인 dispatch는 따로
const StateContext = createContext<AppState>(null!);
const DispatchContext = createContext<Dispatch<Action>>(null!);

function AppProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initial);
  return (
    <DispatchContext.Provider value={dispatch}>
      <StateContext.Provider value={state}>{children}</StateContext.Provider>
    </DispatchContext.Provider>
  );
}

// dispatch만 쓰는 컴포넌트는 state 변경에 리렌더되지 않음
function AddButton() {
  const dispatch = useContext(DispatchContext);
  return <button onClick={() => dispatch({ type: 'INC' })}>+</button>;
}
```

### After 3: use-context-selector로 부분 구독

```typescript
import { createContext, useContextSelector } from 'use-context-selector';

const AppContext = createContext<AppState>(null!);

function CartIcon() {
  const cartLength = useContextSelector(AppContext, (s) => s.cart.length);
  // ✅ cart.length가 바뀔 때만 리렌더 (theme이 바뀌어도 무관)
  return <span>{cartLength}</span>;
}
```

### After 4: 진짜로 상태 라이브러리가 필요한 시점을 인정하기

```typescript
// ✅ Zustand — Context + Provider 없이, 글로벌 store + selector
import { create } from 'zustand';

const useAppStore = create<AppState>((set) => ({
  user: null,
  theme: 'light',
  cart: [],
  setUser: (u) => set({ user: u }),
}));

function CartIcon() {
  const cartLength = useAppStore((s) => s.cart.length);
  return <span>{cartLength}</span>;
}
```

---

## 🔬 내부 동작 원리

### 1. Context의 진짜 동작 — Provider · Consumer · Fiber

```
Provider fiber는 value를 들고 있고
consumer fiber는 dependency 리스트에 등록되어 있다.

value가 변경되면:
  1. Provider fiber가 자식 트리를 순회
  2. 자신의 Context를 구독하는 fiber를 dependency 리스트로 발견
  3. 그 fiber들을 모두 dirty 표시
  4. 정상 reconciliation 흐름 → 모두 리렌더
```

React가 *얕은 비교를 하지 않는* 이유: value의 일부가 같은지 다른지를 어떻게 정의할지 알 수 없기 때문이다. value는 임의 타입이고, 동등성 정의는 사용자만 안다.

`useContext`는 사실상 "이 Context의 *전체* value를 구독한다"는 뜻이다.

### 2. Provider value 참조와 useMemo

```typescript
// useMemo 없이
function Provider({ children }: { children: ReactNode }) {
  const [a, setA] = useState(0);
  // 매 렌더 새 객체 생성
  return <Ctx.Provider value={{ a, setA }}>{children}</Ctx.Provider>;
}
```

부모가 리렌더될 때마다 `{ a, setA }`가 새 참조 → React가 "value 변경됨"으로 판단 → 모든 소비자 리렌더. `useMemo`는 이 시나리오를 막는다.

```typescript
const value = useMemo(() => ({ a, setA }), [a]);
```

하지만 `a`가 실제로 바뀌면 새 객체 생성 → 모든 소비자 리렌더. 이게 Context의 본질적 한계다.

### 3. use-context-selector의 트릭

```typescript
// 개념적 구현
function createContext<T>(initial: T) {
  let value = initial;
  const listeners = new Set<(v: T) => void>();

  const Provider = ({ value: newValue, children }: { value: T; children: ReactNode }) => {
    if (newValue !== value) {
      value = newValue;
      listeners.forEach((l) => l(newValue));  // 모든 listener에 변경 알림
    }
    // 단, listener 안에서 selector 결과를 비교 → 같으면 리렌더 안 시킴
    return children;
  };

  return { Provider, _listeners: listeners, _getValue: () => value };
}

function useContextSelector<T, S>(ctx: Context<T>, selector: (v: T) => S): S {
  const [, force] = useReducer((x: number) => x + 1, 0);
  const lastSelected = useRef<S>();
  lastSelected.current = selector(ctx._getValue());

  useEffect(() => {
    const listener = (v: T) => {
      const next = selector(v);
      if (!Object.is(next, lastSelected.current)) {
        lastSelected.current = next;
        force();  // 결과가 바뀌었을 때만 리렌더
      }
    };
    ctx._listeners.add(listener);
    return () => ctx._listeners.delete(listener);
  }, [ctx, selector]);

  return lastSelected.current!;
}
```

핵심: React의 Context 전파를 우회하고 자체 pubsub를 구축해 selector 결과로 거름. 이게 use-context-selector의 본질.

### 4. use-context-selector의 한계

1. **Concurrent rendering 호환성**: React 내부 Context 전파를 우회하기 때문에 tearing 위험이 있다 (라이브러리가 useSyncExternalStore로 대응했지만 미묘한 케이스 존재).
2. **트리 전파의 자연스러움 상실**: React의 Context는 트리에 따라 자연스럽게 override 가능. 자체 pubsub은 이 모델을 따라가지 못함.
3. **표준이 아님**: 외부 의존성. React 팀이 같은 기능을 제안했지만 RFC 단계에 머물러 있음.

### 5. Context로 상태 라이브러리를 만들 수 있나?

이론적으로 가능하다. Zustand의 `createStore` 결과를 Context에 넣고 useSyncExternalStore로 구독하면 된다.

```typescript
const StoreContext = createContext<StoreApi<AppState>>(null!);

function Provider({ children }: { children: ReactNode }) {
  const storeRef = useRef<StoreApi<AppState>>();
  if (!storeRef.current) storeRef.current = createStore<AppState>(...);
  return <StoreContext.Provider value={storeRef.current}>{children}</StoreContext.Provider>;
}

function useAppStore<S>(selector: (s: AppState) => S): S {
  const store = useContext(StoreContext);
  return useSyncExternalStore(store.subscribe, () => selector(store.getState()));
}
```

이게 사실 Zustand의 "Context와 함께 쓰는 패턴" 자체다. 핵심 통찰: **Context는 store의 *인스턴스를 트리에 주입*하는 데 쓰고, 구독은 store 자체가 한다**. value가 store 인스턴스(불변 참조)이므로 Context value는 절대 안 바뀌고, 모든 변경은 selector + useSyncExternalStore 경로로 흐른다.

### 6. 왜 Context만으로는 라이브러리가 안 되나

위 패턴에서 보듯, **Context는 store 인스턴스 전달 채널**일 뿐이다. 진짜 일(구독, selector, 부분 갱신, equality 비교, batch)은 모두 별도 인프라가 한다. 그래서 "Context로 충분하다"는 표현은 다음 중 하나를 의미한다.

- 정말로 자주 안 바뀌는 값(테마, locale, 인증된 사용자)이라 리렌더가 문제되지 않음.
- 트리가 작아서 전체 리렌더가 측정 가능한 문제가 아님.

그 이상의 시나리오에서는 selector 모델이 필요하고, 그게 곧 상태 라이브러리다.

---

## 💻 실전 실험

### 실험 1: Context가 모든 소비자를 리렌더함을 확인

```typescript
const Ctx = createContext<{ a: number; b: number }>({ a: 0, b: 0 });

function ReadA() {
  const { a } = useContext(Ctx);
  console.count('ReadA');
  return <div>a={a}</div>;
}
function ReadB() {
  const { b } = useContext(Ctx);
  console.count('ReadB');
  return <div>b={b}</div>;
}

function App() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  const value = useMemo(() => ({ a, b }), [a, b]);
  return (
    <Ctx.Provider value={value}>
      <button onClick={() => setA((x) => x + 1)}>a+</button>
      <button onClick={() => setB((x) => x + 1)}>b+</button>
      <ReadA />
      <ReadB />
    </Ctx.Provider>
  );
}
```

`a`만 늘려도 `ReadB`가 매번 함께 호출됨. memo로 감싸도 props가 없으니 의미 없음.

### 실험 2: use-context-selector로 부분 구독

```typescript
import { createContext, useContextSelector } from 'use-context-selector';

const Ctx = createContext<{ a: number; b: number }>({ a: 0, b: 0 });

function ReadA() {
  const a = useContextSelector(Ctx, (s) => s.a);
  console.count('ReadA');
  return <div>a={a}</div>;
}
// 이제 a가 바뀔 때만 ReadA가 리렌더됨
```

### 실험 3: state와 dispatch 분리의 효과

```typescript
const StateCtx = createContext<State>(null!);
const DispatchCtx = createContext<Dispatch<Action>>(null!);

function Provider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initial);
  return (
    <DispatchCtx.Provider value={dispatch}>
      <StateCtx.Provider value={state}>{children}</StateCtx.Provider>
    </DispatchCtx.Provider>
  );
}

function AddButton() {
  const dispatch = useContext(DispatchCtx);
  console.count('AddButton');  // state가 아무리 바뀌어도 1
  return <button onClick={() => dispatch({ type: 'INC' })}>+</button>;
}
```

`dispatch`는 `useReducer`가 매 렌더 같은 참조를 보장하므로 `DispatchCtx`의 value는 영원히 안정. `AddButton`은 절대 리렌더되지 않는다.

### 실험 4: Context + Zustand 패턴

```typescript
import { createStore, useStore } from 'zustand';

const StoreCtx = createContext<ReturnType<typeof createMyStore> | null>(null);

function createMyStore() {
  return createStore<{ count: number; inc: () => void }>((set) => ({
    count: 0,
    inc: () => set((s) => ({ count: s.count + 1 })),
  }));
}

function Provider({ children }: { children: ReactNode }) {
  const ref = useRef<ReturnType<typeof createMyStore>>();
  if (!ref.current) ref.current = createMyStore();
  return <StoreCtx.Provider value={ref.current}>{children}</StoreCtx.Provider>;
}

function Counter() {
  const store = useContext(StoreCtx)!;
  const count = useStore(store, (s) => s.count);
  return <button onClick={() => store.getState().inc()}>{count}</button>;
}
```

여러 인스턴스의 store가 필요할 때(예: 모달마다 독립된 store) 이 패턴이 유용.

---

## 📊 리렌더·번들 비교

```
1000개 컴포넌트가 거대 Context를 구독, 그 중 1개 필드가 바뀜

방식                             리렌더된 컴포넌트
─────────────────────────────  ───────────────────
useContext (얕은 비교 없음)        1000
Context 도메인 분리 (10개)         100 (해당 도메인만)
use-context-selector             1 (그 필드 읽은 것만)
Zustand selector                 1
Jotai atom                       1
```

```
Provider 깊이 vs 가독성

방식                        Provider 깊이    selector
─────────────────────────  ──────────────  ──────────
하나의 거대한 Context        1               불가
도메인별 Context (10개)      10              불가
use-context-selector        1               가능
Zustand                     0 (root)        가능
```

---

## 🤔 트레이드오프

**✅ Context를 그대로 쓰기**

- React 표준, 외부 의존성 0
- SSR/Concurrent 호환 보장
- 학습 곡선 최소

**❌ Context를 그대로 쓰기**

- 부분 구독 불가 — value 변경 시 모든 소비자 리렌더
- value 객체 안정성을 사용자가 직접 관리 (useMemo)
- 잘게 쪼개면 Provider hell

**✅ use-context-selector**

- Context 인터페이스 유지하며 selector 도입
- API 단순

**❌ use-context-selector**

- 외부 라이브러리
- 미묘한 concurrent 케이스
- 사실상 Zustand와 같은 모델이라면 Zustand를 쓰는 게 낫다

**✅ 상태 라이브러리 (Zustand/Jotai/Redux)**

- selector + bailout이 표준
- DevTools, middleware 등 생태계
- Context 깊이 없음

**❌ 상태 라이브러리**

- 의존성 추가
- 전역 인스턴스 → 테스트/SSR 시 격리 주의

---

## 📌 핵심 정리

```
prop drilling의 진짜 문제:
  - 중간 컴포넌트 시그니처 오염 → 재사용성 파괴
  - 깊이만큼 리렌더 전파

Context는 prop drilling은 해결하지만:
  - value 참조 변경 시 *모든* 소비자 리렌더
  - 얕은 비교 없음 (value 타입을 React가 모르므로)
  - 부분 구독 불가

해결 방향 4가지:
  1. Context 도메인별 쪼개기 (자연스럽지만 Provider hell)
  2. state/dispatch 분리 (간단, 부분적 효과)
  3. use-context-selector (selector 도입)
  4. 상태 라이브러리 + 필요 시 Context로 인스턴스 주입 (표준)

핵심 통찰:
  Context는 "값을 트리에 주입하는 채널"이지
  "상태 라이브러리"가 아니다.
  진짜 상태 관리는 selector + 부분 구독 + bailout 인프라가 필요하다.
```

---

## 🤔 생각해볼 문제

**Q1.** 인증된 사용자 정보처럼 "거의 안 바뀌는" 데이터를 Context로만 다루는 것은 괜찮은가? 어떤 측정 기준으로 결정해야 하나?

**Q2.** `<Provider value={{ a, b }} />`에서 useMemo로 감싸도 a가 바뀌면 모든 소비자가 리렌더된다. 그럼 useMemo는 무엇을 위한 것인가?

**Q3.** Context와 상태 라이브러리를 함께 쓰는 "Context로 store 인스턴스 주입" 패턴은 어떤 시나리오에서 가치가 있나?

> 💡 **해설**
>
> **Q1.** 일반적으로 OK. 기준: ① 변경 빈도(분당 1회 미만이면 무시 가능 수준), ② 소비자 수(수십 개 미만이면 무시 가능), ③ 소비자의 렌더 비용(가벼우면 무시 가능). React Profiler로 측정해 commit duration이 4ms 안에 들어오면 신경 안 써도 된다. 인증 사용자, 테마, locale은 거의 항상 Context로 충분.
>
> **Q2.** useMemo는 "**부모가 리렌더되어도 같은 값이면 value 참조를 유지**"하는 역할. 즉 a/b가 모두 그대로인데 부모만 리렌더된 케이스에서 소비자 리렌더를 막는다. 실제로 a나 b가 바뀐 경우는 어차피 알림이 필요하므로 useMemo로도 못 막는다.
>
> **Q3.** ① **모달/위젯마다 독립된 store 인스턴스가 필요할 때** — 같은 컴포넌트를 한 페이지에 여러 개 띄우는데 각자 자기 상태를 가져야 함. ② **테스트 격리** — 전역 싱글톤은 테스트 간 누수가 있음. Provider로 매 테스트 새 인스턴스 주입. ③ **마이크로 프론트엔드** — 각 앱이 자기 store를 가짐. 글로벌 싱글톤 Zustand로 충분한 경우엔 굳이 Context를 쓸 필요 없다.

---

<div align="center">

**[⬅️ 이전: 리렌더와 상태](./04-state-to-rerender.md)** | **[🏠 홈으로](../README.md)** | **[다음: Flux 아키텍처 ➡️](../flux-redux-unidirectional/01-flux-architecture.md)**

</div>
