[자바스크립트 자료형](#자바스크립트-자료형)
1. [변수](#변수--variable-)
2. [상수](#상수--constant-)
3. [숫자형](#숫자)
4. [문자형](#문자)
5. [참/거짓](#Boolean)
6. [객체형](#객체형--object-)
7. [자료형 파악하기](#변수의-자료형)
8. [자료형 변환하기](#자료형-변환)

# 자바스크립트 자료형
## 변수와 상수
### 변수(variable)
*   데이터를 담는 그릇
```javascript
    var 변수명 = 초기값;
    let 변수명 = 초기값;
```
* 차이점 (선언에 따른 차이: 오류 발생 vs 발생하지 않음)
```javascript
      var z;
      let a;
      
      document.write(`var z 의 값은 ${z} <br>`);
      document.write(`let a 의 값은 ${a} <br>`);
      
      var z =10;
      let a =10;
      document.write(`var z 의 값은 ${z} <br>`);
      document.write(`let a 의 값은 ${a} <br>`);

```
let a의 경우 하단과 같은 오류 발생<br>
![오류이미지](./images/error.png)

>변수 선언시 var이나 let(ES6에서 추가)을 사용
실무에서는 오류를 최소화하기 위해 let사용을 추천!
자바스크립트에서는 각 문장의 끝은 ;으로 마무리해야 함

>변수에 내용 없이 실행하면 undifiend가 출력됨.
```javascript
   var z;
   let a;
   document.write(`var z 의 값은 ${z} <br>`);
   document.write(`let a 의 값은 ${a} <br>`);
```
>결과 <br>
>![결과이미지](images/result5.png)

### 상수(constant)
* 변하지 않는 값을 담는 그릇
```javascript
    const 상수명 = 값;
```

### 예시
```javascript
    let n = prompt('값을 입력해주세요!',0);
    let 원주율 = 0;
    const pi = 3.14;
    
    function pI(n,pi){
        원주율 =  pi * n * n;
    }

```

## 숫자
### Numnber
* 정수, 실수등을 다룰 수 있음
* 일반적인 숫자 외에 추가적으로 NaN(not a number), infinity/-infinity 등의 특수 수자값 사용가능
```javascript
   let o=1;
   document.write(`y / 0 =${ o / 0}<br>`);
   let k ='hello';
   document.write(`y * k =${ o * k}<br>`);
```
> 결과<br>
> ![결과이미지](images/infinite.png)



### Bigint
* 기존 정수보다 더 많은범위를 다룰 수 있음

```javascript
   let j = 12132245646545646548787987445645645645456465464646546464654555555555555555555555546545646546546464;
   document.write(`완전 큰 숫자${j}<br>`);
   
   j= BigInt(1213224564654564654878798744564564564545646546464654646465455555555555555555555554654564654654646412132245646545646548787987445645645645456465464646546464654555555555555555555555546545646546546464)
   document.write(`완전 큰 숫자${j}<br>`);
```
> 결과 <br>
> ![결과이미지](images/infinite2.png)
** 추가 내용: Bigint안의 숫자는 '문자'형으로 들어가야함 : 전체가 안보임

* Bigint는 아래와 같이 숫자 끝에 n을 붙여도 됨.
```javascript
j=1213224564654564654878798744564564564545646546464654646465455555555555555555555554654564654654646412132245646545646548787987445645645645456465464646546464654555555555555555555555546545646546546464n
   document.write(`완전 큰 숫자${j}<br>`)
```
> 결과 <br>
> ![결과이미지](images/infinite3.png)


## 문자
> 단일문자나 단일문자가 어려개모인 문자열을 다룰때 사용
> 문자열을 정의할때는 ' '," ",\` \` 등을 이용함

```javascript
   let say1= 'hello!';
   let say2= "hello!";
   let say3= `hello!`;
   
   console.log(say1);
   console.log(say2);
   console.log(say3);
    
```
위의 문자열들을 한번에 합칠때는 아래와 같이 사용한다.
```javascript
   let say1= 'hello!';
   let say2= "hello!";
   let say3= `hello!`;
   
   console.log(say1+say2+say3);
   console.log(say1+say2+say3);
    
```
> 결과 <br>
> ![결과이미지](images/result1.png)<br>

이 중에서 백틱(``)의 경우는 연산자 없이 한번에 작성이 가능하다.
백틱의 경우엔, 선언된 변수를 ${안에 담으면 된다.}
```javascript
   let say1= 'hello';
   let name= "고길동";
   let cha3= `둘리`;
   
   console.log(`${say1}!${name}님! 저는 ${cha3}입니다.`);
```
> 결과<br>
> ![결과이미지](images/result2.png)

문자는 다음과 같이 배열처럼 지정 위치를 선택할 수 있다
```javascript
   let jumin= '230119-212312';

   (jumin[7] === '2') ? jumin='여성':jumin='남성';
   document.write(`해당주민번호 성별은: ${jumin}`);
   
```
> 결과 <br>
>![결과이미지](images/result3.png) <br>
>![결과이미지](images/result4.png)

## Boolean
논리형의 일종으로 true,false 등의 논리값만 존재하며, 주로 긍정, 부정을 나타내는 값에 사용한다.

```javascript
   let isMarried =  false;
   (isMarried) ? 'u r married' : 'u r single';
```
>결과 <br>
>![결과이미지](images/result6.png)

## 객체형(Object)
변수 하나에 여러 종류의 데이터를 담을 수 있다.
> 예시 ) 이름, 국어, 영어, 수학에 대하여 이름, 총점, 평균 계산 후 출력
```javascript
   let info = {
      name: '둘리',
      math: 90,
      kor: 20,
      eng: 50,
      totlPnt: function(){document.write(`총점: ${this.math+this.kor+this.eng} <br>`)},
      avgs:function(){ return (this.math+this.kor+this.eng)/3 ;}
    }

   document.write(`이름: ${info.name} <br>`);
   info.totlPnt();
   document.write(`평균: ${~~info.avgs()} <br>`);
```
>결과 <br>
>![결과이미지](images/result7.png)


## 변수의 자료형
### typeof()
```javascript
typeof(10);
typeof('10');
typeof(10n);
typeof(undefined);
typeof(null);
typeof(true);
typeof(function(){});
typeof(nan = {});
```
>결과 <br>
>![결과이미지](images/result20.png)

## 자료형 변환
### 묵시적 형번환
함수와 연산자에 전달되는 값은 표현식에 적합하게 적절한 자료형으로변환됨 (묵시적형변환)
```javascript
   let sum = '10'+ 2;
    console.log(typeof (sum)+': '+sum);
```
>결과 <br>
>![결과이미지](images/result22.png)

#### 묵시적 형변환 방법 기타예시
> 기타로 사용할 수 있는 재미있는 연산자
> 1. 형변환 연산자
> ```javascript
>   let arr = '12345';
>   //아래 연산은 형변환때문에 문자로 반환함
>   [...arr].reduce((p,n)=>p+n);
> 
>   //아래 연산은 바로 형변환을 진행함
>   [...arr].reduce((p,n)=>+p + +n);
>  
> ```
>결과 <br>
>![결과이미지](images/result23.png)
> * 해당 형변환은 javascript 에서만 지원 됨




### 명시적 형변환
상황에따라 의도를 갖고 원하는 자료형으로 직접 변환하는경우도있음(명시적형변환)

```javascript
let strNum = '22';
let num = 22;
let tf = 1;

Number(strNum);
String(num);
Boolean(tf);
```

>결과 <br>
>![결과이미지](images/result21.png)

