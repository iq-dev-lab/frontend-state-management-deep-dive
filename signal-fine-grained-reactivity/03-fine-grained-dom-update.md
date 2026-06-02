# 세밀 갱신 — VDOM diff 없는 DOM 갱신

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Solid의 컴포넌트 함수는 *한 번만* 실행된다. 그런데 어떻게 UI가 갱신되는가?
- `<div>{count()}</div>` JSX는 컴파일러를 거쳐 어떤 코드로 변환되는가?
- VDOM diff를 우회하면 무엇이 빨라지는가? 무엇이 어려워지는가?
- Preact Signals는 컴파일러 없이 어떻게 비슷한 효과를 내는가? 트레이드오프는?
- 왜 Signal + VDOM은 *기술적으로 가능하지만 시너지가 작은가*?

---

## 🔍 왜 이게 존재하는가

### 문제: 컴포넌트 단위 리렌더는 너무 굵다

React 모델을 다시 보자.

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  console.log("render"); // setCount(1) 호출 시 매번 출력됨
  return (
    <div>
      <Header />          {/* 안 바뀜에도 함수 재실행 + VDOM diff */}
      <span>{count}</span> {/* 진짜 바뀌어야 할 곳 */}
      <Footer />          {/* 안 바뀜에도 함수 재실행 + VDOM diff */}
    </div>
  );
}
```

`count`가 바뀌면 `Counter` 함수 전체가 다시 실행되고, VDOM 트리를 새로 빌드하고, diff로 *변경된 곳을 찾아낸다*. 결과적으로 `span`의 텍스트 한 줄만 바뀌지만, 그 한 줄을 *찾기 위해* 전체 트리를 순회한다.

세밀 반응성의 발상: **컴파일 시점에 "어디가 바뀔 수 있는지" 알아내서, 그 자리에만 effect를 심어두자.** 런타임에는 변경된 effect만 실행하면 끝. diff 자체가 필요 없다.

이게 가능하려면 *JSX의 표현식이 정확히 signal 호출*인지 알아야 한다. 즉 *컴파일러*가 필요하다. 이 장에서 그 트릭을 본다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Solid를 React처럼 쓰기

**❌ 오해 1: 컴포넌트 함수가 매번 재실행된다고 생각**

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);
  console.log("render"); // ❌ 단 한 번만 출력됨

  return <div>{count()}</div>;
}
```

Solid 컴포넌트 함수는 *마운트 시 1회만* 실행된다. 콘솔 로그가 매번 찍히길 기대하면 잘못된 멘탈 모델.

**❌ 오해 2: signal 값을 변수로 빼서 JSX에 박기**

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);
  const value = count(); // ❌ 컴포넌트 함수 1회 실행 시점의 값을 빼냄

  return <div>{value}</div>; // 영원히 0
}
```

컴파일러가 `count()` 호출을 *JSX 표현식 자리에서* 찾아야 effect로 변환한다. 변수에 빼두면 그냥 숫자가 들어가 정적 텍스트로 컴파일된다.

**❌ 오해 3: 조건부 렌더링에서 if 문 사용**

```jsx
function App() {
  const [loggedIn, setLoggedIn] = createSignal(false);
  // ❌ 컴포넌트 함수가 한 번만 실행되므로 if는 한 번만 평가됨
  if (loggedIn()) {
    return <Dashboard />;
  }
  return <Login />;
}
```

`<Show when={loggedIn()}>` 컴포넌트를 써야 한다. JSX 표현식 자리에 들어가야 컴파일러가 reactive로 만든다.

```jsx
return <Show when={loggedIn()} fallback={<Login />}><Dashboard /></Show>;
```

---

## ✨ 올바른 이해와 사용

### After: signal 호출을 JSX 표현식 자리에 직접 놓기

**✅ 표현식 자리의 signal 호출은 자동으로 reactive**

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);

  return (
    <div>
      <span>{count()}</span>  {/* 이 자리에 effect 심어짐 */}
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

컴파일러가 `count()`를 보고 "이건 reactive 표현식이다" 인식해서 그 자리에 effect를 만든다.

**✅ 컴포넌트 함수는 1회 — setup 함수처럼**

Solid 컴포넌트는 Vue의 setup 함수, SwiftUI View struct과 비슷한 *선언적 setup*이다. 한 번 실행되며 DOM 노드와 effect 연결 그래프를 구성한다.

```jsx
function Profile(props) {
  console.log("setup once"); // 한 번만
  const fullName = createMemo(() => `${props.first} ${props.last}`);

  return <h1>{fullName()}</h1>;
}
```

---

## 🔬 내부 동작 원리

### 1. JSX → 명령형 DOM 코드 변환

Solid 컴파일러는 JSX를 **VDOM이 아니라 직접 DOM 생성 명령**으로 컴파일한다.

```jsx
// 원본 JSX
function Counter() {
  const [count, setCount] = createSignal(0);
  return <div>count: {count()}</div>;
}
```

컴파일 결과 (간소화).

```js
import { template, insert, effect, createSignal } from "solid-js/web";

// 정적 HTML 템플릿을 한 번만 파싱
const _tmpl$ = template(`<div>count: <!></div>`);

function Counter() {
  const [count, setCount] = createSignal(0);

  // 1. 템플릿 복제 (cloneNode)
  const _el$ = _tmpl$.cloneNode(true);

  // 2. 동적 부분의 위치를 미리 알아둠
  const _el$2 = _el$.firstChild; // "count: " 텍스트 노드
  const _el$3 = _el$2.nextSibling; // <!--//--> 마커

  // 3. 그 위치에 effect로 reactive 삽입
  insert(_el$, () => count(), _el$3);

  return _el$;
}
```

`insert`는 내부적으로 `createEffect`를 만든다. `count()`가 호출되어 자동 추적되고, 값이 바뀌면 *그 텍스트 노드만* 갱신.

### 2. 정확히 어디에 effect가 심어지는가

```jsx
<div class={cls()} style={style()}>
  {count()}
  <span title={tip()}>{name()}</span>
</div>
```

컴파일러는 *동적 자리마다 별개의 effect*를 만든다.

```js
const div = template.cloneNode(true);
effect(() => div.className = cls());           // class용 effect
effect(() => div.style.cssText = style());     // style용 effect
insert(div, () => count(), marker1);           // count용 effect
effect(() => span.title = tip());              // title용 effect
insert(span, () => name(), marker2);           // name용 effect
```

5개의 독립적인 effect. `count` 변경 시 그 effect만 실행. 다른 4개는 영향 없음. *진정한 세밀함*.

### 3. VDOM 대비 작업량

```
React: setCount(1)
  → Counter 함수 재실행 (모든 useState 슬롯 복원)
  → 새 VDOM 트리 빌드 (객체 생성)
  → 이전 VDOM과 diff (트리 순회)
  → 변경점에 DOM patch 적용
  → useEffect cleanup/re-run

Solid: setCount(1)
  → count의 subscribers 통보 (Set 1개)
  → 해당 effect.run()
  → textNode.data = 1
  → 끝
```

Solid의 작업량은 *상수*다. 컴포넌트가 얼마나 크든, 변경된 signal에 연결된 effect 수만큼만.

### 4. Preact Signals — 런타임 접근

컴파일러 없이 비슷한 효과를 내려면? Preact Signals는 *런타임 트릭*을 쓴다.

```jsx
import { signal } from "@preact/signals";

const count = signal(0);

function Counter() {
  return <div>{count}</div>; // ← signal 객체 자체를 렌더
}
```

Preact는 JSX 표현식이 signal 객체인지 *런타임에 검사*한다. signal이면 그 자리에 텍스트 노드를 만들고 자동 구독. 컴포넌트 자체는 React/Preact의 함수 재실행 모델을 유지하지만, signal 자리만 컴포넌트 재실행 *없이* 갱신.

```jsx
// 컴파일 결과 (개념적)
function Counter() {
  return h("div", null, count); // signal 객체 그대로 전달
}
// h() 함수가 자식이 signal이면 텍스트 노드 + effect로 wrap
```

장점: 컴파일러 불필요. 단점: `{count}` (직접) vs `{count.value}` (정적 읽기) 구분 필요, JSX 표현식 안에서 연산하면 wrap 효과 사라짐.

```jsx
<div>{count}</div>       // ✅ reactive — count 직접
<div>{count.value}</div> // ❌ 컴포넌트 재실행 시점의 값 (정적)
<div>{count * 2}</div>   // ❌ count.value * 2로 평가 — 정적
```

---

## 💻 실전 실험

### 실험 1: Solid 컴파일 결과 직접 보기

Solid 플레이그라운드(playground.solidjs.com)에서 다음 JSX를 입력.

```jsx
function App() {
  const [count, setCount] = createSignal(0);
  return (
    <div>
      <h1>{count()}</h1>
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

Output 탭에서 컴파일 결과를 확인.

```js
import { template as _$template } from "solid-js/web";
import { delegateEvents as _$delegateEvents } from "solid-js/web";
import { insert as _$insert } from "solid-js/web";

const _tmpl$ = _$template(`<div><h1></h1><button>+</button>`);

function App() {
  const [count, setCount] = createSignal(0);
  return (() => {
    const _el$ = _tmpl$(),
          _el$2 = _el$.firstChild,
          _el$3 = _el$2.nextSibling;
    _el$3.$$click = () => setCount(c => c + 1);
    _$insert(_el$2, count);
    return _el$;
  })();
}
_$delegateEvents(["click"]);
```

VDOM 없다. cloneNode + insert + 이벤트 위임. 본 함수는 마운트 시 한 번만 실행.

### 실험 2: 컴포넌트 재실행 횟수 비교

```jsx
// Solid
let solidRenders = 0;
function SolidCounter() {
  solidRenders++;
  const [count, setCount] = createSignal(0);
  setInterval(() => setCount(c => c + 1), 100);
  return <div>{count()} (renders: {solidRenders})</div>;
}
// 출력: 1 (renders: 1) → 2 (renders: 1) → ... 영원히 1
```

```jsx
// React
let reactRenders = 0;
function ReactCounter() {
  reactRenders++;
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setCount(c => c + 1), 100);
    return () => clearInterval(id);
  }, []);
  return <div>{count} (renders: {reactRenders})</div>;
}
// 출력: 1 (renders: 2) → 2 (renders: 3) → ... 매 변경마다 증가
```

Solid는 컴포넌트 함수가 1회. React는 매 변경마다 재실행.

### 실험 3: 분리된 effect 확인

```jsx
function App() {
  const [a, setA] = createSignal("A");
  const [b, setB] = createSignal("B");

  // 각각 별개 effect로 컴파일됨
  return (
    <div>
      <span>{a()}</span>
      <span>{b()}</span>
    </div>
  );
}

// setA("AA") 시: 첫 span만 갱신, 둘째 span의 effect는 실행 안 됨
// setB("BB") 시: 둘째 span만 갱신
```

브라우저 devtools에서 Elements 탭의 highlight 옵션을 켜면 *깜빡이는 노드*가 정확히 변경된 textNode 하나뿐인 걸 확인 가능.

---

## 📊 리렌더·번들 비교

### 1000개 항목 리스트 — 마지막 1개의 텍스트만 변경

| 측면 | React | Solid |
|------|-------|-------|
| 컴포넌트 함수 호출 | 1001회 (부모 + 1000자식) | 0회 (이미 마운트됨) |
| VDOM 노드 생성 | 1001개 | 0개 |
| Diff 비교 | 1001회 | 0회 |
| 실제 DOM 작업 | textNode 1개 | textNode 1개 |
| 측정 시간 (대략) | 5~10ms | 0.1ms |

### 번들 (gzipped)

| 항목 | 크기 |
|------|------|
| Solid 런타임 | ~7KB |
| Solid 컴파일러 출력 (per component) | ~ 원본 JSX와 비슷하거나 작음 |
| React 런타임 | ~45KB |
| Preact + Signals | ~6KB |

Solid는 *VDOM 자료구조*도 *재조정 알고리즘*도 필요 없으므로 런타임이 작다.

---

## 🤔 트레이드오프

**얻는 것**

- **상수 시간 갱신** — 컴포넌트 크기와 무관, 변경된 signal에 연결된 effect만 실행
- **VDOM 메모리 0** — 자료구조 생성 비용 없음
- **컴포넌트 = 한 번 실행되는 setup** — 멘탈 모델이 더 직접적 (Vue setup, SwiftUI View와 유사)
- **자연스러운 클로저** — 컴포넌트 함수가 1회 실행이라 변수, ref가 그냥 작동

**잃는 것**

- **컴파일러 의존** — JSX 컴파일 단계 필수, 런타임만으로는 불가
- **JSX 표현식 규칙 학습 필요** — signal 호출은 *표현식 자리*에 직접 와야 함
- **`if/else` 대신 `<Show>`** — 분기/반복은 컴포넌트로 감싸야 함
- **컴포넌트가 1회 실행이라 React 라이브러리와 호환성 작음**

**Preact Signals와 비교**

| | Solid | Preact Signals |
|---|---|---|
| 컴파일 필요 | 예 | 아니오 |
| 표현식 안에서 연산 | OK (`count() * 2`) | 끊김 (`count.value * 2`) |
| 컴포넌트 재실행 | 0 | 신호 외부 변경 시 발생 |
| 학습 곡선 | JSX 규칙 | `count` vs `count.value` 구분 |
| React 생태계 | 별개 | 그대로 |

런타임 vs 컴파일러의 고전적 트레이드오프. *순수함*은 Solid, *생태계*는 Preact.

---

## 📌 핵심 정리

- Solid 컴포넌트 함수는 마운트 시 **1회만 실행**되고, JSX는 cloneNode + insert로 컴파일된다.
- JSX의 reactive 표현식 자리마다 **별도의 effect**가 심어진다 — 변경 시 그 자리만 갱신.
- **VDOM 없음 = 자료구조 생성 0, diff 0, 메모리 0**. 변경된 signal에 연결된 effect 수만큼만 작업.
- 컴파일러는 `signal()` 호출을 *JSX 표현식 자리에서* 찾아야 한다. 변수에 빼면 정적 텍스트가 됨.
- Preact Signals는 런타임 트릭으로 *부분적 세밀함*을 달성. 컴파일러 불필요지만 표현식 안 연산은 제한.
- 컴포넌트가 1회라 `if/else` 대신 `<Show>`, `map` 대신 `<For>` 같은 reactive primitive를 쓴다.

---

## 🤔 생각해볼 문제

**Q1.** `<div>{count() * 2}</div>` JSX는 Solid에서 어떻게 컴파일될까? `count()`가 표현식 *안*에 있는데 reactive로 인식될까?

**Q2.** Solid에서 컴포넌트 함수가 1회만 실행된다면, "마운트 시 API를 호출해 데이터를 가져오기" 같은 로직은 어디에 두는가? React의 `useEffect(..., [])`와 어떻게 다른가?

**Q3.** Preact Signals의 `{count}` (자동 reactive) vs `{count.value}` (정적) 구분은 사용자에게 인지 부담이다. Solid는 왜 이 부담이 없는가? (힌트: 컴파일러가 무엇을 보는가?)

> 💡 **해설**
>
> **Q1.** `count() * 2`는 전체가 reactive 표현식으로 컴파일된다. Solid 컴파일러는 JSX의 `{...}` 자리에 *함수가 아닌 표현식*이 있어도, 그 표현식을 함수로 감싸 effect 안에 넣는다: `effect(() => textNode.data = count() * 2)`. effect 안에서 count()가 호출되므로 자동 추적. Preact Signals와 결정적으로 다른 지점.
>
> **Q2.** Solid는 `onMount`, `createEffect`, `createResource` 같은 primitive를 컴포넌트 setup 안에서 호출한다. `createEffect(() => { fetchData(); })`는 첫 실행 시 무조건 한 번 실행되므로 마운트 시 데이터 페치가 자연스럽다. React `useEffect(..., [])`는 함수 재실행 모델 하에 *훅의 라이프사이클*로 흉내냈지만, Solid는 setup 자체가 1회라 그냥 함수 호출만으로 마운트 의미가 성립한다. 더 직접적인 모델.
>
> **Q3.** Solid 컴파일러는 JSX의 표현식을 *코드*로 본다. 호출되는 signal이 있으면 그 표현식 전체를 effect로 감싼다. 사용자가 `count()` (호출)을 쓰든 `count() * 2 + name().length` (복잡한 표현식)를 쓰든, 컴파일러가 알아서 처리. Preact는 *런타임 객체 타입*으로 구분한다 — JSX child가 signal 인스턴스면 reactive, 그 외(원시값)면 정적. 그래서 `count` (객체 그대로 전달)는 OK, `count.value * 2` (이미 평가된 숫자)는 정적. 정적 분석(컴파일러) vs 동적 검사(런타임)의 차이가 사용 규칙의 차이로 드러난다.

---

<div align="center">

**[⬅️ 이전: 자동 의존성 추적](./02-automatic-dependency-tracking.md)** | **[🏠 홈으로](../README.md)** | **[다음: 글리치 없는 전파 ➡️](./04-glitch-free-propagation.md)**

</div>
