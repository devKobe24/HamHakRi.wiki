# 절대값(absolute value) `abs` 함수.

Swift 프로그래밍 언어에서 `abs` 함수는 절대값(absolute value)을 반환합니다.

즉, 어떤 숫자가 주어지든 그 숫자의 양의 값으로 변환합니다.

음수가 주어지면 부호를 양수로 바꿔주고, 양수가 주어지면 그대로 양수를 반환합니다.

예를 들어 다음과 같습니다.

```swift
let negative = -10
let positive = 10

print(abs(negative)) // 10을 출력
print(abs(positive)) // 10을 출력
```