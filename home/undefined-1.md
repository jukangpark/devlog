---
description: 피그마 같은 편집툴을 만드려면 2명이선 너무 공수가 부족해요.. 하하
cover: >-
  https://images.unsplash.com/photo-1633355444132-695d5876cd00?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwyfHxGaWdtYXxlbnwwfHx8fDE3MjA1OTM5MjN8MA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# 피그마 같은 데이터 시각화 편집툴을 만들자고?

### 피그마 같은 데이터 시각화 편집툴 프로젝트 개요

팀에서 실시간 데이터 시각화 편집툴을 만들어야했다. 만들게 된 계기는 기존에 회사내에 존재하던 Builder R2 라고 불리는\
데이터 시각화 편집 툴이 [AngularJS](https://www.angular.kr/) 로 구축되어있었는데,\
툴이 너무 오래 되기도 하였고 회사에서 관련 기술 스택을 가진 개발자들을 채용하기가 애매하다는 판단하에\
회사의 EMS 통합 신제품 POLESTAR 출시와 함께 Builder R3 도 출시하게 되었다.

<figure><img src="../.gitbook/assets/image (12) (1).png" alt=""><figcaption><p>기존에 존재하던 Builder R2</p></figcaption></figure>

팀의 KPI 를 달성하기 위해, 새로운 프로젝트의 UI 관리자가 나로 임명 되었고, (시작 당시에는 UI 가 나 혼자..)\
필히 기간안에 프로젝트(Builder R3)를 완성 시켜야 하는 업무를 수행하게 되었다.\
설명의 편의성을 위해 새 프로젝트를 빌더라고 칭하겠다.<br>

### 디자인과 기획

디자인과 기획을 하는 단계에서,\
빌더에 필요한 것들을 기존 R2 를 사용했던 사용자들의 의견을 반영하여\
다양한 설계들의 초안이 나오기 시작했다.\
어떤 기능은 필수이고, 어떤 기능은 편의 기능으로 들어가면 좋겠다 라고 하는 제안들이 많이 나오기 시작했다.\
다양한 사람들의 의견이 나오고 있어서, 이중에 어떤 기능들을 버전 1 로 가져갈지 결정해야할 사안을\
당시 나와 같이 협업하기로 한 [선임 백엔드 개발자(김락현)](https://github.com/LakHyeonKim)와 함께 논의하기 시작했다.

<figure><img src="../.gitbook/assets/image (11) (1).png" alt=""><figcaption><p>기획을 바탕으로 나오게된 피그마 디자인</p></figcaption></figure>

빌더에서 가장 중요하게 생각했던 부분은 **사용자의 편의성**이다.\
어떻게 해야 사용자들이 우리가 만든 소프트웨어를 편하게 사용할지에 대해 많은 고민을 하였다.<br>

1. 각 노드들을 트리 구조로 핸들링
2. 기존에 R2 에는 없던 단축키
3. 실시간으로 협업할 수 있는 편집 툴
4. 뒤로 가기 / 앞으로 가기
5. 버전 히스토리 관리
6. 피그마와 동일한 줌 / 패닝 기능

그래서 우리는 위 기능들을 필수적으로 가져가기로 하였다.\
이렇게 첫 설계에 대한 기획을 마치고 빌더를 개발하기 시작하였다.<br>

### 컴포넌트와 데이터 스키마 설계

비즈니스적인 요구사항을 코드로 구현해내기 위해\
내가 먼저 하는 작업은 아이패드로 아이디어 스케치를 하여,\
각 요구사항을 수행하게 될 책임들을 어떤식으로 분리시킬지 컴포넌트 설계를 한다.\
각 컴포넌트들은 어떤 역할을 맡게 되고, 어떤 행위를 할지 나누기 시작한다.

<figure><img src="../.gitbook/assets/아이디어 스케치 노트북ㅇㅇㅇ-2 (1).jpg" alt=""><figcaption><p>컴포넌트와 데이터 스키마 설계 아이디어 스케치</p></figcaption></figure>

우선 빌더에서 프로젝트 Project 와 대시보드 Dashboard 라는 큰 개념이 두가지가 있다.<br>

#### 프로젝트 (Project)

프로젝트는 대시보드 노드들을 하위로 가지고 있으며, 프로젝트 하위에 대시보드들은 실시간으로 동시 편집이 가능하며, 만약 사용자가 대시보드를 배포하였을 경우, 해당 배포된 대시보드는 버전 히스토리에 기록된다. 배포된 대시보드는 JSON 형태로 다운로드 및 업로드가 가능하다. 대시보드를 배포하게 되면, 사용자는 통합 신제품에서 배포된 뷰페이지를 사용할 수 있다.

#### 대시보드 (Dashboard)

대시보드는 프로젝트 하위에 있는 노드들이며, 대시보드 하위에는, 그룹 혹은 일반 레이어들이 들어갈 수 있다. 그룹과 대시보드의 경우 노드들의 최대 뎁스는 50 이다. 사용자는 대시보드를 오른쪽 대시보드 프레임 목록에서 drag & drop 형태로 생성하고, 실시간으로 동시 편집 할 수 있다.

#### 노드(Node)

프로젝트의 모든 데이터들은 노드들이다. 노드는 크게 그룹 / 레이어로 나뉘어지게 되며, 그룹의 종류에는 대시보드 / 위젯 / 일반 그룹 이 존재한다. 대시보드 / 위젯은 특수한 노드들이며, 해당 노드들은 배포가 가능하다. 사용자는 여러개의 위젯을 만들고, 해당 위젯들을 가지고 레고 블럭을 조립하듯, 대시보드를 구성할 수 있다.

#### 레이어(Layer)

레이어들은 컴포넌트 와 일반 레이어(도형, 텍스트, 이미지, 동영상) 으로 나눠지고, 이 둘을 나누는 기준은 데이터를 매핑 가능 여부이다. 데이터를 매핑할 수 있을 경우 컴포넌트라고 부르고, 데이터를 매핑할 수 없는 경우 일반 레이어라고 부른다.

#### 빌더 R3 구조 & API 연동

<p align="center"><img src="../.gitbook/assets/image (84).png" alt=""><br><br></p>

### 트리인데, 왜 배열로 저장했나

화면에서 보면 노드들은 분명히 트리다. 대시보드 안에 그룹이 있고, 그룹 안에 레이어가 있다.\
그런데 실제로 저장한 모양은 **중첩된 트리가 아니라 평평한 배열**이다. 각 노드는 자식 목록을 들고 있지 않고, 자기 부모의 id 만 들고 있다.

```typescript
interface Project {
  title: string;
  description: string;
  nodeTree: Node[]; // 모든 대시보드의 모든 노드가 배열 하나에 들어있다
  globalVariables: GlobalVariable[];
}

interface Node {
  id: string;
  parent: string; // "root" 또는 부모 노드의 id. children 배열은 없다
  text: string;
  visible: boolean;
  lock: boolean;
  droppable: boolean;
  data: {
    type: "layer" | "group";
    subType?: string; // "dashboard", "widget", "rect", "horizontalBarChart" ...
    attrs: Attrs; // x, y, width, height 같은 캔버스 속성
    property: CommonProperty; // zIndex 같은 공통 속성
  };
}
```

앞에서 말한 개념들은 이 `type` 과 `subType` 조합으로 표현된다. 대시보드는 `type: "group"` 에 `subType: "dashboard"` 를 붙인 그룹이고, 형제 사이의 순서는 `zIndex` 로 정한다.

이 모양이 잘 맞았던 이유는 두 가지다.

1. **레이어 패널 라이브러리가 이 모양을 원했다.** 왼쪽 레이어 트리는 [react-dnd-treeview](https://github.com/minop1205/react-dnd-treeview) 로 만들었는데, 이 라이브러리가 `{ id, parent }` 로 된 평평한 배열을 그대로 받는다. 드래그로 부모를 바꾸는 것도 `parent` 값 하나만 바꾸면 끝이다.
2. **동시 편집에 유리했다.** 실시간 협업 문서([Yorkie](crdt.md)) 안에서는 이 배열을 `id → Node` 맵으로 들고 있다. 깊게 중첩된 트리였다면 레이어 하나를 옮길 때 두 부모의 children 배열을 동시에 고쳐야 하고, 두 사람이 동시에 옮기면 충돌이 복잡해진다. 평평한 맵이면 "그 노드의 parent 값" 하나만 바뀐다.

대신 자식을 찾으려면 매번 배열을 훑어야 한다. 그래서 그룹을 만들 때는 깊이를 직접 계산해서, 50 단계를 넘으면 막아 두었다.

```typescript
const maxDepth = Math.max(...getNodeDepthsWithSelectedNodeIds(nodeTree, selectedNodeIds));

if (maxDepth > 49) {
  return alert("최대 그룹 뎁스는 50 입니다.");
}
```

(이 "매번 훑는다" 는 비용은 나중에 성능 문제로 돌아온다. 아래에서 다시 이야기하겠다.)

### 화면은 이렇게 나눴다

| 영역                               | 맡은 일                                           |
| -------------------------------- | ---------------------------------------------- |
| `BuilderHeader`                  | 프로젝트 이름, 배포, 버전 히스토리                           |
| `LeftSideBar` → `NodeController` | 레이어 트리, 에셋 · 컴포넌트 목록                           |
| `StageComponent`                 | react-konva 캔버스. 줌, 패닝, 가이드라인                  |
| `RenderNodeTreeController`       | 노드 배열을 돌면서 레이어를 캔버스에 그린다                       |
| `nodes/layers/*`                 | 레이어 종류마다 파일 하나 (사각형, 텍스트, 이미지, 차트, 그리드 ...)    |
| `RightSideBar`                   | 선택한 노드의 설정 패널 (데이터 소스 · 컴포넌트 설정)               |
| `action/*`                       | 노드를 바꾸는 모든 함수. 실시간 문서 업데이트와 undo 기록을 여기서 같이 한다 |

핵심은 **화면 컴포넌트가 데이터를 직접 고치지 않는다**는 것이다. 노드를 옮기든, 색을 바꾸든, 그룹을 만들든 전부 `action/` 의 함수를 거친다. 그래야 실시간 문서 반영, undo/redo 기록 같은 "모든 변경에 공통으로 해야 하는 일" 을 한 곳에서 챙길 수 있다. (undo/redo 는 [서로의 행위를 존중해주는 실시간 undo / redo](undo-redo.md) 에서 자세히 다뤘다.)

### 피그마처럼: 줌과 패닝

빌더 개발 초기에 캔버스를 [react-konva](https://konvajs.org/docs/react/) 로 올리고, 2023년 7월에 줌과 패닝을 만들었다. 피그마처럼 **마우스가 있는 지점을 기준으로** 확대되게 하는 게 포인트였다.

```typescript
const handleWheel = (e, stageRef, setStageScale, setStagePosition) => {
  e.evt.preventDefault();

  const stage = stageRef.current;
  const oldScale = stage.scaleX();
  const pointer = stage.getPointerPosition();

  // 1. 지금 마우스가 가리키는 점이 "캔버스 좌표로" 어디인지 구한다
  const mousePointTo = {
    x: (pointer.x - stage.x()) / oldScale,
    y: (pointer.y - stage.y()) / oldScale,
  };

  // 2. 휠 방향에 따라 10% 씩 확대 · 축소
  const newScale = e.evt.deltaY > 0 ? oldScale * 0.9 : oldScale * 1.1;

  // 3. 확대한 뒤에도 그 점이 마우스 아래에 그대로 있도록 캔버스 위치를 옮긴다
  setStageScale(newScale);
  setStagePosition({
    x: pointer.x - mousePointTo.x * newScale,
    y: pointer.y - mousePointTo.y * newScale,
  });
};
```

3번이 없으면 확대할 때마다 화면이 왼쪽 위 모서리를 기준으로 커져서, 보고 있던 곳이 화면 밖으로 날아가 버린다. 패닝은 스페이스바를 누르고 있는 동안만 캔버스를 드래그할 수 있게 했다. (`draggable={isSpacePressed}`)

레이어를 옮길 때 다른 레이어에 착 붙는 가이드라인과 그리드 스냅은 락현님이 만들어 주셨다.

### 새 컴포넌트는 어떻게 추가하나: typeConfig 와 JSON Schema 폼

빌더에는 차트, 그리드, 텍스트, 도형 등 수십 가지 레이어가 있고, 각자 설정 항목이 다르다. 바 차트는 축과 범례 설정이, 그리드는 컬럼 설정이 필요하다. 이걸 레이어마다 설정 화면을 손으로 만들면 끝이 없다.

그래서 2023년 8월, 설정 패널을 [react-jsonschema-form](https://rjsf-team.github.io/react-jsonschema-form/) (rjsf) 으로 바꿨다. **설정 화면을 코드가 아니라 JSON Schema 로 정의**하고, 폼은 rjsf 가 그려 준다. 입력값 검증도 rjsf 의 ajv 검증기(`@rjsf/validator-ajv8`)가 스키마를 보고 알아서 한다.

```javascript
import { withTheme } from "@rjsf/core";
import validator from "@rjsf/validator-ajv8";

const DynamicForm = withTheme(customTheme); // antd 기반 커스텀 테마

const ComponentSetting = ({ subType, formData }) => {
  const schema = getJsonSchema(subType); // 공통 스키마 + 레이어별 스키마를 합친다

  return (
    <DynamicForm
      schema={schema}
      formData={formData}
      validator={validator}
      onChange={({ formData }) => handleUpdateComponentSetting(selectedNodeIds, setProject, formData)}
    />
  );
};
```

그리고 레이어 종류마다 필요한 정보를 `typeConfig` 라는 등록부 하나에 모았다.

```typescript
[horizontalBarChart]: {
  isComponent: true, // 데이터를 매핑할 수 있는 "컴포넌트" 인가
  parent: "차트", // 왼쪽 컴포넌트 목록에서 어느 분류에 보일지
  label: "가로 바",
  icon: HorizontalBarChartIcon,
  createFunc: async () => {
    // 레이어 생성 코드는 실제로 만들 때 불러온다
    const module = await import("@hook/node/layer/newHorizontalBarChartLayer");
    return module.default;
  },
  defaultSetting,
  commonFormSchema: [eChartsCommonSchema],
},
```

그래서 새 컴포넌트를 추가하는 작업은 이렇게 정리됐다.

1. 레이어 컴포넌트 파일을 만든다 (`nodes/layers/`).
2. 설정 화면을 JSON Schema 로 쓴다 (`schema/json-schema-form/`).
3. `typeConfig` 에 한 줄 등록한다.

설정 패널, 왼쪽 컴포넌트 목록, 생성 로직은 건드릴 필요가 없다. 나중에는 팀원(홍중님)이 이 반복 작업을 자동으로 만들어 주는 스크립트까지 만들어서, 컴포넌트 추가가 훨씬 가벼워졌다.

여기서 한 발 더 나간 건 API 응답 검증이다. 위젯에 연결된 API 가 예상과 다른 모양의 데이터를 주면 차트가 통째로 깨지는데, 홍중님이 ajv 로 **API 응답을 스키마로 검증**하는 로직을 붙였다. 나는 그 위에서 레이어별 데이터 소스 검증 스키마(바 차트, 상면 레이어 등)를 만들고 정리하는 쪽을 맡았다. 폼 검증에만 쓰던 JSON Schema 가 데이터 검증까지 넓어진 셈이다.

### 다른 사람이 고쳐도, 바뀐 노드만 다시 그리기

실시간 협업 편집기에서 렌더링이 제일 아픈 지점은 **남이 고친 것** 이다.\
내가 아무것도 안 하고 있어도 다른 사용자가 레이어를 움직이면 변경이 계속 들어온다. 그런데 처음 구조는 변경이 들어올 때마다 `project` 상태 전체를 새로 만들었기 때문에, 레이어 하나가 움직여도 **캔버스의 모든 레이어가 다시 렌더링**됐다. 레이어가 많은 대시보드일수록, 그리고 같이 편집하는 사람이 많을수록 이 비용은 커진다.

2024년 3월에 이걸 두 단계로 고쳤다.

**1단계: 바뀐 노드만 새 객체로 만든다.** 원격 변경을 로컬에 반영할 때, 바뀐 노드 id 목록을 받아서 그 노드만 교체하고 나머지는 **이전 객체를 그대로** 둔다.

```typescript
setProject((prevProject) => {
  const newNodeTree = prevProject.nodeTree.map((node) => {
    if (updatedNodeIds.includes(node.id)) {
      return { ...node, ...convertedNodeTree.find((n) => n.id === node.id) };
    }
    // 바뀌지 않은 노드는 참조를 그대로 유지한다 (불필요한 재렌더링을 피하기 위함)
    return node;
  });

  return { ...prevProject, nodeTree: newNodeTree };
});
```

**2단계: 레이어는 자기 노드만 구독한다.** Recoil 의 `selectorFamily` 로 "id 하나에 해당하는 노드" 를 꺼내는 selector 를 만들고, 각 레이어 컴포넌트는 이것만 구독하게 했다.

```typescript
export const nodeSelectorFamily = selectorFamily({
  key: "nodeSelectorFamily",
  get: (id) => ({ get }) => {
    const project = get(projectAtom);
    return project.nodeTree.find((node) => node.id === id) ?? null;
  },
});

// 레이어 하나를 그리는 컴포넌트
const BuilderLayerController = ({ id }) => {
  const node = useRecoilValue(nodeSelectorFamily(id));
  // ...
};

export default memo(BuilderLayerController);
```

Recoil 은 selector 가 돌려준 값이 이전과 **같은 참조**면 구독한 컴포넌트를 다시 그리지 않는다. 1단계에서 바뀌지 않은 노드의 참조를 유지해 뒀기 때문에, 결국 **바뀐 노드의 레이어만** 다시 렌더링된다. 캔버스 쪽은 노드 내용이 아니라 zIndex 순으로 정렬된 id 목록(`nodeIdsSelector`)만 보게 해서, 노드 내용이 바뀌어도 목록 자체는 흔들리지 않게 했다.

이 작업은 노드를 바꾸는 `action/` 함수 스무 개 남짓을 전부 "바뀐 노드 id 를 넘기는" 방식으로 고치는 일이었다. 앞에서 모든 변경을 `action/` 으로 모아 둔 덕분에, 고칠 곳이 어디인지는 분명했다.

다만 위 코드를 보면 selector 안에서 여전히 `find` 로 배열을 훑는다. 노드가 수천 개가 되면 레이어마다 배열 전체를 훑는 셈이라, 이 부분은 나중에 id → 노드 Map 을 만들어 바로 꺼내는 방식으로 다시 고쳤다. 평평한 배열을 고른 대가를 이렇게 치렀다.

### 테스트와 협업 규칙

빌더는 혼자 시작했지만 곧 팀원이 늘었다. 사람이 늘면 코드가 각자의 스타일로 흩어지기 시작한다.

* **Jest**: 2023년 9월에 단위 테스트 환경을 만들고, 노드 트리 유틸과 action 함수들 위주로 테스트를 쌓았다. 2024년 6월에는 로직 파일(js · ts) 기준 커버리지 **80.87%** 까지 올렸다. (화면 컴포넌트인 jsx · tsx 와 레이어 컴포넌트는 커버리지 범위에서 뺐다. 화면 쪽은 E2E 로 보려고 했는데, 그 이야기는 [E2E Test with PlayWright](e2e-test-with-playwright.md) 에.)
* **협업 문서**: 2024년 8\~9월에 MR 템플릿(같은 팀 DOMS 프로젝트와 양식 통일), `CONTRIBUTING.md`, 코드 컨벤션, 커밋 컨벤션 문서를 만들었다. (협업 문서 이야기는 [협업 문서 작성하기](undefined-7.md) 에서 따로 다뤘다.)

### 출시까지

* **2023.06** 프로젝트 시작. 웹팩 설정과 개발 환경 구축, react-konva 캔버스.
* **2023.07** 줌 · 패닝, 대시보드 노드.
* **2023.08** 실시간 협업(Yorkie) 훅, JSON Schema 설정 폼.
* **2023.12** 배포 환경에서 돌아가기 시작. 6개월 정도 만에 실제로 쓸 수 있는 수준이 됐다.
* **2024.01** 락현님이 통합 제품(POLESTAR) 설치 환경 구축.
* **2024.03** 바뀐 노드만 다시 그리기.
* **2024.07** 첫 정식 릴리즈. 같은 달 [코드 스플리팅](code-splitting.md) 으로 첫 로딩 개선.

### 돌아보며

피그마 "같은" 걸 만들자고 했을 때 솔직히 막막했다. 시작할 때 UI 는 나 혼자였고, 피그마는 수백 명이 만드는 제품이다. 하하

그래도 돌아보면 처음에 정한 두 가지가 끝까지 버텨 줬다.

1. **데이터는 평평하게, 변경은 한 곳으로.** 노드를 `parent` 만 가진 배열로 두고 모든 변경을 `action/` 으로 모은 덕분에, 실시간 협업도, undo/redo 도, "바뀐 노드만 다시 그리기" 도 같은 자리에 끼워 넣을 수 있었다.
2. **화면은 코드 대신 스키마로.** 설정 화면을 JSON Schema 로 정의한 덕분에 컴포넌트가 수십 개로 늘어도 설정 패널 코드는 거의 늘지 않았다.

반대로 아쉬운 건, 성능을 처음부터 구조로 고민하지 못했다는 점이다. 전체 재렌더링은 9개월 차에, 배열 탐색 비용은 그보다 훨씬 뒤에 고쳤다. 다음에 편집기를 만든다면 "노드 하나가 바뀌면 무엇이 다시 그려지는가" 를 첫 주에 정해 둘 것 같다.

이 빌더에서 파생된 이야기들은 따로 정리해 두었다.

* [CRDT 란 무엇인가?](crdt.md) — 실시간 동시 편집의 원리와 Yorkie
* [서로의 행위를 존중해주는 실시간 undo / redo](undo-redo.md) — 협업 환경에서 되돌리기
* [Ajax 요청 취소와 자동완성](ajax.md) — 파인더 검색과 요청 취소
* [번들링 최적화 Code Splitting](code-splitting.md) — 첫 로딩 줄이기
* [E2E Test with PlayWright](e2e-test-with-playwright.md) — 편집기에 E2E 붙이기

{% hint style="info" %}
글에 나온 코드는 회사 코드를 설명하기 쉽게 줄이고 다듬은 것이다. 실제 코드와는 이름이나 세부 구현이 다를 수 있다.
{% endhint %}
