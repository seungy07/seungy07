<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,100:2563EB&amp;height=175&amp;section=header&amp;text=Seungyeon%20Kim&amp;fontSize=43&amp;fontColor=FFFFFF&amp;fontAlignY=38" width="100%" alt="Seungyeon Kim" />

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;size=22&amp;duration=2800&amp;pause=1300&amp;color=3B82F6&amp;center=true&amp;vCenter=true&amp;width=520&amp;height=52&amp;lines=Backend+Developer;Java+%2F+Spring+Boot;Data+%26+Process" alt="Backend Developer · Java / Spring Boot · Data &amp; Process" />

<h3>데이터와 업무 흐름을 연결하는 백엔드 개발자 김승연입니다</h3>

<p>
  산업경영공학에서 배운 공정과 품질 관리 관점을 바탕으로,<br />
  현장의 판단 기준을 데이터 구조와 서비스 로직으로 구현합니다.
</p>

</div>

## 🛠 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,mysql,py,js,react,vite,html,docker,aws,redis,git,github,figma&amp;perline=7" alt="Java, Spring, MySQL, Python, JavaScript, React, Vite, HTML, Docker, AWS, Redis, Git, GitHub, Figma" />

</div>

| 분야 | 기술 |
| --- | --- |
| **언어** | `Java` `Python` `JavaScript` `SQL` |
| **백엔드** | `Spring Boot` `Spring MVC` `Spring Data JPA` `REST API` `Gradle` |
| **데이터베이스·캐시** | `MySQL` `Redis` |
| **프런트엔드** | `HTML` `React` `Vite` `React Router` `Axios` |
| **데이터 처리·시각화** | `Pandas` `NumPy` `scikit-learn` `Matplotlib` `Seaborn` `Chart.js` `Leaflet` |
| **분석 기법** | `KDE` 공간 평활화 · `PCA` 수요 지표 통합 · `MILP` 입지·대수 최적화 |
| **머신러닝·자동화** | `PyTorch` `TensorFlow` `Selenium` |
| **인프라** | `Docker` `AWS` |
| **버전 관리·설계** | `Git` `GitHub` `Figma` |

---

## 📂 Projects

### <img src="./assets/차지해 로고.png" height="24" alt="" /> 차지해(https://github.com/seungy07/EVproject) · 졸업작품

> 주간·야간 충전 수요를 분석해, 제한된 예산에서 충전소 위치와 설치 대수를 제안한 프로젝트

**기간** 2026.03.10 ~ 2026.06.10 · **팀 구성** 4명 · **역할** 공간 데이터 분석, 수요 모델링  
**저장소** [차지해 README](https://github.com/seungy07/EVproject/blob/main/README.md)

- 인구·전기차·시설 데이터를 100m 격자에 맞춰 전처리했습니다.
- KDE로 주변 격자의 영향을 반영하고, PCA로 여러 지표를 주·야간 상대 수요 점수로 통합했습니다.

| 구분 | 사용 기술 |
| --- | --- |
| 데이터 처리 | `Python` `NumPy` `scikit-learn` |
| 분석 기법 | `KDE` 공간 평활화 · `PCA` 수요 지표 통합 · `MILP` 입지·대수 최적화 |
| 웹 시각화 | `Leaflet` `Chart.js` |

<!-- 이미지를 올린 뒤 아래 이미지 줄을 주석 밖으로 옮기세요.
![강남구 전기차 충전소 최적 입지 선정 지도](assets/ev-charging.png)
-->

---

### <img src="./assets/Q-flow 로고.png" height="26" alt="" /> [Q-Flow](https://github.com/seungy07/Q-Flow) · 마스크팩 제조공정 모니터링

> LOT별 생산 진행 상태와 품질 검사 결과를 확인하는 가상 제조공정 모니터링 시스템

**기간** 2026.09.15 ~ 2026.10.16 · **팀 구성** 4명 · **역할** 팀장, 백엔드 공정 흐름 구현  
**저장소** [Q-Flow README](https://github.com/seungy07/Q-Flow#readme)

- 공정별 활성 규칙을 적용해 측정값을 정상·주의·심각으로 판정했습니다.
- 현재 공정의 종료와 다음 공정의 시작을 분리하고, 알람 조치와 검사 결과에 따라 공정 전환을 제어했습니다.
- LOT와 공정 실행 기록을 잠근 뒤 상태를 다시 확인해 중복 완료 요청을 차단했습니다.

| 구분 | 사용 기술 |
| --- | --- |
| 백엔드 | `Java 17` `Spring Boot` `Spring MVC` `Spring Data JPA` `REST API` `Gradle` |
| 데이터베이스 | `MySQL` |
| 프런트엔드 | `React` `Vite` `React Router` `Axios` `Chart.js` |

<!-- 이미지를 올린 뒤 아래 이미지 줄을 주석 밖으로 옮기세요.
![Q-Flow 공정 모니터링 화면](assets/qflow.png)
-->

---

### <img src="./assets/proof 로고.png" height="30" alt="" /> Proof(https://github.com/Tapple67/PROOF_back) · 근거 기반 취업 지원 플랫폼

> 채용공고 요건을 이력서·포트폴리오·GitHub 자료와 대조해, 요건별 근거와 보완점을 확인하는 서비스

**기간** 2026.11.24 ~ 2026.12.28 · **팀 구성** 4명 · **역할** 팀장 · **상태** 진행 중  
**저장소** [Proof README](https://github.com/Tapple67/PROOF_back/blob/main/README.md)

| 구분 | 기술 |
| --- | --- |
| 화면 설계 | `Figma` |
| 서비스 구현 계획 | `React` `Spring Boot` `FastAPI` |
| 데이터 저장·검색 계획 | `MySQL` `벡터 DB` `RAG` |

<!-- Figma 화면을 올린 뒤 아래 이미지 줄을 주석 밖으로 옮기세요.
![Proof 공고 요건 분석 Figma 설계 화면](assets/proof.png)
-->
