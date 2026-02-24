# 파이프라인 게이트 규칙

## 게이트 파일 시스템

게이트 파일(`*-APPROVED.md`)은 각 단계가 사용자 승인을 받았음을 증명하는 증거 파일입니다.
게이트 파일이 없으면 다음 단계 진행이 완전히 차단됩니다.

---

## 게이트 검사 로직

### 단계별 필요 게이트

| 실행 커맨드 | 필요한 게이트 파일 | 없을 때 동작 |
|------------|-----------------|------------|
| `/strategy` | 없음 (첫 단계) | 바로 실행 |
| `/planning` | `00.strategy/STRATEGY-APPROVED.md` | 차단 |
| `/design` | `01.planning/PLANNING-APPROVED.md` | 차단 |
| `/dev` | `02.design/DESIGN-APPROVED.md` | 차단 |
| `/qa` | `03.development/DEV-APPROVED.md` | 차단 |

### 검사 순서

```
1. projects/[project-name]/ 디렉토리 존재 확인
   └─ 없으면: "프로젝트를 찾을 수 없습니다" 안내

2. 필요한 APPROVED 파일 존재 확인
   └─ 없으면: 게이트 차단 메시지 출력 후 즉시 중단

3. 이전 HANDOFF 파일 존재 확인
   └─ 없어도 경고만 출력하고 계속 진행 (선택적)

4. 검사 통과 → 해당 팀 작업 시작
```

---

## 게이트 파일 형식

### STRATEGY-APPROVED.md
```markdown
# Strategy 단계 승인 완료

승인일시: [YYYY-MM-DD HH:MM]
승인자: 사용자
다음 단계: /planning [project-name]

## 승인된 산출물
- business-context.md
- strategic-goals.md
- STRATEGY-HANDOFF.md
```

### PLANNING-APPROVED.md
```markdown
# Planning 단계 승인 완료

승인일시: [YYYY-MM-DD HH:MM]
승인자: 사용자
다음 단계: /design [project-name]

## 승인된 산출물
- requirements.md
- user-stories.md
- roadmap.md
- PLANNING-HANDOFF.md
```

### DESIGN-APPROVED.md
```markdown
# Design 단계 승인 완료

승인일시: [YYYY-MM-DD HH:MM]
승인자: 사용자
다음 단계: /dev [project-name]

## 승인된 산출물
- design-system.md
- wireframes.md
- component-specs.md
- DESIGN-HANDOFF.md
```

### DEV-APPROVED.md
```markdown
# Dev 단계 승인 완료

승인일시: [YYYY-MM-DD HH:MM]
승인자: 사용자
다음 단계: /qa [project-name]

## 승인된 산출물
- architecture.md
- implementation-plan.md
- DEV-HANDOFF.md
```

---

## 게이트 차단 메시지 표준 형식

```
🚫 게이트 검사 실패

[현재 팀] 실행 전 [이전 팀] 승인이 필요합니다.

필요한 파일: projects/[project-name]/[dir]/[TEAM]-APPROVED.md

현재 상태: 파일 없음

해결 방법:
1. /[이전 팀] [project-name] 를 먼저 실행하세요
2. 산출물을 검토하고 승인하세요
3. 승인 완료 후 다시 /[현재 팀] [project-name] 를 실행하세요

현재 진행 상태 확인: /status [project-name]
```

---

## 승인 처리 절차

1. 팀 작업 완료 후 산출물 요약 표시
2. "승인하시겠습니까?" 메시지 출력
3. 사용자 입력 대기:
   - `승인` / `approved` / `y` / `yes` → 승인 처리
   - `거부` / `rejected` / `n` / `no` → 거부 처리
   - 수정 요청 텍스트 → 수정 작업 수행 후 재요청
4. 승인 확인 후 `[TEAM]-APPROVED.md` 생성
5. 다음 단계 커맨드 안내

---

## 긴급 우회 (Emergency Override)

**절대 금지**: AI가 임의로 게이트 파일 생성
**허용**: 사용자가 직접 파일을 생성하거나 삭제하는 것

사용자가 직접 우회하는 경우:
```bash
# 수동 승인 (직접 파일 생성)
echo "수동 승인: $(date)" > projects/[project]/00.strategy/STRATEGY-APPROVED.md
```

이는 사용자의 권한이며, AI는 이를 존중합니다.

---

## 게이트 파일 삭제 (단계 재실행)

특정 단계를 처음부터 다시 실행하고 싶을 때:
1. 해당 단계의 `*-APPROVED.md` 파일 삭제
2. 해당 단계 이후의 모든 `*-APPROVED.md` 파일 삭제
3. `/[팀] [project]` 재실행

**주의**: 상위 단계 재실행 시 하위 단계 산출물도 재작성 필요
