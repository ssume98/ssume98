<div align="center">

# 주수민 · ssume98

**Full-Stack Developer · Java / Spring Boot + React**

데이터베이스 설계부터 API와 화면 구현까지 직접 맡아 왔습니다.<br />
요청이 겹치거나 응답이 늦어지는 상황에서도 기능이 제대로 동작하는지 확인합니다.

![Java](https://img.shields.io/badge/Java-1F2937?style=flat)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

[**Portfolio · joopyter.shop**](https://joopyter.shop) · [Tech Stack](#tech-stack) · [Projects](#projects) · [Experience](#experience--education) · [Contact](https://joopyter.shop/#contact)

</div>

## About Me

- **개발 경험** · 인타운에서 ERP·MES 부품 조회 기능과 화면을 만들었습니다. 이후 여행 커뮤니티와 쇼핑몰, 금융 서비스를 개발했습니다.
- **테스트** · 결제 중에 장바구니 수량을 바꾸거나 승인 알림이 뒤늦게 도착하는 상황을 MariaDB에서 재현했습니다.
- **협업** · 신한DS 금융SW 아카데미에서 두 차례 팀장을 맡았습니다. 돈워리에서는 [서버 구조를 두고 팀원들의 의견을 조율했습니다](https://joopyter.shop/projects/donworry#section-5).

## Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| **Backend** | **Java · Spring Boot** · Spring Security · Spring Modulith · JPA · MyBatis |
| **Frontend** | **React · TypeScript** · Thymeleaf · JavaScript · HTML · CSS |
| **Database** | MariaDB · Oracle · MySQL · Flyway |
| **Infra** | AWS EC2 · S3 · Docker · Nginx · GitHub Actions |
| **Data & AI** | Python · Pandas · YOLO |

## Projects

<p align="center">
  <a href="https://joopyter.shop/projects/donworry"><img src="https://raw.githubusercontent.com/ssume98/joopyter/main/frontend/public/images/projects/donworry.jpg" width="48%" alt="돈워리 보안 담당자의 조치 내역 화면" /></a>
  <a href="https://joopyter.shop/projects/cakeshop"><img src="https://raw.githubusercontent.com/ssume98/joopyter/main/frontend/public/images/projects/cakeshop.jpg" width="48%" alt="스윗한 케이크샵에서 연 돈워리 결제창" /></a>
</p>

### <img src="./assets/donworry.svg" width="34" height="24" alt="01"> [돈워리 (DonWorry)](https://github.com/team-sweethan/DonWorry) · 6인 팀장

**소상공인을 위한 모의 카드 결제·정산 서비스** · 신한DS 2차 · 2026.10 ~ 11

- **이상거래 조사** · 사건 조사 API를 만들고 보안 담당자의 판정과 실제 처리 결과를 React 화면에 나란히 표시했습니다.
- **결제창과 웹훅** · 결제 담당자가 교육을 먼저 마쳐 [결제창](https://github.com/team-sweethan/DonWorry/pull/425)과 [웹훅](https://github.com/team-sweethan/DonWorry/pull/451)을 이어받았습니다. 알림별로 실패 횟수를 따로 세도록 고쳐 보류 알림이 계속 실패해도 취소 알림을 다시 보낼 수 있습니다.
- **목록 자동 갱신** · 15초마다 상태별 건수를 확인해 달라진 경우에만 사건 목록을 다시 불러옵니다. 5분간 조작이 없으면 조회를 멈춥니다.
- **서버 설계** · 팀원들과 [Spring Modulith](https://github.com/team-sweethan/DonWorry/blob/dev/docs/modulith/03-module-structure.md)로 업무별 모듈을 나누고 각 모듈 안에서는 첫 프로젝트에서 썼던 레이어드 구조를 유지했습니다.
- **기록 공유** · GitHub Actions로 [이슈와 PR, 설계 문서를 Notion에 모았습니다](https://github.com/team-sweethan/DonWorry/pull/215).

**Tech** · Java · Spring Boot · Spring Modulith · JPA · MariaDB · React · TypeScript

[프로젝트 상세](https://joopyter.shop/projects/donworry) · [조치 내역 #319](https://github.com/team-sweethan/DonWorry/pull/319) · [웹훅 재전송 테스트 #457](https://github.com/team-sweethan/DonWorry/pull/457) · [재시도 간격 #466](https://github.com/team-sweethan/DonWorry/pull/466) · [목록 갱신 #555](https://github.com/team-sweethan/DonWorry/pull/555)

### <img src="./assets/cakeshop.svg" width="34" height="24" alt="02"> [스윗한 케이크샵](https://github.com/team-sweethan/cakeshop_refactoring) · 6인 팀장

**케이크 주문·픽업 쇼핑몰** · 신한DS 1차 · [2026.07 ~ 08 쇼핑몰 개발](https://github.com/team-sweethan/cakeshop) · [10 ~ 11 돈워리 연동](https://github.com/team-sweethan/cakeshop_refactoring)

- **DB 설계** · 초기 ERD는 팀원들과 함께 설계했고 회원과 장바구니 테이블을 맡았습니다.
- **회원과 보안** · 소셜 로그인과 마이페이지를 만들고 고객과 관리자의 권한을 나눴습니다. [계정을 정지하면 기존 로그인 세션도 만료되도록 했습니다.](https://github.com/team-sweethan/cakeshop/pull/64)
- **장바구니** · 결제 중 다른 탭에서 수량을 바꾼 상품은 장바구니에 남깁니다.
- **결제 연동** · 결제 결과가 확인되지 않으면 1분마다 돈워리에서 상태를 조회합니다. 주문이 10분 뒤 만료됐는데도 카드 승인이 남아 있으면 취소를 요청합니다.

**Tech** · Spring Boot · Spring Security · MyBatis · MariaDB · Thymeleaf · AWS S3

[프로젝트 상세](https://joopyter.shop/projects/cakeshop) · [장바구니 #260](https://github.com/team-sweethan/cakeshop/pull/260) · [승인 취소 #30](https://github.com/team-sweethan/cakeshop_refactoring/pull/30) · [실시간 주문 알림 #57](https://github.com/team-sweethan/cakeshop_refactoring/pull/57)

### <img src="./assets/joopyter.svg" width="34" height="24" alt="개인"> [Joopyter](https://github.com/ssume98/joopyter) · 개인 프로젝트

**[joopyter.shop](https://joopyter.shop) 개인 포트폴리오 사이트** · 2026.12부터 운영 중

- **GitHub 연동** · 프로젝트 설명과 코드 링크를 먼저 보여 주고 GitHub에서 저장소의 마지막 업데이트 날짜를 불러옵니다.
- **서버 운영** · 첫 배포 때 백엔드가 계속 재시작됐습니다. MySQL이 TCP 연결을 받을 때까지 기다렸다가 백엔드를 시작하도록 고쳤습니다.
- **자동 배포** · 화면과 서버 중 바뀐 쪽만 빌드하고 Docker 이미지를 EC2에 배포합니다.

**Tech** · Java 21 · Spring Boot 4 · React · TypeScript · Docker · GitHub Actions

[배포 구조](https://joopyter.shop/projects/joopyter) · [저장소 조회 테스트](https://github.com/ssume98/joopyter/blob/main/backend/src/test/java/shop/joopyter/blog/github/GitHubServiceTest.java) · [배포 기록](https://github.com/ssume98/joopyter/actions/workflows/deploy.yml)

### <img src="./assets/travel.svg" width="34" height="24" alt="03"> [같이갈래? (TANTAN)](https://github.com/dustn5749/TANTAN) · 4인 팀원

**여행 동행을 구하고 일정을 나누는 커뮤니티** · KOSA 최종 프로젝트 최우수팀 · 2023

- **DB 설계** · 전체 테이블의 관계도를 그리고 Oracle DB를 설계했습니다.
- **관리자 기능** · 대시보드와 회원·게시글·신고 관리 화면을 만들었습니다.
- **신고 처리** · 매일 새벽 4시에 신고가 5건 이상 쌓인 회원의 이용을 자동으로 제한합니다.

**Tech** · Java · Spring Boot · MyBatis · Oracle · JavaScript · Chart.js

[관리자 화면과 ERD](https://joopyter.shop/projects/gatchigallae) · [관리자 기능 코드](https://github.com/dustn5749/TANTAN/blob/main/src/main/java/com/team1/project/controller/AdminController.java)

## Experience & Education

| 기간 | 경력과 교육 |
| :--- | :--- |
| 2026.05 ~ 2026.11 | **신한DS 금융SW 아카데미** 수료 · 두 프로젝트 모두 팀장 |
| 2023.05 ~ 2023.12 | **한국소프트웨어산업협회(KOSA)** ERP 개발 과정 수료 · 최우수팀 |
| 2022.09 ~ 2022.12 | **인타운 SI 개발팀 인턴** · SECO 코모스 ERP·MES 부품 조회 기능과 화면 개발 |
| 2017.03 ~ 2023.02 | **동서대학교** 인공지능응용학과 졸업 · 빅데이터학 복수전공 |

**자격증** · 정보처리기사 · ADsP · SQLD

## GitHub Stats

[![ssume98의 GitHub 활동 통계](https://github-stats-extended.vercel.app/api?username=ssume98&show_icons=true&hide_rank=true&hide_border=true&bg_color=0e1729&title_color=adc7ff&text_color=f1f5ff&icon_color=8aafff&border_radius=12)](https://github.com/ssume98#contributions)
