# Cocoa Core Competencies(코코아 핵심 역량)

## Cocoa(Touch)

Cocoa와 Cocoa Touch는 각각 OS X와 iOS용 애플리케이션 개발 환경입니다.

Cocoa와 Cocoa Touch에는 모두 Objective-C 런타임과 두 가지 핵심 프레임워크가 포함되어 있습니다.

- Foundation 및 AppKit 프레임워크를 포함하는 `Cocoa`는 OS X에서 실행되는 애플리케이션을 개발하는 데 사용됩니다.
- Foundation 및 UIKit 프레임워크가 포함된 `Cocoa Touch`는 iOS에서 실행되는 애플리케이션을 개발하는 데 사용됩니다.

> **NOTE**
> 
> **"Cocoa"** 라는 용어는 Objective-C 런타임을 기반으로 하고 루트 클래스인 `NSObject`에서 상속되는 모든 클래스나 객체를 일반적으로 지칭하는 데 사용되었습니다.
> 
> **"Cocoa"** 또는 **"Cocoa Touch"** 라는 용어는 각 플랫폼의 프로그래밍 인터페이스를 사용하여 애플리케이션 개발을 언급할때도 사용됩니다.

## The Frameworks

`Foundation` 프레임워크는 기본 객체 동작을 정의하는 루트 클래스인 `NSObject`를 구현합니다.

기본 유형(예: 문자열 및 숫자)과 컬렉션(예: 배열 및 딕셔너리)을 나타내는 클래스를 구현합니다.

`Foundation`은 또한 국제화, 객체 지속성, 파일 관리 및 XML 처리를 위한 기능을 제공합니다.

해당 클래스를 사용하여 ports, threads, locks and processes와 같은 기본 시스템 엔터티 및 서비스에 액세스할 수 있습니다.

`Foundation`은 절차적(ANSI C) 인터페이스를 게시하는 `Core Foundation` 프레임워크를 기반으로 합니다.

애플리케이션의 사용자 인터페이스를 개발하기 위해 `AppKit` 및 `UIKit` 프레임워크를 사용합니다.

이 두 프레임워크는 목적상 동일하지만 플랫폼에 따라 다릅니다.

여기에는 이벤트 처리, 그리기, 텍스트 처리, 타이포그래피 및 애플리케이션 간 데이터 전송을 위한 클래스가 포함됩니다.

또한 태이블 뷰, 슬라이더, 버튼, 텍스트 필드 및 얼럿 다이얼로그와 같은 사용자 인터페이스 요소도 포함됩니다.

## The Language

`Objective-C`는 `Cocoa` 및 `Cocoa Touch` 애플리케이션 개발을 위한 기본 언어입니다.

그러나 `Cocoa` 및 `Cocoa Touch` 애플리케이션용 프로젝트에는 `C` 및 `ANSI C` 코드가 포함될 수 있습니다.

또한 `PyObjC` 및 `RubyCocoa` 와 같이 `Objective-C` 런타임에 연결되는 스크립트 언어를 사용하여 `Cocoa` 애플리케이션을 개발할 수 있습니다.