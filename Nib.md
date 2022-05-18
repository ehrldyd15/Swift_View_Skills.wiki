# 스토리보드 요소가 Nib으로 다뤄지는 과정 

## 스토리보드 컴파일시

Xcode에서 앱을 빌드할 때, 스토리보드를 컴파일하는 과정을 거치게 된다.

그에대한 결과로 아래와 같이 Info.plist와 .nib파일들이 들어있는 pakage를 얻는다.

<img width="748" alt="스크린샷 2022-05-18 오전 10 28 22" src="https://user-images.githubusercontent.com/46097621/168938507-426ffe42-cd3e-4fc3-b827-b582815fd7c3.png">

## Info.plist

특정 조건에 부합하는 즉, 스토리보드ID를 가졌거나, Segue의 destination이거나, root scene에 해당하는 scene의 경우에

이에 대응되는 Nib파일 이름이 Info.plist에 포함된다.

<img width="748" alt="스크린샷 2022-05-18 오전 10 40 02" src="https://user-images.githubusercontent.com/46097621/168939691-2515f18a-9da7-4e8e-9b9f-b915b3dc6d92.png"> 

## Nib 파일

1. Scene의 top-level object만 저장하는 Nib

- 위에서 설명한 Info.plist에 저장되는 Nib을 의미 함

  이 nib파일들은 대응되는 scene에 대한 top-level object 정보를 포함하고 있다.

  (뷰컨이 바로 top-level object에 해당된다.)

- 위 예시에서 보이는 AccountCollection.nib / AccountEditor.nib 같은 일반적인 이름의 Nib에 해당한다.

- 그리고, 'subview 계층을 저장하는 Nib 파일'의 이름을 가지고 있다.

<img width="751" alt="스크린샷 2022-05-18 오전 10 42 47" src="https://user-images.githubusercontent.com/46097621/168940014-adf849bf-ace6-4c7b-9433-0b37ebc2ede8.png">

2. subview 계층을 저장하는 Nib

- subview 계층은 별도의 nib 파일에 들어 있다.

- 이 nib 파일의 네이밍은 '뷰컨 ID'과 'top-level subview의 ID'로 지정된다.

  (참고로, object ID는 'Identity Inspector'에서 확인할 수 있다)

  예를 들어, 'AccountCollection'이라는 scene의 뷰컨 ID가 BYZ-38-t0r이고, 

  뷰컨 내 top-level view의 ID가 8bC-Xf-vdC라고 가정해보면, 

  이 scene의 view 계층의 nib 파일이름은 이 둘을 합친 BYZ-38-t0r-view-8bC-Xf-vdC.nib가 된다.

- 만약 scene이 subview 계층을 가지고 있지 않다면, 뷰컨에 대한 Nib만 갖고 subview 계층에 대한 Nib은 없음

## 뷰컨과 subview계층의 awakeFromNib() 결과가 서로 다른가?

## 1. awakeFromNib()란?

   Nib file을 소스로 생성되는 객체는 초기화가 완료되면 이 메서드를 호출하게 된다.

   즉, 원래 awakeFromNib() 메서드가 호출된 시점에는 자신이 가진 IBOutlet들이 모두 초기화된 후 연결되어 접근이 가능한 상태여야 한다.

## 2. 뷰컨의 awakeFromNib() 시점에는 IBOutlet에 접근불가한가?

   스토리보드에서 뷰컨 내에 구성한 view들은 awakeFromNib()가 호출된 시점에 subview까지 전부 정상적으로 초기화되어 자신의 outlet/action에 접근이 가능하다.

   하지만, 뷰컨의 awakeFromNib() 시점에는 outlet/action에 접근이 불가합니다.

   이는 위에서 설명한 awakeFromNib()의 정의에 어긋난다. 왜 이런 걸까?

## 3. 뷰컨과 Subview 계층의 Nib 파일이 분리되어 있고 사용시점이 다르다.

   App이 스토리보드로부터 scene을 로드할 때, 뷰컨같은 top-level object Nib를 로딩한다.

   이 때, Nib 로더는 top-level object Nib만 로딩하고 그에 속한 subview 계층 Nib는 로딩하지 않은 채 awakeFromNib() 메시지를 전달하게 된다.

   그래서 뷰컨의 awakeFromNib() 시점에는 outlet/action같은 subview 계층들이 초기화되지 않은 상태인 것이다.

   subview 계층의 Nib 파일은 이후에 뷰컨이 loadView() 메서드를 통해 view 프로퍼티에 대한 요청이 올때서야 비로소 로드된다.

   이 과정에서 instantiateWithOwner() 메서드를 통해 subview를 Nib으로부터 unarchiving하고,

   subview 계층 object들을 owner인 뷰컨의 outlet/action에 연결하게 된다.

   Nib 로더가 subview 계층 Nib 로딩을 끝내면, awakeFromNib() 메시지를 subview 계층 object들에게 전달하게 된다.

   instantiateWithOwner()가 종료되면 뷰컨에게 viewDidLoad()에 대한 메시지가 전달된다.

### 참고자료 

https://velog.io/@yohanblessyou/스토리보드의-요소가-Nib이-되는-과정-feat.-awakeFromNib





