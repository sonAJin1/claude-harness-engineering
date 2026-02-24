# 아티팩트 형식 표준

## 목적

파이프라인의 모든 단계에서 생성되는 산출물(아티팩트)이 일관된 형식을 따르도록 표준을 정의합니다.
이를 통해 팀 간 인계 시 빠른 이해와 컨텍스트 복원이 가능합니다.

---

## 단계별 산출물 형식 요약

| 팀 | 주요 산출물 | 형식 | 용도 |
|----|------------|------|------|
| Strategy | `strategy-report.html` | HTML (단독 실행) | 브라우저에서 열기 |
| Planning | `user-stories-figma.json` | Figma FigJam 호환 JSON | Figma 임포트 |
| Planning | `wireframes-figma.json` | Figma 프레임 호환 JSON | Figma 임포트 |
| Planning | `planning-preview.html` | HTML (단독 실행) | 브라우저에서 열기 |
| Design | `design-tokens.json` | W3C Design Tokens / Figma Tokens 호환 | Figma Tokens 플러그인 |
| Design | `components-figma.json` | Figma 컴포넌트 호환 JSON | Figma 임포트 |
| Design | `prototype.html` | HTML 인터랙티브 (단독 실행) | 브라우저 클릭 테스트 |
| Dev | `src/` (DDD 구조) | 실제 코드 | GitHub 레포 |
| Dev | `docs/architecture.md` | Markdown | 내부 참조 |
| QA | `test-plan.csv` | CSV | Excel / Google Sheets |
| QA | `test-cases.csv` | CSV | Excel / Google Sheets |
| QA | `QA-report.csv` | CSV | Excel / Google Sheets |
| QA | `QA-REPORT.md` | Markdown | CSV 대안 요약 |

---

## 단계별 상세 형식 표준

### 00.strategy/ (Strategy 팀)

#### strategy-report.html (주요 산출물)
단독 실행 가능한 HTML — 외부 CDN/라이브러리 의존성 금지:

필수 섹션:
1. 헤더: 프로젝트명, 날짜, 버전 배지
2. 비즈니스 컨텍스트: 문제 정의, 목표 사용자 카드, KPI 표
3. 전략적 목표: OKR 카드 (Objective + Key Results), 로드맵 타임라인
4. 리스크 매트릭스: 가능성/영향 조합별 색상 코딩
5. 경쟁 우위: 차별화 포인트 카드

스타일 규칙:
- 폰트: 시스템 폰트 스택 (외부 폰트 없음)
- 최대 너비: 960px
- 리스크 색상: 높음=`#ffebee`, 중간=`#fff3e0`, 낮음=`#e8f5e9`
- 로드맵: Flexbox 가로 타임라인

#### business-context.md, strategic-goals.md (내부 참조용)
strategy-report.html 생성의 원본 데이터. HANDOFF 파일 읽기에 활용됨.

---

### 01.planning/ (Planning 팀)

#### user-stories-figma.json
FigJam 임포트 호환 형식:

```json
{
  "format": "figjam-import",
  "version": "1.0",
  "frames": [
    {
      "name": "EPIC-001: [에픽명]",
      "type": "SECTION",
      "cards": [
        {
          "id": "US-001",
          "type": "STICKY",
          "content": "As a...\nI want to...\nSo that...\n\n수용 기준:\n- Given/When/Then\n\nPoints: N",
          "color": "YELLOW | GREEN | BLUE | GRAY",
          "tag": "Must Have | Should Have | Could Have | Won't Have",
          "points": 3,
          "priority": "P0 | P1 | P2"
        }
      ]
    }
  ]
}
```

색상 규칙: YELLOW=Must Have, GREEN=Should Have, BLUE=Could Have, GRAY=Won't Have

#### wireframes-figma.json
Figma 프레임 임포트 호환 형식:

```json
{
  "format": "figma-frames",
  "screens": [
    {
      "id": "SCR-001",
      "name": "[화면명]",
      "width": 375,
      "height": 812,
      "components": [
        { "type": "FRAME|TEXT|RECTANGLE|ELLIPSE", "name": "...", "x": 0, "y": 0, "width": 375, "height": 60 }
      ],
      "flows": [{ "trigger": "[트리거]", "target": "SCR-002" }],
      "stories": ["US-001"]
    }
  ]
}
```

#### planning-preview.html (주요 산출물)
단독 실행 가능한 HTML. 다음 3개 섹션 모두 포함 필수:
1. **사용자 스토리 보드**: 에픽별 레인, 스티키 노트 스타일 카드
2. **MVP 및 로드맵**: Phase 1(MVP) 성공 기준 + Phase 2/3 타임라인
3. **우선순위 매트릭스**: 사용자 가치 × 구현 복잡도 2x2 (Quick Win / Big Bet / Fill-in / Hard Slog)

---

### 02.design/ (Design 팀)

#### design-tokens.json
W3C Design Tokens 형식 / Figma Tokens 플러그인 호환:

```json
{
  "$metadata": { "project": "...", "date": "..." },
  "color": {
    "[name]": { "$value": "#XXXXXX", "$type": "color", "$description": "..." }
  },
  "typography": {
    "[style]": {
      "$value": { "fontFamily": "...", "fontSize": "...", "fontWeight": "...", "lineHeight": "..." },
      "$type": "typography"
    }
  },
  "spacing": {
    "[size]": { "$value": "Npx", "$type": "dimension" }
  },
  "borderRadius": { },
  "shadow": { },
  "breakpoint": { }
}
```

필수 토큰 카테고리: color, typography, spacing, borderRadius, shadow, breakpoint

#### components-figma.json
Figma 컴포넌트 임포트 호환 형식:

```json
{
  "format": "figma-components",
  "components": [
    {
      "id": "CMP-001",
      "name": "...",
      "variants": ["default", "hover", "disabled"],
      "props": [{ "name": "...", "type": "string|boolean|enum", "default": "..." }],
      "dimensions": { "width": "auto", "height": "40px", "padding": "8px 16px" },
      "tokens": { "background": "color.primary", "text": "color.white" },
      "interactions": { "click": "...", "hover": "...", "focus": "...", "error": "..." },
      "accessibility": { "role": "...", "ariaLabel": "..." }
    }
  ]
}
```

#### prototype.html (주요 산출물)
클릭 가능한 인터랙티브 HTML 프로토타입:
- 인라인 CSS + 인라인 JS (외부 의존성 없음)
- design-tokens.json 값을 CSS custom properties로 반영
- `.screen` 클래스로 화면 관리, `navigateTo(screenId)` 함수로 전환
- 모바일 프레임 (375px) 중앙 정렬
- 모든 SCR-XXX 화면 포함, 화면 전환 flow 구현

---

### 03.development/ (Dev 팀)

#### DDD 코드 구조 (`src/`)
4-레이어 아키텍처 필수 준수:

```
src/
├── domain/
│   ├── entities/       ← 비즈니스 규칙 포함 엔티티
│   ├── value-objects/  ← 불변 값 객체
│   ├── repositories/   ← 레포지토리 인터페이스 (추상)
│   ├── services/       ← 도메인 서비스
│   └── events/         ← 도메인 이벤트
├── application/
│   ├── use-cases/      ← Command/Query 유스케이스
│   ├── dtos/           ← 데이터 전송 객체
│   └── services/       ← 오케스트레이션 서비스
├── infrastructure/
│   ├── repositories/   ← 레포지토리 구현체
│   └── persistence/    ← DB 스키마/마이그레이션
└── interfaces/
    ├── api/            ← API 라우터
    └── controllers/    ← 컨트롤러
```

언어별 필수 파일:
- TypeScript: `package.json`, `tsconfig.json`, `.ts` 소스파일
- Python: `pyproject.toml` 또는 `requirements.txt`, `.py` 소스파일
- 공통: `README.md`, `.gitignore`, `docs/architecture.md`, `docs/implementation-plan.md`

GitHub 업로드: `gh repo create [project-name] --public --source=. --remote=origin --push`

---

### 04.qa/ (QA 팀)

#### test-plan.csv
```
섹션,항목,내용
테스트목표,목표1,[측정 기준]
테스트레벨,[레벨],[도구|담당|커버리지목표]
버그기준,[심각도],[정의|해결기한]
수용기준,[항목],[기준값]
일정,[단계],[기간|담당]
```

#### test-cases.csv
필수 컬럼:
```
TC_ID,테스트명,연관_스토리,우선순위,전제조건,단계1,단계2,단계3,단계4,단계5,예상결과,실제결과,통과여부
```
- `TC_ID` 형식: `TC-[영역]-[번호]` (예: TC-AUTH-001)
- `우선순위`: Critical / High / Medium / Low
- `통과여부`: PASS / FAIL / BLOCKED (실행 전 공백)

#### QA-report.csv
```
카테고리,항목,계획,실행,통과,실패,차단,통과율,비고
전체,테스트케이스,...
[심각도],버그,...
요구사항커버리지,FR-XXX,...
수용기준,[항목],...
릴리즈권고,[결과],...
```

#### QA-REPORT.md (CSV 대안 요약본)
CSV를 열 수 없는 환경을 위한 마크다운 요약. 실행 요약 표, 이슈 목록, 수용 기준 체크리스트, 릴리즈 권고사항 포함.

---

## 핸드오프 파일 (HANDOFF.md) 표준

모든 팀이 반드시 작성. 최대 500단어 이내:

```markdown
# [팀명] 핸드오프 문서

> 프로젝트: [project-name]
> 작성일: [YYYY-MM-DD]

## 작업 요약 (3줄 이내)
[이 팀이 한 일]

## 핵심 결정사항
- [결정 1]: [이유]
- [결정 2]: [이유]

## 다음 팀이 반드시 알아야 할 것
- [제약사항 1]
- [중요 컨텍스트 2]

## 중요 문서 (우선순위 순)
1. [파일명] — [왜 중요한가]
2. [파일명] — [왜 중요한가]

## 다음 팀에 전달하는 미결 사항
- [ ] [다음 팀이 결정해야 할 것 1]
- [ ] [다음 팀이 결정해야 할 것 2]
```

---

## 식별자 체계

| 유형 | 형식 | 예시 |
|------|------|------|
| 기능 요구사항 | FR-XXX | FR-001, FR-002 |
| 에픽 | EPIC-XXX | EPIC-001 |
| 사용자 스토리 | US-XXX | US-001, US-002 |
| 화면 | SCR-XXX | SCR-001 |
| 컴포넌트 | CMP-XXX | CMP-001 |
| 테스트 케이스 | TC-[영역]-XXX | TC-AUTH-001 |
| 버그 | BUG-XXX | BUG-001 |

---

## HTML 산출물 공통 규칙

- 인라인 CSS 필수 (외부 CDN/라이브러리 금지)
- 인라인 JS 허용 (최소화)
- `<meta charset="UTF-8">`, `<meta name="viewport">` 필수
- 파일 단독으로 브라우저에서 열기 가능해야 함
- 시스템 폰트 스택 사용: `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`

## JSON 산출물 공통 규칙

- 유효한 JSON 형식 필수 (JSON Lint 통과)
- 최상단에 `"format"`, `"version"`, `"project"`, `"date"` 필드 포함
- 식별자(US-XXX, CMP-XXX 등) 일관 사용
- UTF-8 인코딩

## CSV 산출물 공통 규칙

- UTF-8 인코딩
- 첫 행은 헤더
- 쉼표 포함 셀은 큰따옴표로 감싸기
- 개행 포함 셀은 큰따옴표로 감싸기
- Excel 및 Google Sheets에서 직접 열기 가능해야 함
