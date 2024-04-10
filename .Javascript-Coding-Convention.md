## 명명 규칙

`카멜 케이스`를 사용한다. (변수, 함수, 생성자)
```Javascript
let  variableName;
class ConstructorName{
 ...
};
```

`예약어`를 사용하지 않는다.  

`상수`는 영문 대문자 스네이크 표기법을 사용한다.

(지역 변수 or private 변수)명은 '_'로 시작한다.

범용적인 대문자 약어는 대문자 그대로 사용한다.


***


## 선언과 할당
**변수**

값이 변하지 않는 변수는 `const`를, 값이 변하는 변수는 `let`을 사용하여 선언. `var`사용 안함.

**배열과 객체**

배열과 객체는 반드시 리터럴로 선언한다.  
```Javascript
const emptyArr = [];
const arr = [1, 2, 3, 4, 5];

// Good
const emptyObj = {};
const obj = {
  pro1: 'val1', 
  pro2: 'val2'
};
```
**const와 let은 사용 시점에 선언 및 할당을 한다.**  
const와 let으로 선언한 변수는 블록 스코프이므로 호이스팅(hoisting) 되지 않는다.
```Javascript
// Good 
function foo() {
  const len = this._array.length;
  for (let i = 0; i < len; i += 1) {
      ...
  }

  // 사용 시점에 선언 및 할당
  const len2 = this._array2.length;
  for (let j = 0; j < len2; j += 1) {
      const item = this._array2[j];
      ...
  }
}
```

**메서드 문법 사용 시 메서드 사이에 개행을 추가한다.**

```Javascript
// Bad
class MyClass {
  foo() {
    //...
  }
  bar() {
    //...
  }
}

// Good
class MyClass {
  foo() {
    //...
  }

  bar() {
    //...
  }
}

```


***


## 화살표 함수  
**함수 표현식 대신 화살표 함수를 사용**  
화살표 함수는 별도의 this 바인딩 없이 상위 컨텍스트에 바인딩되기 때문에 함수 표현식보다 혼란이 적으며 덜 장황하고 추론이 쉽다.

```JavaScript
// Bad
[1, 2, 3].map(function (x) {
  const y = x + 1;
  return x * y;
});

// Good
[1, 2, 3].map(x => {
  const y = x + 1;
  return x * y;
});
```

***


## 템플릿 문자열  

**변수 등을 조합해서 문자열을 생성하는 경우 템플릿 문자열을 이용한다.**  

자바스크립트에서 문자열을 보다 쉽고 명확하게 다룰 수 있어 코드 복잡도가 낮아진다.  

```Javascript
// Bad
function sayHi(name) {
  return 'How are you, ' + name + '?';
}

// Bad
function sayHi(name) {
  return ['How are you, ', name, '?'].join();
}

// Bad - 일반적인 경우, 홑따옴표를 사용
function sayHi(name) {
  return `How are you name?`;
}

// Good
function sayHi(name) {
  return `How are you, ${name}?`;
}
```

***


## 모듈  
**항상 import와 export를 이용한다.**  
다른 모듈 로드 방법과 혼용하여 사용하면 코드의 일관성이 없어진다.
```Javascript
// Best
import {es6} from './AirbnbStyleGuide';
export default es6;
```

***

## 블록 구문  
**한 줄짜리 블록일 경우라도 {}를 생략하지 않으며 명확히 줄 바꿈 하여 사용한다.**

한 줄짜리 블록일 경우 {}를 생략할 수 있지만, 이는 코드 구조를 애매하게 만든다.   
당장은 두 줄을 줄일 수 있겠지만 이후 오류 발생 확률이 높아 잠재된 위험 요소가 된다.

```Javasscript
// Good
if (condition) {
  ...
} else {
  ...
}
```

***

## 반환하기  
**함수 내에서 반환은 한 번만 한다.**  
**return문 바로 위는 한 칸 비워 놓는다.**  
특정 값을 반환해야 하는 경우, 함수 맨 마지막에서 한 번만 반환한다.  
단, 예외로 빠져나가는 경우는 제외한다.  
코드를 예측하기 쉬우며 흐름이 간결한 함수를 작성할 수 있다.  

```Javascript
// Good
function getResult() {
  let resultData;
  ...

  if (condition) {
    ...
    resultData = someDataInTrue;
  } else {
    ...
    resultData = someDataInFalse;
  }

  return resultData;
}
```
***

## 주석
** 주석은 설명하려는 구문에 맞춰 들여쓰기 한다.
** 문장 끝에 주석을 작성할 경우, `한 줄 주석`을 사용하며 공백을 추가한다.  
`여러 줄 주석`을 작성할 때는 *의 들여쓰기를 맞춘다. 주석의 첫줄과 마지막 줄은 비워둔다.

```Javascript
// Good - '*' 표시의 정렬을 맞춘다
/*
 * 주석내용 
 */

// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```