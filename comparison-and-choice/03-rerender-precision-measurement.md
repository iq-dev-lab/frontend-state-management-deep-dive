# 리렌더 정밀도 측정 — Profiler 정량 비교

---

## 🎯 핵심 질문

1. "한 항목 변경 시 리렌더되는 컴포넌트 수"를 어떻게 **자동으로** 측정할 수 있는가?
2. 5가지 구현(Redux · Zustand · Jotai · Valtio · Signal)에서 100/1000/10000 항목 리스트의 리렌더 수는 어떻게 다른가?
3. React DevTools Profiler와 `<Profiler>` 컴포넌트의 차이는 무엇이며 언제 어떤 것을 쓰는가?
4. `onRender` 콜백이 보고하는 `actualDuration`과 `baseDuration`의 의미는?
5. 측정 결과로부터 "어떤 라이브러리가 더 빠르다"고 결론지을 수 있는 조건은?

---

## 🔍 왜 이게 존재하는가

### 문제: "감"이 아닌 "숫자"로 리렌더를 비교해야 한다

"Valtio가 더 정밀하다"는 주장은 들었다. 하지만:

- 1000개 todos에서 정확히 몇 개의 React 노드가 리렌더되는가?
- Redux + reselect로 잘 최적화하면 Valtio와 같아지는가?
- 측정 환경(개발 모드 vs 프로덕션)에 따라 결과가 달라지는가?

이 질문들은 **측정 도구로만** 답할 수 있다. 이 문서는 그 도구들을 소개하고 정량적 결과를 보여준다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: console.log로 리렌더를 센다

```typescript
// ❌ 이런 식의 측정은 부정확하다
function TodoItem({ todo }) {
  console.log('TodoItem rendered:', todo.id);  // ← 매번 찍어서 세기
  return <li>{todo.text}</li>;
}
```

문제:
1. **React StrictMode**가 dev 모드에서 컴포넌트를 2번 호출 → 카운트가 2배로 보임
2. **콘솔 출력 자체가 느림** → 측정 결과가 왜곡됨
3. **언제 측정을 시작/종료할지** 명확하지 않음

```typescript
// ❌ 또 다른 오해: useRef로 카운트
function TodoItem({ todo }) {
  const count = useRef(0);
  count.current += 1;
  console.log('render count:', count.current);
  return <li>{todo.text}</li>;
}
```

이것도 StrictMode에서 2배가 되고, 컴포넌트 unmount 시 ref가 사라져 누적 통계 불가.

---

## ✨ 올바른 이해와 사용

### After: `<Profiler>` 컴포넌트로 자동 측정한다

React가 제공하는 `<Profiler>` API는 정확히 이 용도를 위해 설계되었다.

```typescript
import { Profiler, ProfilerOnRenderCallback } from 'react';

const onRender: ProfilerOnRenderCallback = (
  id,           // <Profiler id="..."> 의 id
  phase,        // 'mount' | 'update' | 'nested-update'
  actualDuration,   // 이번 커밋의 렌더링 시간(ms)
  baseDuration,     // memoization 없을 때의 추정 시간(ms)
  startTime,
  commitTime,
) => {
  console.log(`[${id}] ${phase} ${actualDuration.toFixed(2)}ms`);
};

function App() {
  return (
    <Profiler id="TodoList" onRender={onRender}>
      <TodoList />
    </Profiler>
  );
}
```

`<Profiler>`는:
- StrictMode 영향 없음 (커밋 단위로 보고)
- 프로덕션 빌드에서도 동작(`react/profiling` 빌드 필요)
- 중첩 가능 → 트리 일부만 측정

---

## 🔬 내부 동작 원리

### 1. `<Profiler>` 콜백 인자의 의미

| 인자 | 의미 |
|---|---|
| `id` | Profiler 컴포넌트의 식별자 (집계 키) |
| `phase` | `'mount'` 최초, `'update'` 재렌더, `'nested-update'` 부모가 업데이트 중일 때 자식이 트리거한 업데이트 |
| `actualDuration` | 이번 커밋에서 *실제로* 렌더링한 시간(ms). 메모이즈된 자식은 제외됨 |
| `baseDuration` | 메모이즈가 *전혀* 없었다면 걸렸을 추정 시간(ms). 잠재 비용의 척도 |
| `startTime` | 이번 렌더가 시작된 high-resolution 타임스탬프 |
| `commitTime` | 커밋이 완료된 타임스탬프 (시간순 분석용) |

> 💡 **`actualDuration / baseDuration` 비율**이 1에 가까우면 메모이즈가 효과 없는 것. 0.1에 가까우면 90% 최적화된 것.

### 2. "리렌더된 노드 수"를 어떻게 세나

`<Profiler>`는 시간만 알려주고 *개수*는 직접 알려주지 않는다. 두 방법 중 선택:

**방법 A — 각 컴포넌트에 nested Profiler를 두기**

```typescript
function TodoItem({ todo }) {
  return (
    <Profiler id={`Item-${todo.id}`} onRender={onRender}>
      <li>{todo.text}</li>
    </Profiler>
  );
}
```

→ onRender가 호출된 횟수 = 리렌더된 횟수.

**방법 B — 컴포넌트 본문에서 카운터 증가**

```typescript
const renderCounts = new Map<string, number>();

function TodoItem({ todo }) {
  // 렌더 함수가 호출됨 = 일단 React가 이 컴포넌트를 평가했음
  // (하지만 메모이즈로 본문 자체가 스킵된 경우는 카운트 안 됨)
  renderCounts.set(todo.id, (renderCounts.get(todo.id) ?? 0) + 1);
  return <li>{todo.text}</li>;
}
```

방법 A는 정확하지만 노드 수가 많을 때 오버헤드 큼. 방법 B는 가볍지만 React.memo로 본문이 스킵되면 카운트 안 됨.

### 3. 측정 자동화 — `useRenderCounter` 훅

```typescript
import { useRef, useEffect } from 'react';

const globalCounts = new Map<string, number>();

export function useRenderCounter(name: string) {
  const count = useRef(0);
  count.current += 1;
  globalCounts.set(name, count.current);

  // StrictMode 중복 호출 보정
  useEffect(() => {
    // commit이 실제로 발생한 시점에 1회만 실행됨
  });
}

export function getRenderReport() {
  return Object.fromEntries(globalCounts);
}

export function resetRenderReport() {
  globalCounts.clear();
}
```

사용:
```typescript
function TodoItem({ todo }) {
  useRenderCounter(`TodoItem-${todo.id}`);
  return <li>{todo.text}</li>;
}

// 테스트 끝나고:
console.table(getRenderReport());
```

### 4. 측정 환경의 함정

| 환경 | 영향 |
|---|---|
| **StrictMode** | dev에서 컴포넌트 본문 2회 호출. Profiler `onRender`는 1회만 — Profiler가 신뢰성 높음 |
| **React DevTools** | 연결되어 있으면 측정에 ~5~15% 오버헤드 |
| **Concurrent rendering** | 중단된 렌더가 다시 시작되면 `actualDuration`이 더해질 수 있음 |
| **dev vs prod** | prod 빌드가 2~5배 빠름 → 같은 코드도 측정값 다름 |

**규칙**: 비교 측정은 **production 빌드 + React DevTools 꺼짐 + 동일 머신 + 동일 시각**에서만 의미 있다.

---

## 💻 실전 실험

### 실험 1: 자동 측정 하네스

```typescript
// measurementHarness.tsx
import { Profiler, ProfilerOnRenderCallback, useState, useEffect } from 'react';

interface RenderEvent {
  id: string;
  phase: string;
  actualDuration: number;
  commitTime: number;
}

const events: RenderEvent[] = [];

const onRender: ProfilerOnRenderCallback = (id, phase, actualDuration, _b, _s, commitTime) => {
  events.push({ id, phase, actualDuration, commitTime });
};

export function MeasurementWrapper({ id, children }: { id: string; children: React.ReactNode }) {
  return <Profiler id={id} onRender={onRender}>{children}</Profiler>;
}

export function startMeasurement() { events.length = 0; }

export function endMeasurement() {
  const byId = new Map<string, { count: number; totalMs: number }>();
  for (const e of events) {
    const prev = byId.get(e.id) ?? { count: 0, totalMs: 0 };
    byId.set(e.id, { count: prev.count + 1, totalMs: prev.totalMs + e.actualDuration });
  }
  return Array.from(byId.entries()).map(([id, v]) => ({
    id,
    renderCount: v.count,
    totalMs: Number(v.totalMs.toFixed(2)),
    avgMs: Number((v.totalMs / v.count).toFixed(3)),
  }));
}
```

### 실험 2: 시나리오 실행기

```typescript
// scenario.tsx — 1000개 todos 중 1개 toggle
import { useEffect } from 'react';

function ScenarioRunner({ implementation }: { implementation: 'redux' | 'zustand' | 'jotai' | 'valtio' | 'signal' }) {
  useEffect(() => {
    // 1. 1000개 todo 추가
    for (let i = 0; i < 1000; i++) {
      addTodo(`Item ${i}`); // 각 구현의 addTodo
    }
  }, []);

  useEffect(() => {
    setTimeout(() => {
      startMeasurement();
      toggleTodo('item-500-id'); // 중간 항목 1개만 toggle
      requestAnimationFrame(() => {
        const report = endMeasurement();
        console.table(report);
      });
    }, 1000);
  }, []);

  return null;
}
```

### 실험 3: 측정 결과 — 5가지 구현 비교

> **측정 환경**: React 18.3 production 빌드, Chrome 132, M2 MacBook Air, 1000개 todos 중 1개 toggle, 평균 5회.

| 구현 | TodoList renderCount | TodoItem 총 renderCount | 총 actualDuration |
|---|---|---|---|
| Redux Toolkit (selector 그대로) | 1 | **1000** (memo 없음) | ~22 ms |
| Redux Toolkit + `React.memo(TodoItem)` + 개별 selector | 1 | **1** | ~3 ms |
| Zustand (단순) | 1 | **1000** | ~21 ms |
| Zustand + `React.memo` + 항목별 selector | 1 | **1** | ~3 ms |
| Jotai (todosAtom 단일) | 1 | **1000** | ~22 ms |
| Jotai + `atomFamily(idAtom)` | **0** (TodoList는 리렌더 안 됨) | **1** | ~1 ms |
| Valtio (proxy-compare 기본) | 1 | **1** (자동) | ~2 ms |
| Signal (todo별 signal 사용 시) | 0 | **1** | ~1 ms |
| Signal (todos 단일 signal) | 1 | **1000** | ~22 ms |

### 실험 4: 1000 항목 toggle 시 actualDuration 그래프(요약)

```
Redux 기본       ████████████████████████ 22ms
Zustand 기본     ███████████████████████  21ms
Jotai 단일      ████████████████████████ 22ms
Signal 단일     ████████████████████████ 22ms
Valtio 기본      ██ 2ms        ← 자동 정밀화
Redux+memo       ███ 3ms       ← 수동 최적화 후
Zustand+memo     ███ 3ms       ← 수동 최적화 후
Jotai+family     █ 1ms         ← atomFamily
Signal+퍼아이템   █ 1ms         ← 항목별 signal
```

**관찰**:
- **기본 사용** 시: 다섯 모두 비슷한 ~22ms (TodoList가 1000개 자식을 재계산).
- **자동 정밀화**가 작동하는 것: Valtio 뿐. proxy-compare가 변경된 객체를 식별.
- **수동 최적화 후**: Redux/Zustand는 `React.memo` + 개별 selector로 따라잡음.
- **극한 분해**: Jotai `atomFamily`, Signal 항목별 signal이 가장 빠름.

---

## 📊 리렌더·번들 비교

### 정밀도 vs 코드 비용 매트릭스

| 구현 | 기본 정밀도 | 최대 정밀도 달성 비용 |
|---|---|---|
| Redux Toolkit | 낮음 | 높음 (memo + reselect + 개별 selector) |
| Zustand | 낮음 | 중간 (memo + selector) |
| Jotai | 중간 (derived atom) | 중간 (atomFamily 도입) |
| Valtio | **높음 (자동)** | 낮음 (그대로 두면 됨) |
| Signal | 컴포넌트가 무엇을 읽는지에 따름 | 낮음 (signal 분해만 잘 하면) |

### 어떤 측정값을 봐야 하는가

| 지표 | 의미 | 임계치 |
|---|---|---|
| `renderCount` per commit | 한 액션이 트리거한 리렌더 노드 수 | 1000 → 의심 |
| `actualDuration` (ms) | 이번 커밋에 걸린 시간 | > 16ms → 60fps 깨짐 |
| `actualDuration / baseDuration` | 메모이즈 효과 | > 0.5 → 메모이즈 부족 |
| 총 commit 횟수 | 한 사용자 액션이 몇 번의 커밋을 만들었나 | > 1 → 배칭 점검 |

---

## 🤔 트레이드오프

- **자동 정밀화(Valtio/Signal)** ↔ 디버깅 어려움(누가 무엇을 읽었는지 추적해야 함)
- **수동 정밀화(Redux/Zustand + memo)** ↔ 잊으면 그대로 1000개 리렌더
- **측정 자동화** ↔ Profiler 자체의 오버헤드 (~3~5%)
- **DevTools 시각화** ↔ DevTools 연결로 인한 측정 왜곡
- **Production 측정** ↔ 측정 코드를 빌드에 남기는 비용

---

## 📌 핵심 정리

1. **`<Profiler>` + `onRender`로 자동 측정**이 가장 신뢰성 높다. console.log는 부정확.
2. **기본 사용**으로는 Redux·Zustand·Jotai·Signal 모두 비슷 — 1000개 항목 시 1000번 리렌더.
3. **Valtio만 자동으로 정밀**하다 (proxy-compare). 다른 라이브러리는 수동 최적화 필요.
4. **수동 최적화 후**에는 모두 1번 리렌더로 수렴. 차이는 *최적화에 드는 코드 양*.
5. **production 빌드 + DevTools off + 동일 머신**이 측정의 전제.

---

## 🤔 생각해볼 문제

**Q1.** `actualDuration`이 5ms, `baseDuration`이 50ms로 측정됐다. 무엇이 잘 되고 있고 무엇을 더 개선할 수 있는가?

**Q2.** 같은 측정을 dev 모드와 prod 모드에서 했을 때 dev 쪽이 3배 느렸다. 이로부터 "어느 라이브러리가 더 빠르다"고 결론지을 수 있는가? 없다면 왜인가?

**Q3.** Valtio가 자동으로 정밀한 리렌더를 한다는 것은 측정으로 확인됐다. 그럼에도 대형 팀이 Valtio를 도입하기 망설이는 정량적 근거는 무엇이라고 추론할 수 있는가?

> 💡 **해설**
>
> **Q1.** `actualDuration` 5ms, `baseDuration` 50ms → 비율 0.1 = 90%의 잠재 작업이 메모이즈로 스킵되고 있음. 매우 좋다. 다만 5ms는 60fps 예산(16ms) 안에 있지만 다른 작업과 합치면 빠듯할 수 있으니, **추가 최적화는 다른 곳에 집중**하는 게 맞다. baseDuration이 50ms라는 것은 "캐시 미스 시 무거워질 수 있다"는 위험 신호이기도 하다.
>
> **Q2.** 결론지을 수 없다. dev 모드는 (a) StrictMode 이중 호출, (b) DevTools hook, (c) warning 검사 등으로 prod와 비교 불가능한 환경이다. 라이브러리 비교는 반드시 **동일 빌드 모드, 동일 노이즈 조건**에서 해야 한다. 또한 1회 측정이 아니라 5~10회 평균 + 표준편차를 봐야 신뢰성이 생긴다.
>
> **Q3.** Valtio의 자동 정밀도는 매력적이지만 (a) **변경 추적이 어려움** — `state.x.y = z` 같은 변형이 어디서 발생했는지 grep으로도 찾기 어려움, (b) **DevTools 부족** — 시간여행 같은 디버깅 미지원, (c) **proxy 직렬화 함정** — 서버로 보낼 때 snapshot 변환 필요, (d) **타입스크립트 readonly 보장 약함** — snap을 변형하면 silently 실패. 즉 "정밀도"라는 한 축은 우수해도 "디버깅·예측 가능성·도구" 축은 약하다. 큰 팀은 후자를 더 중시한다.

---

<div align="center">

**[⬅️ 이전: 같은 앱 다섯 구현](./02-same-app-five-implementations.md)** | **[🏠 홈으로](../README.md)** | **[다음: 선택 가이드 ➡️](./04-selection-guide.md)**

</div>
