# Generic(제네릭).

Swift에서 `Generic(제네릭)`은 타입에 유연하고 재사용 가능한 코드를 작성할 수 있게 하는 강력한 기능입니다.

`제네릭`을 사용하면 타입 매개변수를 시용하여 타입에 독립적인 방식으로 함수, 구조체, 클래스, 열거형 등을 정의할 수 있습니다.

## 주요 장점.

### 1. 타입 안전성(Type Safety)

제네릭을 사용하면 컴파일 타임에 타입을 결정하므로, 런타임 오류를 줄일 수 있습니다.

타입이 명확하기 때문에, 잘못된 타입 사용을 방지할 수 있습니다.

### 2. 재사용성(Reusability)

한 번의 구현으로 다양한 타입에 대응할 수 있으므로, 코드의 재사용성이 높아집니다.

### 3. 유연성(Flexibility)

제네릭은 다양한 타입에 유연하게 적용될 수 있어, 타입에 구애받지 않는 범용적인 코드를 작성할 수 있습니다.

## 예시 코드.

제네릭을 사용하는 기본적인 예는 다음과 같습니다.

```swift
// 제네릭 함수
func swapTwoValuse<T>(_ a: inout T, _ b: inout T) {
    let tmepA = a
    a = b
    b = tempA
}

// 제네릭 구조체
struct Stack<Element> {
    var items = [Element]()
    
    mutating func push(_ item: Elemet) {
        items.append(item)
    }
    
    mutating func pop() -> Element {
        return items.removeLast()
    }
}

// 제네릭을 사용한 확장
extension Stack {
    var topItem: Element? {
        return items.isEmpty ? nil : items[items.count - 1]
    }
}
```

위 코드에서 `swapTwoValues` 함수는 어떤 타입의 두 값을 바꿀 수 있는 제네릭 함수입니다.
`'<T>'`는 타입 매개변수이며, 이 함수는 `'T'` 타입에 대해 작동합니다.

`'Stack'` 구조체는 요소의 타입을 나타내는 `'Element'` 라는 제네릭 타입 매개변수를 사용합니다.
이를 통해 어떤 타입의 스택도 생성할 수 있으며, 해당 타입의 값만을 `push` 하거나 `pop` 할 수 있습니다.

또한, `Stack` 구조체에 `topItem` 계산 프로퍼티를 추가하는 확장은 `Element` 타입에 대해서도 작동합니다.
이는 `Stack` 인스턴스의 마지막 요소를 반환하거나, 스택이 비어있으면 `nil`을 반환합니다.

## 마무리.

`제네릭`은 Swift의 중요한 부분으로, 컬렉션 타입들(`Array`, `Dictionary`, `Set` 등)과 같은 표준 라이브러리의 많은 부분에서 사용됩니다.

이를 통해 개발자는 강력하고 타입에 안전한 코드를 쉽게 작성할 수 있습니다.