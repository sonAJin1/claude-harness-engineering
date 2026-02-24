# /status — 프로젝트 진행 상태 확인 커맨드

## 커맨드 시그니처
```
/status [project-name]
```

## 목적

프로젝트의 파이프라인 진행 상태를 시각화하여 보여줍니다.
어느 단계까지 완료되었고 다음에 무엇을 해야 하는지 즉시 파악할 수 있습니다.

---

## 실행 프로토콜

### 1단계: 게이트 파일 스캔

다음 파일들의 존재 여부 확인:
```
projects/[project-name]/00.strategy/STRATEGY-APPROVED.md
projects/[project-name]/01.planning/PLANNING-APPROVED.md
projects/[project-name]/02.design/DESIGN-APPROVED.md
projects/[project-name]/03.development/DEV-APPROVED.md
projects/[project-name]/04.qa/QA-HANDOFF.md
```

### 2단계: 산출물 파일 스캔

각 단계 디렉토리의 파일 목록 확인.

### 3단계: 상태 리포트 출력

#### 형식 A: 정상 진행 중

```
📊 프로젝트 상태: [project-name]
확인 시각: [날짜/시간]

파이프라인 진행 현황:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[1] Strategy    ✅ 완료 및 승인됨
    📁 business-context.md
    📁 strategic-goals.md
    📁 STRATEGY-HANDOFF.md
    ✔️  STRATEGY-APPROVED.md

[2] Planning    ✅ 완료 및 승인됨
    📁 requirements.md
    📁 user-stories.md
    📁 roadmap.md
    📁 PLANNING-HANDOFF.md
    ✔️  PLANNING-APPROVED.md

[3] Design      🔄 진행 중 (승인 대기)
    📁 design-system.md
    📁 wireframes.md
    📁 component-specs.md
    📁 DESIGN-HANDOFF.md
    ⏳ DESIGN-APPROVED.md (미생성)

[4] Dev         ⏸️ 대기 중 (Design 승인 필요)
    📂 (파일 없음)

[5] QA          ⏸️ 대기 중
    📂 (파일 없음)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
진행률: ████████░░ 60% (2.5/5 단계)

📌 현재 상태: Design 완료, 승인 대기
▶️  다음 액션: Design 산출물 검토 후 승인 입력
   승인 시: DESIGN-APPROVED.md 생성 → /dev [project] 실행 가능
```

#### 형식 B: 프로젝트 없음

```
❌ 프로젝트를 찾을 수 없습니다: [project-name]

projects/ 디렉토리에 해당 프로젝트가 없습니다.

새 프로젝트를 시작하려면:
  /strategy [project-name] [요구사항]
  또는
  /pipeline [project-name] [요구사항]
```

#### 형식 C: 파이프라인 완료

```
📊 프로젝트 상태: [project-name]
확인 시각: [날짜/시간]

파이프라인 진행 현황:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[1] Strategy    ✅ 완료 및 승인됨
[2] Planning    ✅ 완료 및 승인됨
[3] Design      ✅ 완료 및 승인됨
[4] Dev         ✅ 완료 및 승인됨
[5] QA          ✅ 완료 (최종 단계)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
진행률: ██████████ 100% 완료!

🎉 모든 파이프라인 단계가 완료되었습니다.

산출물 위치: projects/[project-name]/
```

#### 형식 D: 전체 프로젝트 목록 (project-name 미입력 시)

```
/status (project-name 미입력)
```

```
📊 전체 프로젝트 현황
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

projects/ 디렉토리의 프로젝트:

프로젝트명          진행 단계        진행률
─────────────────────────────────────────
[project-1]        QA              100% ✅
[project-2]        Dev 진행 중      80%  🔄
[project-3]        Strategy 완료    20%  ⏸️

총 [N]개 프로젝트

특정 프로젝트 상세 확인: /status [project-name]
```

---

## 상태 아이콘 범례

| 아이콘 | 의미 |
|--------|------|
| ✅ | 완료 및 승인됨 |
| 🔄 | 산출물 작성 완료, 승인 대기 |
| ⏸️ | 대기 중 (이전 단계 승인 필요) |
| ❌ | 없음 / 오류 |
| 📁 | 파일 존재 |
| ✔️  | 게이트 파일 존재 (승인됨) |
| ⏳ | 게이트 파일 미생성 |
