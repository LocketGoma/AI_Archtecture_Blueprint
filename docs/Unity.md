# Unity 2D/C# 설계 가이드

Unity 2D 싱글플레이 기능의 씬과 컴포넌트, 파일 읽기와 검증 범위를 정한다. 최초 설정은 [엔진 청사진](EngineBlueprint.md), 플랫폼 추가와 승인은 [크로스플랫폼 가이드](CrossPlatform.md), 공통 상태 소유권과 의존성 방향은 [게임 아키텍처](Architecture.md)를 따른다.

## 씬과 컴포넌트

- 씬은 직교 카메라, 스프라이트와 UI, 입력 및 기능의 진입점을 배치한다. 진입점이 씬 참조와 세션을 연결하고, 씬을 벗어날 때 씬의 구독과 참조를 정리한다. 씬 전환을 넘어 필요한 진행은 세션이 소유한다.
- `MonoBehaviour`는 필요한 참조를 Inspector에서 받고 Unity 콜백을 일반 C# 규칙에 연결한다. 로컬 참조 확인은 `Awake`, 활성화에 묶인 구독과 해제는 `OnEnable`과 `OnDisable`을 사용한다. 여러 객체의 초기화 순서가 중요하면 진입점에서 순서를 명시한다.
- Prefab은 반복 배치하는 GameObject 계층과 컴포넌트, 스프라이트·Animator·Collider2D 등 Unity 참조와 설정을 가진다. 씬별 연결은 씬에서 하고, 플레이 중 달라지는 상태는 해당 객체나 세션에 둔다. [Unity Prefabs](https://docs.unity3d.com/6000.4/Documentation/Manual/Prefabs.html)
- ScriptableObject 에셋에는 정의 ID와 스프라이트 같은 Unity 참조의 매핑이나 JSON에서 재생성하는 편집용 뷰를 둘 수 있다. 게임플레이 값은 JSON에서만 편집한다. [Unity ScriptableObject](https://docs.unity3d.com/6000.4/Documentation/Manual/class-ScriptableObject.html)

## 외부 정의와 플레이어 저장

- 사람이 편집하는 게임 정의의 원본은 UTF-8 JSON이다. `Assets/StreamingAssets/GameData/`의 정의를 빌드에 포함하고, 진입점에서 읽기와 검증이 끝난 C# 데이터로 세션을 시작한다. 스키마와 오류 처리 기준은 [외부 데이터 관리](DataManagement.md)를 따른다.
- 배포 정의는 `Application.streamingAssetsPath`에서 읽기 전용으로 다룬다. Android에서는 경로가 URL이므로 `UnityWebRequest`로 읽는다. iOS처럼 파일 경로를 반환하는 대상에서는 해당 경로에 파일 API를 사용한다. 플레이어 저장은 별도로 `Application.persistentDataPath` 아래에 기록한다. [Unity StreamingAssets](https://docs.unity3d.com/6000.4/Documentation/Manual/StreamingAssets.html) · [Unity persistentDataPath](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Application-persistentDataPath.html)

## 엔진 기능 연결

| 기능 | 연결 기준 |
| --- | --- |
| 화면 표현 | `SpriteRenderer`로 스프라이트를 배치한다. Pixels Per Unit과 Sorting Layer를 맞추고, 타일 기반 배치가 필요한 경우 Unity Tilemap을 사용한다. |
| 입력 | Input System을 쓰는 경우 바인딩을 입력 액션에 두고, 콜백에서 액션을 기능의 명령으로 바꾼다. 조작 모드가 바뀌면 게임플레이와 UI Action Map의 활성 상태를 명시한다. [Unity PlayerInput](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/manual/PlayerInput.html) |
| 애니메이션 | Animator Controller가 클립과 전환을 관리한다. 게임 규칙의 결과를 Animator 파라미터로 넘겨 표현한다. 예를 들어 열린 문 상태를 복원하면 첫 프레임부터 열린 모양을 표시한다. [Unity Animator Controller](https://docs.unity3d.com/6000.4/Documentation/Manual/class-AnimatorController.html) |
| 물리 | `Collider2D`와 필요한 `Rigidbody2D`를 사용하고 충돌 레이어를 정한다. 힘을 주는 처리는 `FixedUpdate`에 두고, `OnCollisionEnter2D`나 `OnTriggerEnter2D`에서 기능에 필요한 접촉을 전달한다. [Unity Rigidbody 2D](https://docs.unity3d.com/6000.4/Documentation/Manual/2d-physics/rigidbody/rigidbody-2d-landing.html) · [Unity FixedUpdate](https://docs.unity3d.com/6000.4/Documentation/ScriptReference/MonoBehaviour.FixedUpdate.html) |
| 직렬화 | 씬과 Prefab의 엔진 참조 및 표현 설정은 Unity가 지원하는 형식의 필드에 둔다. 외부 공개가 필요 없는 필드에는 `[SerializeField]`를 쓴다. 일반 C# 클래스의 값은 기본적으로 인라인 직렬화되고, 다형성이나 공유 참조가 필요한 필드에서만 `[SerializeReference]`를 검토한다. 플레이 저장에는 식별자와 값을 담은 별도 데이터 형식을 사용한다. [Unity 직렬화 규칙](https://docs.unity3d.com/6000.4/Documentation/Manual/script-serialization-rules.html) |

## 검증과 의존성

Git에 `Assets/`, `Packages/`, `ProjectSettings/`와 에셋의 `.meta`를 함께 기록한다. `Library/`, `Temp/`, `Logs/`, `UserSettings/`, 생성된 IDE 파일과 로컬 빌드는 제외한다. 에셋을 옮길 때 GUID를 유지하려면 Unity에서 옮기거나 `.meta`를 함께 이동한다.

- Unity Test Framework를 사용할 때는 규칙과 JSON 검증을 Edit Mode에서 확인하고, 씬 진입·Prefab 참조·입력 및 2D 물리 연결을 Play Mode에서 확인한다. 대상 플랫폼 빌드에서는 정의 읽기와 플레이어 저장 경로를 확인한다. [Unity Edit Mode와 Play Mode 테스트](https://docs.unity3d.com/Packages/com.unity.test-framework@1.4/manual/edit-mode-vs-play-mode-tests.html)
- 패키지는 현재 기능에 필요한 것만 추가한다. 에디터 및 첫 배포 대상 호환성과 전이 의존성을 확인하고, 직접 의존성은 `Packages/manifest.json`, 해석 결과는 `Packages/packages-lock.json`으로 공유한다. [Unity 프로젝트 manifest](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-manifestPrj.html) · [Unity 패키지 잠금 파일](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-conflicts-auto.html)
- `.asmdef`는 독립 검증이나 컴파일 의존성 제한이 필요한 경계에 둔다. 순수 C# 어셈블리는 실제 코드가 생길 때 `No Engine References`를 적용하고, Unity 연결 및 테스트 어셈블리에서 필요한 참조를 선언한다. 어셈블리가 늘면 참조와 테스트 설정도 늘어나므로 첫 기능에서는 필요한 경계부터 적용한다. [Unity Assembly Definition 설정](https://docs.unity3d.com/6000.4/Documentation/Manual/class-AssemblyDefinitionImporter.html)
