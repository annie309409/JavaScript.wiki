# 데이터타입
## JSON
* JavaScript Object Notion의 약자
* 데이터를 저장하거나 다른 시스템으로 전송시 많이 사용하는 데이터 교환형식이다.
* 즉, 시스템에 생성된 객체를 문자열 형태로 변환해서 네트워크를 통해 다른 곳으로 전송할때 자주 사용하는 데이터 형식을 의미한다.
* 이때, 전환된 문자열에는 원하는 정보가 있는 객체의 속성을 그대로 포함되어야한다.
* 시스템 생성객체> 문자열변환> 직렬화를 통해 다른곳으로 전송할 때 사용
* 이전에 사용했던 데이터 교환 형식인 XML에 비해 적은 코드로 데이터를 정의할 수 있음
````javascript
    {
        "키":"값";
    }

````
### 직렬화/역직렬화
* stringify(직렬화) : 객체를 문자열로 변환하는 함수, 객체를 출력하거나 통신할 때 사용한다.
* 객체 내에는 toString()이라는 함수를 overriding하여 사용할 수 있지만, toSrting()의 경우엔 통신하고하자는 값들을 일일이 지정해줘야하는 단점이 있다. 따라서 직렬화를 사용하면 간단하게 작성할 수 있다. 
```javascript
    let user={
    'userid': 'avx',
    'userpw': 'ddd',
        toString(){
            return `${this.userid} <br>${this.userpw}`
        }
    }
    document.write(user+'<br>');
    
    user={
        'userid': 'avx2',
        'userpw': 'ddd2',
    }
    let json = JSON.stringify(user);
    document.write(json);
```
> 결과<br>
> ![결과이미지](./images/result124.png);

* parse(역직렬화): 문자열을 객체로 변환하는 함수, 통신받은 문자열을 편리하게 사용할 수 있다.

```javascript
    let user = '{"userid":"abcd","password":"efg"}';
    let obj= JSON.parse(user);
```
> 결과<br>
> ![결과이미지](./images/result125.png);

## CSV
* 컬럼이있는 데이터를 텍스트 형태로 저장한 파일이다.
* javascript에서 사용하려면 직렬화가 필요하기때문에 , 해당 파일을 js언어로서 컴파일하는 과정이 따로 필요하다.
```csv
    이름    국적      나이  
    고길동  한국      40
    둘리    알래스카  10000 
```

## XML
* 확장된 마크업언어로 보여짐
* 데이터보다 데코레이션이 많다는 단점이있음
* CSV에 비해서 직렬화/역직렬화는 편하지만 데이터 정의시 쓸데없는 코드가 많이 필요함
```xml
    <user>
         <userid></userid>
         <password></password>
    </user>
```