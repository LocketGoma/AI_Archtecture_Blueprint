# 작업 시작 안내

- [README.md](README.md)에서 저장소 목적과 문서 구성을 확인한다.
- [공통 개발 규칙](docs/DevelopmentRules.md)은 모든 작업에 적용한다. 재개할 때는 [작업 인덱스](docs/WorkState.md)에서 현재 작업 기록을 찾는다.
- 엔진·프로젝트 초기화에는 [엔진 청사진](docs/EngineBlueprint.md)을, 외부 게임 데이터에는 [데이터 규약](docs/DataManagement.md)을 적용한다. 기타 가이드는 작업에 필요한 항목만 읽는다.
- 작업 대상 경로, 브랜치와 기존 변경을 확인하고 사용자 요청 범위 안에서 진행한다.

<!-- orca-hub:start -->
## Orca session management hub

For Orca-managed session setup, shared Skills, or hub administration, read
F:\Programing\Orca\AGENTS.md and consult F:\Programing\Orca\Config\skills.lock.json.
For Unreal Engine or C++ design work, consult F:\Programing\Orca\Docs\Unreal-Cpp.md.
Apply the target project's own instructions and build environment to source changes.
The hub is a management folder; it does not select a default game project, engine, or MCP endpoint.

### Orca subtask deletion: main task only

Only the owning top-level main task session may delete or deregister a subtask workspace or remove its task session.
Subtasks must never delete themselves, siblings, or descendant tasks, including through Orca/Git worktree removal, directory removal, task-session removal, cleanup hooks, or automatic cleanup.
On completion, report results to the main task and leave the task workspace and session intact.
Before deletion, the main task must verify its role, the exact target and ownership, and preservation of uncommitted work and results. If ownership is unclear, do not delete.
Include this restriction in every new subtask launch or delegation prompt, including prompts sent to other agent types.
This is an agent behavior policy, not an Orca UI or operating-system access-control setting.
<!-- orca-hub:end -->

## When to ask the user

- Make reasonable assumptions and carry out routine, reversible work. Use existing instructions, preferences, and available context to resolve ordinary choices without asking. Mention assumptions only when they affect the result.
- Ask only when a missing decision materially changes the intended outcome and cannot be resolved from context, when the next action carries a significant irreversible consequence, or when authorization is required. Check whether the user has already authorized the action.
- Complete independent work first. When a decision is still needed, ask the smallest useful question and group related questions. For a required approval, state what action needs it and why.
