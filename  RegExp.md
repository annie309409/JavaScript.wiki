# 정규표현식(Regular Expression)
## 개요
* 문자열에 포함된 문자조합(패턴)을 찾거나 대체하기위해 사용하는 표현식으로 
* 주로 사용자가 입력한값이 어떤조건을 만족하는지 검사할때 사용한다.
* e.g. 이메일, 전화번화, 아이디/비밀번호 등 검사 

## 작성방법 
* 정규식은 /로 감싸는 정규식 리터럴 사용 및 RegExp하는 객체의 생성자를 사용하는 방법이있다.

### 정규식 리터럴 사용법 
* 표현식.exec: 정규식을 통해 문자열 패턴을 찾고 배열을 반환한다.
* 표현식.test: 대응하는 문자열안자 여부를 검사한다.
* 문자열.match: 정규식에 대응하는 문자열을 찾고 배열로 반환한다.
```javascript
    const re = /world/;
    let str = 'hello,world!world!';
    console.log(re.exec(str));
    console.log(re.test(str));
    console.log(str.match(re));

```
>결과<br>
> ![이미지](./images/result126.png)
>
### 정규표현식 플래그 
* 표현식 수행시 추가적인 작동방식을 지정하기 위해 플래그를 사용할 수 있다.
* g: 문자열 전체 범위내 찾음 , i: 대소문자 구분없이 찾음 , m: 여러줄로 구성된 문자열에서 패턴을 검색
```javascript
    const rei = /world/i;
    const re = /world/;
    let str = 'hello,WorLd!wOrld!';
    console.log(rei.exec(str));
    console.log(re.exec(str));
    console.log(rei.test(str));
    console.log(str.match(rei));
```
>결과<br>
> ![이미지](./images/result127.png)


## 정규표현식 패턴문자 
* 정규식에서 사용가능한 패턴 문자들을 조합하면 단순 문자열 뿐만 아니라 복잡한 문자열 패턴을 찾을 수 있다.
* 더 많은 내용은 [여기](https://regexlib.com/CheatSheet.aspx)에서 확인 가능하다.

| 표현식   | 설명                 | 예시|
|-------|--------------------|---|
| .     | 임의의 문자 하나          | . (각각의 임의 문자)
| ^     | 문**자열의 시작            | ^a (a로 시작하는 문자)
| $     | 문자열의 끝             | a$ (a로 끝나는** 문자)
| []    | 임의의 문자 중 개별 문자 그룹  | \[258](2,5,8을 포함하는 문자)
| \[^]  | 지정 문자들을 제외한 나머지 문자 | \[^258] (2,5,8을 제외하는 문자)
| -     | 문자들의 범위 지정         | \[a-y] (a~y범위의 문자)
| ¦     | 여러 패턴 중 하나 선택      | 123¦가나다 (123을 포함하거나 가나다를 포함한 문자)
| *     | 특정패턴 0회이상 반복 | \[0-9]* (1부터~9까지의 숫자 패턴이 0번 이상인 문자)
| +     | 특정패턴 1회이상 반복 | \[0-9]+ (1부터~9까지의 숫자 패턴이 1번 이상인 문자)
| ?     | 특정패턴 0회 또는 1회 이상 반복
| {m}   | 특정 패턴이 n회 반복 | \[1-9]{3} (1~9까지의 숫자가 3번 반복)
| {n,m} | 특정 패턴이 최소n ~ 최대m회 반복 | \[1-9]{3,5} (1~9까지 숫자가 최소3~최대5번 반복)



## 사용예시
* regexpression이 잘 작동하는지 디버그 하기가 힘들다면 아래의 사이트를 통해 디버그할 수 있다.
* https://regex101.com/

### 아이디패턴
* 아이디는 문자로 시작하고 길이는 최소 6자 최대 15자 이하 _,소문자,숫자,- 등을 사용
```javascript
    const re = /^[a-z0-9-_]{6,15}$/;
    let userid =[];
    userid.push('abcd12345');
    userid.push('A22ABC45');
    userid.push('xz254245ZZZ');
    userid.push('123abc');
    userid.push('123abcdsklfjsdlfklsdkflsdkfksdl');
    
    userid.forEach(e=>{
        (re.test(e))? document.write(`통과된값:${e}<br>`):document.write(`통과되지 않은값:${e}<br>`);
    });

```
>결과<br>
> ![이미지](./images/result128.png)



### 이메일패턴
* 이메일주소는 소문자,숫자,_,-등을 사용하고 @를 반드시 포함한다. 도메인은 최소 2~3자만 허용
```javascript
    const re1 = /^[a-z0-9_-]+@[a-z0-9]+\.[a-z\.]{3,5}$/;
    let email=[];
    
    email.push('abc123@xyz987.com');
    email.push('abc123@abc123.cosadsadasdas.kr');
    email.push('abc123@xyz987.co.kr');
    email.push('aSSS123@xyz987.co.kr');
    email.push('aSSS123@xyz987.co.jp.uk.kr');
    email.push('sdfsdfdsfsdf@xyzsdfsdfsdfsdf987.co.kr');
    email.push('sdfsdfdsfsdf@xyzsdfsdfsdfsdf987.co.uk');
    email.push('sdf.comommommm');
    
    email.forEach(e=>{
        (re1.test(e))? document.write(`pass:${e}<br>`):document.write(`fail:${e}<br>`)
    })
```
>결과<br>
> ![이미지](./images/result129.png)

### 전화번호 패턴
* 국번은 2~3자리이고 지역번호는 3~4자리 나머지는 4자리이다.
```javascript
    const tel2 = /^0[1-9]{1,2}-[0-9]{3,4}-[0-9]{4}$/;
    let ph2 = [];
    
    ph2.push('010-2613-0742');
    ph2.push('123-456-789');
    ph2.push('02-456-7899');
    ph2.push('011-00000-000000');
    ph2.push('018-0345-67204');
    ph2.push('016-777-7179');
    
    ph2.forEach(e=>{
        (tel2.test(e))? document.write(`pass:${e}<br>`):document.write(`fail:${e}<br>`)
    });

```
>결과<br>
> ![이미지](./images/result130.png)

### 휴대폰번호 패턴
* 휴대폰번호는 010 011 016 017 018 019중 하나, 지역번호 3~4자리, 나머지는 4자리구성
```javascript
    const tel = /^01[06817]-[0-9]{3,4}-[0-9]{4}$/;
    let ph = [];
    ph.push('010-2613-0742');
    ph.push('123-456-789');
    ph.push('011-00000-000000');
    ph.push('018-0345-67204');
    ph.push('016-777-7179');

    ph.forEach(e=>{
        (tel.test(e))? document.write(`pass:${e}<br>`):document.write(`fail:${e}<br>`);
    });

```
>결과<br>
> ![이미지](./images/result131.png)
