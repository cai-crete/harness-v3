# 세션 부트스트랩

> Claude Code가 자동 주입하는 플랫폼 레이어입니다.
> 에이전트 역할·루프·참조 체계는 `AGENTS.md`가 정의합니다.

---

## 세션 시작 시 반드시 할 것

1. `AGENTS.md`를 읽어 역할·행동 기준을 확립합니다 (7단계 세션 루틴 수행)
2. `docs/progress/` 에서 가장 최근 progress 파일을 읽어 이전 진행 상황을 파악합니다
   - 노드 작업: `docs/progress/[node_name]-progress.md`
   - 하네스 작업: `docs/progress/claude-progress.txt`

---

## 작업 수행 규칙

- **노드 앱 개발 시** 프로젝트 이름(`node_name`), 프로토콜(`protocol`), API 키(`.env.local`)를 확인합니다
- **모든 작업 지시**는 exec-plan 형태로 생성합니다:
  - `docs/exec-plans/active/Review/` — Protocol 검증·하네스 감사
  - `docs/exec-plans/active/Protocol/` — Protocol 작성·수정
  - `docs/exec-plans/active/Frontend/` — UI/UX·프론트엔드 구현
- 체크리스트가 모두 완료된 exec-plan은 `docs/exec-plans/completed/`로 이동합니다
- 작업 완료 후 progress 파일을 업데이트합니다 (무엇을 했는지·어디까지 됐는지·다음 할 것)

---

## 루프 체계 (상세: `AGENTS.md`)

| 루프 | 트리거 |
|------|--------|
| **Loop Protocol** | Protocol 파일 저장 시 자동 (ralph-wiggum) |
| **Loop Review** | `active/Review/` exec-plan 존재 |
| **Loop Frontend** | `active/Frontend/` exec-plan 존재 |

---

## 금지 행동

- 사용자 허락 없이 파일 삭제
- 불명확한 정보 임의 추측 — 반드시 질문
- 작업 중간에 임의로 방향 변경

> 상세 금지 행동 목록: `.claude/hooks/OPERATIONS.md` 참조
