# JavaScript-Form
## DOM
* form의 각 요소를 다룰땐 dom탐색(querySelector나 getElemensByName)을 통해 가져올 수 있지만,
* 폼이름.name 속성으로도 가져올 수 있다.
* 폼에 입력한 값들을 서버로 전송하려면 버튼 객체의 submit 함수를 호출한다.

### forms
* form은 다음과 같이 dom탐색이 없어도 바로 탐색할 수 있다.
```html
<form  name="join" action="server/21join.jsp">
    <label for="user_name">이름</label>
    <input type="text" id="user_name">
</form>

<script>
    let join1= document.forms.join;
    console.log(join);
</script>
```
>결과
> ![이미지](./images/result142.png)

* 또한, forms라는 내용이 없어도 아래와 같이 사용가능하다.
```html
<form  name="join" action="server/21join.jsp">
    <label for="user_name">이름</label>
    <input type="text" id="user_name">
</form>

<script>
    let join= document.join;
    console.log(join);
</script>
```
>결과
> ![이미지](./images/result142.png)

* 해당 form은 dom탐색 없이 form기준, input의 name만 가져오면 된다.
```html
<form  name="join" action="server/21join.jsp">
    <label for="user_name">이름</label>
    <input type="text" id="user_name">
    <label for="user_pw">패스워드</label>
    <input type="password" id="user_pw">
</form>

<script>
    let join= document.join;
    console.log(join.user_name);
    console.log(join.user_pw);
</script>
```
>결과
> ![이미지](./images/result143.png)

## action/method
* form태그 안에 바로 다음페이지에 발생할페이지나 값을 넘겨주는 방식을 직접적으로 표기하는것은 좋지 않다.
* 따라서, 다음과 같이 자바스크립트에서 직접적으로 넘겨주면 된다.
* 그러나, action이 들어가는 페이지가 jsp페이지 이므로, 톰캣이 없는 현재 상태에서는 지속적으로 jsp파일이 다운로드만 실행된다. 
* 따라서 아래의 [mime](#mime)을 참조 한 뒤 jsp페이지를 실행시키면 된다. 
```html
  <form  name="join">
    <label for="user_name">이름</label>
    <input type="text" id="user_name">
    <label for="user_pw">패스워드</label>
    <input type="password" id="user_pw">
    <button>로그인</button>
  </form>
  
  <script>
      let join= document.join;
      let btn = join.button;
      btn.addEventListener('click',()=>{
        if(join.user_name!='' && join.user_pw !=''){
              join.action='server/21join.jsp';
              join.method='post';
              join.submit();
        }
      })
  </script>
```
>결과
> ![이미지](./images/result031.png)

## mime
* 클라이언트의 다양한 요청의 종류를 정의한 것을 의미한다.
* 웹 서버는 일반적으로 텍스트 형식의 파일(text/plain)만 다룰 수 있기때문에 이진(application/octet-stream)파일이나 JSP/PHP 파일 등은 다룰 수 없다.
* 따라서, 그것을 처리할 수 있는 추가적인 프로그램이 필요할 수 있다.

### 프로그램 설치
#### tomcat 설치
* [톰캣 사이트](https://tomcat.apache.org/)를 방문한다.
> ![이미지](./images/result144.png)
* 버전을 확인해본다. 여기서는 안정적이고 가장 흔하게 사용하는 톰캣 8.5를 설치할 예정이다.
> ![이미지](./images/result008.png)
* 컴퓨터에 맞는 64비트의 설치파일을 설치한다.
> ![이미지](./images/result009.png)
* 문서 폴더에 톰캣 압축을 해제한다.
> ![이미지](./images/result001.png)
* 압축을 푼 문서를 확인해 본다.
> ![이미지](./images/result002.png)
* 톰캣 실행 전 jdk설치가 필수이므로(jsp파일을 열어볼 예정) [jdk설치](#JDK)를 참고하여 설치 후 다시 확인한다.

#### tomcat 실행
* tomcat을 설치한 폴더 내 bin폴더로 들어간다.
> ![이미지](./images/result003.png)
* startup.bat
    * 톰캣을 시작할때 사용하는 배치파일
* shutdown.bat
    * 톰캣을 끌때 사용하는 배치파일
> ![이미지](./images/result017.png)

* 폴더 내 startup.bat를 더블클릭하고 액세스를 허용한다.
> ![이미지](./images/result019.png)

* localhost:8080으로 접속한다.
    * 톰캣을 정상적으로 실행하면 아래와 같이 톰캣의 페이지가 뜬다.
    * 그러나, oracle을 실행중이라면 8080포트를 이미 사용하여 이상하게 페이지가 뜰 수 있기때문에 시작메뉴 > oracle > stopdatabase 를 선택한다.
> ![이미지](./images/result020.png)

* 아래와 같이 톰캣페이지가 뜨면 성공이다.
> ![이미지](./images/result021.png)


#### JDK
* [amazone jdk 사이트](https://aws.amazon.com/ko/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc)에 방문 한 후 tomcat 8.5에 걸맞는 amazon cretto 8을 클릭한다.
> ![이미지](./images/result007.png)
* window에 맞는 파일을 다운로드 한다.
> ![이미지](./images/result010.png)
* 경로 설정 이외에는 모두 next를 클릭 한 후 설치한다.
* 경로 설정은 아래와 같이 진행한다.
> ![이미지](./images/result012.png)
> ![이미지](./images/result013.png)
> ![이미지](./images/result014.png)

* 설치 후 경로에 맞게 파일이 생성되었는지 확인하고, 
> ![이미지](./images/result015.png)
* cmd창에서 설치된 자바 버전을 확인한다.
```text
  java -version
```
> ![이미지](./images/result016.png)
* jdk가 완료되었다면 다시 [tomcat](#tomcat-실행)으로 돌아가서 실행해본다.

## 간단한 실습1(button버전)
* html에서 작성한 form태그와 action으로 이동할 jsp파일을 간단히 설정해보고 데이터를 바인딩 시켜본다.

### html설정 (form작성 및 유효성검사)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<h2>회원가입 validator</h2>
    <form  name="join1">
        <div>
            <div>아이디(uid)
                <input type="text" name="uid">
            </div>
            <div id="warn1" class="warn"></div>

            <div>비밀번호(pwd)
                <input type="password" name="pwd">
            </div>

            <div>비밀번호(pwd) 확인
                <input type="password" name="repwd">
            </div>
            <div id="warn6" class="warn"></div>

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
    <script>
        // let frm1= document.forms.join1;
        let frm1= document.join1;
        let wrn = document.querySelectorAll('.warn');
        let joinbtn =  document.querySelector('#joinbtn');
        for(let i of wrn){ i.style.color='red';}

        joinbtn.addEventListener('click',()=>{
            for(let i of wrn){ i.textContent='';}

            if(frm1.uid.value ==''){
                wrn[0].textContent='값을 입력해주세요!';}
            else if(frm1.pwd.value != frm1.repwd.value || frm1.pwd.value == '') {
                if(frm1.pwd.value==''){
                    wrn[1].textContent = '비밀번호를 입력해주세요!';
                }else{
                    wrn[1].textContent = '비밀번호가 일치하지 않습니다!';
                }
            }
            else if(frm1.name.value == ''){
                wrn[2].textContent='이름을 입력하세요!';
            }
            else if(!frm1.gender[0].checked &&!frm1.gender[1].checked){
                wrn[3].textContent='성별을 선택하세요!';
            }else{
                frm1.method ='post';
                frm1.action='server/21join.jsp';
                frm1.submit();
            }
        })
    </script>

</body>
</html>
```

### jsp파일 설정 
* html에서 넘어온 데이터를 바인딩한다.
* 파일명 : 21join.jsp
* html 기준 경로 : ./server/21join.jsp
```html
<%@page contentType="text/html; charset=utf-8" pageEncoding="utf-8" %>

<%
//    21form.html에서 보낸 데이터 출력
//    클라이언트가 전송한 폼 데이터를 jsp에서 받아오려면
//    request.getParameter(폼요소 이름)형식으로 받아오면 된다.
//    단, 전송되는 값이 한글인경우 request.setCharacterEncoding("UTF-8")로 설정해야 한다.
    request.setCharacterEncoding("UTF-8");
    String uid = request.getParameter("uid");
    String upw = request.getParameter("pwd");
    String uname = request.getParameter("name");
    String ugen = request.getParameter("gender");
    if (ugen.equals("m")) {
        ugen="남자";
    }else{
        ugen="여자";
    }

%>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>JSP처리 결과</title>
</head>
<body>
    <h1>JSP 처리결과</h1>
    <p>id : <%=uid %></p>
    <p>pw : <%=upw %></p>
    <p>name : <%=uname %></p>
    <p>gender : <%=ugen %></p>
</body>
</html>
```
> 결과 <br>
> ![이미지](./images/result0206001.png)

## 간단한 실습2(submit버전)
* submit버튼은 데이터를 전송하고 새로고침에 대한 이벤트를 기본으로 가지고있다.
* 따라서, submit버튼을 클릭했을때, 버튼에 대한 이벤트와 form내의 submit에 대한 이벤트가 동시에 발생할 수있다 => 이벤트 버블링 및 캡쳐링
* 따라서, prevent를 통해 submit에 대한 이벤트를 방지해주고 시작해야한다.

```html
<h2>회원가입 validator2</h2>
<form  name="join2">
  <div>
    <div>아이디(uid)
      <input type="text" name="uid">
    </div>
    <div id="warn7" class="warn2"></div>

    <div>비밀번호(pwd)
      <input type="password" name="pwd">
    </div>

    <div>비밀번호(pwd) 확인
      <input type="password" name="repwd">
    </div>
    <div id="warn8" class="warn2"></div>

    <div>이름(name)
      <input type="text" name="name"></div>
    <div id="warn9" class="warn2"></div>

    <div>성별(gender)
      남<input type="radio" name="gender" value="m">
      여<input type="radio" name="gender" value="f">
    </div>
    <div id="warn10" class="warn2"></div>
    <!-- 누르던 누르지않던 바로 넘어감 : 버튼에 비해 컨트롤이 안된다는 단점이있음-->
    <!--        버블링이 발생-->
    <button type="submit" id="join2btn">입력완료</button>
  </div>
</form>
<script>
  // let frm1= document.forms.join1;
  let frm2= document.join2;
  let wrn2 = document.querySelectorAll('.warn2');
  let join2btn =  document.querySelector('#join2btn');
  for(let i of wrn2){ i.style.color='red';}
  let checkfrm2 = (e)=>{
    // submit고유 값 처리 금지
    e.preventDefault();
    for(let i of wrn){ i.textContent='';}
    if(frm2.uid.value ==''){
      wrn2[0].textContent='값을 입력해주세요!';
    }
    else if(frm2.pwd.value != frm2.repwd.value || frm2.pwd.value == '') {
      if(frm2.pwd.value==''){
        wrn2[1].textContent = '비밀번호를 입력해주세요!';
      }else{
        wrn2[1].textContent = '비밀번호가 일치하지 않습니다!';
      }
    }
    else if(frm2.name.value == ''){
      wrn2[2].textContent='이름을 입력하세요!';
    }
    else if(!frm2.gender[0].checked &&!frm2.gender[1].checked){
      wrn2[3].textContent='성별을 선택하세요!';
    } else{
      frm2.method ='post';
      frm2.action='server/21join.jsp';
      frm2.submit();
      //버블링 발생 방지
      e.stopPropagation();
      return true;

    }
  }


  // form에다가 이벤트를 걸어야한다.(submit의 경우)
  // 버블링발생
  // 다른 이벤트 강제중지시 prevent default 혹은 return false를 입력한다.
  // frm2.addEventListener('submit',checkfrm2);
  // 여기서 e는 자바스크립트 엔진에서 발생함
  // inverse of control

  join2btn.addEventListener('click',(e)=>{
    checkfrm2(e);
  });
```
  