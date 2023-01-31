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
#### 엘리먼트 출력방법-for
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
* 자바크립트는 기본 자료형을 제외한 나머지가 모두 객체이다.(key-value로 구성된 속성들의 집합)
변수 하나에 여러 종류의 데이터를 담을 수 있다.
* 따라서, 객체는 데이터를 의미하는 속성과 데이터를 참조하고 조작하는 동작을 의미하는 메서드(객체 안의 함수)로 구성할 수 있음 

### 속성(Property)
* 키와 값으로 구성된 객체의 주된 구성요소

* 바로 선언하는 방법
```javascript
let person ={
    name : '혜교',
    email :'abc@abs.com',
    phone : '123-456-789'
}
```
>결과 <br>
>![결과이미지](images/result69.png)


* object 생성자를 이용한 객체 생성
* 생성자를 이용한 객체생성이 더 추천됨 (속성의 구성을 다 알 수없을때 주로 사용)
```javascript
let person = new Object();
    person.name = '혜교';
    person.email ='abc@abs.com';
    person.phone = '123-456-789';

```
>결과 <br>
>![결과이미지](images/result70.png)

#### value접근방법-반복문
* 객체속성에 접근하거나 다룰려면 객체명.키이름 형식으로 사용하거나 
* 객체명[키이름]형식으로 사용한다.

```javascript
let person = new Object();
    person.name = '혜교';
    person.email ='abc@abs.com';
    person.phone = '123-456-789';
    
    console.log(person.name);
    console.log(person.email);
    console.log(person.phone);
    console.log(person['name']);
    console.log(person['email']);
    console.log(person['phone']);

```
>결과 <br>
>![결과이미지](images/result71.png)



#### 객체의 모든속성 접근하기
##### for-in
```javascript
let person ={
    name : '혜교',
    email :'abc@abs.com',
    phone : '123-456-789'
}

    for(let prop in person){
    console.log(prop,person[prop]);
}

```
>결과 <br>
>![결과이미지](images/result72.png)

### 객체형태 
* 객체의 요소로 객체 또는 함수를 포함시킬 수 있다. 이때, 포함된 함수가 메서드이다.

> 예시 ) 이름, 국어, 영어, 수학에 대하여 이름, 총점, 평균 계산 후 출력
```javascript
    let info =new Object();
        info.name= '둘리';
        info.math= 90;
        info.kor =20;
        info.eng= 50;
        info.totlPnt= function(){console.log(`총점: ${this.math+this.kor+this.eng}`)};
        info.avgs=function(){ return (this.math+this.kor+this.eng)/3 };
    

        console.log(`이름: ${info.name} `);
        console.log(info.totlPnt());
        console.log(`평균: ${~~info.avgs()}`);
```
>결과 <br>
>![결과이미지](images/result7.png)

### this
* 같은 객체에서는 this를 이용하셔 자신이 사용한 객체를 사용할 수 있다.
```javascript
    let info = new Object();
    info.name = '고길동';
    info.personality ='능력있는';
    info.age= 40;
    info.pr = function(){
        console.log(`${this.name}은 ${this.personality + this.age}대 이다. `)
    }
    
    info.pr();

```
>결과 <br>
>![결과이미지](images/result73.png)

### Set
* 배열과 유사한 자료구조이다.
* 배열은 저장순서를 기억하고 중복값을 허용하지만, set은 중복값을 허용하지 않는다.
#### value추가방법-add
* set에서는 add를 사용한다. (배열의 push와 동일)
```javascript
    let nums = new Set();
    nums.add(1);
    nums.add(2);
    nums.add(3);
    nums.add(4);
    nums.add(5);
    nums.add(5);
    nums.add(5);
    nums.add(5);
    
    let numArr = new Array();
    numArr.push(1);
    numArr.push(2);
    numArr.push(3);
    numArr.push(4);
    numArr.push(5);
    numArr.push(5);
    numArr.push(5);
    numArr.push(5);

```
>결과 <br>
>![결과이미지](images/result75.png)
>![결과이미지](images/result76.png)

#### value출력방법-반복문 
* set에서는 for of를 사용하여  value에 접근하는것이 좋다.
```javascript
    let nums = new Set();
    nums.add(1);
    nums.add(2);
    nums.add(3);
    nums.add(4);
    nums.add(5);
    nums.add(5);
    nums.add(5);
    nums.add(5);
    
    for(let i=0; i<nums.size; i++){
      console.log(nums[i]);
    }
    for(let i in nums){
      console.log(nums[i]);
    }
    for(let i of nums){
      console.log(i);
    }
```
>결과 <br>
>![결과이미지](images/result7

### Map
 * 키와 값으로 데이터를 저장하는 object와 유사한 자료구조 이나, 
 * Object와는 다르게 속성만 포함할 수 있다. (검색속도가 다른것에 비해서 빠름)
```javascript
    let person = new Map();
        person.set('name','둘리');
        person.set('age',1545454);
        person.set('email','hoihoi@icecatle.com');
    

```
>결과 <br>
>![결과이미지](images/result78.png)

#### value추가방법-set
```javascript
    let person = new Map();
        person.set('name','둘리');
        person.set('age',1545454);
        person.set('email','hoihoi@icecatle.com');
    

```
>결과 <br>
>![결과이미지](images/result78.png)

#### vlaue출력방법-get
* map을 출력하는 방법은 get을 사용하는 방법밖에 없다.
```javascript
 let person = new Map();
        person.set('name','둘리');
        person.set('age',1545454);
        person.set('email','hoihoi@icecatle.com');

        console.log(person);
        console.log(person['name']);
        console.log(person.name);
        console.log(person.get('name'));

```
>결과 <br>
>![결과이미지](images/result79.png)

#### value출력방법-반복문
* map에서는 foreach문을 사용하여 객체에 접근하는 것이 좋다.
```javascript
   let person = new Map();
        person.set('name','둘리');
        person.set('age',1545454);
        person.set('email','hoihoi@icecatle.com');

        for(let i =0 ; i<person.size; i++){
           console.log(person.get(i));
        }
        
        for(let i in person){
           console.log(i);
        } 
        
        for(let i of person){
           console.log(i);
        }
       
        person.forEach((v,k)=>{
            console.log(`키값 :  ${k} / value값 : ${v}`)
        })

```
>결과 <br>
>![결과이미지](images/result80.png)


### 객체 사용하기
* 객체는 아래와 같이 함수(매서드)를 저장하여 사용할 수 있다.
* 그러나, 하단의 방법은 해당 오브젝트에 자료가 추가될때마다 함수가 로딩되는 단점이 발생한다. 
```javascript
    // 성적처리 프로그램 v4
    // 이름, 국어, 영어, 수학을 입력받아
    //  총점, 평균, 학점을 계산한 뒤 결과 출력
    // 단, 학생이름과 성적은 SungJuk이라는 객체에 저장
    //  SungJuk 객체 안 computeSungJuk메서드에 매개변수를 전달하여
    //  총점, 평균, 학점을 처리하고
    //  SungJuk객체의 showSungJuk이라는 함수를 이용하여 처리결과 반환
    
    let SungJuk = new Object();
        SungJuk.name ='둘리';
        SungJuk.kor = 80;
        SungJuk.eng = 70;
        SungJuk.math = 90;
        SungJuk.computeSungJuk = function(){
                let grade  = [];
                let total  =  parseInt(this.kor) + parseInt(this.eng) + parseInt(this.math);
                let avg  =  ~~(total/3);
                    switch (avg/10){
                    case 10:  grade  = '수'; break;
                    case 9:  grade  = '수'; break;
                    case 8:  grade  = '우'; break;
                    case 7:  grade  = '미'; break;
                    case 6:  grade  = '양'; break;
                    default :  grade  = '가';
                    }
                return grade;
        }
        SungJuk.showSungJuk = function(){
                return  `이름 : ${this.name} <br> 수학점수 : ${this.math} <br>영어점수 : ${this.eng} <br>국어점수 : ${this.kor} <br>총점 : ${this.total} <br>평균 : ${this.avg} <br>학점 : ${this.grade} <br>`
        }
    SungJuk.showSungJuk();
```

* 따라서, 다음과 같이 데이터용 객체를 따로 두고, 개별함수를 사용하는것이 좋다.
```javascript
    let SungJuk2 = new Object();
    SungJuk2.name ='둘리';
    SungJuk2.kor = 80;
    SungJuk2.eng = 70;
    SungJuk2.math = 90;
    SungJuk2.total = 0;
    SungJuk2.avg = 0;
    SungJuk2.grade = '';
    
    // 데이터오브젝트와 별개로 관리하는 것이 좋음 
    // 이렇게 하는 이유는 데이터 객체가 만들어질때마다 함수가 다시 만들어지기때문
    // 또한, 협업을 위해서 모듈단위로 나눠 담아서 사용하는것이 좋음
    let computeSungJuk =(sj)=>{
        sj.total = sj.math + sj.kor + sj.eng;
        sj.avg =  ~~(sj.total/3);
        switch (sj.avg/10){
            case 10:  sj.grade  = '수'; break;
            case 9:  sj.grade  = '수'; break;
            case 8:  sj.grade  = '우'; break;
            case 7:  sj.grade  = '미'; break;
            case 6:  sj.grade  = '양'; break;
            default :  sj.grade  = '가';
        }
        return sj.grade;
    }
    
    // 매개변수에 전체 객체를 전달해서 사용
    let showSungJuk = (sj)=>{
        return  `이름 : ${sj.name} <br> 수학점수 : ${sh.math} <br>영어점수 : ${sj.eng} <br>국어점수 : ${sj.kor} <br>총점 : ${sj.total} <br>평균 : ${sj.avg} <br>학점 : ${sj.grade} <br>`
    }
    
    computeSungJuk(SungJuk2);
    showSungJuk(SungJuk2);
```


