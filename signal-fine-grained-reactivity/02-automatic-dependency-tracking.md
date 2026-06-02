# 자동 의존성 추적 — computed의 마법

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `createMemo(() => a() + b())`는 어떻게 a, b가 의존성임을 *자동으로* 알아낼까?
- 분기로 의존성이 바뀌면 (`if (cond()) a() else b()`) 시스템은 어떻게 따라가는가?
- 매 재실행마다 *이전 의존성을 정리*해야 하는 이유는?
- 미니 reactivity 시스템을 80줄로 구현할 때 핵심 자료구조는 무엇인가?
- React의 `useMemo([deps])` 명시 배열과 비교했을 때 자동 추적의 장단점은?

---

## 🔍 왜 이게 존재하는가

### 문제: "의존성"을 사람이 적는 것은 버그 공장

React 훅 경험자라면 익숙한 광경.

```jsx
const result = useMemo(() => a + b * c, [a, b]); // c 빼먹음 — 버그
```

`c`를 의존성 배열에 넣지 않으면 `c` 변경에 반응하지 못한다. ESLint plugin이 도와주지만, 본질적으로 *함수 본문에서 무엇을 읽는지*를 사람이 한 번 더 적는 중복이다. 그리고 분기/동적 키 같은 경우 정적 분석이 어렵다.

```jsx
const result = useMemo(() => {
  if (flag) return a + b;
  return c + d;
}, [flag, a, b, c, d]); // 모두 적어야 함 (런타임에 일부만 읽어도)
```

Signal/computed의 발상: **함수를 실행하는 동안 어떤 signal이 호출됐는지 런타임이 직접 본다.** 사람이 적을 필요가 없다. 분기로 일부만 읽혀도 *실제 읽힌 것만* 의존성이 된다.

이게 가능한 이유는 Ch3-1에서 다룬 `currentObserver` 메커니즘 덕분이다. 이번 장에서는 *computed*가 이를 한 단계 더 활용해 의존성 그래프를 동적으로 빌드하는 방법을 본다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: computed를 명시적 의존성으로 다루려는 시도

**❌ 오해 1: 의존성 배열을 흉내내려는 시도**

```js
import { createSignal, createMemo } from "solid-js";

const [a, setA] = createSignal(1);
const [b, setB] = createSignal(2);

// React 습관 — Solid에는 의존성 배열이 없다
const sum = createMemo(() => a() + b(), [a, b]); // 두 번째 인자 의미 없음
```

Solid `createMemo`는 의존성 배열을 받지 않는다. 받을 *필요*가 없다. 함수가 실행되는 동안 호출된 모든 signal이 자동으로 의존성이 된다.

**❌ 오해 2: 조건부 읽기에서 모든 가지를 미리 읽기**

```js
const expensive = createMemo(() => {
  // "혹시 모르니" 일단 다 읽어두자 — ❌ 모두 의존성이 됨
  const av = a();
  const bv = b();
  const cv = c();
  if (flag()) return av + bv;
  return cv;
});
```

flag가 true여도 c 변경 시 재계산됨. 잘못된 직관이다. *호출된 시점에 추적*되므로, 분기 내부에서만 호출하면 그때만 의존성에 들어간다.

**❌ 오해 3: untrack 없이 "한 번만 보고 싶은" 값을 읽기**

```js
const log = createMemo(() => {
  // 매번 timestamp를 보고 싶은 게 아니라, 초기 한 번만 보고 싶다
  return `${timestamp()}: ${event()}`;
});
```

`timestamp`가 바뀔 때마다 재계산된다. 정말 한 번만 보고 싶으면 `untrack`으로 감싸야 한다.

```js
import { untrack } from "solid-js";
const log = createMemo(() => `${untrack(timestamp)}: ${event()}`);
// event 변경 시에만 재계산, timestamp 변경 시는 무시
```

---

## ✨ 올바른 이해와 사용

### After: 함수 본문이 의존성 명세다

**✅ 본문이 곧 명세**

```js
const sum = createMemo(() => a() + b());
// 의존성: a, b — 더 적을 게 없다
```

**✅ 분기에 따른 동적 의존성**

```js
const result = createMemo(() => {
  if (flag()) return a();
  return b();
});
// flag가 true일 때 의존성: { flag, a }
// flag가 false일 때 의존성: { flag, b }
// 시스템이 매 실행마다 갱신
```

flag가 false인 상태에서 `a`를 setter로 바꿔도 result는 재계산되지 않는다. 의존성이 아니기 때문에.

**✅ untrack으로 의도적 제외**

```js
const auditLog = createEffect(() => {
  const e = event();
  const time = untrack(timestamp); // 추적 안 함
  console.log(time, e);
});
// event 변경 시에만 실행, timestamp는 같이 봐도 추적 X
```

---

## 🔬 내부 동작 원리

### 1. 전역 currentObserver 스택과 dependencies Set

핵심 자료구조는 두 가지.

```js
// 전역 상태
let currentObserver = null;
const observerStack = [];

// 각 effect/computed가 가지는 것
type Observer = {
  fn: () => void,        // 실행할 함수
  dependencies: Set<Signal>, // 내가 구독한 signal들 (cleanup용)
  run: () => void,
};

// 각 signal이 가지는 것
type Signal = {
  value: any,
  subscribers: Set<Observer>, // 나를 구독하는 observer들
};
```

양방향 링크다. Signal → Observer (알림용), Observer → Signal (cleanup용).

### 2. 매 실행마다 의존성 cleanup

이게 *분기 대응*의 핵심이다.

```js
function runObserver(observer) {
  // 1. 이전 의존성에서 자기를 제거
  for (const signal of observer.dependencies) {
    signal.subscribers.delete(observer);
  }
  observer.dependencies.clear();

  // 2. 새 컨텍스트로 함수 실행 — 호출되는 signal이 새로 등록됨
  observerStack.push(observer);
  currentObserver = observer;
  try {
    observer.fn();
  } finally {
    observerStack.pop();
    currentObserver = observerStack[observerStack.length - 1] ?? null;
  }
}
```

`if/else`로 가지가 바뀌면 다음 실행에서 *옛 의존성은 끊기고 새 가지의 의존성만 등록*된다. 옛 가지의 signal이 바뀌어도 이 observer는 더 이상 알림을 받지 않는다.

### 3. 미니 reactivity 시스템 (~80줄)

전체를 한 번에 보자. 실행 가능한 구현.

```js
// ============ 전역 상태 ============
let currentObserver = null;
const observerStack = [];

// ============ Signal ============
function createSignal(initial) {
  let value = initial;
  const subscribers = new Set();

  const read = () => {
    if (currentObserver) {
      subscribers.add(currentObserver);
      currentObserver.dependencies.add(subscribers);
    }
    return value;
  };

  const write = (next) => {
    if (Object.is(value, next)) return;
    value = next;
    // 복사본을 순회 — 실행 중 구독자 변경 대비
    for (const sub of [...subscribers]) {
      sub.run();
    }
  };

  return [read, write];
}

// ============ Effect ============
function createEffect(fn) {
  const observer = {
    fn,
    dependencies: new Set(), // Set<Set<Observer>> — signal의 subscribers를 가리킴
    run() {
      // 1. cleanup 이전 의존성
      for (const subs of observer.dependencies) {
        subs.delete(observer);
      }
      observer.dependencies.clear();

      // 2. 새 컨텍스트로 실행
      observerStack.push(observer);
      currentObserver = observer;
      try {
        fn();
      } finally {
        observerStack.pop();
        currentObserver = observerStack[observerStack.length - 1] ?? null;
      }
    },
  };
  observer.run();
}

// ============ Memo (computed) ============
function createMemo(fn) {
  const [read, write] = createSignal(undefined);
  createEffect(() => write(fn())); // effect로 구현 가능
  return read;
}

// ============ Untrack ============
function untrack(fn) {
  const prev = currentObserver;
  currentObserver = null;
  try {
    return fn();
  } finally {
    currentObserver = prev;
  }
}
```

약 70줄로 자동 의존성 추적의 핵심이 다 들어간다. `createMemo`가 `createEffect + createSignal` 조합으로 표현되는 우아함을 주목할 만하다.

### 4. computed 체인의 무한 재귀 방지

```js
const [a, setA] = createSignal(1);
const b = createMemo(() => a() * 2);
const c = createMemo(() => b() + 1);
```

`setA(2)` 시 흐름:
1. a의 setter → a의 subscribers (b의 내부 effect) 알림
2. b의 effect 재실행 → b의 내부 signal에 write → b의 subscribers (c의 effect) 알림
3. c의 effect 재실행 → c의 내부 signal에 write

Solid 실제 구현은 단순 effect보다 더 정교하다 — *lazy* memo (subscriber가 있을 때만 실행), 위상 정렬 기반 큐 등. 미니 구현은 단순화한 모델.

---

## 💻 실전 실험

### 실험 1: 분기 의존성이 진짜 바뀌는지 확인

```js
import { createSignal, createMemo, createEffect } from "solid-js";

const [flag, setFlag] = createSignal(true);
const [a, setA] = createSignal(10);
const [b, setB] = createSignal(20);

let aReads = 0, bReads = 0;
const aTracked = () => { aReads++; return a(); };
const bTracked = () => { bReads++; return b(); };

const result = createMemo(() => flag() ? aTracked() : bTracked());

createEffect(() => console.log("result:", result()));
// result: 10
console.log({ aReads, bReads }); // { aReads: 1, bReads: 0 }

setA(100);
// result: 100 — a 의존성 등록되어 있어서 재실행
console.log({ aReads, bReads }); // { aReads: 2, bReads: 0 }

setB(200);
// 출력 없음 — b는 의존성 아님
console.log({ aReads, bReads }); // 그대로

setFlag(false);
// result: 200 — 이제 b로 전환
console.log({ aReads, bReads }); // { aReads: 2, bReads: 1 }

setA(999);
// 출력 없음 — a는 더 이상 의존성 아님
```

분기가 바뀌면 *옛 의존성은 끊기고 새 의존성만* 등록된다.

### 실험 2: 미니 구현으로 동일 동작 재현

위 80줄 구현을 그대로 사용.

```js
const [flag, setFlag] = createSignal(true);
const [a, setA] = createSignal(10);
const [b, setB] = createSignal(20);

const result = createMemo(() => flag() ? a() : b());

createEffect(() => console.log("result:", result()));
// result: 10

setFlag(false);
// result: 20

setA(999);
// 출력 없음 — cleanup이 a 의존성을 끊었음

setB(999);
// result: 999
```

동일하게 동작. 단 80줄로.

### 실험 3: untrack의 효과

```js
const [user, setUser] = createSignal({ name: "Alice" });
const [theme, setTheme] = createSignal("dark");

createEffect(() => {
  const u = user();
  const t = untrack(theme); // theme 추적 X
  console.log(`render: ${u.name} (${t})`);
});
// render: Alice (dark)

setTheme("light");
// 출력 없음 — theme는 의존성 아님

setUser({ name: "Bob" });
// render: Bob (light) — 최신 theme 값을 보여주지만 구독은 안 함
```

useEffect의 ref 패턴과 비슷한 효과를 깔끔하게 표현.

---

## 📊 리렌더·번들 비교

### 자동 추적 vs 명시 deps 배열

| 측면 | Signal/Memo | React useMemo |
|------|-------------|---------------|
| 의존성 선언 | 함수 본문이 곧 명세 | `[a, b]` 배열 수동 |
| 분기 대응 | 실제 읽힌 것만 추적 | 모든 분기 변수 나열 필요 |
| 누락 버그 가능성 | 0 (구조적으로 불가) | 흔함 (ESLint 의존) |
| 동적 키 (`obj[k]`) | 자연스러움 | 어려움 |
| 디버깅 | 의존성 그래프 시각화 가능 | 배열만 보임 |

### 구현 복잡도

| 항목 | 줄 수 (미니 구현) |
|------|------------------|
| `createSignal` | ~15 |
| `createEffect` | ~20 |
| `createMemo` | ~5 |
| `untrack` | ~10 |
| 전역 상태 | ~3 |
| **총합** | **~55** |

React의 useMemo + 의존성 비교 + 훅 슬롯 관리는 훨씬 복잡한 코드를 요구한다.

---

## 🤔 트레이드오프

**얻는 것**

- **의존성 선언 불필요** — 함수 본문이 진실의 단일 출처
- **분기 자동 대응** — 옛 의존성 자동 cleanup
- **누락 버그 0** — 읽지 않으면 의존성 아니고, 읽으면 자동 등록
- **동적 키 지원** — `store[dynamicKey]()` 같은 패턴이 자연스러움
- **간결한 구현** — 핵심이 ~80줄

**잃는 것**

- **암묵적 동작** — "왜 이 effect가 다시 실행되지?"가 처음엔 추리 필요
- **컨텍스트 의존** — `currentObserver` 없는 곳에서 읽으면 추적 안 됨
- **async 경계 주의** — `await` 후의 read는 다른 컨텍스트라 추적 안 될 수 있음
- **untrack 같은 탈출구 학습 필요**

**언제 함정이 되는가**

```js
createEffect(async () => {
  const u = user(); // ✅ 추적됨
  const data = await fetch(...);
  const t = theme(); // ❌ await 후 — currentObserver 컨텍스트 잃음
});
```

이 함정은 모든 자동 추적 시스템 (Vue, MobX, Signal)의 공통.

---

## 📌 핵심 정리

- 자동 추적의 본질: **함수 실행 중 호출된 모든 signal을 의존성으로 등록.**
- 핵심 자료구조: 전역 `currentObserver` 스택 + 각 observer의 dependencies Set + 각 signal의 subscribers Set.
- **매 재실행 전 이전 의존성 cleanup** — 이게 분기 대응의 비결.
- `createMemo`는 `createEffect + createSignal` 조합으로 표현 가능. ~80줄로 전체 시스템 구현.
- React useMemo의 deps 배열과 달리, 사람이 적을 게 없고 누락 불가능.
- 함정: async 경계, untrack 필요 케이스. 대신 가독성과 안전성을 얻는다.

---

## 🤔 생각해볼 문제

**Q1.** `createEffect(() => { obj.a(); obj.b(); })`가 있을 때, 이 effect의 dependencies Set에는 *무엇*이 들어있는가? Set의 원소가 signal인가, signal 함수인가, 다른 무엇인가?

**Q2.** `createMemo`를 `createEffect + createSignal` 조합으로 구현하면, *읽지 않는 memo도 매번 재계산*되는 문제가 생긴다. 실제 Solid는 이를 어떻게 해결할까? (lazy evaluation 키워드)

**Q3.** "async 함수 안의 await 이후 read는 추적 안 됨" 문제를 회피하려면, 자동 추적 시스템이 어떤 메커니즘을 추가로 제공해야 할까? (Promise 시작 시점에 컨텍스트를 캡처할 방법)

> 💡 **해설**
>
> **Q1.** 미니 구현에서는 *signal의 subscribers Set*이 dependencies에 들어간다. observer 입장에서는 "내가 어떤 Set들에 들어가 있는지" 알아야 cleanup 때 자기를 제거할 수 있기 때문. 즉 dependencies는 `Set<Set<Observer>>` 구조. 실제 Solid는 더 효율적인 양방향 링크드 리스트나 인덱스 기반 자료구조를 쓰지만 개념은 동일.
>
> **Q2.** Solid의 memo는 *lazy*다. 누군가 memo를 read 하면 그때 "stale이면 재계산"한다. signal 변경 시에는 즉시 재계산하지 않고 *dirty 플래그만 세움*. 또 memo가 구독자가 없으면 dirty 표시조차 하지 않는다 (push-pull 하이브리드). 이 덕분에 사용되지 않는 memo는 계산 비용이 0이다. Ch3-4에서 자세히 다룬다.
>
> **Q3.** 두 가지 접근. (1) 명시적 컨텍스트 캡처 — `runWithOwner(owner, fn)` 같은 API로 await 후 동일 컨텍스트로 복귀. Solid가 채택. (2) AsyncContext (ECMAScript proposal) — 언어 차원에서 async 경계를 넘는 컨텍스트 전파. 미래의 해결책. 둘 다 "currentObserver를 어떻게 비동기 경계 너머로 유지하느냐"의 다른 답이다.

---

<div align="center">

**[⬅️ 이전: Signal 모델](./01-signal-model.md)** | **[🏠 홈으로](../README.md)** | **[다음: 세밀 갱신 — VDOM diff 없는 DOM 갱신 ➡️](./03-fine-grained-dom-update.md)**

</div>
