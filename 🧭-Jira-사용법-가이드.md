> Jira와 GitHub를 연동하여 이슈 기반 개발을 효율적으로 관리하기 위한 사용 가이드

---

## 💡 Jira - GitHub 연동 개요

GitHub에서 이슈를 생성하면 Jira에 해당 작업이 자동으로 기록되도록 연동 설정되어 있습니다.  
이를 통해 **Sub-task 생성 → 브랜치 생성 → 작업 기록 추적**이 원활하게 연결됩니다.

---

## ✅ 시작 전 필수 설정 확인

Jira 웹에서 **목록 보기**로 전환하여 아래 항목을 설정합니다.

### 📌 목록 필터 설정

- 업무 유형 5가지 모두 선택
  - 버그(Bug)
  - 스토리(Story)
  - 에픽(Epic)
  - 작업(Task)
  - 하위 작업(Sub-task)

<!-- Jira 목록 필터 설정 예시 -->
<img src="https://github.com/user-attachments/assets/1983201f-fee9-45f7-bfe1-7361db5b1bbd" alt="Jira 목록 필터 설정 예시" width="480" />

### 📌 키 정렬 설정

- **지라 키(Jira Key)** 기준으로 **내림차순 정렬(최신순)** 설정
  - 키 예시: `BADA-13`, `BADA-26`

<!-- Jira 키 정렬 설정 예시 -->
<img src="https://github.com/user-attachments/assets/22ea755f-eb01-4292-8f7a-82a301c9c911" alt="Jira 키 정렬 설정 예시" width="480" />

---

## 🔗 지라 키 구조 이해하기

- `BADA-13`: **상위 작업 키** (에픽 또는 테스크)
- `BADA-26`: `BADA-13`에 속한 **하위 작업 키**

---

## 📌 에픽 - 테스크 구조

<!-- 에픽 구조도 1 -->
<img src="https://github.com/user-attachments/assets/8c9e78c1-6079-4748-aece-7d1df8090e39" alt="에픽 구조도 1" width="600" />

<!-- 에픽 구조도 2 -->
<img src="https://github.com/user-attachments/assets/5b46ef1b-1cc5-49db-997a-07e8b9d0fcd9" alt="에픽 구조도 2" width="600" />


🔗 자세한 설명
[Atlassian Epic 설명 페이지](https://www.atlassian.com/ko/agile/project-management/epics)

---

## 🛠️ 작업 생성 순서

### 1. 팀장 - Epic 생성

- Jira 목록 우측 하단 `+ 만들기` 클릭 → 유형을 `Epic`으로 선택
- 에픽 이름은 팀 단위(예: `FE-마이페이지`, `BE-결제 모듈`)로 구성

<!-- 에픽 생성 화면 -->
<img src="https://github.com/user-attachments/assets/1789da1c-5b80-4e8a-af51-93a607bd7c68" alt="에픽 생성 화면" width="420" />


### 2. 팀장 - Task 생성

- 같은 방법으로 `Task` 유형 이슈 생성
- Epic에 속할 주요 작업 단위로 Task를 구성
- 예: `마이페이지 UI 구현`, `DB 스키마 설계`

<!-- 테스크 생성 화면 -->
<img src="https://github.com/user-attachments/assets/8850ee16-3dde-4da5-b6b9-56565f229388" alt="테스크 생성 화면" width="420" />

### 3. 팀장 - Task 상세 설정

- 목록에서 생성된 Task 더블 클릭
- 우측 설정 항목에서 다음 정보 입력:
  - **담당자(Assignee)**  
  - **레이블(Label)**  
  - **상위 항목** → 연결할 Epic 선택  
  - **기한(Due Date)**

> 🎯 Epic과 Task는 명시적으로 연결해야 함  
> Task 생성 → "상위 항목" 필드에서 해당 Epic을 직접 지정

<!-- 테스크 상세 설정 화면 -->
<img src="https://github.com/user-attachments/assets/43ba8e40-dece-4492-99ad-e8c040b9601e" alt="테스크 상세 설정 화면" width="600" />

---

## ✅ 요약: 상위 구조 만들기

```text
1. Epic 생성
2. Epic과 관련된 Task 생성 (작업 유형: Task)
3. Task에서 Epic을 상위 항목으로 지정하여 연결
```
<!-- 깃허브 이슈 생성 -->
<img src="https://github.com/user-attachments/assets/03100ba2-66ca-4b08-bf91-70d8f7e0c5d6" alt="깃허브 이슈 생성" width="600" />