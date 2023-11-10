# 프로토콜 지향 프로그래밍(Protocol-Oriented Programming, POP)

Swift의 `프로토콜 지향 프로그래밍(Protocol-Oriented Programming, POP)`은 객체 지향 프로그래밍(OOP)에서 벗어나, 프로토콜을 중심으로 코드를 구성하는 패러다임입니다.

이 접근 방식은 Swift의 핵심 기능 중 하나로, 강력한 타입 안정성과 함께 유연성을 제공합니다.

## POP의 핵심 원리.

### 1. 프로토콜 중심 설계.

데이터와 기능을 정의하는 데 있어서 프로토콜을 중심으로 설계합니다.

이는 어떤 클래스나 구조체가 '무엇을 할 수 있는가'에 초점을 맞추는 것이 아니라, '무엇을 해야 하는가'에 대한 계약을 정의합니다.

### 2. 타입에 대한 추상화.

프로토콜은 특정 타입의 구체적인 구현을 숨기고, 대신에 프로토콜이 요구하는 기능만을 외부에 노출합니다.

이로 인해 코드의 다른 부분은 구체적인 타입이 아닌 프로토콜에 의존하게 됩니다.

### 3. 값 타입(Value Types)의 활용.

Swift에서는 구조체(Structs)와 열거형(Enums) 같은 값 타입을 클래스(Class)보다 선호합니다.

값 타입은 참조 카운팅 오버헤드가 없고, 스레드 안전성을 자연스럽게 제공합니다.

### 4. 프로토콜 확장(Protocol Extension).

프로토콜을 확장하여, 채택하는 모든 타입에 대한 기본 구현을 제공할 수 있습니다.

이를 통해 코드의 재사용성을 높이고, 'mixin' 유사한 패턴을 가능하게 합니다.

### 5. 조합 가능성(Composability).

여러 프로토콜을 조합하여, 필요한 기능을 더 유연하게 조립할 수 있습니다.

이는 다중 상속의 일부 이점을 제공하면서도, 상속의 복잡성을 피할 수 있습니다.

### 6. 유닛 테스팅의 용이성.

프로토콜을 사용하면 구체적인 구현을 몰라도 되므로, 유닛 테스트를 위한 모의 객체(Mock Objects)를 쉽게 만들 수 있습니다.

## 예시 코드와 설명.

예를 들어, 다음과 같이 프로토콜을 사용하여 계산 가능한 객체를 정의할 수 있습니다.

```swift
protocol Calculatable {
    func calculate() -> Int
}

struct Addition: Calculatable {
    var operands: (Int, Int)
    
    func calculate() -> Int {
        return operands.0 + operands.1
    }
}

struct Multiplication: Calculatable {
    var operands: (Int, Int)
    
    func calculate() -> Int {
        return operands.0 * operands.1
    }
}
```

위 코드에서 `Addition`과 `Multiplication` 구조체는 `Calculatable` 프로토콜을 채택합니다.

이렇게 함으로써, 계산 방식에 대한 구체적인 구현을 각각의 구조체 내부에 캡슐화하면서도, 외부에서는 단순히 `Calculatable` 프로토콜을 통해 계산을 요청할 수 있습니다.

## 마무리

POP는 Swift 타입 시스템을 최대한 활용하며, 유연하고 재사용 가능한 코드를 작성하도록 권장합니다.

이 패러다임은 애플이 Swift를 개발하면서 강조한 주요 개념 중 하나이며, iOS 앱 개발에 있어서 현대적이고 효율적인 접근 방식을 제공합니다.