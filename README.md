<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/banner-dark.svg" />
  <img src="./assets/profile/banner-light.svg" width="100%" alt="Java로 서버를, React로 화면을. Full-Stack Developer" />
</picture>

<h1>주수민 <a href="./assets/ai-fluency-badge.png"><img src="./assets/profile/badge-claude.svg" width="28" height="28" alt="Claude AI Fluency 수료" title="Claude AI Fluency 수료" /></a> <a href="https://www.skills.google/course_templates/536"><img src="./assets/profile/badge-google.svg" width="28" height="28" alt="Google Skills 생성형 AI 소개 수료" title="Google Skills 생성형 AI 소개 수료" /></a> <a href="https://academy.openai.com/public/courses/ai-foundations-juzjs"><img src="./assets/profile/badge-openai.svg" width="28" height="28" alt="OpenAI Academy AI Foundations 수료" title="OpenAI Academy AI Foundations 수료" /></a> <a href="https://credentials.databricks.com/84c7a95f-7d44-4091-b856-751771aeb3fa"><img src="./assets/profile/badge-databricks.svg" width="28" height="28" alt="Databricks Generative AI Fundamentals 수료" title="Databricks Generative AI Fundamentals 수료" /></a></h1>

**Full-Stack Developer · Java / Spring Boot + React**

<a href="https://joopyter.shop"><img src="./assets/profile/link-portfolio.svg" height="38" alt="포트폴리오 보기" /></a>
<a href="https://joopyter.shop/#contact"><img src="./assets/profile/link-contact.svg" height="38" alt="연락하기" /></a>

[Projects](#projects) · [Tech Stack](#tech-stack) · [Experience](#experience--education)

</div>

## About Me

Java와 Spring Boot로 서버를 만들고 React로 화면을 개발합니다. 기능을 설계할 때는 사용자가 화면을 보고 어떤 결정을 내릴지 먼저 생각합니다.

## Projects

<p align="center">
  <a href="https://github.com/team-sweethan/DonWorry/pull/319"><img src="./assets/donworry.jpg" width="48%" alt="돈워리 보안 담당자의 조치 내역 화면" /></a>
  <a href="https://github.com/team-sweethan/DonWorry/pull/425"><img src="./assets/cakeshop.jpg" width="48%" alt="스윗한 케이크샵에서 연 돈워리 결제창" /></a>
</p>

### <img src="./assets/donworry.svg" width="34" height="24" alt="01"> [돈워리 (DonWorry)](https://github.com/team-sweethan/DonWorry) · 6인 팀장

**소상공인을 위한 모의 카드 결제·정산 서비스** · 신한DS 2차 · 2026.10 ~ 11

이상거래 조사 API와 React 화면을 개발했습니다. 결제 담당 팀원이 취업으로 교육을 먼저 마치면서 팀원들과 남은 일을 다시 나눴습니다. 저는 모의 결제창과 웹훅을 이어받아 첫 프로젝트인 케이크샵에 연결했습니다.

- **웹훅 재전송** · 모의 결제 알림을 개발하던 중 코드 리뷰에서 오류 가능성을 지적받았습니다. 보류 알림이 292번 실패한 상태라면 취소 알림은 한 번만 실패해도 재전송 한도(293회)에 걸리는 구조였습니다. 알림별로 횟수를 따로 세도록 고쳤고, MariaDB 테스트에서 같은 상황을 만들어 취소 알림의 첫 실패가 1회로 기록되는 것을 확인했습니다.
- **프론트엔드** · React와 TypeScript로 조사 사건 목록과 상세, 조치 내역, 관리자 홈, 모의 결제창 화면을 개발했습니다.
- **팀 의견 조율** · 첫 프로젝트에서 쓴 레이어드 구조를 유지하자는 의견과 Spring Modulith를 써 보자는 의견이 나왔습니다. 두 의견을 조율해 Spring Modulith로 업무별 모듈을 나누고 각 모듈 안에서는 레이어드 구조를 유지했습니다.

**Tech** · Spring Boot · Spring Modulith · JPA · React · TypeScript

[이상거래 조사 화면](https://github.com/team-sweethan/DonWorry/pull/319) · [웹훅 오류 수정과 테스트](https://github.com/team-sweethan/DonWorry/pull/457)

### <img src="./assets/cakeshop.svg" width="34" height="24" alt="02"> [스윗한 케이크샵](https://github.com/team-sweethan/cakeshop_refactoring) · 6인 팀장

**케이크 주문·픽업 쇼핑몰** · 신한DS 1차 · [2026.07 ~ 08 개발](https://github.com/team-sweethan/cakeshop) · 10 ~ 11 결제 연동

초기 ERD는 팀원들과 함께 설계했고 저는 회원과 장바구니 테이블을 맡았습니다. 소셜 로그인과 마이페이지를 개발했습니다. 관리자가 계정을 정지하면 그 회원의 로그인 세션을 모두 만료시켰습니다.

- **장바구니** · 결제 중에 다른 탭에서 수량을 바꾼 상품이 사라지지 않도록 주문 당시와 수량이 같은 항목만 지웠습니다.
- **결제 연동** · 돈워리의 모의 결제창을 연결해 고객이 결제창을 닫아도 매장에서 결과를 확인할 수 있게 했습니다. 결과를 받지 못한 결제는 1분마다 다시 조회하고 이미 만료된 주문에 카드 승인이 남아 있으면 취소를 요청합니다.

**Tech** · Spring Boot · Spring Security · MyBatis · MariaDB · Thymeleaf · AWS S3

[장바구니 수량 변경 처리](https://github.com/team-sweethan/cakeshop/pull/260) · [만료된 주문의 승인 취소](https://github.com/team-sweethan/cakeshop_refactoring/pull/30)

### <img src="./assets/travel.svg" width="34" height="24" alt="03"> [같이갈래? (TANTAN)](https://github.com/dustn5749/TANTAN) · 4인 팀원

**여행 동행을 구하고 일정을 나누는 커뮤니티** · KOSA 최종 프로젝트 팀 최우수상 · 2023

Oracle로 전체 DB를 설계하고 관리자 화면을 개발했습니다. 여행 일정과 동행 모집 글은 별도 테이블에 저장하고 두 테이블 모두 회원 ID로 작성자를 찾을 수 있게 했습니다.

관리자가 회원이나 게시글 목록을 열면 현재 페이지에 필요한 행만 조회하도록 만들었습니다. 대시보드에는 월별 가입자 수와 게시글 수를 한 그래프에서 비교하는 차트를 넣었습니다.

**Tech** · Spring Boot · MyBatis · Oracle · JavaScript · Chart.js

[전체 ERD 보기](./assets/travel-erd.jpg)

## Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| **Backend** | <img src="./assets/profile/tech/java.svg" width="36" height="36" alt="" title="Java" /> <img src="./assets/profile/tech/spring.svg" width="36" height="36" alt="" title="Spring" /> <img src="./assets/profile/tech/springsecurity.svg" width="36" height="36" alt="" title="Spring Security" /><br>**Java · Spring Boot** · Spring Security · Spring Modulith · JPA · MyBatis |
| **Frontend** | <img src="./assets/profile/tech/react.svg" width="36" height="36" alt="" title="React" /> <img src="./assets/profile/tech/typescript.svg" width="36" height="36" alt="" title="TypeScript" /> <img src="./assets/profile/tech/thymeleaf.svg" width="36" height="36" alt="" title="Thymeleaf" /> <img src="./assets/profile/tech/javascript.svg" width="36" height="36" alt="" title="JavaScript" /> <img src="./assets/profile/tech/html5.svg" width="36" height="36" alt="" title="HTML" /> <img src="./assets/profile/tech/css3.svg" width="36" height="36" alt="" title="CSS" /><br>**React · TypeScript** · Thymeleaf · JavaScript · HTML · CSS |
| **Database** | <img src="./assets/profile/tech/mariadb.svg" width="36" height="36" alt="" title="MariaDB" /> <img src="./assets/profile/tech/oracle.svg" width="36" height="36" alt="" title="Oracle" /> <img src="./assets/profile/tech/flyway.svg" width="36" height="36" alt="" title="Flyway" /><br>MariaDB · Oracle · Flyway |
| **Infra** | <img src="./assets/profile/tech/amazonwebservices.svg" width="36" height="36" alt="" title="AWS" /> <img src="./assets/profile/tech/docker.svg" width="36" height="36" alt="" title="Docker" /> <img src="./assets/profile/tech/githubactions.svg" width="36" height="36" alt="" title="GitHub Actions" /><br>AWS EC2 · S3 · Docker · GitHub Actions |
| **Data & AI** | <img src="./assets/profile/tech/python.svg" width="36" height="36" alt="" title="Python" /> <img src="./assets/profile/tech/pandas.svg" width="36" height="36" alt="" title="Pandas" /><br>Python · Pandas(캡스톤 사투리 번역) · YOLO(졸업 작품 길고양이 탐지) |

## Experience & Education

| 기간 | 경력과 교육 |
| :--- | :--- |
| 2026.05 ~ 2026.11 | **신한DS 금융SW 아카데미** 수료 · 두 프로젝트 모두 팀장 |
| 2023.05 ~ 2023.12 | **한국소프트웨어산업협회(KOSA)** Cloud 기반 ERP 개발 전문가 양성과정 수료 · 최종 프로젝트 최우수상 |
| 2022.09 ~ 2022.12 | **인타운 SI 사업부 개발팀 인턴** · SECO 코모스 ERP·MES 부품 조회 기능과 화면 개발 |
| 2017.02 ~ 2023.02 | **동서대학교** 인공지능응용학과 졸업 · 빅데이터전공(복수전공) |

**자격증** · 정보처리기사 · ADsP · SQLD

## 수료

- Google Skills — [생성형 AI 소개 (Introduction to Generative AI)](https://www.skills.google/course_templates/536) 수료, 2026.12
- Anthropic — [AI Fluency](./assets/ai-fluency-badge.png) 수료, 2026.12
- OpenAI Academy — [AI Foundations](https://academy.openai.com/public/courses/ai-foundations-juzjs) 수료, 2026.12
- Databricks Academy — [Generative AI Fundamentals](https://credentials.databricks.com/84c7a95f-7d44-4091-b856-751771aeb3fa) 수료, 2026.12
