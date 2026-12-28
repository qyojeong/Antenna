# 앤테나 (Antenna)

**근거를 보고 예측하는 AI 투자 플랫폼**

종목에 대한 판단을 근거와 함께 남기고, 그 예측을 고칠 수 없게 블록체인에 기록한 뒤, 만기에 실제 종가로 채점합니다.

![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_6-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_18-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_8-DC382D?style=flat-square&logo=redis&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity_0.8.28-363636?style=flat-square&logo=solidity&logoColor=white)

| 항목 | 내용 |
|---|---|
| 과정 | SSAFY 15기 특화 프로젝트 (블록체인 예측 트랙) |
| 기간 | 2026.08.18 ~ 2026.10.02 (7주) |
| 인원 | 6명 |
| 배포 | 프로젝트 기간에 `stock-antenna.com`에서 운영 |
| 담당 | 박효정: 프론트엔드 (모의투자, 이벤트 랭킹, 예측 등록), 모의투자 시즌 조회 API |

## 목차

1. [프로젝트 소개](#1-프로젝트-소개)
2. [주요 기능](#2-주요-기능)
3. [화면](#3-화면)
4. [아키텍처](#4-아키텍처)
5. [기술 스택](#5-기술-스택)
6. [담당 역할](#6-담당-역할)
7. [트러블슈팅](#7-트러블슈팅)
8. [실행 방법](#8-실행-방법)
9. [폴더 구조](#9-폴더-구조)
10. [문서](#10-문서)

## 1. 프로젝트 소개

주식 예측은 맞힌 것만 기억에 남기 쉽습니다. 틀린 예측은 지우거나 고치면 그만이라, 누가 정말 잘 맞히는지 알기가 어렵습니다. 앤테나는 한 번 올린 예측을 아무도 고칠 수 없게 만들어서 이 문제를 풀어 보려고 한 서비스입니다.

1. 방향, 목표가, 기간, 근거를 적고 지갑으로 서명해서 예측을 등록합니다.
2. 서버는 예측 내용을 해시로 바꾸고, 10분마다 모아서 머클루트 하나를 체인에 올립니다.
3. 체인에 올라간 뒤에는 서버에서 내용을 바꿔도 증명이 어긋나서 바로 드러납니다.
4. 만기가 되면 실제 종가로 채점해서 랭킹에 반영합니다.

사용자도 브라우저에서 커밋 해시, 배치 포함 여부, 서명자, 판정 종가를 직접 확인할 수 있습니다.

## 2. 주요 기능

| 영역 | 내용 |
|---|---|
| 인사이트 | 지수와 환율, 종목 탐색과 상세, 기업 개요와 재무, AI 시장 브리핑, 투자 포인트 |
| 예측 | 방향, 목표가, 기간(3~90 영업일), 근거를 담은 예측 등록과 만기 자동 판정 |
| 온체인 검증 | 커밋 원장, 앵커 배치 상세, 예측별 4단계 검산 |
| 모의투자 | 실제 과거 주가로 하는 연습, 주문과 하루 진행, 매매일지, 결과와 AI 복기 |
| 채널과 구독 | 예측가 랭킹, 채널 프로필, 유료 구독으로 근거 열람 |
| 커뮤니티 | 리포트 발행, 글과 댓글, 공감, 신고 |
| 이벤트 | 업앤다운 배팅 이벤트, 이벤트 순위, 온체인 정산 |
| 지갑과 토큰 | 지갑 연동, ANT 토큰 잔액과 원장 |

## 3. 화면

| 인사이트 홈 | 종목 상세 |
|---|---|
| ![인사이트 홈](docs/screenshots/final-home.jpg) | ![종목 상세](docs/screenshots/final-stock-detail.jpg) |

| 예측 등록 | 내 예측 현황 |
|---|---|
| ![예측 등록](docs/screenshots/final-predict-new.jpg) | ![내 예측 현황](docs/screenshots/final-predict-list.jpg) |

| 모의투자 홈 | 모의투자 진행 |
|---|---|
| ![모의투자 홈](docs/screenshots/final-sim-home.jpg) | ![모의투자 진행](docs/screenshots/final-sim-play.jpg) |

| 모의투자 결과 | 모의투자 기록 |
|---|---|
| ![모의투자 결과](docs/screenshots/final-sim-result.jpg) | ![모의투자 기록](docs/screenshots/final-sim-history.jpg) |

| 이벤트 랭킹 | 4단계 검산 |
|---|---|
| ![이벤트 랭킹](docs/screenshots/final-ranking-event.jpg) | ![4단계 검산](docs/screenshots/final-verify.jpg) |

## 4. 아키텍처

```mermaid
flowchart LR
    U[브라우저<br/>React, ethers] --> N[Nginx]
    N -->|/| F[정적 파일]
    N -->|/api/v1| B[Spring Boot]
    B --> P[(PostgreSQL)]
    B --> R[(Redis)]
    B <-->|web3j| C[SSAFY EVM 체인<br/>CommitAnchor, PredictToken,<br/>PredictionEventPool]
    X[공공데이터포털, 한국수출입은행,<br/>DART, 네이버 뉴스] --> B
    L[LLM, GPU vLLM] --> B
```

- **예측 기록**: 예측마다 거래를 보내지 않고, 10분 단위로 묶어 머클루트 하나만 올립니다.
- **키 분리**: 관리자 키와 앵커 전송용 키를 나눴고, 서버는 관리자 키를 읽지 않습니다.
- **비동기 처리**: 온체인 작업이 있는 요청은 `202`와 작업 번호를 먼저 돌려주고, 화면이 결과를 다시 조회합니다.
- **중복 방지**: 되돌릴 수 없는 요청은 `Idempotency-Key`를 받습니다.

## 5. 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | React 19, TypeScript 6, Vite 8, React Router 7, ethers 6 |
| Backend | Java 21, Spring Boot 4.1, Spring Security (OAuth2), Spring Data JPA, web3j |
| Data | PostgreSQL 18, Redis 8 |
| Blockchain | Solidity 0.8.28, Hardhat, SSAFY EVM |
| Infra | Docker Compose, Nginx, Let's Encrypt, GitLab CI |
| Test | JUnit 5, Testcontainers, Hardhat |

## 6. 담당 역할

모의투자 화면을 처음부터 끝까지 맡았고, 여기에 필요한 시즌 데이터 생성과 조회 API도 일부 만들었습니다. 커밋은 173건입니다(머지 제외, 팀 전체 1,074건).

| 영역 | 구현 내용 |
|---|---|
| 모의투자 화면 | 홈, 시즌 상세와 참가, 진행, 매매일지, 결과, 기록 화면과 온보딩 |
| 차트와 보조지표 | 캔들 차트, 이동평균과 RSI 등 지표 계산, 종목 고르기, 포트폴리오 도넛, 진행 화면 안내 |
| 모의투자 API | 실제 과거 주가로 연습 시즌을 만드는 초기 데이터 생성, 시즌 목록과 상세, 종목, 가격 조회 |
| 예측 등록 | 브라우저의 해시 계산과 서명 문자열을 백엔드 규격에 맞춤, 등록 진행 애니메이션, 내 예측 현황 |
| 온체인 검산 | 4단계 검산 중 1단계(브라우저에서 커밋 해시를 다시 계산해 대조) |
| 이벤트 랭킹 | 이벤트 순위 탭, 시상대 화면, 동점 기준 표시 |
| 공통 UI | 글자 크기와 굵기 토큰화, 반응형 상단바, 야간 배경 화면, 리포트 본문 가독성 |

## 7. 트러블슈팅

### 7-1. 다음 날로 넘기면 매수가 안 되던 문제

모의투자에서 다음 영업일로 넘기면 매수 가능 수량이 0주로 나오고 주문 버튼이 잠겼습니다.

서버는 미래 가격이 새어 나가지 않도록 현재 진행일까지의 가격만 보내 줍니다. 그런데 화면에서는 종목별 가격을 처음 한 번만 받아서 계속 쓰고 있었습니다. 날짜가 넘어가도 새 종가를 받지 않으니 살 수 있는 수량을 계산하지 못한 것이었습니다. 진행일이 바뀔 때마다 가격을 새로 받도록 고쳤습니다.

### 7-2. 이어서 하기를 누르면 오류 화면이 뜨던 문제

진행 화면에 들어갈 때마다 `Rendered more hooks than during the previous render` 오류가 났습니다.

차트 높이를 계산하는 훅을 새로 넣으면서, 로딩 중일 때 먼저 `return`하는 코드보다 아래에 둔 게 원인이었습니다. 로딩이 끝나는 순간 훅 개수가 달라져서 React가 렌더링을 멈춘 것입니다. 훅을 `return` 위로 옮기고, 로딩에서 본문으로 넘어가는 상황을 다시 만들어 정상 동작을 확인했습니다.

### 7-3. 로그인하자마자 로그아웃되던 문제

개발용 임시 로그인으로 들어가면 API를 호출하는 화면마다 로그인 페이지로 튕겼습니다.

토큰 없이 보낸 요청에서 `401`을 받아도 세션이 만료된 것으로 처리하고 있었습니다. 당시 백엔드는 아직 없는 API에도 `401`을 줬기 때문에 상태 코드만 보고는 구분이 안 됐습니다. 그래서 토큰을 갖고 있던 경우에만 로그아웃하도록 조건을 추가했습니다.

### 7-4. 시즌 초반에 보조지표가 비어 있던 문제

60일짜리 시즌에서 60일 이동평균을 그리면 마지막 날에야 값이 하나 나왔습니다.

시즌 시작 전 가격도 함께 내려보내서 첫날부터 지표가 보이도록 했습니다. 대신 진행일 이후의 가격은 서버 쿼리에서 막아, 개발자 도구를 열어도 미리 볼 수 없습니다. 지표 계산은 실제 종가 180개로 파이썬 계산 결과와 비교했고 오차가 없었습니다.

### 7-5. 안 보이는 이미지까지 내려받던 문제

모바일 로그인 화면에서는 캐릭터를 숨겨 두었는데도 950KB짜리 이미지를 매번 받고 있었습니다. `display: none`으로 가려도 다운로드는 그대로 일어나기 때문입니다.

`<picture>`에 화면 폭과 움직임 줄이기 설정을 조건으로 걸어서, 실제로 보이는 파일만 받도록 바꿨습니다.

## 8. 실행 방법

**준비물**: Java 21, Node.js, Docker

```bash
# 1. PostgreSQL, Redis
docker compose up -d

# 2. 백엔드
cp backend/.env.example backend/.env    # 외부 API 키와 체인 주소 입력
cd backend && ./gradlew bootRun

# 3. 프론트엔드 (새 터미널)
cp frontend/.env.example frontend/.env
cd frontend && npm install && npm run dev
```

컨트랙트를 로컬에서 실행할 때만 아래를 추가합니다.

```bash
cd contracts && npm install
npx hardhat node         # 터미널 1
npm run deploy:local     # 터미널 2
```

테스트와 정적 검사는 다음과 같습니다.

```bash
cd backend && ./gradlew test
cd frontend && npm run typecheck && npm run lint
cd contracts && npm test
```

비밀값은 환경변수로 받으며 저장소에는 예시 파일만 있습니다.

## 9. 폴더 구조

```text
backend/     Spring Boot API 서버, 수집과 판정 배치
frontend/    React 웹 클라이언트
contracts/   Solidity 컨트랙트, 배포와 복구 스크립트
infra/       Nginx 설정
docs/        API 명세서, ERD, 화면설계서, 화면 이미지
exec/        포팅 매뉴얼
```

## 10. 문서

- [API 명세서](docs/앤테나_API_명세서.html)
- [ERD](docs/앤테나_ERD.html)
- [화면설계서](docs/화면설계서.md)
- [포팅 매뉴얼](exec/A507_포팅매뉴얼.pdf)

---

이 저장소는 SSAFY GitLab에서 진행한 팀 프로젝트를 커밋 이력과 함께 옮긴 사본입니다.
