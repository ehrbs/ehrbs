<img src="./profile-banner.svg" width="100%" alt="윤도균 · 백엔드와 AI 서비스를 개발합니다." />

사용자가 **AI 답변의 출처와 판단 근거를 직접 확인할 수 있는 서비스**를 만듭니다. Java·Spring Boot로 업무 흐름을 구현하고, Python으로 데이터를 가공하고 검색 결과를 평가합니다.

## 대표 프로젝트

### [BizCite · 소상공인 법령 상담](https://github.com/bae-bong/ai_mini_project/tree/develop)

**기대 조항을 출처로 제시한 답변이 19건에서 21건으로 늘었습니다.** 같은 평가 질문 21개로 검색 개선 전후를 비교한 결과입니다.

법령을 조항 단위로 나누고 시행일과 출처를 함께 저장했습니다. 일상어로 물어도 관련 조항을 찾도록 의미 기반 검색과 키워드 검색을 결합하고, 평가 질문을 직접 설계했습니다.

`Python` · `FastAPI` · `PostgreSQL / pgvector` · `RAG`

### [Jev · 복지 증빙 검토 에이전트](https://github.com/SKALAJB/JB) 🔒

**HR 담당자가 AI의 권고와 근거를 확인한 뒤 최종 결정을 기록하는 기능**을 구현했습니다.

학자금 신청 내역·증빙·심사 결과를 연결하는 DB와 API를 설계했습니다. 납입증명서에 지원 대상 외 비용이 섞여 금액을 확정하기 어려운 건은 담당자가 확인하도록 처리했습니다.

`Java` · `Spring Boot` · `Jev 판단 결과 연동` · 팀 비공개 저장소

### 다른 프로젝트

- [**ESS 배터리 수명 예측**](https://github.com/ehrbs/skala-DSminiproject) · 초기 충·방전 신호로 회귀 모델을 비교했습니다. 변수 하나를 쓰는 Ridge 모델을 선택하고, 다른 실험 배치에서 단수명 셀을 얼마나 놓치는지 확인했습니다.
- [**스타트업 투자 평가**](https://github.com/songjung-good/ai_analysis) · 후보 기업의 제품과 고객 적용 사례를 찾아 출처와 함께 다음 분석 단계로 넘기는 탐색 기능을 개발했습니다.
- [**TravelOnNa**](https://github.com/Beoduelchi05/TravelOnNa_BackEnd) · Spring Boot와 MySQL로 여행자의 프로필, 여행 일정, 나만의 지도 기능의 백엔드를 개발했습니다.

## 기술 스택

| 분야 | 사용 기술 |
| :--- | :--- |
| **백엔드** | Java · Spring Boot · Spring Data JPA · FastAPI · REST API |
| **AI · 검색** | Python · RAG · LangChain · LangGraph · pgvector |
| **분석 · 저장** | pandas · scikit-learn · XGBoost · LightGBM · SQL · PostgreSQL · MySQL |

<details>
<summary>프론트엔드 · 인프라 · 협업 도구</summary>

JavaScript · [Vue.js 실습](https://github.com/ehrbs/skala-vue-SKYLA) · Docker · Kubernetes · Linux · Git · GitHub · Slack

</details>

## 교육 · 커뮤니티

| 기간 | 활동 | 맡은 일 |
| :--- | :--- | :--- |
| 2026.07 ~ 현재 | **SK AI Leader Academy · 4기** | 소상공인 법령 상담 서비스의 검색 결과를 평가하고, HR 담당자가 증빙과 AI 심사 근거를 함께 검토하는 기능을 개발하고 있습니다. |
| 2026.02 ~ 04 | **포스코 AI·BigData 아카데미 · 32기** | 반도체·후판 공정 분석에서 팀원들이 제안한 가설을 코드로 옮기고, XGBoost와 LightGBM으로 결과를 비교했습니다. |
| 2025 | **멋쟁이사자처럼 · 13기 운영진 및 중앙운영단** | 정기 개발 세션과 해커톤 운영을 지원했습니다. 저녁 세션에 참여하기 어려운 학생들에게는 별도 온라인 수업을 진행했습니다. |
| 2024·2025 하반기 | **코드클럽 · 대학생 멘토** | 초등학생이 스크래치와 엔트리로 반복과 조건을 직접 실습하도록 지도했습니다. |
| 2023 여름·겨울 | **새싹캠프 · 대학생 멘토** | 두 계절 캠프에 참여했고, 겨울에는 중학생에게 예시와 활동을 통해 AI 기초 개념을 설명했습니다. |

### 수상

- **프로젝트장려상** · 포스코 AI·BigData 아카데미 AI 프로젝트 평가
- **봉사상** · 포스코 AI·BigData 아카데미 방장 활동
- **우수상(총장상)** · 제6회 계명 아이디어톤. 학생 인터뷰를 바탕으로 공강에 이용할 캠퍼스 공간을 찾는 서비스를 기획했습니다.

### 자격증

| 분야 | 자격 |
| :--- | :--- |
| 소프트웨어 개발 | 정보처리기사 |
| 데이터 분석 · SQL | 데이터분석 준전문가(ADsP) · SQL 개발자(SQLD) |
| 프로그래밍 · 사무 활용 | Coding Specialist Professional 1급(Python) · 컴퓨터활용능력 1급 |
