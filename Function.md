# 자바스크립트 함수
## 개요
* 특정 작업(코드블록)을 여러번 반복해야 하는 경우 해당 작업을 재사용 가능한 구조로 만들때 사용한다.
* 즉, 어떤 작업을 수행하기 위해 필요한 코드들의 집합을 의미하며 이것들을 재사용하기 위해 모듈형태로 작성한 것을 의미한다.
```javascript
    function 함수명(parameter,...){
        실행코드;
    }
    함수명(argument,...)
```


### paramter,argument
* 아래의 예시에서 obj는 paramter이고, 함수 안의 다른 값들은 argument 라고 한다.
* 값을 받아서 직접적으로 출력하는 함수를 만들 수 있으나 고정적인 함수는 사용성이 떨어지게된다. 
```javascript
    function heyMachine(obj){
        console.log(`hello! ${obj}!!!`);
    }
    heyMachine('world!');
    heyMachine('JavaScript');
    heyMachine('Annie');
```
>결과<br>
> ![이미지](./images/result52.png)

### return  
* 작성한 함수에서 결과를 외부로 넘길 수 있다.
* 특정 연산에대한 결과값을 넘길때 주로 사용한다.
* 함수의 기능을 명확하게 할 수 있다. 
```javascript
    function heyMachine(obj){
        return `hello! ${obj}!!`;
    }
    document.write(`<h2>${heyMachine('world!')}✈</h2>`);
    document.write(`<h2>${heyMachine('JavaScript!')}👩‍🦰</h2>`);
    document.write(`<h2>${heyMachine('Annie!')}👧</h2>`);
```
>결과<br>
> ![이미지](./images/result53.png)

```javascript
    //윤년여부 계산기
    let yoon ='';
    function computeLeapYear(year){
        ((year % 4 ===0 && year%100 != 0) || year % 400 === 0)?
            yoon = '윤년입니다' : yoon = '평년입니다.';
        return yoon;
    }
    document.write(computeLeapYear(1988));
```
>결과<br>
> ![이미지](./images/result54.png)

## 함수 종류
### 내장함수 
* 자바스크립트에 기본적으로 내장되어있는 함수로 선언없이 바로 사용할 수 있음


#### Math
##### 난수생성(random)
* 0~1사이의 실수가 발생하며, 특정범위에 속하는 정수 중 임의의숫자를 뽑는데 사용한다.
```javascript
    Math.random();
    // 0~9사이의 임의 난수 만들기
    Math.random()*10;
```
>결과<br>
> ![이미지](./images/result81.png)


### 선언적 함수 
* 함수를 정의해서 선언하는 방식 
```javascript
    function 함수명(){
    
    }
```

### 익명함수 
* 자바스크립트에게 함수는 1급시민으로, 값으로도 취급할 수 있다.
* 따라서, 함수를 익명으로 정의한 후 변수에 대입하는 식으로 함수를 선언할 수 있다.
```javascript
    let hi = function(name){ return `what's up ${name}`};
    console.log(hi('annie!'));
```
>결과<br>
> ![이미지](./images/result57.png)

### 화살표함수(ES6)
* ES6에서 추가된 함수형태로 , 함수를 간단하게 사용할 수 있음 

```javascript
    let hi = e => {return `what's up ${e}`};
    console.log(hi('buddy!'));
```
>결과<br>
> ![이미지](./images/result58.png)

* return제외 한줄짜리 함수는 중괄호가 없어도 됨
```javascript
    let hi = e=>console.log(`${e}야, 안뇽안뇽!!`);
    hi('annie');

```
>결과<br>
> ![이미지](./images/result59.png)

* return 없이 바로 변수에 넣어서 사용가능
```javascript
    let hi = e=>`${e}야, 안뇽안뇽!!`;
    console.log(hi('annie'));
```
>결과<br>
> ![이미지](./images/result60.png)

### 콜백함수
* 다른 함수의 인자로 사용되는 함수 혹은 어떤 이벤트에 의해 호출되는 함수를 의미함.
* 주로 프로그램이 실행되는 동안 지속적으로 수행해야하는 작업이 있을때 사용. (비동기적 처리)

````javascript

    let showHello=(callback,name)=>{
        for(let i = 1 ; i < 10; i++){
            callback(name);
        }
    };
    
    let sayHello= (aa) => document.write(`hi~ ${aa}<br>`);
    
    showHello(sayHello,'annie');
````
```javascript
    let showHello=(callback)=>{
        for(let i =0 ; i<10; i++){
            //콜백호출
            callback;
        }
    };
    let sayHello=()=>console.log('hello,World!');
    showHello(sayHello());

```
>결과<br>
> ![이미지](./images/result67.png)


#### setTimeOut
* 비동기적 처리 방식의 내장함수 중 하나로, n초 이후에 한번만 실행하고 끝나는 함수


#### setInterval


### 콜백지옥 
* 주로, 프로그램이 실행되는 동안 지속적으로 수ㅠ행해야하는 작업이 

## 함수 호출방식
### 내부참조
* 함수 정의를 사용하려는 곳 내부에서 호출하여 사용
```html
<button>윤년계산기</button>
<script>
    const btns = document.querySelector('button');
    btns[0].onclick = ()=>{
        document.write(`입력한 년도는: ${computeLeapYear(prompt('년도를 입력해주세요!'))} <br>`)
    };

    //윤년여부 계산기
    let yoon ='';
    function computeLeapYear(year){
        ((year % 4 ===0 && year%100 != 0) || year % 400 === 0)? yoon = '윤년입니다' : yoon = '평년입니다.';
        return yoon;
    }

</script>

```
>결과<br>
> ![이미지](./images/result55.png)


### 외부참조
* 함수 정의를 독립적인 소스파일에 작성하고 사용하려는 곳에서 이것을 호출해서 사용할 수 있음
* script태그의 src속성을 이용해서 소스파일을 지정함
```html
//function.html
<button>피라미드 만들기</button><br>

<script src="./js/function09.js"></script>
<script>
    const btns =  document.querySelector('button');
    btns[0].onclick=()=>{
        document.write(showPyramid(prompt('방향을 입력해주세요!','정방향,역방향'),prompt('피라미드 층수 입력!')));
    }

</script>

```
```javascript
// function09.js
    let star = '';

    function showPyramid(dir,n){
        if(dir==='정방향'){
            for(let i = 0 ; i<n; i++){
                for(let j=0 ; j<=i; j++) {
                    star += '*';
                }
                star +='<br>';
            }
        }else{
            for(let i = 0 ; i < n; i++){
                for(let j = 0 ; j < n; j++) {
                    (j<i) ?star += '&nbsp':star += '*';
                }
                star += '<br>';
            }
        }
        return star;
    }

```
>결과<br>
> ![이미지](./images/result56.png)

## 고차함수
### filter

