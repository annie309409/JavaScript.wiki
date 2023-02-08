# JavaScript Ajax
## 개요
* web2.0으로 인하여 SW에서 서비스로변화되어 빠르고 다채로운 사용자 경험을 요구하게되었다. 
* web 브라우져에서 웹페이지를 요청하거나 링크를 클릭하면 필연적으로 화면갱신이 발생한다.
* 화면 갱신은 서버로부터 웹페이지가 반환되면 화면 전체가 갱신된다.
* 이때, 페이지 일부만 갱신하고도 동일한 효과를 볼수있게 하는 기술이 AJAX이며, 데스크탑 프로그램과 동일한 사용자 경험을  제공받을 수 있다.

![이미지](./images/result0207001.png) <br>
![이미지](./images/result0207002.png)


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
        //응답을 반드시확인하고
        if(req.readyState==4 && req.status==200){
            //응답성공시 실행코드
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
* [onreadystatechange](#onreadystatechange)를 통해서 성공적으로 통신이 되었는지 확인한 후 가져와야 한다.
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

## 실행순서2(promise)
* 이전의  XMLHttpRequest이 따로 없어도 promise함수 중 fetch함수로 ajax통신을 할 수 있다.
```javascript
        fetch(url주소)
                // 응답정상이면 텍스트로 받음
                .then(response=>response.text())
                // text 변수에 값을 넣어서 보냄
                .then(text=>함수(text,2));
```

### 실습 (jsp에서 조회한 내용을 바탕으로 주소 가져오기)
```html
  <div>
        <select id="sido">
            <option value="">선택하세요!</option>
        </select>
        <select id="gugun"></select>
        <select id="dong"></select>
        <h2>주소출력 위치</h2>
    </div>
<script>
    let url= ['./server/sido.jsp','./server/gugun.jsp','./server/dong.jsp'];
    let addr=[document.querySelector('#sido'),document.querySelector('#gugun'),document.querySelector('#dong')];
    let option ='';
    let txt='';
    let sido =  '';
    let gugun = '';
    let tt = document.querySelector('h2');
    
    let optSet=(num,msg)=>{
        addr[num].innerHTML='';
        opt = document.createElement('option');
        txt = document.createTextNode(msg);
        opt.appendChild(txt);
        addr[num].appendChild(opt);
    }
    let getSido=()=>{
        //ajax promise인 fetch함수로 변경
        fetch(url[0])
            // 응답정상이면
            .then(response=>response.text())
            // text에 담아서 보낼것
            .then(text=>setOpt(text,0));

    }

    let setOpt=(e,num)=>{
        let tr = e.trim().split(',');
        let opt = '';
        let txt = '';
        // addr[num].innerHTML='';
        for(let i=0; i<tr.length-1;i++){
            opt = document.createElement('option');
            txt = document.createTextNode(tr[i]);
            opt.appendChild(txt);
            addr[num].appendChild(opt);
        }
    }

    let getGugun=(e)=>{
        url[1] = `./server/gugun.jsp?sido=${e}`;

        fetch(url[1])
            // 응답정상이면
            .then(response=>response.text())
            // text에 담아서 보낼것
            .then(text=>setOpt(text,1));

    }

    let getDong=(e1,e2)=>{
        url[2] = `./server/dong.jsp?sido=${e1}&gugun=${e2}`;
        fetch(url[2])
            // 응답정상이면
            .then(response=>response.text())
            // text에 담아서 보낼것
            .then(text=>setOpt(text,2));
    }

    let getAddr=(e)=>{
        tt.textContent=`당신이 선택한 주소 : ${sido} ${gugun} ${e}입니다!`
    }

    optSet(0,'시-도선택');
    optSet(1,'군-구선택');
    optSet(2,'동 선택');
    getSido();

    addr[0].addEventListener('change',(e)=>{
        sido = e.target.value;
        optSet(1,'군-구선택');
        getGugun(sido);
    });


    addr[1].addEventListener('change',(e)=>{
        gugun =e.target.value;
        optSet(2,'동 선택');
        getDong(sido,gugun);
    });

    addr[2].addEventListener('change',(e)=>{
        getAddr(e.target.value);
    });

</script>

```
