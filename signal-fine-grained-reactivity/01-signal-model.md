# Signal 모델 — 값 + 구독자

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Signal은 변수와 무엇이 다른가? 왜 getter 함수로 읽어야 하는가?
- `count()` 한 줄 호출이 어떻게 "이 코드는 count를 구독한다"는 정보를 시스템에 전달하는가?
- Observable(RxJS)과 Signal은 모두 반응형인데, 본질적으로 어떻게 다른가? (push vs pull-on-read)
- Signal이 *값*인 동시에 *구독자 컬렉션*이라는 이중성은 어디서 오는가?
- 왜 `count` (값 자체)가 아니라 `count()` (호출)로 노출하도록 설계되었는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "값이 바뀌면 알려줘"를 어떻게 변수에 내장할까

JavaScript의 기본 변수는 죽은 데이터다.

```js
let count = 0;
const doubled = count * 2; // 이 시점에 계산되고 끝
count = 5;
console.log(doubled); // 0 — 갱신될 방법이 없다
```

`doubled`는 `count`가 바뀌었다는 사실을 알 수 없다. "알 수 있게" 하려면 명시적 구독 메커니즘이 필요하다. 전통적 해결책은 두 가지였다.

**1. EventEmitter / Pub-Sub**

```js
const emitter = new EventEmitter();
let count = 0;
emitter.on('countChanged', (v) => { doubled = v * 2; });
function setCount(v) { count = v; emitter.emit('countChanged', v); }
```

문제: 구독을 *수동으로* 등록해야 한다. `count`를 읽는 코드와 구독하는 코드가 분리되어 있어, 새 의존성이 생기면 수동으로 추가해야 한다.

**2. Observable (RxJS)**

```js
const count$ = new BehaviorSubject(0);
const doubled$ = count$.pipe(map(v => v * 2));
doubled$.subscribe(v => console.log(v));
count$.next(5); // 자동 푸시
```

문제: 모든 것이 *스트림*이라 단순 값 읽기에도 `.subscribe()` 보일러플레이트가 필요하고, 동기적 현재 값을 얻기 어렵다.

Signal의 통찰: **값을 "읽는 행위" 자체가 구독 등록을 트리거하면 된다.** getter 함수 한 번 호출로 (1) 현재 값을 받고 (2) 구독을 등록한다. 이중 효과를 함수 호출 하나에 묶었다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Signal을 그냥 "관찰 가능한 변수"로 착각하기

**❌ 오해 1: getter 호출을 변수에 캐싱**

```js
import { createSignal, createEffect } from "solid-js";

const [count, setCount] = createSignal(0);

// 잘못된 사용
const value = count(); // 이 시점에 값을 빼냄
createEffect(() => {
  console.log(value); // ❌ 구독 안 됨 — value는 그냥 숫자다
});

setCount(5); // effect 재실행 안 됨
```

`count()`는 호출되는 *순간*의 컨텍스트만 추적한다. 컨텍스트 밖에서 한 번 호출해 변수에 넣으면 구독 정보가 사라진다.

**❌ 오해 2: Signal 값에 직접 할당**

```js
const [count, setCount] = createSignal(0);

count = 5;       // ❌ 그냥 함수를 숫자로 덮어씀
count(5);        // ❌ getter는 인자를 무시
setCount(5);     // ✅ setter로만 변경 가능
```

읽기/쓰기 분리는 우연이 아니다. *어디서 누가 변경했는지*를 호출 시점에 명확히 분리하기 위한 의도적 설계다.

**❌ 오해 3: effect 밖에서 읽고 안에서 사용**

```js
const [a, setA] = createSignal(1);
const [b, setB] = createSignal(2);

const aValue = a(); // effect 밖에서 읽음
createEffect(() => {
  console.log(aValue + b()); // a 구독 안 됨, b만 구독
});

setA(10); // 재실행 안 됨
setB(20); // 재실행됨 (값은 1 + 20 = 21, 옛 a 값)
```

"effect 함수 본문 안에서 직접 호출"되어야만 추적된다.

---

## ✨ 올바른 이해와 사용

### After: Signal은 호출되어야 살아난다

**✅ effect 본문 안에서 직접 호출**

```js
const [count, setCount] = createSignal(0);

createEffect(() => {
  console.log("count:", count()); // ✅ 매번 effect 실행 시 새로 구독
});

setCount(5); // effect 자동 재실행: "count: 5"
```

핵심: `count()`가 effect 함수 *내부에서* 호출되어야 한다. 그래야 호출 시점에 "지금 실행 중인 effect"를 알 수 있고, 자기 구독자 리스트에 등록한다.

**✅ Signal은 값과 구독자의 결합**

```js
// 개념적으로 Signal은 이런 구조
const signal = {
  value: 0,
  subscribers: new Set(), // 이 값을 읽은 effect/computed들
};

function read() {
  if (currentObserver) {
    signal.subscribers.add(currentObserver); // 자동 구독
  }
  return signal.value;
}

function write(v) {
  signal.value = v;
  signal.subscribers.forEach(s => s.run()); // 알림
}
```

---

## 🔬 내부 동작 원리

### 1. createSignal의 실제 구조

Solid의 `createSignal` 단순화 버전.

```js
let currentObserver = null; // 전역: "지금 실행 중인 effect"

function createSignal(initialValue) {
  let value = initialValue;
  const subscribers = new Set();

  const read = () => {
    if (currentObserver) {
      subscribers.add(currentObserver);
      currentObserver.dependencies.add(subscribers);
    }
    return value;
  };

  const write = (newValue) => {
    if (Object.is(value, newValue)) return; // 동일 값이면 무시
    value = newValue;
    // 복사본을 만들어 순회 (실행 중 구독자 변경 대비)
    for (const sub of [...subscribers]) {
      sub.run();
    }
  };

  return [read, write];
}
```

핵심은 세 가지.

1. **클로저로 `value`와 `subscribers`를 캡슐화** — 외부에서 직접 접근 불가
2. **`read`는 부수효과를 가진다** — 단순 반환이 아니라 *구독 등록*까지
3. **getter와 setter가 분리** — 의도하지 않은 쓰기를 컴파일러/런타임이 잡기 쉬움

### 2. 전역 컨텍스트 스택

`currentObserver`는 단일 변수가 아니라 *스택*이다. effect가 다른 effect 안에 중첩되면 push/pop.

```js
const observerStack = [];

function runEffect(fn) {
  const effect = {
    run: () => {
      observerStack.push(effect);
      currentObserver = effect;
      try {
        fn();
      } finally {
        observerStack.pop();
        currentObserver = observerStack[observerStack.length - 1] ?? null;
      }
    },
    dependencies: new Set(),
  };
  effect.run();
}
```

이 패턴 덕분에 *읽는 행위*만으로 "누가 나를 읽었지?"를 답할 수 있다. 명시적 `this` 없이 동적 스코프처럼 동작.

### 3. Signal은 "값 + 구독자 컬렉션"

Signal 객체는 두 가지 정보를 동시에 들고 있다.

| 측면 | 역할 |
|------|------|
| `value` | 현재 값 (동기 읽기 가능) |
| `subscribers` | 이 값을 읽은 모든 reactive 컨텍스트 |

이것이 Observable과 결정적으로 다른 지점이다. Observable은 *스트림(시간 축의 값 시퀀스)*인 반면, Signal은 *지금 이 순간의 값*에 구독 메커니즘이 붙은 것.

### 4. Pull-on-read vs Push

```
Observable (RxJS):
  source.next(v) ──push──> map ──push──> filter ──push──> subscriber
  (변경이 일어나면 즉시 다운스트림 전체로 흘려보냄)

Signal (Solid):
  setSignal(v) ──mark dirty──> subscribers
                                  ↓
                          effect.run() 시점에 다시 read()
                          (값을 "당겨오는" 시점은 effect 재실행 시)
```

Signal에서 setter는 "구독자에게 재실행하라고 통보"만 한다. 실제 값 계산은 구독자가 *자기 시점에 다시 read* 할 때 일어난다. 이 차이가 글리치 방지와 lazy 계산을 가능하게 한다 (Ch3-4 참고).

---

## 💻 실전 실험

### 실험 1: getter를 캐싱하면 구독이 끊긴다

```js
import { createSignal, createEffect } from "solid-js";

const [count, setCount] = createSignal(0);

// 케이스 A: effect 내부에서 매번 호출
createEffect(() => {
  console.log("A:", count());
});

// 케이스 B: 외부에서 캐싱
const cached = count;
createEffect(() => {
  console.log("B:", cached()); // 사실 동일 — getter 함수 자체는 동일
});

// 케이스 C: 값을 빼냄
const value = count();
createEffect(() => {
  console.log("C:", value); // 구독 안 됨
});

setCount(1);
// 출력: A: 1, B: 1
// C는 재실행 안 됨 — value는 그냥 0
```

핵심: getter *함수*를 전달하는 것은 OK. 호출 *결과*를 전달하면 끊긴다.

### 실험 2: 구독자 리스트 직접 관찰

미니 구현으로 내부 상태를 보자.

```js
function createSignal(initial) {
  let value = initial;
  const subs = new Set();
  return {
    read: () => {
      if (window.__currentObserver) {
        subs.add(window.__currentObserver);
      }
      return value;
    },
    write: (v) => {
      value = v;
      console.log(`  → 알림: ${subs.size}명의 구독자`);
      subs.forEach(s => s());
    },
    _subs: subs, // 디버깅용
  };
}

const count = createSignal(0);

window.__currentObserver = () => console.log("obs1 재실행");
count.read();
console.log("구독자 수:", count._subs.size); // 1

window.__currentObserver = () => console.log("obs2 재실행");
count.read();
console.log("구독자 수:", count._subs.size); // 2

window.__currentObserver = null;
count.write(5);
// → 알림: 2명의 구독자
// obs1 재실행
// obs2 재실행
```

### 실험 3: setter는 동등 비교로 노이즈를 막는다

```js
const [count, setCount] = createSignal(0);

let runs = 0;
createEffect(() => {
  count();
  runs++;
});

console.log(runs); // 1 (초기 실행)

setCount(0); // 동일 값 — Object.is(0, 0) → 무시
console.log(runs); // 1

setCount(1);
console.log(runs); // 2

setCount(NaN);
setCount(NaN); // Object.is(NaN, NaN) === true — 무시
console.log(runs); // 3
```

Solid는 `Object.is`를 기본 동등 비교로 쓴다. 객체는 참조 비교라 *같은 모양이라도 새 객체면 알림이 간다*.

---

## 📊 리렌더·번들 비교

### 카운터 컴포넌트 1000회 증가 시 작업량

| 방식 | DOM 작업 | 함수 재실행 | 비고 |
|------|----------|------------|------|
| React `useState` | 1000번 reconcile | 컴포넌트 1000번 | VDOM diff 매번 |
| Solid Signal | textNode.data 할당 1000번 | effect만 1000번 | 컴포넌트 함수는 1회 |
| RxJS BehaviorSubject | next 1000번 | subscribe 콜백 1000번 | 수동 cleanup 필요 |

### 런타임 크기 (gzipped, 2024년 기준)

| 라이브러리 | 크기 |
|-----------|------|
| Solid `createSignal` 코어 | ~3KB |
| Preact Signals | ~2KB |
| RxJS (`BehaviorSubject` + 몇 개 operator) | ~10KB+ |
| React useState (전체 React) | ~45KB |

Signal은 *기능당 크기*가 작다. 핵심 메커니즘이 단순하기 때문.

---

## 🤔 트레이드오프

**얻는 것**

- **자동 구독** — 의존성 선언 불필요. `count()` 읽는 곳이 곧 구독.
- **세밀함** — 컴포넌트 단위가 아니라 *값 단위* 추적. 영향 받는 effect만 실행.
- **동기 읽기** — 항상 현재 값을 즉시 얻을 수 있음 (Observable과 달리).
- **작은 런타임** — 핵심은 `read`/`write`/`currentObserver` 세 부품.

**잃는 것**

- **함수 호출 문법** — `count` 대신 `count()`. 처음엔 어색.
- **컨텍스트 의존성** — effect/computed *바깥*에서 읽으면 구독 안 됨. 헷갈리기 쉬움.
- **시간 축 연산 빈약** — debounce, throttle, 시퀀스 합성은 별도 유틸 필요 (RxJS가 강한 영역).
- **컴파일러와의 결합** — 진짜 세밀한 DOM 갱신은 컴파일러 도움이 필요 (Solid). 순수 런타임은 약간의 제약.

**언제 적합한가**

- UI 상태처럼 *지금 값*이 중요하고 구독이 흔한 경우 → Signal 강력
- 이벤트 스트림 / 시간 축 변환이 핵심인 경우 → Observable 적합
- 한 번 만들고 끝나는 정적 데이터 → 그냥 변수

---

## 📌 핵심 정리

- Signal은 **값 + 구독자 Set** — getter 호출이 구독 등록을 부수효과로 일으킨다.
- `read()`는 단순 반환이 아니라 *전역 currentObserver*를 자기 구독자에 추가한다.
- getter/setter 분리는 의도적이다. 함수 호출 자체가 추적 시점을 명확히 한다.
- Observable이 *push 스트림*이라면 Signal은 *pull-on-read* — setter는 "재실행해" 신호만 보내고, 값은 effect가 다시 read 할 때 가져온다.
- effect 본문 *내부에서 직접* `signal()`을 호출해야 추적된다. 외부 캐싱은 구독을 끊는다.
- 핵심 메커니즘이 단순해서 런타임이 작다 — 약 3KB로 전체 반응성을 표현.

---

## 🤔 생각해볼 문제

**Q1.** `const value = count();`를 effect 밖에서 했다면 `value`는 어떤 타입인가? 그리고 왜 그 `value`를 effect 안에서 써도 구독이 되지 않는가?

**Q2.** Signal의 setter가 `Object.is`로 동등 비교를 한다면, `setUser({...prevUser, name: "Tom"})`처럼 매번 새 객체를 만드는 패턴은 어떻게 동작할까? 효율적인가, 비효율적인가? 왜?

**Q3.** Observable과 Signal 둘 다 "값 변경을 알린다"는 점에서 비슷한데, "동기적으로 현재 값을 즉시 얻을 수 있는가"라는 질문에 어떻게 다른 답을 주는가?

> 💡 **해설**
>
> **Q1.** `count()`는 *호출 결과*이므로 `value`는 `number` (또는 Signal의 원시값 타입). 함수가 아닌 평범한 숫자다. effect 안에서 `value`를 사용해도 단순히 그 숫자를 읽을 뿐이고, Signal의 `read` 함수가 호출되지 않으므로 `currentObserver` 등록 로직이 실행되지 않는다. 추적의 진입점은 *함수 호출*이지 *값 사용*이 아니다.
>
> **Q2.** 매번 새 객체를 만들면 참조가 달라져 `Object.is`가 항상 `false`를 반환하고, 모든 구독자가 재실행된다. *원하는 동작*이긴 하다 (불변 업데이트의 본질). 다만 깊은 구조에서는 한 필드만 바뀌어도 객체 전체 참조가 바뀌므로, 그 객체를 통째로 구독한 effect는 무관한 필드 변경에도 실행된다. 이 때문에 Solid Store나 Vue처럼 *프로퍼티별 세밀 추적*을 지원하는 시스템이 등장한다 (Ch4 주제).
>
> **Q3.** Signal은 `value`를 클로저로 항상 보유하므로 `count()`는 언제든 동기적으로 현재 값을 반환한다. Observable은 "스트림 자체"가 본질이라 현재 값 개념이 약하다 — `BehaviorSubject.getValue()`처럼 명시적 메서드가 있어야 동기 접근 가능. Signal은 "값에 구독을 붙인 것", Observable은 "스트림에 구독을 붙인 것"이라는 본질 차이다.

---

<div align="center">

**[⬅️ 이전: 트레이드오프 — RTK](../flux-redux-unidirectional/05-tradeoffs-rtk.md)** | **[🏠 홈으로](../README.md)** | **[다음: 자동 의존성 추적 ➡️](./02-automatic-dependency-tracking.md)**

</div>
