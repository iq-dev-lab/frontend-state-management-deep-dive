# Flux 아키텍처 — 단방향 데이터 흐름

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 Facebook은 MVC를 버리고 Flux를 만들었는가? 채팅 알림 동기화 문제란 무엇인가?
- 양방향 바인딩(Two-way binding)은 어떤 상황에서 무한 루프를 만드는가?
- Flux의 4구성요소(Action, Dispatcher, Store, View)는 각각 어떤 책임을 지는가?
- "단방향"이라는 제약이 왜 *예측 가능성*을 만들어내는가?
- 원본 Flux 사양과 Redux의 가장 큰 차이는 무엇인가? (다중 Store vs 단일 Store)

---

## 🔍 왜 이게 존재하는가

### 문제: MVC의 양방향 의존성 폭발

Facebook은 2014년 F8 컨퍼런스에서 Flux 아키텍처를 공개하면서 한 가지 사례를 들었습니다 — **채팅 알림 카운터의 동기화 버그**.

상황은 이렇습니다. 페이스북 상단의 채팅 알림 뱃지(예: "3 unread messages")는 새 메시지가 도착하면 증가하고, 사용자가 메시지를 열어 읽으면 감소합니다. MVC 구조에서 이 흐름을 그려보면:

```
┌──────────────────────────────────────────────────────────┐
│                    Facebook MVC (이전)                    │
└──────────────────────────────────────────────────────────┘

         ┌────────────────┐
         │   ChatModel    │ ◄────── ThreadModel
         │ (unreadCount)  │           ▲
         └────────┬───────┘           │
                  │                   │
                  ▼                   │
         ┌────────────────┐   ┌──────┴───────┐
         │  ChatBadgeView │   │  ThreadView  │
         │   "3 unread"   │   │  (메시지 목록)│
         └────────────────┘   └──────────────┘
                  ▲                   │
                  │ 사용자 클릭         │ 메시지 읽음
                  └───────────────────┘
                       (어디서 갱신?)
```

문제는 다음과 같았습니다.

1. **새 메시지 도착** → `ThreadModel`이 갱신됨 → `ChatModel.unreadCount++`
2. 사용자가 **메시지를 열어서 읽음** → `ThreadView`가 read 처리 → `ChatModel.unreadCount--`
3. 그런데 `ChatModel`이 갱신되면 다시 `ThreadModel`의 unread flag를 동기화하려고 시도
4. `ThreadModel` 갱신 → 또 `ChatModel` 갱신 → ... **무한 루프 또는 race condition**

Model 간에 양방향 의존성이 생기면서, 어디서 어떤 갱신이 시작됐는지 추적할 수 없는 상태가 됐습니다. 디버깅할 때 "이 unread 카운터가 왜 9가 됐지?"라는 질문에 답할 수 있는 사람이 회사 안에 없었다고 합니다.

### 본질: 양방향 바인딩의 함정

당시 유행하던 Angular 1.x의 `ng-model="user.name"`처럼, View와 Model이 서로를 직접 갱신하는 양방향 바인딩은 사용 사례가 단순할 때는 편리합니다. 하지만 객체 그래프가 커지면:

```
A의 변화 → B 갱신 → C 갱신 → A 갱신 → B 갱신 → ...
```

이런 cascading update가 발생합니다. Angular는 이를 **dirty checking digest cycle**로 해결하려 했지만, 사이클 수가 폭발하면 성능이 무너졌습니다.

Facebook의 결론은 단순했습니다 — **데이터 흐름의 방향을 강제로 한 방향으로 고정하자**.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: View가 Model을 직접 변경하는 코드

```typescript
// ❌ 잘못된 패턴 1: View가 Model을 직접 수정
class ChatBadgeView {
  onMarkAsRead(threadId: string) {
    // View 안에서 Model의 내부 상태를 직접 mutate
    chatModel.unreadCount -= 1;
    threadModel.threads[threadId].unread = false;

    // 다른 View들에게 "갱신됐다"는 사실을 어떻게 전달?
    chatBadgeView.render();
    threadListView.render();
    notificationView.render(); // 누락 시 stale UI
  }
}
```

```typescript
// ❌ 잘못된 패턴 2: Model이 다른 Model을 변경
class ThreadModel {
  markAsRead(threadId: string) {
    this.threads[threadId].unread = false;

    // ThreadModel이 ChatModel을 직접 알고 있음 — 결합도 폭발
    chatModel.unreadCount -= 1;

    // ChatModel의 setter가 또 다른 모델을 건드리면? → 순환
  }
}
```

```typescript
// ❌ 잘못된 패턴 3: 양방향 바인딩
<input v-model="user.name" />
<DisplayName name={user.name} onChange={n => user.name = n} />
// user.name이 바뀌면 input이 갱신되고, input이 바뀌면 user.name이 바뀌고...
// 외부에서 user.name을 watcher로 감시하는 다른 컴포넌트가 또 user.name을 바꾸면?
```

이 패턴들의 공통 문제: **"누가 누구를 갱신하는가"라는 그래프가 그릴 수 없을 정도로 커진다.**

---

## ✨ 올바른 이해와 사용

### After: 단방향 흐름 강제

Flux는 다음과 같은 **엄격한 규칙**을 정합니다.

```
┌─────────┐    ┌────────────┐    ┌────────┐    ┌──────┐
│ Action  │───►│ Dispatcher │───►│ Store  │───►│ View │
└─────────┘    └────────────┘    └────────┘    └──────┘
     ▲                                              │
     │                                              │
     └──────────────────────────────────────────────┘
              사용자 인터랙션 (또 다른 Action)
```

- **View는 절대로 Store를 직접 mutate 하지 못한다.**
- **Store는 다른 Store를 직접 호출하지 못한다.**
- 모든 상태 변경은 **Action** 이라는 명시적 메시지를 통해서만 발생한다.
- Action은 **Dispatcher** 라는 단일 허브를 통과한다.

```typescript
// ✅ 올바른 패턴: View → Action → Dispatcher → Store
// 1. View는 Action만 발생시킨다
function ChatBadge() {
  const unreadCount = useStore(s => s.chat.unreadCount);

  const handleMarkAsRead = (threadId: string) => {
    // View는 의도(intent)만 표현. 어떻게 처리될지 모른다.
    dispatch({ type: 'THREAD_MARK_AS_READ', payload: { threadId } });
  };

  return <span>{unreadCount} unread</span>;
}

// 2. Store가 Action을 받아 자신의 상태를 갱신
class ChatStore {
  handleAction(action: Action) {
    switch (action.type) {
      case 'THREAD_MARK_AS_READ':
        this.unreadCount -= 1;
        this.emitChange();
        break;
    }
  }
}

class ThreadStore {
  handleAction(action: Action) {
    switch (action.type) {
      case 'THREAD_MARK_AS_READ':
        this.threads[action.payload.threadId].unread = false;
        this.emitChange();
        break;
    }
  }
}
```

핵심: **`THREAD_MARK_AS_READ` 라는 동일한 Action을 두 Store가 각자 독립적으로 처리**한다는 점. ChatStore가 ThreadStore를 호출하지 않습니다.

---

## 🔬 내부 동작 원리

### 1. Action — 의도(intent)의 직렬화

Action은 단순한 JavaScript 객체입니다.

```typescript
type Action =
  | { type: 'THREAD_MARK_AS_READ'; payload: { threadId: string } }
  | { type: 'MESSAGE_RECEIVED'; payload: { threadId: string; content: string } }
  | { type: 'CHAT_OPEN'; payload: { userId: string } };
```

왜 객체로 만드는가? — **직렬화 가능**해야 하기 때문입니다. 직렬화 가능하면:

- 네트워크로 전송 가능 (서버 사이드 렌더링)
- 로그로 기록 가능 (디버깅, 분석)
- replay 가능 (시간 여행 디버깅)
- 테스트 가능 (Action 배열로 시나리오 재현)

### 2. Dispatcher — 단일 진입점과 의존성 관리

원본 Flux의 Dispatcher는 모든 Store들이 등록(register)하는 **단일 허브**였습니다.

```typescript
// 원본 facebook/flux 패키지의 Dispatcher (단순화)
class Dispatcher<TAction> {
  private callbacks: Map<string, (action: TAction) => void> = new Map();
  private isPending: Map<string, boolean> = new Map();
  private isDispatching = false;

  register(callback: (action: TAction) => void): string {
    const id = `ID_${this.callbacks.size}`;
    this.callbacks.set(id, callback);
    return id;
  }

  dispatch(action: TAction): void {
    if (this.isDispatching) {
      throw new Error('Cannot dispatch in the middle of a dispatch');
      // ← 이 제약이 무한 루프를 막는다
    }

    this.isDispatching = true;
    try {
      for (const [id, callback] of this.callbacks) {
        this.isPending.set(id, true);
        callback(action);
      }
    } finally {
      this.isDispatching = false;
      this.isPending.clear();
    }
  }

  // Store 간 의존성을 명시적으로 선언
  waitFor(ids: string[]): void {
    for (const id of ids) {
      if (!this.isPending.get(id)) {
        const callback = this.callbacks.get(id);
        callback?.(this.currentAction);
      }
    }
  }
}
```

`waitFor()`는 흥미로운 API입니다. "ChatStore는 ThreadStore가 먼저 갱신된 다음에 자기 갱신을 해야 한다"라는 의존성을 표현합니다.

```typescript
class ChatStore {
  static dispatchToken = dispatcher.register(action => {
    if (action.type === 'THREAD_MARK_AS_READ') {
      // ThreadStore가 먼저 처리되기를 기다림
      dispatcher.waitFor([ThreadStore.dispatchToken]);

      // 이제 ThreadStore에서 unread count를 다시 계산
      this.unreadCount = ThreadStore.getThreads()
        .filter(t => t.unread).length;
    }
  });
}
```

### 3. Store — 도메인 상태와 변경 알림

Store는 다음 책임을 갖습니다.

- 도메인 데이터 보관 (예: ChatStore는 채팅 관련 데이터만)
- Dispatcher에 등록된 콜백으로 Action을 수신
- 상태 변경 후 `emitChange()` 호출
- View가 구독할 수 있도록 `addChangeListener()` 제공

```typescript
class Store extends EventEmitter {
  private CHANGE_EVENT = 'change';

  emitChange() {
    this.emit(this.CHANGE_EVENT);
  }

  addChangeListener(callback: () => void) {
    this.on(this.CHANGE_EVENT, callback);
  }

  removeChangeListener(callback: () => void) {
    this.off(this.CHANGE_EVENT, callback);
  }
}
```

원본 Flux에서 **Store는 여러 개**입니다 — ChatStore, ThreadStore, UserStore 등 도메인별로 나뉩니다.

### 4. View — 구독과 Action 발행

```typescript
function ChatBadgeView() {
  const [unreadCount, setUnreadCount] = useState(ChatStore.getUnreadCount());

  useEffect(() => {
    const onChange = () => setUnreadCount(ChatStore.getUnreadCount());
    ChatStore.addChangeListener(onChange);
    return () => ChatStore.removeChangeListener(onChange);
  }, []);

  return <span>{unreadCount} unread</span>;
}
```

### 원본 Flux와 Redux의 결정적 차이

| 항목 | 원본 Flux | Redux |
|---|---|---|
| Store 개수 | **여러 개** (도메인별) | **단 하나** |
| Dispatcher | 별도 객체, `waitFor` 제공 | Store 내부에 흡수 |
| Store 변경 방식 | 내부 mutation + `emitChange` | **불변 업데이트** (새 객체 반환) |
| Action 처리 | 메서드/switch | **순수 함수 reducer** |
| 미들웨어 | 없음 | 1급 시민 (`applyMiddleware`) |

Redux는 Flux의 "단방향 흐름" 철학을 유지하되, **단일 Store + 순수 함수 reducer**라는 제약을 추가해서 시간 여행 디버깅과 SSR을 가능하게 만들었습니다. 이 부분은 다음 문서에서 자세히 다룹니다.

---

## 💻 실전 실험

### 실험 1: Flux 스타일 미니 구현

직접 구현해보면서 "왜 단방향이 디버깅을 쉽게 하는가"를 느껴봅니다.

```typescript
// flux-mini.ts
type Action = { type: string; payload?: any };
type Callback = (action: Action) => void;

class MiniDispatcher {
  private callbacks: Callback[] = [];
  private isDispatching = false;

  register(cb: Callback) {
    this.callbacks.push(cb);
    return this.callbacks.length - 1;
  }

  dispatch(action: Action) {
    if (this.isDispatching) {
      throw new Error(
        `중첩 dispatch 감지: ${action.type} 처리 중 또 다른 dispatch가 호출됨`
      );
    }
    console.log(`[dispatch] ${action.type}`, action.payload);
    this.isDispatching = true;
    try {
      this.callbacks.forEach(cb => cb(action));
    } finally {
      this.isDispatching = false;
    }
  }
}

const dispatcher = new MiniDispatcher();

// ChatStore
const ChatStore = {
  unreadCount: 0,
  listeners: [] as (() => void)[],
  subscribe(cb: () => void) {
    this.listeners.push(cb);
    return () => {
      this.listeners = this.listeners.filter(l => l !== cb);
    };
  },
  _emit() {
    this.listeners.forEach(l => l());
  },
};

dispatcher.register(action => {
  switch (action.type) {
    case 'MESSAGE_RECEIVED':
      ChatStore.unreadCount += 1;
      ChatStore._emit();
      break;
    case 'THREAD_MARK_AS_READ':
      ChatStore.unreadCount = Math.max(0, ChatStore.unreadCount - 1);
      ChatStore._emit();
      break;
  }
});

// 사용
dispatcher.dispatch({ type: 'MESSAGE_RECEIVED', payload: { threadId: 't1' } });
console.log(ChatStore.unreadCount); // 1
dispatcher.dispatch({ type: 'THREAD_MARK_AS_READ', payload: { threadId: 't1' } });
console.log(ChatStore.unreadCount); // 0
```

이제 일부러 무한 루프를 만들어 봅시다.

```typescript
dispatcher.register(action => {
  if (action.type === 'MESSAGE_RECEIVED') {
    // ❌ 이게 흔한 실수 — 콜백 안에서 또 dispatch
    dispatcher.dispatch({ type: 'OTHER_ACTION' });
  }
});

dispatcher.dispatch({ type: 'MESSAGE_RECEIVED' });
// → Error: 중첩 dispatch 감지: OTHER_ACTION 처리 중 또 다른 dispatch가 호출됨
```

이 에러가 곧 **Flux의 핵심 안전장치**입니다. 갱신 도중에 다시 갱신을 트리거하는 것을 금지함으로써, "이 dispatch가 정확히 무엇을 바꿨는지"를 결정 가능하게 만듭니다.

### 실험 2: dispatch 로그 추적

```typescript
// devtools-like log
const dispatchLog: Action[] = [];

const originalDispatch = dispatcher.dispatch.bind(dispatcher);
dispatcher.dispatch = (action: Action) => {
  dispatchLog.push({ ...action, timestamp: Date.now() } as any);
  originalDispatch(action);
};

// 시나리오 실행 후
console.table(dispatchLog);
// type                  | payload         | timestamp
// MESSAGE_RECEIVED      | { threadId: t1 }| 1717000001
// MESSAGE_RECEIVED      | { threadId: t2 }| 1717000002
// THREAD_MARK_AS_READ   | { threadId: t1 }| 1717000003
```

**모든 상태 변경이 Action을 통과한다**는 보장이 있기 때문에, 이 로그만 보면 앱이 어떻게 그 상태에 도달했는지 완전히 재현할 수 있습니다.

---

## 📊 리렌더·번들 비교

| 시나리오 | MVC (양방향) | Flux (단방향) |
|---|---|---|
| 상태 변경 추적 | 어디서 시작됐는지 불명 | dispatch 로그로 완전 추적 |
| Store 간 순환 갱신 | 발생 가능 | `isDispatching` 가드로 차단 |
| 무한 루프 디버깅 시간 | 평균 수십 분 ~ 며칠 | 에러 즉시 발생 |
| Action 단위 replay | 불가능 | 가능 (시간 여행 기반) |
| 코드량 | 적음 (직관적) | 보일러플레이트 많음 |

**측정 예 (Facebook 내부 통계, 발표 자료 기준)**: MVC에서 unread counter 버그를 추적하는 데 평균 1~2일이 걸렸으나, Flux 도입 후에는 dispatch log만 보면 수 분 내에 원인 식별이 가능했다고 보고됐습니다.

---

## 🤔 트레이드오프

### ✅ 단방향 흐름의 장점

- **추적 가능성**: 모든 변경이 Action을 통과 → 로그/디버깅/replay
- **테스트 용이**: Action만 주면 결과 상태가 결정됨 (순수성)
- **확장성**: 새 Store 추가가 다른 Store에 영향을 주지 않음
- **무한 루프 방지**: dispatch 중첩이 명시적으로 차단됨

### ❌ 비용

- **보일러플레이트**: Action 타입, 콜백 등록, 콜백 분기 등 코드량 증가
- **간접성**: "버튼 클릭 → 화면 갱신"이 직접 함수 호출이 아니라 Action 통과
- **초기 학습 곡선**: MVC에 익숙한 개발자에게 낯섦
- **작은 앱에 과함**: TODO 같은 단순 앱에는 오버엔지니어링

---

## 📌 핵심 정리

```
Flux 4구성요소
─────────────────────────────────────────────────────
Action     : { type, payload } — 의도의 직렬화
Dispatcher : 단일 허브, isDispatching 가드로 중첩 차단
Store      : 도메인 상태 + emitChange (여러 개 가능)
View       : Store 구독 + Action 발행

핵심 규칙
─────────────────────────────────────────────────────
1. 상태 변경은 반드시 Action을 통과
2. dispatch 도중 다시 dispatch 금지
3. Store는 다른 Store를 직접 호출하지 않음
4. View는 Store를 직접 mutate 하지 않음

해결한 문제
─────────────────────────────────────────────────────
양방향 바인딩 → cascading update → 무한 루프
                          ↓
              단방향 강제 + dispatch 가드

Redux와의 차이
─────────────────────────────────────────────────────
Flux : 다중 Store, Dispatcher 별도, mutation 허용
Redux: 단일 Store, Dispatcher 흡수, 불변 + reducer
```

---

## 🤔 생각해볼 문제

**Q1.** Flux의 Dispatcher는 왜 `isDispatching` 플래그로 중첩 dispatch를 막을까? 만약 허용한다면 어떤 문제가 발생할까?

**Q2.** 원본 Flux는 Store가 여러 개인데, Redux는 왜 단일 Store로 바꿨을까? 단일 Store가 가능하게 만든 기능을 두 가지 이상 말해보자.

**Q3.** 양방향 바인딩(예: Angular `ng-model`, Vue `v-model`)은 모두 안티패턴일까? 어떤 상황에서는 단방향보다 적합할 수 있을까?

> 💡 **해설**
>
> **Q1.** 중첩 dispatch를 허용하면, Action A를 처리하는 도중에 Action B가 발생하고, B 처리 도중에 또 C가 발생하는 식으로 콜 스택이 쌓입니다. 이 상태에서 Store들의 상태는 "A의 절반만 적용된 상태"가 되어 일관성을 잃습니다. 또한 A를 처리하다가 다시 A를 발생시키면 무한 루프. 즉 *원자성(atomicity)* 이 깨집니다. Flux는 dispatch를 트랜잭션처럼 다루기 위해 중첩을 금지합니다.
>
> **Q2.** 단일 Store는 (1) **시간 여행 디버깅** — 전체 상태가 하나의 트리이므로 시점별 스냅샷을 비교/되돌리기 쉬움. (2) **SSR과 hydration** — 서버에서 상태를 직렬화 → 클라이언트에서 같은 트리로 복원이 단순. (3) **상태 영속화(persistence)** — `JSON.stringify(state)` 한 번이면 끝. (4) **DevTools 통합** — 단일 진입점이라 Action 로그/리플레이가 가능. 다중 Store에서는 Store 간 의존성 그래프(`waitFor`)와 직렬화 순서가 복잡해집니다.
>
> **Q3.** 양방향 바인딩이 항상 나쁘진 않습니다. **로컬 폼 입력**처럼 (a) 상태가 한 컴포넌트 안에서만 사용되고 (b) 다른 컴포넌트가 그 상태를 watch하지 않는 경우에는 양방향이 훨씬 간결합니다. 실제로 React도 `useState`와 controlled input의 조합은 사실상 양방향에 가깝습니다. 문제는 **전역 상태**에 양방향 바인딩을 적용할 때입니다 — 그때 cascading update가 발생합니다. 즉 "scope이 좁으면 양방향, 넓어지면 단방향"이 실용적 기준입니다.

---

<div align="center">

**[⬅️ 이전: prop drilling과 Context의 한계](../problem-definition/05-context-rerender-problem.md)** | **[🏠 홈으로](../README.md)** | **[다음: Redux 코어 ➡️](./02-redux-core.md)**

</div>
