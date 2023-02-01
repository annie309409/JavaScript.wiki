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
* 특정문자열의 존재여부를 확인하는 함수, 있다면 해당문자의 첫번째 글자의 위치를 알려주고 없다면 -1 반환한다.
```javascript
     let str1 ='hello!';
    console.log(str1.indexOf('hell'));
    console.log(str1.indexOf('say'));
```
> 결과 <br>
> ![결과이미지](./images/result99.png)


##### lastIndexOf
* 오른쪽에서 왼쪽방향기준으로 반별했을때 일치하는 첫번째 문자열을 의미한다.
```javascript
     let str1 ='hello!,hello,hello, hello';
    console.log(str1.lastIndexOf('hello'));
```
> 결과 <br>
> ![결과이미지](./images/result100.png)

##### slice
* 지정한 범위내의 문자추출함수로 slice(시작위치, 끝위치+1)로 표기한다.
* 끝을 생략하면 나머지까지 표기 
```javascript
    let str1 ='hello!,hello,hello, hello';
                            //시작위치               //끝위치
    console.log(str1.slice(str1.lastIndexOf('hello'),str1.lastIndexOf('o')+1));
    console.log(str1.slice(str1.lastIndexOf('hello')));
```
> 결과 <br>
> ![결과이미지](./images/result101.png)

##### substring 
* slice와 동일하며 양수만 지원한다. substring(strN , endn-1) 형태로 사용한다.

```javascript
    let jumin= '123456-2345678';
    jumin.substring(7);
    jumin.substring(7,9-1);

```
> 결과 <br>
> ![결과이미지](./images/result103.png)

##### replace
* 문자를 찾아서 대체하는것 replace(찾을문자,대체할문자)
* 만일 찾을문자가 하나 이상인 경우 정규표현식으로 작성한다.
* 해당 함수는 그 순간에만 바뀌는것으로, 만약 필요하다면 다시 변수에 대입해야한다.
```javascript
    let str1 ='hello! world!';
        str1.replace('hello','hi');
        
        str1 ='hello! hello world!';
        str1.replace('hello','hi');
        // 정규표현식 경우 적용범위를 지정해야함. g:글로벌(전체단어)  i:대소문자구분없애기(첫번째단어)
        str1.replace(/hello/g,'hi');
        
        str1 ='helLO! HeLlo world!';
        
        str1.replace(/hello/i,'hi');
        str1.replace(/hello/gi,'hi');
        str1
```
> 결과 <br>
> ![결과이미지](./images/result105.png)



##### toUpperCase/ toLowerCase
* 대소문자 변환함수
```javascript
    let str1 ='hello! world!';
        str1 = str1.toUpperCase();
        str1 = str1.toLowerCase();
```
> 결과 <br>
> ![결과이미지](./images/result106.png)


##### concat 
* 문자열을 하나로 합치는 함수로, +연산자를 대처할 수 있다.
* 문자열은 string이 지정되었던 주소를 반환하므로, concat을 활용하는것이 + 연산을 활용하는것보다 낫다.
```javascript
    let str1 ='hello! ';
    let str2='world!'
        str1 = str1.concat(str2);
```
> 결과 <br>
> ![결과이미지](./images/result107.png)

##### split
* 문자열을 구분문자로 나눠 배열로 저장한다.
```javascript
    let today = '2023-02-01 09:58:45';
    today.split(' ');
    today.split(':');
    today.split('-');
    
    //여러조건을 한번에 사용하려면 정규식 사용가능함.
    today.split(/ |:|-/);

```
> 결과 <br>
> ![결과이미지](./images/result108.png)


##### padStart,padEnd
* 문자열 앞 뒤에 지정한 길이만큼 문자 추가시 사용한다.
````javascript
    let month ='2';
    month.padStart(5,'0');
    month.padEnd(5,'1');

````
> 결과 <br>
> ![결과이미지](./images/result109.png)


##### repeat
* 지정한 문자열을 지정한 횟수만큼 반복 출력시 사용한다.(ES5)
````javascript
    let hacbun = '12355';
    hacbun.repeat(3);

````
> 결과 <br>
> ![결과이미지](./images/result110.png)

### Number
* 숫자를 효율적으로 다룰 수 있게해준다.

#### 관련 내장함수
##### toFixed
* 소수점이하 출력할 자리수를 지정하면 지정한 소숫점 자리수만큼 문자로 반환한다.
```javascript
    let num = 3.141512;
    num.toFixed(2);
```
> 결과 <br>
> ![결과이미지](./images/result111.png)

##### Math
* 수학적 상수와 기타 함수를 제공한다.

###### round(반올림),floor(내림),ceil(올림)
```javascript
    let num = 3.141512;
    Math.round(num);
    Math.floor(num);
    Math.ceil(num);
```
> 결과 <br>
> ![결과이미지](./images/result112.png)

###### random
* 범위를 따로 지정하고 싶은 경우 (random*(max-min+1))+min 공식을 활용하는 방법도 있음
```javascript
    Math.random()*10;
    Math.random()*100;
    Math.random()*1000;
    Math.random()*40;
    // 2~3까지의 임의의 숫자 만들기 
    ~~(Math.random*(3-2+1))+2
```
> 결과 <br>
> ![결과이미지](./images/result114.png)


### Date
* 현재기준의 날짜와 시간을 다루는 함수
```javascript
    //날짜와 시간생성
    let datetime = new Date();
    console.log(datetime);
    console.log(datetime.toLocaleString());
    console.log(datetime.toDateString());
    console.log(datetime.toLocaleDateString());
    console.log(datetime.toLocaleTimeString());
     
    //사용자 정의날짜
    let datecus = new Date('2021-01-01 11:25:45');
    console.log(datecus);
    console.log(datecus.toLocaleString());
    console.log(datecus.toDateString());
    console.log(datecus.toLocaleDateString());
    console.log(datecus.toLocaleTimeString());   
    
    // ,로구분시 반드시 월에 -1필요!
    let datecus1 = new Date(2021,1-1,1,6,0,10);
    console.log(datecus1);
    console.log(datecus1.toLocaleString());
    console.log(datecus1.toDateString());
    console.log(datecus1.toLocaleDateString());
    console.log(datecus1.toLocaleTimeString());

```
> 결과 <br>
> ![결과이미지](./images/result115.png)
> ![결과이미지](./images/result116.png)
> ![결과이미지](./images/result117.png)

##### 날짜계산
```javascript
    let date1= new Date();
    let date2= new Date('2022-02-01');
    
    //1년을 초로 변환 60*60*24*365
    //결과는 ms로 반환
    console.log(date1 -  date2);
    //s로 변환
    console.log(~~((date1 -  date2)/1000));
    //s단위를 day로 변환
    console.log(~~(~~((date1 - date2) / 1000)/(60 * 60 * 24)));

```
> 결과 <br>
> ![결과이미지](./images/result118.png)
