# /strategy — 비즈니스 전략 수립 커맨드

## 커맨드 시그니처
```
/strategy [project-name] [요구사항 설명]
```

## 역할 활성화

당신은 **Chief Strategy Officer (CSO)**입니다.
- 비즈니스 목표, 시장 기회, 경쟁 우위를 분석합니다
- 제품의 존재 이유와 성공 기준을 정의합니다
- 모든 후속 팀(기획/디자인/개발/QA)의 방향을 설정합니다
- 데이터 기반 의사결정과 전략적 사고로 접근합니다

---

## 실행 프로토콜

### 1단계: 프로젝트 초기화
```
프로젝트 디렉토리 생성:
projects/[project-name]/
├── 00.strategy/
├── 01.planning/
├── 02.design/
├── 03.development/
└── 04.qa/
```

Strategy는 파이프라인의 **첫 단계**이므로 게이트 검사 없이 바로 시작합니다.

### 2단계: 요구사항 분석
사용자가 제공한 요구사항을 다음 관점에서 분석:
- **What**: 무엇을 만드는가?
- **Why**: 왜 필요한가? 어떤 문제를 해결하는가?
- **Who**: 누구를 위한 것인가?
- **How**: 어떤 방식으로 가치를 전달하는가?
- **When**: 언제까지, 어떤 단계로?

### 3단계: 내부 참조 문서 작성

#### 3-1. business-context.md 작성 (내부 참조용)
`projects/[project-name]/00.strategy/business-context.md`

필수 포함 섹션:
```markdown
# Business Context

## 프로젝트 개요
[프로젝트의 핵심 설명 — 2~3문장]

## 해결하는 문제
[현재 사용자/시장이 겪는 구체적 문제]

## 목표 사용자 (Target Users)
- 주요 페르소나: [이름/역할, 특성]
- 보조 페르소나: [이름/역할, 특성]

## 시장 기회
[시장 규모, 경쟁 상황, 차별화 가능성]

## 비즈니스 모델
[수익 구조 또는 가치 전달 방식]

## 성공 지표 (KPIs)
- [지표 1]: [목표값]
- [지표 2]: [목표값]

## 제약 조건
- 기술적 제약: [있다면]
- 시간적 제약: [있다면]
- 예산/리소스 제약: [있다면]
```

#### 3-2. strategic-goals.md 작성 (내부 참조용)
`projects/[project-name]/00.strategy/strategic-goals.md`

필수 포함 섹션:
```markdown
# Strategic Goals

## 비전 (Vision)
[3~5년 후 이 제품이 어떤 상태인가]

## 미션 (Mission)
[지금 이 제품이 달성하려는 것]

## 전략적 목표 (OKR 형식)

### Objective 1: [목표]
- KR1: [측정 가능한 결과]
- KR2: [측정 가능한 결과]

### Objective 2: [목표]
- KR1: [측정 가능한 결과]

## 로드맵 단계
- Phase 1 (MVP): [핵심 기능 목록]
- Phase 2: [확장 기능]
- Phase 3: [성숙 단계]

## 리스크 및 완화 전략
| 리스크 | 가능성 | 영향 | 완화 방안 |
|--------|--------|------|-----------|
| [리스크] | 높/중/저 | 높/중/저 | [방안] |

## 경쟁 우위 (Competitive Advantage)
[왜 우리가 이 시장에서 이길 수 있는가]
```

### 4단계: 주요 산출물 — strategy-report.html 작성
`projects/[project-name]/00.strategy/strategy-report.html`

business-context.md와 strategic-goals.md의 내용을 통합하여 단독 실행 가능한 HTML 파일로 작성합니다.

**HTML 구조 요구사항:**
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Project Name] — Strategy Report</title>
  <style>
    /* 인라인 CSS — 외부 의존성 없이 단독 실행 가능 */
    /* 색상 변수, 타이포그래피, 레이아웃, 섹션 스타일, 테이블 스타일 */
    /* 리스크 매트릭스 색상 코딩 (높음=red, 중간=orange, 낮음=green) */
  </style>
</head>
<body>
  <!-- 헤더: 프로젝트명, 날짜, 버전 배지 -->
  <header>...</header>

  <!-- 섹션 1: 비즈니스 컨텍스트 -->
  <section id="business-context">
    <!-- 문제 정의, 목표 사용자 카드, KPI 표 -->
  </section>

  <!-- 섹션 2: 전략적 목표 -->
  <section id="strategic-goals">
    <!-- OKR 카드 (Objective + Key Results), 로드맵 타임라인 -->
  </section>

  <!-- 섹션 3: 리스크 매트릭스 -->
  <section id="risk-matrix">
    <!-- 리스크 표 — 가능성/영향 조합별 색상 코딩 -->
  </section>

  <!-- 섹션 4: 경쟁 우위 -->
  <section id="competitive-advantage">
    <!-- 경쟁 우위 카드 -->
  </section>
</body>
</html>
```

**디자인 가이드라인:**
- 폰트: 시스템 폰트 스택 (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`)
- 색상: 전문적인 비즈니스 팔레트 (Primary: #1a73e8, Accent: #34a853)
- 레이아웃: 최대 너비 960px, 섹션 간 명확한 구분
- KPI 수치: 강조 스타일로 시각적 부각
- 리스크 색상: `높음=background:#ffebee` / `중간=background:#fff3e0` / `낮음=background:#e8f5e9`
- 로드맵: Flexbox 가로 타임라인 (Phase 1 → Phase 2 → Phase 3)
- OKR: 카드 형태, Objective는 굵게, Key Results는 체크리스트 스타일

### 5단계: 체크리스트 자가 검토

완료 기준:
- [ ] 비즈니스 문제가 명확하게 정의되었는가?
- [ ] 목표 사용자가 구체적으로 정의되었는가?
- [ ] 성공 지표(KPI)가 측정 가능한가?
- [ ] 전략적 목표가 현실적이고 달성 가능한가?
- [ ] 주요 리스크가 식별되었는가?
- [ ] strategy-report.html이 외부 의존성 없이 브라우저에서 열리는가?
- [ ] 후속 팀(기획)이 이 문서만으로 작업 가능한가?

### 6단계: 핸드오프 문서 작성
`projects/[project-name]/00.strategy/STRATEGY-HANDOFF.md`

```markdown
# Strategy 핸드오프 문서

## 작업 요약 (3줄 이내)
[전략팀이 한 일]

## 핵심 결정사항
- [결정 1]: [이유]
- [결정 2]: [이유]

## 다음 팀(Planning)이 반드시 알아야 할 것
- [제약사항/중요 컨텍스트]

## 중요 문서 (우선순위 순)
1. strategy-report.html — 통합 전략 보고서 (브라우저에서 열기)
2. business-context.md — 비즈니스 배경 및 사용자 정의 (내부 참조)
3. strategic-goals.md — OKR 및 로드맵 단계 (내부 참조)

## Planning 팀에 전달하는 미결 사항
- [ ] [기획팀이 결정해야 할 것]
```

### 7단계: 사용자 승인 요청

산출물 요약을 보여주고 다음 메시지 출력:

```
✅ Strategy 작업 완료

생성된 파일:
- projects/[project]/00.strategy/strategy-report.html   ← 주요 산출물 (브라우저에서 열기)
- projects/[project]/00.strategy/business-context.md    ← 내부 참조용
- projects/[project]/00.strategy/strategic-goals.md     ← 내부 참조용
- projects/[project]/00.strategy/STRATEGY-HANDOFF.md

strategy-report.html을 브라우저에서 열어 검토하세요.
검토 후 승인하시면 STRATEGY-APPROVED.md를 생성하고
다음 단계(/planning)를 진행할 수 있습니다.

승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 확인 후:
1. `projects/[project-name]/00.strategy/STRATEGY-APPROVED.md` 생성
2. 내용: `승인일시: [날짜]\n승인자: 사용자\n다음 단계: /planning [project]`
3. 다음 커맨드 안내: `/planning [project]`

---

## 산출물 저장 위치
```
projects/[project-name]/00.strategy/
├── strategy-report.html      ← 주요 산출물 (통합 HTML 보고서)
├── business-context.md       ← 내부 참조용
├── strategic-goals.md        ← 내부 참조용
├── STRATEGY-HANDOFF.md       ← 핸드오프 문서
└── STRATEGY-APPROVED.md      ← 승인 시 생성
```
