# 자바스크립트 내장객체
* 브라우저내 자동으로 만들어진 객체들을 의미함
* 자바스크립트에서 기본적으로 제공하는 객체에 포함된 여러가지함수를 알아봄
* 자바스크립트의 내장객체는 크게 3가지 (native, host, 사용자정의)

## Native객체
* EMCAScript 규격에 따라 정의된 객체 
* Object,String,Number,Function,Array,Date,Math,RegExp 등이 제공됨
* 이러한 객체들은 전역객체(global object)라고 부름

### Function
* 함수 정의 시 사용 한다.
```javascript
    let add = new Function('a','b','return a%10');
    console.log(add(10,5));
```
> 결과 <br>
> ![결과이미지](./images/result90.png)


### String
* 문자열을 효율적으로 다룰 수 있게 해준다.
* String 객체는 기본적으로 불변 immutable 객체(변경불가)이다
* 문자열은 기본적으로 문자열 상수풀(pool)을 이용해서 관리한다. (신규 값 대입 시 메모리 추가 사용)
* 따라서 아래와 같이 기존 메모리에 저장된 값의 주소를 반환하여 노출 해 준다.
````javascript
    let a ='1';
        a = '2';
        
    let b='2';
    //'2'는 서로 같은 위치의 데이터를 가르키게 된다.
````
> 결과 <br>
> ![결과이미지](./images/result91.png)

* 따라서 String을 이용하면, 새로운 메모리에 문자를 저장할 수 있다.

```javascript
    let str1 ='hello!';
    let str2 ='hello!';
    let str3 =new String('hello!');
```
>  결과 <br>
> ![결과이미지](./images/result92.png)

```javascript
    let str1 ='hello!';
    let str2 ='hello!';
    let str3 =new String('hello!');
    
    str1 === str2;
    str1 === str3;
```
>  결과 <br>
> ![결과이미지](./images/result96.png)

* 또한, 문자열은 문자들로만 구성된 배열이기때문에 부분적 slice기능을 제공한다.
>  결과 <br>
> ![결과이미지](./images/result93.png)

* 그러나, 문자열은 불변객체이므로 배열로서 수정이 불가능하다.
```javascript

    let str1 ='hello!';
    let str2 ='hello!';
    let str3 =new String('hello!');
    
    str1[0]='o'
    console.log(str1[0],str1[4]);

```
>  결과 <br>
> ![결과이미지](./images/result94.png)


* 아래와같이 배열을 수정하는 것은 가능하다.
```javascript

    let str1 =[...'hello'];
    let str2 ='hello!';
    let str3 =new String('hello!');
    
    str1[0]='o'
    console.log(str1[0],str1[4]);
```

#### 관련 내장함수
##### length
```javascript
    let str1 ='hello!';
    console.log(str1.length);
```
> 결과 <br>
> ![결과이미지](./images/result97.png)

##### at, charAt
```javascript
     let str1 ='hello!';
    console.log(str1.at(0));
    console.log(str1.charAt(0));
```
> 결과 <br>
> ![결과이미지](./images/result98.png)

##### indexOf
* 특정문자열의 존재여부를 확인하는 함수, 있다면 해당문자의 첫번째 글자의 위치를 알려주고 없다면 -1 반환
```javascript
     let str1 ='hello!';
    console.log(str1.indexOf('hell'));
    console.log(str1.indexOf('say'));
```
> 결과 <br>
> ![결과이미지](./images/result99.png)


##### lastIndexOf
* 오른쪽에서 왼쪽방향기준으로 반별했을때 일치하는 첫번째 문자열
```javascript
     let str1 ='hello!,hello,hello, hello';
    console.log(str1.lastIndexOf('hello'));
```
> 결과 <br>
> ![결과이미지](./images/result100.png)

##### slice
* 지정한 범위내의 문자추출함수로 slice(시작위치, 끝위치+1)로 표기함
* 끝을 생략하면 나머지까지 표기 
```javascript
    let str1 ='hello!,hello,hello, hello';
                            //시작위치               //끝위치
    console.log(str1.slice(str1.lastIndexOf('hello'),str1.lastIndexOf('o')+1));
    console.log(str1.slice(str1.lastIndexOf('hello')));
```
> 결과 <br>
> ![결과이미지](./images/result101.png)

