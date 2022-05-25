# CGRect, CGSize, CGPoint

## CGPoint

A structure that contatins a point in a two-dimensional coordinate system.

2차원 좌표계의 점을 포함하는 구조체

<img width="993" alt="스크린샷 2022-05-25 오전 10 09 09" src="https://user-images.githubusercontent.com/46097621/170157239-3a106799-c13a-4eb6-bde9-86d9a0b8ffec.png">

x좌표와 y좌표를 가지는 구조체라는 사실을 알 수 있다.

## CGSize

A structure that contains width and height values.

너비와 높이 값을 포함하는 구조체

CGSize는 너비와 높이의 값이다. 사각형으로 보지 않는다. 

그러나 일러스트레이션을 위하여 아래처럼 표한하기도 한다.

<img width="507" alt="스크린샷 2022-05-25 오전 10 16 50" src="https://user-images.githubusercontent.com/46097621/170157892-a5e8f67b-1ec6-46e3-a0e8-9a906a33a302.png">

위와 같은 이유로 CGRect와 헷갈린다.

CGSize는 코드상으로 아래처럼 구현되어 있다.

<img width="1130" alt="스크린샷 2022-05-25 오전 10 47 44" src="https://user-images.githubusercontent.com/46097621/170161533-2d8d887c-b5a6-4eb6-ac09-2d7ada1b4aeb.png">

CGSize는 너비와 높이만 가지고 있다.

## CGRect

A structure that contains the location and dimensions of a rectangle

사각형의 위치와 크기를 포함하는 구조체.

CGRect는 CGSize와는 달리 사각형이다. 

너비와 높이 뿐만아니라 원점(origin)을 가지고 있다.

<img width="550" alt="스크린샷 2022-05-25 오전 10 58 01" src="https://user-images.githubusercontent.com/46097621/170163118-00321816-f98a-4085-9332-d8bbf5c2ec39.png">

CGSize와는 다르게 origin을 가지고 있다. 

<img width="1056" alt="스크린샷 2022-05-25 오전 11 24 00" src="https://user-images.githubusercontent.com/46097621/170166191-ec31edc4-d6e1-4b02-89ae-ab15bd224fef.png">

변수로는 origin과 size를 갖는다.

origin은 CGPoint, size는 CGSize의 타입니다.

IOS에서는 너비와 높이 뿐만아니라 위치도 알아야 사각형을 그릴 수 있다.

즉 CGRect는 사각형의 위치와 크기를 포함하는 구조체인 것이다.

![스크린샷 2022-05-25 오전 11 28 46](https://user-images.githubusercontent.com/46097621/170166757-535f5648-a360-4aae-9985-077f2c1bba7f.png)

위 그림에 따라 위치는 origin, 크기는 size가 정의해주고 있다.

CGRect 사용하려면 .....

<img width="1053" alt="스크린샷 2022-05-25 오전 11 30 06" src="https://user-images.githubusercontent.com/46097621/170166908-68bb4ba1-ef4e-4e3b-a6d2-6250132444e3.png">

init이 많은데..

위에 언급한 CGPoint와 CGSize를 사용하면

<img width="1057" alt="스크린샷 2022-05-25 오전 11 31 28" src="https://user-images.githubusercontent.com/46097621/170167059-a39c92dc-ac96-4e5c-a8ba-ac51120a5ac0.png">

이렇게 사용이 가능하다.

### 자료출처 

https://zeddios.tistory.com/201






