---
description: Yorkie 내부 구조로 CRDT를 이해하고, 노코드 대시보드 빌더에 실시간 공동 편집을 붙이며 겪은 일을 정리한다
cover: >-
  https://images.unsplash.com/photo-1543946602-a0fce8117697?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw2fHxuZXR3b3JrfGVufDB8fHx8MTcyMDg0MTcxMHww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# CRDT 란 무엇인가?

회사에서 만든 노코드 대시보드 빌더(Builder R3)에는 여러 사람이 한 캔버스를 동시에 편집하는 기능이 있었다. 2023년부터 2026년까지 이 기능을 오픈소스 CRDT 문서 저장소인 [Yorkie](https://yorkie.dev)로 만들었고, 클라이언트 연동은 거의 내가 맡았다.

이 글은 세 부분으로 나뉜다.

1. **CRDT 개념**: 동시 편집에서 무엇이 깨지고, CRDT는 그걸 어떻게 푸는가
2. **Yorkie 내부**: 공식 문서 [CRDT Concepts](https://yorkie.dev/docs/internals/crdt-concepts)와 SDK 소스로 본 구조
3. **실무**: 대시보드 빌더에 실제로 붙이면서 겪은 시행착오와 한계

***

## 1부. CRDT 개념

### 둘이 동시에 고치면 무엇이 깨지나

A와 B가 같은 대시보드를 열어 두었다고 하자.

* A는 사각형 `rect-1`을 오른쪽으로 옮기고, B는 같은 사각형의 색을 바꾼다.
* 두 변경은 네트워크를 타고 **서로 다른 순서로** 도착한다.
* 아무 장치 없이 "받은 상태로 덮어쓰기"를 하면 나중에 도착한 쪽이 먼저 온 쪽을 지운다. A 화면에서는 색이, B 화면에서는 위치가 사라지고 두 화면은 영영 달라진다.

그래서 동시 편집에는 두 가지 성질이 필요하다.

1. **수렴(convergence)**: 같은 변경을 모두 받기만 하면, 받은 순서와 상관없이 모두 같은 상태가 된다.
2. **의도 보존**: 서로 다른 것을 고쳤다면(위치와 색) 둘 다 살아남는다.

### 해결 방법 세 가지

| 방식                                            | 아이디어                                       | 예                      |
| --------------------------------------------- | ------------------------------------------ | ---------------------- |
| **잠금(Lock)**                                  | 한 번에 한 명만 편집한다                             | 문서 체크아웃, 편집 잠금         |
| **OT** (Operational Transformation)           | 서버가 연산 순서를 정하고, 뒤에 온 연산을 앞 연산에 맞게 **변환**한다 | Google Docs            |
| **CRDT** (Conflict-free Replicated Data Type) | 자료구조 자체를 **어떤 순서로 합쳐도 같은 결과가 나오게** 설계한다    | Yjs, Automerge, Yorkie |

### CRDT 와 OT 비교

둘 다 "동시에 일어난 편집을 하나로 합친다"는 목표는 같다. 차이는 **누가 충돌을 푸느냐**에 있다.

|          | OT                                    | CRDT                                                   |
| -------- | ------------------------------------- | ------------------------------------------------------ |
| 충돌을 푸는 곳 | 변환 함수 (보통 중앙 서버가 순서를 정함)              | 자료구조 자체 (각 복제본이 스스로 합침)                                |
| 핵심 아이디어  | "B의 연산은 A의 연산이 먼저 적용됐다고 보고 위치를 고쳐 적용" | "모든 원소에 전역에서 유일하고 순서가 있는 id를 붙여, 위치를 인덱스가 아니라 id로 가리킴" |
| 중앙 서버    | 사실상 필요                                | 수렴 자체에는 필요 없음 (영속화·전달용 서버는 둘 수 있음)                     |
| 오프라인 편집  | 어렵다                                   | 자연스럽다. 나중에 합치면 된다                                      |
| 구현 난이도   | 연산 종류가 늘수록 변환 규칙이 조합으로 늘어난다           | 자료구조 설계는 어렵지만, 라이브러리를 쓰면 앱 쪽은 단순하다                     |
| 비용       | 연산 로그                                 | 원소마다 붙는 메타데이터, 삭제 흔적(tombstone)                        |

우리가 다룰 데이터는 텍스트가 아니라 캔버스 레이어를 담은 **JSON 트리**였다. OT로 가려면 트리 연산의 변환 규칙을 직접 만들어야 해서 부담이 컸다. Yorkie는 JSON 문서용 CRDT를 기본으로 주고 서버까지 한 세트라서 바로 붙일 수 있었다.

### CRDT는 왜 수렴하는가

두 복제본을 합치는 함수 `merge`가 아래 세 성질을 만족하면, 변경이 **어떤 순서로, 몇 번 도착하든** 결과가 같다.

* **교환법칙**: `merge(a, b) = merge(b, a)` → 도착 순서가 상관없다
* **결합법칙**: `merge(merge(a, b), c) = merge(a, merge(b, c))` → 묶는 방식이 상관없다
* **멱등성**: `merge(a, a) = a` → 같은 변경이 두 번 와도 괜찮다

CRDT는 크게 두 계열이다.

* **State-based (CvRDT)**: 상태 전체를 보내고 위 성질을 가진 merge로 합친다. 단순하지만 보내는 데이터가 크다.
* **Operation-based (CmRDT)**: 연산만 보낸다. 대신 연산끼리 교환 가능해야 하고 전달이 보장돼야 한다. **Yorkie는 연산 기반**이다.

### "누가 나중인가"를 정하는 논리 시계

기기마다 시계가 조금씩 달라서 실제 시각으로는 순서를 정할 수 없다. 그래서 **Lamport 시계**를 쓴다.

* 모든 클라이언트는 정수 `lamport`를 가진다. 로컬 연산을 할 때마다 1씩 올린다.
* 다른 클라이언트의 변경을 받으면 내 값을 `max(내 값, 받은 값)`보다 크게 맞춘다.
* 값이 같으면 클라이언트 고유 id(actorID)로 순서를 정한다. 이렇게 하면 모든 연산 사이에 **하나의 전체 순서**가 생긴다.

***

## 2부. Yorkie 내부 들여다보기

### 구성 요소

Yorkie는 **Client**, **Document**, **Server** 세 가지로 이루어진다.

* **Client**: 서버와 통신하는 단위다. `activate()`하면 서버에 등록되고 actorID를 받는다.
* **Document**: 협업의 단위이자 CRDT 자료구조다. **key가 같으면 같은 방**이다. `client.attach(doc)`으로 참여한다.
* **Server**: 클라이언트의 변경을 받아 DB에 저장하고, 같은 문서를 구독한 다른 클라이언트에게 전달한다.
* 여기에 **Project**가 있어서, 서버 하나에서 여러 서비스를 따로 운영할 수 있다(apiKey로 구분).

```
 Client "A" (Go)                 Cloud or Self-Hosted Server     MemDB or MongoDB
┌───────────────────┐           ┌────────────────────────┐      ┌───────────┐
│  Document "D-1"   │◄─Changes─►│  Project "p-1"         │      │ Changes   │
│  { a: 1, b: {} }  │           │ ┌───────────────────┐  │◄────►│ Snapshots │
└───────────────────┘           │ │  Document "D-1"   │  │      └───────────┘
 Client "B" (JS)                │ │  { a: 2, b: {} }  │  │
┌───────────────────┐           │ │                   │  │
│  Document "D-1"   │◄─Changes─►│ │  Document "D-2"   │  │
│  { a: 2, b: {} }  │           │ │  { a: 3, b: {} }  │  │
└───────────────────┘           │ └───────────────────┘  │
 Dashboard or CLI               │                        │
┌───────────────────┐           └────────────────────────┘
│  Query "Q-1"      │                 ▲
│  P-1.find({a:2})  ├─────── Query────┘
└───────────────────┘
```

(그림 출처: [Yorkie 공식 문서](https://yorkie.dev/docs))

각 클라이언트는 문서의 복제본을 들고 있고, 오프라인에서도 독립적으로 편집할 수 있다. 연결되면 Yorkie가 주고받을 변경을 골라 동기화하고, 동시에 편집한 부분은 자동으로 합쳐서 모든 복제본을 같은 상태로 만든다.

### 3층 구조

Yorkie의 자료구조는 세 층으로 쌓여 있다. 앱은 맨 위 층만 쓰고, 충돌 해결은 아래 층이 맡는다.

**① JSON-like 층**: 앱이 직접 쓰는 타입

| 타입        | 설명                                | 아래에서 받치는 CRDT |
| --------- | --------------------------------- | ------------- |
| Primitive | string, number, boolean, null     | 없음 (불변 값)     |
| Object    | 키-값                               | RHT           |
| Array     | 순서 있는 목록                          | RGATreeList   |
| Text      | 스타일이 있는 텍스트 (Quill, CodeMirror 등) | RGATreeSplit  |
| Counter   | 동시에 더하고 빼는 수                      | CRDT Counter  |
| Tree      | 블록 기반 에디터용 트리 (ProseMirror 등)     | CRDTTree      |

**② CRDT 층**: 동시 편집 충돌을 푸는 내부 구조

* **RHT** (Replicated Hash Table): 같은 키에 동시에 쓰면 Lamport 값이 큰 쪽이 이긴다.
* **RGATreeList**: RGA에 인덱스 트리를 붙여 "n번째 원소" 접근을 빠르게 만든 것
* **RGATreeSplit**: 글자를 한 글자씩이 아니라 **블록 단위**로 저장하는 RGA. 텍스트 편집에 맞게 최적화했다.
* **CRDTTree**: 트리 구조를 동시에 편집하기 위한 CRDT

**③ Common 층**: 일반 자료구조

* **SplayTree**: 자주 접근한 노드를 루트로 끌어올리는 이진 탐색 트리. 사용자는 보통 방금 편집한 근처를 또 편집하므로 RGATreeSplit의 인덱스로 쓴다.
* **TreeList**, **LLRBTree**: 인덱스 접근과 정렬된 키 조회를 O(log N)으로 처리한다.

### TimeTicket: 모든 원소에 붙는 id

1부의 Lamport 시계를 Yorkie에서는 **TimeTicket**이라는 형태로 쓴다.

```
TimeTicket = (lamport, actorID, delimiter)
```

* `lamport`: 만들어질 때의 Lamport 값
* `actorID`: 만든 클라이언트
* `delimiter`: 한 연산에서 원소를 여러 개 만들 때 구분하는 번호

TimeTicket은 전역에서 유일하고 전체 순서가 있다. **모든 CRDT 원소와 연산에 하나씩 붙고**, "누가 나중인가"를 정할 때 이 값을 비교한다.

### 자료형별 충돌 규칙

| 타입      | 전략                          | 예                                                                   |
| ------- | --------------------------- | ------------------------------------------------------------------- |
| Object  | 키 단위 Last-Writer-Wins (RHT) | 둘이 동시에 `root.title`을 바꾸면 TimeTicket이 큰 쪽이 이긴다. **다른 키를 바꾸면 둘 다 산다** |
| Array   | 위치 기반 삽입 (RGA)              | 같은 인덱스에 동시에 넣으면 둘 다 들어가고, 순서는 모두에게 같게 정해진다                          |
| Text    | 글자 단위 병합 (RGATreeSplit)     | 같은 자리에 동시에 친 글자가 둘 다 남는다                                            |
| Tree    | 노드 단위 병합 (CRDTTree)         | 같은 부모에 동시에 자식을 넣으면 둘 다 들어간다                                         |
| Counter | 덧셈 병합                       | 동시에 +1, +1 → +2                                                     |

공식 문서의 결론은 이렇다. `document.update()` 안에서 고치기만 하면 **앱에서 충돌 처리 코드를 따로 쓸 필요가 없다.**

### RGA: 인덱스가 아니라 "누구 뒤에"로 위치를 정한다

배열과 텍스트는 RGA(Replicated Growable Array)로 동작한다. 핵심은 삽입이 **항상 뒤에 넣기**(`insertAfter`)라는 점이다.

* "3번째 자리에 넣어라"가 아니라 "TimeTicket이 X인 원소 **뒤에** 넣어라"로 기록한다.
* 그 사이에 다른 사람이 앞에 원소를 넣어서 인덱스가 밀려도, 기준 원소는 그대로라 의도가 보존된다.
* 같은 원소 뒤에 둘이 동시에 넣으면 TimeTicket을 비교해 순서를 정한다. 모든 복제본이 같은 규칙을 쓰므로 결과도 같다.

### 삭제는 지우지 않고 표시만 한다 (Tombstone)

CRDT에서 삭제는 원소를 바로 지우지 않고 **삭제 표시**(tombstone)만 붙인다. 이유는 두 가지다.

1. 늦게 도착한 "그 원소 **뒤에** 넣어라" 같은 연산이 기준점을 잃지 않게 하려고
2. 모든 복제본이 같은 연산을 같은 대상에 적용해야 수렴하므로

대신 표시만 한 원소는 메모리와 저장 공간을 계속 쓴다. 그래서 **가비지 컬렉션**(GC)이 필요하다.

### GC: 언제 진짜로 지워도 되나

"이 삭제를 **모든 클라이언트가 봤다**"는 게 확인되면 지워도 된다. 최신 Yorkie는 이를 version vector로 판단한다.

1. 서버는 동기화(PushPull)할 때마다 각 클라이언트의 version vector를 기록한다.
2. 활성 클라이언트들의 최솟값 `minVersionVector`를 계산한다.
3. 삭제 표시는 `minVersionVector[삭제한 actor] >= 삭제 시점의 lamport`이면 지워도 된다.
4. 서버가 응답에 `minVersionVector`를 실어 보내면, 클라이언트가 자기 복제본에서 지운다.

여기서 실무에서 챙길 점이 하나 나온다. **탭을 닫은 클라이언트가 문서에서 제대로 빠지지 않으면, 그 클라이언트의 version vector가 최솟값을 붙잡아 GC가 멈춘다.** 우리가 페이지를 떠날 때 반드시 `detach`를 호출한 이유다(3부).

{% hint style="info" %}
GC 기준은 버전에 따라 달랐다. 우리가 쓰던 0.4.x 무렵에는 클라이언트별 최소 동기화 지점을 기준으로 했고, 이후 Lamport와 version vector를 섞은 방식(Lamport Synced Version Vector)으로 바뀌었다. 위 설명은 최신 공식 문서 기준이다.
{% endhint %}

### 실시간 협업 에디터가 동작하는 과정: `doc.update()` 한 번의 여정

평범한 JS 대입처럼 보이는 아래 코드가 다른 사람 화면에 도착하기까지 무슨 일이 일어나는지 yorkie-js-sdk 소스를 따라가 보자.

```ts
doc.update((root) => {
  root.nodeTree["rect-1"].data.attrs.x = 120;
});
```

1. **사본 위에서 작업한다.** 문서의 사본(clone)을 만들고, 이번 변경을 담을 그릇(`ChangeContext`)을 연다.
2. **root는 Proxy다.** `createJSON()`이 `ObjectProxy`를 돌려주고, Proxy의 `set` 트랩이 대입을 가로채 `setInternal()`을 부른다.
3. **연산을 기록한다.** `setInternal()`은 새 TimeTicket을 발급하고 `SetOperation`을 context에 쌓는다.
   * 값이 원시값이면 연산 **1개**
   * 값이 **객체면 하위 필드를 모두 재귀적으로 set한다 → 필드 수만큼 연산이 생긴다** (3부의 성능 문제가 여기서 나온다)
   * `delete`는 `RemoveOperation`이 된다
4. **로컬에 적용한다.** 콜백이 끝나면 연산 묶음(Change)을 실제 root에 적용하고, 아직 보내지 않은 변경 목록에 쌓은 뒤 `local-change` 이벤트를 낸다.
5. **서버로 보낸다(push-pull).** 동기화 루프가 보내지 않은 Change들을 서버에 보낸다. 서버는 Change마다 `server_seq`를 매겨 저장하고, 이 클라이언트가 아직 못 받은 다른 사람의 Change를 응답으로 돌려준다.
6. **다른 사람에게 알린다(watch).** 같은 문서에 붙어 있는 클라이언트들은 watch 스트림을 열어 두고 있다. 서버가 "문서가 바뀌었다"고 알리면 그 클라이언트가 push-pull로 새 Change를 받아 간다.
7. **받는 쪽에서 적용한다.** 받은 연산을 자기 root에 적용하고 `remote-change` 이벤트를 낸다. 이벤트에는 연산마다 `type`, `path`(예: `$.nodeTree.rect-1.data.attrs`), `key`가 담겨 있다.

연산 로그만 계속 쌓이면 문서를 처음 열 때 처음부터 다 재생해야 해서 느려진다. 그래서 서버는 일정 개수마다 **스냅샷**을 찍고, 받을 변경이 많은 클라이언트에게는 연산 대신 스냅샷을 보낸다. 결국 **연산 하나하나가 작고 적어야** 실시간 반응도, 문서 여는 속도도 좋아진다.

### Presence: 문서에 남지 않는 정보

커서 위치, 선택한 레이어, 사용자 이름과 색은 문서에 저장할 필요가 없다. Yorkie는 이런 정보를 **presence**로 따로 다룬다.

```ts
doc.update((root, presence) => presence.set({ point: [x, y] }));
doc.getPresences();          // 방에 있는 모든 사람의 presence
doc.subscribe("presence", …) // 변경 구독
```

***

## 3부. 실무: 노코드 대시보드 빌더에 붙여 보기

{% hint style="info" %}
아래 코드는 실제 코드를 글에 맞게 줄인 것이다.
{% endhint %}

### 전체 구조

```
┌──────────────────────── 빌더 UI (React + Konva) ────────────────────────┐
│  캔버스 조작                                                              │
│     │                                                                    │
│     ▼                                                                    │
│  액션 핸들러 (handleMove, handleCreate …)                                  │
│     ├─ doc.update(root => 바뀐 필드만)  ──────────────┐                    │
│     ├─ 같은 노드를 문서에서 다시 읽어 Recoil 갱신         │                    │
│     └─ undo/redo 커맨드 push                          │                    │
│                                                      ▼                    │
│  doc.subscribe("remote-change") ──► 바뀐 레이어만 Recoil 갱신               │
│  doc.subscribe("presence")      ──► 커서 · 선택 영역 · 접속자 아바타          │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │ push-pull + watch
                               ▼
                      Yorkie Server ── MongoDB
```

### 1. 연결 수명주기

빌더 페이지에 들어오면 클라이언트를 만들고, **URL의 프로젝트 id를 문서 key로** 써서 붙는다. 프로젝트 하나가 방 하나다.

```ts
const client = new yorkie.Client(baseUrl, { apiKey });
const doc = new yorkie.Document(projectId);

await client.activate();
await client.attach(doc, { initialPresence, isRealtimeSync: true });

// 빈 문서면 스키마를 만든다. 이미 있으면 아무것도 안 하므로 여러 번 불려도 안전하다
doc.update((root) => {
  if (!root.nodeTree) root.nodeTree = {};
  if (!root.globalVariables) root.globalVariables = [];
}, "create dashboard data schema if not exists");

doc.subscribe((e) => {
  if (e.type === "remote-change") applyRemoteChanges(e.value.operations);
});
doc.subscribe("presence", () => setPeers(doc.getPresences()));
```

여기에 몇 가지를 더 챙겼다.

* **연결에 실패하면 3초마다 다시 시도**한다.
* 언마운트하거나 탭을 닫을 때(`beforeunload`) **반드시 `detach`와 `deactivate`를 호출**한다. 그래야 다른 사람 화면에서 내 커서가 바로 사라지고, 앞에서 본 GC 기준점도 붙잡지 않는다.
* `stillAlive` 플래그를 둬서, 언마운트한 뒤에 늦게 끝난 setup이 상태를 덮어쓰지 않게 막았다.
* `client`와 `doc`은 모듈에서 export해서 **모든 액션 핸들러가 같은 창구로 쓰게** 했다. 이 결정은 나중에 Yorkie를 걷어낼 때 큰 도움이 됐다(마지막 절).

### 2. 데이터 모델: 레이어 트리를 배열이 아니라 객체로

앱(Recoil)에서 레이어 트리는 **배열**이다. 렌더 순서가 있기 때문이다. 하지만 Yorkie 문서에는 **`{ [layerId]: node }` 객체**로 저장했다.

* **Object는 키 단위로 충돌을 푼다.** A가 `rect-1.x`를, B가 `rect-1.fill`을 바꾸면 경로가 달라 둘 다 산다.
* 배열(RGA)에 넣으면 레이어를 옮기거나 바꿀 때마다 "삭제 + 삽입"이 되고, 원소 안의 객체까지 통째로 다시 쓰여 **연산 수가 크게 늘어난다.**
* `root.nodeTree[id]`로 바로 접근할 수 있고, 원격 연산의 `path`에서 레이어 id를 뽑기도 쉽다.

### 3. 가장 큰 시행착오: 통째로 덮어쓰기 → 바뀐 필드만

**1차: Recoil의 레이어 트리 전체를 throttle로 문서에 덮어쓰기**

처음에는 상태가 바뀔 때마다 트리 전체를 문서에 넣었다. 가장 쉬운 방법이었다.

```js
doc.update((root) => {
  root.nodeTree = { ...convertedNodeTree }; // 매번 트리 통째로
});
```

2부 3번에서 봤듯이 **객체를 대입하면 하위 필드가 전부 연산이 된다.** 레이어 하나를 옮겨도 레이어 천 개분의 연산이 로그에 쌓였다. 레이어 1,428개짜리 문서는 처음 여는 데(attach, 로그 재생) **2.35초**가 걸렸고, 심하면 타임아웃이 났다.

**2차: deep-diff로 차이만 적용**

이전 트리와 새 트리를 비교해서 차이만 적용했다. 연산 수는 줄었지만 업데이트할 때마다 **천 개짜리 트리 전체를 비교**하는 비용이 들었다. 그리고 "사용자가 무엇을 하려던 건지"라는 정보가 사라져서, undo 단위를 만들 수 없었다.

**3차: 사용자 행위마다 핸들러를 두고, 바뀐 원시값만 쓴다**

deep-diff를 걷어내고 이동, 생성, 복사, 삭제, 그룹, 잠금, 텍스트, 데이터소스 설정 같은 **사용자 행위마다 전용 핸들러**를 만들었다. 핸들러는 무엇이 바뀌는지 정확히 알기 때문에 바뀐 값만 쓴다.

```ts
const handleMove = (ids: string[], { x, y }) => {
  doc.update((root) => {
    const snapshot = {};
    ids.forEach((id) => {
      const node = root.nodeTree[id];
      if (node.lock) return;
      snapshot[id] = { x: node.data.attrs.x, y: node.data.attrs.y }; // undo 용
      node.data.attrs.x += x; // 원시값 set → 연산 1개
      node.data.attrs.y += y; // 원시값 set → 연산 1개
    });

    syncNodesFromDocToRecoil(ids);                  // 내 화면도 문서에서 읽어 갱신
    history.push(MoveCommand(snapshot, ids));       // undo/redo
  });
};
```

결과는 같은 1,428개 문서 기준 **2.35초 → 623ms**로, 약 3.8배 빨라졌다. 실시간 반응도 눈에 띄게 좋아졌다.

덤도 있었다. 핸들러가 "의도 단위"가 되면서 **undo/redo 커맨드를 같은 자리에서 만들 수 있게** 됐다. 협업 중에 "내 작업만 되돌리기"를 어떻게 풀었는지는 [서로의 행위를 존중해주는 실시간 undo / redo](undo-redo.md)에서 따로 다룬다.

비용이 큰 입력은 **확정하는 시점에만** 문서에 썼다. 데이터 필터 함수 코드는 타이핑할 때가 아니라 적용 버튼을 누를 때 쓰고, 드래그는 끝났을 때 x, y만 쓴다.

{% hint style="success" %}
CRDT 라이브러리를 쓴다고 끝이 아니었다. 라이브러리가 **무엇을 연산으로 기록하는지** 알아야 했다. Yorkie는 Proxy로 대입을 가로채므로, "무엇이 바뀌었는지 아는 곳"에서 원시값만 바꾸는 게 핵심이었다.
{% endhint %}

### 4. 받는 쪽: 바뀐 레이어만 다시 그린다

`remote-change` 이벤트의 연산 `path`를 파싱해서 **삭제된 레이어, 새로 생긴 레이어, 바뀐 레이어**를 골라냈다.

```ts
const applyRemoteChanges = (ops) => {
  const removed = ops.filter((op) => op.type === "remove" && op.path === "$.nodeTree").map((op) => op.key);
  const created = ops.filter((op) => op.path === "$.nodeTree").map((op) => op.key);
  const updated = [...new Set(
    ops.map((op) => op.path.match(/nodeTree\.([a-zA-Z0-9-]+)/)?.[1]).filter(Boolean)
  )];

  const latest = toNodeArray(doc.getRoot().toJS().nodeTree);

  setProject((prev) => ({
    ...prev,
    nodeTree: [
      ...prev.nodeTree
        .filter((n) => !removed.includes(n.id))
        .map((n) => (updated.includes(n.id) ? { ...n, ...find(latest, n.id) } : n)), // 안 바뀐 노드는 참조 그대로
      ...latest.filter((n) => created.includes(n.id)),
    ],
  }));
};
```

핵심은 **안 바뀐 노드의 객체 참조를 그대로 두는 것**이다. 캔버스는 레이어마다 Recoil `selectorFamily`로 구독하고 있어서, 참조가 같은 레이어는 다시 렌더링되지 않는다. 레이어가 천 개를 넘어도 다른 사람이 하나를 옮기면 그 하나만 다시 그린다.

그리고 **내 변경도 같은 길로 화면에 들어오게** 했다. 핸들러는 문서를 고친 뒤 그 노드를 문서에서 다시 읽어 Recoil에 넣는다. 내 변경과 남의 변경이 같은 경로를 타니, 두 화면이 어긋날 틈이 줄었다.

### 5. Presence: 커서와 "누가 무엇을 잡고 있나"

* 접속하면 presence를 `{ username, color, selectedNodeIds: [], point: [0, 0] }`로 정한다. 색은 접속할 때 랜덤으로 뽑는다.
* **마우스 포인터**와 **선택한 레이어**는 각각 `presence.set()`으로 보내고, **60ms throttle**을 걸었다.
* 그리는 쪽에서는
  * 나를 뺀 사람들의 커서를 캔버스 줌 배율에 맞춰 그리고,
  * 다른 사람이 선택한 레이어(그룹이면 자식까지)의 외곽선을 계산해서 그 사람 색으로 테두리와 이름표를 그리고,
  * 접속한 사람들의 아바타를 상단에 띄웠다.

효과는 생각보다 컸다. 다른 사람이 잡고 있는 레이어가 보이니 **같은 걸 동시에 건드리는 일 자체가 줄었다.** 아래에서 말할 LWW의 한계를 UX로 줄인 셈이다.

### 6. 실제로 동시에 고치면 어떻게 되나

| 상황                                   | 결과                                                  |
| ------------------------------------ | --------------------------------------------------- |
| A는 `rect-1.x`, B는 `rect-1.fill`을 변경  | 키가 달라 **둘 다 반영된다**                                  |
| A와 B가 같은 `rect-1.x`를 동시에 변경          | 같은 키라 **TimeTicket이 큰 쪽이 이긴다(LWW)**. 모두 같은 값으로 수렴한다 |
| A는 `rect-1` 삭제, B는 동시에 `rect-1.x` 변경 | 삭제된 객체 안의 변경은 되살아나지 않는다. **양쪽 다 사라진다**              |
| A와 B가 각각 새 레이어 생성                    | 키(uuid)가 달라 **둘 다 추가된다**                            |
| A가 잠깐 끊겼다가 재접속                       | 쌓아 둔 로컬 변경을 보내고, 같은 규칙으로 합쳐진다                       |

### 7. 한계와 배운 점

1. **이동은 덧셈이 아니라 덮어쓰기다.** `x += dx`는 "내가 아는 x에 dx를 더한 값을 set"이다. 둘이 같은 레이어를 동시에 끌면 LWW로 한 사람의 이동만 남는다. 정확히 하려면 Counter처럼 더하는 타입으로 모델링해야 하지만 좌표에는 과하다고 봤고, presence로 충돌 자체를 줄이는 쪽을 택했다.
2. **원자성의 단위는 `doc.update()` 한 번이다.** 그룹 만들기처럼 여러 노드를 바꾸는 액션은 반드시 한 update 안에서 해야 한다. 나눠 쓰면 다른 사람에게 중간 상태가 보인다.
3. **진실이 두 곳(Recoil, Yorkie 문서)에 있었다.** 흐름을 한 방향으로 만들었지만, 어떤 핸들러가 문서를 거치지 않고 Recoil만 고치면 어긋났다. 실제로 전역 변수와 프로젝트 제목이 다른 사람에게 실시간으로 반영되지 않는 결함이 나왔다. 다시 만든다면 **문서를 단 하나의 진실로 두고 그 위에 selector를 얹겠다.**
4. **undo/redo는 CRDT가 해 주지 않는다.** 협업 중 "내 것만 되돌리기"는 커맨드 패턴으로 직접 구현했다.
5. **운영 부담이 있다.** Yorkie 서버와 전용 MongoDB를 따로 띄워야 하고, **SDK와 서버의 버전을 맞춰야** 한다. 서버를 `latest`로 띄웠다가 SDK 0.5.0과 맞지 않아 서버 버전을 0.5.x로 고정한 적도 있다. 스냅샷과 로그 정리 옵션도 튜닝해야 했다.

### 그리고, Yorkie를 걷어낸 이야기

2026년에 빌더를 고객사 폐쇄망에 단독으로 설치하는 제품으로 바꾸면서 Yorkie를 걷어냈다. 서버와 전용 DB를 운영하는 부담이 컸고, 실제 현장에서는 한 프로젝트를 한 사람이 편집하는 경우가 대부분이었기 때문이다.

이때 1절에서 말한 "모든 핸들러가 같은 `doc` 창구로 쓴다"는 구조가 빛을 봤다. **`doc.update()` 인터페이스를 흉내 낸 로컬 문서 계층**을 만들어 그 자리에 끼우고, 저장은 REST 자동저장과 편집 잠금으로 바꿨다. 그래서 수십 개의 핸들러와 undo/redo 코드를 거의 고치지 않고 교체할 수 있었다. 이 이야기는 다음 글에서 자세히 정리하려 한다.

CRDT를 쓰면서 가장 크게 배운 건 두 가지다. **동시 편집이 정말 필요한지부터 따져야 한다는 것**, 그리고 **라이브러리 내부를 알아야 제대로 쓸 수 있다는 것**이다.

***

## 참고 자료

* [Yorkie Docs — CRDT Concepts](https://yorkie.dev/docs/internals/crdt-concepts)
* [Yorkie 설계 문서 (data-structure, garbage-collection, version-vector, retention)](https://github.com/yorkie-team/yorkie/tree/main/design)
* [yorkie-js-sdk](https://github.com/yorkie-team/yorkie-js-sdk)
* [Yorkie Getting Started](https://yorkie.dev/docs/getting-started)
