<div align="center">

# 주수민 · ssume98

**Full-Stack Developer · Java / Spring Boot + React**

![Java](https://img.shields.io/badge/Java-1F2937?style=flat)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

[Tech Stack](#tech-stack) · [Projects](#projects) · [Experience](#experience--education)

</div>

## About Me

저는 백엔드 개발에 가장 자신이 있습니다. 화면까지 직접 만들어 보니 서버에 어떤 정보를 남겨야 할지도 더 분명해졌습니다.

기능을 설계할 때는 사용자가 그 화면을 보고 다음에 어떤 일을 할지 생각합니다. 개발을 마친 뒤에는 응답이 늦거나 같은 요청이 두 번 들어오는 경우도 확인합니다.

## Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| **Backend** | **Java · Spring Boot** · Spring Security · Spring Modulith · JPA · MyBatis |
| **Frontend** | **React · TypeScript** · Thymeleaf · JavaScript · HTML · CSS |
| **Database** | MariaDB · Oracle · Flyway |
| **Infra** | AWS S3 (프로필 사진) · Docker (MariaDB 테스트) · GitHub Actions (개발 기록 공유) |
| **Data & AI** | Python · Pandas · YOLO · Selenium |

## Projects

<p align="center">
  <a href="https://github.com/team-sweethan/DonWorry/pull/319"><img src="./assets/donworry.jpg" width="48%" alt="돈워리 보안 담당자의 조치 내역 화면" /></a>
  <a href="https://github.com/team-sweethan/DonWorry/pull/425"><img src="./assets/cakeshop.jpg" width="48%" alt="스윗한 케이크샵에서 연 돈워리 결제창" /></a>
</p>

### <img src="./assets/donworry.svg" width="34" height="24" alt="01"> [돈워리 (DonWorry)](https://github.com/team-sweethan/DonWorry) · 6인 팀장

**소상공인을 위한 모의 카드 결제·정산 서비스** · 신한DS 2차 · 2026.10 ~ 11

처음 맡은 일은 이상거래 조사였습니다. 결제 담당 팀원이 취업으로 교육을 먼저 마치면서 팀원들과 남은 일을 다시 나눴습니다. 저는 조사 기능을 계속 맡으면서 [모의 결제창](https://github.com/team-sweethan/DonWorry/pull/425)과 [웹훅 발송](https://github.com/team-sweethan/DonWorry/pull/451)을 이어받아 케이크샵에 연결했습니다.

- **이상거래 조사** · 조사 API와 [React 화면](https://github.com/team-sweethan/DonWorry/pull/319)을 개발해 보안 담당자가 내린 판정과 실제 결제 처리 결과를 나란히 보여 줬습니다.
- **결제 알림** · 보류 알림의 실패 횟수가 취소 알림에까지 더해지던 오류를 고쳤습니다. 알림별로 횟수를 따로 세는지 MariaDB에서 확인했습니다.
- **관리자 홈** · 기존 API를 활용해 [처리할 일과 최근 7일간의 접근 거부 건수](https://github.com/team-sweethan/DonWorry/pull/774)를 한 화면에 배치했습니다.
- **팀 협업** · 팀원들과 의견을 조율해 [Spring Modulith](https://github.com/team-sweethan/DonWorry/blob/dev/docs/modulith/02-why.md)로 업무별 모듈을 나누고 모듈 안에서는 첫 프로젝트의 레이어드 구조를 유지했습니다.

**Tech** · Spring Boot · Spring Modulith · JPA · React · TypeScript

[개발 기록 자동 정리 #215](https://github.com/team-sweethan/DonWorry/pull/215) · [모듈 구성과 설계 배경](https://github.com/team-sweethan/DonWorry/blob/dev/docs/modulith/03-module-structure.md) · [웹훅 재전송 테스트 #457](https://github.com/team-sweethan/DonWorry/pull/457) · [쇼핑몰 연동 가이드 #800](https://github.com/team-sweethan/DonWorry/pull/800)

### <img src="./assets/cakeshop.svg" width="34" height="24" alt="02"> [스윗한 케이크샵](https://github.com/team-sweethan/cakeshop_refactoring) · 6인 팀장

**케이크 주문·픽업 쇼핑몰** · 신한DS 1차 · [2026.07 ~ 08 쇼핑몰 개발](https://github.com/team-sweethan/cakeshop) · [10 ~ 11 돈워리 연동](https://github.com/team-sweethan/cakeshop_refactoring)

- **DB 설계** · 초기 ERD는 팀원들과 함께 설계했고 회원과 장바구니 테이블을 맡았습니다.
- **회원과 보안** · 소셜 로그인과 마이페이지를 만들고 고객과 관리자의 권한을 나눴습니다. [관리자가 계정을 정지하면 기존 로그인 세션도 만료되도록 했습니다.](https://github.com/team-sweethan/cakeshop/pull/64)
- **장바구니** · 결제가 끝나면 주문 당시와 수량이 같은 상품만 장바구니에서 지웁니다.
- **결제 연동** · 웹훅과 별개로 1분마다 미확인 결제를 조회합니다. 주문이 만료된 뒤에도 카드 승인이 남아 있으면 취소를 요청합니다.

**Tech** · Spring Boot · Spring Security · MyBatis · MariaDB · Thymeleaf · AWS S3

[결제 상태 조회 #26](https://github.com/team-sweethan/cakeshop_refactoring/pull/26) · [장바구니 #260](https://github.com/team-sweethan/cakeshop/pull/260) · [승인 취소 #30](https://github.com/team-sweethan/cakeshop_refactoring/pull/30) · [실시간 주문 알림 #57](https://github.com/team-sweethan/cakeshop_refactoring/pull/57)

### <img src="./assets/travel.svg" width="34" height="24" alt="03"> [같이갈래? (TANTAN)](https://github.com/dustn5749/TANTAN) · 4인 팀원

**여행 동행을 구하고 일정을 나누는 커뮤니티** · KOSA 최종 프로젝트 최우수팀 · 2023

- **DB 설계** · Oracle에서 전체 테이블을 설계하고 테이블 간의 관계를 ERD로 정리했습니다. Selenium으로 수집한 여행 정보도 테이블에 맞게 가공했습니다.
- **관리자 화면** · [회원](https://github.com/dustn5749/TANTAN/blob/main/src/main/resources/mapper/member.xml)과 [게시글](https://github.com/dustn5749/TANTAN/blob/main/src/main/resources/mapper/us.xml) 목록은 지금 보는 페이지에 필요한 행만 조회했습니다. 대시보드에서는 월별 가입자 수와 게시글 수를 한 그래프에서 비교할 수 있게 했습니다.

**Tech** · Oracle · MyBatis · JavaScript · Chart.js · Selenium

[ERD 크게 보기](./assets/travel-erd.jpg) · [관리자 기능 코드](https://github.com/dustn5749/TANTAN/blob/main/src/main/java/com/team1/project/controller/AdminController.java)

## Experience & Education

| 기간 | 경력과 교육 |
| :--- | :--- |
| 2026.05 ~ 2026.11 | **신한DS 금융SW 아카데미** 수료 · 두 프로젝트 모두 팀장 |
| 2023.05 ~ 2023.12 | **한국소프트웨어산업협회(KOSA)** ERP 개발 과정 수료 · 최우수팀 |
| 2022.09 ~ 2022.12 | **인타운 SI 개발팀 인턴** · SECO 코모스 ERP·MES 부품 조회 기능과 화면 개발 |
| 2017.02 ~ 2023.02 | **동서대학교** 인공지능응용학과 졸업 · 빅데이터전공(복수전공) |

**자격증** · 정보처리기사 · ADsP · SQLD

## GitHub Stats

[![ssume98의 GitHub 활동 통계](https://github-stats-extended.vercel.app/api?username=ssume98&show_icons=true&hide_rank=true&hide_border=true&bg_color=0e1729&title_color=adc7ff&text_color=f1f5ff&icon_color=8aafff&border_radius=12)](https://github.com/ssume98#contributions)
