# javascript

4. [자바스크립트 제어문](#자바스크립트-제어문)
    1. [조건문](#조건문)
        1. [if](#if)
        2. [if~else](#else)
    2.





# 자바스크립트 제어문
## 조건문
* 특정 조건에 대한 만족여부에따라 실행할코드를 결정하는기능
* 크게 if와 switch 문이 있음
```javascript
   if(Boolean 표현식){
        실행
   }
   
   switch(값){
      case 값 : 실행;
      break;
      defualt : 기본실행값;
   }

```

### 코드블록
* 0개 이상의 명령문을 중괄호로 묶은것.
* 블록은 단독으로 사용가능하나 일반적으로 제어문, 함수사용 시 사용
```javascript
   {
      console.log(`<b>hello, code block!</b>`);
   }  //코드블록, 블록
```

### if
* 조건을 만족할때만 지정한 코드블록을 실행한다.
```javascript
   //점수가 60점 이상이면 합격을 출력
    let jumsu = 60;
    if(jumsu >= 60){
        console.log('합격');
    }
```
>결과 <br>
>![결과이미지](img/result25.png)


### else
* 조건을 만족하면 if아래의 코드블록을 실행하고, 만족하지 않을경우 else 아래의 코드블록을 실행한다.
```javascript
   if(조건식){
       참일때 실행
   }else{
       거짓일때 실행
   }
```

```javascript
   //점수가 60점 이상이면 합격을 출력
    let jumsu = 60;
    if(jumsu >= 60){
        console.log('합격');
    }else{
        console.log('불합격');
    }
```
>결과 <br>
>![결과이미지](img/result24.png)


### 조건식의 조건
* false, 0 , undifined, null, NaN, 빈문자열등은 조건식에서 거짓으로 취급한다.
```javascript
let bTest = true;
    bTest = null;
   if(!bTest){
       console.log('거짓입니다.');
   }
```
>결과 <br>
>![결과이미지](img/result29.png)


## 중첩조건문
* if나 else안에 또다른 if나 else를 추가하는것
* 단점: 가독성이 떨어지므로 코드의 사용 자제
```javascript
    // 특정년도의 윤년여부를 출력 v2
    // 조건1 : 4로 나누어 떨어짐
    // 조건2 : 4로 나누어 떨어지고 100으로도 나눠 떨어지면 평년
    // 조건3 : 400으로 나눠떨어지면 윤년
   
    year = parseInt(prompt('년도를 입력해주세요'));
    let result2 = `${year}- 평년입니다.`;
    if(year % 4 === 0){
        if( year % 100 !=0){
        result2=`${year} - 윤년입니다.`;
        }else{
        result2=`${year} - 평년입니다.`;
        }
    }else{
        if(year % 400 ===0){
            result2=`${year} - 윤년입니다.`;
        }else{
            result2=`${year} - 평년입니다.`;
        }
    }
   
    document.write(result2);
```
>결과 <br>
>![결과이미지](img/result26.png)

## 다중조건문
* 다중조건에 대한 만족여부에 따라 if ~ else if ~ else 형식으로 사용.
```javascript
// 평균점수에 따라서 수우미양가 결과를 출력하는 학점 계산기
    let avg = prompt('학점을 입력해주세요!');
    let sco = '';

    if(avg>=90 && avg <= 100 ) {sco='수'}
        else if(avg >= 80){sco='우'}
        else if(avg >= 70 ){sco='미'}
        else if(avg >= 60 ){sco='양'}
        else if( avg >= 0) {sco='가'}
        else{ sco='학점 산출 불가! 각 과목별 점수는 100점이하 및 숫자로만 입력해주세요!';}

    document.write(sco);
```
>결과 <br>
>![결과이미지](img/result27.png)
