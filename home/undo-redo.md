---
description: 아니 피그마에서 구현해놓은걸 우리가 할 수 있을까요? 어떻게 접근해야될까요.. 3주동안의 여정
cover: >-
  https://images.unsplash.com/photo-1533749047139-189de3cf06d3?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHxjbG9ja3xlbnwwfHx8fDE3MjA1OTQwNzh8MA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# 서로의 행위를 존중해주는 실시간 undo / redo

### 뒤로가기 / 앞으로가기 기능의 제작 계기

기존의 Builder R2 에는 뒤로가기 / 앞으로가기 기능이 존재하지 않았기 때문에 우리는 Builder R3 에서 뒤로 가기 / 앞으로 가기를 구현하고 싶었는데, 문제는 동시성이었다. 우리는 **동시 협업툴**을 제작하고 있었기 때문에 피그마와 동일한 UX 로 뒤로 가기 / 앞으로가기를 구현해내야만 했다. **어떻게 해야 다른 유저의 행위를 존중해주면서 나의 행위를 뒤로 돌리고 앞으로 가지?** 우리는 3주동안 코드 작성을 한줄도 못한채 어떤 구조와 방향성을 가져가야할지 고민했다. 그 여정(삽질)에 대해 다루고자 한다. [Builder R3](https://jkng-96.gitbook.io/devlog/home/undefined) 에 대해서는 여기를 참조하길 바란다. 설명의 편의성을 위해 뒤로 가기 앞으로가기를 이제 Undo, Redo 로 부르겠다.

실시간 동시 편집 자체를 어떻게 만들었는지는 [CRDT 란 무엇인가?](crdt.md)에 정리해 두었다. 이 글은 그 위에서 undo / redo 를 어떻게 얹었는지에 대한 이야기다.

{% hint style="info" %}
설계와 첫 분석은 프론트엔드 팀이 함께 했고, 나는 실제 커맨드 대부분과 "다른 사용자의 행위를 존중하는" 예외 처리를 맡았다. 아래 코드는 실제 코드를 글에 맞게 줄인 것이다.
{% endhint %}

### Undo and Redo 란?

1. Undo : 사용자의 작업을 무효화하고 이전 상태로 되돌리는 것
2. Redo : 이미 되돌린 작업을 다시 수행하는 것

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption><p>Undo and Redo</p></figcaption></figure>

### Undo & Redo 를 구현하는 방법에 대한 고민

Undo & Redo 를 구현하는 방법은 다양하다. 우선 State 를 저장하는 방법이다. 전체 State 를 저장하여 해당 상태로 되돌리는 방법이 존재한다. 만약 우리가 동시성을 고려하지 않았다면 이 방향성대로 쉽게 구현하였을 것이다.

<figure><img src="../.gitbook/assets/image (37).png" alt=""><figcaption><p>전체 State 를 저장하고 해당 상태로 되돌리는 방법</p></figcaption></figure>

또 다른 방법으로는 `Delta-State 저장`이 있다. State 의 변경 사항만 저장하는 것이다.

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption><p>Delta-State 저장, State 의 변경 사항만 저장한다.</p></figcaption></figure>

Action 을 저장하는 방법도 있다. 역연산 (invert operation) 을 통해 구현하는 방법이다.

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption><p>역연산을 통해 구현하는 방법</p></figcaption></figure>

마지막으로 하이브리드 방법이다. 특정 시점의 스냅샷 존재, 외에는 action 을 저장한다. 가장 가까운 시점의 snapshot 을 찾고 이후의 action 을 재수행한다.

<figure><img src="../.gitbook/assets/image (40).png" alt=""><figcaption><p>하이브리드 방법</p></figcaption></figure>

**결론부터 말하면 우리는 Action 저장에 스냅샷을 섞은 방식을 골랐다.** 사용자 행위 하나를 커맨드 하나로 저장하되, 되돌릴 때 역연산을 하지 않고 **그 행위가 건드린 속성의 스냅샷**으로 되돌린다. 그리고 되돌리는 순간의 최신 값을 다시 스냅샷으로 찍어 둔다. 왜 이렇게 됐는지는 아래 세 번의 시행착오에서 설명한다.

### Undo & Redo 구현시 사용하는 자료구조

어떤 자료구조를 선택하는 것이, 우리의 프로젝트에서 가장 효율적으로 구현해낼 수 있을지 고민하였다.

<figure><img src="../.gitbook/assets/image (41).png" alt=""><figcaption><p>undo redo 구현시 사용할 수 있는 다양한 자료구조</p></figcaption></figure>

각 자료구조의 특징은 아래와 같다.

1. **Undo stack, Redo stack**: 실행한 커맨드는 undo 스택에, 되돌린 커맨드는 redo 스택에 쌓는다. 가장 단순하다.
2. **History stack with pointer**: 배열 하나와 현재 위치를 가리키는 포인터로 관리한다. 히스토리 목록 UI를 보여 주기 좋다.
3. **Doubly linked list**: 앞뒤 이동이 자유롭고 중간 삽입·삭제가 싸다. 히스토리 분기 같은 고급 기능에 맞는다.

우리는 **1번, 스택 두 개**를 골랐다. 히스토리 목록 화면은 필요 없었고, 협업에서 어려운 건 자료구조가 아니라 "되돌릴 때 무엇을 쓰느냐"였기 때문이다. 구조는 단순할수록 예외 처리에 집중할 수 있었다.

### 실시간 협업 툴의 뒤로가기 / 앞으로가기 분석

혼자 쓰는 편집기라면 undo 는 자연스럽다. 하지만 여러 사람이 같은 문서를 바꾸는 상황에서 undo 를 잘못 만들면 **다른 사람이 한 작업까지 지워 버린다.** 피그마와 구글 슬라이드를 두 브라우저에 띄워 놓고 직접 실험해 보고, Liveblocks 의 [How to build undo/redo in a multiplayer environment](https://liveblocks.io/blog/how-to-build-undo-redo-in-a-multiplayer-environment)를 참고해서 두 가지 케이스로 정리했다.

**case 1. 내 undo 가 남의 작업을 지우면 안 된다**

1. A 가 원을 삭제한다.
2. B 가 사각형을 보라색으로 바꾼다.
3. A 가 undo 한다.

→ 원은 돌아와야 하고, **B 가 바꾼 보라색도 그대로 남아야 한다.** "A 가 원을 지우기 전 상태 전체"로 되돌리면 B 의 보라색이 사라진다.

**case 2. 남이 지운 것을 내 undo 가 되살리면 안 된다**

1. A 가 사각형을 노란색으로 바꾼다.
2. B 가 그 사각형을 삭제한다.
3. A 가 undo 한다.

→ 피그마와 구글 슬라이드 모두 **사각형은 삭제된 상태로 남는다.** A 의 undo 는 "색 바꾸기"를 되돌리는 것이지, B 의 삭제를 되돌릴 권리는 없다. B 의 행위를 존중하는 것이다.

그래서 원칙을 하나로 정했다.

{% hint style="success" %}
**history 스택은 클라이언트마다 따로 갖는다. 내 undo 는 내가 한 행위만 되돌리고, 다른 사람의 행위는 존중한다.**
{% endhint %}

### 어떻게 다른 사용자의 행위를 존중해주면서 뒤로 가기 / 앞으로 가기 할 수 있을지에 대한 고민

원칙은 정했지만 구현은 세 번 만에 맞췄다. 아래 실험은 모두 같은 시나리오다. **왼쪽 사용자가 사각형을 옆으로 옮기고, 오른쪽 사용자가 같은 사각형을 아래로 옮긴 뒤 새 사각형을 하나 만든다. 그다음 왼쪽 사용자가 undo 한다.**

#### 1차 시도: 상태 전체를 history 에 저장

가장 먼저 떠오른 방법이다. 프로젝트 상태가 바뀔 때마다 통째로 past / present / future 에 쌓았다.

```javascript
useEffect(() => {
  if (history.present !== project) {
    setHistory((current) => ({
      past: [...current.past, current.present],
      present: project,
      future: [],
    }));
  }
}, [project]);
```

<figure><img src="../.gitbook/assets/builder-case1.gif" alt="1차 시도 결과"><figcaption><p>1차 시도: 왼쪽 사용자가 undo 하면 오른쪽 사용자가 만든 보라색 사각형까지 사라진다</p></figcaption></figure>

**결과: 실패.** 왼쪽 사용자가 undo 하면 주황색 사각형은 원래 자리로 돌아가지만, **오른쪽 사용자가 만든 보라색 사각형까지 사라진다.** 클라이언트별로 history 를 가졌지만 "상태 전체"를 저장했기 때문에, 그 상태에는 남의 작업도 섞여 있었다. case 1 을 그대로 위반한 것이다.

#### 2차 시도: 커맨드 패턴 + 역연산

상태 전체가 아니라 **행위**를 저장하기로 했다. 커맨드 패턴으로 행위마다 `execute` / `undo` / `redo` 를 정의하고, undo 는 역연산으로 만들었다. 이동이라면 `x += dx` 의 반대인 `x -= dx` 다.

```javascript
class MoveCommand extends Command {
  execute() {
    doc.update((root) => {
      this.ids.forEach((id) => {
        root.nodeTree[id].data.attrs.x += this.x;
        root.nodeTree[id].data.attrs.y += this.y;
      });
    });
  }

  undo() {
    // 역연산: 움직인 변화량만큼 반대로
    doc.update((root) => {
      this.ids.forEach((id) => {
        root.nodeTree[id].data.attrs.x -= this.x;
        root.nodeTree[id].data.attrs.y -= this.y;
      });
    });
  }

  redo() {
    this.execute();
  }
}
```

<figure><img src="../.gitbook/assets/builder-case2.gif" alt="2차 시도 결과"><figcaption><p>2차 시도: 파란 사각형은 남지만, 초록 사각형이 원래 자리로 돌아가지 않는다</p></figcaption></figure>

**결과: 절반 성공.** 오른쪽 사용자가 만든 파란 사각형은 이제 사라지지 않는다. 하지만 초록 사각형이 **원래 자리로 돌아가지 않는다.** 오른쪽 사용자가 아래로 옮긴 위치에서, 왼쪽 사용자의 변화량만큼만 빠졌기 때문이다. 역연산은 "그사이 아무도 안 건드렸다"는 가정에서만 맞다.

#### 3차 시도: 커맨드 패턴 + 실행 시점 스냅샷

역연산 대신 **바꾸기 직전의 값을 스냅샷으로 저장**하고, undo 할 때는 그 값으로 되돌린다. 여기서 핵심은 하나 더 있다. **되돌리기 직전에, 지금 문서에 있는 최신 값을 새 스냅샷으로 먼저 찍는다.** 그 값이 redo 할 때 돌아갈 상태가 된다.

```javascript
const MoveCommand = (snapshot, ids) => ({
  undo() {
    const newSnapshot = {};
    doc.update((root) => {
      ids.forEach((id) => {
        const attrs = root.nodeTree[id].data.attrs;
        newSnapshot[id] = { x: attrs.x, y: attrs.y }; // ① 지금 최신 값을 먼저 찍고
        attrs.x = snapshot[id].x;                      // ② 저장해 둔 값으로 되돌린다
        attrs.y = snapshot[id].y;
      });
    });
    snapshot = newSnapshot;                            // ③ redo 때 돌아갈 상태
  },
  redo() {
    this.undo(); // undo 와 redo 가 같은 연산: 지금 값과 저장한 값을 맞바꾼다
  },
});
```

<figure><img src="../.gitbook/assets/builder-case3.gif" alt="3차 시도 결과"><figcaption><p>3차 시도: 분홍 사각형은 그대로 남고, 갈색 사각형은 왼쪽 사용자 기준으로 돌아간다</p></figcaption></figure>

<figure><img src="../.gitbook/assets/figma-case.gif" alt="피그마에서 같은 시나리오"><figcaption><p>같은 시나리오를 피그마에서 실행한 결과</p></figcaption></figure>

**결과: 성공.** 분홍 사각형은 그대로 남고, 갈색 사각형은 왼쪽 사용자의 기준으로 돌아간다. 같은 시나리오를 피그마에서 돌려 보니 결과가 똑같았다.

왜 "되돌리기 직전의 최신 값"을 찍어야 할까? 우리 빌더는 Yorkie(CRDT)로 동시 편집을 하고 있었고, Yorkie 문서는 모든 클라이언트의 변경을 반영하므로 **undo 를 실행하는 순간의 문서가 항상 최신 합의 상태**다. 그 값을 찍어 두어야 그사이 다른 사람이 한 작업도 redo 에 반영된다. 결국 undo 와 redo 는 "지금 값과 저장해 둔 값을 맞바꾸기"라는 하나의 대칭 연산이 됐다.

| 시도 | 저장하는 것           | 되돌리는 법         | 결과                      |
| -- | ---------------- | -------------- | ----------------------- |
| 1차 | 상태 전체            | 저장한 상태로 덮어쓰기   | ❌ 남의 작업까지 지워짐           |
| 2차 | 행위 + 변화량         | 역연산            | ❌ 남이 그사이 바꿨으면 엉뚱한 곳으로 감 |
| 3차 | 행위 + 건드린 속성의 스냅샷 | 최신 값과 스냅샷 맞바꾸기 | ✅ 피그마와 같은 동작            |

### 활용한 디자인 패턴

**커맨드 패턴**이 뼈대다. 요청(사용자 행위)을 객체로 감싸서, 실행한 기록을 쌓고 되돌릴 수 있게 하는 패턴이다.

| 역할       | 우리 코드                                                         |
| -------- | ------------------------------------------------------------- |
| Command  | `MoveCommand`, `DeleteCommand` 등. `undo()` / `redo()` 를 가진 객체 |
| Invoker  | `useUndoRedo` 훅. 스택에서 꺼내 실행하고 반대쪽 스택에 넣는다                     |
| Receiver | Yorkie 문서(`doc`). 실제로 값이 바뀌는 곳                                |
| Client   | 액션 핸들러(`handleMove` 등). 행위를 실행하고 커맨드를 만들어 쌓는다                 |

스냅샷을 커맨드 안에 들고 있다가 되돌리는 부분은 **메멘토 패턴**과 닮았다. 다만 객체 전체가 아니라 **그 행위가 건드린 속성만** 저장한다. 위치를 옮겼다면 x, y 만, 색을 바꿨다면 fill 만 저장한다. 그래야 다른 속성에 대한 남의 작업을 덮어쓰지 않는다.

커맨드는 클래스 대신 **스냅샷을 클로저로 들고 있는 팩토리 함수**로 만들었다. 결국 만든 커맨드는 20종이 넘는다.

* 생성·삭제·복사: `CreateCommand`, `CreateNodeArrayCommand`, `DeleteCommand`, `CopyCommand`
* 이동·변형: `MoveCommand`, `DragEndCommand`, `UpdateParentAndZIndexCommand`
* 그룹: `NewGroupCommand`, `UnGroupCommand`
* 잠금·표시: `LockCommand`, `UnlockCommand`, `ToggleLockCommand`, `VisibleCommand`, `InvisibleCommand`, `ToggleVisibleCommand`
* 속성: `UpdateColorCommand`, `UpdatePropertyCommand`, `UpdateNodeNameCommand`, 글꼴·크기·굵기·정렬 커맨드
* 데이터: `UpdateDataSourceCommand`, `UpdateComponentSettingCommand`

**여러 개를 한 번에 옮기면?** 노드 다섯 개를 같이 드래그하면 노드마다 `dragEnd` 이벤트가 따로 온다. 그대로 쌓으면 undo 를 다섯 번 눌러야 한다. 그래서 스냅샷을 모았다가 **마지막 노드의 `dragEnd` 에서 커맨드를 하나만 만드는** 집계 함수(`commandAggregate`)를 두었다. 다중 변형(transform)도 같은 방식이다.

### 다른 사용자의 행위를 존중하는 예외 처리

3차 방식으로 기본 동작은 맞췄지만, 실제로 써 보니 **"내 history 에 있는 대상을 다른 사람이 이미 바꾸거나 지운" 경우**가 계속 나왔다. 처음엔 대부분 에러로 터졌다. 커맨드마다 undo 하기 전에 대상의 상태를 확인하게 바꿨다.

| 상황                                                              | 처리                                                                        |
| --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 내가 속성(색, 컴포넌트 설정, 데이터소스)을 바꿨는데 **다른 사람이 그 컴포넌트를 삭제**한 뒤 내가 undo | 대상이 없으면 건너뛴다. 다른 사람의 삭제를 존중한다 (case 2)                                    |
| 내가 노드를 삭제했는데 **다른 사람이 자기 undo 로 그 노드를 이미 되살린** 뒤 내가 undo        | **노드가 없을 때만** 다시 만든다. 중복 생성을 막는다                                          |
| 삭제를 redo 할 때                                                    | 지우기 직전에 **지금 남아 있는 노드를 새로 스냅샷**으로 찍는다. 그사이 다른 사람이 고친 내용도 다음 undo 에서 살아남는다 |
| 그룹 만들기를 redo 하는데 **다른 사람이 그 그룹을 이미 삭제**한 경우                     | 그룹 노드가 없으면 레이어 트리에 넣지 않는다                                                 |
| 드래그를 undo 하는데 **다른 사람이 그 노드를 잠근** 경우                            | 잠긴 노드는 건드리지 않는다                                                           |

삭제 커맨드가 가장 까다로웠다.

```typescript
const DeleteCommand = (snapshots) => ({
  undo() {
    doc.update((root) => {
      const current = root.nodeTree.toJS();
      snapshots.forEach((snapshot) => {
        // 다른 사용자가 undo / redo 로 이미 되살렸을 수 있으니, 없을 때만 만든다
        if (!current[snapshot.id]) root.nodeTree[snapshot.id] = snapshot;
      });
    });
  },
  redo() {
    const newSnapshots = [];
    doc.update((root) => {
      const current = root.nodeTree.toJS();
      snapshots.forEach((snapshot) => {
        // 지우기 직전의 최신 상태를 찍어 둔다 (그사이 남이 고친 내용 보존)
        if (current[snapshot.id]) newSnapshots.push(current[snapshot.id]);
        delete root.nodeTree[snapshot.id];
      });
    });
    snapshots = newSnapshots;
  },
});
```

### 코드로 구현 : 싱글턴 패턴과 스택 사용하기

**스택은 모듈 싱글턴 하나로 둔다.** 빌더 화면 어디서든 같은 history 를 봐야 하므로, 스택 두 개를 가진 객체를 모듈에서 하나만 만들어 export 했다. ES 모듈은 한 번만 평가되므로 따로 인스턴스 관리를 하지 않아도 싱글턴이 된다.

```typescript
const commandPattern = {
  executedCommands: [], // undo 스택
  undoneCommands: [],   // redo 스택
};

// 스택이 무한히 쌓이지 않게 최대 1000개, 넘치면 가장 오래된 것부터 버린다
const maxArraySize = 1000;
["executedCommands", "undoneCommands"].forEach((name) => {
  const stack = commandPattern[name];
  const originalPush = stack.push;
  stack.push = function (...items) {
    items.forEach((item) => {
      if (this.length >= maxArraySize) this.shift();
      originalPush.call(this, item);
    });
    return this.length;
  };
});

export default commandPattern;
```

**Invoker 는 커스텀 훅이다.** `undo` / `redo` 를 돌려주는 훅으로 만들어서 단축키(⌘Z / ⌘⇧Z)와 캔버스 우클릭 메뉴에 같은 함수를 연결했다.

```typescript
const useUndoRedo = () => {
  const { executedCommands, undoneCommands } = commandPattern;

  const undo = () => {
    if (executedCommands.length === 0) return;
    const command = executedCommands.pop();
    command.undo();
    undoneCommands.push(command);
  };

  const redo = () => {
    if (undoneCommands.length === 0) return;
    const command = undoneCommands.pop();
    command.redo();
    executedCommands.push(command);
  };

  return { undo, redo };
};
```

**액션 핸들러가 커맨드를 만든다.** 행위를 문서에 반영하는 바로 그 자리에서 스냅샷을 찍고 커맨드를 쌓는다. 그리고 **새 행위를 하면 redo 스택을 비운다.** 새 행위를 하는 순간 미래가 바뀌었으니, 되돌렸던 행위를 다시 실행할 수 있으면 안 된다.

```typescript
const handleMove = (ids, { x, y }) => {
  doc.update((root) => {
    const snapshot = {};
    ids.forEach((id) => {
      const attrs = root.nodeTree[id].data.attrs;
      if (root.nodeTree[id].lock) return;
      snapshot[id] = { x: attrs.x, y: attrs.y };
      attrs.x += x;
      attrs.y += y;
    });
    commandPattern.executedCommands.push(MoveCommand(snapshot, ids));
    commandPattern.undoneCommands.length = 0; // 미래가 바뀌었으니 redo 스택 비우기
  });
};
```

드래그처럼 연속으로 일어나는 행위는 매 프레임이 아니라 **끝나는 시점(`dragEnd`, `transformEnd`)에 한 번만** 기록한다. 텍스트나 필터 함수처럼 타이핑하는 입력도 확정할 때 기록한다.

### 남은 한계와 그 뒤

1. **사라진 그룹의 자식들.** 그룹을 redo 하는데 다른 사람이 그룹을 지웠다면 그룹은 넣지 않지만, 자식 노드는 여전히 사라진 그룹을 부모로 가리킨다. 당시 커밋 메시지에도 "다른 자식 노드들이 길을 잃어버림, 추후 수정"이라고 남겼다. 부모가 없으면 최상위로 올리는 처리가 필요하다.
2. **속성 단위 Last-Writer-Wins.** 같은 속성을 두 사람이 바꿨다면 undo 한 쪽의 값으로 덮어쓴다. 피그마도 같은 정책이라 의도한 동작이지만, 알고 쓰는 게 중요하다.
3. **느슨한 타입.** 커맨드를 팩토리 함수로 빠르게 늘리다 보니 스택 타입이 `any[]` 로 남았다. `Command` 인터페이스를 정리하는 일이 TODO 로 남았다.

그 뒤 이야기도 있다. 2026년에 빌더를 단독 설치 제품으로 바꾸면서 실시간 동시 편집(Yorkie)을 걷어냈다. 이때 `doc.update()` 와 같은 모양의 로컬 문서 계층을 끼웠는데, **커맨드 20여 종은 한 줄도 고치지 않고 그대로 동작했다.** 모든 커맨드가 같은 `doc` 창구로만 쓰도록 만들어 둔 덕분이다.

돌아보면 3주 동안 코드를 한 줄도 못 썼던 시간이 아깝지 않았다. 피그마를 두 창에 띄워 놓고 케이스를 하나씩 확인하며 **"무엇을 존중해야 하는가"를 먼저 정한 것**이 결국 구현을 단순하게 만들었다.

### 참고 자료

* [Liveblocks — How to build undo/redo in a multiplayer environment](https://liveblocks.io/blog/how-to-build-undo-redo-in-a-multiplayer-environment)
* [커맨드 패턴 (Command Pattern)](https://gmlwjd9405.github.io/2018/07/07/command-pattern.html)
* [CRDT 란 무엇인가?](crdt.md)
