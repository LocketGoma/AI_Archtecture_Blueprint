# 작업별 에이전트 스킬

작업 성격에 맞는 스킬을 찾고 필요할 때 선택해 도입하는 목록이다. 프로젝트의 빌드 스크립트와 엔진 버전에 맞는 공식 문서를 기준으로 삼는다. 스킬이 없어도 각 분야의 기준 자료와 저장소 지침으로 진행할 수 있다.

## 사용 지표가 확인된 커뮤니티 후보

설치 수는 Skills Directory의 개별 스킬 누적 표시, 별 수는 GitHub 저장소 단위의 표시다. 수치는 변동하며 프로젝트 적합성은 적용 조건으로 판단한다.

| 작업 | 스킬과 공개 지표 | 적용 조건 | 선택 설치 명령 | 출처 |
| --- | --- | --- | --- | --- |
| 일반 C++ 빌드 | `cmake` · 약 2.1천 설치 / 314별 | 기존 프로젝트가 CMake를 사용할 때 타깃, 프리셋, 의존성, CI 빌드 검토 | `npx skills add mohitmishra786/low-level-dev-skills --skill cmake` | [목록과 설치 지표](https://www.skills.sh/mohitmishra786/low-level-dev-skills/cmake) · [원본 저장소](https://github.com/mohitmishra786/low-level-dev-skills) |
| Unity 빌드 | `unity-build-pipeline` · 약 1.8만 설치 / 1.4만별 | Build Profiles, Mono·IL2CPP, 배치 빌드 설정을 검토한다. 예시는 Unity 6.3 계열이며 실제 프로젝트의 버전과 플랫폼을 확인한다. | `npx skills add gamedev-skills/awesome-gamedev-agent-skills --skill unity-build-pipeline` | [목록과 설치 지표](https://www.skills.sh/gamedev-skills/awesome-gamedev-agent-skills/unity-build-pipeline) · [원본](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/unity/unity-build-pipeline/SKILL.md) |
| 게임 개발 | `game-development` · 약 4천 설치 / 5.1만별 | 코어 루프와 입력, 2D 설계 항목을 찾는 데 사용한다. 세부 지침은 참조하는 하위 스킬의 내용과 적용 범위를 확인한다. | `npx skills add sickn33/agentic-awesome-skills --skill game-development` | [목록과 설치 지표](https://www.skills.sh/sickn33/agentic-awesome-skills/game-development) · [원본](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/game-development/SKILL.md) |
| 플레이어 저장 | `save-systems` · 약 2.4만 설치 / 1.4만별 | 저장 버전, 마이그레이션, 중단 시 복구와 백업을 설계한다. Godot·Python 예시는 대상 엔진에 맞춰 해석한다. | `npx skills add gamedev-skills/awesome-gamedev-agent-skills --skill save-systems` | [목록과 설치 지표](https://www.skills.sh/gamedev-skills/awesome-gamedev-agent-skills/save-systems) · [원본](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/save-systems/SKILL.md) |
| 결함 조사 | `systematic-debugging` · 약 37만 설치 / 33.6만별 | 재현, 증거 수집, 가설 검증, 수정과 회귀 확인에 사용한다. 테스트와 디버거는 프로젝트에 있는 것을 선택한다. | `npx skills add obra/superpowers --skill systematic-debugging` | [목록과 설치 지표](https://www.skills.sh/obra/superpowers/systematic-debugging) · [원본](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) |

외부 JSON을 별도 도구나 CI에서 검증하고 Node.js 실행 환경을 사용하기로 한 경우, `zaggino/z-schema`의 `writing-json-schemas`와 `validating-json-data`를 선택할 수 있다. 개별 설치 지표는 약 345건과 221건이다. 실제 데이터 형식의 기준은 아래 JSON Schema 명세를 사용한다. [스키마 작성](https://www.skills.sh/zaggino/z-schema/writing-json-schemas) · [데이터 검증](https://www.skills.sh/zaggino/z-schema/validating-json-data) · [원본 저장소](https://github.com/zaggino/z-schema/tree/main/skills)

```sh
npx skills add zaggino/z-schema --skill writing-json-schemas
npx skills add zaggino/z-schema --skill validating-json-data
```

## 공식 제공자 스킬

| 작업 | 제공자와 스킬 | 적용 조건 | 선택 설치 명령 | 출처 |
| --- | --- | --- | --- | --- |
| C++ 빌드 도구 지원 | Microsoft `generate-compile-commands` | CMake·MSBuild의 컴파일 데이터베이스를 정비할 때 선택한다. 실제 타깃의 컴파일과 링크는 프로젝트 빌드로 검증한다. | `npx skills add https://github.com/microsoft/cpp-language-server/tree/main/plugins/cpp-language-server/skills/generate-compile-commands --skill generate-compile-commands` | [원본](https://github.com/microsoft/cpp-language-server/blob/main/plugins/cpp-language-server/skills/generate-compile-commands/SKILL.md) |
| Unreal C++ 개발 | JetBrains `ue-code-authoring` | Rider와 해당 IDE 도구를 사용하는 프로젝트에서 UE 모듈, 리플렉션, 소스 변경과 빌드 검토에 사용한다. | `npx skills add JetBrains/rider-skills --skill ue-code-authoring` | [원본](https://github.com/JetBrains/rider-skills/blob/master/skills/ue-code-authoring/SKILL.md) |
| Unity 빌드와 테스트 | Unity `unity-cli` · 약 1.2만 설치 | 프로젝트가 공식 Unity CLI를 사용하고 호환 도구를 갖췄을 때 선택한다. 실행 중인 에디터 연동에는 Pipeline 패키지 조건을 확인한다. | `npx skills add Unity-Technologies/skills --skill unity-cli` | [목록과 설치 지표](https://www.skills.sh/unity-technologies/skills/unity-cli) · [원본](https://github.com/Unity-Technologies/skills/blob/main/skills/unity-cli/SKILL.md) · [CLI와 Pipeline 조건](https://docs.unity.com/en-us/unity-production-pipeline/local-tools-cli/unity-cli-pipeline-package) |
| 독립 C# 빌드 | Microsoft .NET `msbuild` · 약 3.3천 설치 | 독립 .NET 프로젝트의 SDK, 구성, 빌드 오류를 다룬다. Unity Player는 Unity의 빌드 경로에서 검증한다. | `npx skills add dotnet/skills --skill msbuild` | [목록과 설치 지표](https://www.skills.sh/dotnet/skills/msbuild) · [원본](https://github.com/dotnet/skills/blob/main/plugins/dotnet/skills/msbuild/SKILL.md) |
| 게임 코어 루프 | Unity `craft-game-floors` · 약 1.8천 설치 | Unity 프로젝트의 첫 플레이 가능 버전, 코어 루프와 조작감에 맞춰 사용한다. 라이브 서비스와 텔레메트리는 별도 요구가 있는 경우에 검토한다. | `npx skills add Unity-Technologies/skills --skill craft-game-floors` | [목록과 설치 지표](https://www.skills.sh/unity-technologies/skills/craft-game-floors) · [원본](https://github.com/Unity-Technologies/skills/blob/main/skills/craft-game-floors/SKILL.md) |
| Unreal 자동화 테스트 | JetBrains `ue-test-authoring` | Rider를 쓰는 Unreal 프로젝트의 테스트 코드, 모듈, 프레임워크 선택과 검증에 사용한다. | `npx skills add JetBrains/rider-skills --skill ue-test-authoring` | [원본](https://github.com/JetBrains/rider-skills/blob/master/skills/ue-test-authoring/SKILL.md) |
| 설계·의사결정 문서 | Anthropic `doc-coauthoring` · 약 11만 설치 | 기술 명세와 ADR의 요구 수집, 문서 구조, 독자 검토를 돕는다. | `npx skills add anthropics/skills --skill doc-coauthoring` | [목록과 설치 지표](https://www.skills.sh/anthropics/skills/doc-coauthoring) · [원본](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) |
| 후보 탐색 | Vercel Labs `find-skills` · 약 480만 설치 | 추가 스킬이 필요할 때 목록, 원본과 공개 사용 지표를 확인한다. | `npx skills add vercel-labs/skills --skill find-skills` | [목록과 설치 지표](https://www.skills.sh/vercel-labs/skills/find-skills) · [원본](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md) |

`unity-cli`는 공개 감사에서 원격 스크립트 실행과 에디터 코드 실행 경로가 지적돼 있다. 도입할 때 필요한 기능의 원본과 실행 범위를 확인한다. Unity Editor의 기존 Build Profiles 또는 프로젝트 빌드 스크립트로 같은 검증을 수행할 수 있다. [공개 감사 결과](https://www.skills.sh/unity-technologies/skills/unity-cli/security/agent-trust-hub)

## 작업별 기준 자료

| 작업 | 적용 기준과 공식 자료 |
| --- | --- |
| 일반 C++ 빌드 | 프로젝트가 선언한 컴파일러, 타깃, 프리셋과 테스트 경로를 사용한다. 구성, 빌드, 테스트의 결과를 각각 기록한다. [CMake Presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) · [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html) |
| Unreal 개발과 빌드 | Epic 코딩 표준과 프로젝트의 `.Build.cs`, `.Target.cs`, 모듈 경계를 적용한다. UBT의 컴파일과 UAT의 패키징을 검증 목적에 맞게 구분한다. [Epic C++ 표준](https://dev.epicgames.com/documentation/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine) · [Epic 빌드 파이프라인](https://dev.epicgames.com/documentation/unreal-engine/using-the-unreal-engine-build-pipeline) |
| Unity 2D·C# | [Unity 가이드](Unity.md)의 엔진 경계, [엔진 청사진](EngineBlueprint.md)의 빌드 프로필과 검증을 사용한다. [Unity 명령줄 빌드](https://docs.unity.com/en-us/engine/6000.3/manual/building-and-publishing/build-command-line) · [Microsoft C# 코딩 관례](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) |
| 게임 개발 | 코어 루프, 플랫폼, 조작과 검증 가능한 첫 플레이 범위를 먼저 정한다. [범용 아키텍처](Architecture.md) · [Unity Learn 게임 기획](https://learn.unity.com/pathway/game-development/unit/planning-a-game?version=6.3) |
| 외부 JSON과 저장 | 게임 정의의 스키마, 의미 검증, 플레이어 저장의 버전과 마이그레이션을 [데이터 규약](DataManagement.md)에 따라 구분한다. [JSON Schema Draft 2020-12 검증 명세](https://json-schema.org/draft/2020-12/json-schema-validation) · [Unity StreamingAssets](https://docs.unity3d.com/6000.0/Documentation/Manual/StreamingAssets.html) |

## 필요할 때 도입하는 방법

1. [작업 명세](templates/Task.md)에서 필요한 항목을 확인한다. 이미 사용할 수 있는 스킬이 있다면 같은 기능을 추가로 설치할 필요가 없다.
2. 후보의 제공자 원본 `SKILL.md`, 참조 파일, 라이선스와 필요한 도구를 확인한다. `npx`를 쓸 수 있는 환경에서는 아래처럼 검색과 설치 후보 확인을 따로 실행할 수 있다. 웹에서는 [Skills Directory](https://skills.sh/)에서 같은 후보를 검색한다.
3. 설치를 요청받으면 표의 명령으로 해당 스킬만 선택하고, 실제 사용하는 에이전트와 프로젝트 범위를 확인한다. 필요하면 `--agent`로 에이전트를 지정하거나 그 에이전트가 안내하는 설치 방식을 사용한다.
4. 에이전트의 스킬 목록에서 추가한 스킬을 확인한다. IDE·MCP·엔진 CLI가 필요한 경우 해당 도구 연결 및 빌드 성공 여부는 개별적으로 검증한다. [Skills CLI 명령 문서](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```sh
npx skills find unity build
npx skills add vercel-labs/skills --list
```
