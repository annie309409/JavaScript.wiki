# 객체지향(OOP)
* 객체지향프로그래밍 ? : 현실의 객체를 모방한 프로그래밍이다.
* 절차지향>객체지향>함수기반순으로 작업내용이 발전해왔다.
* 객체는 객체를 나타내는 속성과 작업을 처리하는 함수로 나눠진다.
* 클래스는 거푸집처럼 똑같은 결과물을 만들기위한 틀이라고 보면 된다.

## 개요
* OOP는 객체를 기반으로 프로개름을 설계하는 방식을 의미한다.
* 프로그램을 단순히 데이터(변수)와 처리방법(함수)으로 나누는 것 보다 하나의 객체에 모두 담아두고 , 이들의 상호작용으로 프로그래밍하는 방식을 의미한다.
* 이러한 OOP에서 객체를 생성하기 위한 가장 기본적인 요소가 [클래스](#클래스)이다.

## 객체형 데이터
* 해당내용은 [자바스크립트 자료구조](https://github.com/annie309409/JavaScript/wiki/DatastJS#객체(Object))에 정리되어 있다.

## 클래스
* 특정 객체를 생성하기 위해 변수와 메서드를 정의하는 일종의 '틀'로, 상태(변수)와 행위(메서드)로 구성되어있다.
```javascript
    class 붕어빵메이커{
        conststructor(재료, 굽는시간, 굽는방법){
            재료, 굽는시간, 굽는방법
        },
        setter/ getter,
        method(){
            굽는행위
        }
    }
    
    // 재료 세팅부분
    let 붕어빵1 = 붕어빵메이커(슈크림, 1시간, 치익);
    let 붕어빵2 = 붕어빵메이커(팥, 3시간, 치이이익);
    
    // 행위 부분 
    붕어빵1.method();
    붕어빵2.method();
```
### 생성자(constructor)
* 클래스 내 멤버변수에 값을 초기화하는 특별한 함수
```javascript
    class hello{
        // 멤버변수 선언 X
        // msg = '';
        // 생성자
        constructor(msg) {
            //생성자에서 사용하면, 멤버변수를 선언한것과 같음 (this.으로 구분);
            //외부에서 값을 넣어주면 변수를 선언하는것에 사용함
            this.msg=msg;
        }
        //함수
        sayHi(){
            document.write(`hello,${this.msg} <br>`);
        }
    }

    let say1 =  new hello('java');
    say1.sayHi();
    let say2 =  new hello('html');
    say2.sayHi();
    let say3 =  new hello('css');
    say3.sayHi();

```

#### 사용목적
```javascript
     class info{
            constructor(id,pw,email) {
                this.id = id;
                this.pw = pw;
                this.email = email;
            }
        }
    
    let info1  =  new info('dooli','12345','dooli@gogildong.com');
    let info2  =  new info('ttochi','12345','toochi@gogildong.com');
    let info3  =  new info('douner','12345','douner@gogildong.com');
```
> 결과 <br>
> ![결과이미지](./images/result82.png)

### 캡슐화(정보은닉)
* 생성자를 사용하지 않고 캡슐화(정보은닉)하여 객체의 값을 초기화 할 때 사용한다.
* 캡슐화 :  객체에 선언된 변수나 함수가 아무렇게나 접근하지 못하게 하고 정해진 함수를 통해서만 접근하도록 은닉화 하는 것을 의미한다. 

#### 정보 은닉방법 
* 정보를 은닉하는 방법은 다음과 같다.
* 예시와 같이 일반 변수와 protected변수는 바로 접근이 가능하나 private 변수는 접근이 불가능하다.
```javascript
    class info{     _
        id = ''; 
        #pw = ''; //#은 private 속성으로 선언     
        _email = ''; //_는 protected 속성으로 선언
        _name = '';
    }
    
    let infomaiton = new info();
    infomaiton.id = 'dooli';
    //오류발생
    infomaiton.#pw = '12345';
    infomaiton._email ='dooli@gogildong.com';
    infomaiton._name = '둘리';
    
```
> 결과 <br>
> ![결과이미지](./images/result83.png)

### setter/getter
* 객체에 선언된 변수 혹은 하무를 정햐진 함수를 통해서만 접근되게 하는데,
* write-only : setter, read-only: getter로 나뉜다.
* 경우에따라 setter혹은 getter만 만들어 쓰기도 함

#### setter
* 은닉화된 데이터에 접근하여 값을 세팅(write only)
* 위의 예시에서 보앗 듯 prvate변수는 접근후 세팅이 불가능하므로, set을 사용하며, 방법은 두 가지가 있다.
##### 함수 
* 함수를 통해 은닉변수 접근 및 데이터 세팅을 할 수 있다.
* 다른 함수와 차별점을 두기 위하여 이름을 set변수명으로 하되, 변수명의 첫글자는 대문자로 한다.
```javascript
    class info{    
        id = ''; 
        #pw = ''; //#은 private 속성으로 선언     
        _email = ''; //_는 protected 속성으로 선언
        _name = '';
        setPw(pw){
            this.#pw=pw;
        }
    }
    
    let inform = new info();
    inform.setPw('12345');

```
> 결과 <br>
> ![결과이미지](./images/result84.png)

##### set name
* set함수를 통해 은닉변수 접근 및 데이터 세팅을 할 수 있다.
* set 변수명을 입력하면 된다.
* 일반함수보다 사용에 대한 정확도가 올라가므로 해당 함수를 사용하는것이 권고된다.
* 하나의 함수에 하나의 매개값만 허용된다. 

```javascript
    class info{    
            id = ''; 
            #pw = ''; //#은 private 속성으로 선언     
            _email = ''; //_는 protected 속성으로 선언
            _name = '';
            
            set pw(pw){
                this.#pw=pw;
            }
    }
    
    let inform = new info();
    inform.pw='12345';

```
> 결과 <br>
> ![결과이미지](./images/result85.png)


#### getter
* 은닉화된 데이터에 접근하여 값을 읽어옴(read only)
#### 함수
* 함수사용을 통하여 은닉 값에 read-only 로 접근할 수 있다.
* 다른 함수와 차별점을 두기 위하여 이름을 get변수명으로 하되, 변수명의 첫글자는 대문자로 한다.
```javascript
    class info{    
        id = ''; 
        #pw = ''; //#은 private 속성으로 선언     
        _email = ''; //_는 protected 속성으로 선언
        _name = '';
        setPw(pw){
            this.#pw=pw;
        }
        getPw(){
            return this.#pw;
        }
    }
    
    let inform = new info();
    inform.setPw('12345');
    console.log(inform.getPw());

```
> 결과 <br>
> ![결과이미지](./images/result86.png)

#### get name
* get함수를 통해 은닉변수 접근 및 데이터 세팅을 할 수 있다.
* get 변수명을 입력하면 된다.
* 일반함수보다 사용에 대한 정확도가 올라가므로 해당 함수를 사용하는것이 권고된다.
```javascript
    class info{    
        id = ''; 
        #pw = ''; //#은 private 속성으로 선언     
        _email = ''; //_는 protected 속성으로 선언
        _name = '';
        set pw(pw){
            this.#pw=pw;
        }
        get pw(){
            return this.#pw;
        }
    }
    
    let inform = new info();
    inform.pw='12345';
    console.log(inform.pw);

```
> 결과 <br>
> ![결과이미지](./images/result87.png)

### instanceof
* 어떤 객체가 특정 클래스에 속하는지 여부를 알 수 있다.


### overriding 
* 부모에서 상속받은 클래스를 다시 정의하는것을 의미한다.
* 아래의 예시는 모든 클래스의 상위요소엔 toString(){}이라고 하는 함수가 이미 존재하기때문에 overriding이 성립한다.
```javascript
    //overriding
    class child{
        toString(){
            //재정의
        }
    }
```
> 결과 <br>
> ![결과이미지](./images/result88.png)


### static function(){}
* 클래스를 new 클래스명()
* 소스코드 실행전  > static
* 실행시점에 객체시점 > new > 실행되어서야 나오면 느리다는 단점이있음
* static일때: DAO,utill 등은 미리 생성해 놓고 작업필요
* static아닐때: 사용자가 필요할때 (VO와 같은 데이터 파일)

## 클래스 사용방법 
* 클래스를 사용할때는 앞으로 다음과 같은 규칙을 준수해서 사용한다.

### 데이터 저장용 클래스
```javascript
    class 클래스명{
    #정보 은닉용 변수1;
    _정보 은닉용 변수2;
    
    constructor(매개변수1,매개변수2){
        this.#정보 은닉용 변수1= 매개변수1;
        this._정보 은닉용 변수2= 매개변수2;
    }
    
    set 은닉변수1(매개변수1){this.#정보 은닉용 변수1= 매개변수1;}
    get 은닉변수1(){return this.#정보 은닉용 변수1;}
    set 은닉변수2(매개변수2){this.#정보 은닉용 변수2= 매개변수2;}
    get 은닉변수2(){return this.#정보 은닉용 변수2;}
    }
```
#### toString
* 특정 값이 고정적으로 반환되어야 한다면, toString을 통해서 데이터 저장용 클래스에 미리 만들어 놓는것이 좋다.
```javascript
        class glad {
            #name = '';
            #glad = '';
            constructor(name,glad){
                this.#name = name;
                this.#glad = glad;
            }
            set name(name){
                this.#name=name;
            }
            get name(){
                return this.#name;
            }
            set glad(glad){
                this.#glad=glad;
            }
            get glad(){
                return this.#glad;
            }
            toString(){
                return `${this.#name}, ${this.#glad}!`
            }
        }
    
    let heyho = new glad('호빵맨','안녕!!');
    document.write(heyho);
```
> 결과 <br>
> ![결과이미지](./images/result104.png)



### 함수용 클래스
* 함수용 즉, 실행용 클래스와 데이터 저장클래스는 명백하게 구분되는것이 좋다.

```javascript
    class glad {
        #name = '';
        #glad = '';
        constructor(name){
            this.#name = name;
        }
        set name(name){
            this.#name=name;
        }
        get name(){
            return this.#name;
        } 
        set glad(glad){
            this.#glad=glad;
        }
        get glad(){
            return this.#glad;
        }
        toString(){
            return `${this.#name}, ${this.#glad}!`
        }
    }
    
    class person{
        static who(glad){
            if (glad.name == '호빵맨'){ 
                glad.name='호빵맨!'; 
                glad.glad='안녕!🔆'; 
            } else{
                glad.name='세균맨!!';
                glad.glad='치이이이익!💨';
            } 
        }
    }
    
    let chr =  new glad('세균맨');
    person.who(chr);
    document.write(chr);
```

> 결과 <br>
> ![결과이미지](./images/result102.png)
