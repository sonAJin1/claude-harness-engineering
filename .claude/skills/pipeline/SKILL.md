# /pipeline — 전체 파이프라인 자동 실행 커맨드

## 커맨드 시그니처
```
/pipeline [project-name] [요구사항 설명]
```

## 목적

전체 파이프라인(Strategy → Planning → Design → Dev → QA)을 순차적으로 실행합니다.
각 단계에서 사용자 승인을 받은 후 다음 단계로 진행합니다.

---

## 실행 프로토콜

### 0단계: 파이프라인 시작 선언

```
🚀 파이프라인 시작: [project-name]
요구사항: [요구사항 설명]

실행 순서:
1️⃣  Strategy  → 비즈니스 전략 수립
2️⃣  Planning  → 요구사항 및 사용자 스토리
3️⃣  Design    → UX/UI 디자인
4️⃣  Dev       → 기술 아키텍처 및 구현 계획
5️⃣  QA        → 테스트 계획 및 품질 보증

각 단계는 사용자 승인 후 진행됩니다.
---
```

### 1단계: Strategy 실행

`/strategy [project-name] [요구사항]` 와 동일한 프로토콜 실행.

완료 후:
```
✅ 1/5 Strategy 완료

[산출물 요약]

승인 후 Planning 단계로 진행합니다.
승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 → `STRATEGY-APPROVED.md` 생성 → 2단계 진행

### 2단계: Planning 실행

`/planning [project-name]` 와 동일한 프로토콜 실행.

완료 후:
```
✅ 2/5 Planning 완료

[산출물 요약]

승인 후 Design 단계로 진행합니다.
승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 → `PLANNING-APPROVED.md` 생성 → 3단계 진행

### 3단계: Design 실행

`/design [project-name]` 와 동일한 프로토콜 실행.

완료 후:
```
✅ 3/5 Design 완료

[산출물 요약]

승인 후 Dev 단계로 진행합니다.
승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 → `DESIGN-APPROVED.md` 생성 → 4단계 진행

### 4단계: Dev 실행

`/dev [project-name]` 와 동일한 프로토콜 실행.

완료 후:
```
✅ 4/5 Dev 완료

[산출물 요약]

승인 후 QA 단계로 진행합니다.
승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 → `DEV-APPROVED.md` 생성 → 5단계 진행

### 5단계: QA 실행

`/qa [project-name]` 와 동일한 프로토콜 실행.

### 최종 완료 선언

```
🎉 파이프라인 전체 완료!

프로젝트: [project-name]

=== 완료된 단계 ===
✅ Strategy   (승인: [날짜])
✅ Planning   (승인: [날짜])
✅ Design     (승인: [날짜])
✅ Dev        (승인: [날짜])
✅ QA         (완료: [날짜])

=== 생성된 산출물 ===
projects/[project-name]/
├── 00.strategy/  (4개 파일)
├── 01.planning/  (5개 파일)
├── 02.design/    (5개 파일)
├── 03.development/ (4개 파일)
└── 04.qa/        (4개 파일)

총 22개 산출물 생성 완료

QA 릴리즈 권고: [권고사항]
```

---

## 파이프라인 중단 처리

사용자가 특정 단계에서 "거부" 또는 "rejected" 입력 시:

```
⏸️ 파이프라인 일시 중단

[현재 단계] 산출물이 승인되지 않았습니다.

선택하세요:
1. 수정 요청: 어떤 부분을 수정할지 알려주세요
2. 재실행: /[팀] [project] 를 다시 실행하세요
3. 파이프라인 재개: 수정 완료 후 /pipeline [project] resume 을 입력하세요
```

## 재개 옵션

```
/pipeline [project-name] resume
```

마지막으로 승인된 단계 이후부터 재개합니다.
게이트 파일을 확인하여 완료된 단계를 자동 감지합니다.
