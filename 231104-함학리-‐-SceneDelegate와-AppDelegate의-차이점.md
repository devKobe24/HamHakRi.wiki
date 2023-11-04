# SceneDelegate와 AppDelegate의 차이점 🙋‍♂️.

SceneDelegate와 AppDelegate의 차이점에 대하여 공부할 필요가 있다고 느껴서 이 글을 쓰게 되었습니다.

먼저 각각의 주요 개념들을 설명하고 이후에 차이점을 설명하도록 하겠습니다.

---

iOS Application의 생명주기 관리는 크게 `AppDelegate`와 `SceneDelegate` 두 부분으로 나뉩니다.

이 둘은 애플리케이션의 다른 측면들을 담당합니다.

`AppDelegate`는 애플리케이션 수준에서의 이벤트를 처리하고, `SceneDelegate`는 UI와 관련된 생명주기 및 세션 관리를 담당합니다.

이 구분은 iOS 13부터 도입되었습니다.

## AppDelegate

`AppDelegate`는 애플리케이션 전체의 생명주기를 관리합니다.

여기에는 애플리케이션의 시작과 종료, 백그라운드 상태 전환, 애플리케이션의 전역 상태 관리 등이 포함됩니다.

예를 들어, 앱이 시작할 때 초기 설정을 구성하거나, 애플리케이션이 백그라운드로 이동할 때 데이터를 저장하는 등의 작업을 합니다.

### 주요 AppDelegate의 메소드

- `application(_:didFinishLaunchingWithOptions:)` : 앱이 처음 시작될 때 호출됩니다.
- `applicationDidBecomeActive(_:)` : 앱이 활성 상태가 될 때 호출됩니다.
- `applicationWillResignActive(_:` : 앱이 비활성 상태로 전환될 때 호출됩니다.
- `applicationDidEnterBackground(_:)` : 앱이 백그라운드 상태에 들어갈 때 호출됩니다.
- `applicationWillEnterForeground(_:)` : 앱이 백그라운드에서 다시 포어그라운드 상태로 전환될 때 호출됩니다.
- `applicationWillTerminate(_:)` : 앱이 종료될 때 호출됩니다.

## SceneDelegate

`SceneDelegate`는 애플리케이션의 각 `Scene` 또는 UI 인스턴스의 생명주기를 관리합니다.

iOS 13 이전에는 `AppDelegate`가 이 일을 겸했습니다.

그러나, 멀티 태스킹 지원과 여러 화면을 동시에 지원하기 위해 `SceneDelegate`가 도입되었습니다.

여기서 `Scene`은 앱의 UI 인스턴스를 의미하며, 하나의 앱에서 여러 `Scene`을 동시에 운영할 수 있습니다.

### 주요 SceneDelegate 메소드

- `scene(_willConnectTo:option:)` : 씬이 생성될 때 호출됩니다.
- `sceneDidBecomeActive(_:)` : 씬이 활성 상태가 되었을 때 호출됩니다.
- `sceneWillResignActive(_:)` : 씬이 비활성 상태가 될 때 호출됩니다.
- `sceneDidEnterBackground(_:)` : 씬이 백그라운드 상태로 들어갈 때 호출됩니다.
- `sceneWillEnterForeground(_:)` : 씬이 백그라운드에서 포어그라운드 상태로 전환될 때 호출됩니다.
- `sceneDidDisconnect(_:)` : 씬이 해제될 때 호출됩니다.

## 차이점 정리.

- **범위 :** `AppDelegate`는 앱 전체에 영향을 미치는 이벤트를 처리하고, `SceneDelegate`는 개별 UI 인스턴스 또는 `Scene`에 국한된 이벤트를 처리합니다.
- **생명주기 :** `AppDelegate`는 앱이 실행되는 동안 한 번만 실행되는 생명주기 이벤트를 관리합니다. 반면, `SceneDelegate`는 각 `Scene`의 생성과 해제를 여러번 다루게 됩니다.
- **UI와의 상호작용 :** `SceneDelegate` 는 UI와 직접적으로 관련된 생명주기와 상태 변화를 담당합니다.

## 주의할 점.

- 모든 iOS 애플리케이션이 `SceneDelegate`를 사용하는 것은 아닙니다.
    - iOS 13 이전을 타겟으로 하거나 멀티 `Scene`을 지원하지 않는 애플리케이션은 여전히 `AppDelegate`만 사용할 수 있습니다.

- 최신 Swift 버전과 iOS 버전에서는 새로운 SwiftUI 앱 라이프사이클을 사용하여 `AppDelegate`와 `SceneDelegate` 없이도 앱을 구성할 수 있습니다.
    - 이는 `@main` 구조체 내에서 `App` 프로토콜을 채택하여 앱의 생명주기를 관리합니다.

## 마무리.

iOS 개발자로서 이러한 차이점을 이해하는 것은 앱의 생명주기와 상태 관리에 있어서 중요하며, 멀티태스킹과 같은 고급 기능을 구현할 때 기초가 됩니다.