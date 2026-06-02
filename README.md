<div align="center">

# 🧬 State Management Deep Dive

**"라이브러리를 고르는 것과, 추적 메커니즘을 아는 것은 다르다"**

<br/>

> *"상태 라이브러리를 쓰는 것과, 각 패러다임이 리렌더를 어떻게 추적하고 왜 이걸 골라야 하는지 아는 것의 차이"*

Flux/Redux 단방향, Signal 세밀 반응성, Proxy 자동 추적, Atom 원자 단위, 서버 상태 캐싱까지
**왜 이 패러다임이 존재하는가** 라는 질문으로 프론트엔드 상태 관리의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Solid](https://img.shields.io/badge/Solid-1.x-2C4F7C?style=flat-square&logo=solid&logoColor=white)](https://www.solidjs.com)
[![Docs](https://img.shields.io/badge/Docs-35개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

상태 관리 라이브러리에 관한 자료는 넘쳐납니다. 하지만 대부분은 **"어떻게 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "Redux는 `dispatch(action)`으로 상태를 바꿉니다" | `dispatch` → reducer → 구독자 통지까지의 *명시적 추적* 메커니즘과, 셀렉터 메모이제이션이 리렌더를 어떻게 좁히는가 |
| "Signal은 빠릅니다" | `count()` 읽기 시 자동 구독 등록, `setCount(1)` 시 해당 DOM 노드만 갱신되는 *세밀 반응성*의 의존성 그래프 추적 |
| "MobX/Valtio는 마법처럼 동작합니다" | `Proxy.get` 트랩으로 의존성을 수집하고 `Proxy.set` 트랩으로 통지하는 *자동 추적*의 정확한 동작 |
| "Jotai는 atom 단위로 구독합니다" | 원자 그래프와 파생 atom의 의존성 추적, atom 단위 구독이 리렌더 범위를 어떻게 *물리적으로* 줄이는가 |
| "서버 데이터도 Redux에 넣으면 됩니다" | 서버 상태가 *왜* 클라이언트 상태와 다른가 — stale-while-revalidate, 캐시 무효화, 백그라운드 재검증 |
| 이론 나열 | 동일 앱 5가지 구현 + React DevTools Profiler 리렌더 횟수 실측 비교 |

> **선행 학습 권장**: [React Internals Deep Dive](https://github.com/dev-book-lab/react-internals-deep-dive) — 리렌더가 발생하는 메커니즘을 이해한 후 이 레포를 학습하면 효과가 배가됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Problem](https://img.shields.io/badge/🔹_Ch1-상태는_무엇인가-FF6B35?style=for-the-badge)](./problem-definition/01-what-is-state.md)
[![Redux](https://img.shields.io/badge/🔹_Ch2-Flux_단방향_데이터_흐름-764ABC?style=for-the-badge&logo=redux&logoColor=white)](./flux-redux-unidirectional/01-flux-architecture.md)
[![Signal](https://img.shields.io/badge/🔹_Ch3-Signal_세밀_반응성-2C4F7C?style=for-the-badge&logo=solid&logoColor=white)](./signal-fine-grained-reactivity/01-signal-model.md)
[![Proxy](https://img.shields.io/badge/🔹_Ch4-Proxy_트랩_자동_추적-9C27B0?style=for-the-badge)](./proxy-based-tracking/01-proxy-traps.md)
[![Atom](https://img.shields.io/badge/🔹_Ch5-원자(Atom)_상향식_구성-000000?style=for-the-badge)](./atom-based-state/01-atom-model.md)
[![Server](https://img.shields.io/badge/🔹_Ch6-서버_상태는_다르다-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)](./server-state/01-server-state-is-different.md)
[![Compare](https://img.shields.io/badge/🔹_Ch7-패러다임_종합_비교-6DB33F?style=for-the-badge)](./comparison-and-choice/01-paradigm-comparison.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 상태 관리의 문제 정의

> **핵심 질문:** 모든 상태 관리 라이브러리는 결국 같은 문제를 푼다 — 그 문제는 무엇인가?

<details>
<summary><b>상태의 종류 구분부터 추적 패러다임 3분류, 리렌더 연결까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 무엇이 "상태"인가](./problem-definition/01-what-is-state.md) | UI 상태 / 클라이언트 상태 / 서버 상태 / URL 상태의 구분, 각각의 소유자와 진실의 원천(source of truth)이 다른 이유, 전역 상태로 묶으면 안 되는 경계 |
| [02. 핵심 난제 — 변경 추적·리렌더 범위·일관성](./problem-definition/02-core-problems.md) | 모든 상태 라이브러리가 푸는 3가지 공통 문제 — *어떻게 변경을 알 것인가*, *얼마나 좁은 범위만 갱신할 것인가*, *동시 업데이트의 일관성을 어떻게 유지할 것인가* |
| [03. 추적 패러다임 3분류](./problem-definition/03-three-tracking-paradigms.md) | 명시적 디스패치(Redux) vs Proxy 자동 추적(MobX/Valtio) vs Signal 구독(Solid/Preact) — 셋의 근본적 차이와 각각이 만드는 트레이드오프 |
| [04. 리렌더와 상태 — 상태 변경이 어떻게 리렌더로 이어지나](./problem-definition/04-state-to-rerender.md) | `setState` → Fiber 스케줄 → Reconciliation → Commit의 전체 흐름(react-internals 연결), 상태 변경이 컴포넌트 트리에 전파되는 메커니즘 |
| [05. prop drilling과 Context의 한계](./problem-definition/05-context-rerender-problem.md) | 왜 전역 상태가 필요해지나, `useContext`가 모든 소비자를 리렌더시키는 이유, Context가 "상태 관리 라이브러리의 대체"가 될 수 없는 구조적 한계 |

</details>

<br/>

### 🔹 Chapter 2: Flux / Redux — 단방향 데이터 흐름

> **핵심 질문:** `dispatch(action)`이 호출되면 어떤 컴포넌트가 리렌더되는가, 그 범위는 누가 결정하는가?

<details>
<summary><b>Flux 아키텍처부터 미들웨어, 셀렉터, RTK까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Flux 아키텍처 — 단방향 데이터 흐름](./flux-redux-unidirectional/01-flux-architecture.md) | Action → Dispatcher → Store → View의 단방향 흐름이 양방향 바인딩(Two-way binding)의 어떤 문제를 해결하는가, Facebook이 MVC를 버린 실제 사례 |
| [02. Redux 코어 — 단일 store · 순수 reducer · 불변 업데이트](./flux-redux-unidirectional/02-redux-core.md) | `createStore`, `combineReducers`, 불변성이 만드는 예측 가능성과 시간 여행 디버깅의 원리, `getState` / `dispatch` / `subscribe` 내부 동작 |
| [03. 미들웨어 — dispatch 파이프라인](./flux-redux-unidirectional/03-middleware-pipeline.md) | `applyMiddleware`가 `dispatch`를 감싸는 함수 합성 구조, `redux-thunk` / `redux-saga`의 비동기 처리 차이, 커스텀 미들웨어 작성 패턴 |
| [04. 셀렉터와 메모이제이션 — 리렌더 최소화](./flux-redux-unidirectional/04-selectors-memoization.md) | `useSelector`의 얕은 비교와 구독 모델, `reselect`의 의존성 기반 메모이제이션, 셀렉터 구조가 리렌더 범위에 미치는 실측 영향 |
| [05. 트레이드오프 — 보일러플레이트 vs 예측가능성](./flux-redux-unidirectional/05-tradeoffs-rtk.md) | Redux의 보일러플레이트 비용, RTK(`createSlice` / `createAsyncThunk`)가 줄인 것, Redux가 과한 시점과 Zustand로 대체 가능한 지점 |

</details>

<br/>

### 🔹 Chapter 3: Signal — 세밀 반응성

> **핵심 질문:** `count()` 한 줄 읽기로 어떻게 자동 구독이 등록되고, 변경 시 정확히 그 DOM 노드만 갱신되는가?

<details>
<summary><b>Signal 모델부터 자동 의존성 추적, 글리치 없는 전파까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Signal 모델 — 값 + 구독자](./signal-fine-grained-reactivity/01-signal-model.md) | Signal의 본질 — 값과 구독자 리스트의 단순한 결합, `getter` 호출 시 현재 실행 컨텍스트의 구독자가 자동 등록되는 구조 |
| [02. 자동 의존성 추적 — computed의 마법](./signal-fine-grained-reactivity/02-automatic-dependency-tracking.md) | `computed(() => count() * 2)`가 실행 중 읽은 모든 signal을 자동으로 구독하는 원리, 의존성 그래프가 동적으로 재구성되는 동작 |
| [03. 세밀 갱신 — VDOM diff 없는 DOM 갱신](./signal-fine-grained-reactivity/03-fine-grained-dom-update.md) | Solid가 컴파일 타임에 signal 읽기 지점을 분석해 DOM 노드와 직접 연결, VDOM Reconciliation을 우회하는 컴파일 결과물 분석 |
| [04. 글리치 없는 전파 — 일관된 업데이트 순서](./signal-fine-grained-reactivity/04-glitch-free-propagation.md) | 다이아몬드 의존성에서 중간값이 노출되지 않는 위상 정렬 기반 전파, push-pull 하이브리드 알고리즘이 일관성을 보장하는 방식 |
| [05. Signal vs VDOM — React가 Signal을 안 쓴 이유](./signal-fine-grained-reactivity/05-signal-vs-vdom.md) | Signal의 세밀함이 컴파일러를 요구하는 이유, React의 컴포넌트 함수 재실행 모델과 양립 불가능한 지점, React Compiler(forget)가 이를 우회하는 접근 |

</details>

<br/>

### 🔹 Chapter 4: Proxy 기반 — 자동 추적

> **핵심 질문:** `state.user.name = "..."`라는 평범한 할당이 어떻게 정확한 컴포넌트만 리렌더시키는가?

<details>
<summary><b>Proxy 트랩부터 MobX, Valtio, Immer까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Proxy 트랩 — get/set 가로채기](./proxy-based-tracking/01-proxy-traps.md) | `new Proxy(target, handler)`의 `get`/`set`/`has`/`deleteProperty` 트랩, JavaScript 엔진이 객체 접근을 가로채는 메커니즘(javascript-deep-dive 연결) |
| [02. MobX — observable · reaction · autorun](./proxy-based-tracking/02-mobx-internals.md) | `observable`이 Proxy로 객체를 래핑하는 과정, `autorun` 실행 중 접근된 모든 observable을 자동 구독, `computed`의 캐싱과 무효화 |
| [03. Valtio — 가변 스타일 + Proxy + 스냅샷](./proxy-based-tracking/03-valtio-snapshot.md) | Valtio의 `proxy()`가 가변 객체를 만드는 방식, `useSnapshot`이 React 호환을 위해 불변 스냅샷을 생성하는 구조, 접근 추적으로 리렌더 범위 축소 |
| [04. 가변 vs 불변 — Immer의 구조 공유](./proxy-based-tracking/04-immer-structural-sharing.md) | Immer의 `produce(draft => { draft.x = 1 })`가 Proxy로 변경을 기록하고 구조 공유 불변 객체를 만드는 원리, 메모리/CPU 트레이드오프 |
| [05. 트레이드오프 — 마법 같은 편의 vs 디버깅](./proxy-based-tracking/05-tradeoffs-debugging.md) | Proxy 기반의 "암묵적 구독"이 만드는 디버깅 어려움, MobX/Valtio가 다른 라이브러리 대비 가지는 장단점, 팀 규모와 코드베이스 크기에 따른 선택 |

</details>

<br/>

### 🔹 Chapter 5: 원자(Atom) 기반

> **핵심 질문:** 하나의 거대한 store 대신 작은 atom 수십 개로 분해하면 무엇이 달라지는가?

<details>
<summary><b>원자 모델부터 파생 원자, 비동기 atom, Suspense 연동까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 원자 모델 — 작은 상태 단위 · 상향식 구성](./atom-based-state/01-atom-model.md) | Recoil/Jotai의 `atom()`이 만드는 최소 상태 단위, 컴포넌트가 atom을 *조립*하여 상태를 구성하는 상향식 접근과 Redux의 하향식 차이 |
| [02. 파생 원자 — 의존 그래프와 자동 계산](./atom-based-state/02-derived-atoms.md) | `atom((get) => get(a) + get(b))`로 만드는 파생 atom, 의존성 그래프가 자동으로 추적되며 변경이 전파되는 방식 |
| [03. 구독 정밀도 — atom 단위 구독으로 리렌더 축소](./atom-based-state/03-atom-subscription-precision.md) | `useAtom(specificAtom)`이 해당 atom의 변경에만 반응하는 구독 모델, 큰 store + 셀렉터 방식과의 리렌더 범위 비교 실측 |
| [04. 비동기 원자 — Suspense 연동](./atom-based-state/04-async-atoms-suspense.md) | `atom(async (get) => fetch(...))`가 Promise를 throw하여 Suspense와 자연스럽게 연동되는 메커니즘, 로딩 상태의 선언적 처리 |
| [05. 트레이드오프 — 유연성 vs 상태 분산](./atom-based-state/05-tradeoffs-fragmentation.md) | Atom 분산이 만드는 추적 어려움, 큰 도메인 상태를 atom 그래프로 표현할 때의 설계 패턴, Redux DevTools 같은 통합 도구 부재의 영향 |

</details>

<br/>

### 🔹 Chapter 6: 서버 상태 — 다른 종류의 상태

> **핵심 질문:** 서버 데이터를 클라이언트 상태와 똑같이 다루면 왜 진부화(stale)와 동기화 문제가 끝없이 발생하는가?

<details>
<summary><b>서버 상태의 본질부터 캐싱, 무효화, 낙관적 업데이트까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 서버 상태는 다르다 — 원격 소유 · 비동기 · 진부화](./server-state/01-server-state-is-different.md) | 서버 상태가 클라이언트 상태와 본질적으로 다른 이유 — *소유자*가 다르고, *진실의 원천*이 원격이며, 캐시는 항상 진부해질 수 있다는 전제 |
| [02. 캐싱과 무효화 — 쿼리 키 · stale-while-revalidate](./server-state/02-caching-invalidation.md) | React Query/SWR의 쿼리 키 기반 캐시 구조, stale-while-revalidate 패턴이 사용자 경험과 정합성을 어떻게 균형 잡는가 |
| [03. 동기화 — 백그라운드 갱신 · 중복 제거 · 재시도](./server-state/03-background-sync-dedup.md) | 동일 쿼리의 자동 중복 제거(`dedupe`), 포커스/리커넥트 시 자동 재검증, 지수 백오프 재시도가 네트워크 안정성을 보완하는 방식 |
| [04. 낙관적 업데이트 — mutation 후 캐시 정합성](./server-state/04-optimistic-updates.md) | `onMutate` → 캐시 즉시 갱신 → 서버 응답 검증 → 실패 시 롤백, 낙관적 UI가 만드는 사용자 경험과 정합성 보장 패턴 |
| [05. "전역 상태에 서버 데이터" 안티패턴](./server-state/05-antipattern-server-in-global.md) | Redux/Zustand에 서버 응답을 수동 캐싱할 때 발생하는 문제 — 무효화 누락, 중복 요청, 진부화 추적 불가, React Query가 분리하는 근본 이유 |

</details>

<br/>

### 🔹 Chapter 7: 비교와 선택

> **핵심 질문:** 같은 앱을 5가지 라이브러리로 구현했을 때 리렌더 횟수는 정량적으로 얼마나 다른가?

<details>
<summary><b>패러다임 종합 비교부터 미니 반응성 직접 구현까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 패러다임 종합 비교](./comparison-and-choice/01-paradigm-comparison.md) | 5가지 패러다임의 추적 방식 / 리렌더 정밀도 / 보일러플레이트 / 러닝커브 / 번들 크기를 한 표로 비교, 선택 기준의 정량적 근거 |
| [02. 같은 앱 다섯 구현 — Redux · Zustand · Jotai · Valtio · Signal](./comparison-and-choice/02-same-app-five-implementations.md) | 동일한 "Todo + 카운터 + 필터" 앱을 5가지 라이브러리로 구현, 같은 기능이 패러다임에 따라 코드 구조가 어떻게 달라지는가 *체감* |
| [03. 리렌더 정밀도 측정 — Profiler 정량 비교](./comparison-and-choice/03-rerender-precision-measurement.md) | React DevTools Profiler로 "한 항목 변경 시 리렌더되는 컴포넌트 수"를 5가지 구현에서 측정, 큰 리스트에서의 스케일링 비교 |
| [04. 선택 가이드 — 규모 · 팀 · 렌더링 모델별 권장](./comparison-and-choice/04-selection-guide.md) | 앱 규모(소/중/대) × 팀 경험 × SSR/SPA/RSC 렌더링 모델 매트릭스 기반 권장 라이브러리, 안티패턴이 되는 조합 |
| [05. 종합 — 미니 Signal/Proxy 반응성 직접 구현](./comparison-and-choice/05-build-mini-reactivity.md) | `signal()`, `computed()`, `effect()`를 ~100줄로 구현 + `proxy` 기반 observable을 직접 만들며 자동 의존성 추적과 통지의 원리를 손으로 체득 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "어떤 상태 라이브러리를 골라야 할지 모르겠다" — 선택 기준 잡기 (2주)</b></summary>

<br/>

**Week 1 — 문제 정의와 추적 패러다임**
```
Ch1-01  무엇이 "상태"인가 (UI/클라이언트/서버 상태 구분)
Ch1-02  핵심 난제 (변경 추적 · 리렌더 범위 · 일관성)
Ch1-03  추적 패러다임 3분류 (명시적 / Proxy / Signal)
Ch6-01  서버 상태는 다르다 (← 가장 흔한 실수)
```

**Week 2 — 비교 및 의사결정**
```
Ch7-01  패러다임 종합 비교 표
Ch7-02  같은 앱 다섯 구현 (코드 체감)
Ch7-04  선택 가이드 (규모 × 팀 × 렌더링)
Ch6-05  "전역 상태에 서버 데이터" 안티패턴
```

</details>

<details>
<summary><b>🔵 모든 패러다임의 내부를 원리로 이해하고 싶은 개발자 (5주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 문제 정의 + 추적 패러다임 분류
Week 2  Chapter 2 전체 — Flux/Redux 단방향 + 미들웨어 + 셀렉터
Week 3  Chapter 3 + Chapter 4 — Signal 세밀 반응성 + Proxy 자동 추적
Week 4  Chapter 5 + Chapter 6 — Atom 모델 + 서버 상태 (React Query)
Week 5  Chapter 7 전체 — 비교 + 미니 반응성 직접 구현
```

</details>

<details>
<summary><b>🔴 리렌더 지옥에서 탈출하고 싶은 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (리렌더 범위 직접 축소)

Step 1  Ch1-05  Context의 리렌더 한계 → 왜 라이브러리가 필요한지 자각
Step 2  Ch2-04  Redux 셀렉터와 메모이제이션 → 구독 범위 축소
Step 3  Ch5-03  Atom 단위 구독 → 컴포넌트별 정밀 구독
Step 4  Ch3-01~03  Signal 모델 → 세밀 반응성으로 VDOM 우회
Step 5  Ch7-03  Profiler로 정량 측정 → Before/After 검증
Step 6  Ch6-05  서버 데이터 분리 → 불필요한 전역 상태 제거

각 문서의 "📊 리렌더 측정" 섹션에서 Before/After 리렌더 횟수를 확인하세요.
```

</details>

---

## 🔬 검증 환경

> Docker 불필요. **React DevTools Profiler + 멀티 라이브러리 벤치 하니스**가 검증 도구입니다.

```bash
# 프로젝트 초기화
npx create-vite state-lab --template react-ts
cd state-lab

# 멀티 라이브러리 설치
npm i @reduxjs/toolkit react-redux \
      zustand \
      jotai \
      valtio \
      @tanstack/react-query

# Signal 비교용 별도 미니 예제
npx degit solidjs/templates/ts solid-signal-lab
```

```
검증 방법:
  1) 동일한 "Todo + 카운터 + 필터" 앱을 라이브러리별로 구현
  2) React DevTools Profiler로 "한 항목 변경 시 리렌더되는 컴포넌트 수" 비교
  3) 의도적으로 큰 리스트 → 각 패러다임의 리렌더 범위 측정
  4) 미니 구현:
     - signal(): {get, set, subscribe} + computed의 자동 의존성 추적
     - proxy 기반 observable: get으로 의존성 수집, set으로 통지
```

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 패러다임의 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | 라이브러리의 추적·구독 메커니즘 소스 추적 + 다이어그램 |
| 💻 **실전 실험** | 동일 기능을 여러 라이브러리로 구현 + DevTools 리렌더 측정 |
| 📊 **정량 비교** | 리렌더 횟수·번들 크기·메모리 사용량 또는 네트워크 요청 수 등 패러다임별 정량 측정값 (서버 상태 챕터는 네트워크 요청 수 비교 위주) |
| 🤔 **트레이드오프** | 이 패러다임의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔗 레포 연결

```
⬆️ 선행
   react-internals-deep-dive    — 리렌더가 일어나는 메커니즘
   javascript-deep-dive          — 클로저 · Proxy · this

🤝 시너지
   web-apis-wasm-deep-dive       — Proxy 트랩 · MutationObserver
   rendering-strategy-deep-dive  — 서버 상태와 SSR/RSC

🧬 수렴
   reactivity-state-compared     — Signal ↔ Compose Snapshot ↔
                                   SwiftUI AttributeGraph ↔ MVCC
                                   (이 레포가 그 비교의 *웹 측 입력*)
```

---

## 🙏 Reference

- [Redux Documentation](https://redux.js.org/) / [Redux Toolkit](https://redux-toolkit.js.org/)
- [SolidJS Reactivity Guide](https://www.solidjs.com/guides/reactivity)
- [MobX Documentation](https://mobx.js.org/) / [Valtio](https://valtio.dev/) / [Zustand](https://zustand-demo.pmnd.rs/)
- [Jotai Documentation](https://jotai.org/) / [Recoil](https://recoiljs.org/)
- [TanStack Query](https://tanstack.com/query) / [SWR](https://swr.vercel.app/)
- "A Hands-on Introduction to Fine-Grained Reactivity" — Ryan Carniato
- "Becoming Less Reactive with Signals" — Solid 공식 블로그

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"상태 라이브러리를 쓰는 것과, 각 패러다임이 변경을 어떻게 추적·전파하는지 알고 선택하는 것은 다르다"**

</div>
