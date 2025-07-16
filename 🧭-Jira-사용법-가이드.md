> Jira와 GitHub를 연동하여 이슈 기반 개발을 효율적으로 관리하기 위한 사용 가이드

---

## 💡 Jira - GitHub 연동 개요

GitHub에서 이슈를 생성하면 Jira에 해당 작업이 자동으로 기록되도록 연동 설정되어 있습니다.  
이를 통해 **Sub-task 생성 → 브랜치 생성 → 작업 기록 추적**이 원활하게 연결됩니다.

---

## ✅ 시작 전 필수 설정 확인

### 📌 목록 필터 설정 & 키 정렬

| 설명 |  Jira 목록 필터 설정 |
|------|--------|
| **✔️ 목록 필터 설정**<br>- 업무 유형 5가지 모두 선택<br>→ 버그 / 스토리 / 에픽 / 작업 / 하위 작업<br><br>**✔️ 키 정렬 설정**<br>- Jira Key 기준 내림차순 정렬(최신순)<br>- 예: BADA-13, BADA-26 | <img src="https://github.com/user-attachments/assets/1983201f-fee9-45f7-bfe1-7361db5b1bbd" width="300" /> <br><br> <img src="https://github.com/user-attachments/assets/22ea755f-eb01-4292-8f7a-82a301c9c911" width="300" /> |

---

## 🔗 지라 키 구조 이해하기

- `BADA-13`: **상위 작업 키** (에픽 또는 테스크)  
- `BADA-26`: `BADA-13`에 속한 **하위 작업 키**

---

## 📌 에픽 - 테스크 구조

<!-- 에픽 구조도 1 -->
<img src="https://github.com/user-attachments/assets/8c9e78c1-6079-4748-aece-7d1df8090e39" alt="에픽 구조도 1" width="400" />

<!-- 에픽 구조도 2 -->
<img src="https://github.com/user-attachments/assets/5b46ef1b-1cc5-49db-997a-07e8b9d0fcd9" alt="에픽 구조도 2" width="400" height="235" />


🔗 자세한 설명
[Atlassian Epic 설명 페이지](https://www.atlassian.com/ko/agile/project-management/epics)

---

## 🛠️ 작업 생성 순서

### 1. 팀장 - Epic 생성

| 설명 | 에픽 생성 화면 |
|------|--------|
| - Jira 목록 하단의 `+ 만들기` 버튼 클릭<br>- 업무 유형을 `Epic`으로 설정<br>- 예: `FE-마이페이지`, `BE-결제 모듈` | <img src="https://github.com/user-attachments/assets/1789da1c-5b80-4e8a-af51-93a607bd7c68" width="300" height="500" /> |

### 2. 팀장 - Task 생성

| 설명 | 테스크 생성 화면 |
|------|--------|
| - 같은 방식으로 `Task` 유형 이슈 생성<br>- Epic에 속할 작업 단위 Task 등록<br>- 예: `UI 구성`, `DB 설계` | <img src="https://github.com/user-attachments/assets/8850ee16-3dde-4da5-b6b9-56565f229388" width="300" height="500" /> |

### 3. 팀장 - Task 상세 설정

| 설명 | 테스크 상세 설정 화면 |
|------|--------|
| - Task 클릭 후 상세 설정<br>- **담당자, 레이블, 상위 항목, 기한** 지정<br>- 상위 항목을 Epic으로 지정 | <img src="https://github.com/user-attachments/assets/43ba8e40-dece-4492-99ad-e8c040b9601e" width="700" height="500" /> |

> 🎯 Epic과 Task는 반드시 연결되어야 하며,  
> Task 생성 시 "상위 항목"으로 Epic을 지정해 연결합니다.

---

## ✅ 요약: 상위 구조 만들기

```text
1. Epic 생성
2. Epic과 관련된 Task 생성 (작업 유형: Task)
3. Task에서 Epic을 상위 항목으로 지정하여 연결
```

<!-- 깃허브 이슈 생성 -->
<img src="https://github.com/user-attachments/assets/03100ba2-66ca-4b08-bf91-70d8f7e0c5d6" alt="깃허브 이슈 생성" width="600" />