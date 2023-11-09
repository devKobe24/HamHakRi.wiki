# 이진 탐색(Binary Search)란?

탐색할 자료를 **반으로 나누어**, 해당 데이터가 있을 곳을 탐색합니다.

이진 탐색은 탐색할 자료가 **정렬되어 있을 때만** 사용이 가능합니다.

## 이진 탐색의 예시와 설명.

```swift
[1,3,9,13,20,23,29,35]
```

예를 들어 위와 같이 오름차순으로 정렬된 배열이 있을때, **35**란 데이터를 **이진 탐색**으로 찾는다고 해봅시다.

그러면 가장 먼저 해야할 일은 **탐색할 자료를 가운데(mid)를 기준으로 반으로 나누는 것**입니다.

```swift
[1,3,9,13] == "left" / [20] == "mid" / [23,29,35] == "right"
```

배열의 갯수가 홀수, 짝수인 것과 관계 없이, **(배열의 갯수 / 2)** 한 값이 **mid의 index**가 됩니다.

그럼 이제 탐색할 데이터인 **35와 mid인 20을 비교합니다.**

**mid인 20보다 35가 더 크므로** `right`에 나눠진 데이터를 기준으로 **mid를 찾습니다.**
- 즉, 탐색할 자료를 가운데(mid)를 기준으로 반으로 나누는 것입니다.

만약 **mid 보다 35가 더 작을 경우에는** `left`에 나눠진 데이터를 기준으로 위 과정을 반복합니다.

**그렇다면 mid가 35일 경우엔?** 이땐 원하는 값을 찾은것이니 **true를 리턴하면 됩니다.**

```swift
[1,3,9,13][20]/ [23] == "left" / [29] == "mid" / [35] == "right"
```

위와 같이 **가운데를 mid로 정하고 `left`, `right`로 나눈 뒤, `mid`와 `35`를 비교합니다.**

이때 **mid 보다 35가 더 크기 때문에 `right`에 나눠진 데이터로 작업을 반복합니다.**

그러나, 오른쪽에 **데이터가 1개만 남았으니,** 이땐 **나누는 작업을 더이상 반복하지 않고, 남은 데이터와 탐색하려는 데이터 `35`를 비교해서, 같으면 true, 다르면 false를 리턴하면 됩니다.**

## 코드로 구현.

```swift
// 재귀 함수로 이진 탐색 구현하기
func binarySearchWithRecursion(_ array: [Int], num: Int) -> Bool {
    if array.count == 1 {
        return array[0] == num ? true : false
    }
    
    let mid = array.count / 2
    
    if array[mid] == num { return true }
    
    let range = array[mid] > num ? (0...<mid) : ((mid + 1)..<array.count)
    
    return binarySearch(Array(array[range]), num: num)
}

// 반복문으로 구현하기
func binarySearchWithForState(_ array: [Int], num: Int) -> Bool {
    var start = 0
    var end = (array.count - 1)
    
    while start <= end {
        let mid = (start + end) / 2
        
        if array[mid] == num { return true }
        
        if array[mid] > num {
            end = mid - 1
        } else {
            start = mid + 1
        }
    }
    return false
}
```