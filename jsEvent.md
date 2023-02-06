# 자바스크립트 이벤트 
## 개요
* 이벤트는 사용자가 웹페이지를 이용하면서 발생시키는 어떤 행위를 의미한다.
* 버튼을 클릭하거나 브라우저 크기를 변경하거나 html 문서가 브라우져에 의해 로드되었거나 특정 키를 눌렀거나 하는 것을 의미 한다 
* 이벤트가 발생하면 누군가는 이를 감지할 수 있어야 하고 그에 대응하는 처리를 호출해 주어야 한다.
* 브라우저는 이러한 이벤트를 감지해서 통지를 해줌으로써 사용자와의 상호작용을 가능하게 한다.

## 이벤트 핸들러
* 이벤트가 발생하면 그에 맞은 반응을 해야 한다.
* 이러한 반응은 보통 함수로 구현되어 있고, 이벤트 발생시 함수가 실행된다.
* 적절한 이벤트가 구현되어있는것을 이벤트 처리기라고 한다.

### 등록방법 
#### inline
* 요소에 직접 이벤트 핸들러를 추가하는 것 
* 그러나, 보안성에 문제가 있을뿐 아니라 소스코드가 커지면 데이터 소모량이 증가되는 단점이있다.

```html
<button onclick="alarm()">이벤트버튼</button>
<script>
    let alarm = ()=>{alert('이벤트가 실행되었습니다!')}
</script>
```

#### inline-property
* dom객체에 속성형태로 이벤트 핸들러를 등록하는것
* 이벤트 버블링때문에 해당 형태로는 많이 쓰이지 않음
* 버블링이란, 특정요소에만 작동하지않고 다른요소에까지 이벤트가 영양을 미칠 수 있는 것을 의미한다.
```html
    <button id="btn2">이벤트2</button>
    <script>
        let sayHello= ()=>{alert('함수가 실행되었습니다!');}
        //dom 객체
        let btn2 = document.querySelector('#btn2');
        //속성형태로 이벤트 핸들러 등록
        btn2.onclick=sayHello;
    </script>
```

#### addEventListener
* DOM 요소에 이벤트 연결(binding) 및 해당 이벤트발생시 호출될 콜백함수 지정할 수 있다. (가장 권고되는 방식이다.)
* 하나의 요소에 여러 이벤트 등록 가능하며 버블링과 캡처링 지원한다.

```html
    <button id="btn3">이벤트3</button>
    <script>
        let sayHello= ()=>{alert('함수가 실행되었습니다!');}
        //dom 탐색
        let btn3 = document.querySelector('#btn3');
        //이벤트 실행
        btn3.addEventListener('click',sayHello);
    </script>
```

### 간단한 폼 체크
#### blur
* focus가 해제되었을때 발생하는 이벤트
```html
<label for="foc">focus on</label><input type="text" id="foc">
<script>
    let fo = document.querySelector('#foc');
    let label = document.querySelector('label');
    fo.addEventListener('blur',()=>{
        label.innerHTML='focus off!';
    }) 
</script>
```
>결과<br>
>![이미지](./images/result138.png)

## 이벤트종류
### 브라우저 관련
#### load
* 웹페이지가 브라우저에 의해 읽혀졌을때

#### resize
* 브라우저의 창의 크기를 조절했을때

#### scroll 
* 브라우저의 페이지를 스크롤했을때

### 키보드 관련
#### keydown 
* 키를 누르고 있을때(텍스트 입력x, 순수하게 키 입력만 감지)
```html
<!--글자수 체크 기계 만들기-->
<!--html부분-->
<h2>글자수 체크</h2>
<textarea id="intro" rows="5" cols="50"></textarea>
<div><span id="charcnt">0</span>/100</div>
<!--script부분-->
<script>
    let intro = document.querySelector('#intro');
    let charcnt = document.querySelector('#charcnt');

    intro.addEventListener('keydown',(e)=>{
        charcnt.textContent = e.currentTarget.value.length+1;
        if(intro.value.length>=100){
            charcnt.textContent=100;
            e.currentTarget.value = e.currentTarget.value.substring(0,100);
        }
    });
</script>

```
>결과<br>
> ![이미지](./images/result140.png)

#### keyup 
* 누르고 있던 키를 뗄때(텍스트 입력중)
#### keypress 
* 키를 누르고 뗏을때(주로 입력가능한 텍스트 키 중점)



### 마우스 관련
#### click 
* 마우스버튼을 클릭했을때
```html
<!-- 각 form에 값을 입력하면 넘어가고, 값이 입력되지 않으면 입력해달라는 문구 발생-->
<!--html 부분-->
<h2>회원가입 validator</h2>
<form action="">
    <div>
        <div>아이디(uid)
            <input type="text" name="uid"></div>
        <div id="warn1" class="warn"></div>

        <div>비밀번호(pwd)
            <input type="password" name="pwd"></div>
        <div id="warn2" class="warn"></div>

        <div>이름(name)
            <input type="text" name="name"></div>
        <div id="warn3" class="warn"></div>

        <div>성별(gender)
            남<input type="radio" name="gender" value="m">
            여<input type="radio" name="gender" value="f">
        </div>
        <div id="warn4" class="warn"></div>

        <button type="button" id="joinbtn">입력완료</button>
    </div>
</form>

<!--script 부분-->
<script>
    let uid = document.querySelector('input[name="uid"]');
    let pwd = document.querySelector('input[name="pwd"]');
    let name = document.querySelector('input[name="name"]');
    let gender = document.querySelectorAll('input[name="gender"]');
    let wrn = document.querySelectorAll('.warn');
    let joinbtn =  document.querySelector('#joinbtn');
    for(let i of wrn){ i.style.color='red';}

    let checkJoinFrm =(wRn,val,dom,msg)=>{
        wRn.textContent = '';
        if(dom.value == val){
            wRn.textContent = `${msg}를 입력하세요!!`;
            dom.focus();
        }
    };

    let ckboxFrm=(val)=>{
        wrn[3].textContent = ``;
        if(val[0].checked || val[1].checked){
            wrn[3].textContent = ``;
        }else{
            wrn[3].textContent = `성별을 선택하세요!`;
        }
    }

    joinbtn.addEventListener('click',()=>{
        checkJoinFrm(wrn[0],'',uid,'아이디');
        checkJoinFrm(wrn[1],'',pwd,'패스워드');
        checkJoinFrm(wrn[2],'',name,'이름');
        ckboxFrm(gender);
    });
</script>
```
>결과<br>
> ![이미지](./images/result141.png)


#### dblclick
* 마우스버튼을 더블클릭했을때
#### mouseover 
* 마우스 포인터를 특정요소 위에 두었을때
#### mouseout 
* 마우스 포인터를 특정요소 밖으로 두었을때

### input/select관련
#### focus 
* 요소가 포커스를 얻을때 
#### blur 
* 요소가 포커스를 잃을때
```html
<!--아이디 패스워드 체크기계-->
<!--html부분-->
    <form action="">
        <div><label for="usr_id">아이디</label><input type="text" id="usr_id" name="user_id"></div>
        <div><label for="usr_ph">전화번호</label><input type="text" id="usr_ph" name="user_phone" disabled></div>
        <div><label for="usr_age">나이</label><input type="text" id="usr_age" name="user_age" disabled></div>
        <p id="msg">아이디부터 차례로 입력해주세요!</p>
    </form>
    
    <!--script부분-->
    <script>
        let usr_id  = document.querySelector('#usr_id');
        let usr_ph  = document.querySelector('#usr_ph');
        let usr_age  = document.querySelector('#usr_age');
        let msg  = document.querySelector('#msg');
        let flag = false;
        //반복함수
        let chck = (tt,reRe,uid)=>{
            let result = `${tt}가 올바른 형식이 아닙니다.`;
            flag=false;
            msg.style.color='red';
            let re = reRe;
            if(re.test(uid)){result=`${tt}가 올바른 형식입니다.`; flag=true; msg.style.color='black'}
            msg.textContent=result;
        }
        // 아이디 제대로 입력되었는지 체크
        let ch_id =(uid)=>{
            chck('아이디', /^[a-z]{5,17}$/,uid);
        };
        // 전화번호 제대로 입력되었는지 체크= 011,012,015,016,018,019로 시작
        let ch_ph =(uph)=>{
            chck('전화번호', /^01[125689]-\d{3,4}-\d{4}$/,uph);
        };
        // 나이가 제대로 입력되었는지 체크
        let ch_ag =(uag)=>{
            chck('나이', /^\d{1,2}$|^100$/,uag);
        };
    
        //이벤트 핸들러 등록
        usr_id.addEventListener('blur',(e)=>{
            ch_id(e.currentTarget.value);
            if(flag){
                usr_ph.removeAttribute('disabled');
            }
        });
        usr_ph.addEventListener('blur',(e)=>{
            ch_ph(e.currentTarget.value);
            if(flag){
                usr_age.removeAttribute('disabled');
            }
        });
        usr_age.addEventListener('blur',(e)=>{ch_ag(e.currentTarget.value);});
    </script>
```
>결과<br>
> ![이미지](./images/result139.png)

#### change 
* select, checkbox, radio button의 상태가 바뀌었을때 
#### submit 
* submit 버튼을 클릭했을때

###### 참고
[이벤트 핸들러 실습내용](https://github.com/annie309409/JavaScript/blob/master/event.html)