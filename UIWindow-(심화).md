# UIWindow (심화)

## UIWindow란?

- View들을 담는 컨테이너

- 사용자 인터페이스에 배경을 제공하며 이벤트 처리 행동을 제공하는 객체

<img width="622" alt="스크린샷 2022-05-18 오후 1 18 06" src="https://user-images.githubusercontent.com/46097621/168956863-2e707091-77b1-468a-9be8-1e189670f83e.png">

- 시각적인 화면을 가지고 있지 않고 기능적인 면을 담당(상호작용 처리, fkdnxldx z축 레벨 설정, 좌표계 변환)

- 자동으로 Xcode가 앱의 기본 Window를 제공

  최초 iOS프로젝트에는 Storyboard를 사용하여 앱의 View들을 정의 

  storyboard는 Xcode에서 자동으로 제공하는 AppDelegate(또는 SceneDelegate)에 window속성이 존재해야가능

<img width="861" alt="스크린샷 2022-05-18 오후 1 26 01" src="https://user-images.githubusercontent.com/46097621/168957026-3ed903a0-7453-47a1-9f6b-922dbd7688ca.png">

## 스토리보드가 아닌 코드로 View를 구성할 때 - Window rootViewController 수정이 필요

- window가 가리키는 스토리보드 이름 정보는 info.plist에 저장

<img width="919" alt="스크린샷 2022-05-18 오후 1 28 07" src="https://user-images.githubusercontent.com/46097621/168957258-972f738e-edb1-44a4-87e1-72f2a844801c.png">

- 스토리보드를 사용하면 UIWindow객체를 새로 만들필요가 없지만, rootViewController를 수정

<img width="871" alt="스크린샷 2022-05-18 오후 1 30 50" src="https://user-images.githubusercontent.com/46097621/168957556-a97717e0-2d52-4ff6-af5c-3041d2546a8e.png">

- window.makeKeyAndVisible() 의미

  1) keyWindow로 설정
  
  2) keyWindow: window가 여러개 존재할 때, 가장 앞쪽에 배치된 window를 `key window`라고 지칭

<img width="838" alt="스크린샷 2022-05-18 오후 1 32 48" src="https://user-images.githubusercontent.com/46097621/168957734-2cdf5bd4-b85b-475b-8e5a-f44c3bcc99fe.png">

- window의 rootViewController를 위에서 세팅해주고 makeKeyAndVisible() 부르면 마침내 지정한 rootViewController가 상호작용을 받는 현재 화면으로 세팅 완료


### 참고자료 

https://ios-development.tistory.com/314







