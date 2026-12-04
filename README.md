<div align="center">

<sub><a href="https://github.com/code-and-pick">PMart</a> · 가상 현장 시뮬레이터</sub>

# 🏭 PMart DC Simulation

**8,600평 중앙 물류센터를 3D 로 짓고, MFC 로 보낼 상품을 피킹 · 상차합니다**

<a href="https://github.com/code-and-pick"><img src="https://img.shields.io/badge/PMart_%EC%86%8C%EA%B0%9C-7C5CFF?style=for-the-badge&logo=github&logoColor=white" alt="PMart 소개"></a> <a href="https://github.com/code-and-pick/pmart-backend"><img src="https://img.shields.io/badge/%EB%B0%B1%EC%97%94%EB%93%9C-2B3150?style=for-the-badge&logo=springboot&logoColor=white" alt="백엔드"></a> <a href="https://github.com/code-and-pick/pmart-clients"><img src="https://img.shields.io/badge/%EC%95%B1%C2%B7%EC%9B%B9-2B3150?style=for-the-badge&logo=flutter&logoColor=white" alt="앱·웹"></a> <a href="https://github.com/code-and-pick/pmart-mfc-simulation"><img src="https://img.shields.io/badge/MFC_%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%ED%84%B0-2B3150?style=for-the-badge&logo=threedotjs&logoColor=white" alt="MFC 시뮬레이터"></a> <a href="https://github.com/code-and-pick/pmart-rider-simulation"><img src="https://img.shields.io/badge/%EB%9D%BC%EC%9D%B4%EB%8D%94_%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%ED%84%B0-2B3150?style=for-the-badge&logo=kakaotalk&logoColor=white" alt="라이더 시뮬레이터"></a>

<img src="docs/images/readme/tech-stack.png" width="820" alt="아키텍처 — 기술 스택">

<br>

<img src="docs/images/readme/cdc-hero.gif" width="820" alt="칠곡 DC 3D 가상 현장과 DC 작업자 PDA">

</div>

<br>

> **DC(중앙 물류센터)** 는 여러 동네 MFC 에 상품을 채워 주는 큰 창고입니다.<br>
> 이 시뮬레이터는 칠곡 DC 를 3D 로 돌려, MFC 보충 요청이 **피킹 → 분류 → 상차 → 출발**까지 서버에서 제대로 처리되는지 확인합니다.

<sub>📖 <b>TRF</b> MFC 보충 요청 한 건 &nbsp;·&nbsp; <b>Wave</b> 요청을 묶은 작업 단위 &nbsp;·&nbsp; <b>FEFO</b> 유통기한 빠른 것부터 &nbsp;·&nbsp; <b>DAS/DPS</b> 불·숫자로 담을 칸을 알려 주는 분류 설비</sub>

<table>
<tr>
<td align="center" width="25%">

### 📋 요청 접수
<sub>MFC 보충 요청(TRF)<br>재고 할당(FEFO)</sub>

</td>
<td align="center" width="25%">

### 🧺 피킹
<sub>Wave 로 묶어 배포<br>PDA 로 선반에서 담기</sub>

</td>
<td align="center" width="25%">

### 🔀 분류
<sub>DAS · DPS · 휠소터<br>오토스토어 · 검품</sub>

</td>
<td align="center" width="25%">

### 🚚 상차 · 출발
<sub>롤테이너 적재<br>간선 차량으로 MFC 행</sub>

</td>
</tr>
</table>

> [!TIP]
> MFC 요청 하나는 **트럭 한 번에** 실려 나갑니다. 상품을 담고 싣는 동안에는 DC 재고가 그대로이고, 트럭이 **실제로 출발할 때** 줄어듭니다. 서버와 같은 규칙입니다.

## 🎬 동작 화면

<div align="center">

**실제 DC 작업자 PDA 로 박스를 찍으면 3D 현장에 바로 반영**

<img src="docs/images/readme/cdc-sync.gif" width="760" alt="DC 작업자 PDA 박스 스캔과 DC 시뮬레이터">

</div>

## 🏢 어떤 센터인가요

경북 칠곡에 둔 **8,600평짜리 중앙 물류센터**(가상)입니다. 실제 퀵커머스 물류센터의 현장 후기와 기사 사진을 참고해서 층 구성과 설비를 맞췄습니다.

<table>
<tr>
<td width="33%" valign="top">

### 5층 · 상온 + 냉동
음료 · 상자 같은 무거운 상온 상품과 냉동식품

- 냉동은 **불빛이 담을 칸을 알려 주는 선반(DPS)**
- 상자는 **자동 분류기(휠소터)** 가 MFC 별로 나눔

</td>
<td width="33%" valign="top">

### 6층 · 냉장
야채 · 유제품

- 작업자가 지역별 바구니에 **나눠 담기(분배)**
- **불빛 라인(DAS)** 에서 MFC 별 상자에 넣기

</td>
<td width="33%" valign="top">

### 7층 · 생활용품
휴지 · 세제 같은 비식품

- **로봇 창고(오토스토어)** 가 상품통을 작업자 앞까지 가져옴

</td>
</tr>
</table>

- 📦 **보관 용량** 520만 개
- 🚚 **층마다 트럭 도크**가 있어 롤테이너(바퀴 달린 철제 카트)를 바로 싣습니다
- 🗺️ **공급 대상** MFC 5곳 — 부산 2곳 · 목포 · 세종 · 춘천

## 🚀 실행해 보기

Node.js 가 있으면 서버 없이 바로 띄울 수 있습니다.

```bash
npm install
npm run dev        # 브라우저에서 http://localhost:5182
```

| 명령 | 하는 일 |
|---|---|
| `npm test` | 테스트 실행 |
| `npm run typecheck` | 타입 검사 |
| `npm run build` | 배포용 빌드 (`dist/`) |
| `PMART_GATEWAY=http://<서버>:8080 npm run dev` | 실제 PMart 서버에 붙여서 실행 |

## ⚙️ 두 가지 모드

| | 🧪 혼자 돌리기 (기본) | 🔌 실제 서버에 붙이기 |
|---|---|---|
| **서버** | 필요 없음 — 브라우저 안에서 서버를 흉내 | PMart 백엔드 (게이트웨이 · DC 서비스) |
| **MFC 요청** | 시뮬레이터가 직접 만듦 | 실제 MFC 가 보낸 요청을 처리 |
| **언제 쓰나** | 화면 구경 · 개발 | 서버가 제대로 동작하는지 확인 |

## 🖥️ 화면 구성

[MFC 시뮬레이터](https://github.com/code-and-pick/pmart-mfc-simulation)와 같은 틀을 씁니다.

- **위** — 시계 · 배속 · 층 선택(5F · 6F · 7F)
- **왼쪽** — 운영 조건(인원 등)
- **오른쪽** — 지표 · 작업 상태판 · 로그
- **작업자를 클릭**하면 그 사람의 PDA 화면이, **선반 칸을 클릭**하면 칸에 든 재고가 뜹니다

MFC 시뮬레이터와 다른 점은 다루는 일입니다. MFC 는 주문을 포장해 라이더에게 넘기고, DC 는 **MFC 로 보낼 상품을 담아 트럭에 싣습니다.** 그래서 라이더 대신 트럭과 기사가 나옵니다.

## 📂 코드 구조

```
src/domain/    업무 규칙 · 센터 도면 · 바코드
src/backend/   서버와 대화하는 부분 (mock: 서버 흉내 / http: 실제 서버)
src/sim/       시뮬레이션 엔진 — 시계 · 작업자 · 이동 경로
src/render/    3D 화면 (react-three-fiber)
src/ui/        패널 · PDA 화면 · 상태판
server/        개발 서버 플러그인 (시험 계정 로그인)
test/          테스트 (Vitest)
```

## 📑 설계 · 개발 기록

| 문서 | 볼 수 있는 것 |
|---|---|
| [센터 설계](docs/design/cdc-design.md) | 층 배치 · 설비 · 작업 방식을 실제 자료로 정한 근거 |
| [백엔드 협업 요청서](docs/backend-requests.md) | 서버에 필요한 것들 |
| [작업 일지](docs/worklog/) | 날마다 무엇을 만들고 어떻게 검증했는지 |
