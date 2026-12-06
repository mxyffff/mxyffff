# 이다겸 | Dakyeom Lee

**Backend Developer · Java & Spring Boot**

### 정상적인 흐름뿐 아니라, 실패하는 순간까지 설계합니다.

기능의 구현을 넘어, 다양한 사용 환경에서도 데이터의 정합성과 서비스의 안정성을 유지하는 백엔드를 개발하고자 합니다.

디지털미디어학과 소프트웨어융합학을 함께 전공하며 사용자 경험과 소프트웨어 시스템에 대한 이해를 쌓았습니다. 도메인 모델링, 데이터베이스 설계, API 개발부터 테스트 및 배포까지 서비스 개발 전반을 경험했습니다.

현재는 **Data Integrity · Service Reliability · Software Architecture**에 관심을 두고 기술적 깊이를 더해가고 있습니다.

[![Email](https://img.shields.io/badge/Email-rua0254%40naver.com-444444?style=flat-square&logo=maildotru&logoColor=white)](mailto:rua0254@naver.com)

<br>

## 01. Featured Projects

### Atch! · 엣취

**AI 기반 개인화 시간 관리 서비스**

`2026` · `Graduation Project` · `Project Manager` · `Service Planner` · `Solo Backend Developer`

ADHD 성인과 일상에서 할 일의 시작 및 시간 추정에 어려움을 겪는 사용자를 위한 스케줄러입니다. AI를 활용해 할 일을 작은 단계로 나누고, 사용자의 집중 기록을 이후의 시간 예측에 반영합니다.

> 🏆 한국게임학회 우수 아이디어상 수상

서비스 기획자이자 프로젝트 매니저(PM), 단독 백엔드 개발자로 참여했습니다. 서비스 요구사항 정의부터 백엔드 시스템 설계·구현, 인프라 구축 및 배포, 프로젝트 일정 관리, 교내 최종 발표까지 프로젝트 전반을 주도했습니다.

**Tech Stack**

Java · Spring Boot · Spring Data JPA · PostgreSQL · Redis · pgvector · Docker · AWS

**Responsibilities**

- **Service Planning** — 서비스 기획, 사용자 요구사항 분석, 핵심 기능 정의 및 서비스 정책 수립
- **Project Management** — 프로젝트 일정 및 마일스톤 관리, 팀원 간 업무 조율, 개발 진행 상황 관리
- **Backend Development (Solo)** — 단독 백엔드 개발자로서 서버 아키텍처 설계부터 구현, 테스트, 배포까지 전 과정 담당
- **Domain & Database Design** — 서비스 요구사항에 따른 도메인 모델링, ERD 설계 및 데이터베이스 스키마 관리
- **API Development** — 회원 인증, 할 일 관리, 집중 타이머, 개인화 시간 예측 및 리포트 등 서비스 전반의 API 설계 및 구현
- **AI Integration** — 외부 LLM API 연동, 사용자별 시간 예측 및 개인화 데이터 처리 로직 설계·구현
- **Infrastructure & DevOps** — AWS 기반 서버 인프라 구축, Docker 컨테이너 환경 구성 및 GitHub Actions 기반 CI/CD 파이프라인 구축
- **Quality Assurance** — 통합 테스트 작성, 경계 조건 및 예외 상황 검증, 데이터 정합성 확보
- **Technical Communication** — 프론트엔드 개발자와의 API 명세 및 서비스 정책 조율, 기술 문서 작성
- **Final Presentation** — 교내 졸업 프로젝트 최종 발표 및 서비스 시연 구성 담당


#### Engineering Highlights

**API 멱등성(Idempotency) 확보 및 중복 데이터 생성 방지**

- 동일한 저장 요청을 재전송했을 때 할 일이 중복 생성되어 완료율이 100%에서 50%로 왜곡되는 문제 발견
- 동일한 요청에 최초 처리 결과를 반환하도록 구현하여 중복 데이터 생성 방지
- 동시 요청 환경에서도 단일 데이터만 생성되는지 통합 테스트를 통해 검증

↳ [API Integration Test](https://github.com/Atch-SWU/Atch-BE/blob/main/src/test/java/com/swu/atch/todo/controller/TodoApiIntegrationTest.java)

**날짜 경계를 고려한 데이터 집계 및 정합성 검증**

- 자정을 넘겨 진행된 집중 세션을 날짜별 구간으로 분리하여 집계
- 미완료 할 일을 다음 날로 이월하더라도 이전 날짜의 기록이 유지되도록 처리
- 날짜 변경과 할 일의 상태 변화에 따른 리포트 데이터 정합성 검증

↳ [Timer & Report Integration Test](https://github.com/Atch-SWU/Atch-BE/blob/main/src/test/java/com/swu/atch/session/service/TimerReportIntegrationTest.java)

**개인화 시간 예측 및 외부 API 장애 대응**

- 사용자의 예상 소요 시간과 실제 집중 기록을 활용한 개인별 시간 보정 로직 구현
- Claude API 연동을 통한 할 일의 맥락 기반 소요 시간 예측
- 외부 AI API 호출 실패 시에도 기준 시간을 반환하는 Fallback 로직 구현

↳ [Time Prediction Service](https://github.com/Atch-SWU/Atch-BE/blob/main/src/main/java/com/swu/atch/ai/service/TimePredictionService.java)

[**Repository**](https://github.com/Atch-SWU/Atch-BE) · [**Web App**](https://atch-fe.vercel.app)

<br>

---

### 슈슝 · 교내 택시 동승 서비스

**교내 구성원 간 택시 동승 매칭 및 요금 정산 서비스**

`2025.11 – 2025.12` · `Team Project` · `Backend Development`

같은 방향으로 이동하는 서울여자대학교 학생들이 택시 동승자를 모집하고, 실시간으로 소통하며 택시 이용 요금을 나누어 부담할 수 있는 서비스입니다.

멋쟁이사자처럼 13기 취업트랙 프로젝트로, 백엔드 개발자 3명과 협업하며 매칭 이후의 채팅, 정산, 동승 후기 도메인을 담당했습니다.

**Tech Stack**

Java · Spring Boot · MySQL · STOMP

**Responsibilities**

- **채팅** — 참여가 수락된 사용자만 메시지를 전송할 수 있도록 접근 권한을 제어하고, 이전 대화의 시간순 조회 기능 구현
- **정산** — 동승자별 부담 금액과 납부 상태를 개별적으로 관리하는 정산 데이터 구조 및 비즈니스 로직 설계
- **동승 후기** — 동일한 택시팟 구성원 간의 후기 작성 기능 구현 및 자기 자신에 대한 후기와 중복 후기 방지

#### Engineering Highlights

**STOMP 기반 실시간 정산 메시지 전송**

- 정산 API에서 생성된 안내 메시지가 데이터베이스에는 저장되지만, 이미 채팅방에 접속한 사용자에게 실시간으로 전달되지 않는 문제 발견
- 일반 채팅 메시지와 정산 안내 메시지의 처리 경로를 분석하여 메시지 저장 이후 실시간 발행 과정이 누락된 원인 파악
- 저장된 정산 안내 메시지를 채팅 응답 형식으로 변환하고, 해당 채팅방의 STOMP 채널에 발행하도록 개선

**Message Flow**

```mermaid
flowchart LR
    A[정산 API] --> B[안내 메시지 저장]
    B --> C[채팅 응답 형식 변환]
    C --> D[STOMP 채널 발행]
    D --> E[접속 중인 동승자]
```

**Result**

- 채팅방에 접속 중인 사용자에게 정산 안내를 실시간으로 전달
- 이후 채팅방에 접속한 사용자도 기존 대화 기록을 통해 동일한 정산 안내 확인 가능
- 정산 안내 메시지의 영속적 저장과 실시간 전송을 모두 지원

[**Project Details**](https://darkened-ozraraptor-48a.notion.site/2c6f782ba8958005a797fbfd96bacbeb?source=copy_link) · [**Web App**](https://frontend-lac-nine-20.vercel.app/)

<br>

---

### 14기 리크루팅 · 멋쟁이사자처럼 모집 웹서비스

**동아리 활동 소개 및 신규 구성원 모집 서비스**

`2026.01 – 2026.03` · `Backend Development` · `Service Operation`

서울여자대학교 멋쟁이사자처럼의 활동과 연간 일정을 소개하고, 신규 구성원의 지원을 돕는 공식 모집 웹서비스입니다.

동아리 운영진이자 백엔드 개발자로 참여하여 실제 운영 요구사항을 반영한 API를 개발하고, 실제 이용자를 대상으로 서비스를 운영했습니다.

**Tech Stack**

Java · Spring Boot · Spring Data JPA · MySQL 8 · Docker Compose

**Responsibilities**

- **활동 소개 API** — 섹션 ID를 기준으로 활동 카드 목록을 제공하고, 수료 조건과 회비 안내를 별도의 목록으로 구분
- **연간 일정 API** — 행사명, 시작일, 종료일을 하나의 응답으로 구성하고 행사 시작일 기준으로 정렬
- **예외 처리** — 조회 대상 데이터가 존재하지 않는 경우를 도메인별 오류 코드로 구분하여 처리
- **개발 환경** — Docker Compose를 활용한 팀의 로컬 데이터베이스 환경 정리

#### Engineering Highlights

**클라이언트의 화면 구성 단위를 고려한 API 응답 구조 개선**

- 기존 활동 소개 API는 카드 ID를 기준으로 개별 카드 데이터만 반환
- 실제 화면은 하나의 섹션에 여러 활동 카드를 함께 표시하므로 기존 API의 조회 단위와 화면 구성 단위가 일치하지 않는 문제 발견
- Repository의 조회 조건을 카드 ID에서 섹션 ID로 변경하고, Service와 Controller의 응답 DTO를 목록 단위로 재구성

**API Response Design**

| 비교 항목 | Before | After |
| :--- | :--- | :--- |
| 조회 기준 | 카드 ID | 섹션 ID |
| 응답 데이터 | 개별 카드 | 섹션별 카드 목록 |
| 화면 구성 | 카드 단위 데이터 요청 | 섹션 단위 데이터 요청 |
| 카드 3개 조회 시 | API 요청 3회 | API 요청 1회 |

**Result**

- 하나의 섹션 ID를 통해 화면 구성에 필요한 활동 카드 목록을 일괄 조회
- 응답에 포함된 섹션 ID를 통해 프론트엔드에서 데이터를 표시할 영역 식별
- 클라이언트의 데이터 요구사항과 백엔드 API의 응답 단위를 일치시켜 불필요한 개별 조회 감소

<br>

## 02. Technical Skills

### Backend

![Java](https://img.shields.io/badge/Java-437291?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)

`Spring MVC` · `REST API` · `STOMP` · `JWT` · `OAuth 2.0`

### Database & Cache

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

`pgvector` · `Flyway`

### Infrastructure & DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

`AWS EC2` · `Amazon RDS` · `Amazon ECR` · `Docker Compose` · `Caddy`

### Testing

![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-444444?style=flat-square)

`Integration Testing` · `API Testing`

### Additional Development Experience

| Language | Framework / Platform |
| :--- | :--- |
| Java | IntelliJ IDEA |
| Python | Django |
| Kotlin | Android |
| C# | Unity |
| C++ | Visual Studio Code |

<br>

## 03. Engineering Interests

프로젝트 개발 경험을 바탕으로 다음과 같은 기술적 주제에 관심을 두고 학습하고 있습니다.

| Area | Focus |
| :--- | :--- |
| **Data Integrity** | 데이터 정합성, 트랜잭션, 동시성 제어 |
| **Service Reliability** | API 멱등성, 예외 처리, 외부 시스템 장애 대응 |
| **Software Architecture** | 도메인 모델링, 확장성과 유지보수성을 고려한 시스템 설계 |
| **Database Engineering** | 인덱스, 쿼리 성능, 데이터베이스 내부 동작 원리 |
| **Software Testing** | 통합 테스트, 경계 조건 및 예외 상황 검증 |

<br>

## 04. Experience & Education

### Education

**서울여자대학교 · Seoul Women's University**

- 디지털미디어학과 주전공
- 소프트웨어융합학과 복수전공
- 2022학년도 입학 · 졸업예정

### Activities

| 활동 | 내용 |
| :--- | :--- |
| 멋쟁이사자처럼 14기 | 서울여자대학교 운영진 · 모집 웹서비스 개발 및 운영 |
| 멋쟁이사자처럼 13기 | 백엔드 개발 트랙 및 프로젝트 활동 |
| 서울여자대학교 GURU2 | 해커톤 팀장 및 Android 앱 개발 |
| 서울여자대학교 DISSION | 게임 개발 소학회 |
| 서울여자대학교 GURU1 | Unity 게임 개발 해커톤 |

<br>

## 05. Awards & Certifications

| Year | Achievement | Organization |
| :--- | :--- | :--- |
| 2026 | 🏆 우수 아이디어상 · Atch! 관련 논문 | 한국게임학회 |
| 2024 | 🏆 우수상 · WeGlean | 서울여자대학교 GURU2 해커톤 |
| 2022 | 🏆 장려상 · SWU Life | 서울여자대학교 GURU1 해커톤 |

**Certification**

- 정보처리기사

<br>

## 06. Project Archive

백엔드 웹서비스를 중심으로 Android 앱과 Unity 게임 등 다양한 소프트웨어 개발을 경험했습니다.

<details>
<summary><b>View All Projects · 전체 프로젝트 이력</b></summary>

<br>

| Year | Project | Description | Stack |
| :--- | :--- | :--- | :--- |
| 2026 | **[Atch! · 엣취](https://github.com/Atch-SWU/Atch-BE)** · [Web App](https://atch-fe.vercel.app) | AI 기반 개인화 시간 관리 서비스 · 디지털미디어학과 졸업 프로젝트 | Java, Spring Boot |
| 2026 | **[MODU](https://github.com/GongMODU/MODU-BE)** | 초보 투자자를 위한 공모주 분석 서비스 · 복수전공 졸업 프로젝트 | Backend |
| 2026 | **14기 리크루팅** | 멋쟁이사자처럼 신규 구성원 모집 웹서비스 개발 및 운영 | Java, Spring Boot, JPA, MySQL |
| 2025 | **[슈슝](https://darkened-ozraraptor-48a.notion.site/2c6f782ba8958005a797fbfd96bacbeb?source=copy_link)** · [Web App](https://frontend-lac-nine-20.vercel.app/) | 교내 택시 동승 서비스 · 실시간 채팅, 정산 및 후기 개발 | Java, Spring Boot, STOMP |
| 2025 | **[MealForYou · 밀포유](https://github.com/miswulin/MealForYou_BE)** · [Website](https://mealforyou.store) | 맞춤형 밀키트 주문 서비스 · 마이페이지 및 회원 탈퇴 처리 | Java, Spring Boot |
| 2025 | **[SafeBuy](https://github.com/yxngbxyxn1003/SafeBuy)** · [Details](https://darkened-ozraraptor-48a.notion.site/SafeBuy-281f782ba895802d9f73d38b8bbf11c9?source=copy_link) · [Web App](http://dontrecallme.shop) | 이미지에서 추출한 문구를 활용한 리콜 정보 검색 서비스 · SideImpact 공모전 제출작 | Java, Spring Boot |
| 2025 | **[TripGuard](https://darkened-ozraraptor-48a.notion.site/TripGuard-214f782ba895802eb13fc36d52281d12)** | 여행 안전 정보 웹서비스 · 멋쟁이사자처럼 13기 여기톤 대비 프로젝트 | Python, Django |
| 2024 | **[WeGlean · 위글린](https://darkened-ozraraptor-48a.notion.site/WeGlean-1a7f782ba8958021a0cec72dc281c7a9?pvs=4)** | 플로깅 Android 앱 · GURU2 해커톤 우수상 | Kotlin, Android |
| 2023 | **[교수님이 사라졌다](https://github.com/Yeon09a/DISSION_SavingTheEarth)** | 게임 개발 소학회 DISSION 프로젝트 | C#, Unity |
| 2022 | **[SWU Life · 슈라이프](https://github.com/mxyffff/unityProject_10)** | GURU1 게임 개발 프로젝트 · 해커톤 장려상 | C#, Unity |

</details>

<br>

## 07. Problem Solving

[![Solved.ac Profile](https://mazassumnida.wtf/api/generate_badge?boj=mxyffff)](https://solved.ac/mxyffff)

<br>

---

<sub>Java & Spring Boot · Backend Developer</sub>
