# 자바스크립트 scope
## 개요
* 변수가 사용될 수 있는 범위를 의미한다.

## 종류
### 전역(Global Scope)
* 선언된 변수는 어느곳에서든이 접근이 가능하다.
```javascript
    let a = '123';
    {
        console.log(a);
    }
```
>결과<br>
> ![이미지](./images/result61.png)

### 지역(Local Scope)
* 해당 선위범위 내에서만 접근이 가능하다.
```javascript
    let a = '123';
    {
        let b = ' 345';
        console.log(a+b);
    }
    {
        console.log(a+b);
    }
```
>결과<br>
> ![이미지](./images/result62.png)


### 함수(Function Scope)
* 함수범위 내에서만 접근이 가능하다.

## 발생이슈
### 호이스팅(hoisting)
* 변수나 함수를 어디서 어떻게 선언 하더라도 항상 컨텍스트 최상위로 끌고 올라온 뒤 undefined를 할당해 두고 코드를 실행하는 방법
* var로 선언한 변수나 선언형 함수를 사용하는 경우 발생
* 이러한 이유때문에 var선언 및 선언형 함수 사용을 지양함 (디버그의 어려움)
```javascript
    {
        var b = '989';
        console.log(b);
    }
    {
        console.log(b);
    }

    heyHoisting('hoisting');

    function heyHoisting(e){
        console.log(`hey!${e}`);
    }
    
```
>결과<br>
> ![이미지](./images/result63.png)
> ![이미지](./images/result64.png)

* let의 경우 다음과 같이 hosting 발생시 오류 출력 
```javascript
{
    let a = '1234';
    {
        console.log(a);
        let a = '4567';
    }
}

```
>결과<br>
> ![이미지](./images/result65.png)

* 화살표 함수의 경우 다음과 같이 hoisting발생 시 오류 출력
```javascript
    hey();
    var hey = ()=>{console.log('안녕!')};
```
>결과<br>
> ![이미지](./images/result66.png)