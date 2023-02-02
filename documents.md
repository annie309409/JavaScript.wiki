# 자바스크립트 객체
## BOM
### 개요
* 웹브라우져의 여러 구성요소들을 객체형태로 구현해서
        자바스크립트로 제어할 수 있도록 만들어 놓은 것
* BOM은 W3C의 표준모델은 아니기 때문에 브라우저 제조사마다 구현방식이 달라
        특정부분은 서로 호환되지 않는 것도 존재한다.

### window
* 웹브라우저의 창을 의미하는 객체로, 브라우저 전체를 의미한다. (전체 screen영역)

#### 팝업창
##### confirm
* 예/아니오를 선택할 수 있는 알림창으로 true와 false로 값이 저장됨
```javascript
    let ys =  window.confirm('do you like mint chocolate?');
    (ys)?document.write('당신은 민초단'):document.write('당신은 일반초콜릿이 좋군요!')
```
##### alert
* 단순한 경고창을 출력한다

##### prompt 
* 사용자로부터 값을 입력받는창

#### screen 
* 브라우저내 뷰 포트의 영역을 의미한다.
* 브라우저마다 기준이다르므로 값이 다를 수 있다.
##### innerHeight/innerWidth  || clientWidth/ clientHeight
````javascript
    let wd =  window.innerWidth || document.documentElement.clientWidth;
    let hg = window.innerHeight || document.documentElement.clientHeight;
    
    alert(`현재 뷰포트 크기 :가로${wd}px, 세로${hg}px입니다.`);

````
> 결과<br>
> ![이미지](./images/result133.png);

##### document.body.clientHeight / document.body.clientWidth
* innerwidth기준으로 스크롤바 제외 뷰 포트 크기
````javascript
    let wd =  document.body.clientWidth;
    let hg = document.body.clientHeight;
    
    alert(`현재 뷰포트 크기 :가로${wd}px, 세로${hg}px입니다.`);

````
> 결과<br>
> ![이미지](./images/result133.png);




#### 문서열기/닫기
* window객체의 open함수를 이용해서 지정한 문서를 새창이나 새로운 탭에 띄울수 있음
* 또한, window객체의 close함수를 이용하면 띄워진 창이나 탭을 닫을 수 있음
* 창 생성시 창에 관한 속성(크기,너비등)을 설정하면 탭으로 생성되지 않고 독립적인 창으로 생성됨
* 주 브라우저의 url과 새 창의 url이 동일하지 않을 경우 CSRF 와 CORS 보안 위배 발생 가능성이 존재(동일 출처 위반)

##### 탭으로열기
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
        <button>윈도우 만들기</button>
        <button>윈도우 지우기</button>
        <button>새창띄우기</button>
        <button>창옮기기</button>
        <button>창크기바꾸기</button>
        <script>
                const btn = document.querySelectorAll('button');
                let mywin =null;
                
                let makewin=()=>{mywin = window.open('./homework.html')};
                let removewin=()=>{mywin.close()};

                btn[0].onclick = makewin;
                btn[1].onclick = removewin;
                btn[2].onclick = makewin2;
                btn[3].onclick = movewin;
                btn[4].onclick = resize;
        </script>
</body>
</html>

```

##### 창 설정하여 열기
* 아래의 예시는 탭으로 열기의 script에서 추가되는 코드들이다. 
* 해당 팝업창은 메모리를 사용하므로 현재는 잘 사용하지 않고 div태그로 띄우는방법을 사용한다.
###### resizeTo
*  window.open(경로,null,'형태, 너비, 높이')
```javascript
         let makewin2=()=>{mywin = window.open('./homework.html',null,'popup, width=300, height=200')};
```
###### moveTo
* moveTo(x좌표,y좌표)
```javascript
    let movewin=()=>{mywin.moveTo(500,500)};
```

##### resizeTo
* resizeTo(너비,높이)
```javascript
    let resize=()=>{mywin.resizeTo(500,500)}
```

#### samesite issue 
* 새창이 부모의창과 다르면 해킹을 방지하기위해 javascript내에서 블로킹처리함.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <button>윈도우 만들기</button>
    <button>윈도우 지우기</button>
    <button>새창띄우기</button>
    <button>창옮기기</button>
    <button>창크기바꾸기</button>
    <script>
      const btn = document.querySelectorAll('button');
      let mywin =null;
      let makewin=()=>{mywin = window.open('http://www.google.com');};
      let removewin=()=>{mywin.close();};

      let makewin2=()=>{mywin = window.open('https://naver.com',null,'popup, width=300, height=200')};
      let movewin=()=>{mywin.moveTo(500,500)};
      let resize=()=>{mywin.resizeTo(500,500)}

      btn[0].onclick = makewin;
      btn[1].onclick = removewin;
      btn[2].onclick = makewin2;
      btn[3].onclick = movewin;
      btn[4].onclick = resize;
    </script>
</body>
</html>

```
>결과<br>
> ![이미지](./images/result134.png);


