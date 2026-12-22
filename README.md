<div align="center">

# 주수민 · ssume98

**Full-Stack Developer · Java / Spring Boot + React**

Java와 Spring Boot로 서버를 개발하고 React로 화면을 만듭니다.<br />
고객이 결제창을 닫아도 매장에서 결제 결과를 확인할 수 있게 만들었습니다.

![Java](https://img.shields.io/badge/Java-1F2937?style=flat)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

[**Portfolio · joopyter.shop**](https://joopyter.shop) · [Tech Stack](#tech-stack) · [Projects](#projects) · [Experience](#experience--education) · [Contact](https://joopyter.shop/#contact)

</div>

## About Me

- **팀장 경험** · 신한DS 금융SW 아카데미에서 두 프로젝트 모두 팀장을 맡았습니다.
- **결제 연동** · 돈워리에서 결제 결과를 보내고 케이크샵이 그 결과를 주문에 반영하도록 했습니다.
- **협업** · 팀원들이 이슈와 PR, 설계 문서를 한곳에서 볼 수 있게 [GitHub와 Notion을 연결했습니다](https://github.com/team-sweethan/DonWorry/pull/215).

## Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| **Backend** | **Java · Spring Boot** · Spring Security · Spring Modulith · JPA · MyBatis |
| **Frontend** | **React · TypeScript** · Thymeleaf · JavaScript · HTML · CSS |
| **Database** | MariaDB · Oracle · Flyway |
| **Infra** | AWS EC2 · S3 · Docker · Nginx · GitHub Actions |
| **Data & AI** | Python · Pandas · YOLO |

## Projects

<p align="center">
  <a href="https://joopyter.shop/projects/donworry"><img src="https://raw.githubusercontent.com/ssume98/joopyter/main/frontend/public/images/projects/donworry.jpg" width="48%" alt="돈워리 보안 담당자의 조치 내역 화면" /></a>
  <a href="https://joopyter.shop/projects/cakeshop"><img src="https://raw.githubusercontent.com/ssume98/joopyter/main/frontend/public/images/projects/cakeshop.jpg" width="48%" alt="스윗한 케이크샵에서 연 돈워리 결제창" /></a>
</p>

### <img src="./assets/donworry.svg" width="34" height="24" alt="01"> [돈워리 (DonWorry)](https://github.com/team-sweethan/DonWorry) · 6인 팀장

**소상공인을 위한 모의 카드 결제·정산 서비스** · 신한DS 2차 · 2026.10 ~ 11

- **이상거래 조사** · 조사 API와 React 화면을 만들고, 담당자의 판정과 실제 처리 결과를 나란히 표시했습니다.
- **알림 재전송** · 결제창과 웹훅을 이어받아 보류 알림의 전송 실패가 취소 알림까지 막던 문제를 고쳤습니다.
- **목록 자동 갱신** · 15초마다 상태별 건수를 확인하고, 건수가 달라질 때만 목록을 다시 불러옵니다.

**Tech** · Java · Spring Boot · JPA · MariaDB · React · TypeScript

[프로젝트 상세](https://joopyter.shop/projects/donworry) · [조치 내역 #319](https://github.com/team-sweethan/DonWorry/pull/319) · [웹훅 재전송 테스트 #457](https://github.com/team-sweethan/DonWorry/pull/457) · [목록 갱신 #555](https://github.com/team-sweethan/DonWorry/pull/555)

### <img src="./assets/cakeshop.svg" width="34" height="24" alt="02"> [스윗한 케이크샵](https://github.com/team-sweethan/cakeshop_refactoring) · 6인 팀장

**온라인으로 주문하고 매장에서 찾는 케이크 쇼핑몰** · 신한DS 1차 · 2026.07 ~ 08 개발 · 10 ~ 11 결제 연동

- **DB 설계** · 초기 전체 ERD를 팀원들과 설계한 뒤 회원과 장바구니 테이블을 맡았습니다.
- **회원과 보안** · 소셜 로그인과 마이페이지를 만들고 고객과 관리자의 권한을 나눴습니다.
- **장바구니** · 결제 도중 다른 탭에서 수량을 바꾼 상품은 결제가 끝나도 장바구니에 남깁니다.
- **결제 연동** · 알림을 놓친 결제는 1분마다 조회하고, 만료된 주문에 승인이 남아 있으면 취소를 요청합니다.

**Tech** · Spring Boot · Spring Security · MyBatis · MariaDB · Thymeleaf · AWS S3

[프로젝트 상세](https://joopyter.shop/projects/cakeshop) · [장바구니 #260](https://github.com/team-sweethan/cakeshop/pull/260) · [승인 취소 #30](https://github.com/team-sweethan/cakeshop_refactoring/pull/30) · [실시간 주문 알림 #57](https://github.com/team-sweethan/cakeshop_refactoring/pull/57)

### <img src="./assets/joopyter.svg" width="34" height="24" alt="개인"> [Joopyter](https://github.com/ssume98/joopyter) · 개인 프로젝트

**[joopyter.shop](https://joopyter.shop) 개인 포트폴리오 사이트** · 2026.12부터 운영 중

- **GitHub 연동** · 소개 글을 먼저 보여 주고 저장소 목록은 따로 불러옵니다. 조회 결과는 30분간 보관합니다.
- **자동 배포** · 화면과 서버 중 바뀐 쪽만 빌드하고 Docker 이미지를 EC2에 배포합니다.

**Tech** · Java 21 · Spring Boot 4 · React · TypeScript · Docker · GitHub Actions

[배포 구조](https://joopyter.shop/projects/joopyter) · [저장소 조회 테스트](https://github.com/ssume98/joopyter/blob/main/backend/src/test/java/shop/joopyter/blog/github/GitHubServiceTest.java) · [배포 기록](https://github.com/ssume98/joopyter/actions/workflows/deploy.yml)

### <img src="./assets/travel.svg" width="34" height="24" alt="03"> [같이갈래? (TANTAN)](https://github.com/dustn5749/TANTAN) · 4인 팀원

**여행 동행을 구하고 일정을 나누는 커뮤니티** · KOSA 최종 프로젝트 최우수팀 · 2023

- **DB 설계** · 전체 ERD를 작성하고 Oracle에서 회원, 게시글, 신고 등 서비스 전반의 테이블을 설계했습니다.
- **관리자 기능** · 대시보드와 회원·게시글·신고 관리 화면을 만들고 신고 누적 회원의 이용 제한을 자동화했습니다.

**Tech** · Java · Spring Boot · MyBatis · Oracle · JavaScript · Chart.js

[관리자 화면과 ERD](https://joopyter.shop/projects/gatchigallae) · [관리자 기능 코드](https://github.com/dustn5749/TANTAN/blob/main/src/main/java/com/team1/project/controller/AdminController.java)

## Experience & Education

| 기간 | 경력과 교육 |
| :--- | :--- |
| 2026.05 ~ 2026.11 | **신한DS 금융SW 아카데미** 수료 · 스윗한 케이크샵과 돈워리 팀장 |
| 2023.05 ~ 2023.12 | **한국소프트웨어산업협회(KOSA)** Cloud 기반 ERP 개발 전문가 양성과정 수료 · 최우수팀 |
| 2022.09 ~ 2022.12 | **(주)인타운 SI 개발팀 인턴** · SECO 코모스 ERP·MES 부품 조회 기능과 화면 개발 |
| 2017.03 ~ 2023.02 | **동서대학교** 인공지능응용학과 졸업 · 빅데이터학 복수전공 |

**자격증** · 정보처리기사 · ADsP · SQLD

## GitHub Stats

<a href="https://github.com/ssume98#contributions">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=ssume98&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;theme=github_dark" />
    <img alt="ssume98의 GitHub 활동 통계" src="https://github-stats-extended.vercel.app/api?username=ssume98&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;theme=transparent" />
  </picture>
</a>
