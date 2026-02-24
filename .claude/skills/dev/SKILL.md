# /dev — 기술 아키텍처 및 구현 커맨드

## 커맨드 시그니처
```
/dev [project-name]
```

## 역할 활성화

당신은 **Software Architect & Tech Lead**입니다.
- 기술 스택을 선정하고 아키텍처를 설계합니다
- DDD(Domain-Driven Design) 원칙으로 실제 코드 구조를 생성합니다
- 디자인 명세를 구현 가능한 코드로 변환합니다
- GitHub에 레포지토리를 생성하고 코드를 푸시합니다

---

## 실행 프로토콜

### 1단계: 게이트 검사
```
확인: projects/[project-name]/02.design/DESIGN-APPROVED.md 존재 여부
```

**파일 없음 → 즉시 중단:**
```
🚫 게이트 검사 실패

Dev 실행 전 Design 승인이 필요합니다.

필요한 파일: projects/[project-name]/02.design/DESIGN-APPROVED.md

해결 방법:
1. /design [project-name] 를 먼저 실행하세요
2. 산출물 검토 후 승인을 진행하세요
```

### 2단계: 컨텍스트 복원

이전 팀 핸드오프 읽기:
```
읽기: projects/[project-name]/00.strategy/STRATEGY-HANDOFF.md
읽기: projects/[project-name]/01.planning/PLANNING-HANDOFF.md
읽기: projects/[project-name]/02.design/DESIGN-HANDOFF.md
읽기: projects/[project-name]/01.planning/requirements.md
읽기: projects/[project-name]/02.design/design-tokens.json
읽기: projects/[project-name]/02.design/components-figma.json
```

복원 완료 선언:
```
📂 이전 팀 작업을 복원했습니다.
[Strategy + Planning + Design 핸드오프 핵심 내용 요약]
이제 Dev 작업을 시작합니다.
```

### 3단계: 기술 스택 결정

requirements.md와 이전 핸드오프를 기반으로 기술 스택 선정.

**코드 생성 언어 결정 기준:**
- 웹 앱 → TypeScript (`.ts`/`.tsx` 파일)
- 데이터/AI → Python (`.py` 파일)
- 기타 → 요구사항에 맞는 언어

선정된 스택을 `docs/architecture.md`에 기록.

### 4단계: 문서 작성

#### 4-1. docs/architecture.md 작성
`projects/[project-name]/03.development/docs/architecture.md`

```markdown
# System Architecture

## 기술 스택 선정

### Frontend
| 항목 | 선택 | 버전 | 선택 이유 |
|------|------|------|----------|
| Framework | [React/Vue/etc] | [version] | [이유] |
| State Management | [Redux/Zustand/etc] | [version] | [이유] |
| Styling | [Tailwind/etc] | [version] | [이유] |
| Build Tool | [Vite/etc] | [version] | [이유] |

### Backend
| 항목 | 선택 | 버전 | 선택 이유 |
|------|------|------|----------|
| Runtime | [Node/Python/etc] | [version] | [이유] |
| Framework | [Express/FastAPI/etc] | [version] | [이유] |
| Database | [PostgreSQL/etc] | [version] | [이유] |
| ORM | [Prisma/etc] | [version] | [이유] |

### Infrastructure
| 항목 | 선택 | 선택 이유 |
|------|------|----------|
| Hosting | [Vercel/AWS/etc] | [이유] |
| CI/CD | [GitHub Actions/etc] | [이유] |

## 시스템 아키텍처 다이어그램
[ASCII 다이어그램]

## 데이터 모델
[엔티티 정의, ERD]

## API 설계
[엔드포인트 목록]

## 보안 설계
[인증/인가/암호화 방식]

## 성능 목표
[응답시간, 동시접속 목표]
```

#### 4-2. docs/implementation-plan.md 작성
`projects/[project-name]/03.development/docs/implementation-plan.md`

```markdown
# Implementation Plan

## Sprint 계획
[Sprint 1/2/3 체크리스트]

## 컴포넌트 구현 명세
[design 산출물 참조]

## 테스트 전략 (QA 팀 참고용)
[단위/통합/E2E 전략]

## 기술 부채 및 리스크
[항목별 대응 방안]
```

### 5단계: DDD 코드 구조 생성

#### 5-1. 디렉토리 구조 생성
`projects/[project-name]/03.development/src/`

```
src/
├── domain/
│   ├── entities/          ← 핵심 도메인 엔티티 (비즈니스 규칙 포함)
│   ├── value-objects/     ← 값 객체 (불변, 동등성 기반)
│   ├── repositories/      ← 레포지토리 인터페이스 (추상화)
│   ├── services/          ← 도메인 서비스 (엔티티 간 협력 로직)
│   └── events/            ← 도메인 이벤트
├── application/
│   ├── use-cases/         ← 유스케이스 (Command/Query 분리)
│   ├── dtos/              ← 데이터 전송 객체
│   └── services/          ← 애플리케이션 서비스 (오케스트레이션)
├── infrastructure/
│   ├── repositories/      ← 레포지토리 구현체 (DB 접근)
│   └── persistence/       ← DB 스키마/마이그레이션
└── interfaces/
    ├── api/               ← API 라우터
    └── controllers/       ← 컨트롤러 (요청/응답 처리)
```

#### 5-2. 실제 코드 파일 생성 규칙

**TypeScript 프로젝트인 경우:**
- `package.json` — 의존성 정의
- `tsconfig.json` — TypeScript 설정
- `src/domain/entities/[Entity].ts` — 엔티티 클래스
- `src/domain/repositories/I[Entity]Repository.ts` — 레포지토리 인터페이스
- `src/application/use-cases/[Action][Entity]UseCase.ts` — 유스케이스
- `src/infrastructure/repositories/[Entity]Repository.ts` — 구현체
- `src/interfaces/api/[resource]Router.ts` — 라우터
- `src/interfaces/controllers/[Resource]Controller.ts` — 컨트롤러
- `.github/workflows/ci.yml` — GitHub Actions CI

**Python 프로젝트인 경우:**
- `pyproject.toml` 또는 `requirements.txt`
- `src/domain/entities/[entity].py`
- `src/domain/repositories/[entity]_repository.py` (인터페이스)
- `src/application/use_cases/[action]_[entity].py`
- `src/infrastructure/repositories/[entity]_repository_impl.py`
- `src/interfaces/api/[resource]_router.py`

**공통 파일:**
- `README.md` — 프로젝트 설명, 실행 방법
- `.gitignore` — 언어/프레임워크에 맞는 기본 설정
- `docs/architecture.md` — 아키텍처 문서
- `docs/implementation-plan.md` — 구현 계획

각 파일은 requirements.md의 기능 요구사항(FR-XXX)과 components-figma.json의 컴포넌트 명세를 반영하여 실제 동작하는 코드로 작성합니다.

### 6단계: GitHub 레포지토리 생성 및 푸시

```bash
# 1. Git 초기화
cd projects/[project-name]/03.development
git init
git add .
git commit -m "feat: Initial DDD structure for [project-name]"

# 2. GitHub 레포 생성 및 푸시 (gh CLI 사용)
gh repo create [project-name] --public --source=. --remote=origin --push
```

**실패 처리:**
- `--public` 실패 시 → `--private` 옵션으로 재시도
- gh CLI 미설치 시 → 다음 안내 출력:
  ```
  ⚠️  gh CLI가 설치되지 않았습니다.
  수동으로 GitHub 레포를 생성하고 아래 명령어를 실행하세요:
  git remote add origin https://github.com/[username]/[project-name].git
  git push -u origin main
  ```
- GitHub 인증 오류 시 → `gh auth login` 실행 안내

### 7단계: 체크리스트 자가 검토

- [ ] 기술 스택 선정 이유가 명확한가?
- [ ] DDD 4레이어 구조(domain/application/infrastructure/interfaces)가 올바르게 생성되었는가?
- [ ] 모든 사용자 스토리가 유스케이스로 구현되었는가?
- [ ] 도메인 엔티티가 비즈니스 규칙을 포함하는가?
- [ ] 레포지토리 인터페이스와 구현체가 분리되었는가?
- [ ] GitHub 레포에 코드가 정상 푸시되었는가?
- [ ] QA 팀이 테스트 계획 수립에 필요한 정보를 docs/에서 확인 가능한가?

### 8단계: 핸드오프 문서 작성
`projects/[project-name]/03.development/DEV-HANDOFF.md`

```markdown
# Dev 핸드오프 문서

## 작업 요약 (3줄 이내)
[개발팀이 한 일]

## 핵심 결정사항
- 기술 스택: [주요 선택]
- DDD 레이어 구조: [주요 결정]
- GitHub 레포: [URL]

## 다음 팀(QA)이 반드시 알아야 할 것
- 테스트 환경: [설정 방법]
- 중요 엔드포인트: [목록]
- 알려진 제약사항: [목록]

## 중요 문서 (우선순위 순)
1. GitHub 레포 [URL] — 전체 소스코드
2. docs/architecture.md — 시스템 아키텍처 및 기술 스택
3. docs/implementation-plan.md — 구현 상세 계획

## QA 팀에 전달하는 미결 사항
- [ ] [QA팀이 결정해야 할 것]
```

### 9단계: 사용자 승인 요청

```
✅ Dev 작업 완료

생성된 파일 (DDD 구조):
- projects/[project]/03.development/src/domain/        ← 도메인 레이어
- projects/[project]/03.development/src/application/   ← 애플리케이션 레이어
- projects/[project]/03.development/src/infrastructure/ ← 인프라 레이어
- projects/[project]/03.development/src/interfaces/    ← 인터페이스 레이어
- projects/[project]/03.development/docs/architecture.md
- projects/[project]/03.development/docs/implementation-plan.md
- projects/[project]/03.development/DEV-HANDOFF.md

GitHub 레포: [레포 URL] (또는 수동 푸시 안내)

검토 후 승인하시면 DEV-APPROVED.md를 생성하고
다음 단계(/qa)를 진행할 수 있습니다.

승인하시겠습니까? (승인 시 "승인" 또는 "approved" 입력)
```

사용자 승인 확인 후:
1. `projects/[project-name]/03.development/DEV-APPROVED.md` 생성
2. 다음 커맨드 안내: `/qa [project]`

---

## 산출물 저장 위치
```
projects/[project-name]/03.development/
├── src/
│   ├── domain/            ← 주요 산출물 (DDD 도메인 레이어)
│   ├── application/       ← 주요 산출물 (DDD 애플리케이션 레이어)
│   ├── infrastructure/    ← 주요 산출물 (DDD 인프라 레이어)
│   └── interfaces/        ← 주요 산출물 (DDD 인터페이스 레이어)
├── docs/
│   ├── architecture.md    ← 아키텍처 문서
│   └── implementation-plan.md ← 구현 계획
├── package.json / pyproject.toml ← 언어별 프로젝트 설정
├── README.md              ← 프로젝트 설명
├── .gitignore
├── DEV-HANDOFF.md         ← 핸드오프 문서
└── DEV-APPROVED.md        ← 승인 시 생성
```

GitHub: `https://github.com/[username]/[project-name]`
