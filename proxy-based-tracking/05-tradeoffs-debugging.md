# 트레이드오프 — 마법 같은 편의 vs 디버깅

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Proxy 기반의 *암묵적 구독*이 만드는 디버깅 어려움이란 구체적으로 무엇인가? "왜 이 컴포넌트가 리렌더됐는지" 추적이 왜 어려운가?
- MobX, Valtio가 Redux/Zustand 대비 *가지는* 장단점은 — 타입 추론, SSR, React 동시성 모드 호환성 측면에서?
- 팀이 작을 때와 클 때, Proxy 기반의 자유도가 가져오는 효과가 어떻게 달라지는가?
- "마법"이라는 표현이 실제로 어떤 *함정*을 의미하는가? 명시적 디스패치가 가진 *추적 가능성*의 가치는?
- 어떤 시점에 Proxy 기반에서 Atom 기반 또는 Signal로 마이그레이션을 고려해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "내 컴포넌트가 왜 리렌더됐지?"

```typescript
import { proxy, useSnapshot } from 'valtio';

const state = proxy({
  user: { name: 'IQ', age: 30 },
  cart: { items: [] as Item[] },
  ui: { theme: 'dark', sidebarOpen: false },
});

function UserBadge() {
  const snap = useSnapshot(state);
  return <span>{snap.user.name}</span>;
}

// 어딘가에서:
state.ui.sidebarOpen = true;
// → UserBadge는 리렌더되나? 안 되나?
// → 답: 안 됨 (user.name만 읽었으므로 ui.sidebarOpen 변경은 구독 안 됨)
```

답을 맞추기 위해 알아야 할 것: Valtio가 *어떤 경로를 접근으로 기록하는가*, 그리고 어떤 *세분성*으로 구독을 등록하는가. Redux라면 `useSelector((s) => s.user.name)`이라는 *명시적* 셀렉터가 있어 답이 명확하지만, Valtio는 사용 코드만 봐서는 구독 범위가 보이지 않습니다.

이것이 "마법"의 양면입니다:
- ✅ **편의**: 보일러플레이트 없음, 자연스러운 가변 구문
- ❌ **추적 어려움**: 어디서 어떤 구독이 등록됐는지 코드만으로 파악 곤란

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: "Proxy 기반은 자동이라 디버깅도 자동이겠지"

```typescript
// ❌ 큰 코드베이스에서 어디서 state.user.name이 바뀌었는지 추적
import { proxy } from 'valtio';

const state = proxy({ user: { name: 'IQ' } });

// app/x.ts
function updateUser(name: string) { state.user.name = name; }

// app/y.ts
async function syncUser() {
  const remote = await fetch(...);
  Object.assign(state.user, remote);  // 여기서도 바뀜
}

// app/z.tsx
function Profile() {
  return <input onChange={e => state.user.name = e.target.value} />;  // 또 바뀜
}

// → "name이 'foo'에서 'bar'로 바뀐 액션이 어디서 발생했는가?" 추적 곤란
// → 액션 이름이 없으니 로그도 안 남고, 시간 여행도 안 됨
```

Redux/Zustand라면 액션 이름(`updateUser`, `syncUserSuccess`)이 곧 변경 이력입니다. Proxy 기반에서는 *모든 할당이 익명*이라 grep해도 변경 지점만 보이고 *맥락*은 안 보입니다.

### Before 2: "useSnapshot은 React 동시성 모드와 자연스럽게 호환된다고 가정"

```tsx
// ❌ React 18 동시성 모드에서 Proxy state 직접 읽기
function CartTotal() {
  const total = state.cart.items.reduce((s, i) => s + i.price, 0);
  // ↑ useSnapshot 없이 직접 접근 → 컴포넌트가 store 변경에 반응 안 함
  // → tearing(다른 컴포넌트와 다른 값 보기) 가능성
  return <div>${total}</div>;
}
```

`useSnapshot`을 항상 거쳐야 React 동시성 모드와 안전한데, "그냥 state에 접근하면 된다"는 가변 스타일의 자연스러움이 오히려 함정이 됩니다. MobX의 `observer` HOC도 같은 이슈가 있어 React 18에서 작업이 필요했습니다.

### Before 3: "MobX의 자동 추적이면 useMemo가 다 사라진다"

```tsx
// ❌ MobX observable 객체를 일반 React에 그대로
function ExpensiveList() {
  // observable 객체에 의존성 추적이 있긴 하지만
  // React 컴포넌트는 여전히 props 변경 시 재실행됨
  const filtered = store.items.filter(i => i.tag === 'a');
  // → reduce/filter는 매 렌더마다 다시 실행됨
  return filtered.map(i => <Item item={i} />);
}
```

MobX의 `computed`를 써야 메모이즈됩니다. Proxy 기반이 "자동"이긴 하지만, "자동인 *범위*"를 정확히 알아야 합니다.

---

## ✨ 올바른 이해와 사용

### After 1: 명시적 액션 함수로 추적성 회복

```typescript
// ✅ Valtio + 액션 함수 패턴
const state = proxy({ user: { name: 'IQ' } });

export const actions = {
  updateUser(name: string) {
    state.user.name = name;
  },
  async syncUser() {
    const remote = await fetch(...);
    Object.assign(state.user, await remote.json());
  },
};

// 어디서든 actions.updateUser(...) 또는 actions.syncUser() 호출
// → grep "actions.update" 같은 이름으로 추적 가능
// → 디버거 breakpoint를 actions 객체에 설치 가능
```

명시적 액션 함수로 감싸면 *명명된 변경 경로*가 생깁니다. Zustand가 비슷한 접근(`set` 호출 + 함수 이름)이고, Jotai의 write atom도 같은 발상입니다.

### After 2: MobX의 컨벤션을 따르기

```typescript
import { makeAutoObservable, runInAction } from 'mobx';

class CartStore {
  items: Item[] = [];

  constructor() { makeAutoObservable(this); }

  // 메서드 이름이 곧 액션 이름
  addItem(item: Item) {
    this.items.push(item);
  }

  async loadFromServer() {
    const data = await fetch(...).then(r => r.json());
    runInAction(() => {
      this.items = data;
    });
    // → MobX DevTools에 "CartStore.loadFromServer" 로그
  }
}
```

MobX는 메서드 이름을 액션 이름으로 자동 기록합니다. MobX DevTools에서 액션 로그를 볼 수 있고, `spy`/`trace`로 변경 출처 추적 가능합니다. 다만 Redux DevTools 수준의 시간 여행은 제한적입니다.

### After 3: Proxy 기반이 적합한 영역에 집중

```
Proxy 기반의 강점이 살아나는 곳:
  - 도메인 모델이 풍부한 OOP 스타일 (MobX 클래스 + 메서드)
  - 폼처럼 깊은 중첩 + 부분 갱신이 잦은 영역
  - 그리기 도구·에디터처럼 가변 상태가 자연스러운 영역
  - 빠른 프로토타이핑 (Valtio: 5분 만에 글로벌 store)

피해야 할 곳:
  - 명시적 변경 이력이 중요한 큰 팀 (Redux/RTK가 적합)
  - SSR이 중요한 Next.js + 동시성 모드 환경 (호환성 작업 필요)
  - 시간 여행 디버깅이 필수인 도구 (Redux DevTools 수준 어려움)
```

---

## 🔬 내부 동작 원리

### 1. "왜 이 컴포넌트가 리렌더됐는가" 추적의 본질적 어려움

Redux:
```typescript
// useSelector 시점에 *어떤 슬라이스를 본다*가 명시적
const name = useSelector((s: RootState) => s.user.name);
// → grep으로 "s.user.name"을 찾으면 모든 구독 지점이 나옴
```

Valtio/MobX:
```typescript
// useSnapshot 호출 시 어떤 경로를 *런타임에* 접근했는지로 결정
const snap = useSnapshot(state);
return <div>{snap.user.name}</div>;
// → 정적 코드만 봐서는 구독 범위 불분명
// → 조건부 접근 시 더 어려움: if (cond) snap.foo else snap.bar
```

Proxy 기반의 구독은 *실행 경로*에 의존하므로 *정적 분석으로 추적 불가*합니다. 이게 마법의 비용입니다.

### 2. MobX의 액션 로깅 / spy / trace

```typescript
import { spy, trace } from 'mobx';

// 모든 액션·변경·관찰을 출력
const dispose = spy((event) => {
  if (event.type === 'action') {
    console.log(`${event.name}`, event.arguments);
  }
});

// 특정 reaction이 *왜* 실행됐는지 추적
const dispose2 = autorun(() => {
  trace();  // 디버거 일시정지 + 의존성 출력
  console.log(store.user.name);
});
```

MobX는 *디버깅 도구*를 가지고 있지만 사용에 학습이 필요합니다. Redux처럼 "DevTools만 깔면 끝"의 경험과 다릅니다.

### 3. Valtio devtools

```typescript
import { proxy } from 'valtio';
import { devtools } from 'valtio/utils';

const state = proxy({ count: 0 });
const dispose = devtools(state, { name: 'mainState', enabled: true });
// → Redux DevTools에 연결되지만 액션 이름이 자동으로 *경로*로 기록됨
// → "Update 'count'" 같은 자동 이름 (의미는 약함)
```

Valtio는 Redux DevTools와 연결되지만 액션 의미가 자동 추출되지 않습니다. 명시적 액션 함수 + `subscribe`로 보강해야 추적성이 올라갑니다.

### 4. React 18 동시성 모드와 외부 store

```
Redux:    react-redux 8+ — useSyncExternalStore 사용 → 안전
Zustand:  내부적으로 useSyncExternalStore 사용 → 안전
Jotai:    React 18 동시성 모드 1급 시민 → 안전
Valtio:   useSnapshot 내부에서 useSyncExternalStore 사용 → 안전
MobX:     mobx-react-lite — useSyncExternalStore + observer → 작업 필요했음
```

Proxy 기반은 React 18 동시성과의 호환성을 *나중에* 추가했고, MobX-react의 변천사가 그 노력의 흔적입니다. Atom 기반(Jotai)이나 명시적 Store(Zustand)는 처음부터 단순한 모델이라 호환이 자연스러웠습니다.

### 5. TypeScript 추론 — Proxy의 약점

```typescript
// Redux + RTK — slice가 type 자동 추론
const slice = createSlice({
  name: 'todos',
  initialState: [] as Todo[],
  reducers: { add(state, action: PayloadAction<Todo>) { state.push(action.payload); } },
});
// slice.actions.add(todo) — 완전 타입 추론

// Valtio — proxy 타입은 직접 명시
const state = proxy({ todos: [] as Todo[] });
state.todos.push(todo);  // ✅ 추론 OK
state.todos = newArray;  // ✅ 추론 OK
// 단, useSnapshot 결과는 readonly로 타입이 좁아짐

// MobX — class field 타입 명시 + 데코레이터 또는 makeAutoObservable
class Store {
  todos: Todo[] = [];
  add(todo: Todo) { this.todos.push(todo); }
}
// 추론은 자연스럽지만 데코레이터·legacy config 이슈
```

타입 추론은 보통 RTK > Zustand ≈ Jotai > Valtio > MobX 순서로 매끄럽다고 평가됩니다. MobX는 클래스 + 데코레이터 코드와 React + ESM 환경의 충돌이 종종 있었습니다.

---

## 💻 실전 실험

### 실험 1: "리렌더 출처" 추적 비교

```tsx
// Redux
function Counter() {
  const count = useSelector((s: RootState) => s.counter.value);
  console.log('Counter rerender, dispatch:', /* DevTools에서 마지막 action 확인 */);
  return <div>{count}</div>;
}
// → DevTools "Actions" 탭에 "counter/increment" 명확히 표시

// Valtio
function Counter() {
  const snap = useSnapshot(state);
  console.log('Counter rerender');
  return <div>{snap.count}</div>;
}
// → "왜 리렌더?"의 답은 "state.count가 어디선가 바뀜"
// → 어디서 바뀌었는지는 grep + breakpoint 조합 필요
```

### 실험 2: MobX trace로 의존성 출력

```typescript
import { trace, autorun } from 'mobx';

const store = observable({ a: 1, b: 2, c: 3 });

const dispose = autorun(() => {
  trace();  // 콘솔에 의존성 트리 출력
  console.log(store.a + store.b);
});
// "Tracing 'Reaction#1'. Dependencies: ObservableValue@1: 'a', ObservableValue@2: 'b'"

store.c = 99;  // 출력 없음 (의존성 아님)
store.a = 10;  // → autorun 실행됨 + trace 다시 출력
```

### 실험 3: 큰 팀에서 "이 변경이 어디서 발생했는가" 시뮬레이션

100개 파일 코드베이스에서 `state.user.email`이 의도치 않게 빈 문자열로 바뀌는 버그.

```
Redux:    Action 로그에서 "user/setEmail" 액션을 찾고, 액션 디스패치 위치 grep
          → 평균 5분 내 발견

Valtio:   state.user.email에 setter trap 또는 subscribe로 변경 추적
          → 직접 디버거 설치 → 시간 여행 불가
          → 평균 30분~1시간

MobX:     spy로 액션 로그 활성화 → 액션 이름 보고 추적
          → action으로 묶지 않은 변경(`runInAction` 누락)은 어려움
          → 평균 15~30분
```

이런 차이가 팀 규모와 비례해 누적됩니다.

---

## 📊 리렌더·번들 비교

번들 크기 (gzip):

```
mobx                       6.0KB
mobx-react-lite            2.0KB
─────────────────────────────────
MobX 풀세팅                ~8.0KB

valtio                     3.2KB
@reduxjs/toolkit + redux   10KB
react-redux                7.6KB
zustand                    1.2KB
jotai                      3.7KB
```

리렌더 정밀도 (1000개 리스트, 한 항목 변경):

```
Redux + 셀렉터 잘 작성     : 1개 (해당 항목 컴포넌트만)
Redux + 셀렉터 잘못        : 1000+ 컴포넌트
Valtio + useSnapshot       : 1개 (자동 — 정밀도가 가장 좋은 경우 중 하나)
MobX + observer            : 1개 (자동)
Zustand + 셀렉터           : 1개
Jotai + atomFamily         : 1개
```

Proxy 기반의 *자동 정밀 구독*은 잘 동작할 때 압도적이지만, *잘 동작하는지 검증*하기가 어렵습니다.

---

## 🤔 트레이드오프

```
Proxy 기반(MobX, Valtio)의 장점:
  ✅ 보일러플레이트 거의 없음
  ✅ 자연스러운 가변 구문 (학습 곡선 낮음)
  ✅ 자동 의존성 추적 → 정밀 리렌더
  ✅ 깊은 중첩 객체 다루기 편함
  ✅ 클래스 OOP 스타일 잘 어울림 (MobX)

Proxy 기반의 단점:
  ❌ 추적 가능성 약함 — "어디서 바뀌었나" 추적 곤란
  ❌ DevTools 약함 — 시간 여행, 액션 로그 부족
  ❌ 정적 분석 어려움 — 구독 범위가 런타임 결정
  ❌ React 18 동시성 호환성 늦었음 (지금은 안정)
  ❌ TypeScript 추론이 RTK/Zustand보다 까다로움

마이그레이션 신호:
  - 팀이 5명 이상으로 늘었을 때
  - "이 상태가 어디서 바뀌는지" 토론이 자주 발생할 때
  - Redux DevTools 수준의 디버깅이 필요할 때
  - 외부 협업 라이브러리가 Redux를 기대할 때
  → RTK 또는 Jotai로 전환 검토

Proxy 유지가 합리적인 경우:
  - 작은 팀, 도메인이 OOP 모델로 자연스러울 때
  - 폼·에디터처럼 깊은 중첩 + 가변 패턴
  - 프로토타이핑·POC
```

---

## 📌 핵심 정리

```
"마법"의 비용
─────────────────────────────────────────────────────
- 자동 의존성 추적 = 정밀 리렌더 (장점)
- 추적이 런타임 결정 = 정적 분석 불가 (단점)
- 변경이 어디서 일어났는지 코드만으로 모름

명시적 vs 암묵적
─────────────────────────────────────────────────────
Redux  : dispatch(action) — 명시 / 추적 쉬움 / 보일러플레이트 큼
MobX   : store.method()  — 메서드 명 = 액션 / 직접 mutate / spy 필요
Valtio : state.x = v     — 완전 가변 / 추적 어려움

React 18 호환성 (현재 기준)
─────────────────────────────────────────────────────
- Redux/Zustand/Jotai : 처음부터 안전
- MobX                : mobx-react-lite로 안정
- Valtio              : useSnapshot으로 안전

TypeScript 추론 매끄러움 순
─────────────────────────────────────────────────────
RTK > Zustand ≈ Jotai > Valtio > MobX

선택 결정 트리
─────────────────────────────────────────────────────
도메인이 OOP 모델? + 작은 팀?         → MobX
폼·에디터 중심? + 깊은 중첩?           → Valtio
명시적 추적 중요? + 큰 팀?             → RTK
가벼움 + 자유도?                       → Zustand
세밀한 atom 그래프?                    → Jotai
```

---

## 🤔 생각해볼 문제

**Q1.** "Valtio가 자동 정밀 구독이라 가장 좋다"는 주장의 *가장 큰 약점*은 무엇인가? 자동 정밀 구독이 *오작동*하는 케이스는?

**Q2.** MobX에서 `runInAction(() => {...})`을 빼먹으면 어떤 일이 발생하는가? Strict Mode에서는 이게 에러가 된다는데, 왜 *strict가 기본이 아닌가*?

**Q3.** "Redux는 추적성을 위해 보일러플레이트를 받아들였고, Valtio는 편의를 위해 추적성을 포기했다"라는 정리가 정확한가? 둘의 *공통 한계*는 없는가?

> 💡 **해설**
>
> **Q1.** 가장 큰 약점은 **구독 범위가 코드만 봐서는 모른다는 것**이다. 오작동 케이스: (1) 컴포넌트에서 `useSnapshot(state)`을 호출한 후 조건부로 `if (snap.a) snap.b`처럼 접근하면, 처음 렌더에서는 `b`가 구독되지 않고 `a`만 구독된다. `a`가 변경되어 다음 렌더에서 `b`를 처음 접근하면 그제야 `b`도 구독된다. 디버깅이 매우 까다롭다. (2) 객체를 *비교*하는 코드(`if (snap.foo === something)`)에서 의도치 않은 깊은 구독. (3) `useSnapshot`을 hook이 아닌 함수에서 호출하면 추적 컨텍스트가 없어 *모든 접근이 무시*된다.
>
> **Q2.** `runInAction` 없이 mutate하면 변경이 즉시 reaction을 트리거한다 — 즉, 여러 줄에 걸친 변경이 *중간 상태*에서 모두 reaction을 호출한다. 1) UI 글리치, 2) 비효율적 다중 리렌더, 3) 비동기 흐름의 일부분만 반영된 화면. Strict Mode(`configure({ enforceActions: 'always' })`)는 action 밖 mutation을 에러로 막지만 기본값이 아닌 이유: (a) 점진적 도입을 위한 *호환성*, (b) 작은 앱·프로토타이핑에서 부담스러움, (c) `runInAction` boilerplate가 RTK의 reducer만큼 부담스러워 보일 수 있음. 큰 코드베이스에서는 strict를 켜는 게 정답이다.
>
> **Q3.** 정리는 대체로 정확하지만 *공통 한계*가 있다: 둘 다 **서버 상태와 클라이언트 상태를 같은 store에 두면 발생하는 문제**(진부화·중복 요청·캐시 일관성)는 해결하지 않는다. Redux는 RTK Query로, Valtio는 React Query 같은 별도 라이브러리로 보완해야 한다. 또 다른 공통 한계: **컴포넌트 함수 재실행 비용**. 두 라이브러리 모두 컴포넌트 단위 리렌더이지 Solid Signal 수준의 DOM-노드 단위 갱신은 아니다. 리렌더가 정말 병목인 거대 트리에서는 둘 다 한계가 있고, 그래서 Ch3의 Signal 모델이 등장한다.

---

<div align="center">

**[⬅️ 이전: Immer의 구조 공유](./04-immer-structural-sharing.md)** | **[🏠 홈으로](../README.md)** | **[다음: 원자 모델 ➡️](../atom-based-state/01-atom-model.md)**

</div>
