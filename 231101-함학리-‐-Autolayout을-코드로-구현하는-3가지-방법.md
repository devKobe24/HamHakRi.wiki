# Autolayout을 코드로 구현하는 방법 3가지 🤔

제약 조건을 코드로 작성하기 위한 방법은 총 3가지가 존재합니다.

`layout anchor`을 사용하거나, `NSLayoutConstraint` 클래스를 사용하거나 그리고 `Visual Format Language`를 사용하는 것 입니다.

> 참고
>
> 코드로 제약조건을 주기 위해서는 반드시
> `translatesAutoresizingMaskIntoConstraints`의 값을 `false`로 지정해주어야 합니다.

## 1️⃣ LayoutAnchor

`NSLayoutAnchor`를 시용하기 위해서는 제약을 주고 싶은 아이템의 `anchor` 프로퍼티에 접근해야 합니다.

예를 들어, view controller의 top과 bottom layout guides는 `topAnchor`, `bottomAnchor`과 `heightAnchor` 프로퍼티가 있습니다.

반면에 View는 `edge`, `center`, `size`, `baseline anchor`을 노출시킵니다.

```swift
// Get the superview's layout
let margins = view.layoutMarginsGuide

// Pin the leading edge of myView to the margin's leading edge
myView.leadingAnchor.constraint(equalTo: margins.leadingAnchor).isActive = true

// Pin the trailing edge of myView to the margin's trailing edge
myView.trailingAnchor.constraint(equalTo: margins.trailingAnchor).isActive = true

// Give myView a 1:2 aspect ratio
myView.heightAnchor.constraint(equalTo: myView.widthAnchor, multiplier: 2.0).isActive = true
```

<img src = "https://github.com/devKobe24/images/blob/main/%E1%84%85%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%8B%E1%85%A1%E1%84%8B%E1%85%AE%E1%86%BA%E1%84%8B%E1%85%A2%E1%86%BC%E1%84%8F%E1%85%A5.png?raw=true">

`Layout Anchor`는 제약 조건들을 생성하는 다양한 메소드들을 가지고, 각각의 메소드들은 결과에 영향을 주는 방정식의 요소들만 parameter로 전달됩니다.

```swift
myView.leadingAnchor.constraint(equalTo: margins.leadingAnchor).isActive = true
```

위 코드와 방정식을 대응하면 아래와 같습니다.

<img src = "https://github.com/devKobe24/images/blob/main/%E1%84%8F%E1%85%A9%E1%84%83%E1%85%B3%E1%84%87%E1%85%A1%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%89%E1%85%B5%E1%86%A8.png?raw=true">

또한, `Layout Anchor`는 추가적인 `type safety`를 제공하는데 이로 인해 잘못된 제약조건이 우연히 발생하는 것을 예방합니다.

예를 들어 `horizontalAnchor`는 오직 horizontal과 대응되며, `multiplier`는 size 제약조건을 위해서만 제공됩니다.

## 2️⃣ NSLayoutConstraint Class

제약 조건을 생성하기 위해서 `NSLayoutConstraint` 클래스의 `constraintWithItem:attribute:relatedBy:toItem:attribute:multiplier:constant:` 메소드를 사용할 수 있습니다.

이 메소드는 제약 방정식을 명시적으로 코드로 변환해 줍니다.

각 파라미터는 방정식과 대응됩니다.

`Layout Anchor`와는 다르게, 결과에 영향을 주지 않는 파라미터에도 값을 명시해야 합니다.

따라서 코드의 가독성이 떨어진다는 특징이 있습니다.

또 특정 제약조건의 중요한 특성들을 강조하지 않기 때문에 중요한 디테일을 놓칠 가능성이 있습니다.

따라서 `Layout Anchor API`를 사용하는 것을 추천합니다.

```swift
NSLayoutConstraint(item: myView,
                   attribute: .leading,
                   relatedBy: .equal,
                   toItem: view,
                   attribute: .leadingMargin,
                   multiplier: 1.0,
                   constant: 0.0).isActive = true

NSLayoutConstraint(item: myView,
                  attribute: .trailing,
                  relatedBy: .equal,
                  toItem: view,
                  attribute: .trailingMargin,
                  multiplier: 1.0,
                  constant: 0.0).isActive = true

NSLayoutConstraint(item: myView,
                  attribute: .height,
                  relatedBy: .equal,
                  toItem: myView,
                  attribute: .width,
                  multiplier: 2.0,
                  constant: 0.0).isActive = true
```

## 3️⃣ Visual Format Language

이 방법은 문자열과 ASCII-art을 사용하여 제약조건을 정의하는 방법입니다.

제약조건의 표현을 시각적인 묘사로 표현합니다.

다음은 `Visual Format Language`의 장점과 단점입니다.

- AutoLayout은 Visual Format Language를 이용하여 제약조건들을 콘솔에 출력합니다.
    - 이러한 이유로 디버깅 메시지가 제약조건을 생성하기 위한 코드와 매우 유사합니다.

- Visual Format Language는 여러 제약조건들을 한번에 생성하고 매우 컴팩트한 표현을 사용합니다.

- Visual Format Language는 오직 유요한 제약조건들로만 생성할 수 있게 합니다.

- 이 표현 방법은 완전성보다 좋은 시각화에 초점을 두기 때문에 Visual Format Language가 표현할 수 없는 제약조건들이 존재합니다.

- 컴파일러는 문자의 유효성을 검사하지 않기 때문에 오류는 런타임 테스팅에서만 발견됩니다.

Visual Format Language을 이용한 제약조건 생성 코드.

이 코드는 leading과 trailing 제약을 생성합니다.

Visual format language는 default spacing을 사용하면 슈퍼뷰의 margin에 0-point 제약을 생성하기 때문에 앞서 보았던 예시들과 동일한 제약조건을 생성합니다.

```swift
let views = ["myView" : myView]
let formatString = "|-[myView]-|"

let constraints = NSLayoutConstraint.constraint(withVisualFormat: formatString,
                                               options: .alignAllTop,
                                               metrics: nil,
                                               views: views)

NSLayoutConstraint.activate(constraints)
```

위 코드에서는 가로 세로 비율 제약조건을 생성할 수 없는데, Visual format language는 슈퍼 뷰를 제외한 뷰가 두 개 이상 존재해야 수직, 수평 제약 조건을 줄 수 있습니다.

이러한 이유로 `.alianAllTop`은 layout에 영향을 주지 않습니다.

Visual Format Language를 사용해서 제약조건을 생성하려면

1. view들로 이루어진 dictionary를 생성합니다.
    - 이 dictionary는 반드시 `[String:view object]` 형태로 구성되어야 합니다.
    - key 값은 view에 대한 format string을 식별합니다.

2. (Optional) metrics dictionary를 생성합니다.
    - 이 dictionary는 반드시 `[String: NSNumber]` 형태로 구성되어야 합니다.
    - key는 format string의 constant 값을 대표합니다.

3. item의 단일 행과 열을 배치함으로써 format string을 생성합니다.

4. `NSLayoutConstraint` 클래스의 `constraintWithVisualFormat:options:metrics:views` 메소드를 호출합니다.
    - 이 메소드는 모든 제약조건을 담고있는 배열을 반환합니다.

5. `NSLayoutConstraint` 클래스의 `activateConstraint:` 메소드를 호출해서 모든 제약조건은 활성화 합니다.