# 안녕하세요, 류준영입니다

**생활체육 배구 플랫폼 배구구를 혼자 만들어 운영하는 개발자입니다.**

[포트폴리오](https://slippecat.github.io) · [배구구](https://baegugu.com) · [ryjun91@gmail.com](mailto:ryjun91@gmail.com)

배구와 학교, 제가 오래 있던 현장의 불편을 고민하고 해결할 방법을 찾아 실행합니다. 초등학교 교사로 7년 일한 뒤 개발자로 옮겼고, 2025년 7월부터 배구구를 만들고 있습니다. 사용자 기록에서 문제를 찾고, 고친 뒤에는 결과를 다시 확인합니다.

---

## 배구구 (Baegugu)

대회·팀·모집 정보를 한곳에 모은 생활체육 배구 커뮤니티 플랫폼입니다. 기획·설계 결정·검증·운영은 제가 하고, 구현은 대부분 Claude Code가 합니다.

[웹](https://baegugu.com) · [iOS](https://apps.apple.com/us/app/%EB%B0%B0%EA%B5%AC%EA%B5%AC/id6757256785) · [Android](https://play.google.com/store/apps/details?id=com.baegugu.app)

**풀어 온 문제**

- **검색 결과 0건 줄이기** — 결과가 없던 원인이 검색 기능이 아니라 등록된 팀 부족임을 확인하고, 등록되지 않은 팀도 대회 참가 기록으로 찾을 수 있게 했습니다.
- **답 없는 가입 신청 정리** — 운영진이 떠난 동호회에 쌓이던 가입 신청을 7일째 근처 동호회 안내, 30일 뒤 자동 닫기로 정리했습니다. 예전 앱 버전과도 호환되게 넣었습니다.
- **서버 오류 줄이기** — 앱을 열 때 요청이 몰려 DB 연결이 모자라던 문제를, 반복 SQL을 묶고 연결 한도를 조정해 해결했습니다.
- **검색어 해석 속도 개선** — 문장 검색에서 Gemini 해석을 기다리던 시간을, 실제 검색어로 결과를 비교한 뒤 규칙 방식으로 바꿔 없앴습니다.

**저장소**

| 저장소 | 내용 |
|---|---|
| [`baegugu-code-samples`](https://github.com/SLIPPECAT/baegugu-code-samples) | 서버 코드 발췌(읽기용). 위 사례의 코드·테스트·기획 문서와 AI 작업 규칙 |
| `Baegugu` <sub>private</sub> | 서버(Spring Boot) · 웹(Next.js) |
| `baegugu_app` <sub>private</sub> | 앱(Flutter) |
| `baegugu-review` <sub>private</sub> | 경기 비디오 판독 보조 시스템(Node.js · OBS). 기록관이 아이패드에서 최근 2분 경기 장면을 프레임 단위로 확인하는 로컬 시스템으로, 판독 경로는 전 구간 오프라인으로 동작합니다 |

`Server` Spring Boot · JPA · PostgreSQL · Redis &nbsp;|&nbsp; `Web` Next.js · TypeScript &nbsp;|&nbsp; `App` Flutter · Riverpod &nbsp;|&nbsp; `Infra` GCP Cloud Run · Cloud SQL &nbsp;|&nbsp; `Auth/Push` Firebase · FCM

## 다른 프로젝트

- **[tap-me-volleyball](https://github.com/SLIPPECAT/tap-me-volleyball)** — 휴대폰으로 찍은 배구 경기 영상에서 자기를 한 번 탭하면, 나를 따라가는 세로 하이라이트를 만들어 줍니다. 배구구 기능으로 만들어 Meta AI Developer Hackathon 2026에 냈습니다(Muse Spark · SAM 3.1).
- **[quorum](https://github.com/SLIPPECAT/quorum)** — 여러 사람이 합의해야 하는 일정을 하나의 AI 에이전트 세션에서 같이 정하는 도구입니다. c0mpiled-17 Seoul 해커톤에서 만들었습니다.
- **[linelock](https://github.com/SLIPPECAT/linelock)** — 화면의 글을 한 줄씩 정해진 속도로 칠해 나가는 읽기 집중 도우미입니다. OS 내장 OCR로 어떤 앱의 글이든 그대로 읽습니다(macOS · Windows).

## 일하는 방식

2025년 초기 화면까지는 직접 코드를 썼고, 지금은 구현을 코딩 에이전트에 맡깁니다. 저는 문제를 정하고 설계를 결정한 뒤, 테스트와 운영 데이터로 결과를 확인합니다.

- 레포마다 에이전트가 따를 작업 규칙과 확인 명령(테스트 · 타입 검사 · 화면 확인)을 둡니다. 일부는 [`ai-workflow/`](https://github.com/SLIPPECAT/baegugu-code-samples/tree/main/ai-workflow)에 공개했습니다.
- 머지만으로는 배포되지 않게 해, 배포는 직접 정합니다.
- 앱 출시, 지표 추출, 사용자 인터뷰 준비처럼 반복되는 일은 정해 둔 절차와 정기 실행으로 넘깁니다.

## 기술

- **서버** Java · Spring Boot · JPA · Python
- **데이터** PostgreSQL · Redis
- **웹 · 앱** Next.js · TypeScript · Flutter
- **인프라** GCP(Cloud Run · Cloud SQL · Cloud Build · Cloud Tasks) · Vercel
- **AI** Gemini · Claude · OpenAI API 연동, Claude Code

## 경력

| 기간 | |
|---|---|
| 2025.07 — 현재 | 배구구 1인 개발·운영 (2026.11 개인사업자 등록) |
| 2026.09 — 2026.12 | 서울당서초등학교 AI 교육 코디네이터 |
| 2023.06 — 2025.10 | 큐리온 코리아 책임연구원 |
| 2016.03 — 2023.02 | 서울시 초등학교 교사 |

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=SLIPPECAT&theme=tokyonight&hide_border=true"/>
</p>
