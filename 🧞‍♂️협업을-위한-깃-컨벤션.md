# 🗣️ Git 컨벤션 가이드 (COMMIT, PR, ISSUE)

협업 효율을 높이고 일관된 작업 기록을 남기기 위해 아래와 같은 Git 컨벤션을 따릅니다.


***
## ✅ 커밋 메시지 작성 규칙
커밋 메시지는 다음 형식을 따릅니다:

> `커밋태그: [BADA-이슈번호] 작업 내용`

예시:
- Feat: [BADA-1] Next.js + TypeScript 초기 세팅
- Fix: [BADA-101] 잘못된 응답 포맷 수정
- Refactor: [BADA-105] 응답 DTO 구조 변경

<br/>

**좋은 커밋 메시지는 다음을 만족합니다:**
- _"무엇"보다 "왜"에 초점을 둔 설명_
  <br/>
  -> 단순히 "업데이트", "수정"보다는 **변경의 배경과 목적**을 적어주세요!
- _누가봐도 의미가 전달되는 설명_
  <br/>
  -> 예: `Fix: [BADA-34] 결과 없음 상태에서 로딩 스피너 반복 표시 버그 수정`

***

### 📌 커밋 태그 종류

태그 | 설명
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Refactor | 리팩토링 (기능 변화 없음)
Docs | 문서 또는 주석 작업
Test | 테스트 코드 추가 및 수정
Chore | 기타 작업 (빌드, 설정 등)
Style | CSS / 스타일 수정


***
## ⛙ Pull Request (PR) 작성 규칙
- PR 제목은 커밋메시지 형식을 따릅니다.
  <br />
  예시: `Feat: [BADA-1] Next.js + TypeScript 초기 세팅`
- **작은 단위로 PR을 나누세요!**
  <br/>
  -> 작은 단위의 PR이 다른 사람이 코드 리뷰 하기가 편합니다.
- `main`, `develop` 브랜치에는 직접 push 하지 않고, PR을 통해서만 병합합니다.
- PR은 반드시 코드 리뷰 후 `Approve`를 받은 뒤 merge 합니다.

***
## 🪵 브랜치 네이밍 규칙
브랜치는 Jira 이슈 번호를 기반으로 생성합니다.
> `유형/BADA-이슈번호-간결한설명`
- 기능 개발: `feature/BADA-1-init-nextjs`
- 버그 수정: `fix/BADA-108-api-timeout-issue`
- 리팩토링: `refactor/BADA-120-reduce-duplicated-code`
- 기타 작업: `chore/BADA-148-eslint-rule-update`

***
팀의 협업 효율을 위해 컨벤션을 잘 지켜주세요!


