# 트레이드오프 — 유연성 vs 상태 분산

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Atom 분산이 만드는 *추적 어려움*이란 구체적으로 무엇인가? Redux DevTools 같은 통합 도구의 부재가 어떻게 체감되는가?
- 100~1000개 atom으로 구성된 도메인을 *조직화*하는 패턴은 무엇인가? `atomFamily`, derived atom, write atom의 조합 설계?
- Recoil 종료 이슈(2024) 이후 Jotai로의 마이그레이션이 자연스러운 이유는?
- 큰 팀에서 atom 기반을 도입할 때 *팀 컨벤션*으로 보강해야 할 것들은?
- atom 기반 vs Zustand vs RTK — 도메인 모델·팀·디버깅 요구가 어떻게 결정 트리를 만드는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 100개 atom에서 "이 상태가 어디서 바뀌었나" 추적

```typescript
// 50개 파일에 흩어진 atom 정의
// features/cart/atoms.ts
export const cartItemsAtom = atom<Item[]>([]);
export const cartTotalAtom = atom(get => get(cartItemsAtom).reduce(...));

// features/user/atoms.ts
export const userAtom = atom<User | null>(null);
export const userPreferencesAtom = atom<Prefs>({ theme: 'dark' });

// features/checkout/atoms.ts
export const shippingAtom = atom<Address | null>(null);
export const paymentMethodAtom = atom<PaymentMethod | null>(null);

// ... 80개 더
```

Redux라면 *하나의 store 트리*에서 전체 모양을 한눈에 봅니다. atom 기반은 *분산*입니다 — 어디에 무엇이 있는지 찾으려면 코드베이스를 grep해야 합니다.

이 *분산*은 자유의 다른 이름이기도 합니다. 도메인별로 atom 파일을 두고, 풍부한 derived atom으로 합성하면 코드 가독성이 좋지만, *전체 상태 모양*은 정적 분석으로 얻기 어렵습니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: 모든 atom을 한 파일에 모아두기

```typescript
// ❌ src/atoms.ts — 300줄
export const userAtom = atom(...);
export const cartAtom = atom(...);
export const themeAtom = atom(...);
// ... 100개

// → Redux 단일 store와 다를 바 없는 모양
// → atom 기반의 *분산* 이점을 잃음
// → 동시에 *명시적 추적*도 못 얻음 (액션 개념 없음)
```

atom 기반의 가치는 *도메인별 분산*입니다. 한 파일에 다 모으면 두 패러다임의 약점만 가져갑니다.

### Before 2: derived atom을 컴포넌트마다 인라인 생성

```tsx
// ❌ 컴포넌트가 useMemo 안에서 atom 생성
function CartView() {
  const totalAtom = useMemo(() =>
    atom(get => get(cartAtom).reduce((s, i) => s + i.price, 0))
  , []);
  const total = useAtomValue(totalAtom);
  return <div>${total}</div>;
}
// → 매 인스턴스마다 새 atom → 캐시 공유 안 됨
// → atom 기반의 derived 최적화를 못 받음
```

derived atom은 *모듈 레벨*에 정의해서 *재사용*해야 합니다.

### Before 3: write atom 없이 컴포넌트가 직접 useSetAtom 여러 개 호출

```tsx
// ❌ 한 액션에 여러 atom을 컴포넌트가 직접 조합
function CheckoutButton() {
  const setLoading = useSetAtom(loadingAtom);
  const setError = useSetAtom(errorAtom);
  const setCart = useSetAtom(cartAtom);

  const handle = async () => {
    setLoading(true);
    setError(null);
    try {
      await pay();
      setCart([]);
    } catch (e) {
      setError(e);
    } finally {
      setLoading(false);
    }
  };
  // → 비즈니스 로직이 컴포넌트에 흩어짐
  // → 같은 흐름을 여러 컴포넌트에서 반복하면 일관성 깨짐
  return <button onClick={handle}>Pay</button>;
}
```

write atom으로 *액션*을 캡슐화해야 합니다.

---

## ✨ 올바른 이해와 사용

### After 1: 도메인 기반 atom 모듈화

```
src/
├── features/
│   ├── cart/
│   │   ├── atoms.ts          ← cartItemsAtom, derived 등
│   │   ├── actions.ts        ← write atom들
│   │   └── components/
│   ├── user/
│   │   ├── atoms.ts
│   │   ├── actions.ts
│   │   └── components/
│   └── checkout/
│       ├── atoms.ts
│       ├── actions.ts
│       └── components/
└── shared/
    └── atoms.ts              ← 진짜 전역 (auth, theme)
```

각 feature는 *자기 atom*만 노출하고 다른 feature는 *서로의 atom을 import하지 않습니다* (의존성 방향 관리). 컨벤션으로 강제합니다.

### After 2: write atom으로 액션 캡슐화

```typescript
// features/checkout/actions.ts
export const submitCheckoutAtom = atom(
  null,
  async (get, set) => {
    set(loadingAtom, true);
    set(errorAtom, null);
    try {
      const items = get(cartItemsAtom);
      const shipping = get(shippingAtom);
      await pay(items, shipping);
      set(cartItemsAtom, []);
      set(checkoutCompletedAtom, true);
    } catch (e) {
      set(errorAtom, e as Error);
    } finally {
      set(loadingAtom, false);
    }
  }
);

// 컴포넌트
function CheckoutButton() {
  const submit = useSetAtom(submitCheckoutAtom);
  return <button onClick={() => submit()}>Pay</button>;
}
```

비즈니스 로직이 *atom 모듈*에 머무릅니다. 컴포넌트는 호출만 합니다. 액션 이름(`submitCheckoutAtom`)이 곧 *변경 어휘*가 됩니다.

### After 3: atom families + derived atom으로 정규화 흉내내기

```typescript
// Redux RTK의 createEntityAdapter 비슷한 패턴
const todoIdsAtom = atom<string[]>([]);
const todoFamilyAtom = atomFamily((id: string) =>
  atom<Todo>({ id, text: '', done: false })
);

export const allTodosAtom = atom(get => {
  return get(todoIdsAtom).map(id => get(todoFamilyAtom(id)));
});

export const addTodoAtom = atom(null, (get, set, todo: Todo) => {
  set(todoFamilyAtom(todo.id), todo);
  set(todoIdsAtom, [...get(todoIdsAtom), todo.id]);
});

export const updateTodoAtom = atom(null, (get, set, id: string, patch: Partial<Todo>) => {
  set(todoFamilyAtom(id), (prev) => ({ ...prev, ...patch }));
});
```

각 todo는 자기 atom 인스턴스를 가지므로, todo 한 개 변경 시 *해당 atom을 구독한 컴포넌트만* 리렌더됩니다. 1000개 todo 리스트에서 1개 변경 → 1개 컴포넌트 리렌더 (Ch5-03 참고).

### After 4: DevTools 보강

```typescript
// jotai-devtools
import { useAtomsDebugValue } from 'jotai-devtools';

// 또는 React Query처럼 별도 Provider/Component
import { DevTools } from 'jotai-devtools';

function App() {
  return (
    <>
      <Main />
      <DevTools />
    </>
  );
}
```

`jotai-devtools`는 현재 atom 그래프와 값을 시각화합니다. Redux DevTools 수준의 시간 여행은 아니지만 *atom 상태 모양*은 확인할 수 있습니다.

---

## 🔬 내부 동작 원리

### 1. "어디서 바뀌었나" 추적 비교

Redux:
```
1. Redux DevTools 열기
2. Actions 탭 → "cart/itemAdded { id: 42 }"
3. 액션 디스패치 위치 grep → 명확
```

Jotai (기본):
```
1. 어디서 setCartItems가 호출됐나? → grep useSetAtom(cartItemsAtom) ... .ts
2. 인라인 setter면 위치는 많을 수 있음
3. write atom으로 캡슐화했으면 grep submitCheckoutAtom로 추적 가능
```

**컨벤션의 가치**: write atom 패턴을 *강제*하는 팀과 *자유 setter*를 허용하는 팀의 디버깅 비용이 크게 다릅니다.

### 2. Redux DevTools와의 비교

```
Redux DevTools 제공:
  - 모든 action 시계열 로그
  - 액션별 state diff
  - 시간 여행 (액션 되돌리기)
  - 액션 dispatch 재현
  - state import/export (테스트 fixture)

Jotai DevTools 제공:
  - 현재 atom 그래프 시각화
  - atom 별 현재 값
  - 변경 추적 (제한적)
  - 시간 여행 (실험 단계)
```

큰 격차가 있지만, *액션 어휘를 잘 잡으면* 격차는 줄어듭니다. atom 액션 이름이 곧 Redux action name 역할을 한다고 보면 됩니다.

### 3. Recoil → Jotai 마이그레이션이 자연스러운 이유

Recoil 종료(2024) 이후 마이그레이션 옵션:

```typescript
// Recoil
const userQuery = selector({
  key: 'userQuery',
  get: async ({ get }) => fetch(`/api/users/${get(userIdState)}`).then(r => r.json()),
});
const userIdState = atom({ key: 'userId', default: '42' });

// Jotai
const userIdAtom = atom('42');
const userAtom = atom(async (get) => fetch(`/api/users/${get(userIdAtom)}`).then(r => r.json()));
```

| 차이 | Recoil | Jotai |
|---|---|---|
| `key` 필수 | 예 (전역 문자열 키) | 아니오 (atom 참조 자체가 식별자) |
| selector | 별도 개념 | 그냥 derived atom |
| API 표면 | 큼 | 작음 |
| 유지보수 | 종료됨 | 활발 |
| React 동시성 모드 | 부분 호환 | 1급 시민 |

Jotai는 Recoil의 *핵심 모델*을 유지하면서 API를 단순화한 형태라 마이그레이션이 자연스럽습니다.

### 4. 팀 컨벤션으로 보강

```
권장 컨벤션:
  1. atom은 도메인 모듈에만 정의 (전역 폴더 금지)
  2. 모든 atom 변경은 write atom을 통해서만 (인라인 setter 금지)
  3. derived atom은 모듈 레벨에 정의 (컴포넌트 안 useMemo로 만들지 말 것)
  4. atom 파일에 export 주석으로 *읽기/쓰기/액션* 분류
  5. 비동기 atom은 *항상* Suspense 또는 loadable로 처리

기술적 강제:
  - ESLint custom rule
  - 코드 리뷰 체크리스트
  - 모듈 boundary 검증 (dependency-cruiser 등)
```

### 5. 결정 트리

```
당신의 상황:

도메인이 단순하고 작은 앱?
  → Zustand (가장 단순)
  → 또는 useState + Context (전역 거의 없음)

도메인이 풍부하고 명시적 추적·시간 여행이 중요?
  → RTK + RTK Query

도메인이 풍부하고 정밀한 리렌더·합성이 중요?
  → Jotai
  → 도메인별 atom 모듈 + write atom 컨벤션 필수

OOP 모델이 자연스럽고 작은~중간 팀?
  → MobX

극단적 세밀 반응성이 필요?
  → Solid로 프레임워크 전환 검토 (React 위에서는 한계)

서버 상태가 본격적?
  → React Query 또는 RTK Query 별도 추가 (어느 라이브러리 쓰든)
```

---

## 💻 실전 실험

### 실험 1: write atom 패턴의 효과 측정

```typescript
// 안티패턴
function ComponentA() {
  const setX = useSetAtom(xAtom);
  const setY = useSetAtom(yAtom);
  return <button onClick={() => { setX(1); setY(2); }}>...</button>;
}

// 좋은 패턴
const doStuffAtom = atom(null, (get, set) => {
  set(xAtom, 1);
  set(yAtom, 2);
});
function ComponentB() {
  const doStuff = useSetAtom(doStuffAtom);
  return <button onClick={() => doStuff()}>...</button>;
}

// 측정:
// 1) grep "useSetAtom(xAtom)" → A 패턴 시 N곳, B 패턴 시 1곳
// 2) 새 멤버가 "x가 어디서 바뀌는가" 답하는 시간 측정
// → 패턴 강제의 가치가 데이터로 보임
```

### 실험 2: jotai-devtools로 atom 그래프 확인

```bash
npm i jotai-devtools
```

```tsx
import { DevTools } from 'jotai-devtools';

function App() {
  return (
    <>
      <MyApp />
      <DevTools />
    </>
  );
}
// 우하단 패널에 atom 트리, 값, 의존성 그래프 표시
```

### 실험 3: 도메인 분리 규칙 검증

```bash
# dependency-cruiser로 features 간 import 검사
npx depcruise --validate .dependency-cruiser.cjs src
```

```javascript
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'no-cross-feature-atoms',
      severity: 'error',
      from: { path: '^src/features/([^/]+)' },
      to: { path: '^src/features/(?!$1)' },
    },
  ],
};
// features/cart가 features/user의 atom을 직접 import하면 에러
// → 공유가 필요하면 shared/로 명시적 추출
```

---

## 📊 리렌더·번들 비교

```
번들 크기 (gzip):
  jotai 코어        : 3.7KB
  jotai/utils       : 추가 ~1KB
  jotai-devtools    : 추가 ~3KB
  recoil            : ~21KB (참고용, 종료)
  zustand           : ~1.2KB
  RTK + react-redux : ~17.6KB

리렌더 정밀도 (1000개 항목 한 개 변경):
  atomFamily 패턴     : 1 컴포넌트 (가장 좁음)
  Redux + 셀렉터 정밀 : 1 컴포넌트
  Redux + 큰 selector : 다수 (수십~수백)
  Context 단일       : 모든 소비자 (수백~수천)

추적 비용 (큰 코드베이스에서 "어디서 바뀌었나" 답 시간):
  Redux + DevTools  : ~분 단위
  Jotai + write atom 컨벤션 : ~분~10분 단위
  Jotai 자유 setter   : ~30분~1시간 단위
  Valtio              : ~30분~1시간 단위
```

---

## 🤔 트레이드오프

```
Atom 기반 (Jotai)의 강점:
  ✅ 정밀한 리렌더 (atom 단위 구독)
  ✅ 합성 자연스러움 (derived atom 그래프)
  ✅ Suspense 1급 통합
  ✅ React 동시성 모드 1급 시민
  ✅ 작은 번들

Atom 기반의 약점:
  ❌ 상태 분산 → 전체 모양 정적 추적 어려움
  ❌ DevTools 약함 (시간 여행 제한)
  ❌ 액션 어휘 컨벤션 없으면 추적 곤란
  ❌ atomFamily 메모리 관리 주의 필요

큰 팀에서 도입 시 필수:
  ✅ 도메인 모듈 분리
  ✅ write atom 강제 (ESLint rule 권장)
  ✅ atomFamily 키 관리 규칙
  ✅ jotai-devtools 도입

Zustand와의 비교:
  Jotai     : 작은 atom 다수, 합성 그래프 풍부
  Zustand   : 큰 store 하나, 셀렉터 패턴, 가장 단순
  → 도메인 형태로 결정 (그래프 vs 트리)

RTK와의 비교:
  Jotai     : 보일러플레이트 적음, 추적 약함
  RTK       : 보일러플레이트 중간, 추적 강함
  → 팀 규모·DevTools 의존도로 결정
```

---

## 📌 핵심 정리

```
Atom 기반의 본질
─────────────────────────────────────────────────────
작은 atom 다수 + 의존성 그래프
→ 자유롭게 합성, 정밀한 리렌더
→ 단, 전체 모양은 한 눈에 안 보임

상태 분산의 비용
─────────────────────────────────────────────────────
- 전체 store 트리가 없음 → grep 의존
- 액션 어휘 없음 → write atom으로 만들기
- DevTools 약함 → 보조 도구 필요

큰 팀 운영 필수 컨벤션
─────────────────────────────────────────────────────
1. 도메인별 atom 모듈 (전역 폴더 금지)
2. 모든 변경은 write atom (인라인 setter 금지)
3. derived atom은 모듈 레벨
4. atomFamily 키 관리 (메모리 누수 방지)
5. jotai-devtools + ESLint custom rules

Recoil → Jotai 마이그레이션
─────────────────────────────────────────────────────
같은 모델, 더 단순한 API
key 제거, selector를 derived atom으로 합침
React 18 동시성 모드 1급 시민

선택 결정 트리
─────────────────────────────────────────────────────
작은 앱            → Zustand
큰 팀·도메인 풍부 + 추적 중요  → RTK
큰 앱·정밀 리렌더 + 합성 풍부   → Jotai + 컨벤션
OOP 모델 + 작은 팀              → MobX
서버 상태 본격                  → 별도 추가 (React Query 등)
```

---

## 🤔 생각해볼 문제

**Q1.** "atom 기반은 Redux보다 가볍다"는 주장의 *조건부*는 무엇인가? 어떤 규모/상황에서는 atom 기반이 *더 무거워질* 수 있는가?

**Q2.** Recoil이 종료된 이유 중 가장 결정적인 것은 무엇이라고 보는가? "사용자가 적었다"가 아닌 *기술적·조직적* 이유는?

**Q3.** Jotai와 Zustand는 종종 "비슷한 작은 라이브러리"로 묶인다. 두 라이브러리가 *근본적으로 다른 모델*임에도 함께 묶이는 이유, 그리고 *어떤 결정 포인트가 한쪽을 선택*하게 하는가?

> 💡 **해설**
>
> **Q1.** "가볍다"는 (1) 보일러플레이트 적음, (2) 번들 작음을 의미한다. 조건부는: (a) 도메인이 작거나 중간 규모, (b) 팀이 atom 모델에 익숙, (c) 추적 가능성이 *극단적으로* 중요하지 않음. *더 무거워지는* 케이스: 큰 팀에서 자유 setter를 허용하면 디버깅 비용이 폭발해서 결국 컨벤션·ESLint rule·디버깅 도구·교육이 다 필요해진다. 이 경우 atom 기반의 *암묵적 가벼움*은 사라지고, 명시적 RTK가 결국 더 가벼울 수 있다. "보일러플레이트가 적다"가 "총 운영 비용이 적다"와 동치가 아니다.
>
> **Q2.** 가장 결정적인 것은 *React 18 동시성 모드와의 호환성 문제*였다. Recoil은 React 동시성 기능이 설계되기 전에 만들어졌고, `key` 기반 atom 식별과 내부 캐시 모델이 Concurrent Rendering의 tearing 처리와 잘 맞지 않았다. 추가로 *Facebook 내부 정리*(2023~2024 조직 변화)와 유지보수 인력 부족이 겹쳤다. Jotai는 처음부터 React 18 동시성을 염두에 두고 설계되어 자연스러웠다. 결론: 조직(Meta 사정) + 기술 부채(React 18 호환) + 대안(Jotai)이 모두 갖춰져 종료가 합리적이 되었다.
>
> **Q3.** 함께 묶이는 이유: (1) 둘 다 작은 번들, (2) 둘 다 Provider/store 설정 부담 적음, (3) 둘 다 React 18 동시성 안전, (4) 둘 다 "가벼운 Redux 대안"이라는 이미지. *근본 차이*: Jotai는 atom 그래프(상향식), Zustand는 단일 store(하향식 + 셀렉터). 결정 포인트: (a) **합성이 중요한가** → Jotai의 derived atom이 강점. (b) **셀렉터로 충분한가** → Zustand가 더 단순. (c) **비동기·Suspense 통합이 중요한가** → Jotai 유리. (d) **JS 외부에서 store 접근(테스트, vanilla store)이 중요한가** → Zustand 유리(`store.getState()`). (e) **팀이 작고 합의 빠른가** → Zustand가 학습 30분. 큰 도메인 모델에 합성이 풍부하면 Jotai, 단순 전역 store가 필요하면 Zustand.

---

<div align="center">

**[⬅️ 이전: 비동기 원자](./04-async-atoms-suspense.md)** | **[🏠 홈으로](../README.md)** | **[다음: 서버 상태는 다르다 ➡️](../server-state/01-server-state-is-different.md)**

</div>
