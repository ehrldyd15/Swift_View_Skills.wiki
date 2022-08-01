# UIWindow, keyWindow, UITextEffectsWindow, UIKeyboardWindowScene, UIRemoteKeyboardWindow 개념

## UIWindow 란?

![스크린샷 2022-08-01 오전 9 05 17](https://user-images.githubusercontent.com/46097621/182051052-1a7ac346-d027-44da-ac96-9fde722a467c.png)

![스크린샷 2022-08-01 오전 9 07 26](https://user-images.githubusercontent.com/46097621/182051185-f48caaf2-96e3-4640-9475-b86e2f5e3ef3.png)

UIView의 서브클래싱이고, 앱의 뷰들을 표출할 `컨테이너 역할`과 이벤트를 수신하는 역할을 담당한다.

- 키보드 이벤트의 대상으로 지정하는데 UIWindow를 통해 이벤트를 받고 처리한다.

- UIWindow 하위에 속한 뷰들의 화면 변경한다.

- UIWindow는 고유한 시각적 모양은 없지만, UIWindow의 RootViewController에서 하나 이상의 view를 가지고 있는 형태이다.

- UIWindow가 여러개 존재할때는, keyWindow만이 터치 이벤트를 수신할 수 있다.

![스크린샷 2022-08-01 오전 9 14 31](https://user-images.githubusercontent.com/46097621/182051411-a607ce46-de29-472b-9139-941c636afcf6.png)

## keyWindow 란?

keyWindow란 UIWindow들 중에서 가장 먼저 터치 이벤트와 같은 메시지를 처리할 window를 의미한다.

여러개의 window가 존재할때는 하나만의 keyWindow만 존재한다.

![스크린샷 2022-08-01 오전 9 23 21](https://user-images.githubusercontent.com/46097621/182051779-6873a684-c7ec-4dd1-9309-9945896d2442.png)

Xcode에서 Debug View Hieaarchy를 보면, UIWindow를 확인 가능하다.

- UIWindowScene

- UIWindow

- UITransitionView

- UIDropShadowView

![스크린샷 2022-08-01 오전 9 25 03](https://user-images.githubusercontent.com/46097621/182051855-89bf85c9-9c5c-4924-980e-db89112ee602.png)

UIWnidow는 key Window On 상태 (=keyWindow)

- 만약 UIWindow가 여러개 있고, 그 중 하나가 UIWindow의 메소드인 `makeKeyAndVisible()`를 통해서 
  
  keyWindow로 설정하면 기존의 keyWindow는 해제되며 keyWindow가 자동으로 변경한다. (keyWindow는 하나만 가능)

![스크린샷 2022-08-01 오전 9 26 43](https://user-images.githubusercontent.com/46097621/182051974-a2a364ac-5ad0-4ec1-81e8-ffb9a55e01dc.png)

## 런타임에 생기는 UIWindow

`UITextField`에서 키보드가 올라온 경우 생성되는 케이스이다.

기존 UIWindow와 동일한 레벨로 `UITextEffectsWindow` 생성한다.

![스크린샷 2022-08-01 오전 9 36 11](https://user-images.githubusercontent.com/46097621/182052431-d2a08b92-46d8-4119-ba05-f23ccc969e2b.png)

기존 UIWindowScene과 동일한 레벨로 `UIKeyboardWindowScene`, `UIRemoteKeyboardWindow` 생성한다.

- `Uiremotekeyboardwindow`는 애플에서 제공하는 시스템 키보드다.

- 보드 아래부분의 터치 영역을 막아야 하므로, 애플에서는 UIWindow로 띄워줌으로서 해결한다.

![스크린샷 2022-08-01 오전 9 38 29](https://user-images.githubusercontent.com/46097621/182052564-75cb33b3-e26b-45f1-ad55-bf0a660730ba.png)

내부 ViewController에서는 대표적으로 `UIInputWindowController`와 `UISystemKeybaordDockController`가 존재한다.

![스크린샷 2022-08-01 오전 9 39 47](https://user-images.githubusercontent.com/46097621/182052619-47987de4-9c63-46f1-8abd-308926735ea5.png)

UITextEffectsWindow이 내부적으로 가지고 있는 UI들은 UIRemoteKeybaordWindow하위에 가지고 있어서

상식상으로는 UITextEffectsWindow는 필요 없어보이지만 생겨나는걸로 봐서는 시스템 내부적으로 어떤 처리를 위해 존재하는 듯 하다. (정확한거 아님..)

### 자료 출처

https://ios-development.tistory.com/1011?category=899471