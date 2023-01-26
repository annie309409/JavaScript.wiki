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
>![결과이미지](images/result25.png)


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
>![결과이미지](images/result24.png)


### switch
* if문을 가독성있게 작성한 조건문
* switch문의
* 단, 표현식의 평가값과 일치하는 case문이 실행되더라도 break문이 없으면, switch문이 중단되지 않고 나머지 case문을 실행하게됨 - full through

```javascript
   switch (조건식){
   case  값1: 실행내용; break;
   case  값2: 실행내용; break;
   case  값3: 실행내용; break;
   case  값4: 실행내용; break;
            ⋮
   default : 기본실행내용;
}

```
```javascript
   let num =5; 
   result = '';
   
   switch (num%2){
       case 0 : result = '짝수입니다.'; break;
       case 1 : result = '홀수입니다.';break;
       default : result = '숫자가 아닙니다.';
   }
   
   console.log(result);
```
>결과 <br>
>![결과이미지](images/result30.png)

* 자바스크립트의 한정 switch에는 case에 정수형값 외 문자 및 boolean 값이 올 수 있다.
```javascript
   
   let time  = '11:47:40';
   let hour = parseInt(time.slice(0,2)) >= 12;
   
   switch (hour){
        case true: document.write('오후입니다'); break;
        case false: document.write('오전입니다');break;
        default: document.write('시간산출불가');
   }
   
   let mon = '3월';
   let months= 'january february march'.split(' ');
   
   switch (mon){
       case '1월': console.log(months[0]);break;
       case '2월': console.log(months[1]);break;
       case '3월': console.log(months[2]);break;
       default: console.log('값 없음');
   }
   
```
>결과 <br>
>![결과이미지](images/result31.png)
>![결과이미지](images/result32.png)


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
>![결과이미지](images/result29.png)


### 중첩조건문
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
>![결과이미지](images/result26.png)

### 다중조건문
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
>![결과이미지](images/result27.png)

## 반복문
* 조건을 만족하는동안 코드를 반복적으로 수행하는 문장
* js에서는 기본적으로 for, while, do~while이 지원됨
* 그 외 , for-loopm for-in 과 ES6에서 추가된 for-of가 있음

### for
* 조건식이 참일 동안 코드블록을 반복적으로 실행
```javascript
    for(초기식; 판별식; 증감식){
        반복구문
    }
```
```javascript
    // 1~10까지 정수 출력
    for(let i= 0; i<=10; i++){
        console.log(i);
    }
```
>결과 <br>
>![결과이미지](images/result33.png)

#### 무한반복(Infinite Loop)
* 반복문의 조건이 지속적으로 참이 성립될때 (== 참 거짓 판별 기준이 없을때) 발생한다.

```javascript
    for(;;){
        내용 무한반복 실행
    }   
```
>결과 <br>
>![결과이미지](images/result36.png)
+ 무한반복은 CPU 사용을 급상승하게 만드므로 조심해야할 필요가 있음

#### 중첩반복문
+ 2개 이상의 for문을 겹쳐 사용하는 방법문으로, 복잡한 작업을 반복실행할때 유용하다.
```javascript
    //10층  별 피라미드 출력
    let star = '';
    for(let i = 0 ; i<=10; i++){
        for(let j=0 ; j<=i; j++) {
            star += '*';
        }
        star += '<br>';
    }
    document.write(star);
```
>결과 <br>
>![결과이미지](images/result37.png)

#### break
* 원하는 시점에 반복문이나 코드블록에서 벗어나기위해 사용
```javascript
    let sum =0;
    for(let i = 1 ; i<=1000;i++){
        if(sum > 10000) {
            break;
        } else{
            sum += i;
        }
    }
```
>결과 <br>
>![결과이미지](images/result38.png)

>결과 <br>
>![결과이미지](images/result39.png)

#### continue
* 반복문의 코드실행을 현 지점에서 중단하고 반복문의 증감식이나 조건식으로 제어를 이동시킴
* 즉, 반복을 일시적으로 건너뛰어 다음 반복으로 넘어갈 수 있게함
```javascript
    let sum2 = 0;
    for( let i = 0; i<=1000;i++){
        if(i%5 === 0 || i%7 === 0) continue;
        sum2 += i;
    }
```
>결과 <br>
>![결과이미지](images/result40.png)



#### 초기값 활용(전역변수)
* for문 에서 초기값은 전역변수 형태로 선언하여 사용할 수도 있다.(비추: 변수 소멸이 안되기때문)
```javascript
    let sum =0;
    let  i = 0;
    for( ; i<=1000;i++){
        if(sum > 10000) {
            break;
        } else{
            sum += i;
        }
    }
    document.write(sum);


```

### while
* 조건식이 참일동안 코드블록을 실행하는 반복문
* 반복횟수를 정확히 모르고 실행할 때 사용함
* for문을 while문으로 혹은 그 반대 상황으로 변환가능
```javascript
    while(조건식){
        실행코드 및 증감식
    }
```

#### 무한반복 
* 반복문의 조건식이 true일 경우, 해당 반복문을 무한 실행함.
* 아래와 같은 예시가 while문을 주로 사용하는 예시임.
```javascript
    // 임의의 정수를 계속 입력하면 입력한 정수의 합을 계산한다.
    // 단, 0을 입력하면 실행을 중지하고 지금까지 총합을 출력
    //지금까지 입력한 모든 정수도 화면에 출력!
    let flag =false;
    let sum2 = 0;
    let bbb = '';
    let history =[];
    
    while(!flag){
        bbb = parseInt(prompt('아무거나 숫자입력 ㄱㄱ'));
        history.push(bbb);
        (bbb === 0)?flag = true:sum2+=bbb;
    }
    
    document.write(`입력한 숫자의 총 합 : ${sum2} <br>`);
    document.write(`지금까지 입력한 숫자 : ${history} <br>`);

```
>결과 <br>
>![결과이미지](images/result50.png)


#### 중첩반복
* while문은 for처럼 기초값 설정이 없기때문에 따로 중첩되는 반복문의 기초값에 대한 설정이 필요하다.
```javascript
let [p,m]= [1,1];
let gugu = '';

document.write('<h2>구구단</h2>')
while (p < 9){
    p++;
    while(m < 9){
        m++;
        gugu +=`<div style="width: 100px; float:left;">${m}X${p} =${m*p}</div>`;
    }
    gugu += '<br>';
    
    // 내부 for문에 대한 기초값 리셋 필요! 
    m=1;
}
document.write(gugu);

```
>결과 <br>
>![결과이미지](images/result49.png)



