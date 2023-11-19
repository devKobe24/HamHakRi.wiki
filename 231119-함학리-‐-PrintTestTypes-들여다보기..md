# print("Hello world!") (1)

우리가 프로그래밍을 시작하면 제일 먼저 만나는 친구가 바로 **`print("Hello world!")`** 

나는 이 **`print("Hello world!")`** 가 어떻게 동작하는지 너무 궁금해져서 내부를 들여다보기로 했다.

(너는 나에게 인사를 건냈지만 나는 너의 속을 봐야겠어 😆)

<img src = "https://github.com/devKobe24/images/blob/main/%5Bstdlib:test:Print%5D.png?raw=true">

그래서 들여다 본 **`stdlib/test/Print.swift`** 내부의 모습.

일단 테스트 파일이다 보니 '**`Print`** 를 테스트 한 것이겠구나.' 하곤 생각했다.

그렇다면 '저 위에 **`import`** 된 라이브러리를 더 들여다 봐야겠다' 라고 생각하고 더 들어가 봤다.

가장 먼저 들어가 본 곳은 **`PrintTestTypes`** 였다.

<img src = "https://github.com/devKobe24/images/blob/main/%5Btest:stdlib:inputs:PrintTestTypes.swift%5D.png?raw=true">

가장 첫 줄 부터 천천히 읽어 내려가봤다.

가장 첫 줄의 코드는 

```swift
public protocol ProtocolUnrelatedToPrinting {}
```

일단 빈 `public protocol`을 만들어 놓았다.

가장 먼저 떠오른 생각은 **'왜?'** 였다.

그래서 **프로토콜(protocol)** 에 대해서 다시금 생각해 보며 책을 뒤져봤다.

[스위프트 프로그래밍: Swift 5](https://product.kyobobook.co.kr/detail/S000001810190)에서 **'프로토콜이란?'** 항목을 다시 살펴보니 이렇게 써 있었다.

> **프로토콜(Protocol)** 은 **특정 역할을 하기 위한 메서드, 프로터피, 기타 요구사항 등의 청사진** 을 정의한다.
> 구조체, 클래스, 열거형은 프로토콜을 채택(Adopted)해서 특정 기능을 실행하기 위한 프로토콜의 요구 사항을 실제로 구현할 수 있다.
> 어떤 프로토콜의 요구사항을 모두 따르는 타입은 '해당 프로토콜을 준수한다(Conform)'고 표현한다.
> 타입에서 프로토콜의 요구사항을 충족시키려면 프로토콜이 제시하는 청사진의 기능을 모두 구현해야 한다.
> 즉, **프로토콜은 정의를 하고 제시를 할 뿐이지 스스로 기능을 구현하지는 않는다.**

그렇다면 '**왜 빈 프로토콜을 정의했을까?**' 라는 의문점이 생겨 빈 프로토콜을 정의하는 이유에 대해 찾아보기로 했다.

내가 공부해 본 결과 빈 프로토콜(empty protocol)을 정의하는 이유는 다음과 같았다.

## 빈 프로토콜(Empty protocol)을 정의하는 이유.

주로 타입의 의미나 용도를 명시하거나 특정한 타입 제약을 적용하기 위함이다.

빈 프로토콜(empty protocol)은 메서드나 프로퍼티를 정의하지 않고, 단순히 특정 타입이 특정한 "마커"나 "태그"를 가지고 있음을 나타낸다.

이러한 접근 방식은 Swift의 타입 시스템을 활용하여 코드의 의도를 더 명확히 표현할 수 있게 해준다.

### 빈 프로토콜의 사용 예시.

#### 1. 타입 분류.

특정한 목적이나 범주에 속하는 타입을 분류하기 위해 사용할 수 있다.
예를 들어, **'Serializable'** 이라는 빈 프로토콜을 정의하여 직렬화가 가능한 객체들을 표시할 수 있다.

#### 2. 프로토콜 확장.

빈 프로토콜을 정의한 후, 프로토콜 확장을 사용하여 이 프로토콜을 준수하는 모든 타입에 대해 추가적인 기능이나 구현을 제공할 수 있다.
이는 **프로토콜 지향 프로그래밍**의 중요한 부분이다.

#### 3. 타입 제약 조건.

제네릭 프로그래밍에서 빈 프로토콜은 특정 타입에 대한 제약 조건으로 사용될 수 있다.
예를 들어, 특정 함수가 **'MyProtocol'** 을 준수하는 타입에만 작동하도록 할 수 있다.

#### 4. 의미적 표시.

코드에서 특정 타입이 특별한 의미를 가짐을 표시하고 싶을 때 사용할 수 있다.
예를들어, **'UserAction'** 이라는 빈 프로토콜은 사용자의 액션과 관련된 타입임을 나타낼 수 있습니다.

#### 5. 컴파일러 체크 강화.

빈 프로토콜을 사용하여 특정 타입들이 특정한 조건을 만족해야 한다는 것을 강제할 수 있으며, 이는 컴파일 타임에 검증됩니다.

### 예제 코드.

```swift
protocol Printable { }

extension printable {
    func printDescription() {
        print("I am printable")
    }
}

struct MyData: Printable { }

let data: MyData()
data.printDescription() // 출력: "I am printable"
```

이 예제에서, **'Printable'** 은 빈 프로토콜로서, **'printDescription'** 함수를 통해 확장되었습니다.

**'MyData'** 구조체는 이 프로토콜을 준수함으로써 해당 함수에 접근할 수 있게 되었습니다.

### 빈 프로토콜 마무리.

결론적으로, 빈 프로토콜은 Swift의 강력한 타입 시스템을 활용하여 프로그램의 의도를 명확하게 표현하고, 코드의 유연성과 안정성을 증가시키는 데 사용됩니다.

그렇다면 여기에서도 내가 공부한 이유와 같은 의미로 빈 프로토콜을 만든것인지 검증할 필요가 있었다.

**왜냐하면 내가 공부한 것이 틀릴 수도 있기 때문이다.**

**그래서 이 빈 프로토콜이 왜 정의 되었는지 알기위해 따라가 보았다.**

```swift
public struct StructPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    self.x = x
  }

  public var description: String {
    return "►\(x)◀︎"
  }
}
```

- line 3 ~ 15

```swift
public struct LargeStructPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let a: Int
  let b: Int
  let c: Int
  let d: Int

  public init(_ a: Int, _ b: Int, _ c: Int, _ d: Int) {
    self.a = a
    self.b = b
    self.c = c
    self.d = d
  }

  public var description: String {
    return "<\(a) \(b) \(c) \(d)>"
  }
}
```

- line 17 ~ 35

```swift
public struct StructVeryPrintable : CustomStringConvertible,
  CustomDebugStringConvertible, ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    self.x = x
  }

  public var description: String {
    return "<description: \(x)>"
  }

  public var debugDescription: String {
    return "<debugDescription: \(x)>"
  }
}
```

- line 49 ~ 65

```swift
public class ClassPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    self.x = x
  }

  public var description: String {
    return "►\(x)◀︎"
  }
}
```

- line 92 ~ 104

```swift
public class ClassVeryPrintable : CustomStringConvertible,
  CustomDebugStringConvertible, ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    self.x = x
  }

  public var description: String {
    return "<description: \(x)>"
  }

  public var debugDescription: String {
    return "<debugDescription: \(x)>"
  }
}
```

- line 106 ~ 122

총 5개의 코드 조각이 나왔다.

위에서 공부했듯이 이 프로토콜은

주로 타입의 의미나 용도를 명시하거나 특정한 타입 제약을 적용하기 위함이었던 것 같았다.

네이밍에서 알 수 있다시피 **'ProtocolUnrelatedToPrinting'** 은 **print** 와는 관련이 없는 프로토콜로 나는 해석했다.

아마도 이 파일은 테스트 파일이다보니 저 프로토콜의 기능은 **print** 와 관련된 기능이 아닌, 다른 종류의 기능을 정의하는 것으로 해석했다.

즉, 이 프로토콜이 특정 도메인이나 기능에 제한되지 않고 다양한 영역에서 사용될 수 있음을 의미함을 나타내는 것으로 해석했다.

그 다음으로 나의 눈을 빤짝이게 만든 것은 바로 **"CustomStringConvertible"** 👀 프로토콜이였다.

자주 봤던 친구여서 매우 반가웠다.

그래서 이 친구의 속을 들여다 보기로 했다.

✅ 2편에서 계속 됩니다 !!

---

# print("Hello world!") (1)

The first friend we meet when we start programming is **`print("Hello world!")`**

I became so curious about how this **`print("Hello world!")`** works that I decided to take a look inside.

(You greeted me, but I need to see inside you 😆)

<img src = "https://github.com/devKobe24/images/blob/main/%5Bstdlib:test:Print%5D.png?raw=true">

So, I took a look inside **`stdlib/test/Print.swift`**.

Since it's a test file, I thought, 'It must be testing **`Print`**.'

Then, I thought I should look into the libraries imported at the top.

The first place I visited was **`PrintTestTypes`**.

<img src = "https://github.com/devKobe24/images/blob/main/%5Btest:stdlib:inputs:PrintTestTypes.swift%5D.png?raw=true">

I started reading from the very first line.

The first line of code was:

```swift
public protocol ProtocolUnrelatedToPrinting {}
```

Firstly, an empty `public protocol` was created.

The first thought that came to my mind was **'Why?'**

So, I revisited what a **protocol** is by looking through a book.

In [Swift Programming: Swift 5](https://product.kyobobook.co.kr/detail/S000001810190), under the section **'What is a Protocol?'**, it was written:

> A **Protocol** defines the **blueprint of methods, properties, and other requirements for a specific role**.
> Structures, classes, and enumerations can adopt a protocol to implement the requirements of a protocol for specific functionalities.
> A type that satisfies all the requirements of a protocol is said to 'conform to the protocol.'
> To meet the protocol's requirements in a type, all the functionalities presented in the protocol's blueprint must be implemented.
> That is, **a protocol defines and presents, but does not implement functionalities by itself.**

Then, I wondered, **'Why define an empty protocol?'** and decided to research the reasons behind defining an empty protocol (empty protocol).

Based on my research, the reasons for defining an empty protocol (empty protocol) are as follows:

## Reasons for Defining an Empty Protocol (Empty protocol).

Primarily to specify the meaning or purpose of a type or to apply certain type constraints.

An empty protocol (empty protocol) does not define methods or properties but simply indicates that a certain type possesses a specific "marker" or "tag."

This approach helps to express the intent of the code more clearly by utilizing Swift's type system.

### Examples of Using an Empty Protocol.

#### 1. Type Classification.

It can be used to classify types that belong to a specific purpose or category.
For example, a **'Serializable'** empty protocol could be defined to mark objects that are serializable.

#### 2. Protocol Extension.

After defining an empty protocol, protocol extensions can be used to provide additional functionalities or implementations for all types that conform to this protocol.
This is an important part of **protocol-oriented programming.**

#### 3. Type Constraint.

In generic programming, an empty protocol can be used as a constraint for certain types.
For instance, a specific function can be designed to work only with types that conform to **'MyProtocol'.**

#### 4. Semantic Marking.

It can be used when you want to indicate that a specific type has a special meaning in the code.
For example, an empty protocol named **'UserAction'** could signify a type related to user actions.

#### 5. Enhancing Compiler Checks.

An empty protocol can be used to enforce that certain types must meet specific conditions, which are verified at compile time.

### Example Code.

```swift
protocol Printable { }

extension Printable {
    func printDescription() {
        print("I am printable")
    }
}

struct MyData: Printable { }

let data = MyData()
data.printDescription() // Output: "I am printable"
```

In this example, **'Printable'** is an empty protocol that is extended through the **'printDescription'** function.

The **'MyData'** structure can access this function by conforming to this protocol.

### Wrapping up Empty Protocol.

In conclusion, an empty protocol is used in Swift to clearly express the intent of a program and to increase the flexibility and stability of the code.

Then, I needed to verify why this empty protocol was defined here, as it might be for the same reasons I studied.

**Because what I learned could be wrong.**

**So, to find out why this empty protocol was defined, I followed it.**

```swift
public struct StructPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
   

 this.x = x
  }

  public var description: String {
    return "►\(x)◀︎"
  }
}
```

- line 3 ~ 15

```swift
public struct LargeStructPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let a: Int
  let b: Int
  let c: Int
  let d: Int

  public init(_ a: Int, _ b: Int, _ c: Int, _ d: Int) {
    this.a = a
    this.b = b
    this.c = c
    this.d = d
  }

  public var description: String {
    return "<\(a) \(b) \(c) \(d)>"
  }
}
```

- line 17 ~ 35

```swift
public struct StructVeryPrintable : CustomStringConvertible,
  CustomDebugStringConvertible, ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    this.x = x
  }

  public var description: String {
    return "<description: \(x)>"
  }

  public var debugDescription: String {
    return "<debugDescription: \(x)>"
  }
}
```

- line 49 ~ 65

```swift
public class ClassPrintable : CustomStringConvertible,
  ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    this.x = x
  }

  public var description: String {
    return "►\(x)◀︎"
  }
}
```

- line 92 ~ 104

```swift
public class ClassVeryPrintable : CustomStringConvertible,
  CustomDebugStringConvertible, ProtocolUnrelatedToPrinting {

  let x: Int

  public init(_ x: Int) {
    this.x = x
  }

  public var description: String {
    return "<description: \(x)>"
  }

  public var debugDescription: String {
    return "<debugDescription: \(x)>"
  }
}
```

- line 106 ~ 122

Five code snippets came out.

As I studied, this protocol is mainly for specifying the meaning or purpose of a type or for applying certain type constraints.

As the name suggests, **'ProtocolUnrelatedToPrinting'** is a protocol unrelated to **print**, as I interpreted it.

Perhaps because this file is a test file, the function of this protocol is defined for functionalities other than those related to **print**.

In other words, it signifies that this protocol is not limited to a specific domain or function but can be used in various areas.

Next, what caught my eye was the **"CustomStringConvertible"** 👀 protocol.

It was a familiar friend, so I was very pleased to see it.

So, I decided to take a look inside this friend.

✅ To be continued in part 2 !!