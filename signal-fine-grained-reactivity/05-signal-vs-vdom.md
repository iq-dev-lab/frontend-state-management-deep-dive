# Signal vs VDOM — React가 Signal을 안 쓴 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Signal의 세밀함이 *컴파일러*를 요구하는 이유는 무엇인가? 런타임만으로는 왜 부족한가?
- React의 "컴포넌트 함수를 통째로 재실행한다"는 모델과 Signal의 "변경된 표현식만 재실행한다"는 모델이 *왜* 양립 불가능한가?
- React Compiler(이전 명칭 React Forget)는 같은 문제를 어떻게 *다른 방향*으로 푸는가?
- `useSyncExternalStore`로 외부 Signal을 React에 연결하면, 그 시점부터 어떤 정밀도를 잃는가?
- Vue 3의 reactivity가 Signal 계열로 분류되는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 코드, 다른 비용

```tsx
// React
function Profile() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Profile</h1>
      <p>Count: {count}</p>
    </div>
  );
}
// setCount 호출 → Profile 함수 전체 재실행 → <h1>, <p> 모두 재계산 → diff
```

```tsx
// Solid
function Profile() {
  const [count, setCount] = createSignal(0);
  return (
    <div>
      <h1>Profile</h1>
      <p>Count: {count()}</p>
    </div>
  );
}
// setCount 호출 → <p>의 textNode 하나만 갱신, <h1>은 손도 안 댐
// Profile 함수는 마운트 시 *한 번*만 실행됨
```

Solid에서 `Profile` 함수는 **마운트 시 한 번** 실행됩니다. 함수가 반환하는 것은 *JSX 트리*가 아니라 *실제 DOM 노드*입니다. `count()`가 읽힌 자리에 effect가 설치되고, setCount가 호출되면 그 effect만 실행되어 해당 textNode를 직접 갱신합니다.

이 차이는 단순한 최적화가 아니라 **모델 자체의 분기**입니다. 그리고 React가 Signal을 도입할 수 없는 *구조적 이유*가 됩니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: "React에 Signal 라이브러리를 쓰면 똑같이 빨라진다"

```tsx
// ❌ Preact Signals를 React에서 쓰는데 세밀 반응성을 기대
import { signal } from '@preact/signals-react';

const count = signal(0);

function Profile() {
  console.count('Profile render');
  return (
    <div>
      <h1>Profile</h1>
      <p>Count: {count.value}</p>
    </div>
  );
}
// count.value++ → Profile render: 2 (재실행됨!)
```

`@preact/signals-react`는 Babel/SWC 플러그인이 있어야 *함수 컴포넌트의 재실행 없이* 텍스트만 갱신할 수 있습니다. 플러그인 없이 쓰면 그냥 `useSyncExternalStore` 래퍼 수준의 정밀도(컴포넌트 단위 리렌더)에 머뭅니다.

### Before 2: "Signal로 바꾸면 useMemo가 다 필요 없어진다"

```tsx
// ❌ React에서 Signal 라이브러리를 도입했다고 useMemo를 제거
function ExpensiveCalc() {
  const items = useItemsSignal();
  const total = items.value.reduce((a, b) => a + b.price, 0);
  // → React는 여전히 컴포넌트 전체를 재실행함
  // → reduce는 매 렌더마다 다시 호출됨
  return <div>{total}</div>;
}
```

React 모델 위에서는 Signal을 써도 **컴포넌트 함수 재실행 횟수**는 동일합니다. 줄어드는 것은 자식 컴포넌트의 props 변경 전파 정도이고, 본인 함수의 비싼 계산은 여전히 `useMemo`가 필요합니다.

### Before 3: "Solid는 React의 상위 호환이다"

```tsx
// ❌ Solid에서 React처럼 컴포넌트 함수에 의존
function Counter() {
  const [count, setCount] = createSignal(0);

  // ⚠️ 함수는 마운트 시 한 번만 실행됨!
  console.log('렌더링 중'); // 매 변경마다 출력될 거라 기대 → 1번만 출력

  if (count() > 5) {  // ⚠️ 이 조건은 마운트 시 한 번만 평가됨
    return <div>Over!</div>;
  }
  return <div>{count()}</div>;
}
```

Solid의 컴포넌트는 React 컴포넌트가 아닙니다. **마운트 함수**일 뿐 매 변경마다 재실행되는 함수가 아닙니다. 조건부 렌더링은 `<Show when={count() > 5}>`로 해야 합니다.

---

## ✨ 올바른 이해와 사용

### After 1: 두 모델의 본질적 차이를 받아들이기

```
React 모델:
  컴포넌트 = (props, state) → VDOM
  state 변경 → 함수 재실행 → 새 VDOM 트리 → diff → DOM 패치

Solid 모델:
  컴포넌트 = (props) → DOM 노드 (단 1회)
  signal 변경 → 등록된 effect 실행 → DOM 직접 갱신
```

서로 다른 *언어*에 가깝습니다. React 사고방식으로 Solid를, Solid 사고방식으로 React를 쓰면 안 됩니다.

### After 2: React에서 Signal의 현실적 활용

```tsx
// React 18 — useSyncExternalStore로 Signal 연결
import { signal } from '@preact/signals-core';
import { useSyncExternalStore } from 'react';

const countSignal = signal(0);

function useSignal<T>(s: Signal<T>): T {
  return useSyncExternalStore(
    cb => s.subscribe(cb),
    () => s.value,
    () => s.value
  );
}

function Counter() {
  const count = useSignal(countSignal);
  return <div>{count}</div>;
}
// → Signal 값이 바뀌면 Counter만 리렌더 (다른 useState 컴포넌트는 영향 없음)
// → 단, 정밀도는 "컴포넌트 단위"에 머무름 (Solid의 textNode 단위 아님)
```

React 환경에서 Signal의 가치는 **외부 store**로서의 가치입니다. Redux/Zustand 대체로 쓸 수 있고, 컴포넌트 외부에서 상태를 다룰 때 깔끔하지만, "Solid 수준의 세밀함"은 컴파일러 없이는 불가능합니다.

### After 3: React Compiler가 같은 문제를 푸는 방향

React Compiler(2024 베타)는 다른 방향의 답입니다.

```tsx
// 개발자가 작성한 React 코드
function Profile({ user }) {
  const fullName = user.first + ' ' + user.last;  // 매 렌더 재계산?
  return <div>{fullName}</div>;
}

// 컴파일러가 자동으로 메모이제이션
function Profile({ user }) {
  const c = useMemoCache();
  let fullName;
  if (c.changed(user)) {
    fullName = user.first + ' ' + user.last;
    c.store(fullName);
  } else {
    fullName = c.read();
  }
  return <div>{fullName}</div>;
}
```

Signal이 "변경 추적을 *구독*으로 한다"면, React Compiler는 "변경 추적을 *컴파일 타임 분석*으로 한다". 같은 목표(불필요한 재계산 제거)를 정반대 방향으로 접근합니다.

---

## 🔬 내부 동작 원리

### 1. 왜 React는 Signal을 *그대로* 못 받아들이는가

```tsx
function App() {
  const [count, setCount] = createSignal(0);
  return <div>{count()}</div>;
  //       ↑ React 입장에서 이건 "함수 호출"
  //         → 매 렌더마다 새 값 가져옴
  //         → 자동 구독 메커니즘 없음
}
```

React 컴포넌트는 매 렌더마다 함수를 *처음부터 실행*합니다. 마운트 시 한 번 `createSignal(0)`를 호출하더라도, 다음 렌더에서 또 호출되어 *새 signal 인스턴스*가 생성됩니다. 이를 막으려면 `useRef`나 `useMemo` 같은 React의 **hook 메모리 슬롯**이 필요한데, 그 시점에 이미 React 사이클에 종속됩니다.

근본적으로:
- **Solid의 함수 = 마운트 시 1회 실행** → signal 인스턴스가 안정적
- **React의 함수 = 매 렌더 실행** → signal 인스턴스가 휘발됨

이 모델 차이는 React Hook 규칙(top-level 호출, 호출 순서 고정)에서 파생됩니다.

### 2. Solid 컴파일러가 하는 일

```tsx
// 작성한 JSX
function Profile() {
  const [count, setCount] = createSignal(0);
  return <p>Count: {count()}</p>;
}

// 컴파일 결과 (단순화)
import { template, effect, insert } from 'solid-js/web';

const _tmpl = template(`<p>Count: <!></p>`);

function Profile() {
  const [count, setCount] = createSignal(0);
  const _el = _tmpl();
  const _marker = _el.firstChild.nextSibling;  // <!> 위치
  effect(() => insert(_el, count(), _marker));
  // ↑ count()가 자동 구독 → 변경 시 textNode만 갱신
  return _el;  // 실제 DOM 요소 반환
}
```

핵심: **JSX 표현식 `{count()}`가 컴파일 타임에 `effect(() => ...)`로 래핑**됩니다. 이 변환은 정적 분석이 가능해야 하고, 그래서 컴파일러가 필수입니다.

### 3. Vue 3 reactivity가 Signal 계열인 이유

```typescript
// Vue 3
import { ref, computed, watchEffect } from 'vue';

const count = ref(0);
const double = computed(() => count.value * 2);
watchEffect(() => console.log(double.value));

count.value = 1;
// → double 자동 재계산 → watchEffect 자동 실행
```

`ref().value` 게터/세터는 본질적으로 Signal의 `get()/set()`과 같습니다. `computed`와 `watchEffect`도 의존성 자동 추적입니다. Vue 3의 SFC 컴파일러가 템플릿의 reactive 접근 지점을 정적 분석해 세밀 갱신을 만듭니다. **모델 분류**: Vue 3 ≈ Solid (Signal + 컴파일러).

### 4. useSyncExternalStore — React와 외부 reactive 시스템의 정식 연결

```typescript
// React 18 추가
useSyncExternalStore(
  subscribe: (cb) => Unsubscribe,
  getSnapshot: () => T,
  getServerSnapshot?: () => T
): T;
```

이 hook은 React 외부의 store(Redux, Zustand, Preact Signals, Valtio 등)가 React의 동시성 모드(concurrent mode)와 안전하게 통합되도록 설계되었습니다. tearing(컴포넌트마다 다른 값 보는 현상) 방지가 주 목적입니다. **하지만**: 정밀도는 hook을 호출한 *컴포넌트 단위*에서 끝납니다. Solid 수준의 DOM-노드 단위는 아닙니다.

### 5. React Compiler vs Signal — 같은 문제, 다른 답

```
질문: 어떻게 불필요한 재계산을 제거하는가?

Signal 접근 (Solid, Vue 3, Preact Signals):
  - 값을 읽는 순간 의존성 자동 등록
  - 변경 시 *정확히 그 의존성*만 실행
  - 런타임에 동적 그래프 구축
  - 비용: 새 모델, 컴파일러 필요

React Compiler 접근:
  - 컴파일 타임에 함수의 의존성을 정적 분석
  - 자동으로 useMemo/useCallback 삽입
  - 런타임은 기존 React 모델 그대로
  - 비용: 분석 가능한 코드만 가능, 일부 패턴 제외

두 접근 모두 "memoization-by-default"의 다른 표현.
```

React가 Signal을 받아들이지 않은 이유는 *기술적 무능*이 아니라 **모델 호환성** 때문입니다. 컴포넌트 함수 재실행 모델은 React의 사용자 인터페이스(hooks 규칙, Strict Mode, Suspense, 동시성)와 깊게 결합되어 있고, Signal 모델은 이를 깨뜨립니다.

---

## 💻 실전 실험

### 실험 1: 같은 카운터를 React + Signal과 Solid에서 비교

```tsx
// React + @preact/signals-react (Babel 플러그인 없이)
const count = signal(0);

function Counter() {
  let renderCount = useRef(0);
  renderCount.current++;
  console.log(`Counter rendered: ${renderCount.current}`);
  return <div>{count.value}</div>;
}
// count.value++ 10번 → "Counter rendered: 11" (재실행됨)

// Solid
function Counter() {
  const [count, setCount] = createSignal(0);
  console.log('Counter setup');  // 마운트 시 1번만 출력
  return <div>{count()}</div>;
}
// setCount 10번 → "Counter setup" 그대로 1번. DOM textNode만 갱신.
```

### 실험 2: React Compiler 효과 측정 (React 19+ 베타)

```tsx
// React Compiler 적용 전
function ItemList({ items, filter }) {
  const filtered = items.filter(i => i.tag === filter);  // 매 렌더 재계산
  return filtered.map(i => <Item key={i.id} item={i} />);
}

// React Compiler 적용 후 (자동)
// filtered가 items, filter 변경 시에만 재계산되도록 자동 메모이즈
// useMemo를 손으로 안 써도 됨
```

`babel-plugin-react-compiler`를 적용하고 React DevTools Profiler로 측정하면 자식 컴포넌트 리렌더 횟수가 줄어듭니다.

### 실험 3: Solid의 컴파일 결과 직접 보기

```bash
# Solid Playground: https://playground.solidjs.com/
# JSX 코드 → 컴파일된 코드 우측 패널에서 확인
```

template, effect, insert 함수가 어떻게 호출되는지 보면 "함수는 1번 실행 + effect 등록"이 명확해집니다.

---

## 📊 리렌더·번들 비교

같은 카운터, 같은 변경 빈도 (1000회 click):

```
React (useState)          : 컴포넌트 함수 1000회 재실행 + VDOM diff
React + Preact Signals    : 컴포넌트 함수 1000회 재실행 (플러그인 없을 때)
React + Preact Signals (플러그인) : 컴포넌트 함수 1회 + textNode 1000회 갱신
Solid                     : 컴포넌트 함수 1회 + textNode 1000회 갱신
Vue 3                     : 컴포넌트 setup 1회 + reactive 갱신
```

번들 크기 (gzip, 최소 카운터 앱):

```
React 18 + react-dom              : ~45KB
React 18 + Preact Signals         : ~46KB (+ 1.4KB)
Solid                              : ~7KB
Preact + signals                   : ~5KB
Vue 3 (runtime only)               : ~33KB
```

---

## 🤔 트레이드오프

```
Signal (Solid, Vue 3, Preact Signals + 컴파일러):
  ✅ 컴포넌트 함수 재실행 없음 → CPU 절약
  ✅ DOM 노드 단위 세밀 갱신 → 큰 트리에서 압도적
  ✅ 자동 의존성 추적 → useMemo 불필요
  ❌ 컴파일러 필수 → 빌드 도구 종속
  ❌ 컴포넌트 모델이 React와 다름 → 사고 전환 필요
  ❌ React 생태계(Next.js 등) 사용 어려움

VDOM + React Compiler:
  ✅ 기존 React 코드 그대로 → 마이그레이션 0
  ✅ 거대한 생태계 유지
  ✅ 동시성 모드, Suspense, RSC 등 React 고유 기능 사용
  ❌ 컴포넌트 함수 재실행 비용은 여전히 존재
  ❌ Compiler가 분석 못하는 패턴은 여전히 수동 메모

React + 외부 Signal 라이브러리 (플러그인 없이):
  ✅ Redux/Zustand 대체로서의 가치
  ✅ 외부 reactive 시스템에 익숙해지기
  ❌ Solid 수준의 세밀함은 얻을 수 없음
  ❌ "정말 빠르다"의 기대치는 조정 필요
```

---

## 📌 핵심 정리

```
React 모델 vs Signal 모델
─────────────────────────────────────────────────────
React  : 컴포넌트 = (props, state) → VDOM
         state 변경 → 함수 재실행 → diff → patch
Signal : 컴포넌트 = (props) → DOM (1회)
         signal 변경 → 등록된 effect 실행 → DOM 직접 갱신

왜 React는 Signal을 *그대로* 못 받아들이는가
─────────────────────────────────────────────────────
- 컴포넌트 함수가 매 렌더 재실행됨
- → createSignal()이 새 인스턴스를 만듦
- → 메모리 슬롯(useRef) 필요
- → React 사이클에 종속

Signal에 컴파일러가 필수인 이유
─────────────────────────────────────────────────────
- JSX 표현식 위치를 정적 분석해 effect로 래핑
- 런타임만으로는 "변경된 표현식"의 위치를 모름

React Compiler의 다른 방향
─────────────────────────────────────────────────────
- 컴파일 타임에 의존성 정적 분석
- 자동 useMemo/useCallback 삽입
- 모델은 그대로, 비용만 줄임

useSyncExternalStore의 한계
─────────────────────────────────────────────────────
- React와 외부 reactive를 안전하게 연결
- 정밀도는 "컴포넌트 단위"
- Solid 수준은 불가

Vue 3 = Signal + 컴파일러
─────────────────────────────────────────────────────
- ref().value = signal getter/setter
- SFC 컴파일러가 템플릿 분석
- 모델은 Solid와 같은 계열
```

---

## 🤔 생각해볼 문제

**Q1.** React Compiler가 자동으로 useMemo를 삽입한다면, Signal과 React Compiler가 *같은 결과*를 만드는 케이스가 있을까? 둘이 본질적으로 다른 답을 내는 케이스는?

**Q2.** Solid에서 `if (count() > 5) return <Big/>;`이 안 되는 이유는 컴포넌트 함수가 1번만 실행되기 때문이다. 그렇다면 Solid에서 *컴포넌트 함수를 강제로 재실행*할 수 있는 방법이 있는가? 그게 가능하다면 Signal의 의미가 깨지지 않나?

**Q3.** Preact Signals가 React 환경에서도 `babel-plugin`을 통해 "컴포넌트 함수 재실행 없이" 동작하게 만든다. 그런데 React Hook 규칙(top-level, 순서 고정)과 충돌하지 않나? 이게 *언제* 깨질 수 있는가?

> 💡 **해설**
>
> **Q1.** 같은 결과를 내는 케이스: 단순한 derived state (`a + b`)나 메모이제이션된 자식 컴포넌트 props 전달. 둘 다 "값이 안 바뀌면 재계산 안 함"을 보장한다. *다른* 결과를 내는 케이스는 **렌더 트리의 구조 변경 비용**이다. React Compiler는 컴포넌트 함수를 여전히 재실행한다 — 비용을 *줄일* 뿐 *제거*하지는 않는다. Solid는 컴포넌트 함수를 *재실행하지 않는다*. 1만 개 노드 트리에서 한 textNode만 바뀌는 경우, React Compiler는 여전히 1만 번 함수 호출 + 1만 번 메모이즈 비교를 하지만, Solid는 effect 하나만 실행한다.
>
> **Q2.** Solid에서 컴포넌트 함수를 재실행시키는 방법은 *없다* — 의도된 설계다. 대신 Solid는 `<Show>`, `<For>`, `<Switch>` 컴포넌트로 조건부/반복 렌더링을 제공한다. 이들은 내부적으로 effect를 등록해 signal 변경 시 *DOM 구조*를 갱신하지, 컴포넌트 함수를 재실행하지 않는다. 만약 함수가 재실행되어야 한다면 그건 React로 가야 한다는 신호다. 두 모델의 경계는 명확하다.
>
> **Q3.** `@preact/signals-react`의 Babel 플러그인은 컴포넌트 함수를 자동으로 `useSignals()` hook으로 감싼다. 즉, *함수는 여전히 매 렌더 재실행*되지만, signal에 의존하는 표현식은 다음 렌더 *없이* 직접 DOM을 갱신할 수 있도록 별도 트래킹된다. Hook 규칙은 깨지지 않는다 — useSignals는 정상 hook이다. 깨질 수 있는 시점은 (1) 동시성 모드(Concurrent Rendering)에서 React가 렌더를 중단·재시작할 때 signal 추적과 React 상태의 일관성, (2) Suspense 경계에서 partial render 시, (3) Strict Mode의 이중 호출과 effect 등록 충돌. 실제로 Preact Signals는 이런 케이스 대응 코드를 갖고 있고, 그래서 항상 *최신 React 버전과의 호환성 매트릭스*를 확인해야 한다.

---

<div align="center">

**[⬅️ 이전: 글리치 없는 전파](./04-glitch-free-propagation.md)** | **[🏠 홈으로](../README.md)** | **[다음: Proxy 트랩 ➡️](../proxy-based-tracking/01-proxy-traps.md)**

</div>
