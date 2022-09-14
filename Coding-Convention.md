# 파이썬 기본 스타일
### 들여쓰기
- 탭을 사용하거나 탭과 스페이스를 섞어서 사용하지 마세요.
- 코드를 작성할 때 4 칸 들여쓰기를 하세요.
- 여러 원소를 나열할 때 후행 쉼표는 ], ), } 와 같이 컨테이너를 닫는 토큰이 마지막 원소와 같은 줄에 있지 않을 때만 권장됩니다.

<br>
<br>

### 명명규칙
- 함수나 변수명, 파일명, 패키지명은 기본적으로 lower_snake_case 를 사용합니다. 
- 예외적으로 클래스명은 CapCamel 을 사용하며, 클래스/글로벌 상수는 CAP_WITH_UNDER을 사용합니다. (아래 표 참조)

![image](https://user-images.githubusercontent.com/51030319/190066727-259c78ff-aa77-49cb-8754-57e60b5267b8.png)

<br>
<br>

### import 규칙
- imports는 개별적인 라인에 두어야 합니다.
[typing imports에 대한 예외가 있습니다.](https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/#s3.19.12-imports).



```
// 올바른 예
import os
import sys
from typing import Mapping, Sequence

// 부적절한 예
import os, sys
```
<br>
<br>

### 코드 길이
* 최대 줄 길이는 80자 입니다.  
   * 예외
      * 긴 import 구문
      * URLs, 경로이름, 또는 주석의 긴 플래그
      * 경로이름이나 URLs와 같은 공백을 포함하지 않는 긴 모듈수준 문자상수는 여러 줄에 나누어 기록하기 불편할 경우
      * Pylint 비활성화 주석문 (e.g.: # pylint: disable=invalid-name)

* 3개 이상의 컨텍스트 매니저를 요구하는 with 구문을 제외하고 백슬래쉬(\) 를 이용한 문장연장을 사용하지 마세요.

* Python의 [소/중/대 괄호 내부의 묵시적 라인결합](http://docs.python.org/reference/lexical_analysis.html#implicit-line-joining)을 사용하세요.

* 필요하다면, 구문 양쪽에 추가로 괄호를 더할 수 있습니다.
```
//올바른 예
foo_bar(self, width, height, color='black', design=None, x='foo',
emphasis=None, highlight=0)

    if (width == 0 and height == 0 and
        color == 'red' and emphasis == 'strong'):
```
* 만약 리터럴 문자열을 한 줄에 표현하기 어렵다면 아래와 같이 괄호를 이용하여 묵시적 라인결합을 사용하세요.

```
x = ('This will build a very long long '
    'long long long long long long string')
```

* 주석의 경우 긴 URLs 들은 한줄에 표현하세요.

```
//올바른 예
# See details at
# http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html

//부적절한 예
# See details at
# http://www.example.com/us/developer/documentation/api/content/\
# v2.0/csv_file_name_extension_full_specification.html
```

* 3줄 이상이 필요한 with 구문을 정의할 때는 백슬래쉬(\) 를 이용한 문장연장이 허용됩니다. 2줄인 경우 네스티드 with를 사용하세요
```
//올바른 예

    with very_long_first_expression_function() as spam, \
        very_long_second_expression_function() as beans, \
        third_thing() as eggs:
        place_order(eggs, beans, spam, beans)

//부적절한 예

with VeryLongFirstExpressionFunction() as spam, \
        VeryLongSecondExpressionFunction() as beans:
    PlaceOrder(beans, spam)


//올바른 예

with very_long_first_expression_function() as spam:
    with very_long_second_expression_function() as beans:
        place_order(beans, spam)
```
# Model
### 웹 표준 및 접근성
- [W3C](https://validator.w3.org/), [validator](https://validator.w3.org/)를 통과할 수 있도록 웹 표준에 맞게 작성한다.
- 시맨틱 태그 사용 및 접근성을 고려하도록 노력한다.
<br>

### 클래스명
- kebab-case를 사용한다.
- 기능-용도순으로 명명한다.
```html
// 서치용 헤더 
.header-search

// sns 리스트 
.list-sns

// 랭귀지선택 버튼
.btn-lang
```
<br>

### 따옴표
- 속성값에는 반드시 큰따옴표를 사용한다.

```html
<a href="/" class="home">Home</a>
```
<br>
<br>

# Resource
### 명명 규칙

- 일반적인 변수, 함수: **camelCase**
    
    ```jsx
    let myVar = 1;
    
    const myArr = [1, 2, 3];
    
    function myFunction() {
    
    }
    ```
    
- 상수: **UPPER_SNAKE_CASE**
    
    ```jsx
    const MAX_NUM = 10;
    ```
    
- 컴포넌트: **PascalCase**
    
    ```jsx
    const Header = () => {
    
    }
    ```
<br>

### 선언과 할당
- 값이 변하지 않는 변수는 `const`, 변하는 변수는 `let`을 사용하여 선언한다.
- `var`는 사용하지 않는다.
<br>

### 배열과 객체
- 배열과 객체는 반드시 리터럴로 선언한다. <br>
리터럴 표기법은 생성자 함수보다 짧고 명확하며 실수를 줄일 수 있다.
    
    ```jsx
    참고 [ESLint - no-new-object](https://eslint.org/docs/latest/rules/no-new-object)
    
    // Bad
    const emptyArr = new Array();
    const emptyObj = new Object();
    
    // Good
    const emptyArr = [];
    const emptyObj = {};
    ```
<br>    

- 배열 복사 시에는 전개 연산자를 사용한다. <br>
전개 연산자를 사용하면 좀 더 명확하게 정의할 수 있고 가독성이 좋아진다. 
    
    ```jsx
    참고 [mdn – Spread Operator](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
    
    const len = items.length;
    let i;
    
    // Bad
    for (i = 0; i < len; i++) {
      itemsCopy[i] = items[i];
    }
    
    // Good
    const itemsCopy = [...items];
    ```
<br>

### 전역변수
전역변수를 무분별하게 사용하지 않는다. <br>
암묵적 결합, 긴 생명 주기, 스코프 체인 상에서 종점에 존재, 네임스페이스 오염 등의 문제가 있다. 
<br>
<br>

### 함수
- 함수 생성자로 선언하지 않는다. <br>
문자열로 전달되는 파라미터가 수행 시점에 eval로 처리되어 실행 속도가 느려진다. 
    
    ```jsx
    // Bad - 함수 생성자 사용
    const doSomething = new Function('param1', 'param2', 'return param1 + param2;');
    
    // Good - 함수 선언식 사용
    function doSomething(param1, param2) {
      return param1 + param2;
    }
    
    // Good - 함수 표현식 사용
    const doSomething = function(param1, param2) {
      return param1 + param2;
    };
    ```
<br>   

- 함수는 사용 전에 선언하며 선언문은 변수 선언문 다음에 오도록 한다.
    
    ```jsx
    // Good
    const sum = function(param1, param2) {
      return param1 + param2;
    };
    const sumedValue = sum(1, 2);
    ```
<br>

- 함수 표현식 대신 화살표 함수를 사용한다. <br>
    화살표 함수는 별도의 this 바인딩 없이 상위 컨텐스트에 바인딩되기 때문에 함수 표현식보다 혼란이 적으며 덜 장황하고 추론이 쉽다.
    
    ```jsx
    참고 [ESLint - prefer-arrow-callback](https://eslint.org/docs/latest/rules/prefer-arrow-callback)
    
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
<br>    

- 화살표 함수의 파라미터가 하나이면 괄호를 생략한다. <br>
파라미터가 하나일 때 괄호를 생략하면 화살표 함수의 장점을 살릴 수 있다.
    
    ```jsx
    참고 ESLint - arrow-parens
    
    // Bad
    [1, 2, 3].map((x) => {
      const y = x + 1;
      return x * y;
    });
    
    // Good
    [1, 2, 3].map(x => x * x);
    
    // Good
    [1, 2, 3].reduce((y, x) => x + y);
    ```
<br>    

- 암시적 반환을 최대한 활용한다. <br>
함수의 본체가 하나의 표현식이면 중괄호를 생략하고 암시적 반환을 사용할 수 있다. 그 외에는 return문을 명시해야 한다.
    
    ```jsx
    // Bad
    [1, 2, 3].map(number => {
      const nextNumber = number + 1;
      `A string containing the ${nextNumber}.`;
    });
    
    // Good - 암시적 return을 사용
    [1, 2, 3].map(number => `A string containing the ${number + 1}.`);
    ```
<br>    

- 암시적 반환을 사용할 경우 함수 본문 전에 개행하지 않는다. <br>
실수로 인한 return문 누락과 암시적 반환을 구별하는데 도움이 된다.
    
    ```jsx
    // Bad
    (foo) =>
      bar;
    
    (foo) =>
      (bar);
    
    (foo) =>
      bar =>
        baz;
    
    // Good
    (foo) => bar;
    
    (foo) => (bar);
    
    (foo) => bar => baz;
    
    (foo) => (
      bar()
    );
    ```
<br>

### 템플릿 문자열
변수 등을 조합해서 문자열을 생성하는 경우 템플릿 문자열을 이용한다. 
문자열을 보다 쉽고 명확하게 다룰 수 있어 코드 복잡도가 낮아진다.

```jsx
// Bad
function sayHi(name) {
  return 'How are you, ' + name + '?';
}

// Good
function sayHi(name) {
  return `How are you, ${name}?`;
}
```
<br>

### 블록 구문
한 줄짜리 블록일 경우라도 `{}`를 생략하지 않으며 명확히 줄바꿈하여 사용한다.
한 줄짜리 블록일 경우 `{}`를 생략할 수 있지만 코드 구조를 애매하게 만든다. 당장은 두 줄을 줄일 수 있지만 이후 오류 발생 확률이 높아 잠재된 위험 요소가 된다. 

```jsx
// Bad
if(condition) doSomething();

// Good
if (condition) {
  ...
}
```
<br>

### 조건 확인하기
삼중 등호 연산자인 `===`, `!==` 만 사용한다.
<br>
<br>

### 주석
* 여러 줄 주석을 작성할 경우 *의 들여쓰기를 맞춘다. 

```jsx
// Bad - '*' 표시의 정렬
/*
* 주석내용
*/

// Good - '*' 표시의 정렬을 맞춘다
/*
 * 주석내용 
 */
```

* 코드 리뷰를 위해 주석을 사용할 경우 아래 단어를 사용한다. 
```html
CHECK:: 확인사항
HELP:: 논의가 필요한 사항
ERROR:: 에러로 인한 수정이 필요한 부분  
FIX:: 리팩토링이 필요한 부분
```

<br>

# 출처
[구글 Python 스타일 가이드 - 한국어 번역](https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/)