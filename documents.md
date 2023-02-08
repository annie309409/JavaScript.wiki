# 자바스크립트 객체(DOM/BOM)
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

### location
* 현재 브라우저에 표시된 문서의 url을 변경하거나 url에 대한 정보를 얻을 수 있다.
```javascript
        let url = location.href;
        
        document.write( `url : "${url}"<br>`);
        document.write(`location.hostname: "${location.hostname}"<br>`);   // 서버명
        document.write(`location.pathname: "${location.pathname}"<br>`);   // 경로명
        document.write(`location.search: "${location.search}"<br>`);   // 질의문자열
```
>결과 <br>
> ![이미지](./images/result0208007.png)

### navigator
* 접속 중인 클라이언트의 다양한 정보를 알아낼 수 있다.
```javascript

      let appname = navigator.appName;
      let codename = navigator.appCodeName;
      let appver = navigator.appVersion;
      let ua = navigator.userAgent;   // 추천!!
      let pf = navigator.platform;

      document.write(`appname: "${appname}"<br>`);
      document.write(`codename: "${codename}"<br>`);
      document.write(`appver: "${appver}<br>`);
      document.write(`useragent: "${ua}<br>`);
      document.write(`platform: "${pf}"<br>`);
    

```
>결과 <br>
> ![이미지](./images/result0208008.png)


## DOM
### 선택자
#### document.Element(s)By
* element(단수)의 경우엔 바로 사용가능
* elements(복수)의 경우엔 유사배열인 html collection으로 넘어옴
#### document.querySelector(All)
* qeurySelector(단수)의 경우엔 바로 사용가능
* querySelectorAll(복수)의 경우엔 list collection으로 넘어옴

### 속성다루기
* 특정요소의 속성을 다룰때 사용한다.
* 해당 속성은 화면상에는 보여지지만, 실제소스와는 다르다.
* 크롤링시 동적으로 생성되는 소스가 문제가 될 수 있다.
#### setAttribute
```html
<div><img alt="이미지"/></div>
<div><button type="button">이미지</button></div>
<script>
        const btn1 = document.querySelector('button');
        const img = document.querySelector('div>img');
        let showimg = ()=>{
                img.setAttribute('src','./img/result20.png');
                img.setAttribute('alt','노드테스트 이미지');
                img.setAttribute('width','80px');
        };
        btn1.onclick=showimg;
</script>
```
>결과<br>
> ![이미지](./images/result135.png)

```javascript
    const img2 =  document.querySelector('.creatImg');
    const img2btn =  document.querySelector('.creatImg+button');
    let showimg2 = ()=>{
      //   img태그를 만든다 createElement
      let img  = document.createElement('img');
      img.setAttribute('src','./img/zebra.jpg');
      img.setAttribute('width','200px');
      
      // 만들어진 img파일을 넣는다 
      img2.innerHTML = img.outerHTML;
    };
```


### 요소추가
### createElement
* 태그이름을 인자로 전달해서 문서상에 새로운 요소를 생성한다.
```javascript

```
### createTextNode
* 텍스트 노드를 추가한다.

### appendChild
* 지정한 요소를 특정 요소의 자식 요소로 추가한다.

### 예시
* table , tr, th, td태그등을 이용하여 이름, 국어, 수학을 목록형태로 출력
```html
<div class="sj"></div>
<script>
    const sj =  document.querySelector('.sj');
    let sub = ['이름','국어','영어','수학'];
    let sjdata = [
                    ['이름','국어','영어','수학'],
                    ['지현',98,98,98],
                    ['수지',98,98,98],
                    ['혜교',98,98,98],
                    ['도우너',98,98,98],
                    ['고길동',98,98,98],
                    ['둘리',98,98,98]
                ];

    //테이블 생성
    let table = document.createElement('table');
    table.setAttribute('border','1px solid black');
    table.setAttribute('width','500px');
    table.setAttribute('cellspacing','0');
    table.setAttribute('cellpadding','10');
    let tr =  document.createElement('tr');
    let th =  document.createElement('th');
    let txt = document.createTextNode('');
    let td =  document.createElement('td');
    // div안에 table 추가
    sj.appendChild(table);
    // 테이블안에 tr추가
    table.appendChild(tr);

    for(let i =0; i<sjdata.length; i++){
      tr =  document.createElement('tr');
      table.appendChild(tr);
        for (let j of sjdata[i]){
          txt = document.createTextNode(j);
          (i===0)?(th = document.createElement('th'),tr.appendChild(th),th.appendChild(txt))
                  :(td = document.createElement('td'),td.setAttribute('align','center'), tr.appendChild(td),td.appendChild(txt));
        }
    }
  </script>

```
>결과<br>
> ![이미지](./images/result136.png)

### 추가된DOM탐색
* 기존에 발생했던 dom이 아닌, 요소의 추가로 인하여 발생한 dom은 요소 추가가 발생 한 후 탐색해야 탐색이 되어진다.
```html
<ul></ul>
<script>
        let ul = document.querySelector('ul');
        let li ='';
        let txt='';
        let p =  document.querySelector('p');
        let newDoms = [];


        for(let i =0; i<=5; i++){
                li= document.createElement('li');
                txt=document.createTextNode(i);
                li.appendChild(txt);
                ul.appendChild(li);
                newDoms.push(li);
        }

        newDoms.forEach(e=>{
                e.addEventListener('click',(e)=>{
                        console.log(e.currentTarget);
                })
        })

</script>
```
>결과<br>
> ![이미지](./images/result0208004.png)

### 요소재설정 
#### innterText
* html안의 텍스트 변경

#### innerHTML
* innterText보다는 innerHTML를 권고함. html 파서로 부터 쓸데없는코드를 제거하여 해킹을 방지할 수 있다.

#### textContent
* 요소에 텍스트 컨텐츠를 가져오거나 변경할 때 사용 한다.

```html
  <span>~1</span>
  <span>-2-</span>
  <span>-3-</span>
  <p>게임목록</p>
  <ul class="games"></ul>

  <script>
    let msg= document.querySelectorAll('span');
    let games= document.querySelector('ul.games');

    msg[0].innerHTML= '<p>hello! world!!<p>';
    msg[1].innerText= '<p>hello! world!!</p>';
    msg[2].textContent= '<p>hello! world!!</p>';
    games.innerHTML = '<li>포켓몬 아르세우스</li>'
    games.textContent += '<li>GTA5</li>'
  </script>
```
>결과<br>
> ![이미지](./images/result137.png)
