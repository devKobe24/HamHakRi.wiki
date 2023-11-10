# Protocol(프로토콜)

iOS 프로그래밍, 특히 Swift 언어에서 "프로토콜(Protocol)"은 중요한 개념입니다.

프로토콜은 특정 작업이나 기능을 수행하기 위해 필요한 메서드나 프로퍼티 또는 기타 요구사항들의 청사진을 정의합니다.

클래스, 구조체, 열거형은 이 프로토콜을 채택(Adopt)하여 이러한 요구사항들을 실제 구현(Implement)할 수 있습니다.

이는 일종의 계약과 같아서, 특정 프로토콜을 채택한 타입은 프로토콜이 요구하는 기능을 반드시 구현해야 합니다.

프로토콜은 Java의 인터페이스와 비슷한 개념이지만, Swift에서는 더욱 강력하며, 프로토콜 지향 프로그래밍(Protocol-Oriented Programming, POP)의 핵심을 이룹니다.

프로토콜은 다중 상속이 불가능한 Swift에서 타입에 대한 다중 상속과 유사한 효과를 내기 위해 사용됩니다.

예를 들어, 여러 프로토콜을 채택함으로써 하나의 타입이 여러 프로토콜에 정의된 요구사항을 모두 충족시킬 수 있습니다.

## 프로토콜의 주요 장점.

### 1. 재사용성.

공통의 프로토콜을 채택함으로써, 다양한 타입들이 동일한 기능을 재사용할 수 있습니다.

### 2. 유연성과 확장성.

새로운 기능을 기존 코드에 쉽게 추가할 수 있습니다. 프로토콜을 확장(Extension)하여 기본 구현을 제공함으로써, 모든 채택 타입에 대해 이 기능을 사용할 수 있게 합니다.

### 3. Decoupling

타입이 특정 프로토콜만을 알면 되므로, 구현에 대한 자세한 내용을 몰라도 타입을 사용할 수 있습니다.

이는 타입 간의 종속성을 줄이고, 유닛 테스트의 용이성을 높입니다.

---

프로토콜은 다믕과 같이 정의할 수 있습니다.

```swift
protocol SomeProtocol {
    var mustBeSettable: Int { get set }
    var doesNotNeedToBeSettable: Int. { get }
    
    func someMethod()
}
```

그리고 특정 타입이 이 프로토콜을 채택하려면 다음과 같이 작성합니다.

```swift
struct SomeStructure: SomeProtocol {
    var mustBeSettable: Int
    var doesNotNeedToBeSettable: Int
    
    func someMethod() {
        // 구현부
    }
}
```

이처럼 프로토콜은 Swift 타입 시스템에 높은 유연성과 강력한 추상화 능력을 제공합니다.