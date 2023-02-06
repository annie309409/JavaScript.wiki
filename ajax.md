# JavaScript Ajax
## 개요
* 브라우져에서 웹페이지를 요청하거나 링크를 클릭하면 필연적으로 화면갱신이 발생한다.
* 화면 갱신은 서버로부터 웹페이지가 반환되면 화면 전체가 갱신된다.
* 이때, 페이지 일부만 갱신하고도 동일한 효과를 볼수있게 하는 기술이 AJAX이며, 데스크탑 프로그램과 동일한 사용자 경험을  제공받을 수 있다.

## 실행순서1(옛날방식)
### XMLHttpRequest
* Ajax를 위한 핵심라이브러리
* MS가 IE4에 포함시켜 발표했던 기술이 시초가 되었다.
```javascript
// 1.비동기 요청을 위한 ajax 객체생성
let req = new XMLHttpRequest();
```
### open
* 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술 : open(요청방식,요청url)
```javascript
    // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술
    req.open('get','./server/sayHello.txt');
```
### responseType
* 만약, 가져오는데이터가 txt형식이 아닌 json형식이라면 다음과 같이 설정 해야한다.
* 혹, 그대로 .txt파일에서 가지고오고 싶다면 [json역직렬화](https://github.com/annie309409/JavaScript/wiki/json#직렬화/역직렬화)가 필요하다.
```javascript
    // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술
    req.open('get','./server/sayHello.json');
    
    req.responseType='json';
    // 3.실제 요청전송
    req.send();
```

* 역직렬화 예시
```javascript
 // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술
    req.open('get','./server/sayHello.txt');
    
    // 역직렬화
    let dt =  JSON.parse(req.response);
    
    // 3.실제 요청전송
    req.send();
    
```
### send
* 실제 요청을 전송한다.
```javascript
    // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술
    req.open('get','./server/sayHello.txt');
    
    // 3.실제 요청전송
    req.send();
```
### onreadystatechange
* 처리후 콜백함수
#### 응답결과
##### 클라이언트 요청상태코드
* readystate : 0 - open 호출 이전
* readystate : 1 - open 호출 완료
* readystate : 2 - send 호출 완료
* readystate : 3 - 서버 응답 준비중
* readystate : 4 - 서버 응답 완료
##### 서버의 처리코드
* req.status : 200 - '정상 처리' 응답
* req.status : 404 - '찾는 데이터 없음' 응답
* req.status : 500 - '코드 오류 비정상 종료' 응답


```javascript
    // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    // 4. 콜백함수
    req.onreadystatechange=(e)=>{
        if(req.readyState==4 && req.status==200){
            let msg = document.querySelector('.msg');
        }else{
            console.log('error: '+req.readyState);
            console.log('error: '+req.status);
        }
    }
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술 
    req.open('get','./server/sayHello.txt');
    // 3.실제 요청전송
    req.send();
```
### response
* 응답받은 파일의 내용을 들고온다.
* 이때, responseText는 응답받은 파일의 텍스트 내용을 들고온다.
```javascript
    // 1.비동기 요청을 위한 ajax 객체생성
    let req = new XMLHttpRequest();
    // 4. 콜백함수
    req.onreadystatechange=(e)=>{
        if(req.readyState==4 && req.status==200){
            let msg = document.querySelector('.msg');
            // 5. 서버로부터 응답받은 텍스트를 지정한 요소내에 출력
            msg.textContent = req.responseText;
        }else{
            console.log('error: '+req.readyState);
            console.log('error: '+req.status);
        }
    }
    // 2. 서버에 데이터를 요청하기 위해 요청방식과 대상이 있는 url 기술 : open(요청방식,요청url);
    req.open('get','./server/sayHello.txt');
    // 3.실제 요청전송
    req.send();
```


### 예시
* 아이디를 모은 외부페이지(json , text)에서 이미 존재하는 아이디 값에 대한 중복을 체크한다.
```html
<h2>아이디 중복검사</h2>
<div>
    <input type="text" id="userid" value="">
    <button type="button" id="checkbtn">아이디 중복검사</button>
    <button type="button" id="check2btn">아이디 중복검사2</button>
</div>
<p id="msg2"></p>
<script>
    let userid = document.querySelector('#userid');
    let checkbtn = document.querySelector('#checkbtn');
    let check2btn = document.querySelector('#check2btn');
    let msg2 = document.querySelector('#msg2');

    let isExist=(id)=>{
        if(id.includes(userid.value)){
            msg2.textContent = '중복 아이디입니다.'
            msg2.style.color='red';
        }else{
            msg2.textContent = '사용가능한 아이디입니다.'
            msg2.style.color='black';
        }
    }

    let isExist2=(id)=>{
        let uid  = JSON.parse(id);
        let ids = [];
        uid.forEach(e=>{
            ids.push(e.userid);
        });
        isExist(ids);
    }

    checkbtn.addEventListener('click',()=>{
        let req = new XMLHttpRequest();
        req.open('get','./server/member.json');
        req.responseType='json';
        // req3.responseType='json';
        req.send();
        req.onreadystatechange=()=>{
            if(req.readyState===4 && req.status===200){
                isExist(req.response.userid);
            }
        }
    });


    check2btn.addEventListener('click',()=>{
        let req = new XMLHttpRequest();
        req.open('get','./server/member.txt');
        req.send();
        req.onreadystatechange=()=>{
            if(req.readyState===4 && req.status===200){
                isExist2(req.response);
            }
        }
    });
</script>

```
* 파일명:server/member.json
```json
  {"userid" : ["abc12345","abc","ab","abc123","abc1234"]}
```
* 파일명:server/member.txt
```json
  [ {"userid" : "abc12345"},
  {"userid" : "abc987"},
  {"userid" : "add1234"}]
```

>결과<br>
> ![이미지](./images/result0206006.png)