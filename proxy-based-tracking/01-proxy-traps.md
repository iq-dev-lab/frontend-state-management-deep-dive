# Proxy 트랩 — get/set 가로채기

---

## 🎯 핵심 질문

1. `new Proxy(target, handler)`는 객체 접근을 *어느 시점*에 가로채는가? JavaScript 엔진의 어떤 내부 슬롯(`[[Get]]`, `[[Set]]`)이 후킹되는가?
2. `get`/`set`/`has`/`deleteProperty`/`ownKeys` 트랩 각각은 *어떤 연산*에서 트리거되는가? `state.x`, `'x' in state`, `delete state.x`, `Object.keys(state)`의 차이는?
3. Proxy는 왜 *1단계*만 추적하는가? `state.user.name`처럼 중첩된 객체는 어떻게 자동으로 깊은 추적이 되는가? — *lazy proxy* 패턴.
4. `Reflect` API는 왜 Proxy 핸들러와 *짝*으로 쓰이는가? `target[key]`와 `Reflect.get(target, key, receiver)`의 차이는 무엇인가?
5. Proxy로 가로챌 수 *없는* 연산은 무엇인가? (`===` 비교, primitive 강제 변환, 내부 슬롯 직접 접근)

---

## 🔍 왜 이게 존재하는가

### 문제: 객체 접근을 *투명하게* 가로챌 방법이 없었다

ES2015 이전에는 객체의 속성 접근을 가로채는 방법이 빈약했다. `Object.defineProperty`로 *개별 키마다* getter/setter를 정의해야 했고, *동적으로 추가된 키*는 추적할 수 없었다. Vue 2의 반응성 시스템이 정확히 이 한계에 갇혀 있었다 — `this.items.push(x)`로 인덱스를 늘려도 새 인덱스는 반응성이 없었다.

```ts
// Object.defineProperty 방식 — 키마다 정의해야 함
const obj = {}
let _x = 0
Object.defineProperty(obj, 'x', {
  get() { console.log('read x'); return _x },
  set(v) { console.log('write x'); _x = v },
})
// 문제: obj.y = 1 은 추적 불가. 미리 정의된 키만 작동.
```

ES2015의 `Proxy`는 이 문제를 *엔진 레벨에서* 해결했다. JavaScript 객체의 모든 내부 연산(*essential internal methods*: `[[Get]]`, `[[Set]]`, `[[HasProperty]]`, `[[Delete]]`, `[[OwnPropertyKeys]]` 등)을 사용자 코드로 후킹할 수 있게 했다. 결과적으로 MobX, Valtio, Vue 3, Immer 같은 라이브러리들이 *변수 할당처럼 보이는 가변 코드*를 *반응성 신호*로 변환할 수 있게 됐다.

핵심 통찰: **Proxy는 객체 그 자체를 흉내내는 것이 아니라, 객체의 *프로토콜*을 가로챈다.** 그래서 `===` 비교는 가로챌 수 없지만 (참조 동등성은 엔진 내부에서 처리), `obj.x` 같은 속성 접근은 모두 가로챌 수 있다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Proxy는 만능이 아니다

#### ❌ 오해 1: Proxy가 중첩 객체도 자동으로 추적한다

```ts
const target = { user: { name: 'Alice' } }
const proxy = new Proxy(target, {
  get(t, key) {
    console.log('get', key)
    return t[key as keyof typeof t]
  },
})

proxy.user        // 로그: 'get user'  ✅
proxy.user.name   // 로그: 'get user'  ❌ — 'get name'은 안 찍힘
```

`proxy.user`는 *원본 객체* `target.user`를 반환한다. 그 시점부터는 Proxy가 아니라 평범한 객체이므로 `.name` 접근은 가로채지지 않는다.

#### ❌ 오해 2: `target[key]`로 충분하다

```ts
const handler = {
  get(target, key, receiver) {
    return target[key]   // ❌ getter에서 this가 target이 됨
  },
}
```

`target` 객체에 `get fullName() { return this.first + this.last }` 같은 getter가 있다면, `target[key]`는 *target*을 `this`로 사용한다. 그러면 안쪽 `this.first`는 *Proxy를 거치지 않고* 원본을 읽어서 추적이 끊긴다. `Reflect.get(target, key, receiver)`를 써야 `this`가 Proxy(`receiver`)가 된다.

#### ❌ 오해 3: 모든 연산을 가로챌 수 있다

```ts
const proxy = new Proxy({ value: 1 }, {
  get(t, k) { console.log('get', k); return t[k as 'value'] },
})

proxy === proxy           // 비교 — 가로챌 수 없음
String(proxy)             // toPrimitive — 결국 get('Symbol.toPrimitive') 또는 get('toString')으로 떨어짐
JSON.stringify(proxy)     // 내부적으로 [[OwnPropertyKeys]]와 [[Get]] 호출 → 가로채짐
```

`===`, `typeof`, `instanceof`(부분적으로) 같은 *내부 슬롯에 직접 접근하는 연산*은 Proxy로 가로챌 수 없다. 이게 디버깅을 어렵게 만드는 원인 중 하나다.

---

## ✨ 올바른 이해와 사용

### After: 트랩의 의미를 정확히 알자

```ts
const log: string[] = []
const target = { x: 1, y: 2 }

const proxy = new Proxy(target, {
  // 속성 읽기: proxy.x, proxy['x'], Reflect.get(proxy, 'x')
  get(t, key, receiver) {
    log.push(`get ${String(key)}`)
    return Reflect.get(t, key, receiver)
  },

  // 속성 쓰기: proxy.x = 3
  set(t, key, value, receiver) {
    log.push(`set ${String(key)} = ${value}`)
    return Reflect.set(t, key, value, receiver)
  },

  // 'x' in proxy
  has(t, key) {
    log.push(`has ${String(key)}`)
    return Reflect.has(t, key)
  },

  // delete proxy.x
  deleteProperty(t, key) {
    log.push(`delete ${String(key)}`)
    return Reflect.deleteProperty(t, key)
  },

  // Object.keys(proxy), for...in, JSON.stringify
  ownKeys(t) {
    log.push('ownKeys')
    return Reflect.ownKeys(t)
  },
})

proxy.x = 10              // set x = 10
proxy.x                   // get x → 10
'x' in proxy              // has x → true
delete proxy.y            // delete y
Object.keys(proxy)        // ownKeys → ['x']
```

각 트랩이 *어떤 JavaScript 연산*에 매핑되는지 정확히 알아야 자동 추적 라이브러리의 동작을 예측할 수 있다.

---

## 🔬 내부 동작 원리

### 1. 엔진 레벨 후킹: 내부 메서드의 가상화

ECMAScript 사양은 모든 객체에 *essential internal methods*가 있다고 정의한다 — `[[Get]]`, `[[Set]]`, `[[HasProperty]]`, `[[Delete]]`, `[[OwnPropertyKeys]]`, `[[GetPrototypeOf]]` 등. 평범한 객체(Ordinary Object)는 이 메서드들의 기본 구현을 사용한다.

Proxy는 *Exotic Object*로, 이 내부 메서드들이 핸들러의 트랩으로 *치환*된다.

| JavaScript 연산 | 내부 메서드 | Proxy 트랩 |
|---|---|---|
| `obj.x` | `[[Get]]` | `get` |
| `obj.x = v` | `[[Set]]` | `set` |
| `'x' in obj` | `[[HasProperty]]` | `has` |
| `delete obj.x` | `[[Delete]]` | `deleteProperty` |
| `Object.keys(obj)`, `for...in` | `[[OwnPropertyKeys]]` | `ownKeys` |
| `Object.getOwnPropertyDescriptor(obj, 'x')` | `[[GetOwnProperty]]` | `getOwnPropertyDescriptor` |
| `Object.defineProperty(obj, 'x', d)` | `[[DefineOwnProperty]]` | `defineProperty` |
| `Object.getPrototypeOf(obj)` | `[[GetPrototypeOf]]` | `getPrototypeOf` |
| `Object.setPrototypeOf(obj, p)` | `[[SetPrototypeOf]]` | `setPrototypeOf` |
| `Object.preventExtensions(obj)` | `[[PreventExtensions]]` | `preventExtensions` |
| `Object.isExtensible(obj)` | `[[IsExtensible]]` | `isExtensible` |
| `obj()` | `[[Call]]` | `apply` |
| `new obj()` | `[[Construct]]` | `construct` |

트랩을 정의하지 않으면 *기본 동작*(원본 객체에 위임)이 적용된다.

### 2. Lazy Proxy: 중첩 추적의 해법

Proxy는 *1단계*만 가로챈다. 중첩된 객체를 추적하려면 `get` 트랩에서 *반환되는 값이 객체면 다시 Proxy로 감싸야* 한다. 단, 매번 새 Proxy를 만들면 참조 동등성이 깨지고 메모리가 낭비되므로 *캐시*를 둔다.

```ts
// 미니 reactive 구현 — 핵심 약 30줄
const proxyCache = new WeakMap<object, object>()

function isObject(x: unknown): x is object {
  return x !== null && typeof x === 'object'
}

function reactive<T extends object>(target: T): T {
  // 이미 Proxy면 그대로
  if (proxyCache.has(target)) return proxyCache.get(target) as T

  const proxy = new Proxy(target, {
    get(t, key, receiver) {
      track(t, key)                          // 의존성 수집
      const value = Reflect.get(t, key, receiver)
      // ✨ 핵심: 객체면 lazy하게 재귀적으로 reactive
      return isObject(value) ? reactive(value) : value
    },
    set(t, key, value, receiver) {
      const oldValue = (t as any)[key]
      const result = Reflect.set(t, key, value, receiver)
      if (oldValue !== value) trigger(t, key) // 변경 알림
      return result
    },
  })

  proxyCache.set(target, proxy)
  return proxy as T
}
```

이 패턴이 *lazy*인 이유: 접근되지 않은 중첩 객체는 Proxy로 감싸지지 않는다. `state.deeplyNested.unused`를 누구도 읽지 않으면 그 경로의 Proxy 생성 비용은 발생하지 않는다.

Vue 3, MobX 6, Valtio가 모두 이 lazy 패턴을 사용한다 — 단지 *언제 어떻게 추적/트리거하는가*가 다를 뿐이다.

### 3. Reflect와의 짝: `this` 바인딩 보존

`Reflect.get(target, key, receiver)`의 세 번째 인자 `receiver`는 *getter 내부의 `this`*가 된다.

```ts
const target = {
  first: 'A',
  last: 'B',
  get full() { return this.first + this.last },
}

const proxy = new Proxy(target, {
  get(t, key, receiver) {
    console.log('get', key)
    // ❌ return t[key as keyof typeof t]
    //   → full getter 안의 this === t (Proxy 우회)
    //   → 'get first', 'get last' 안 찍힘
    // ✅ return Reflect.get(t, key, receiver)
    //   → full getter 안의 this === receiver (Proxy)
    //   → 'get first', 'get last'도 찍힘
    return Reflect.get(t, key, receiver)
  },
})

proxy.full
// Reflect.get: 'get full', 'get first', 'get last' (3회)
// target[key]: 'get full' (1회만)
```

자동 추적 라이브러리는 *모든 의존성*을 정확히 수집해야 하므로 반드시 `Reflect`를 써야 한다.

### 4. 가로챌 수 *없는* 연산

- `proxy === otherProxy`: 참조 동등성. 엔진 내부의 `SameValue` 알고리즘이 처리.
- `typeof proxy`: 항상 `'object'` 또는 `'function'`(callable 타겟일 때).
- 내부 슬롯 직접 접근: `Date.prototype.getTime.call(proxy)`는 *target이 Date가 아니면* 에러. Proxy는 `[[DateValue]]` 같은 사양 내부 슬롯을 흉내내지 못한다.
- `WeakMap`/`WeakSet`의 키로 사용 시: Proxy 자체가 키가 되며, 원본 객체와는 다른 키로 취급됨.

---

## 💻 실전 실험

### 실험 1: `JSON.stringify`가 호출하는 트랩 순서

```ts
const log: string[] = []
const proxy = new Proxy({ a: 1, b: { c: 2 } }, {
  get(t, k) { log.push(`get ${String(k)}`); return Reflect.get(t, k) },
  ownKeys(t) { log.push('ownKeys'); return Reflect.ownKeys(t) },
  getOwnPropertyDescriptor(t, k) {
    log.push(`getOwnPropertyDescriptor ${String(k)}`)
    return Reflect.getOwnPropertyDescriptor(t, k)
  },
})

JSON.stringify(proxy)
console.log(log)
// [
//   'get toJSON',                          ← JSON.stringify는 먼저 toJSON 시도
//   'ownKeys',                             ← 키 목록 수집
//   'getOwnPropertyDescriptor a',          ← enumerable 확인
//   'get a',                               ← 값 읽기
//   'getOwnPropertyDescriptor b',
//   'get b',
//   // 중첩 객체 b는 Proxy가 아니므로 여기서 추적 종료
// ]
```

교훈: 추적 라이브러리는 *어떤 트랩을 어느 순서로 호출하는지*까지 알아야 의존성 누락을 피할 수 있다.

### 실험 2: 배열의 함정 — `length`도 트랩된다

```ts
const arr = new Proxy([1, 2, 3], {
  get(t, k) { console.log('get', k); return Reflect.get(t, k) },
  set(t, k, v) { console.log('set', k, '=', v); return Reflect.set(t, k, v) },
})

arr.push(4)
// get push
// get length     ← push 내부에서 length 읽음
// set 3 = 4      ← 새 인덱스에 쓰기
// set length = 4 ← length 업데이트
```

`arr.push(4)` 한 줄이 *4개의 트랩 호출*을 만든다. 추적 라이브러리는 이 모든 알림을 *하나의 변경*으로 묶기 위해 *배치(batch)* 메커니즘을 둔다.

### 실험 3: 동일한 객체를 두 번 reactive로 감싸면?

```ts
const raw = { x: 1 }
const r1 = reactive(raw)
const r2 = reactive(raw)
const r3 = reactive(r1)   // 이미 Proxy를 다시 감싸기

console.log(r1 === r2)    // true  — 캐시 덕분
console.log(r1 === r3)    // true  — Proxy 재감싸기 방지
```

`WeakMap` 캐시가 *원본↔Proxy* 양방향을 추적해야 무한 감싸기를 막을 수 있다. MobX의 `observable`, Vue의 `reactive`, Valtio의 `proxy` 모두 이 안전장치가 있다.

---

## 📊 리렌더·번들 비교

| 기준 | `Object.defineProperty` (Vue 2) | `Proxy` (Vue 3, MobX 6, Valtio) |
|---|---|---|
| 동적 속성 추가 추적 | ❌ `Vue.set` 필요 | ✅ 자동 |
| 배열 인덱스/`length` | ❌ 우회 함수 필요 | ✅ 자동 |
| `delete` 추적 | ❌ `Vue.delete` 필요 | ✅ `deleteProperty` 트랩 |
| Map/Set 추적 | ❌ 별도 wrapper | ✅ 트랩으로 가능 |
| 초기화 비용 | 객체 전체 순회(eager) | 접근 시점 wrapping(lazy) |
| 브라우저 지원 | ES5+ | ES2015+ (IE 미지원) |
| 런타임 오버헤드(읽기) | getter 호출 1회 | Proxy 트랩 1회 + Reflect 1회 |

Proxy는 *기능*에서 압도적으로 우월하지만, IE 호환이 필요한 레거시 환경에서는 사용 불가다(폴리필 불가능 — 엔진 내부 메서드를 JS로 흉내낼 수 없음).

---

## 🤔 트레이드오프

**장점**
- *변수 할당 문법 그대로* 반응성: `state.x = 1` 한 줄.
- 동적 키, 배열, 중첩 객체 모두 자동.
- 의존성을 *런타임 접근 경로*로 정확히 수집.

**단점**
- 디버깅 어려움: 콘솔에서 객체 출력 시 *Proxy*로 표시되거나, 원본과 구분이 안 됨.
- `===` 함정: `reactive(obj) !== obj`이므로, 외부 라이브러리에 raw 객체를 기대하는 API가 있으면 깨질 수 있음.
- 직렬화(JSON, structured clone) 시 트랩이 *과도하게 호출*되어 의도치 않은 의존성 수집.
- IE 미지원 — 폴리필 불가능.

---

## 📌 핵심 정리

- **Proxy = 객체 프로토콜의 가상화**: 사양에 명시된 내부 메서드(`[[Get]]`, `[[Set]]` 등)를 사용자 코드로 후킹한다.
- **1단계만 가로챈다**: 중첩 객체는 `get` 트랩에서 *lazy하게* 재귀적으로 Proxy로 감싸야 깊은 추적이 된다.
- **`Reflect`는 짝꿍**: getter 안의 `this`를 Proxy로 유지하려면 `Reflect.get(target, key, receiver)`을 써야 한다.
- **모든 연산을 가로챌 수는 없다**: `===`, `typeof`, 내부 슬롯 직접 접근은 가로채지지 않는다.
- **캐시 필수**: `WeakMap`으로 원본↔Proxy를 캐시해 *참조 동등성*과 *재감싸기*를 보장한다.

---

## 🤔 생각해볼 문제

**Q1.** `const r = reactive({ a: { b: 1 } })`에서 `r.a === r.a`는 `true`인가 `false`인가? 그 이유는?

**Q2.** `JSON.stringify(reactive(state))`를 호출하면 `state`의 *모든 속성*이 의존성으로 수집된다. 이게 왜 문제가 될 수 있는가? 어떻게 회피해야 하는가?

**Q3.** `Object.defineProperty`로 만든 반응성 시스템에서 `this.list.push(x)`가 작동하지 않는 *근본 원인*은? Proxy는 어떻게 이를 해결하는가?

> 💡 **해설**
>
> **Q1.** `true`다. `r.a`를 호출할 때마다 `get` 트랩이 *같은 원본 객체*(`target.a`)를 받아 `reactive()`에 넘기고, `proxyCache.get(target.a)`가 *동일한 Proxy 인스턴스*를 반환한다. 캐시가 없다면 매번 새 Proxy가 생성되어 `r.a !== r.a`가 되어 React의 `===` 비교와 메모이제이션이 모두 깨진다. 이게 lazy Proxy 구현에서 `WeakMap` 캐시가 *필수*인 이유다.
>
> **Q2.** `JSON.stringify`는 `ownKeys`로 키 목록을 얻은 뒤 *모든 키*에 대해 `get` 트랩을 호출한다. 컴포넌트가 `state.user.name` 한 필드만 화면에 쓰는데 디버깅용 `JSON.stringify(state)`를 추가하면 *state 전체*가 의존성으로 잡혀, 무관한 변경에도 리렌더된다. 회피 방법: (a) Valtio의 `snapshot()`처럼 *추적 외부에서* 원본 스냅샷을 만들어 직렬화, (b) MobX의 `untracked(() => JSON.stringify(state))`로 추적을 끄기, (c) `toJS(state)`로 plain object 변환 후 직렬화.
>
> **Q3.** `Object.defineProperty`는 *이미 존재하는 키에 대해서만* getter/setter를 정의한다. 초기화 시점에 `[1, 2, 3]`에 인덱스 0, 1, 2와 length에 대한 getter/setter가 설치되지만, `push(4)`로 생기는 인덱스 3은 *런타임에 동적으로 추가*되므로 getter/setter가 없다 → 추적 안 됨. Vue 2가 `Vue.set` 같은 우회 API와 `push`/`pop` 등 7개 메서드의 모놀키 패치를 만든 이유. Proxy는 *모든 속성 접근을 엔진 레벨에서 가로채므로* 새 인덱스든 기존 인덱스든 동일하게 트랩이 작동한다 — Vue 3가 반응성 시스템을 Proxy로 재작성한 핵심 동기다.

---

<div align="center">

**[⬅️ 이전: Signal vs VDOM](../signal-fine-grained-reactivity/05-signal-vs-vdom.md)** | **[🏠 홈으로](../README.md)** | **[다음: MobX — observable · reaction · autorun ➡️](./02-mobx-internals.md)**

</div>
