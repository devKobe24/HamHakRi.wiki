# Swift Standard Libary(3) - Set

세트는 고유한 값을 담는 컨테이너입니다.

물건을 넣을 수는 있지만 이미 넣은 물건은 거부하는 가방이라고 상상해보세요.

```swift
var bag: Set<String> = ["Candy", "Juice", "Gummy"]
bag.insert("Candy")
print(bag) // prints ["Candy", "Juice", "Gummy"]
```

집합은 고유성을 강제하기 때문에 값 모음에서 중복 요소를 찾는 등 다양하고 흥미로운 애플리케이션에 적합합니다.

```swift
let values: [String] = [...]
var bag: Set<String> = []
for value in values {
    if bag.contains(value) {
        // bag already has it, therefore it is a duplicate
    }
    bag.insert(value)
}

```

배열이나 딕셔너리 만큼 세트(집합)을 많이 사용하진 않겠지만, 여전히 도구 모음에 넣어두어야 할 중요한 데이터 구조로 충분히 일반적입니다.

하지만 한 가지 주의할 점이 있습니다.

딕셔너리와 마찬가지로 집합의 값에는 순서에 대한 개념이 없습니다.

집합을 사용하여 데이터를 집계할 때는 이 점을 염두에 두어야 합니다.