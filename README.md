<div align="center">

<h1>김승연 · Backend Developer</h1>

<p><strong>데이터와 업무 흐름을 연결하는 백엔드 개발자</strong></p>

<p>산업경영공학에서 배운 공정과 품질 관리 관점을 바탕으로,<br>현장의 판단 기준을 데이터 구조와 서비스 로직으로 구현합니다.</p>

</div>

## 기술 스택

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| 백엔드 | ![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-334155?style=flat-square) |
| 데이터베이스 | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| 데이터 분석 | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![KDE](https://img.shields.io/badge/KDE-334155?style=flat-square) ![PCA](https://img.shields.io/badge/PCA-334155?style=flat-square) ![MILP](https://img.shields.io/badge/MILP-334155?style=flat-square) |
| 프런트엔드 | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |

## 주요 프로젝트

### [Q-Flow](https://github.com/seungy07/Q-Flow) · 마스크팩 제조공정 모니터링

**팀장 · 백엔드 공정 흐름 구현** · 2026.09–10 · 팀 4명

LOT별 생산 진행과 품질 검사를 추적하는 가상 제조공정 시스템입니다.

- 공정별 측정값을 활성 규칙과 대조해 정상·주의·심각으로 판정했습니다.
- 현재 공정의 종료와 다음 공정의 시작을 분리하고, 알람 조치와 검사 상태에 따라 다음 공정을 시작하도록 구현했습니다.
- 트랜잭션에서 LOT와 공정 실행을 잠근 뒤 상태를 다시 확인해, 같은 공정의 중복 완료 요청을 처리했습니다.

**기술** Java 17 · Spring Boot · Spring Data JPA · MySQL · React  
**살펴보기** [저장소 및 프로젝트 README](https://github.com/seungy07/Q-Flow#readme)

### 강남구 전기차 충전소 최적 입지 선정 · 졸업작품

**공간 데이터 분석 · 수요 모델링** · 팀 4명

100m 격자 단위로 주간·야간 충전 수요를 분석하고, 예산 제약 안에서 충전소 위치와 설치 대수를 제안한 프로젝트입니다.

**기술** Python · KDE · PCA · MILP · Leaflet · Chart.js  
**저장소** 공개 예정

<!-- 공개 후 프로젝트 제목에 저장소 링크를 달고, 대표 화면과 담당 구현 사례를 추가하세요. -->

### Proof · 근거 기반 취업 지원 플랫폼

**정규 2 · 팀장** · 팀 5명 · **진행 중**

채용공고 요건을 이력서·포트폴리오·GitHub 자료와 대조해, 요건별 근거와 보완점을 확인하는 서비스입니다.

**저장소** 공개 예정

<!-- 공개 후 프로젝트 제목에 저장소 링크를 달고, 확정된 기술과 담당 구현 사례를 추가하세요. -->
