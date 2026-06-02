# 글리치 없는 전파 — 일관된 업데이트 순서

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "글리치"란 정확히 무엇인가? 다이아몬드 의존성에서 왜 발생하는가?
- naive한 깊이 우선 전파는 왜 중간 비일관 상태를 노출하는가?
- 위상 정렬은 어떻게 글리치를 막는가? 큐 기반 디스패치의 핵심 아이디어는?
- `batch()`는 어떻게 여러 setter를 하나의 일관된 갱신으로 묶는가?
- Solid의 push-pull 하이브리드는 push-only(MobX 일부), pull-only(Knockout) 대비 어떤 이점이 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 다이아몬드에서 중간 상태가 보인다

다음 의존성 그래프를 보자.

```
        A
       / \
      B   C
       \ /
        D
```

코드로.

```js
const [a, setA] = createSignal(1);
const b = createMemo(() => a() * 2);     // a에 의존
const c = createMemo(() => a() + 1);     // a에 의존
const d = createMemo(() => b() + c());   // b, c에 의존
```

`setA(10)` 시 이상적 흐름: a → b, c (어느 순서든) → d. d는 *한 번만* 재계산되고, 그 때 b와 c가 *모두 새 값*이어야 한다.

naive하게 깊이 우선으로 전파하면.

```
setA(10)
  → b 재계산 (b = 20)
    → d 재계산 (b = 20, c = 아직 2!) ❌ 글리치: d = 22 (옛 c 사용)
  → c 재계산 (c = 11)
    → d 재계산 (b = 20, c = 11) ✅ d = 31
```

d가 *두 번* 재계산되고, 첫 번째 계산에서 **현실에 존재할 수 없는 값**(d=22, b가 갱신되었지만 c는 안 된 비일관 상태)이 나온다. 이게 *글리치*다.

이 비일관 상태가 UI에 잠깐이라도 노출되면 깜빡임, 잘못된 derived 데이터, 무한 루프(다른 effect가 그 값을 읽고 다시 변경) 같은 버그로 이어진다.

Signal 시스템의 핵심 보장: **글리치 없는 전파.** 모든 effect는 *항상 일관된 스냅샷*에서 실행된다. 이걸 어떻게 보장하는가가 이 장의 주제.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 순서를 가정하거나 batch를 잊기

**❌ 오해 1: setter 호출 순서에 의존**

```js
const [user, setUser] = createSignal({ name: "A" });
const [age, setAge] = createSignal(20);

createEffect(() => {
  console.log(user().name, age());
});

// "둘 다 바꾸고 싶다"
setUser({ name: "B" });
setAge(25);
// 출력: "B 20" → "B 25" — 중간 상태 노출!
```

effect가 *두 번* 실행된다. 사용자 입장에서는 "이름과 나이를 동시에 바꿨다"고 생각하지만, 시스템은 두 개의 독립 변경으로 처리.

**❌ 오해 2: batch 안에서 동기 read 기대**

```js
import { batch } from "solid-js";

batch(() => {
  setA(10);
  console.log(b()); // ❌ 기대: 20. 실제: 2 (아직 전파 안 됨)
  setC(5);
});
```

batch는 전파를 *지연*시킨다. batch 안에서는 derived 값이 *옛 값*일 수 있음. 명확한 멘탈 모델: batch 안은 *trigger만 모음*, 실제 재계산은 batch 종료 시 한 번.

**❌ 오해 3: 글리치를 다른 라이브러리에서도 같다고 가정**

```js
// RxJS — 기본적으로 글리치 발생
const a$ = new BehaviorSubject(1);
const b$ = a$.pipe(map(v => v * 2));
const c$ = a$.pipe(map(v => v + 1));
const d$ = combineLatest([b$, c$]).pipe(map(([b, c]) => b + c));

d$.subscribe(v => console.log("d:", v));
// 초기: d: 3 (2 + 1)
a$.next(10);
// d: 21 (20 + 1, c는 옛 값) ❌
// d: 31 (20 + 11) ✅
```

RxJS는 기본적으로 글리치를 노출한다. Signal 시스템은 *구조적으로* 막는다.

---

## ✨ 올바른 이해와 사용

### After: 시스템이 일관성을 보장한다고 믿고, 필요 시 batch

**✅ 다이아몬드는 자동으로 안전**

```js
const [a, setA] = createSignal(1);
const b = createMemo(() => a() * 2);
const c = createMemo(() => a() + 1);
const d = createMemo(() => b() + c());

createEffect(() => console.log("d:", d()));
// 초기: d: 3

setA(10);
// d: 31 — 한 번만 출력, b와 c가 모두 새 값일 때
```

Solid가 위상 정렬로 d가 *마지막에 한 번만* 재계산되도록 보장.

**✅ 여러 setter를 batch로 묶기**

```js
batch(() => {
  setUser({ name: "B" });
  setAge(25);
});
// effect 한 번만 실행: "B 25"
```

**✅ event handler는 자동 batch**

```jsx
<button onClick={() => {
  setUser({ name: "B" });
  setAge(25);
  // 이벤트 핸들러는 암묵적으로 batch — effect 한 번만 실행
}}>Update</button>
```

Solid 이벤트 핸들러는 자동으로 batch로 감싸진다. React의 자동 batching과 비슷.

---

## 🔬 내부 동작 원리

### 1. 위상 정렬과 dirty 마킹의 2-페이즈

Solid의 전파는 **2 페이즈**.

**Phase 1: Mark (dirty 전파)**

setter 호출 시, 영향 받는 노드들을 *재계산하지 않고* dirty 마킹만 한다.

```js
function write(signal, value) {
  signal.value = value;
  signal.state = DIRTY;
  // 모든 다운스트림에 STALE 마킹
  for (const sub of signal.observers) {
    markStale(sub);
  }
  schedule(flush); // 다음 마이크로태스크에 flush
}

function markStale(node) {
  if (node.state === CLEAN) {
    node.state = STALE; // "재계산 필요할 수도 있음"
    for (const sub of node.observers) {
      markStale(sub); // 재귀로 다운스트림 전부 마킹
    }
  }
}
```

이 페이즈는 *값을 계산하지 않는다*. 마킹만.

**Phase 2: Update (값 계산)**

flush 시점에 위상 정렬된 순서로 재계산.

```js
function flush() {
  for (const effect of effectQueue) {
    updateIfNecessary(effect);
  }
}

function updateIfNecessary(node) {
  if (node.state === CLEAN) return;

  // 1. 업스트림 의존성을 먼저 갱신
  for (const dep of node.sources) {
    updateIfNecessary(dep); // 재귀: 위에서부터 갱신
  }

  // 2. 자기 재계산
  if (node.state === DIRTY || hasChangedSource(node)) {
    runNode(node);
  }
  node.state = CLEAN;
}
```

핵심 트릭: **자신을 재계산하기 전에 업스트림을 모두 CLEAN으로 만든다.** d가 b와 c를 read 할 때, b와 c는 이미 새 값으로 갱신되어 있다. 글리치 불가능.

### 2. 디스패치 큐

```
시간 ──>
                                    flush()
setA(10) ──> [a dirty]              │
             [b, c, d stale]        │
setE(20) ──> [e dirty]              │
             [f stale]              │
                                    ↓
                          [b 갱신][c 갱신][d 갱신][e 갱신][f 갱신]
                                    │
                                effect 실행
```

setter는 큐에 작업을 *예약*만 한다. 마이크로태스크 boundary에서 flush. 이 사이의 모든 변경은 자동으로 batch.

### 3. Push-Pull 하이브리드

```
Push (MobX): setter → 모든 다운스트림에 즉시 새 값 전파
Pull (Knockout): getter 호출 시 stale이면 재계산 (lazy)
Push-Pull (Solid/S.js): setter는 stale 마킹만 (push), 값 계산은 read 시점에 lazy (pull)
```

Solid의 차별점.

- **setter는 가볍다** — 마킹만, 계산은 안 함
- **read는 lazy** — stale일 때만 재계산, 결과 캐싱
- **구독자 없으면 계산 안 함** — memo가 어디서도 read되지 않으면 stale이어도 갱신 비용 0
- **flush 시 일관된 스냅샷** — 위상 정렬로 글리치 차단

### 4. batch의 구현

```js
let batchDepth = 0;
const pendingNotifications = [];

function batch(fn) {
  batchDepth++;
  try {
    fn();
  } finally {
    batchDepth--;
    if (batchDepth === 0) {
      flush();
    }
  }
}

function write(signal, value) {
  signal.value = value;
  if (batchDepth > 0) {
    pendingNotifications.push(signal);
  } else {
    notifySubscribers(signal);
  }
}
```

batch 안에서는 마킹/통보를 *모아두고*, batch 종료 시 한 번에 flush. 같은 effect가 여러 signal에 구독되어 있어도 *단 한 번만* 실행.

### 5. S.js — 학술적 원형

Solid의 reactivity는 Adam Haile의 S.js를 발전시킨 것. S.js 논문은 "Synchronous Reactive Programming" 모델로 글리치 제거를 형식화했다. 핵심 아이디어:

- 모든 변경은 "step" 단위로 일어남
- 한 step 안에서 모든 노드는 *원자적*으로 일관된 새 값을 가짐
- 두 step 사이에 중간 상태 노출 불가

Solid가 이를 implementation으로 옮긴 결과가 위의 2-페이즈 알고리즘.

---

## 💻 실전 실험

### 실험 1: 다이아몬드에서 d가 몇 번 계산되는지

```js
import { createSignal, createMemo, createEffect } from "solid-js";

const [a, setA] = createSignal(1);

let bCount = 0, cCount = 0, dCount = 0;
const b = createMemo(() => { bCount++; return a() * 2; });
const c = createMemo(() => { cCount++; return a() + 1; });
const d = createMemo(() => { dCount++; return b() + c(); });

createEffect(() => d()); // 강제로 d를 활성화

console.log({ bCount, cCount, dCount }); // { b:1, c:1, d:1 }

setA(10);
console.log({ bCount, cCount, dCount }); // { b:2, c:2, d:2 } — d는 한 번만!

setA(20);
console.log({ bCount, cCount, dCount }); // { b:3, c:3, d:3 }
```

d가 *변경 한 번에 한 번만* 재계산. naive 전파라면 2번이 됐을 것.

### 실험 2: batch로 effect 실행 횟수 줄이기

```js
const [a, setA] = createSignal(0);
const [b, setB] = createSignal(0);

let effectRuns = 0;
createEffect(() => {
  effectRuns++;
  console.log(`run ${effectRuns}: a=${a()}, b=${b()}`);
});
// run 1: a=0, b=0

// batch 없이
setA(1);
setB(2);
// run 2: a=1, b=0
// run 3: a=1, b=2
console.log(effectRuns); // 3

// batch 사용
batch(() => {
  setA(10);
  setB(20);
});
// run 4: a=10, b=20
console.log(effectRuns); // 4 — 단 한 번 증가
```

### 실험 3: 글리치를 일부러 만들려고 시도

```js
const [a, setA] = createSignal(1);
const b = createMemo(() => a() * 2);
const c = createMemo(() => a() + 1);

createEffect(() => {
  const bv = b(), cv = c();
  // 만약 글리치가 있다면, 어떤 시점엔 (b가 새 값, c가 옛 값) 또는 그 반대가 보여야 함
  const invariant = bv === a() * 2 && cv === a() + 1;
  console.log({ a: a(), b: bv, c: cv, invariant });
});

for (let i = 0; i < 1000; i++) {
  setA(i);
}
// invariant: true가 영원히 유지됨 — 글리치 없음
```

1000번 변경에도 *불변 조건이 항상 성립*. Solid 보장.

---

## 📊 리렌더·번들 비교

### 다이아몬드 의존성 — d 재계산 횟수

| 시스템 | setA(10) 한 번에 d 재계산 |
|--------|-------------------------|
| Solid | 1회 (글리치 없음) |
| MobX | 1회 (자동 transaction) |
| RxJS (naive `combineLatest`) | 2회 (글리치 노출) |
| RxJS + `withLatestFrom` 수동 | 1회 (수동 조정) |
| 수동 EventEmitter | 2회 (글리치 발생 쉬움) |

### 1000 setter 호출의 effect 실행 횟수

| 시나리오 | Solid (no batch) | Solid (batch) | React (setState) |
|---------|------------------|---------------|------------------|
| 같은 effect가 보는 두 signal 변경 | 2000회 | 1회 | 1회 (자동 batching) |

### 작업량 모델

- **Push only (MobX 일부)**: 변경 시 다운스트림 *전부* 즉시 계산. read 비용은 0이지만 사용 안 하는 derived도 계산.
- **Pull only (Knockout)**: 변경 시 마킹만, read 시 lazy 계산. 글리치는 신경 써야 함.
- **Push-Pull (Solid)**: 두 페이즈 — push로 dirty 마킹, pull로 값 계산. 글리치 차단 + lazy.

---

## 🤔 트레이드오프

**얻는 것**

- **글리치 0** — 다이아몬드 의존성에서 자동으로 일관성 보장
- **자동 batching** — 이벤트 핸들러는 암묵적, 명시적은 `batch()`
- **Lazy 계산** — 구독자 없는 memo는 비용 0
- **예측 가능한 effect 실행 횟수** — 변경된 effect 수만큼

**잃는 것**

- **flush 시점이 비동기일 수 있음** — 마이크로태스크 boundary 이해 필요
- **batch 안 derived 값은 stale** — "왜 b()가 옛 값이지?" 혼란 가능
- **구현 복잡도** — 단순 push 모델보다 자료구조와 알고리즘이 정교
- **디버깅이 약간 복잡** — 의존성 그래프와 dirty/clean 상태를 함께 봐야 함

**MobX와의 비교**

MobX도 글리치 없는 전파 보장. 차이는.
- MobX는 *런타임 객체 그래프* (Proxy 기반), Solid는 *함수 호출 기반*.
- MobX의 `runInAction` ≈ Solid의 `batch`.
- MobX는 React 컴포넌트 *전체*를 reactive로 만들지만, Solid는 *DOM 노드* 수준 세밀.

---

## 📌 핵심 정리

- **글리치**: 다이아몬드 의존성에서 중간 비일관 상태가 노출되는 현상.
- Solid는 **2-페이즈 전파**: Phase 1 dirty 마킹 (push), Phase 2 위상 정렬 재계산 (pull).
- 위상 정렬은 "자신 계산 전에 모든 업스트림을 갱신"으로 구현. read 시점에 업스트림이 이미 새 값.
- **setter는 가볍다** — 마킹만, 실제 계산은 read 또는 effect flush 시점.
- `batch()`는 setter들을 모아 *한 번의 flush*로 처리. 이벤트 핸들러는 자동 batch.
- Push-pull 하이브리드: lazy 계산 + 글리치 차단 + 사용 안 하는 memo 비용 0.
- S.js의 학술적 모델이 Solid의 실용 구현으로 이어짐.

---

## 🤔 생각해볼 문제

**Q1.** 다이아몬드 그래프에서 d의 재계산을 1회로 줄이는 핵심 아이디어는 "업스트림을 먼저 갱신한다"였다. 그런데 *위상 정렬*을 명시적으로 하지 않고도 이게 가능한 이유는? (힌트: `updateIfNecessary`의 재귀)

**Q2.** `batch` 안에서 derived signal을 read 하면 옛 값이 나올 수 있다. 만약 batch 안에서 "최신 derived 값"을 보고 싶다면 어떻게 해야 할까? 또는 이걸 *원할 만한 시나리오*가 있는가?

**Q3.** Solid의 push-pull 모델은 "구독자 없는 memo는 계산되지 않는다"는 성질을 갖는다. 이는 *언제* 유용한가? 그리고 *언제 함정*이 될 수 있는가? (힌트: 부수효과를 가진 memo)

> 💡 **해설**
>
> **Q1.** `updateIfNecessary(node)`가 *자기 계산 전에* 모든 sources에 대해 재귀로 호출된다. 이게 사실상 위상 정렬을 수행한다 — DFS로 후위 순회하면 자연스럽게 위상 순서. 명시적 정렬 알고리즘(Kahn's) 없이도, 재귀 호출 순서가 의존성 순서를 보장. CLEAN 마킹으로 중복 방문 방지.
>
> **Q2.** Solid의 derived signal(memo)은 read 시점에 stale이면 재계산하므로, batch 안에서도 *명시적으로* `b()`를 호출하면 새 값을 계산해서 반환할 수 있다 — 실제로 Solid memo는 이렇게 동작한다. 즉 batch 안에서 derived 옛 값을 보는 건 effect (구독자)의 *재실행 타이밍* 문제이지 read 자체는 신선. "batch 안에서 최신 derived를 보고 조건부로 추가 setter 호출"이 정당한 시나리오. 예: 검증 로직.
>
> **Q3.** 유용한 경우: 비싼 계산을 가진 memo가 일시적으로 unmount되면 (구독자 0) 자동으로 비활성화. 메모리 누수 없이 자연스러운 GC. 함정: memo 안에 부수효과(외부 변수 변경, console.log)를 넣으면 *호출되지 않을 수 있다*. 또 memo가 다른 memo만 구독하고 있고 그 derived가 어디서도 사용 안 되면 체인 전체가 비활성. "왜 내 console.log가 안 찍히지?"의 흔한 원인. effect로 명시적 구독해야 항상 실행.

---

<div align="center">

**[⬅️ 이전: 세밀 갱신](./03-fine-grained-dom-update.md)** | **[🏠 홈으로](../README.md)** | **[다음: Signal vs VDOM ➡️](./05-signal-vs-vdom.md)**

</div>
