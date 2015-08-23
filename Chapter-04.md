# 4. 함수와 프로토타입입 체이닝

이 장에서는 함수와 관련된 다음의 개념에 대해 알아본다.

* 함수 생성
* 함수 객체
* 다양한 함수 형태
* 함수 호출과 this
* 프로토타입과 프로토타입 체이닝


## 4.1 함수 정의

함수를 생성하는 3가지 방법

* 함수 선언문 (Function Statement)
* 함수 표현식 (Function Expression)
* Function() 생성자 함수

### 4.1.1 함수 리터럴

함수 역시 일반 객체처럼 값으로 취급되므로, 객체 리터럴로 객체를 생성하는 것처럼 **함수 리터럴**로 함수를 생성할 수 있다.
함수 선언문이나 함수 표현식 방법 모두 이런 함수 리터럴 방식으로 함수를 생성한다.

``` javascript
function add(x,y) {
    return x + y;
}
```

#### 함수의 구성

1. function 키워드: 자바스크립트 함수 리터럴은 function 키워드로 시작
1. 함수명: 함수명은 함수를 구분하는 식별자로 사용되지만, 함수명은 선택사항이다. 함수명이 없는 함수를 **익명 함수**라 한다.
1. 매개변수 리스트: 매개변수는 타입을 기술하지 않는다.
1. 함수 몸체: 함수가 호출되었을 때 실행되는 코드


### 4.1.2 함수 선언문 방식으로 함수 생성

함수 선언문 방식은 **반드시 함수명이 정의**되어 있어야 한다.
이 함수 선언문 방식은 C/C++의 함수 정의 방법과 유사하다.
```javascript
// add() 함수 선언문
function add(x, y) {
    return x + y;
}

console.log( add( 3, 4 ) );    // 출력값: 7
```

### 4.1.3 함수 표현식 방식으로 함수 생성

자바스크립트에서는 함수도 하나의 값처럼 취급된다. (이러한 특징때문에 자바스크립트의 함수를 **일급 객체**라고 한다.)
따라서 함수도 숫자나 문자열처럼 변수에 할당하는 것이 가능하다.

함수 리터럴로 함수를 만들고, 이 함수를 변수에 할당하여 생성하는 것을 **함수 표현식**이라 한다.

```javascript
// add() 함수 표현식
var add = function (x, y) {
    return x + y;
}

var plus = add;

console.log( add( 3, 4) );     // (출력값) 7
console.log( plus( 5, 6) );    // (출력값) 11
```

함수 표현식에서는 함수 이름이 선택사항이며, 보통 사용하지 않는다.

1. add는 함수 이름이 아닌, **함수 변수**이다.
1. add는 함수의 참조값을 가지므로 변수 plus에도 그 값을 할당할 수 있다.

![ch04-2 add와 plus 함수 변수는 두 개의 인자를 더하는 동일한 익명 함수를 참조한다.](https://github.com/norux/javascript_study/blob/master/images/ch04/ch04-2.png)

위 예제처럼 이름이 없는 함수를 **익명 함수**라 한다.
반대로 함수 이름이 포함된 표현식을 **기명 함수 표현식**이라 한다.

기명 함수 표현식을 사용할 때는 주의해야 할 점이 있다.
```javascript
// 기명함수 표현식의 함수 호출 방법
var add = function sum(x, y) {
    return x + y;
}

consoloe.log( add( 3, 4) );    // (출력값) 7
consoloe.log( sum( 3, 4) );    // (출력값) 에러 발생!!!
```

** 함수 표현식에 사용된 함수 이름이 외부 코드에서 접근 불가능하기 때문에 에러가 발생했다. **

그럼 함수 선언문으로 사용된 add() 함수는 어떻게 함수 이름으로 호출이 가능했을까?
함수 선언문의 함수는 자바스크립트 엔진에서 아래와 같이 함수 표현식 형태로 변경된다.
```javascript
// 자바스크립트 엔진에 의해 함수 표현식 형태로 변경
var add = function add(x, y) {
    return x + y;
}
```

함수 이름과 함수 변수의 이름이 add로 같으므로, 함수 이름으로 호출되는 것처럼 보이지만 실제로는 add 함수 변수로 호출된 것이다.

![ch04-3 add()함수 선언문의 실제 구조](https://github.com/norux/javascript_study/blob/master/images/ch04/ch04-3.png)

함수 표현식에서 함수이름은 선택사항이지만, 함수 이름을 사용하면 함수 내부에서 재귀호출이 가능하다.

```javascript
// 함수 표현식 방식으로 구현한 팩토리얼 함수
var factorialVar = function factorial(n) {
    if( n <= 1 ) {
        return 1;
    }
    return n * factorial( n - 1 );
};

console.log( factorialVar( 3 ) );    // (출력값) 6
console.log( factorial( 3 ) );       // (출력값) undefined
```

![ch04-4 팩토리얼값을 재귀적인 방식으로 구현한 함수 구조](https://github.com/norux/javascript_study/blob/master/images/ch04/ch04-4.png)