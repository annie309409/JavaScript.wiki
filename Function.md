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

