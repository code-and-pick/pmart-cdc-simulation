# 세션 인수인계 — 2026-12-01 (마지막 커밋 e10c659)

다음 세션은 이 문서 → `CLAUDE.md` → `docs/worklog/2026-11-27.md`(11-27 전체 기록) 순서로 읽고 바로 이어서 하면 된다.

## 1. 환경·규칙 (꼭 지킬 것)

- 이 PC = **PC1 (192.168.0.101)**. 개발 서버 **5182 는 사용자 것** — 끄거나 다시 띄우지 않는다.
- 브랜치 `main`, push 허용. **커밋마다 작업 일지 한 줄**(`docs/worklog/YYYY-MM-DD.md`, 오늘 = 2026-12-01.md).
- `../pmart-backend`·`../pmart-mfc-simulation`·`../pmart-clients` **읽기만**(git show·fetch). `pmart-backend/deploy/lan/.secrets` 는 읽지도 목록 보지도 않는다.
- 토큰은 sessionStorage 만. 실행 안 한 시험을 통과라고 말하지 않는다. 무거운 시험 전 남은 메모리 확인(4GB 아래면 미룸). 다른 세션 프로세스 안 끔.
- 화면에 실제 회사 이름 금지. 시뮬레이터가 정한 값은 `docs/backend-requests.md` "시뮬레이터가 정한 값".
- **LAN 실서버 쓰기는 사용자 승인 뒤**. 분류기가 막은 것(돌아가지 말고 사용자에게 알림): 토큰 발급 범위 넓히기 · 헤드리스 Chrome 을 localStorage 로 실서버 모드 전환 · LAN 운행 정리 · `.sim-auth-allow` 쓰기(사용자가 직접 만듦, 내용 `192.168.0.32`).
- 백엔드·클라이언트 요청은 문서에 적고 **세션에 바로 SendMessage**(ListAgents 로 이름 확인): "CCdc 백엔드(PR 필수)" · "PC1 백엔드" · "MFC 백엔드"(PC3) · "mfc 시뮬" · "DC 화면".
- bash 안에서 heredoc·`node -e` + 템플릿 문자열 쓰지 않는다 → Write/Edit 또는 스크래치 `.cjs`(`.replace(/\r\n/g,'\n')`).
- 3D·UI 수정은 헤드리스로 찍어 보고 판단(스크래치 `shot.mjs`: 인자 out·floor·zone·extraJS, env WAIT·CLIP. `window.view`·`window.sim` 노출, 상태 주입은 앱이 실제 불러온 URL(`?t=` 포함)로 import). 스크래치는 세션마다 지워질 수 있음 — 없으면 다시 만든다.
- 커밋 꼬리: `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`

## 2. 사용자 성향 (반복된 피드백)

- UI 를 **통째로 빼지 말고 접기**로. 헷갈리는 팝업 금지(보류 카드 만들었다가 "없애 롤백해 짜증나게" → 되돌림 67f6088).
- "바로 작업 시작할 수 있게" 가 최우선 — 막히면 화면에서 바로 이어지게 고친다.
- 같은 날 두 번째 TRF 도 바로 나가야 함 → **자동 용차**(물어보지 않음).
- 짧은 번호(T286575 · W6307)와 상품 이름으로 무슨 작업인지 보이게.

## 3. 지금 되는 것 (실서버 = LAN 흐름)

MFC 시뮬/백오피스 입고 발주 → 승인 → (R-27) cdc-outbound TRF `TRF-SR-…` READY → DC 시뮬 **새 작업 알림**(`.dc-alert`, MFC 이름·온도대·상품, [가상 작업자]/[PDA 로 직접], × = 나중에) → 실행기 → 피킹 → 분배·패킹 → 검품 → 배차(닫혔으면 자동 용차) → 입차·상차 → 출발 → DC 시뮬 [MFC 도착] → MFC 하차 인계 → (R-29) 정차 출발·운행 종료 자동 → MFC 수령·품질검사·적치 → 재고 반영(TRF 탭 MFC 블록에 실시간).

LAN 끝까지 확인된 건: SR-4987(상온) · 계란 T286575(냉장, PDA, 재고 94) · 냉동 T485364 출발 · T830694(용차 TO-20261127-016, TRANSIT_RECONCILED).

## 4. 코드 지도

| 파일 | 역할 |
|---|---|
| `src/backend/http/lanRun.ts` | 실행기 `runLanOne(deps, {mfcId, skus, qty, pda, pdaWaitMin, resumeTrfId}, onStep)`. 이어 하기(출고일 = transport-request, 없으면 READY 규칙), Wave 없으면 만들고 PLANNED 면 배포, 끝난 단계 건너뜀, 자동 피킹은 이 Wave PICK 작업만 재배정→착수→실적, dispatch → HELD ORDER_CLOSED/READY_UNREACHABLE/지시서 없음이면 `spotOrder`(빈 차 먼저, 409 면 취소+다시 보류 후 다음 차). PDA 모드는 단계마다 2초 폴링·QR 코드 목록 제공, 안 실은 박스 있으면 출발 안 함 |
| `src/ui/lanRunStore.ts` | 실행 상태(steps·busy·mode·trfId → sessionStorage `cdc-sim-lan-trf`) |
| `src/ui/LanIncoming.tsx` | 새 TRF 알림 · `startLanRun` |
| `src/ui/LanTrfFlow.tsx` | TRF 탭 흐름 카드(1~11단계, MFC 도착 단추, MFC 블록, 로그) — 접기/펼치기 |
| `src/ui/lanRefs.tsx` | 짧은 번호·백오피스 링크(`DC_BACKOFFICE_URL` https://192.168.0.40:8447), TRF 상품 캐시 `TrfLine` |
| `src/ui/lanMfc.ts` | MFC 쪽 읽기(`MFC_SUP_ACCOUNTS` — 이 PC 엔 1호점 BJG 비밀번호만) |
| `src/ui/lanAdmin.tsx` | 관리 탭 LAN 표(인계·지난 TRF·작업·R/T, 5초) |
| `src/ui/LeftPanel.tsx` | QR 팝업(한 번에 하나, body 포털), 새 작업 칸(마지막 확인 시각·오류), 시험 TRF 접힘, 실서버 연결 n/n, 칸 카드 맨 위 |
| `src/ui/RightPanel.tsx`·`Boards.tsx` | 실서버 운송 탭 `LanTransport` + 가상 운송, 관리 탭 LAN 위 · 가상 현장 아래 |
| `src/ui/WorkerFlow.tsx` | 작업자 따라가기 카드 — 다른 탭 누르면 자동 접힘(e10c659) |
| `server/simAuth.ts` | 다른 PC 토큰: `.sim-auth-allow`(gitignore, 요청마다 읽음), `/sim-auth/recent`(루프백만) |
| `scripts/lan-*.ts` | `lan-e2e-supply`(공급→승인→자동 이어 하기→도착), `lan-resume`(trfId 로 이어 하기), `lan-trip-step`(arrive·stop-depart·end·cancel-order), `lan-check-r27` |
| `test/lanRunPda.test.ts` | 가짜 서버로 PDA 흐름·안 실은 박스·용차 409→다음 차 (시험 전체 62) |

실서버 모드에서도 가상 현장 엔진은 돈다(엔진은 늘 MockBackend, LAN 에 안 씀).

## 5. 열려 있는 일 (우선순위 순)

1. **다른 PC(192.168.0.32)에서 새 작업 알림이 안 뜸** — 토큰 발급은 정상(`/sim-auth/recent` 확인). 사용자에게 그 PC 설정 탭 "새 작업" 칸(마지막 확인 시각·오류) 화면을 받기로 함 → 받으면 오류 문구로 원인 찾기.
2. **T859483(애호박, 냉장)·T390969(미역국)** — 같은 날 두 번째 TRF. 사용자가 알림/목록에서 [PDA 로 작업] 또는 [가상 작업자] 다시 누르면 실행기가 자동 용차. T390969 피킹은 끝나 있음.
3. 제안만 하고 답 없는 것: 칸 카드에 LAN 실재고 · R/T 회수 백엔드 요청 · PDA next-tasks waveId 필터 사용 요청 · 휠소터 동쪽 투입 표시.
4. 남의 일(기다림): **TE-1** StopArrived 발행 — PC1 백엔드 배포 대기 · **C-03** PDA 상차완료가 안 실은 박스 무시 — PC3(mfc_app) 연락 안 됨, 실행기가 대신 출발을 막음 · DC 화면 세션이 백오피스 "운행 기록 없음"(출고일로 운행 찾기) 고치는 중.

## 6. 백엔드 상태 요약

R-27(공급 요청 → TRF, mfc-inbound 0.23.0) · R-28(READY 출고일) · R-29(인계 → 정차 출발·운행 종료 자동, transport-execution 0.5.0) · R-30(이월·용차) 모두 **LAN 배포됨**. cdc-outbound 0.30.1 인수 조회에 conditions, 0.34.0 next-tasks waveId/trfId 필터(시뮬 안 씀). C-02 반영됨, C-03 열림. 자세한 건 `docs/backend-requests.md`·`docs/client-requests.md`.

## 7. 시작할 때 할 일

1. `git pull` → `git log --oneline -5` 로 e10c659 이후 바뀐 것 확인.
2. ListAgents 로 세션 이름 확인, 받은 메시지 있으면 먼저 처리.
3. 사용자가 다른 PC 화면을 주면 §5-1 부터.
