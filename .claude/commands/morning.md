---
description: 모닝 루틴 — 어제 리뷰 + 캘린더 + Gmail + 할 일 정리 + 오늘 우선순위
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, mcp__claude_ai_Gmail__gmail_search_messages, mcp__claude_ai_Gmail__gmail_read_message, mcp__claude_ai_Google_Calendar__gcal_list_events, mcp__claude_ai_Google_Calendar__gcal_list_calendars
---

매일 아침 실행하는 하루 시작 루틴입니다.

**핵심 원칙: 모든 결과는 반드시 오늘 Daily Note에 기록합니다.**
- 대화창에만 보여주고 끝내지 않음
- Daily Note가 "그날의 모든 기록 허브" → 나중에 날짜별로 흐름 추적 가능
- 기존 Daily Note에 이미 내용이 있으면 해당 섹션은 업데이트만 (덮어쓰기 X)

---

## Part 1: 어제 리뷰 (과거 → 현재)

### 1. 오늘 Daily Note 확인/생성
- `./40-personal/41-daily/YYYY-MM/YYYY-MM-DD.md`
- 없으면 `/daily-note` 방식으로 생성

### 2. 어제 변경사항 분석
```bash
git log --since="yesterday" --name-only --pretty=format: | sort | uniq
```
- 어떤 프로젝트가 진행되었는지 요약
- Daily Note에 "어제 진행 상황" 섹션 추가

### 3. 미완료 할 일 수집 ⭐
- 어제 Daily Note에서 `- [ ]` 미체크 항목 찾기
- 이번 주 Daily Note들에서 반복 미완료 항목 찾기
- 경로: `./40-personal/41-daily/YYYY-MM/` 내 최근 파일들
- 3일 이상 미완료 항목은 ⚠️ 표시

### 4. todos.md 동기화
- `./40-personal/46-todos/todos.md` 읽기
- Daily Note들의 미완료 항목을 todos.md에도 반영
- 완료된 항목(`- [x]`)은 todos.md에서 제거

---

## Part 2: 오늘 준비 (현재 → 오늘)

### 5. 📅 오늘 캘린더 확인
- `gcal_list_events`로 오늘 일정 조회
- 대상 캘린더:
  - 개인 캘린더 (primary)
  - 첫 실행 시 `gcal_list_calendars`로 전체 캘린더 목록 확인 → 사용할 캘린더 선택
  - 비즈니스/공유 캘린더가 있으면 함께 조회
- Daily Note에 "오늘 일정" 섹션 추가:
  ```
  ## 오늘 일정
  - 09:00 미팅 — 프로젝트A 킥오프
  - 14:00 미팅 — 외부 미팅
  - 15:00 [비즈니스] 고객 미팅
  > 빈 시간대: 10:00-14:00, 16:00-
  ```
- 캘린더 이벤트 중 블로킹 표시("x", "unavailable" 등)는 제외

### 6. 📩 Gmail 미읽음 확인
- `gmail_search_messages`로 미읽음 메일 조회
- 쿼리: `is:unread newer_than:1d` (최근 24시간, 최대 10건)
- 각 메일: 발신자, 제목, 간단 요약(snippet)
- 액션 필요 여부 분류 (답장 필요 / FYI / 프로젝트 관련)
- Daily Note에 "Gmail 미확인" 섹션 추가:
  ```
  ## Gmail 미확인
  - 📩 **홍길동** 계약서 검토 요청 — 답장 필요
  - 📩 **거래처** 견적 확인 — FYI
  > 총 N건 미읽음 (액션 필요: X건)
  ```
- 미읽음 없으면 "미확인 메일 없음 ✓" 표시
- Gmail 본문은 읽지 않음 (제목/snippet만). 상세 확인은 별도 요청 시

### 7. 텔레그램 인박스 확인
- `.env`에서 `TELEGRAM_INBOX_SHEET_ID` 확인
- 시트 ID가 있으면 gws CLI로 데이터 조회
- status=inbox인 미처리 항목 개수 표시:
  ```
  ### 텔레그램 인박스
  - 미처리: N건 (link: X, note: Y, idea: Z)
  ```
- 시트 ID 미설정이면 스킵

---

## Part 3: 우선순위 (종합)

### 8. 오늘 우선순위 제안 ⭐
- 종합 고려:
  1. ⚠️ 3일+ 밀린 항목 (최우선)
  2. 📅 캘린더 일정에 맞춘 시간 배분
  3. 📩 이메일 중 액션 필요 항목
  4. 어제 작업 연속성 (프로젝트 모멘텀)
  5. 프로젝트 마감일
- 시간 블로킹 제안:
  - 캘린더 빈 시간에 할 일 배치
  - 예: "10:00-12:00 → [프로젝트A] 계약서 검토 + 답장"

### 9. 사용자에게 확인 요청
- 우선순위 조정 필요 여부

---

## Daily Note 섹션 순서

```
## 어제 진행 상황
## 오늘 일정
## Gmail 미확인
## 할 일
  ### 오늘 우선순위
  ### 이월된 할 일
## 텔레그램 인박스
## 프로젝트 업데이트
## 메모
## 완료한 일
## 🔗 관련 링크
```

**주의사항:**
- 기존 Daily Note에 이미 내용이 있으면 해당 섹션은 업데이트만 (덮어쓰기 X)
- 사용자가 직접 작성한 할 일 항목은 반드시 유지
