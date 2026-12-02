---
description: 도입은 금방 했는데, 정착시키는 건 전혀 다른 문제였다
cover: >-
  https://images.unsplash.com/photo-1655196601100-8bfb26cf99e9?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHxicm93c2Vyc3xlbnwwfHx8fDE3MjA1OTQxNjJ8MA&ixlib=rb-4.0.3&q=85
coverY: 0
---

# E2E Test with PlayWright

### 왜 E2E 테스트가 필요했나

빌더 R3 는 Jest 로 단위 테스트를 작성해 왔다. 덕분에 노드 트리를 다루는 유틸 함수나 커맨드 같은 순수 함수들은 꽤 든든하게 지켜지고 있었다. (테스트를 어떻게 나눠 볼지는 [테스트를 더 효율적으로 할 수 없을까?](undefined-2.md) 에서 정리해 봤다.)

문제는 빌더가 **캔버스 위에서 돌아가는 편집툴**이라는 점이었다.\
사용자가 실제로 겪는 버그는 대부분 함수 하나가 아니라 "레이어를 하나 만들었더니 오른쪽 사이드바에 정렬 패널이 안 뜬다", "온보딩 투어가 떠 있어서 버튼이 안 눌린다" 같은 **화면과 화면 사이**에서 터졌다. 이건 Jest 로는 잡을 수가 없다.

그래서 2024년 4월, 실제 브라우저를 띄워서 사용자처럼 클릭해 보는 E2E 테스트를 붙여 보기로 했다.

### 왜 Playwright 였나

거창한 비교표를 만들어서 고른 건 아니다. 직접 써 보면서 좋았던 점은 이 세 가지였다.

1. **브라우저 세 개를 한 번에**: Chromium, Firefox, WebKit 을 설정 한 줄로 같이 돌릴 수 있다.
2. **기다리는 게 기본값**: `expect(locator).toBeVisible()` 처럼 웬만한 단언은 알아서 기다려 준다. 비동기 렌더링이 많은 빌더에서는 `sleep` 을 덕지덕지 붙이지 않아도 된다는 게 매력적이었다.
3. **`--ui` 모드**: 테스트를 한 스텝씩 돌려 보며 화면을 볼 수 있어서, 처음 써 보는 팀원도 금방 감을 잡을 수 있다.

### 첫날: dev-server 가 켜져 있어야만 돌아가는 테스트

첫 커밋 메시지가 지금 봐도 웃기다.

> playwright 로 E2E 테스팅 환경 구축 (반드시 webpack dev-server 가 켜진 상태에서 테스트 실행해야함)

`playwright.config.ts` 의 `webServer` 옵션을 쓰면 테스트 전에 서버를 알아서 띄워 주는데, 빌더는 Yorkie 서버와 백엔드까지 붙어 있어야 화면이 뜨기 때문에 일단은 "개발 서버를 켜 놓고 돌린다" 로 타협했다. 설정은 거의 기본 템플릿 그대로였고, 브라우저 세 개만 켜 두었다.

```typescript
// playwright.config.ts (일부)
export default defineConfig({
  testDir: "./", // glob 패턴을 지원하기 위해 루트를 기준으로 잡는다
  testMatch: ["**/*.spec.ts", "**/*.spec.js"],
  fullyParallel: true,
  reporter: "html",
  use: { trace: "on-first-retry" },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
    { name: "firefox", use: { ...devices["Desktop Firefox"] } },
    { name: "webkit", use: { ...devices["Desktop Safari"] } },
  ],
});
```

### 둘째 날: 테스트 파일은 컴포넌트 옆에 두자

처음에는 템플릿대로 `e2e/` 폴더 하나에 테스트를 몰아넣었는데, 하루 만에 구조를 바꿨다.

* **페이지 전체 흐름**을 보는 E2E 테스트는 `e2e/` 에 둔다.
* **특정 컴포넌트**(오른쪽 사이드바, 왼쪽 사이드바, 전역변수 폼 같은 것)를 보는 테스트는 그 컴포넌트 파일 **바로 옆에** `*.spec.js` 로 둔다.

컴포넌트를 고친 사람이 옆에 있는 spec 을 바로 보게 만들고 싶었다. 그래서 `testDir` 을 루트로 잡고 glob 패턴으로 spec 을 찾게 했다.

그리고 Jest 와 Playwright 가 서로의 파일을 집어먹지 않도록 규칙을 정했다.

|    | Jest       | Playwright                      |
| -- | ---------- | ------------------------------- |
| 대상 | 함수 · 모듈 단위 | 컴포넌트 단위 · E2E                   |
| 파일 | `*.test.*` | `*.spec.*`                      |
| 실행 | 빌드할 때 자동   | 로컬에서 `npx playwright test --ui` |

Jest 설정에서는 `*.spec.*` 을 테스트와 커버리지 대상에서 빼 버렸다. 이 내용은 팀이 볼 수 있게 레포의 테스트 문서(`design/test.md`)에 정리해 두었다.

### 투어 팝업과의 싸움

첫 번째로 부딪힌 벽은 의외로 **온보딩 투어**였다.\
빌더에 처음 들어오면 "다음 → 다음 → 완료" 를 눌러야 하는 투어가 뜨는데, 이게 화면을 덮고 있어서 다른 클릭 이벤트가 전부 막혔다. 처음에는 테스트마다 Next 를 세 번 누르고 Finish 를 누르게 했는데, 테스트 수가 늘어날수록 이건 아니다 싶었다.

투어는 `localStorage` 의 `needTour` 값을 보고 뜬다. 그럼 그 값만 `false` 로 바꿔 놓으면 된다.

```javascript
// 이렇게는 안 된다 — 페이지가 로드되기 전에는 localStorage 에 접근할 수 없다
await page.evaluate(() => localStorage.setItem("needTour", "false"));
```

`page.evaluate` 는 페이지가 뜬 다음에 실행되니까 이미 투어가 떠 버린 뒤다. 그래서 **페이지의 스크립트보다 먼저** 실행되는 `addInitScript` 를 썼고, 이걸 공용 fixture 로 만들었다.

```javascript
// e2e/sharedContext.js
import { test as baseTest } from "@playwright/test";

export const test = baseTest.extend({
  page: async ({ page, context }, use) => {
    await context.addInitScript(() => {
      // 투어가 클릭 이벤트를 가리기 때문에 처음부터 꺼 둔다
      localStorage.setItem("needTour", "false");
    });

    await page.goto("http://localhost:9002/builder/<E2E 전용 프로젝트>/builder");
    await use(page);
  },
});
```

이제 각 spec 은 `@playwright/test` 대신 이 `test` 를 가져다 쓰기만 하면, 투어가 꺼진 빌더 화면에서 바로 시작한다.

```javascript
// src/builder/sideBar/RightSideBar.spec.js (일부)
import { test } from "../../../e2e/sharedContext";
import { expect } from "@playwright/test";

test("rect 레이어 생성시 오른쪽 사이드바 조건부 렌더링 검사", async ({ page }) => {
  await page.mouse.click(500, 500);
  await page.keyboard.down("Meta");
  await page.keyboard.down("Shift");
  await page.keyboard.press("r"); // 사각형 레이어 생성 단축키
  await page.keyboard.up("Shift");
  await page.keyboard.up("Meta");

  for (const text of ["정렬", "특성", "노드 속성", "색상"]) {
    await expect(page.locator(`text=${text}`)).toBeVisible();
  }
});
```

레이어를 하나 만들면 오른쪽 사이드바가 그 레이어에 맞는 패널로 바뀌는지, 바로 이런 걸 보고 싶었던 거다. 이 시기에 오른쪽 사이드바, 왼쪽 사이드바, 전역변수 폼 테스트를 작성했다.

### 실시간 협업 편집기를 테스트한다는 것

빌더는 [Yorkie](crdt.md) 로 동시 편집을 한다. 그래서 화면이 떴다고 끝이 아니라, **Yorkie 문서가 서버와 동기화된 다음**에 조작해야 테스트 결과가 일정하게 나온다. 그렇지 않으면 같은 테스트가 어떤 때는 통과하고 어떤 때는 실패하는, 제일 골치 아픈 flaky 테스트가 된다.

이 부분은 같이 테스트를 맡은 팀원이 풀어 줬다. 처음엔 Yorkie 의 문서 연결 이벤트를 기다렸는데 그걸로는 반영이 제대로 안 돼서, 결국 **동기화 요청(`PushPullChanges`) 응답이 200 으로 돌아오는 것**을 기다리는 방식으로 바꿨다.

```javascript
const waitForYorkieConnection = async (page) => {
  await page.waitForResponse(
    (response) =>
      response.url().includes("PushPullChanges") && response.status() === 200
  );
};
```

이 헬퍼가 fixture 에 들어가면서, 모든 테스트가 "연결 완료" 를 확인하고 출발하게 됐다. 프레임을 캔버스로 드래그 앤 드롭하는 헬퍼, 전체 노드를 지우는 헬퍼 같은 것도 이때 같이 생겼다.

그리고 팀원이 테스트할 케이스 목록을 화면별로 정리해서, 둘이 나눠 가졌다. 캔버스 우클릭 메뉴, 노드 컨트롤러, 파인더, 데이터소스 설정은 내 몫, 헤더와 정렬 버튼, 버전 목록은 팀원 몫. 각 spec 맨 위에 `// [주강]` 처럼 담당자를 적고, 아직 못 짠 테스트는 `expect(true).toBeFalsy()` 로 일부러 실패하게 표시해 두었다. 2024년 7월에 이 브랜치를 develop 에 머지했다.

### 그리고, 멈췄다

솔직하게 쓰자면 여기까지가 전부다.\
머지 이후로 새 테스트는 추가되지 않았고, 내 몫으로 적어 둔 케이스들도 결국 채우지 못했다. 1년 뒤에는 전역변수 폼을 리팩터링하면서 그 폼의 spec 도 함께 지웠다.

돌아보면 이유는 분명하다.

1. **CI 에 안 붙였다.** 테스트는 로컬에서 `--ui` 모드로만 돌렸다. 누가 돌리지 않으면 아무도 깨진 줄 모른다. 실패하는 자리표시자를 박아 둔 것도, CI 가 없으니 그냥 "늘 빨간 테스트 스위트" 가 됐을 뿐이다.
2. **환경을 너무 많이 가정했다.** dev-server 가 켜져 있어야 하고, 특정 포트(9002)여야 하고, E2E 전용 프로젝트 ID 가 하드코딩돼 있고, 단축키는 Mac 의 `Meta` 키 기준이었다. 내 노트북에서는 잘 돌지만 다른 사람 자리에서는 바로 깨진다.
3. **기능 개발 일정에 밀렸다.** 단위 테스트는 빌드에 묶여 있어서 강제로라도 관리됐지만, E2E 는 "시간 나면" 의 영역이었고 그런 시간은 오지 않았다.

### 지금 다시 한다면

* **`webServer` 옵션부터 살린다.** "서버 켜 놓고 돌리세요" 는 문서로 남겨도 지켜지지 않는다. 명령 한 줄로 서버까지 띄워야 누구나 돌린다.
* **URL 과 데이터는 고정하지 않는다.** `baseURL` 을 환경변수로 받고, 테스트용 프로젝트는 테스트가 시작할 때 API 로 만들고 끝날 때 지운다.
* **`ControlOrMeta` 를 쓴다.** Playwright 는 OS 에 따라 Control 과 Meta 를 알아서 골라 주는 키를 지원한다.
* **욕심내지 않고 핵심 흐름 5개만, 대신 CI 에서 매번.** 30개를 계획해 두고 5개만 짜는 것보다, 5개를 매 머지마다 돌리는 게 훨씬 낫다. "로그인 → 프로젝트 열기 → 레이어 생성 → 저장 → 다시 열었을 때 그대로인지" 정도면 충분하다.
* **자리표시자 대신 `test.fixme`.** 일부러 실패하는 테스트를 박아 두면 진짜 실패가 묻힌다. Playwright 에는 아직 못 짠 테스트를 표시하는 `test.fixme` 가 따로 있다.

### 정리

E2E 테스트 도구를 붙이는 건 하루면 된다. 실제로 나흘 만에 설정, 공용 fixture, 컴포넌트 옆 spec 구조, 문서까지 끝냈다.\
하지만 **테스트는 누가 돌리지 않으면 존재하지 않는 것과 같다.** 도입보다 어려운 건 "아무도 신경 쓰지 않아도 매번 돌아가게 만드는 것" 이었고, 그때의 나는 그 부분을 놓쳤다.

다음에 E2E 를 붙인다면 테스트 코드보다 CI 파이프라인을 먼저 만들 생각이다. 하하

### 참고 자료

* [Playwright 공식 문서](https://playwright.dev/docs/intro)
* [Playwright — webServer](https://playwright.dev/docs/test-webserver)
* [Playwright — Fixtures](https://playwright.dev/docs/test-fixtures)
* [Playwright — BrowserContext.addInitScript](https://playwright.dev/docs/api/class-browsercontext#browser-context-add-init-script)
* [Playwright — test.fixme](https://playwright.dev/docs/api/class-test#test-fixme)
