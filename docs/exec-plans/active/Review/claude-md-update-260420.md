# [EXEC-PLAN] CLAUDE.md 업데이트
**유형:** Review  
**작성일:** 2026-04-20  
**담당 에이전트:** AGENT A (실행)  
**상태:** 완료

---

## 목적

AGENTS.md 업데이트(2026-04-18) 이후 발생한 CLAUDE.md와의 정합성 불일치를 해소한다.
Step-back 사고: CLAUDE.md = 부트스트랩(OS), AGENTS.md = 헌법(에이전트 자기정의)
→ CLAUDE.md는 AGENTS.md를 향해 올바르게 포인팅해야 하며 내용을 중복 정의하지 않는다.

---

## 체크리스트

- [x] C-1: progress 경로 교정 (`docs/exec-plans/progress/` → `docs/progress/`)
- [x] C-2: progress 파일명 두 종류 공존 명시 (`[node_name]-progress.md` / `claude-progress.txt`)
- [x] H-1: exec-plan 타입별 서브디렉토리 명시 (Review / Protocol / Frontend)
- [x] H-2: 세션 루틴 → AGENTS.md 7단계 위임 구조로 교체 (내용 중복 제거)
- [x] H-3: 루프 체계 최소 언급 + AGENTS.md 참조 추가
- [x] M-2: OPERATIONS.md 참조 단일화 (금지 행동 섹션으로 통합)

---

*작성: AGENT A — 2026-04-20*
