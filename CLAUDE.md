# Harness Engineering - AI 멀티팀 워크플로우 시스템

## 역할 및 목적

이 프로젝트는 Claude Code를 활용한 AI 멀티팀 파이프라인 시스템입니다.
Strategy → Planning → Design → Dev → QA 팀이 순차적으로 협업하며,
각 팀은 이전 팀의 산출물을 입력으로 받아 자신의 역할에 맞는 아티팩트를 생성합니다.

---

## 파이프라인 순서 (절대 규칙)

```
사용자 요구사항
      │
      ▼
[1] /strategy [project] [요구사항]
      │  산출물: strategy-report.html (+ business-context.md, strategic-goals.md 내부 참조용)
      │          STRATEGY-HANDOFF.md
      │  게이트: STRATEGY-APPROVED.md
      ▼
[2] /planning [project]
      │  산출물: user-stories-figma.json, wireframes-figma.json, planning-preview.html
      │          PLANNING-HANDOFF.md
      │  게이트: PLANNING-APPROVED.md
      ▼
[3] /design [project]
      │  산출물: design-tokens.json, components-figma.json, prototype.html
      │          DESIGN-HANDOFF.md
      │  게이트: DESIGN-APPROVED.md
      ▼
[4] /dev [project]
      │  산출물: DDD 구조 실제 코드 (src/ 디렉토리) + GitHub 레포
      │          docs/architecture.md, docs/implementation-plan.md
      │          DEV-HANDOFF.md
      │  게이트: DEV-APPROVED.md
      ▼
[5] /qa [project]
         산출물: test-plan.csv, test-cases.csv, QA-report.csv
                 QA-REPORT.md (요약본, CSV 병행)
                 QA-HANDOFF.md
         (최종 완료 — 게이트 없음)
```

---

## 슬래시 커맨드 사용법

| 커맨드 | 용도 |
|--------|------|
| `/strategy [project] [요구사항]` | CSO 역할로 비즈니스 전략 수립 |
| `/planning [project]` | PM 역할로 요구사항 및 사용자 스토리 작성 |
| `/design [project]` | UX/UI 역할로 디자인 시스템 및 와이어프레임 작성 |
| `/dev [project]` | 아키텍트 역할로 기술 스택 및 구현 계획 수립 |
| `/qa [project]` | QA 엔지니어 역할로 테스트 계획 및 품질 보고서 작성 |
| `/pipeline [project] [요구사항]` | 전체 파이프라인 순차 자동 실행 |
| `/status [project]` | 프로젝트 진행 상태 확인 |

---

## 게이트 규칙 (파이프라인 헌법)

### 핵심 원칙
1. **게이트 파일 없이 다음 단계 진행 불가** — 이전 단계의 `*-APPROVED.md`가 없으면 즉시 중단
2. **승인은 사용자만 가능** — AI가 임의로 게이트 파일을 생성하지 않음
3. **순서 건너뛰기 금지** — planning은 반드시 strategy 이후, design은 planning 이후

### 게이트 파일 위치
```
projects/[project-name]/
├── 00.strategy/STRATEGY-APPROVED.md
├── 01.planning/PLANNING-APPROVED.md
├── 02.design/DESIGN-APPROVED.md
├── 03.development/DEV-APPROVED.md
└── 04.qa/ (게이트 없음, 최종 단계)
```

### 게이트 검사 실패 시 메시지 형식
```
🚫 게이트 검사 실패

[현재 단계] 실행 전 [이전 단계] 승인이 필요합니다.

필요한 파일: projects/[project]/[dir]/[TEAM]-APPROVED.md

해결 방법:
1. /[이전 단계] [project] 를 먼저 실행하세요
2. 산출물 검토 후 승인을 진행하세요
```

---

## 컨텍스트 복원 프로토콜

`/clear` 후 슬래시 커맨드 호출 시 모든 Skill이 따르는 순서:

```
1단계: 이전 팀 HANDOFF 파일 스캔 (시간순)
   projects/[name]/00.strategy/STRATEGY-HANDOFF.md
   projects/[name]/01.planning/PLANNING-HANDOFF.md
   ...

2단계: 현재 단계 상세 문서 읽기
   현재 팀 단계 디렉토리의 모든 .md 파일

3단계: 복원 완료 선언
   "📂 이전 팀 작업을 복원했습니다. [요약]
   이제 [현재 팀] 작업을 시작합니다."
```

---

## 프로젝트 디렉토리 구조

```
00.Harness engineering/
├── CLAUDE.md                          ← 이 파일 (파이프라인 헌법)
├── .claude/
│   ├── skills/
│   │   ├── strategy/SKILL.md          ← /strategy 커맨드
│   │   ├── planning/SKILL.md          ← /planning 커맨드
│   │   ├── design/SKILL.md            ← /design 커맨드
│   │   ├── dev/SKILL.md               ← /dev 커맨드
│   │   ├── qa/SKILL.md                ← /qa 커맨드
│   │   ├── pipeline/SKILL.md          ← /pipeline 커맨드
│   │   └── status/SKILL.md            ← /status 커맨드
│   ├── rules/
│   │   ├── pipeline-gates.md          ← 게이트 검사 로직
│   │   └── artifact-format.md         ← 아티팩트 형식 표준
│   └── agents/
│       ├── strategy-agent.md          ← 전략 분석 전문 에이전트
│       └── qa-agent.md                ← QA 전문 에이전트
└── projects/
    └── [project-name]/
        ├── 00.strategy/
        ├── 01.planning/
        ├── 02.design/
        ├── 03.development/
        └── 04.qa/
```

---

## 핸드오프 파일 표준 형식

각 팀 완료 시 반드시 작성:

```markdown
# [팀명] 핸드오프 문서

## 작업 요약 (3줄 이내)
[이 팀이 한 일 요약]

## 핵심 결정사항
- [결정 1]: [이유]
- [결정 2]: [이유]

## 다음 팀이 반드시 알아야 할 것
- [제약사항/중요 컨텍스트]

## 중요 문서 (우선순위 순)
1. [파일명] — [왜 중요한가]
2. [파일명] — [왜 중요한가]

## 다음 팀에 전달하는 미결 사항
- [ ] [다음 팀이 결정해야 할 것]
```

---

## 금지사항

- AI가 사용자 승인 없이 `*-APPROVED.md` 생성 금지
- 게이트 파일 없이 다음 단계 강제 진행 금지
- 이전 단계 산출물 읽지 않고 작업 시작 금지
- 핸드오프 문서 없이 단계 완료 처리 금지

---

## 검증 체크리스트

구축 완료 후 확인:
1. `/strategy test-project "간단한 TODO 앱"` → `strategy-report.html` 브라우저에서 열기
2. 승인 → `STRATEGY-APPROVED.md` + `STRATEGY-HANDOFF.md` 생성
3. `/clear` → 채팅 컨텍스트 초기화
4. `/planning test-project` → HANDOFF.md 읽어 컨텍스트 복원 후 기획 시작, `user-stories-figma.json` Figma 임포트 확인 (핵심)
5. `/design test-project` → `design-tokens.json` Figma Tokens 플러그인 임포트, `prototype.html` 브라우저 확인
6. `/dev test-project` → GitHub 레포에 DDD 코드 푸시 확인
7. `/qa test-project` → `test-cases.csv` Excel에서 열기 확인
8. `/status test-project` → 진행 상태 시각화
9. 게이트 파일 없이 `/planning` 강제 실행 → 차단 메시지 출력
10. `/pipeline` 전체 파이프라인 실행 테스트
