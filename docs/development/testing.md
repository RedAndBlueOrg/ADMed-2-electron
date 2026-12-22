# 검사와 직접 확인

> 이 문서는 코드를 바꾼 뒤 무엇을 돌리고 무엇을 눈으로 볼지 정할 때 본다.

## 명령

| 언제 | 명령 | 보는 것 |
|------|------|---------|
| 고치는 동안 | `node --check <바꾼 .js>` | 문법. `src/renderer/` 도 그대로 된다(그 폴더의 `package.json` 이 ES Module 로 지정) |
| PR 직전 1회 | `npm test` (`node --test`) | 아래 표의 자동 테스트 |
| 의존성을 바꿨을 때 | `npm ls --depth=0` | 설치가 깨지지 않았는지 |

lint·타입 검사·PR 을 검사하는 CI 는 없다. `release.yml` 은 태그에서 빌드만 하고 테스트를 돌리지 않는다.

## 자동 테스트가 보는 것 (`test/`)

| 파일 | 내용 |
|------|------|
| `notice-main.test.js`, `notice-renderer.test.js`, `notice-metrics.test.js` | 공지 자막 속도·글자 크기 값의 전달과 적용 |
| `notice-contracts.test.js` | 공지 CSS, IPC 계약 문서의 응답 형태, 앱 버전 값(`package.json`·`package-lock.json`) |

재생 엔진·HLS·캐시 정리·대기현황·호출 알림·창과 트레이는 자동 테스트가 없다.

## 직접 확인

`npm start` 로 띄워 [../testing-plan.md](../testing-plan.md) 에서 바꾼 기능에 해당하는 항목을 본다. 화면 변경은 창 크기를 바꿔 가며 본다. 헤드리스로는 확인되지 않는다.

- IPC 나 `preload.js` 를 바꿨으면 main(`ipcMain.handle` / `webContents.send`), `preload.js`, 렌더러(`window.<api>.<method>`) 세 곳이 맞는지 검색한다. 렌더러는 브리지 메서드 이름으로 부르므로 채널 이름만 검색하면 빠진다.
- 놓치기 쉬운 상황: 네트워크가 끊겼다 돌아올 때, 캐시가 있을 때와 없을 때, 깨진 HLS, 잘못된 URL·형식, 시리얼이 없을 때의 랜딩, `waitingInfo` 가 바뀔 때, 콘텐츠를 받는 중의 업데이트.

## 오래 켜 둘 때

- `imageTimer`·`retryTimer`·`onlineCheckTimer`·`clinicRotationTimer`·`weatherClockTimer` 가 다시 불러올 때 겹쳐 등록되지 않는지
- HLS `destroy()` 와 stall 감지 타이머가 정리되는지, STOMP 재연결이 쌓이지 않는지
- `cleanupCache` 의 keepPaths 가 지금 재생목록의 파일을 지우지 않는지
