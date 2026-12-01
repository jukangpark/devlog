---
description: 아니 ajax 요청 취소 안하면 데이터 정합성을 장담 못한다니께요
cover: >-
  https://images.unsplash.com/photo-1568664190428-0817708dbc99?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHxsZXZlcnxlbnwwfHx8fDE3MjA1OTUwMjd8MA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Ajax 요청 취소와 자동완성

### 발단

Builder R3 에는 이미지, 영상, 프로젝트를 골라서 캔버스에 넣을 수 있는 **파인더** 라는 창이 있고, 왼쪽 사이드바에도 비슷한 에셋 목록이 있다. 둘 다 구조가 거의 같다. 위에는 메뉴 탭(이미지 / 영상 / 프로젝트)이 있고, 그 아래 검색창이 있고, 스크롤을 내리면 다음 페이지를 불러오는 무한 스크롤 목록이다.

기능 자체는 단순해 보였는데, 계속 마음에 걸리는 게 하나 있었다. **응답을 아직 받지 못한 요청은 어떻게 되는 거지?** 검색어를 바꾸거나, 메뉴 탭을 바꾸거나, 사이드바를 닫아도 이미 날아간 ajax 요청은 끝까지 살아 있다. 그리고 그 응답이 늦게 도착하면 지금 보고 있는 목록을 아무렇지 않게 덮어써 버린다.

이 글에서는 이 문제를 어떻게 풀었는지, 그리고 비슷하지만 다르게 접근했던 [DOMS](3d.md) 의 자동완성 이야기를 함께 다뤄보고자 한다.

### 응답은 내가 보낸 순서대로 오지 않는다

검색창에 `rack` 을 입력한다고 해보자. 글자를 칠 때마다 요청을 보낸다면 요청은 4개가 나간다.

```
요청 ① 'r'     ──────────────────────────▶ 응답 ① (결과가 많아서 느림)
요청 ② 'ra'    ────────────▶ 응답 ②
요청 ③ 'rac'   ──────────▶ 응답 ③
요청 ④ 'rack'  ────────▶ 응답 ④

화면에 마지막으로 그려지는 건? → 응답 ① ('r' 의 결과)
```

서버가 요청을 받은 순서대로 응답해 준다는 보장은 없다. `r` 은 검색 결과가 많아서 오래 걸리고, `rack` 은 금방 끝날 수 있다. 응답이 올 때마다 `setState` 를 하면 **가장 늦게 도착한 응답이 이긴다.** 사용자는 `rack` 을 쳤는데 화면에는 `r` 의 결과가 남아 있는 것이다. 이게 바로 race condition 이고, 부제에서 말한 "데이터 정합성을 장담 못한다"의 정체다.

우리 화면에는 여기에 두 가지가 더 얹혀 있었다.

* **무한 스크롤** : 2페이지를 받는 중에 검색어가 바뀌면, 이전 검색어의 2페이지가 새 검색어 목록 뒤에 붙을 수 있다.
* **메뉴 탭** : 이미지 목록을 받는 중에 영상 탭으로 바꾸면, 영상 목록 자리에 이미지가 들어올 수 있다.

### 그럼 어떻게 막지? 도구는 세 가지다

| 도구                     | 하는 일                                     | 이것만으로 부족한 이유                                                    |
| ---------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| 디바운스 (debounce)        | 입력이 멈출 때까지 기다렸다가 한 번만 요청한다               | 요청의 개수를 줄여 줄 뿐, 이미 보낸 요청의 순서는 못 막는다. 천천히 타이핑하면 요청은 여전히 여러 개 나간다 |
| 요청 취소 (cancel / abort) | 새 요청을 보낼 때 이전 요청을 취소한다                   | 취소된 요청은 에러로 떨어지므로 따로 처리해야 한다. 그리고 서버는 이미 일을 끝냈을 수도 있다           |
| 응답 시점 재확인              | 응답이 왔을 때 "지금도 이 응답이 필요한가"를 확인하고, 아니면 버린다 | 화면은 지켜 주지만 네트워크와 서버 자원은 그대로 쓴다                                  |

결국 하나만 쓰는 게 아니라 섞어서 써야 한다. 디바운스로 요청 수를 줄이고, 그래도 나간 요청 중에 필요 없어진 건 취소한다.

### 파인더에서 이전 요청 취소하기 (2024.05)

당시 프로젝트는 axios 를 쓰고 있었고([JWT 글](jwt.md)에서 다룬 인터셉터도 이 axios 인스턴스 위에 있다), axios 의 `CancelToken` 으로 요청 취소를 구현했다. 아래 코드는 실제 코드를 글에 맞게 줄인 것이다.

먼저 API 함수가 취소 토큰을 받을 수 있게 했다.

```typescript
const getAssets = async (assetsTypes, page, size, name, cancelToken) => {
  const { data } = await api.post(
    '/api/builder/finder-resource/search',
    { /* 검색 조건, 페이지 정보 */ },
    { cancelToken } // 세 번째 인자(config)에 취소 토큰을 넘긴다
  );
  return data;
};
```

그리고 목록을 불러올 때마다 새 취소 토큰을 만들어 상태에 담아 둔다. 그래야 나중에 "이전 요청"을 찾아서 취소할 수 있다.

```typescript
const loadMoreAssetList = (selectedMenu, searchKeyword, nextPage = 0) => {
  // 페이지가 바뀌거나 검색어가 바뀔 때마다 새 취소 토큰을 만든다
  const source = axios.CancelToken.source();
  setCancelTokenSource(source);

  (async () => {
    try {
      setIsLoading(true);
      const data = await getAssets([selectedMenu], nextPage, pageSize, searchKeyword, source.token);
      setResourceList(nextPage === 0 ? data.content : [...resourceList, ...data.content]);
      setIsLast(data.last);
    } catch (error) {
      if (axios.isCancel(error)) {
        // [중요] 취소된 요청은 에러가 아니다. 여기서 setIsLast(true) 를 하면 안 된다
        console.log('Request was canceled:', error.message);
      } else {
        setIsLast(true);
      }
    } finally {
      setIsLoading(false);
    }
  })();
};
```

취소하는 시점은 세 군데다.

1. **파인더에서 메뉴 탭을 바꿀 때**
2. **사이드바 목록에서 새 요청을 보낼 때**
3. **사이드바 목록이 언마운트될 때**

```typescript
// 파인더: 메뉴 탭이 바뀌면, 응답을 아직 못 받은 이전 요청을 취소한다
useEffect(() => {
  if (cancelTokenSource) {
    cancelTokenSource.cancel('이전 요청 취소');
  }
}, [selectedMenu]);

// 사이드바 목록: 새 토큰이 생기거나 컴포넌트가 사라지면 이전 요청을 취소한다
useEffect(() => {
  return () => {
    if (cancelTokenSource) {
      cancelTokenSource.cancel();
    }
  };
}, [cancelTokenSource]);
```

두 번째 effect 는 클린업 함수를 이용한 것이다. `cancelTokenSource` 가 바뀔 때마다 React 는 이전 effect 의 클린업을 먼저 실행하기 때문에, **새 요청을 보내는 순간 이전 요청이 취소되고** 컴포넌트가 사라질 때도 마지막 요청이 취소된다. 여기서 의존성 배열에 `cancelTokenSource` 를 넣지 않으면, 클린업 안에서는 항상 처음 렌더링 때의 값(`null`)만 보인다. 클로저가 그 값을 붙잡고 있기 때문이다. 당시 코드 주석에도 이 이유와 함께 "상태로 관리하는 게 맘에 안 들면 useRef 로 바꿔도 된다"고 남겨 뒀었다.

{% hint style="warning" %}
**가장 조심해야 했던 부분은 catch 였다.** 취소된 요청도 catch 로 떨어진다. 기존 코드는 에러가 나면 "더 불러올 게 없다"고 보고 `setIsLast(true)` 를 했는데, 이걸 그대로 두면 탭을 빠르게 바꾸는 순간 무한 스크롤이 그냥 멈춰 버린다. 그래서 `axios.isCancel(error)` 로 취소와 진짜 에러를 나눴고, 코드에 \[중요] 주석까지 남겨 두었다.
{% endhint %}

### 한 달 뒤, 디바운스를 다시 손보다 (2024.06)

요청 취소를 넣고 나서 검색 쪽을 다시 들여다봤다. 원래 디바운스(100ms)는 공용 검색 컴포넌트 안에 들어 있었고, 검색 컴포넌트가 자기만의 입력값 상태를 따로 들고 있었다. **검색어가 두 군데(검색 컴포넌트, 파인더)에 있다 보니** 메뉴를 바꾸거나 검색어를 비울 때 둘이 어긋나는 버그가 있었다.

그래서 이렇게 바꿨다.

1. **검색 컴포넌트는 상태를 갖지 않게** 했다. 검색어는 파인더가 들고, 검색 컴포넌트는 받은 값을 보여 주기만 한다.
2. **디바운스를 요청하는 쪽으로 옮겼다.** 입력값은 바로바로 바뀌고, 서버 요청만 200ms 디바운스를 건다.
3. 검색어에 **특수문자가 들어오면 지웠다.** 서버 검색 조건이 `name LIKE 검색어` 형태라서, 특수문자가 그대로 들어가면 검색 조건이 꼬일 수 있어서다.
4. 검색어가 바뀌면 effect 가 0페이지를 요청하는데, 무한 스크롤도 같은 순간에 0페이지를 부르는 **중복 호출**이 있어서 막았다.

```typescript
// 디바운스는 한 번만 만들어야 한다. 렌더링마다 새로 만들면 타이머가 매번 초기화돼서 의미가 없다
const debouncedGetAssetList = useCallback(
  debounce((selectedMenu, page, size, keyword) => {
    getAssetList(selectedMenu, page, size, keyword);
  }, 200),
  []
);

useEffect(() => {
  if (searchKeyword !== '') {
    debouncedGetAssetList(selectedMenu, 0, pageSize, searchKeyword);
    setIsLast(false);
    setPage(0);
  } else {
    cleanUp();
  }
}, [searchKeyword]);
```

```typescript
<InfiniteScroll
  loadMore={() => {
    // 검색어가 있고 page 가 0 이면 위의 effect 가 이미 요청하므로 중복 호출을 막는다
    if (searchKeyword !== '' && page === 0) return;
    loadMoreAssetList(selectedMenu, searchKeyword, page);
  }}
/>
```

이제 흐름은 이렇게 된다.

```
타이핑 → (200ms 동안 입력이 없으면) 요청 → 새 취소 토큰 생성
                                            ↓
                              이전 요청이 아직 안 끝났으면 취소
메뉴 탭 변경 / 사이드바 닫힘 → 진행 중인 요청 취소
```

디바운스가 요청의 **개수**를 줄이고, 취소가 그래도 나간 요청 중 **필요 없어진 것**을 정리한다. 둘은 역할이 다르다.

이후에 팀원들이 같은 패턴을 대시보드 버전 목록, 컴포넌트 설정의 이미지 선택(무한 스크롤) 같은 화면에도 넣었다. 결국 빌더에서 검색 + 무한 스크롤이 있는 화면 여섯 곳에 같은 방식이 들어갔다.

### DOMS 자동완성은 다르게 접근했다

비슷한 시기(2024.10)에 [DOMS](3d.md) 에서도 랙 / 장비 검색에 자동완성을 붙였다. 자동완성 API 연동은 팀원이 했고, 나는 그 위에서 두 가지를 더했다.

* **선택된 그룹이 없으면 자동완성을 비활성화**했다. DOMS 의 랙 / 장비는 그룹(전산실) 단위로 나뉘기 때문에, 그룹 없이 자동완성을 띄우면 의미 없는 후보가 나온다.
* **검색 조건을 URL 에 담았다.** 컬럼과 검색어(`rackSearchKeyword`, `equipmentSearchKeyword` 등)를 쿼리스트링으로 들고 있게 해서, 검색 결과 화면을 링크로 그대로 공유할 수 있게 했다.

흥미로운 건 여기서는 **글자를 칠 때마다 요청을 보내지 않았다**는 점이다. 자동완성 후보는 사용자가 검색할 컬럼(랙 이름, 자산번호 등)이나 그룹을 바꿀 때 한 번 받아 두고, 타이핑은 그 후보 안에서 고르는 방식이었다. 처음부터 요청 수 자체가 적게 설계된 것이다.

```typescript
useEffect(() => {
  (async () => {
    if (!selectedColumnId) return;
    const autoCompleteData = await getAutoComplete(selectedColumnId, groupId, parentId);
    setAutoCompleteOptions(autoCompleteData.data.map((value) => ({ value })));
  })();
}, [selectedColumnId, selectedGroupId, parentId]);
```

그런데 이 코드에는 **취소도, 응답 재확인도 없다.** 사용자가 그룹이나 컬럼을 빠르게 연달아 바꾸면, 앞서 보낸 요청의 응답이 늦게 도착해서 지금 고른 그룹의 후보를 덮어쓸 수 있다. 파인더에서 막았던 것과 똑같은 문제다. 실제로 나중에 이 화면을 다른 프로젝트로 옮기면서 정리한 문서에도 "랙을 빠르게 연속 클릭하면 이전 응답이 늦게 도착해 덮어쓸 위험이 있다. AbortController 도입 여부는 미정"이라고 남아 있다.

지금이라면 최소한 이렇게라도 막았을 것이다.

```typescript
useEffect(() => {
  let ignore = false; // 이 effect 가 아직 유효한지

  (async () => {
    if (!selectedColumnId) return;
    const autoCompleteData = await getAutoComplete(selectedColumnId, groupId, parentId);
    if (ignore) return; // 그사이 그룹이나 컬럼이 바뀌었으면 늦게 온 응답은 버린다
    setAutoCompleteOptions(autoCompleteData.data.map((value) => ({ value })));
  })();

  return () => {
    ignore = true;
  };
}, [selectedColumnId, selectedGroupId, parentId]);
```

요청을 취소하지는 못하지만, 화면은 지킬 수 있다. 앞의 표에서 말한 "응답 시점 재확인"이다.

### 지금 다시 만든다면

**1. `CancelToken` 대신 `AbortController`**

axios 의 `CancelToken` 은 v0.22.0 부터 deprecated 다. 지금은 브라우저 표준인 `AbortController` 를 쓰고 `signal` 을 넘기면 된다. fetch 에서도 똑같이 쓸 수 있어서 라이브러리를 바꿔도 코드가 그대로다.

```typescript
const controller = new AbortController();

api.get('/api/search', { params: { keyword }, signal: controller.signal });

controller.abort(); // 취소
```

취소 여부는 `axios.isCancel(error)` 로 그대로 확인할 수 있다.

**2. 취소 핸들은 상태가 아니라 `useRef` 로**

취소 토큰은 화면에 그릴 값이 아니다. 상태에 넣으면 바뀔 때마다 리렌더링이 일어나고, 클로저 때문에 옛날 값을 보는 문제도 생긴다. `useRef` 에 담으면 둘 다 사라진다. 이걸 훅으로 묶으면 이런 모양이 된다.

```typescript
const useLatestRequest = () => {
  const controllerRef = useRef<AbortController | null>(null);

  useEffect(() => () => controllerRef.current?.abort(), []); // 언마운트 시 취소

  return useCallback(async (request: (signal: AbortSignal) => Promise<any>) => {
    controllerRef.current?.abort(); // 이전 요청 취소
    const controller = new AbortController();
    controllerRef.current = controller;
    return request(controller.signal);
  }, []);
};

// 사용하는 쪽
const runLatest = useLatestRequest();
const search = useMemo(
  () => debounce((keyword) => runLatest((signal) => getAssets({ keyword, signal })), 200),
  [runLatest]
);
```

화면마다 취소 토큰 상태와 effect 를 복붙하던 걸 훅 하나로 끝낼 수 있다. 당시 여섯 화면에 같은 코드가 퍼진 걸 생각하면 이렇게 했어야 했다.

**3. 아예 라이브러리에 맡기기**

TanStack Query(React Query) 를 쓰면 `queryFn` 에 `signal` 이 들어오고, 쿼리 키(검색어 등)가 바뀌어서 이전 쿼리가 더 이상 필요 없어지면 알아서 취소해 준다. 응답 순서 문제도 쿼리 키 단위로 캐시가 나뉘니까 신경 쓸 일이 줄어든다.

```typescript
const { data } = useQuery({
  queryKey: ['assets', menu, keyword],
  queryFn: ({ signal }) => getAssets({ menu, keyword, signal }),
});
```

**4. 주의할 점: 취소는 "응답을 안 받겠다"일 뿐이다**

클라이언트에서 요청을 취소해도 서버는 이미 요청을 받아서 처리했을 수 있다. 취소는 되돌리기(rollback)가 아니다. 그래서 검색, 목록 조회 같은 **GET 요청에만** 마음 놓고 쓸 수 있다. 저장이나 삭제 같은 요청을 취소한다고 서버에서 그 작업이 없던 일이 되지는 않는다.

### 정리

* 응답은 보낸 순서대로 오지 않는다. 마지막에 도착한 응답이 화면을 덮어쓴다.
* 디바운스는 요청의 **개수**를, 취소는 필요 없어진 요청의 **결과**를 다룬다. 둘은 서로를 대신하지 못한다.
* 취소된 요청은 catch 로 떨어진다. 진짜 에러와 꼭 나눠서 처리해야 한다.
* 요청 자체를 줄이는 설계(DOMS 처럼 후보를 미리 받아 두기)도 좋은 답이다. 다만 그래도 응답 순서 문제는 남는다.

돌아보면 파인더에서는 이 문제를 막아 놓고도, 몇 달 뒤 DOMS 자동완성에서는 같은 문제를 놓쳤다. 이제는 목록이나 검색 화면을 만들 때 **"이 요청, 응답이 늦게 오면 어떻게 되지?"** 를 먼저 물어보려고 한다. 결국 데이터 정합성은 서버만의 문제가 아니라 프론트에서도 지켜야 하는 거였다.

### 참고 자료

* [axios — Cancellation](https://axios-http.com/docs/cancellation)
* [MDN — AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
* [React — Synchronizing with Effects (Fetching data)](https://react.dev/learn/synchronizing-with-effects#fetching-data)
* [TanStack Query — Query Cancellation](https://tanstack.com/query/latest/docs/framework/react/guides/query-cancellation)
* [JWT 토큰을 활용한 프론트엔드 인증 및 재발행 시스템 구현](jwt.md)
