# 자바스크립트 자료구조
* 데이터를 구조적으로 표현하는 방식과 이를 구현하는데 필요한 알고리즘을 논하는이론
* 즉, 데이터를 효율적으로 다룰 수 있게 도와주는 데이터 보관방법과 데이터관련 연산집합체
## 배열(Array)
* 동일한 자료형의 자료를 여러개 저장하기 위한 순차 자료구조
* 데이터의 입력순서를 기준으로 인덱스 번호가 있음(0부터 시작)
```javascript
let dooli = ['둘리','또치','고길동','마이콜','희동이'];
dooli[3];
```
>결과 <br>
>![결과이미지](images/result42.png)

### 엘리먼트출력
#### 엘리먼트출력-for
* 배열의 각 엘리먼트를 출력하기위해 반복문 사용
```javascript
let dooli = ['둘리','또치','고길동','마이콜','희동이'];
    for(let i = 0; i<dooli.length; i++){
        console.log(dooli[i]);
    }
```
>결과 <br>
>![결과이미지](images/result41.png)

#### 엘리먼트출력-for in
* 배열의 각 엘리먼트의 인덱스 값을 출력
```javascript
let dooli = ['둘리','또치','고길동','마이콜','희동이'];
    for(let i in dooli){
        console.log(i);
    }
```
>결과 <br>
>![결과이미지](images/result46.png)

#### 엘리먼트출력-for of
* 배열의 각 엘리먼트의 값을 출력
```javascript
let dooli = ['둘리','또치','고길동','마이콜','희동이'];
    for(let i of dooli){
        console.log(i);
    }
```
>결과 <br>
>![결과이미지](images/result47.png)



### 엘리먼트추가
#### 엘리먼트추가-push
* 빈 배열을 생성한 후 엘리먼트를 추가한다.
```javascript
    let arr =[];
    for(let i = 0; i<=5; i++){
        arr.push('희동이 동생'+(i+1));
    }
```
>결과 <br>
>![결과이미지](images/result43.png)

### 배열크기
#### 배열크기-length
* 배열의 전체 크기를 알수있음
```javascript
let dooli = ['둘리','또치','고길동','마이콜','희동이'];
dooli.length;
```
>결과 <br>
>![결과이미지](images/result45.png)

### 기타-배열인식
* 문자열은 배열처럼 index값으로 하나씩 찾아낼 수 있다.
```javascript
    let onul = '오늘은 짜장면 먹는날.'
    onul[0]+onul[1];
```
>결과 <br>
>![결과이미지](images/result44.png)



## 객체(Object)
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

