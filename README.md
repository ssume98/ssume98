<div align="center">

# 주수민 · ssume98

**Full-Stack Developer · Java / Spring Boot + React**

Java · Spring Boot 백엔드부터 React 화면까지 직접 만듭니다.<br />
기능이 성공하는 경우보다 실패하는 경우를 먼저 설계합니다.

![Java](https://img.shields.io/badge/Java-1F2937?style=flat)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

[**Portfolio · joopyter.shop**](https://joopyter.shop) · [Projects](#projects) · [Experience](#experience--education)

</div>

## About Me

- 신한DS 금융SW 아카데미에서 **두 번의 6인 팀 프로젝트 모두 팀장**을 맡았습니다.
- 결제 웹훅을 **보내는 쪽(돈워리)과 받는 쪽(케이크샵)** 을 모두 설계 · 구현했습니다.
- 동시성 · 트랜잭션 경계 · 인증처럼 틀리면 안 되는 부분을 코드와 테스트로 확인합니다.
- 중요한 결정은 설계 문서(ADR)와 도메인 문서로 남겨 팀의 합의를 만듭니다.

## Tech Stack

| 분야 | 기술 |
| :--- | :--- |
| **Backend** | **Java · Spring Boot** · Spring Security · Spring Modulith · JPA · MyBatis |
| **Frontend** | **React · TypeScript** · Thymeleaf · JavaScript · HTML/CSS |
| **Database** | MariaDB · MySQL · Oracle · Flyway |
| **Infra** | AWS (EC2 · S3 · RDS · CloudFront) · Docker · GitHub Actions |
| **AI · Data** | Python · FastAPI · LangChain · pandas |

## Projects

### [돈워리 (DonWorry)](https://github.com/team-sweethan/DonWorry) · 6인 팀장

**온라인 가맹점을 위한 결제 운영 · 이상거래 대응 B2B 서비스** (신한DS 2차, 2026.10 ~ 11)

- **사건 조사 모듈:** 의심 결제를 사건으로 만들고 보안 직원의 판정과 금융 조치 인계까지, Spring Boot API와 React 화면을 직접 구현
- **결제창 · 결제 상태 웹훅 (ADR 작성):** 서명한 웹훅 + 가맹점의 조회 재확인으로 위조 · 중복 · 순서 역전 방지, 점점 늘어나는 간격의 재시도와 약 24시간 뒤 조회 배치 전환
- **AI 연동:** 사건이 생기면 커밋 뒤 AI 조사 서버에 보고서를 요청하고, AI 장애 시에도 직원이 직접 판정 가능

**Tech** · Java 21 · Spring Boot · Spring Modulith · JPA · MariaDB · React · TypeScript · GitHub Actions

[상세 정리](https://joopyter.shop/projects/donworry) · [코드](https://github.com/team-sweethan/DonWorry)

### [스윗한 케이크샵](https://github.com/team-sweethan/cakeshop_refactoring) · 6인 팀장

**주문 · 결제 · 회원 · 관리자 운영까지 다루는 케이크 쇼핑몰** (신한DS 1차, 2026.07 ~ 08 / 리팩토링 2026.10 ~ 11)

- **전체 DB 설계**, 회원 · 장바구니 · 보안 · 마이페이지 담당 (Thymeleaf 화면 포함)
- 이메일 인증(해시 저장 · 시도 제한), Google · 카카오 로그인, Spring Security 권한 분리
- 장바구니 동시 수정을 행 잠금으로 직렬화, 결제 후 정리는 커밋 이후 이벤트로 분리
- 리팩토링: 돈워리 결제 연동, 웹훅 수신 + 조회 배치, 늦게 승인된 결제의 보상 취소, 실시간 주문 알림

**Tech** · Java 21 · Spring Boot · Spring Security · MyBatis · MariaDB · Flyway · Thymeleaf · AWS S3

[상세 정리](https://joopyter.shop/projects/cakeshop) · [코드](https://github.com/team-sweethan/cakeshop_refactoring) · [1차 코드](https://github.com/team-sweethan/cakeshop)

### [Joopyter](https://github.com/ssume98/joopyter) · 개인

**이 포트폴리오 사이트** ([joopyter.shop](https://joopyter.shop))

- React 화면과 Spring Boot API를 나누어 직접 설계 · 구현, Docker + GitHub Actions로 EC2 자동 배포
- GitHub API 연동에 캐시와 장애 대비(마지막 결과 반환) 적용

**Tech** · Java 21 · Spring Boot · React · TypeScript · MySQL · Docker · Nginx

### [같이갈래? (TANTAN)](https://github.com/dustn5749/TANTAN) · 4인 팀원 · 최우수팀

**여행 일정 공유와 동행 모집, SNS 기능을 제공하는 웹 애플리케이션** (한국소프트웨어산업협회, 2023)

- 전체 ERD와 DB 구조 설계, 관리자 기능(회원 · 게시글 · 신고 · 문의 관리) 담당

**Tech** · Java 17 · Spring Boot 2.7 · Spring Security · MyBatis · Oracle DB · JSP

## Experience & Education

| 기간 | 내용 |
| :--- | :--- |
| 2026.05 ~ 2026.11 | **신한DS 금융SW 아카데미** 수료 · 팀 프로젝트 2회 팀장 |
| 2023.05 ~ 2023.12 | **한국소프트웨어산업협회** Cloud 기반 ERP 개발자 과정 수료 · 최종 프로젝트 최우수팀 |
| 2022.09 ~ 2022.12 | **(주)인타운** SI 개발팀 인턴 · Spring · Oracle · Nexacro로 ERP · MES 개발 |
| 2017.03 ~ 2023.02 | **동서대학교** 인공지능응용학과 · 빅데이터학 복수전공 |

**자격증** · 정보처리기사 · SQLD · ADsP

## GitHub Stats

[![ssume98의 GitHub 활동 통계](https://github-stats-extended.vercel.app/api?username=ssume98&show_icons=true&hide_rank=true&hide_border=true&theme=transparent)](https://github.com/ssume98#contributions)
