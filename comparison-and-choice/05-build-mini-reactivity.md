# 종합 — 미니 Signal/Proxy 반응성 직접 구현

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `signal()`, `computed()`, `effect()`를 ~100줄로 직접 구현하면 *자동 의존성 추적*의 원리가 어떻게 드러나는가?
- `proxy` 기반 observable을 손으로 만들면 MobX/Valtio가 내부에서 *무엇을* 하는지 어떻게 체득되는가?
- 의존성 그래프를 *동적으로 재구성*하는 메커니즘(이전 의존성 cleanup + 새 의존성 등록)이 왜 필수인가?
- 글리치 없는 전파를 위해서는 단순 push 알림으로 부족하다. 어떤 *스케줄링*이 필요한가?
- 학습 다음 단계: Reactivity-State-Compared 레포로 가서 *웹 외 환경*과 비교할 때 무엇을 가지고 가야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 라이브러리는 "마법"처럼 보인다

```typescript
import { createSignal, createMemo, createEffect } from 'solid-js';

const [count, setCount] = createSignal(0);
const double = createMemo(() => count() * 2);
createEffect(() => console.log(double()));

setCount(1);  // 출력: 2
setCount(2);  // 출력: 4
```

`createMemo` 내부에서 `count()`가 호출되었다는 사실을 *어떻게* 알아냈을까? `double` 함수 안에서 *어떤* signal들을 읽었는지 어떻게 기록할까? 이 마법은 사실 **단순한 전역 변수**에서 시작합니다 — 그리고 직접 구현하면 5분 안에 이해됩니다.

이 문서는 ~100줄짜리 *완전 동작하는* 미니 reactivity 시스템을 만들고, 마지막에 `proxy` 기반 자동 추적까지 확장합니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: "Signal은 너무 복잡해서 직접 못 만들 거다"

```typescript
// ❌ "라이브러리 코드는 수만 줄, 손으로는 불가능"
// 실제로는 핵심이 ~100줄. 99%는 최적화·SSR·edge case 처리
```

### Before 2: "Observer 패턴이랑 같은 거 아니야?"

```typescript
// ❌ Observer = 명시적 subscribe
emitter.on('change', cb);
emitter.emit('change', value);

// ✅ Signal = *읽기 자체*가 자동 subscribe
// → 핵심 차이는 "수동 등록 vs 자동 등록"
```

### Before 3: "Proxy로 객체 감싸면 자동인데?"

```typescript
// ❌ Proxy로 set 트랩만 잡으면 끝
const p = new Proxy({}, { set: (t, k, v) => { /* notify */ t[k] = v; return true; } });
// 이건 "변경 알림"이지 "자동 의존성 추적"이 아님
// 어떤 *읽기*가 어떤 *알림*과 짝지어야 하는지의 메커니즘은 별도
```

---

## ✨ 올바른 이해와 사용

### After: 핵심은 *세 가지 부품*

```
1. Signal: 값을 보관하고 구독자 목록을 가짐
2. Effect: 실행 시 현재 자신을 "현재 observer"로 등록 → signal getter가 자동 구독
3. 전역 currentObserver 스택: effect 실행의 시작/끝에 push/pop
```

이 셋만 있으면 자동 의존성 추적이 동작합니다. computed/memo는 effect의 *결과를 캐싱하는* 변형일 뿐입니다.

---

## 🔬 내부 동작 원리

### 1. 미니 Signal/Effect/Memo 구현 (~80줄)

```typescript
// === mini-reactivity.ts ===

// 현재 실행 중인 observer (effect 또는 memo). 의존성 자동 등록의 핵심.
let currentObserver: Computation | null = null;

interface Computation {
  fn: () => void;
  deps: Set<Signal<any>>;
}

class Signal<T> {
  private value: T;
  private subscribers = new Set<Computation>();

  constructor(initial: T) {
    this.value = initial;
  }

  get(): T {
    // 읽기 = 현재 observer가 있으면 구독 등록
    if (currentObserver) {
      this.subscribers.add(currentObserver);
      currentObserver.deps.add(this);
    }
    return this.value;
  }

  set(next: T) {
    if (Object.is(this.value, next)) return;  // 같은 값이면 통지 안 함
    this.value = next;
    // 구독자 복사 후 실행 (실행 중 구독 변경 가능)
    const subs = [...this.subscribers];
    for (const sub of subs) {
      runComputation(sub);
    }
  }
}

function runComputation(c: Computation) {
  // 이전 의존성 정리
  for (const signal of c.deps) {
    (signal as any).subscribers.delete(c);
  }
  c.deps.clear();

  // 새 observer로 등록
  const prev = currentObserver;
  currentObserver = c;
  try {
    c.fn();
  } finally {
    currentObserver = prev;
  }
}

// === 공개 API ===

export function signal<T>(initial: T): [() => T, (v: T) => void] {
  const s = new Signal(initial);
  return [s.get.bind(s), s.set.bind(s)];
}

export function effect(fn: () => void): void {
  const c: Computation = { fn, deps: new Set() };
  runComputation(c);
}

export function computed<T>(fn: () => T): () => T {
  const result = new Signal<T | undefined>(undefined);
  effect(() => {
    result.set(fn() as T);
  });
  return result.get.bind(result) as () => T;
}
```

### 2. 동작 확인

```typescript
const [count, setCount] = signal(0);
const double = computed(() => count() * 2);
effect(() => console.log(`double = ${double()}`));

setCount(1);  // double = 2
setCount(2);  // double = 4
setCount(2);  // (출력 없음 — 같은 값, 통지 안 함)
```

**어떻게 동작했는가**:
1. `effect(() => console.log(...))` 실행 → `currentObserver = effect의 Computation`
2. `console.log` 안에서 `double()` 호출 → `double`의 Signal `result.get()`
3. `result.get()`이 자기 자신을 `currentObserver.deps`에 등록 → `effect`가 `result`를 구독
4. `result.get()`이 *값을 반환할 뿐*이지만, 그 값은 *이미* `double`의 computed effect가 계산해서 넣어둔 것
5. `setCount(1)` → `count`의 Signal `set()` → 구독자(`double`의 computed) 재실행
6. `double`의 computed가 `result.set(2)` 호출 → `result`의 구독자(`effect`) 재실행 → 출력

자동 의존성 추적은 **전역 변수 + getter 후크**의 결합입니다. *마법이 아닙니다*.

### 3. 동적 의존성 — 분기 처리

```typescript
const [flag, setFlag] = signal(true);
const [a, setA] = signal('A');
const [b, setB] = signal('B');

effect(() => {
  console.log(flag() ? a() : b());
});
// 초기: true → "A" 출력, 의존성 = { flag, a }
setA('A2');  // → "A2" 출력 (a가 의존성)
setB('B2');  // → 출력 없음 (b는 의존성이 아님)

setFlag(false);
// 의존성 재구성: { flag, b }
// 출력 "B2"

setA('A3');  // → 출력 없음! (a는 이제 의존성이 아님)
setB('B3');  // → "B3" 출력
```

`runComputation`이 매번 *이전 의존성을 정리하고 새로 등록*하기 때문에 의존성 그래프가 *실행 경로*에 따라 동적으로 변합니다. 이게 Signal과 정적 `useEffect(..., [deps])`의 결정적 차이입니다.

### 4. 글리치 방지를 위한 batch

위 코드의 문제: 한 번에 여러 signal을 set하면 *각각* 통지되어 *중간 비일관 상태*가 effect에 노출됩니다.

```typescript
const [a, setA] = signal(1);
const [b, setB] = signal(2);
const sum = computed(() => a() + b());
effect(() => console.log(sum()));  // 3

setA(10);  // 12 (b=2 그대로)
setB(20);  // 30
// → 출력 두 번, 그 중 12는 "글리치"
```

해결책: batch + 마이크로태스크 스케줄링.

```typescript
let batchDepth = 0;
const pending = new Set<Computation>();

function schedule(c: Computation) {
  pending.add(c);
  if (batchDepth === 0) flush();
}

function flush() {
  const queue = [...pending];
  pending.clear();
  for (const c of queue) runComputation(c);
}

export function batch(fn: () => void) {
  batchDepth++;
  try { fn(); }
  finally {
    batchDepth--;
    if (batchDepth === 0) flush();
  }
}

// Signal.set에서 직접 runComputation 대신 schedule(sub) 호출
```

```typescript
batch(() => {
  setA(10);
  setB(20);
});
// → 출력 1번 (30)
```

Solid는 더 정교한 위상 정렬 + push-pull 하이브리드를 사용하지만(Ch3-04 참고), 핵심 아이디어는 *스케줄링*입니다.

### 5. Proxy 기반 자동 추적 (미니 Valtio/MobX)

```typescript
// Object → 각 키마다 signal로 변환
function reactive<T extends object>(target: T): T {
  const signals = new Map<string | symbol, Signal<any>>();

  return new Proxy(target, {
    get(t, key) {
      if (!signals.has(key)) {
        signals.set(key, new Signal((t as any)[key]));
      }
      return signals.get(key)!.get();
    },
    set(t, key, value) {
      if (!signals.has(key)) {
        signals.set(key, new Signal(value));
      } else {
        signals.get(key)!.set(value);
      }
      (t as any)[key] = value;
      return true;
    },
  }) as T;
}

// 사용
const state = reactive({ count: 0, name: 'IQ' });

effect(() => console.log(state.count));
// 의존성 = { count signal }

state.count = 1;  // 출력: 1
state.name = 'foo';  // 출력 없음 (name signal은 의존성 아님)
```

이게 Valtio/MobX의 *코어 아이디어*입니다. 실제 라이브러리는 중첩 객체(lazy reactive), 배열, Map/Set, weakref 정리, React 통합 등을 추가하지만 기본 골격은 같습니다.

---

## 💻 실전 실험

### 실험 1: 위 코드를 그대로 돌려보기

```typescript
// mini-reactivity.ts에 위 코드 저장 후:
import { signal, effect, computed, batch } from './mini-reactivity';

const [count, setCount] = signal(0);
const double = computed(() => count() * 2);
const quad = computed(() => double() * 2);
effect(() => console.log(`count=${count()}, double=${double()}, quad=${quad()}`));

setCount(5);
// 출력: count=5, double=10, quad=20

batch(() => {
  setCount(10);
  setCount(20);
});
// 출력 1번: count=20, double=40, quad=80
```

### 실험 2: React에 연결

```typescript
import { useSyncExternalStore } from 'react';

export function useSignal<T>(getter: () => T): T {
  return useSyncExternalStore(
    (cb) => {
      const dispose = effect(() => { getter(); cb(); });
      return () => { /* dispose 구현 추가 필요 */ };
    },
    getter,
    getter
  );
}

// React 컴포넌트에서:
function Counter() {
  const c = useSignal(count);
  return <div>{c}</div>;
}
```

Preact Signals + React가 이 변형입니다. 단, 정밀도는 컴포넌트 단위에 머무릅니다.

### 실험 3: 직접 만든 게 MobX/Valtio와 어떻게 다른지 비교

```
미니 구현이 *안 다루는 것*:
  - 중첩 객체 lazy proxy
  - 배열의 length / push / splice
  - Map/Set
  - React Strict Mode 이중 렌더 보정
  - 동시성 모드 tearing 방지
  - SSR 직렬화
  - DevTools 통합
  - 메모리 누수 방지 (weakref)
  - 성능 최적화 (Set 대신 Linked List 등)

실제 라이브러리의 99% 코드는 이것들.
핵심 아이디어는 위 100줄에 다 있음.
```

---

## 📊 리렌더·번들 비교

미니 reactivity 직접 구현 결과:

```
번들 크기 : ~1KB (TypeScript 빌드 후)
기능      : 자동 의존성 추적, computed, effect, batch
미흡      : 중첩 객체, 배열 변경, React Strict Mode

실제 라이브러리와의 위치:
  Preact Signals (~1.4KB) — 가장 가까움, 동급
  Solid (~7KB)           — 컴파일러 포함, 위상 정렬 정교
  MobX (~6KB + 2KB)      — 클래스 OOP, observable 데코레이터
  Valtio (~3.2KB)         — Proxy 기반 + useSnapshot 통합
```

---

## 🤔 트레이드오프

```
직접 만들어 학습할 가치:
  ✅ 자동 의존성 추적의 본질 이해
  ✅ 라이브러리 디버깅 능력 향상
  ✅ "왜 이 컴포넌트가 리렌더됐는지" 추론 가능
  ✅ 새 라이브러리 학습이 빨라짐 (개념 같음)

직접 만들어 *사용*하면 안 되는 이유:
  ❌ 엣지 케이스 미흡
  ❌ React 동시성 모드 호환 불가
  ❌ SSR, DevTools 등 인프라 없음
  ❌ 메모리 누수 방지 미흡
  → 학습용으로만, 프로덕션은 라이브러리

학습 후 다음 단계:
  → Solid 공식 reactivity 가이드 읽기
  → MobX 소스 일부 읽기 (Atom, Derivation 클래스)
  → Vue 3 reactivity 패키지 (@vue/reactivity) 단독으로 써보기
  → reactivity-state-compared 레포로 가서 *웹 외 환경*과 비교
```

---

## 📌 핵심 정리

```
자동 의존성 추적의 본질
─────────────────────────────────────────────────────
1. 전역 currentObserver 변수
2. effect 실행 시작/끝에 push/pop
3. signal getter가 currentObserver를 자기 구독자로 등록
4. signal setter가 구독자를 모두 재실행

동적 의존성 그래프
─────────────────────────────────────────────────────
runComputation: 이전 deps 정리 → 새 deps 등록
→ 분기 경로에 따라 의존성 변함
→ useEffect의 정적 [deps]와 다름

글리치 방지 = 스케줄링
─────────────────────────────────────────────────────
batch + flush 패턴
또는 마이크로태스크 + 위상 정렬 (Solid)

Proxy 기반 = signal 자동 생성
─────────────────────────────────────────────────────
객체 키마다 signal
get → 자동 구독
set → 자동 통지

실제 라이브러리의 추가 99%
─────────────────────────────────────────────────────
- 중첩 객체 lazy proxy
- 배열/Map/Set 핸들링
- React 통합 (useSyncExternalStore)
- 동시성 모드 안전성
- SSR, DevTools, 메모리 관리
```

---

## 🎓 학습 다음 단계

### 1. Reactivity-State-Compared 레포로

이 레포가 *웹 측 입력*으로 사용되는 **수렴 레포**가 있습니다.

```
Web Signal (Solid)         ↔  웹의 세밀 반응성
Compose Snapshot (Android) ↔  스냅샷 격리 + 자동 추적
SwiftUI AttributeGraph     ↔  의존성 그래프 + 무효화 전파
Database MVCC              ↔  버전 기반 격리 + 일관성

같은 문제 (어떻게 변경을 정확히 전파할 것인가)
다른 환경 (UI / 모바일 / 데이터베이스)
다른 해법
```

본 레포 35개 문서를 다 읽었다면, 다음으로 reactivity-state-compared에서 *모바일/DB 측의 답*을 비교 학습할 차례입니다.

### 2. Solid 공식 문서

[https://www.solidjs.com/guides/reactivity](https://www.solidjs.com/guides/reactivity) — 본 미니 구현을 정교화한 형태. 위상 정렬, batch flush, owner 트리(메모리 정리)를 다룹니다.

### 3. MobX 소스 읽기

`mobx/src/core` 디렉터리의 `atom.ts`, `derivation.ts`, `reaction.ts`. 우리가 만든 Signal/Computation/Effect와 같은 개념입니다.

### 4. Vue 3 @vue/reactivity 단독 사용

```bash
npm i @vue/reactivity
```

```typescript
import { ref, effect, computed } from '@vue/reactivity';

const count = ref(0);
const double = computed(() => count.value * 2);
effect(() => console.log(double.value));

count.value = 1;
```

본 미니 구현과 거의 같은 API. Vue 프레임워크 없이도 쓸 수 있는 reactivity 엔진.

---

## 🤔 생각해볼 문제

**Q1.** 본 미니 구현의 `Signal.set`은 *동기적으로* 모든 구독자를 실행한다. 이게 *deep recursion*을 만들 수 있는 시나리오는? 그걸 막으려면?

**Q2.** Proxy 기반 `reactive()`에서 중첩 객체는 자동으로 reactive가 되지 않는다 (`state.user.name` 변경 시 `effect`가 안 깨어남). 어떻게 확장해야 하는가? lazy vs eager 두 접근의 트레이드오프는?

**Q3.** 컴포넌트가 unmount되면 그 컴포넌트의 effect가 등록한 구독은 *정리*되어야 한다. 본 미니 구현에는 `dispose` 메커니즘이 없다. 어떻게 추가해야 메모리 누수가 없는가? Solid의 *owner 트리*가 같은 문제를 어떻게 푸는가?

> 💡 **해설**
>
> **Q1.** Signal A의 set이 effect를 실행하고, 그 effect가 다시 Signal A를 set하면 무한 재귀가 발생한다 (또는 Signal A → effect → Signal B → effect2 → Signal A 같은 사이클). 막는 방법: (a) `set` 호출 시 *현재 실행 중인 computation 안*이면 schedule만 하고 즉시 실행 안 함 (batch와 비슷한 효과), (b) effect 실행 횟수에 깊이 제한 (Solid는 일정 깊이 이상이면 에러), (c) 컴파일 타임에 사이클 정적 분석. 실용적으로는 (a) + 개발 모드 경고가 일반적이다.
>
> **Q2.** 중첩 객체를 reactive로 만드는 방법: **lazy 접근** — `get` 트랩에서 값이 객체면 *그때* reactive로 감싸 캐싱. 장점: 사용되지 않는 깊은 가지는 wrapping 비용 없음. 단점: 같은 객체 참조가 *항상 같은 proxy*임을 보장하려면 WeakMap 캐시 필요. **eager 접근** — 초기화 시 객체를 전체 순회하며 모든 중첩을 wrapping. 장점: 단순. 단점: 큰 트리는 초기 비용 큼, 새로 할당된 객체에 다시 적용 필요. Valtio는 lazy + WeakMap, MobX는 데코레이터로 명시적 (혹은 `makeAutoObservable`).
>
> **Q3.** Computation에 `cleanup` 콜백을 등록한다. effect 함수가 반환한 cleanup 함수를 다음 실행 직전에 호출. dispose API는 effect가 등록한 deps를 모두 정리. 컴포넌트 단위로는: React useEffect의 cleanup으로 dispose 호출. Solid의 *owner 트리*는 더 정교하다: effect들이 부모-자식 관계를 형성해서, 부모가 dispose되면 모든 자식 effect가 자동 dispose. 컴포넌트가 unmount = 그 컴포넌트의 owner가 dispose = 안의 모든 effect/computed 자동 정리. 메모리 누수가 구조적으로 어렵다. 미니 구현에 추가하려면 `currentObserver`와 함께 `currentOwner` 스택을 두고, owner 안에 자식 computation 배열을 두는 식이다.

---

<div align="center">

**[⬅️ 이전: 선택 가이드](./04-selection-guide.md)** | **[🏠 홈으로](../README.md)**

</div>
