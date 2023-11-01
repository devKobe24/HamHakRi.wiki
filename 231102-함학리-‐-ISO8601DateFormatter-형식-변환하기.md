# ISO8601DateFormatter 형식 변환하기 🙋‍♂️

Github API를 사용하던 중 날짜 데이터가 `2023-10-31T19:20:48Z` 이와 같이 나왔습니다.

처음 보는 형식이여서 무척 당황했지만🤔

`DateFormatter`로 Format 하면 되겠다는 생각에 일단 이 형식이 어떤 형식인지 찾아 보니 `ISO860Date` 형식이였습니다.

그래서 Swift에서 제공해주는 `ISO860DateFomatter`를 활용하여 다음과 같이 format에 성공하였습니다 ✌️

```swift
import Foundation


func test() {
    let dateFormatter = DateFormatter()
    dateFormatter.dateFormat = "yyyy-MM-dd HH:mm:ss"
    
    var date = "2023-10-31T19:20:48Z"
    guard let isoDate = ISO8601DateFormatter().date(from: date) else { return }
    
    let dateString = dateFormatter.string(from: isoDate)
    print(dateString)
}


test()
// Prints
// 2023-11-01 04:20:48
```