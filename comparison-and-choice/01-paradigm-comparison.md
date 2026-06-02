# 패러다임 종합 비교 — Flux · Signal · Proxy · Atom · Server State

---

## 🎯 핵심 질문

1. 5가지 상태 관리 패러다임(Flux/Redux, Signal, Proxy, Atom, Server State)의 **추적 방식**은 어떻게 다른가?
2. 같은 "버튼 클릭 → 한 값 변경" 동작에서 패러다임별 **리렌더 정밀도**는 정량적으로 얼마나 차이나는가?
3. 보일러플레이트, 러닝 커브, 번들 크기, 타입 추론은 어떻게 비교되는가?
4. 각 패러다임이 **지배적으로 쓰이는 사용처**는 어디인가 — 그리고 그 이유는?
5. "Redux가 죽었다", "Signal이 미래다" 같은 주장은 정량적으로 정당화되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 패러다임을 *말로만* 비교하면 선택 근거가 부족하다

"Zustand가 가볍다", "Jotai가 세밀하다", "Redux가 무겁다" — 이런 표현은 자주 들리지만 **숫자로 뒷받침되지 않으면 신앙**에 가깝다.

실무에서 "어떤 라이브러리를 쓸까"를 결정할 때 필요한 것은:

1. **추적 메커니즘**의 차이 — 누가 리렌더를 트리거하는가
2. **리렌더 정밀도**의 정량 차이 — 1000개 항목 중 1개 변경 시 몇 개가 리렌더되는가
3. **번들 크기**의 정량 차이 — gzipped 기준 몇 KB인가
4. **타입 추론**의 깊이 — `any` 없이 어디까지 안전한가
5. **러닝 커브** — 팀원이 며칠 만에 익숙해지는가

이 장의 첫 문서는 그것을 **하나의 표로** 집약한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 패러다임을 인기로 고른다

```typescript
// ❌ 오해 1: "GitHub 스타가 많으니까 Redux"
// → 2026년 기준 Redux Toolkit 30k+, Zustand 50k+, Jotai 20k+
// → 스타 수는 오래된 라이브러리에 누적된 결과일 뿐, 적합도 지표가 아님

// ❌ 오해 2: "Signal이 React 19에 들어온다더라"
// → React 19에서도 Signal은 공식 API가 아니다(2026.05 기준).
// → 실험적 RFC는 존재하지만 useState/useReducer가 기본이다.

// ❌ 오해 3: "TanStack Query가 있으면 전역 상태 라이브러리 불필요"
// → 서버 상태 ≠ 클라이언트 상태. UI 모달 토글, 폼 임시값,
//    다크모드 같은 *클라이언트 단독* 상태는 여전히 별도 도구가 필요.
```

위 오해의 공통점은 **추적 방식**과 **사용처 적합도**를 보지 않고 표면적 지표(스타, 트렌드, 단일 도구로 통합)만 본다는 것이다.

---

## ✨ 올바른 이해와 사용

### After: 패러다임을 추적 방식으로 분류한다

5가지 패러다임은 **"어떻게 변경을 감지하여 어떤 컴포넌트를 리렌더할지 결정하는가"** 라는 단 하나의 축으로 분류된다.

| 패러다임 | 추적 단위 | 통지 방식 | 대표 라이브러리 |
|---|---|---|---|
| **Flux/Redux** | 단일 store 트리 | `useSyncExternalStore` + selector 비교 | `@reduxjs/toolkit`, `zustand` |
| **Signal** | 개별 reactive 값 | 자동 의존성 그래프 + 직접 통지 | `solid-js`, `@preact/signals` |
| **Proxy** | 객체 속성 단위 | `Proxy` get 추적 + set 통지 | `valtio`, `mobx`, `vue reactivity` |
| **Atom** | 원자 단위 + derived | atom 그래프 + Provider scope | `jotai`, `recoil`, `nanostores` |
| **Server State** | 쿼리 키별 캐시 | fetch 결과 캐싱 + invalidate | `@tanstack/react-query`, `swr` |

이 다섯 가지는 **경쟁자가 아니라 직교 축**이다. 큰 앱은 Server State(Query) + Atom(Jotai) + Proxy(Valtio) 같은 식으로 **조합**한다.

---

## 🔬 내부 동작 원리

### 1. Flux/Redux — "구독자 전체에게 알리고, 각자 자기 selector로 거른다"

```typescript
// 의사코드
class Store {
  listeners = new Set<() => void>();
  dispatch(action) {
    this.state = reducer(this.state, action);
    this.listeners.forEach(fn => fn()); // 전원 호출
  }
}

// 컴포넌트는 useSyncExternalStore로 구독하고
// selector 결과가 이전과 다를 때만 리렌더
const value = useStore(s => s.user.name);
```

**핵심**: 리렌더 정밀도는 **selector + equality 함수**에 전적으로 의존. selector가 객체를 반환하면 매번 새 참조 → 잘못된 비교 → 불필요한 리렌더.

### 2. Signal — "값 자체가 누구에게 알려야 하는지 안다"

```typescript
// 의사코드
class Signal<T> {
  subscribers = new Set<Effect>();
  get value() {
    if (currentEffect) this.subscribers.add(currentEffect);
    return this._value;
  }
  set value(v) {
    this._value = v;
    this.subscribers.forEach(e => e.run()); // 이 signal을 읽은 effect만 호출
  }
}
```

**핵심**: 추적이 **값 단위**로 일어나기 때문에 selector 불필요. `count.value`를 읽지 않은 컴포넌트는 자동으로 리렌더 대상에서 제외된다.

### 3. Proxy — "객체 속성 접근을 가로채서 누가 무엇을 읽었는지 기록한다"

```typescript
// 의사코드
function proxy<T extends object>(obj: T): T {
  return new Proxy(obj, {
    get(target, key) {
      track(target, key); // 현재 컴포넌트가 이 속성을 읽었음을 기록
      return target[key];
    },
    set(target, key, value) {
      target[key] = value;
      trigger(target, key); // 이 속성을 읽었던 컴포넌트만 통지
      return true;
    }
  });
}
```

**핵심**: 자연스러운 객체 변형(`state.user.name = "Alice"`)이 자동으로 통지된다. 단, **Proxy로 감싸지 않은 중첩 객체**는 추적 불가 → deep proxy 필요.

### 4. Atom — "각 원자가 독립된 store이고, derived는 그래프로 연결된다"

```typescript
// 의사코드
const countAtom = atom(0);
const doubledAtom = atom(get => get(countAtom) * 2);

// countAtom 변경 시:
// 1. countAtom 구독자 통지
// 2. doubledAtom은 countAtom에 의존 → 재계산 → 자신의 구독자 통지
// 3. doubledAtom을 읽지 않은 컴포넌트는 영향 없음
```

**핵심**: 원자 단위 분해가 잘 되어 있으면 **자동으로 세밀한 리렌더**. 하지만 큰 객체를 하나의 atom에 담으면 Redux와 동일한 문제 발생.

### 5. Server State — "캐시 키별로 fetch 결과를 저장하고, 같은 키 요청은 캐시에서 반환"

```typescript
// 의사코드
const cache = new Map<QueryKey, QueryState>();

function useQuery(key, fetcher) {
  const entry = cache.get(key) ?? { status: 'idle' };
  if (entry.isStale) refetch();
  subscribe(key, rerender);
  return entry;
}
```

**핵심**: 클라이언트 상태와 **완전히 다른 문제**(원격 데이터의 캐싱, 동기화, 재검증)를 해결. Redux/Zustand로 흉내내려면 보일러플레이트 폭증.

---

## 💻 실전 실험

### 실험 1: 같은 "사용자 이름 변경" 액션의 코드 분량 비교

| 라이브러리 | store 정의 | 액션 호출 | 컴포넌트 읽기 | 총 라인 |
|---|---|---|---|---|
| `@reduxjs/toolkit` | 12줄 (slice + selector) | `dispatch(setName('A'))` | `useSelector(s => s.user.name)` | **~20** |
| `zustand` | 5줄 (create + set) | `useStore.setState({ name: 'A' })` | `useStore(s => s.name)` | **~10** |
| `jotai` | 1줄 (`atom('')`) | `setName('A')` (useSetAtom) | `useAtomValue(nameAtom)` | **~5** |
| `valtio` | 1줄 (`proxy({ name: '' })`) | `state.name = 'A'` | `useSnapshot(state).name` | **~4** |
| `mobx` | 5줄 (observable class) | `store.setName('A')` | `observer(() => store.name)` | **~10** |

### 실험 2: 번들 크기 (gzipped, 2026.05 기준)

| 라이브러리 | 크기 (gzip) | 비고 |
|---|---|---|
| `zustand` | **~1.1 KB** | 가장 가벼움 |
| `jotai` | ~3.5 KB | core만, utils 별도 |
| `valtio` | ~3.5 KB | proxy-compare 포함 |
| `@reduxjs/toolkit` + `react-redux` | ~13 KB | immer + reselect 포함 |
| `mobx` + `mobx-react-lite` | ~17 KB | 데코레이터/decorators legacy 시 더 큼 |
| `@tanstack/react-query` | ~14 KB | 별도 카테고리(서버 상태) |
| `@preact/signals-react` | ~4 KB | runtime + react 어댑터 |

> 💡 작은 앱(~3 페이지)이라면 13KB 차이는 무시할 만하지만, **모바일 + 저사양 + 첫 페인트 중요**한 앱에서는 차이가 명확하다.

---

## 📊 리렌더·번들 비교

### 종합 비교표

| 항목 | Redux Toolkit | Zustand | Jotai | Valtio | MobX | Signals | React Query |
|---|---|---|---|---|---|---|---|
| **추적 방식** | selector 비교 | selector 비교 | atom 그래프 | proxy 추적 | proxy + 데코레이터 | 자동 의존성 | 쿼리 키 캐시 |
| **리렌더 정밀도** (1000항목 중 1개 변경) | 1개 (selector 잘 짠 경우) | 1개 (selector 잘 짠 경우) | **1개** (atom 분해 시) | **1개** (자동) | **1개** (자동) | **1개** (자동) | N/A |
| **보일러플레이트** | 높음 | 낮음 | 매우 낮음 | 매우 낮음 | 중간 | 매우 낮음 | 낮음 |
| **러닝 커브** | 가파름 (3~5일) | 완만 (수 시간) | 중간 (1~2일) | 완만 (수 시간) | 가파름 (개념 많음) | 중간 (멘탈모델 전환) | 중간 (옵션 다수) |
| **번들 (gzip)** | ~13 KB | ~1.1 KB | ~3.5 KB | ~3.5 KB | ~17 KB | ~4 KB | ~14 KB |
| **타입 추론** | 매우 강력 (RTK) | 강력 | 매우 강력 (atom 추론) | 강력 | 데코레이터 의존 | 강력 | 매우 강력 |
| **DevTools** | 최고 (시간여행) | redux-devtools 어댑터 | atoms-devtools | redux-devtools 어댑터 | mobx-devtools | 빈약 | 전용 devtools |
| **SSR/RSC 호환** | 양호 (직렬화 용이) | 양호 | 양호 (Provider) | 주의 (proxy 직렬화) | 주의 | 발전 중 | 매우 양호 (hydration) |
| **테스트 용이성** | 매우 높음 (순수 reducer) | 높음 | 높음 | 중간 (proxy) | 중간 | 높음 | 높음 (mock fetcher) |
| **지배적 사용처** | 대형 SPA, 엔터프라이즈 | 중소 SPA, 빠른 프로토타입 | 폼/UI 트리, 원자 분해 적합 앱 | 게임/그래픽, 객체 변형 자연스러운 도메인 | 클래스 도메인 모델, OOP 팀 | Solid 기반, 차세대 반응성 | 모든 SPA의 서버 데이터 |

### 선택 기준의 정량적 근거

- **앱 컴포넌트 수 < 30** → 보일러플레이트 비용이 가장 큰 변수 → **Zustand/Jotai/Valtio**
- **컴포넌트 수 > 200 + 팀 인원 > 10** → 일관된 규칙·DevTools 가치 큼 → **Redux Toolkit**
- **렌더 빈도 > 60fps 필요 (게임, 차트, 협업 캔버스)** → 자동 세밀 추적이 결정적 → **Valtio/Signals/MobX**
- **데이터의 90%가 서버에서 옴** → **React Query** + 작은 클라이언트 store(Zustand)
- **RSC (Server Components) 비중 큼** → 클라이언트 store 최소화, **Server State 우선**

---

## 🤔 트레이드오프

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| Redux Toolkit | 예측 가능성, DevTools, 규모 대응 | 보일러플레이트, 초기 러닝커브 |
| Zustand | 즉시성, 작은 번들 | 대형 팀의 컨벤션 강제력 약함 |
| Jotai | 원자 분해의 명료함 | atom이 많아지면 의존성 파악 어려움 |
| Valtio | 직관적 변형 문법 | proxy 직렬화/동등성 함정 |
| MobX | 강력한 OOP 도메인 모델링 | 데코레이터 학습, 마법 같은 동작 |
| Signal (Solid) | 컴파일 타임 최적화, 정밀도 | React 생태계 외부, 전환 비용 |
| React Query | 서버 상태 표준 솔루션 | 클라이언트 전용 상태에는 부적합 |

**황금률**: "정밀도가 자동인 도구(Valtio/Signal/MobX)는 매력적이지만, **추적 가능성·디버깅·예측 가능성**은 명시적인 도구(Redux/Zustand selector)가 우월하다."

---

## 📌 핵심 정리

1. **추적 단위가 패러다임을 결정한다** — store 트리(Flux), 값(Signal), 객체 속성(Proxy), 원자(Atom), 쿼리 키(Server State).
2. **리렌더 정밀도의 자동화 정도**가 보일러플레이트와 반비례한다. 자동일수록 코드 짧고 디버깅 어렵다.
3. **번들 크기는 Zustand(1.1KB)와 MobX(17KB) 사이 15배 차이**가 난다. 작은 앱일수록 영향 큼.
4. **서버 상태는 별도 카테고리** — React Query 위에 다른 패러다임을 *조합*해서 쓴다.
5. **"하나의 정답"이 없다** — 앱 규모·팀·렌더링 모델에 따라 매트릭스로 선택한다(04 문서).

---

## 🤔 생각해볼 문제

**Q1.** Zustand가 Redux Toolkit보다 ~12 KB 작은데, 그럼에도 엔터프라이즈에서 RTK를 선택하는 정량적/비정량적 이유는 무엇인가?

**Q2.** Valtio와 MobX는 둘 다 proxy 기반인데, MobX가 4~5배 더 큰 이유는 어디에 있는가? 그 추가 용량은 어떤 기능에 쓰이는가?

**Q3.** "Signal이 미래"라는 주장이 정량적으로 옳다면, React 팀이 useState를 폐기하지 않는 이유는 무엇이라고 추론할 수 있는가?

> 💡 **해설**
>
> **Q1.** 번들 12KB는 모바일 3G 환경에서 ~200ms 정도의 차이지만, 데스크탑/4G+에서는 무시할 만하다. RTK 선택의 진짜 가치는 (a) DevTools 시간여행, (b) 표준화된 slice 패턴이 코드 리뷰 비용을 낮춤, (c) 미들웨어 생태계(saga, listener, RTK Query)다. 정량 지표는 "신규 입사자가 store 코드를 이해하는 데 걸리는 시간"으로 측정하면 RTK 쪽이 짧다는 보고가 많다(통일된 패턴 덕분).
>
> **Q2.** MobX는 (a) computed 캐시 무효화 그래프, (b) reaction/autorun 같은 다양한 reaction primitive, (c) 데코레이터 + makeAutoObservable의 메타데이터 처리, (d) Observable Map/Set 등 컬렉션 래퍼를 포함한다. Valtio는 "proxy + snapshot" 하나의 아이디어로 단순화했기 때문에 작다. MobX의 추가 용량은 "OOP 도메인 모델을 자연스럽게 표현할 수 있는 기능"에 쓰인다.
>
> **Q3.** Signal이 정밀도/성능에서 우월하더라도 React의 생태계 자산(Hooks, Suspense, RSC, Concurrent rendering)은 useState 기반이다. Signal을 도입하면 (a) 기존 코드의 마이그레이션 비용, (b) Hooks와의 동시 사용 시 멘탈 모델 분열, (c) Concurrent 모드와의 호환 재설계가 필요하다. 즉 "기술적 우월성"과 "생태계 전환 비용"은 별개의 축이며, React 팀은 후자를 더 무겁게 본다고 추론할 수 있다.

---

<div align="center">

**[⬅️ 이전: 전역 상태에 서버 데이터 안티패턴](../server-state/05-antipattern-server-in-global.md)** | **[🏠 홈으로](../README.md)** | **[다음: 같은 앱 다섯 구현 ➡️](./02-same-app-five-implementations.md)**

</div>
