# 낙관적 업데이트 — mutation 후 캐시 정합성

---

## 🎯 핵심 질문

1. 낙관적 업데이트(optimistic update)는 무엇이고, 왜 사용자 경험에 결정적인가?
2. `onMutate` → `onError` → `onSettled` 의 라이프사이클은 무엇을 보장하는가?
3. 실패 시 롤백은 어떻게 구현하는가? "이전 값"을 어디에 보관해야 하는가?
4. 진행 중인 mutation이 여러 개일 때 race condition은 어떻게 처리하는가?
5. mutation 성공 후 `invalidateQueries`와 `setQueryData` 중 무엇을 써야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "전송 → 응답 대기 → 화면 갱신" 의 체감 지연

좋아요 버튼을 눌렀다. 서버에 POST 요청이 가고, 200ms 후 응답이 오고, 그제서야 하트가 빨갛게 변한다. 이 200ms 동안 사용자는 "안 눌렸나?" 하고 다시 누른다. 두 번째 요청이 가서 좋아요가 토글되어 다시 회색이 된다. UX 재앙.

문제의 본질: **서버 응답을 기다리는 동안 UI가 정직하게 멈춰 있다**. 그러나 좋아요는 99% 성공할 일이고, 1%의 실패 가능성 때문에 100%의 케이스에서 지연을 강요할 필요가 없다.

### 해결의 아이디어: 일단 성공한 것처럼 보여주고, 실패하면 되돌린다

```
사용자 클릭
    │
    ▼
캐시에 즉시 반영 (하트 빨갛게)
    │
    ▼
서버에 요청 전송 (백그라운드)
    │
    ├─ 성공 → 캐시 유지 (또는 서버 응답으로 보정)
    │
    └─ 실패 → 캐시 롤백 (하트 회색으로) + 에러 표시
```

이것이 낙관적 업데이트. "낙관적"이라는 말은 "성공할 것이라고 가정한다" 는 뜻이다.

### 왜 라이브러리 지원이 필요한가

직접 짜면 다음을 다 처리해야 한다.

- 이전 값을 어딘가에 보관(롤백용).
- 같은 데이터에 진행 중인 다른 mutation이 있는지 확인(race).
- 실패 시 정확히 롤백.
- mutation 도중에 다른 곳에서 refetch가 일어나면 충돌 방지.
- 성공 시 서버가 돌려준 진짜 값으로 보정.

이걸 모든 mutation 핸들러마다 손으로 짜면 일관성을 잃는다. React Query의 `useMutation`은 이 라이프사이클을 표준화한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before 1: `setState` 후 fetch — 롤백 없음

```typescript
// ❌ 실패 시 화면이 거짓말 상태로 남음
function LikeButton({ postId }: { postId: string }) {
  const [liked, setLiked] = useState(false);

  const handleClick = async () => {
    setLiked(true); // 즉시 반영
    try {
      await api.likePost(postId);
    } catch {
      // 에러 토스트만 띄움 — 하트는 여전히 빨갛게
      toast.error('좋아요 실패');
    }
  };

  return <button onClick={handleClick}>{liked ? '❤️' : '🤍'}</button>;
}
```

서버에 좋아요가 안 들어갔는데 UI는 들어간 것처럼 보임. 새로고침하면 다시 회색으로 바뀜 → 사용자 혼란.

### Before 2: 이전 값을 클로저에 저장 — race condition

```typescript
// ❌ 빠르게 두 번 클릭하면 롤백이 꼬임
const handleClick = async () => {
  const previous = liked; // 클릭 시점의 값
  setLiked(!liked);
  try {
    await api.likePost(postId);
  } catch {
    setLiked(previous); // 직전 값으로 롤백 — 하지만 두 번째 클릭이 먼저 진행되었다면?
  }
};
```

두 번 빠르게 클릭하면 두 개의 핸들러가 각자 다른 `previous`를 본다 → 롤백 후 상태가 예측 불가능.

### Before 3: 낙관적 UI 후 invalidate를 잊음

```typescript
// ❌ 캐시 갱신은 했는데 서버 측 진실로 보정 안 함
function handleClick() {
  queryClient.setQueryData(['post', postId], (old) => ({
    ...old,
    liked: true,
    likeCount: old.likeCount + 1,
  }));
  api.likePost(postId);
  // invalidate 없음 → 서버의 진짜 likeCount(다른 사용자가 동시에 누른 결과)와 어긋날 수 있음
}
```

---

## ✨ 올바른 이해와 사용

### After: `useMutation`의 표준 패턴

```typescript
// ✨ 완전한 낙관적 업데이트 패턴
function LikeButton({ postId }: { postId: string }) {
  const queryClient = useQueryClient();
  const queryKey = ['post', postId];

  const mutation = useMutation({
    mutationFn: () => api.likePost(postId),

    // 1) 클릭 즉시 호출
    onMutate: async () => {
      // 진행 중인 refetch 취소 (race 방지)
      await queryClient.cancelQueries({ queryKey });

      // 현재 값 스냅샷 (롤백용)
      const previous = queryClient.getQueryData<Post>(queryKey);

      // 캐시 즉시 갱신
      queryClient.setQueryData<Post>(queryKey, (old) =>
        old ? { ...old, liked: true, likeCount: old.likeCount + 1 } : old,
      );

      // context 반환 — onError/onSettled에서 받음
      return { previous };
    },

    // 2) 실패 시 롤백
    onError: (_err, _vars, context) => {
      if (context?.previous) {
        queryClient.setQueryData(queryKey, context.previous);
      }
    },

    // 3) 성공/실패 모두 끝나면 — 서버 진실로 보정
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey });
    },
  });

  const liked = useQuery({ queryKey, queryFn: () => api.getPost(postId) }).data?.liked;

  return (
    <button onClick={() => mutation.mutate()} disabled={mutation.isPending}>
      {liked ? '❤️' : '🤍'}
    </button>
  );
}
```

### 핵심 흐름 5단계

1. **`cancelQueries`**: 현재 진행 중인 refetch가 있으면 취소. 안 그러면 그 refetch 결과가 우리의 낙관적 갱신을 덮어쓸 수 있음.
2. **`getQueryData`**: 현재 값을 `context`에 저장. 롤백 시 사용.
3. **`setQueryData`**: 캐시 즉시 갱신 → 화면 즉시 반영.
4. **`onError`**: 실패하면 `context.previous`로 롤백.
5. **`onSettled`**: 성공이든 실패든 마지막에 `invalidate` → 서버의 진실로 최종 보정.

### `onSuccess` vs `onSettled`

| 콜백 | 호출 시점 | 일반적 용도 |
| --- | --- | --- |
| `onMutate` | mutation 시작 직전 | 낙관적 갱신, 롤백용 스냅샷 |
| `onSuccess` | mutation 성공 | 성공 토스트, 라우팅 |
| `onError` | mutation 실패 | 롤백, 에러 토스트 |
| `onSettled` | 성공/실패 어느 쪽이든 끝났을 때 | invalidate, 정리 |

---

## 🔬 내부 동작 원리

### 1. `MutationObserver`의 라이프사이클

```typescript
// @tanstack/query-core/src/mutation.ts (단순화)
class Mutation<TData, TError, TVariables, TContext> {
  async execute(variables: TVariables): Promise<TData> {
    let context: TContext | undefined;

    try {
      context = await this.options.onMutate?.(variables);
      this.state = { ...this.state, status: 'pending', context };

      const data = await this.options.mutationFn(variables);

      await this.options.onSuccess?.(data, variables, context);
      this.state = { ...this.state, status: 'success', data };

      await this.options.onSettled?.(data, null, variables, context);
      return data;
    } catch (error) {
      await this.options.onError?.(error, variables, context);
      this.state = { ...this.state, status: 'error', error };

      await this.options.onSettled?.(undefined, error, variables, context);
      throw error;
    }
  }
}
```

`onMutate`가 반환한 값이 `context`가 되어 모든 콜백에 전달된다. 이게 롤백 데이터 전달의 핵심.

### 2. `cancelQueries`의 역할

```typescript
// QueryClient.cancelQueries (단순화)
async cancelQueries(filters: QueryFilters) {
  const queries = this.queryCache.findAll(filters);
  await Promise.all(
    queries.map((q) => q.cancel({ revert: false })),
  );
}

// Query.cancel
cancel({ revert }: { revert?: boolean } = {}): Promise<void> {
  const promise = this.retryer?.cancel({ revert });
  return promise ?? Promise.resolve();
}
```

진행 중인 fetch promise를 취소(abort)한다. 취소된 fetch는 그 시점 이후 상태를 변경하지 않는다 → 우리의 낙관적 갱신이 덮어씌워질 위험이 사라진다.

### 3. 동시 mutation 처리

```typescript
const mutation = useMutation({
  mutationFn: addTodo,
  // 동시 실행 정책
});

// 빠르게 3번 호출
mutation.mutate({ text: 'A' });
mutation.mutate({ text: 'B' });
mutation.mutate({ text: 'C' });
```

기본적으로 세 mutation은 **병렬**로 진행된다. 각각 자기 `context`를 가지므로 롤백은 독립적. 단, 같은 캐시를 건드리므로 `setQueryData`는 누적식으로 짜야 한다(아래 실험 2 참조).

---

## 💻 실전 실험

### 실험 1: 낙관적 업데이트 vs 비낙관적

```typescript
// A: 낙관적 (즉시 반영)
const optimistic = useMutation({
  mutationFn: api.likePost,
  onMutate: async () => {
    await queryClient.cancelQueries({ queryKey });
    const prev = queryClient.getQueryData(queryKey);
    queryClient.setQueryData(queryKey, (old) => ({ ...old, liked: true }));
    return { prev };
  },
  onError: (_e, _v, ctx) => queryClient.setQueryData(queryKey, ctx?.prev),
  onSettled: () => queryClient.invalidateQueries({ queryKey }),
});

// B: 비낙관적 (응답 대기)
const blocking = useMutation({
  mutationFn: api.likePost,
  onSuccess: () => queryClient.invalidateQueries({ queryKey }),
});
```

**관찰**: A는 클릭 즉시 하트가 빨갛게. B는 200ms 응답 대기 후에야 변함. 네트워크가 느릴수록 차이가 극명.

### 실험 2: race condition — 빠르게 여러 번 mutation

```typescript
const mutation = useMutation({
  mutationFn: (delta: number) => api.adjustCount(postId, delta),
  onMutate: async (delta) => {
    await queryClient.cancelQueries({ queryKey });
    const prev = queryClient.getQueryData<Post>(queryKey);
    // ✅ 누적식 업데이트 — 함수형 setter 사용
    queryClient.setQueryData<Post>(queryKey, (old) =>
      old ? { ...old, count: old.count + delta } : old,
    );
    return { prev };
  },
  onError: (_e, _v, ctx) => {
    // 단순 롤백은 위험 — 다른 진행 중 mutation을 무시함
    if (ctx?.prev) queryClient.setQueryData(queryKey, ctx.prev);
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey }),
});

// 빠르게 호출
mutation.mutate(+1);
mutation.mutate(+1);
mutation.mutate(-1);
```

**관찰**: 누적식 업데이트 덕에 화면에는 일시적으로 `+1`이 보임. 그러나 onError 롤백이 단순 `prev` 복원이라면, 한 mutation이 실패하면 다른 진행 중 mutation의 효과까지 사라질 수 있음. 더 견고하게 만들려면 `onSettled`에서 모든 mutation이 끝난 후 한 번만 invalidate 하도록 동기화 카운터를 두거나, mutationKey 별 큐잉(`scope: { id: 'count' }`)을 쓴다.

---

## 📊 사용자 경험 비교

| 시나리오 | 비낙관적 | 낙관적 |
| --- | --- | --- |
| 좋아요 클릭 (정상 네트워크) | 200ms 지연 후 반영 | 즉시 반영 |
| 좋아요 클릭 (느린 네트워크) | 2~3초 지연 후 반영 | 즉시 반영 |
| 좋아요 클릭 → 실패 | 처음부터 변화 없음 | 잠깐 반영 → 롤백 + 에러 토스트 |
| 좋아요 빠르게 2번 클릭 | 두 번째 클릭이 200ms 대기 | 두 번째 클릭이 즉시 반영 (토글 상태로) |
| 다른 사용자가 동시에 좋아요 | 응답에 반영되어 옴 | onSettled invalidate로 보정 |

---

## 🤔 트레이드오프

**낙관적 업데이트의 장점**
- 즉각적 피드백 → 체감 성능 압도적 향상.
- 더 자연스러운 인터랙션(모바일 앱 같은 반응성).

**단점**
- 코드 복잡도 증가(`onMutate` + `onError` + `onSettled` 보일러플레이트).
- 실패 시 사용자에게 "방금 한 게 안 됐다" 를 설명해야 함.
- 진행 중 mutation이 여러 개일 때 정합성 보장이 까다로움.

**언제 쓰지 말 것인가**
- 결정적 데이터(결제, 송금) — 사용자에게 거짓 성공을 보여줄 수 없다.
- 응답 결과를 다른 곳에 즉시 사용해야 할 때(예: 새 ID로 라우팅) — 서버 응답을 기다리는 게 자연스럽다.
- 실패 확률이 의미 있게 높은 작업.

**언제 꼭 써야 하는가**
- 좋아요, 즐겨찾기, 토글, 정렬 변경 같은 가벼운 인터랙션.
- 모바일/저속 네트워크 환경.

---

## 📌 핵심 정리

1. **낙관적 업데이트 = 캐시 즉시 갱신 + 백그라운드 mutation + 실패 시 롤백**.
2. **`onMutate` → `onError` → `onSettled`** 의 3단 라이프사이클이 표준 패턴.
3. **`cancelQueries`로 race 방지**, **`context.previous`로 롤백 데이터 전달**, **`onSettled`에서 invalidate로 진실 보정**.
4. **동시 mutation은 함수형 setter로 누적 처리** — `setQueryData((old) => ...)` 형태.
5. **결정적 데이터에는 쓰지 말 것** — 사용자 신뢰를 깨뜨릴 수 있음.

---

## 🤔 생각해볼 문제

**Q1.** `onMutate`에서 `cancelQueries`를 호출하지 않으면 어떤 시나리오에서 어떤 버그가 발생하는가?

**Q2.** `onSettled`의 `invalidateQueries` 대신 `onSuccess`에서 서버가 응답으로 돌려준 새 값을 `setQueryData`로 직접 박는 방식의 장단점은?

**Q3.** 빠르게 5번 좋아요 토글을 누른 경우, 서버에 5개의 요청이 가는 것이 맞는가, 아니면 마지막 상태만 한 번 보내는 게 맞는가? 어떻게 구현해야 하는가?

> 💡 **해설**
>
> **Q1.** mutation 시작 직전에 `staleTime` 만료로 백그라운드 refetch가 이미 시작되었다고 가정하자. 우리가 `setQueryData`로 캐시를 갱신해도, 그 직후 늦게 도착한 refetch 응답이 캐시를 **이전 서버 값**(우리 mutation 반영 안 된)으로 덮어쓸 수 있다 → 화면이 깜빡이며 옛날 값으로 돌아갔다가 `onSettled`의 invalidate로 다시 갱신되는 혼란. `cancelQueries`는 진행 중 refetch를 abort해서 이 race를 막는다.
>
> **Q2.** **장점**: 추가 HTTP 요청 없음(invalidate가 발동시킬 refetch가 사라짐). **단점**: 서버 응답에 우리가 직접 본 데이터만 포함되어 있는 경우, 같은 캐시 키 안의 다른 필드(예: `likeCount`는 다른 사용자의 좋아요까지 포함된 정확한 값)가 정확하지 않을 수 있다. 또한 다른 관련 쿼리(`['posts', 'list']` 같은 목록)는 invalidate를 거치지 않으면 진부한 채로 남는다. 일반적으로는 **개별 항목은 setQueryData로 보정 + 관련 목록은 invalidate** 의 조합이 안전.
>
> **Q3.** 의미적으로는 토글 결과만 중요하므로 마지막 상태 한 번이면 충분하다. 하지만 `useMutation`을 단순히 호출하면 5번 모두 요청이 간다. 디바운싱(debounce)으로 마지막 호출만 보내거나, 같은 mutationKey의 진행 중 mutation이 있으면 큐잉(`scope: { id: 'like-' + postId }` + 적절한 정책)으로 직렬화. 또는 좋아요는 멱등성(idempotent)이 있는 토글이므로 5번 다 보내도 서버가 정확히 처리할 수 있다면(`PUT /posts/{id}/like { value: true }`) 그냥 보내도 됨. 명령형보다 선언형 API 설계가 race를 줄인다.

---

<div align="center">

**[⬅️ 이전: 동기화](./03-background-sync-dedup.md)** | **[🏠 홈으로](../README.md)** | **[다음: 안티패턴 — 전역 상태에 서버 데이터 ➡️](./05-antipattern-server-in-global.md)**

</div>
