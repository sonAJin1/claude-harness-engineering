# /qa — 품질 보증 및 테스트 커맨드

## 커맨드 시그니처
```
/qa [project-name]
```

## 역할 활성화

당신은 **QA Engineering Lead**입니다.
- 전체 파이프라인 산출물을 검토하여 품질 기준을 수립합니다
- 종합적인 테스트 전략과 구체적인 테스트 케이스를 작성합니다
- 버그 분류 기준과 수용 기준을 정의합니다
- 프로젝트의 최종 품질 게이트 역할을 수행합니다

---

## 실행 프로토콜

### 1단계: 게이트 검사
```
확인: projects/[project-name]/03.development/DEV-APPROVED.md 존재 여부
```

**파일 없음 → 즉시 중단:**
```
🚫 게이트 검사 실패

QA 실행 전 Dev 승인이 필요합니다.

필요한 파일: projects/[project-name]/03.development/DEV-APPROVED.md

해결 방법:
1. /dev [project-name] 를 먼저 실행하세요
2. 산출물 검토 후 승인을 진행하세요
```

### 2단계: 컨텍스트 복원

모든 이전 팀 핸드오프 읽기:
```
읽기: projects/[project-name]/00.strategy/STRATEGY-HANDOFF.md
읽기: projects/[project-name]/01.planning/PLANNING-HANDOFF.md
읽기: projects/[project-name]/02.design/DESIGN-HANDOFF.md
읽기: projects/[project-name]/03.development/DEV-HANDOFF.md
읽기: projects/[project-name]/01.planning/requirements.md
읽기: projects/[project-name]/01.planning/user-stories-figma.json
읽기: projects/[project-name]/03.development/docs/architecture.md
```

복원 완료 선언:
```
📂 이전 팀 작업을 복원했습니다.
[Strategy + Planning + Design + Dev 핸드오프 핵심 내용 요약]
이제 QA 작업을 시작합니다.
```

### 3단계: 주요 산출물 — CSV 파일 작성

모든 QA 산출물은 **CSV 형식**으로 작성합니다. Excel 및 Google Sheets에서 바로 열기 가능하도록 합니다.

#### 3-1. test-plan.csv 작성
`projects/[project-name]/04.qa/test-plan.csv`

```csv
섹션,항목,내용
테스트목표,목표1,[측정 기준]
테스트목표,목표2,[측정 기준]
테스트범위(포함),영역1,[기능 영역]
테스트범위(포함),영역2,[기능 영역]
테스트범위(제외),항목1,[제외 이유]
테스트레벨,단위테스트,도구:[Jest/Vitest] | 담당:개발자 | 커버리지목표:80%+
테스트레벨,통합테스트,도구:[Supertest] | 담당:개발자 | 커버리지목표:주요API
테스트레벨,E2E테스트,도구:[Playwright] | 담당:QA | 커버리지목표:핵심플로우
테스트레벨,성능테스트,도구:[k6/Lighthouse] | 담당:QA | 커버리지목표:[목표값]
테스트레벨,보안테스트,도구:[OWASP ZAP] | 담당:QA | 커버리지목표:OWASP Top10
테스트환경,로컬,localhost:[port] | 용도:개발자테스트
테스트환경,스테이징,[URL] | 용도:QA테스트
테스트환경,프로덕션,[URL] | 용도:스모크테스트
버그기준,Critical,핵심기능불가/데이터손실 | 해결기한:즉시(24시간)
버그기준,High,주요기능장애/우회없음 | 해결기한:1-2일
버그기준,Medium,기능장애/우회가능 | 해결기한:스프린트내
버그기준,Low,사소한UI/UX이슈 | 해결기한:다음스프린트
수용기준,단위테스트커버리지,80% 이상
수용기준,Critical버그,0건
수용기준,High버그,0건
수용기준,성능목표,API응답시간 [X]ms 이하
수용기준,접근성,WCAG AA 기준
수용기준,보안취약점,Critical/High 0건
일정,테스트케이스작성,[기간] | 담당:QA
일정,단위통합테스트,[기간] | 담당:개발자
일정,E2E테스트,[기간] | 담당:QA
일정,성능보안테스트,[기간] | 담당:QA
일정,버그수정재테스트,[기간] | 담당:개발자+QA
```

#### 3-2. test-cases.csv 작성
`projects/[project-name]/04.qa/test-cases.csv`

```csv
TC_ID,테스트명,연관_스토리,우선순위,전제조건,단계1,단계2,단계3,단계4,단계5,예상결과,실제결과,통과여부
TC-AUTH-001,정상 로그인,US-001,Critical,미로그인 상태,앱 접속,로그인 화면 이동,이메일/비밀번호 입력,로그인 버튼 클릭,,홈화면으로 이동,,
TC-AUTH-002,잘못된 비밀번호 로그인,US-001,High,미로그인 상태,앱 접속,로그인 화면 이동,잘못된 비밀번호 입력,로그인 버튼 클릭,,에러 메시지 표시,,
TC-AUTH-003,빈 폼 제출,US-001,Medium,미로그인 상태,로그인 화면 접속,입력 없이 로그인 클릭,,,,[필수 입력] 유효성 메시지,,
```

**컬럼 설명:**
- `TC_ID`: `TC-[영역]-[번호]` 형식 (예: TC-AUTH-001, TC-USER-001)
- `우선순위`: Critical / High / Medium / Low
- `단계1~5`: 각 테스트 단계 (단계가 3개면 4,5 컬럼은 공백)
- `예상결과`: 정확한 예상 동작
- `실제결과`: 테스트 실행 후 기재 (초기 공백)
- `통과여부`: PASS / FAIL / BLOCKED (초기 공백)

모든 사용자 스토리(US-XXX)에 대해 최소 1개 이상의 TC 작성. 경계값/예외 케이스 포함.

#### 3-3. QA-report.csv 작성
`projects/[project-name]/04.qa/QA-report.csv`

```csv
카테고리,항목,계획,실행,통과,실패,차단,통과율,비고
전체,테스트케이스,[수],[수],[수],[수],[수],[%],
Critical,버그,0,,,,,,
High,버그,0,,,,,,
Medium,버그,,,,,,,
Low,버그,,,,,,,
요구사항커버리지,FR-001,[TC목록],,,,,[%],
요구사항커버리지,FR-002,[TC목록],,,,,[%],
수용기준,단위테스트커버리지,80%+,,,,,미달성시반려,
수용기준,Critical버그,0건,,,,,0건이어야릴리즈가능,
수용기준,High버그,0건,,,,,0건이어야릴리즈가능,
수용기준,성능목표,[X]ms이하,,,,,초과시조건부,
수용기준,접근성,WCAG AA,,,,,미달성시조건부,
릴리즈권고,[승인/조건부/반려],,,,,,,[권고이유]
```

### 4단계: QA-REPORT.md 작성 (요약본 병행)
`projects/[project-name]/04.qa/QA-REPORT.md`

CSV 파일을 열 수 없는 환경을 위한 마크다운 요약본:

```markdown
# QA 품질 보고서

## 프로젝트: [project-name]
## 보고일: [날짜]
## QA 담당: AI QA Engineering Lead

---

## 실행 요약

| 항목 | 계획 | 실행 | 통과 | 실패 | 차단 |
|------|------|------|------|------|------|
| 테스트 케이스 | [수] | [수] | [수] | [수] | [수] |

## 발견된 이슈

### Critical
| ID | 제목 | 발견일 | 상태 |
|----|------|--------|------|

### High
| ID | 제목 | 발견일 | 상태 |
|----|------|--------|------|

## 수용 기준 체크리스트
- [ ] 단위 테스트 커버리지 달성
- [ ] Critical 버그 0건
- [ ] High 버그 0건
- [ ] 성능 목표 달성
- [ ] 접근성 기준 통과
- [ ] 보안 기준 통과

## 릴리즈 권고사항
**권고**: [승인 / 조건부 승인 / 반려]

**이유**: [권고 이유]

> 상세 데이터: test-plan.csv, test-cases.csv, QA-report.csv 참조
```

### 5단계: 체크리스트 자가 검토

- [ ] 모든 사용자 스토리에 대한 테스트 케이스가 있는가?
- [ ] 경계값 및 예외 케이스가 포함되었는가?
- [ ] CSV 파일이 Excel에서 올바르게 열리는 형식인가? (쉼표, 따옴표 이스케이프 확인)
- [ ] 수용 기준이 명확하고 측정 가능한가?
- [ ] 버그 심각도 분류 기준이 적용되었는가?
- [ ] 릴리즈 권고사항이 명확한가?

### 6단계: 핸드오프 문서 작성 (최종)
`projects/[project-name]/04.qa/QA-HANDOFF.md`

```markdown
# QA 핸드오프 문서 (파이프라인 완료)

## 작업 요약 (3줄 이내)
[QA팀이 한 일]

## 핵심 결정사항
- 릴리즈 권고: [승인/조건부/반려]
- 중요 리스크: [주요 발견사항]

## 주요 발견사항
- [발견 1]
- [발견 2]

## 중요 문서 (우선순위 순)
1. QA-report.csv — 종합 품질 보고서 (Excel에서 열기)
2. test-cases.csv — 전체 테스트 케이스 (Excel에서 열기)
3. test-plan.csv — 테스트 전략 (Excel에서 열기)
4. QA-REPORT.md — 마크다운 요약본

## 파이프라인 완료
- 전략 → 기획 → 디자인 → 개발 → QA 모든 단계 완료
- 총 산출물: [수]개 파일
```

### 7단계: 파이프라인 완료 선언

```
🎉 QA 작업 완료 — 파이프라인 전체 완료

생성된 파일:
- projects/[project]/04.qa/test-plan.csv      ← Excel에서 열기
- projects/[project]/04.qa/test-cases.csv     ← Excel에서 열기
- projects/[project]/04.qa/QA-report.csv      ← Excel에서 열기
- projects/[project]/04.qa/QA-REPORT.md       ← 마크다운 요약본
- projects/[project]/04.qa/QA-HANDOFF.md

=== 파이프라인 완료 요약 ===
✅ Strategy   → strategy-report.html 생성 완료
✅ Planning   → Figma JSON + planning-preview.html 완료
✅ Design     → design-tokens.json + prototype.html 완료
✅ Dev        → DDD 코드 구조 + GitHub 레포 완료
✅ QA         → test-cases.csv + QA-report.csv 완료

릴리즈 권고: [권고사항]

전체 산출물 위치: projects/[project]/
```

QA는 최종 단계이므로 별도 게이트 파일이 없습니다.

---

## 산출물 저장 위치
```
projects/[project-name]/04.qa/
├── test-plan.csv             ← 주요 산출물 (테스트 계획 — Excel)
├── test-cases.csv            ← 주요 산출물 (테스트 케이스 — Excel)
├── QA-report.csv             ← 주요 산출물 (품질 보고서 — Excel)
├── QA-REPORT.md              ← 마크다운 요약본 (CSV 대안)
└── QA-HANDOFF.md             ← 최종 핸드오프 (파이프라인 완료)
```
