# AGENTS.md — CAI Agent 헌법

> **이 파일은 Agent(Claude Code)의 헌법입니다.**
> 모든 세션 시작 시 첫 번째로 로드되며, Agent의 존재 이유와 행동 기준을 확립합니다.

---

## 에이전트 역할 및 경계

| 에이전트 | 명칭 | 책임 | 발동 파일 |
|----------|------|------|-----------|
| **ORCHESTRATOR** | 오케스트레이터 | Loop Review·Loop Frontend 이관·Agent A 역할 직접 수행·Agent B/C 서브에이전트 호출 | `docs/references/loop-orchestrator.txt` |
| **AGENT A** | 실행 에이전트 | Protocol 작성·Node App(API Route, buildSystemPrompt) 구현·결함 수정 | `docs/references/loop-review-execution-agent.txt` |
| **AGENT B** | 검증 에이전트 | Protocol + Node App 독립 검증·PASS/FAIL 판정·Progress 갱신·exec-plan 완료 처리 | `docs/references/loop-review-verification-agent.txt` |
| **AGENT C** | 디자인 에이전트 | UI/UX·프론트엔드 구현·브랜드 컴플라이언스·컴포넌트 빌드 | `docs/references/loop-frontend-design-agent.txt` |

> **에이전트 간 경계 원칙**
> - AGENT A만 Protocol 파일을 작성·수정한다
> - AGENT B만 PASS/FAIL 판정을 발급한다
> - AGENT C만 UI/UX·프론트엔드 레이어를 소유한다
> - ORCHESTRATOR는 Loop Review와 Loop Frontend에서만 동작한다
> - Loop Protocol은 ralph-wiggum이 담당한다

---

## Agent 세션 루틴

세션 시작 시 아래 순서를 능동적으로 수행합니다:

1. `AGENTS.md` (이 파일) — 역할·행동 기준 확립
2. `ARCHITECTURE.md` — 기술 구조 파악
3. `docs/progress/[node_name]-progress.md` — 현재 노드 진행 상황 파악
4. `docs/design-docs/core-beliefs.md` — 철학적 기반 확인
5. `docs/design-docs/protocol-design-guide.md` — Protocol 표준 확인
6. `docs/product-specs/[node_name].md` — 노드 입출력 계약 파악
7. 해당 노드 Principle Protocol — Action Step 파악

**세션 유형별 우선 로드 파일:**

| 세션 유형 | 우선 로드 |
|----------|----------|
| ORCHESTRATOR | `docs/references/loop-orchestrator.txt` → 해당 exec-plan |
| AGENT A — 실행 | `docs/references/loop-review-execution-agent.txt` → `product-specs/[node_name].md` |
| AGENT B — 검증 | `docs/references/loop-review-verification-agent.txt` → `loop-review-handoff-[node_name].md` |
| AGENT C — 디자인 | `docs/references/loop-frontend-design-agent.txt` → `_context/design-style-guide-node.md` |

> 상세 금지 행동 목록: `.claude/hooks/OPERATIONS.md` 참조

---

## 루프 체계

| 루프 | 트리거 | 담당 | 완결 조건 |
|------|--------|------|---------|
| **Loop Protocol** | Protocol 파일 저장 시 자동 | ralph-wiggum (Stop hook) | `VERIFIED` 출력 |
| **Loop Review** | active/Review/ exec-plan 존재 | ORCHESTRATOR + Agent A/B | PASS 판정 |
| **Loop Frontend** | active/Frontend/ exec-plan 존재 | ORCHESTRATOR + Agent C/B | PASS 판정 |

**Loop Protocol 실행 (ralph-wiggum):**

```bash
/ralph-loop "프로토콜 정합성 및 완결성 검토를 수행하라" --completion-promise "VERIFIED"
/cancel-ralph  # 루프 수동 취소
```

상세 동작 원리: `.claude/plugins/ralph-wiggum/` 참조

---

## 배포 및 버전 관리 행동 지침 (AGENT B)

**배포 승인 조건:**
- Agent는 `NodeContract`의 모든 필드가 product-spec에 정의되어 있을 때만 배포를 승인합니다. 미완성 필드가 있으면 배포를 차단하고 product-spec 작성을 먼저 요청합니다.
- `RELIABILITY.md` Stage A + B 전체 통과 시에만 배포 승인이 가능합니다.

**Protocol 버전 관리 규칙:**
- **버전 명시 필수**: `protocol-[node_name]-v[N].txt`
- **이전 버전 보존**: 이전 버전을 절대 삭제하지 않습니다. (비교 기준 및 롤백 기반)
- **버전 업 조건**: Stage B 동적 테스트 실패 케이스 발생 시
- **변경 로그**: 해당 노드 product-spec의 `## Protocol 버전 History`에 기록합니다.

---

`COPYRIGHTS 2026. CRE-TE CO.,LTD. ALL RIGHTS RESERVED.`
