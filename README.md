# 홍민애 (Hong Min-ae)

**Java/Spring Boot 백엔드 개발자 · AI 기반 Product Engineer**

Java와 Spring Boot 기반 백엔드 설계와 문제 추적 역량에 서비스 기획, 외주 출시 관리, 현장 데이터 구조화, AI 코딩 도구 활용을 결합한 개발자입니다.

- **Email**: [hong-minae@naver.com](mailto:hong-minae@naver.com)
- **Resume**: [meohin.github.io](https://meohin.github.io/)
- **Portfolio**: [meohin.github.io/#attachments](https://meohin.github.io/#attachments) (HTML 슬라이드 9종)
- **Blog**: [blog.naver.com/meohin](https://blog.naver.com/meohin)
- **GitHub**: [github.com/MEOHIN](https://github.com/MEOHIN)

---

## About

- Java와 Spring Boot를 중심으로 REST API 설계, 상태 기반 데이터 정합성 검증, 예외 체인 추적, `@WebMvcTest` 기반 테스트를 구현해 왔습니다.
- 기획 문서와 설계 기준을 먼저 확정한 뒤 AI 코딩 도구(Claude Code, Codex CLI)로 프로토타입을 구현하고, 테스트 검증과 실사용 기반 UX 개선 사이클을 운영합니다.
- 마이브레인즈에서 외주 2곳(4,600만 원) 협업과 WBS 일정 관리, 80개 화면 검수 후 스토어 출시를 완료했고, ㈜장이에서 198개 제조 품목 전수조사 및 자동 집계 표 구축으로 재고 오차(최대 천 단위 → 십 단위 미만)와 유료 솔루션 비용(0원)을 개선했습니다.

---

## Tech Stack

| 구분 | 기술 |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Spring Data JPA, Spring Security, REST API, Kotlin, Python, FastAPI, SQLAlchemy, Alembic |
| **Frontend** | Next.js, React, TypeScript, JavaScript, Thymeleaf, HTML5/CSS3, Tailwind CSS |
| **Database & Infra** | MySQL, PostgreSQL, SQLite, AWS Lightsail, AWS S3, Nginx, Git, GitHub, GitHub Actions, GitLab |
| **AI & Product / QA** | Claude Code, Codex CLI, Python (Selenium), Figma, WBS, QA, Excel, Google Sheets |

---

## Projects

### [음성 업무일지](https://github.com/MEOHIN/voice-worklog) — 말로 기록하면 업무일지 양식을 채워 주는 웹 앱 *(Personal · MVP 완성)*
`Python` `FastAPI` `SQLite` `SQLAlchemy` `Next.js` `TypeScript` `OpenAI STT` `Claude API` `GitHub Actions` `Claude Code`
- **[데모 영상 (89초)](https://youtu.be/VXAvOU0977o)**: 녹음 → 자동 정리 → 근거 확인 → PDF → 이월 → 검색
- **설계**: 아키텍처·기능 구조·정보구조 문서와 ADR 12개를 정리하고, STT·LLM·PDF를 Port/Adapter로 분리해 API 키 없이도 Fake 어댑터로 실행·테스트 가능
- **LLM 결과 검증**: 모델이 제시한 근거 문장이 받아 적은 글에 실제로 있는지 서버 코드로 대조해 항목별 상태 표시
- **검사·배포**: 푸시마다 GitHub Actions로 테스트·린트·타입·빌드를 검사하고(백엔드 테스트 65개), 통과한 커밋만 개인 서버에 자동 반영하며 실패 시 이전 버전과 DB로 복구

### Threads 게시물 자동화 도구 — 소재 수집부터 AI 초안 생성·예약 발행을 잇는 웹 앱 *(Personal · 진행 중)*
`Python` `FastAPI` `SQLite` `SQLAlchemy` `Alembic` `React` `TypeScript` `Claude Code`
- **기획·설계**: 목표, 기술 명세, 논리 구조, 기능 목록과 구현 전 쟁점을 문서로 확정한 뒤 아키텍처·기능구조도·정보구조도·TDD 개발 전략 산출
- **프로토타입 구현**: Claude Code를 활용해 25커밋 규모의 초안 구현, 9개 도메인 계층 분리와 콘텐츠 6단계 상태 전이·연속 3회 발행 실패 시 자동 중지 규칙 구성
- **검증·개선**: 백엔드 `pytest` 262개 통과(외부 서비스 호출 테스트 3개 제외) 및 기본 기능 동작 확인 후, 실사용 기반 UX 개선점 탐색 중

### [SSOUL](https://github.com/prgrms-web-devcourse-final-project/WEB6_8_HaeDokCoding_BE) — AI 기반 칵테일 추천 및 커뮤니티 플랫폼 *(Team)*
`Java` `Spring Boot` `Spring Data JPA` `MySQL` `AWS S3`
- **MyBar API**: 칵테일 저장(킵)·해제·복원 및 커서 기반 페이지네이션 구현, 순차 재요청 시 기존 기록 복원 로직으로 데이터·활동 점수 중복 방지
- **알림·회원 API**: 알림 커서 기반 목록 조회·설정(on/off)·읽음·삭제 API와 회원 관리·활동 이력·마이페이지·등급 API 개발
- **테스트·트러블슈팅**: `@WebMvcTest` 컨트롤러 테스트 4건 작성, Git 커밋 비교와 예외 체인 추적으로 AWS S3 리전 설정 누락을 특정하고 기동 복구 후 GitHub Gist로 팀 공유

### [BOOKBOOK](https://github.com/prgrms-be-devcourse/NBE6-8-2-Team01) — 개인 간 도서 공유 및 대여 플랫폼 *(Team)*
`Java` `Kotlin` `Spring Boot` `Spring Data JPA` `MySQL`
- **기획·도서 관리**: P2P 도서 대여 서비스 기획 주도, 등록한 도서·빌린 도서·찜한 도서 목록 조회 구현
- **상태 정합성 개선**: 동일 게시글 재대여 오류를 재현한 뒤 반납 시 `APPROVED` 대여 기록만 `FINISHED`로 전환하도록 수정해 대여 건별 독립 리뷰 지원
- **언어 전환**: 1차 Java 구현 후 2차 과제로 AI 도구를 활용해 Kotlin으로 전환

### [Grids & Circles](https://github.com/prgrms-be-devcourse/NBE6-8-1-Team2) — 카페 메뉴 및 주문 관리 서비스 *(Team)*
`Next.js` `React` `TypeScript` `Tailwind CSS` `Spring Boot`
- **프론트엔드 개발**: Claude를 활용해 Next.js 기반 메뉴·주문·매출 화면 UI 구현 및 백엔드 API 연동
- **백엔드 수정**: 메뉴 이미지 업로드에 필요한 Spring Boot 컨트롤러, 설정 및 이미지 필드 처리 일부 수정

### [TimeTrainer](https://github.com/MEOHIN/todo-pe) — 작업 시간 예측 및 관리 서비스 *(Personal)*
`Java` `Spring Boot` `Spring Data JPA` `MySQL` `AWS Lightsail` `Nginx`
- **데이터 설계·SQL**: 작업(`Task`)과 측정 기록(`TaskMeasures`)을 1:N으로 분리하고 네이티브 SQL로 최신 측정 이력 조회
- **상태 관리·타이머**: `TaskStatus` enum(`STANDBY`, `ING`, `PAUSE`) 기반 상태 전환, DB에 저장된 시각과 누적 시간을 기준으로 계산하는 1초 단위 타이머 및 예상·실제 시간 비교 그래프 구현
- **인증·배포**: Spring Security 및 `AuthenticationProvider` 인증 구현, 요구사항 설계부터 649커밋(개발 기록 199건) 개발 및 AWS Lightsail·Nginx·SSL 배포

---

## Portfolio (HTML 슬라이드)

> 진행 중 프로젝트 강조 · 클릭 시 16:9 슬라이드 열기 · 전체 목록: [meohin.github.io/#attachments](https://meohin.github.io/#attachments)

**⭐ [03. Threads 게시물 자동화 도구](https://meohin.github.io/portfolio/03_Threads_%EC%9E%90%EB%8F%99%ED%99%94%EB%8F%84%EA%B5%AC/)** *(진행 중 · 2026.12 ~ · 9장 · AI Product Engineering)*
기획·설계 기준 확정 후 Claude Code로 초안(25커밋) 구현 · 9개 도메인 계층 분리 · 6단계 상태 전이 · `pytest` 262개 통과 · 실사용 UX 개선 사이클 진행 중

| 포트폴리오 | 내용 | 분량 |
| :--- | :--- | :---: |
| [00. 종합 포트폴리오](https://meohin.github.io/portfolio/00_%EC%A2%85%ED%95%A9_%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4/) | Java/Spring 백엔드 · 현장 문제 해결 · AI 활용 핵심 3종 통합 요약 | 13장 |
| [01. SSOUL](https://meohin.github.io/portfolio/01_SSOUL/) | 8인 팀 AI 칵테일 추천 · MyBar 재저장·커서 조회·S3 예외 추적 | 7장 |
| [02. TimeTrainer](https://meohin.github.io/portfolio/02_TimeTrainer/) | 개인 서비스 649커밋 · 1:N 모델링·네이티브 SQL·AWS Lightsail 배포 | 8장 |
| [04. BOOKBOOK](https://meohin.github.io/portfolio/04_BOOKBOOK/) | 5인 팀 P2P 도서 대여 · 기획 주도·반납 상태 정합성·AI Kotlin 전환 | 8장 |
| [05. Grids & Circles](https://meohin.github.io/portfolio/05_Grids_and_Circles/) | 5인 팀 카페 주문 · Claude 활용 Next.js UI·이미지 업로드 BE 수정 | 7장 |
| [06. MEBOARD](https://meohin.github.io/portfolio/06_MEBOARD/) | 개인 게시판 · 19일 CRUD·JPA 연관관계·Security 회원 관리 | 6장 |
| [07. SBB (SpringBootBoard)](https://meohin.github.io/portfolio/07_SBB/) | Spring 입문 게시판 · H2/PostgreSQL 분리·BCrypt·Lightsail SSL 배포 | 6장 |
| [08. 재고 관리 개선](https://meohin.github.io/portfolio/08_Inventory/) | 198개 품목 전수조사 · 입출고 기록과 Google Sheets 재고 집계 자동화 | 8장 |

---

## Experience, Education & Certification

### Certification
- **SQL개발자 (SQLD)** | 한국데이터산업진흥원 *(2026.12.04 최종합격)*

### Work Experience
- **㈜장이** — 재고관리, CS 창구 담당 *(2026.01 - 2026.04)*
  - 198개 제조 품목 전수조사 및 마스터·입출고 기록을 분리한 Google Sheets 자동 집계 표 구축(재고 오차 최대 천 단위 → 십 단위 미만 축소, 유료 솔루션 대체로 비용 0원)
  - 협력업체별 미회수 비교표·비용 자동 계산표 정비 및 발주·입출고·고객 응대 매뉴얼 작성
- **마이브레인즈** — 개발팀 주임 · 공동 창업 멤버 *(2020.06 - 2021.01)*
  - AI 영어 학습 서비스 '리딩퍼센트' 요구사항명세서 및 Figma 와이어프레임 문구 작성
  - 외주 2곳(디자인 1,100만 원·개발 3,500만 원) WBS 일정 관리, Python·Selenium 웹 크롤러 4건 작성, 80개 화면 검수 및 QA 검수서 작성 후 Google Play·App Store 출시 완료

### Education
- **AI·SW 풀스택 부트캠프** | 인프랩 (ICT 이노런) *(2026.08 - 2026.11)*
- **Java/Spring Boot 클라우드 기반 백엔드 엔지니어링 데브코스** | 프로그래머스 *(2025.05 - 2025.10)* — 팀 프로젝트 4건 수행, 피어리뷰 전 차수 4점 이상(최종 수행역량 평가자 전원 5점)
- **오픈소스 AI 실무형 인력양성교육** | WISET·KOSSA *(2020.04 - 2020.05)*
- **대구대학교 생명과학과 학사 졸업** *(2012.02 - 2017.02)*
