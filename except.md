# 예외처리
## 개요 
* 프로그램의 실행을 중단시키는 요인을  에러 또는 예외라고 한다.
* try-catch 문을 통해 관리할 수있다.
* 견고하게 작성- roster 프로그램 잘 작동 여부를 의미
* 프로그램을 견고하게만드는 요인> 예외처리 || 미리 발견하는 에러를 통하여 사이트를 중단 되지 않게 함

### error
* 개발자가 조치할 수 없는 시스템상의 오류이다.
* e.g.네트워크 오류, 전원차단으로 인한 오류

### except
* 개발자가 조치할 수 있는 시스템상의 오류이다.
* e.g.문법오류, 논리오류, 실행오류

## try/catch
* 예외처리를 통하여 견고한 프로그래밍을 할 수 있다.
```javascript
    try {
        예외발생_코드들;
    }catch(객체){
        예외처리_코드들;
    }
```

```javascript
    //오류발생
    document.write('프로그램시작 <br>');
    document.write(`100/abc123=${100/abc123}`);
    document.write('<br>프로그램끝');


    //예외처리 v1
    document.write('프로그램시작 <br>');
        try{
            document.write(`100/abc123=${100/abc123}`);
        }catch (e) {
            document.write('오류발생!- 알수없는 계산식입니다.');
        }
    document.write('<br>프로그램끝');


    //예외처리 v2
    try{
        document.write('프로그램시작 <br>');
        document.write(`100/abc123=${100/abc123}`);
        document.write('<br>프로그램끝');
    }catch (e) {
        document.write('오류발생!- 알수없는 계산식입니다.');
    }

```
>결과 : 예외처리v1<br>
> ![결과이미지](./images/result119.png)<br>
> 결과: 예외처리v2<br>
> ![결과이미지](./images/result120.png)

* 예외처리v2 예시가 전체 출력이 안되는이유는, 오류 발생시 바로 캐치후 다음 코드로 넘어가기때문이다.
* 따라서 예외처리는 하나씩 해주는것이 좋다.
> 예시<br>
> ![결과이미지](./images/result121.png)

## name,message,stack
* error객체의 오류를 확인할 수 있는 속성

```javascript
        try{
            document.write(`100/abc123=${100/abc123}`);
        }catch (e) {
            document.write(`오류이름: ${e.name}<br>`);
            document.write(`오류메세지: ${e.message}<br>`);
            document.write(`오류발생 추적사항: ${e.stack}<br>`);
        }
```
> 예시<br>
> ![결과이미지](./images/result122.png)

## 유형별 예외처리
* 오류 유형별로 메세지 처리를 상이하게 하고 싶으면 instanceof연산자를 사용하면 됨
* referenceError : 변수 선언관련 오류발생
* rangeError : 범위와 관련된 오류
* syntaxError : 문법과 관련된 오류
* typeError : 변수나 객체의 자료형과 관련된 오류
### instanceof
```javascript
    try{
        document.write(sayHello);
    }catch(e){
        if(e instanceof ReferenceError){
                document.write(`오류:변수나 함수를 선언하세요!`);
            }
    }
```

## 인위적 오류발생
* 특정코드에서 발생하는 오류 외에 로직이 정상적으로 수행되는 조간을 만족하지 못했을때 의도적으로 오류발생시켜
* catch블럭에서 예외처리를 하는경우가있음 
* 이때 throw을 쓰면 오류 방지가능
### throw
```javascript
    let checkAge=(age)=>{
        if(age<0 || age >=100)
            throw new RangeError;
    }
    try{
        checkAge(150);
    }catch (e) {
        if(e instanceof RangeError) document.write('나이를 올바르게 입력하세요!');
    }
```
> 예시<br>
> ![결과이미지](./images/result123.png)

