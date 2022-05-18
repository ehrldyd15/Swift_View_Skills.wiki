# UIView & UIWindow

![스크린샷 2022-05-18 오전 11 26 47](https://user-images.githubusercontent.com/46097621/168944583-e0f3c12c-e242-4b9a-ad19-4421bc996b98.png)

그림을 살펴보면 window위에 view가 올라가있다.

<img width="956" alt="스크린샷 2022-05-18 오후 12 27 31" src="https://user-images.githubusercontent.com/46097621/168951235-82cff2ba-404a-43ac-b13e-c38a1c7157dd.png">

Single View Application으로 프로젝트를 만들면 메인 스토리보드에 ViewController가 하나 생긴다.

<img width="1075" alt="스크린샷 2022-05-18 오후 12 29 17" src="https://user-images.githubusercontent.com/46097621/168951385-eb09c99a-36de-4786-be82-ddc2384992a0.png">

UIWindow위에 UIView가 있다.

여기서 UIWindow가 UIView의 부모라고 볼 수 있지만 그렇지 않다.

<img width="944" alt="스크린샷 2022-05-18 오후 12 30 40" src="https://user-images.githubusercontent.com/46097621/168951523-83c576b8-e168-4792-ae02-1ed5cf6df7fb.png">

반대로 UIView가 UIWindow의 부모이다.

## UIWindow

UIWindow는 사용자 인터페이스에 배경(backdrop)을 제공하고, 중요한 이벤트 처리 행동(behaviors)을 제공하는 객체다.

Windows는 자신의 시각적 모습(visual appearance)을 가지고 있지 않지만, 앱 View의 프레젠테이션에 중요하다.

스크린에 나타나는 모든 View는 Window로 묶여 있으며, 각 Window는 앱의 다른 View와 독립적이다. 

앱에서 받은 이벤트는 처음에는 해당 View개체로 라우팅되고, 해당 이벤트는 해당 View로 전달된다. 

Windows는 Viewcontroller를 사용하여 방향 변경을 구현하고, 앱 작동의 기본요소인 다른 많은 작업을 수행한다. 

Windows는 앱의 기본요소이지만, 코드에서 최소한의 방식으로 상호작용한다.

UIKit는 대부분의 Window관련 상호작용을 처리하며, 필요한 경우 다른객체를 사용하여 많은 앱의 행동(behaviors)을 구현한다.

### 앱은 다음 2가지를 수행한다.

1. 앱의 콘텐츠를 표시할 기본 window를 제공

2. (필요한 경우) 추가 콘텐츠를 표기하기 위해 추가 View를 만들어야 한다.

Xcode가 대신 앱의 기본 Window를 제공한다. 

새로운 iOS프로젝트는 스토리보드를 사용하여 앱의 View들을 정의한다.

스토리보드는 Xcode템플릿이 자동으로 제공하는 app delegate객체에 window속성이 있어야 한다. 

<img width="1006" alt="스크린샷 2022-05-18 오후 12 40 37" src="https://user-images.githubusercontent.com/46097621/168952552-5fdb7727-2168-42d1-b026-6157743c7411.png">

따라서 사용자가 별도의 작업을 하지 않아도 새로운 프로젝트에는 메인 Window가 존재한다.

대부분의 앱은 기기의 기본화면에 앱의 콘텐츠를 표시하는 하나의 Window만 있으면 된다.

추가 Window를 만들어 기기의 기본화면에 표시할 수 있지만, 추가 Window는 연결된 외부 디스플레이에 콘텐츠를 표시하는데 더 일반적으로 사용된다. 

앱의 콘텐츠를 위한 Window객체를 제공하는 것 이외에도 다음과 같은 몇가지 작업을 위해 Window객체를 사용한다.

- Window의 z축 레벨을 설정한다. 이는 다른 Window와 관련된 Window가시성(visibility)에 영향을 미친다. 

- Window를 표시하고 키보드 이벤트의 대상으로 지정한다.

- 좌표값을 Window좌표계로 변환하거나, Window좌표계에서 변환한다.

- Window의 root Viewcontroller변경하기

- Window가 표시되는 스크린 변경하기

UIWindow를 하위 클래스로 만들 필요는 거의 없다.

Window에서 구현할 수 있는 행동(behaviors)타입은 일반적으로 상위 레벨 Viewcontroller에서 보다 쉽게 구현할 수 있다.

하위클래스로 만들려는 몇가지 경우 중 하나는 becomeKey()또는 resignKey()메소드를 재정의하여 Window의 Key상태가 변경될 때 사용자 정의 행동(behaviors)을 구현하는 것이다. 

## 정리

iOS앱은 모든 View들의 컨테이너 역할을 하는 UIWindow인스턴스를 하나 가지는데,(app delegate에 정의) 

UIWindow는 UIView의 하위클래스 이므로 Window는 그 자체가 View라고 할 수 있다. 

(window가 액자라면 view는 사진의 개념으로 이해하면 쉽다.)

### 자료출처

https://zeddios.tistory.com/283















