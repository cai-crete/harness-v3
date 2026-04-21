# ARCHITECTURE.md — 시스템 기술 구조 지도

> Agent는 이 파일 하나로 CAI/Project-10 시스템의 전체 구조를 파악합니다.

---

## 시스템 개요

각 노드는 독립된 Next.js 앱으로 구현되며, Gemini API의 `systemInstruction` 파라미터에 Principle Protocol을 주입하여 AI 동작을 제어하는 구조입니다.

---

## 코드맵

시스템은 10개의 독립된 노드 앱(`project_N01` ~ `project_N10`) 패턴으로 구성됩니다.

> **참고**: 각 노드의 세부 비즈니스 역할 및 입출력 명세는 `docs/product-specs/index.md`를 단일 진실 공급원(SSOT)으로 참조합니다.

**노드 앱 내부 모듈 구조** (모든 노드 공통):

```
project_[node_name]/
├── _context/          ← 노드 전용 하네스 (Protocol, Knowledge Docs)
│   ├── protocol-[node_name]-v[N].txt
│   └── [knowledge-doc].txt
├── app/
│   ├── page.tsx       ← 사용자 입력 UI
│   ├── api/[node_name]/    ← AI API 호출 라우트
│   └── components/    ← 각 컴포넌트별 개발 코드
└── lib/
    └── prompt.ts      ← buildSystemPrompt() 구현
```

---

## 시스템 디렉토리 구조

```
# 논리 경로명 기준 표기 (실제: cai-harness-print/)
CAI/
├── AGENTS.md              ← Agent 행동 헌법 (모든 세션 첫 로드)
├── ARCHITECTURE.md        ← 이 파일. 기술 구조 지도
├── import/                ← 외부 자료를 임시로 불러오는 버퍼 공간
├── .claude/
│   └── plugins/
│       └── ralph-wiggum/          ← Loop Protocol 자가-반복 검증 플러그인
│           ├── plugin.yaml        ← 플러그인 메타데이터 (max 3회)
│           ├── commands/
│           │   ├── ralph-loop.md  ← /ralph-loop 커맨드 정의
│           │   └── cancel-ralph.md ← /cancel-ralph 커맨드 정의
│           ├── hooks/
│           │   └── stop-hook.sh   ← Stop hook: 종료 차단 + 재주입
│           └── scripts/
│               └── setup-ralph-loop.sh ← 상태 파일 초기화
└── docs/
    ├── FRONTEND.md        ← 프론트엔드 개발 가이드
    ├── PLANS.md           ← 로드맵 & 개발 우선순위
    ├── PRODUCT_SENSE.md   ← 제품 의사결정 원칙
    ├── QUALITY_SCORE.md   ← 출력 품질 + Protocol 컴플라이언스 기준
    ├── RELIABILITY.md     ← Protocol 검증 파이프라인
    ├── SECURITY.md        ← 보안 가이드라인
    ├── design-docs/
    │   ├── index.md                  ← 설계 원칙 개요
    │   ├── core-beliefs.md           ← CAI 핵심 철학
    │   ├── protocol-design-guide.md  ← Protocol 작성·검증·컴플라이언스 표준
    │   └── review-guide.md           ← 오류 검토 보고서 작성 표준 (3단계 프로세스·심각도·아카이브 규칙)
    ├── design-style/
    │   ├── DESIGN.md                  ← 디자인 시스템 & UI/UX 표준 개요
    │   └── design-style-guide-CAI.md  ← CAI 전체 디자인 스타일 가이드
    ├── reviews/
    │   └── Error_Review_Report-v.[N]-[YYMMDD].md  ← 정합성 검토 보고서 아카이브
    ├── exec-plans/
    │   ├── active/                   ← 진행 중인 작업 계획 (living document)
    │   ├── completed/                ← 완료된 작업 계획 아카이브
    │   └── tech-debt-tracker.md      ← 기술 부채 목록
    ├── generated/                    ← 코드베이스에서 자동 추출된 검증된 사실
    ├── progress/
    │   └── [node_name]-progress.md   ← 노드별 세션 간 컨텍스트
    ├── product-specs/
    │   ├── index.md                  ← 노드 스펙 인덱스
    │   ├── node-spec-template.md     ← 노드 스펙 작성 템플릿
    │   └── [node_name].md            ← 노드 스펙
    └── references/
        ├── loop-orchestrator.txt            ← ORCHESTRATOR: Loop Review·Frontend 이관 지침
        ├── loop-review-execution-agent.txt  ← AGENT A: 실행 에이전트 지침
        ├── loop-review-verification-agent.txt ← AGENT B: 검증 에이전트 지침
        ├── loop-frontend-design-agent.txt   ← AGENT C: 디자인 에이전트 지침
        ├── loop-protocol-verification-agent.txt ← Protocol 정합성 4-체크 검증
        ├── protocol-patterns-llms.txt       ← Protocol 패턴 레퍼런스
        └── api-patterns-llms.txt            ← API 통합 패턴 레퍼런스
```

---

## 레이어 구조 및 경계
구현 및 검증 권한: 각 레이어의 구현(A, C) 및 검증(B) 권한과 세부 루프 절차는 `AGENTS.md`의 정의를 최우선으로 따른다.

| 레이어 | 표준 | 역할 |
|--------|------|------|
| **UI** | Next.js (App Router) + Tailwind CSS | 사용자 입력 수집, 결과 렌더링 |
| **API Route** | Next.js API Routes | 입력 검증, AI API 호출, 응답 반환 |
| **AI Core** | Google Gemini API (`gemini-2.5-pro`) | Protocol 실행, 산출물 생성 |
| **이미지 처리** | 노드별 별도 정의 | 입력 이미지 전처리, 출력 이미지 후처리 |
| **배포** | Vercel | 정적 자산 + 서버리스 함수 호스팅 |
| **패키지 매니저** | npm | 의존성 관리 |
| **검증** | `RELIABILITY.md` | PASS/FAIL 판정 |

**레이어 경계 규칙:**
- UI 레이어는 AI API를 직접 호출하지 않는다 — 반드시 API Route를 경유한다
- API Route는 `buildSystemPrompt()`를 통해서만 시스템 프롬프트를 구성한다
- Protocol 내용은 코드에 하드코딩하지 않는다 — `_context/` 파일에서 로드한다

---

## 아키텍처 불변식

반드시 유지해야 하는 제약 — 어떤 이유로도 위반하지 않는다:

1. **Protocol 우선**: AI 동작은 항상 Protocol로 제어한다. 코드로 Protocol 결함을 우회하지 않는다
2. **주입 경로 단일화**: 시스템 프롬프트는 반드시 `buildSystemPrompt()`를 통해서만 구성된다
3. **노드 독립성**: 각 노드 앱은 다른 노드 앱에 의존하지 않는다
4. **버전 불삭제**: 이전 Protocol 버전 파일을 삭제하지 않는다
5. **스펙 선행**: product-spec 없이 노드 앱을 구현하지 않는다

**만들어서는 안 되는 의존성:**
- 노드 앱 → 다른 노드 앱 (직접 호출 금지)
- API Route → Gemini API (buildSystemPrompt 없이 직접 호출 금지)

---

## 데이터 흐름

**노드 데이터 흐름:**

```
1. 사용자 입력 (UI)
   └─ 이미지, 텍스트, 파라미터

2. API Route 수신
   └─ 입력 검증 + 형식 변환

3. 시스템 프롬프트 조합 (buildSystemPrompt)
   ┌─ Principle Protocol (필수)
   ├─ Knowledge Doc 1 (선택)
   └─ Knowledge Doc 2 (선택)
   → [Protocol]\n\n---\n\n[Knowledge Doc 1]\n\n---\n\n...

4. Gemini API 호출
   └─ systemInstruction: buildSystemPrompt(...)
      contents: [{ role: "user", parts: [입력 데이터] }]
      model: "gemini-2.5-pro"

5. 응답 수신 + 후처리
   └─ 텍스트, 이미지, 구조화 데이터

6. UI 렌더링
   └─ 사용자에게 산출물 표시
```

**계층 충돌 규칙**: 상위 계층이 하위 계층을 항상 override합니다.

```
Principle Protocol  >  Knowledge Docs  >  User Input
     (불변 원칙)           (참조 지식)       (실행 명령)
```

**Agent가 구현하는 핵심 함수 (TypeScript)**:

```typescript
// 모든 노드 공통 — buildSystemPrompt() 시그니처는 동일
function buildSystemPrompt(
  principleProtocol: string,
  knowledgeDocs: string[] = []
): string {
  return [principleProtocol, ...knowledgeDocs].join("\n\n---\n\n");
}

// 모든 노드 공통 — Gemini API 호출
const response = await googleAI.models.generateContent({
  model: "gemini-2.5-pro",
  config: { systemInstruction: buildSystemPrompt(principleProtocol, knowledgeDocs) },
  contents: [{ role: "user", parts: [{ text: userInput }] }],
});
```

---

## 핵심 타입 / 데이터 구조

각 노드 앱의 데이터 입출력 및 메타데이터 명세를 정의하는 핵심 타입 구조입니다.

```typescript
interface NodeContract {
  nodeId: string;              // 예: "N09"
  nodeName: string;            // 예: "change viewpoint"
  phase: 1 | 2 | 3 | 4;
  input: {
    type: string;              // 예: "image + text"
    schema: object;
  };
  output: {
    type: string;              // 예: "image + analysis report"
    schema: object;
  };
  protocolVersion: string;     // 예: "v4"
  knowledgeDocs: string[];     // 함께 주입되는 지식문서 목록
  complianceChecks: string[];  // QUALITY_SCORE.md의 체크리스트 항목
}
```

---

## 횡단 관심사

모든 노드 앱에 공통으로 적용되는 비기능 요구사항(에러 처리, 로깅, 보안 등)에 대한 세부 구현 및 정책은 다음 문서를 따릅니다:

- **프론트엔드/API 구현 지침**: `docs/FRONTEND.md`
- **보안 및 데이터 관리**: `docs/SECURITY.md`
- **출력 품질 및 컴플라이언스**: `docs/QUALITY_SCORE.md`

*(※ 단, Gemini API 키 환경변수(`GEMINI_API_KEY`) 단일 사용 및 업로드 이미지의 무상태(Stateless) 처리 원칙은 모든 노드의 아키텍처 제약으로 강제됩니다.)*

---

`COPYRIGHTS 2026. CRE-TE CO.,LTD. ALL RIGHTS RESERVED.`
