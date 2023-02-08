# 부트스트랩
## 개요
* 트위터에 근무하던 마크 오토와 제이콥 손튼이 개발한 UI라이브러리 이다.
* 모바일 환경에 적합한 반응형 웹을 쉽게 개발하고,
* 디자인으로 인해 길어지는 개발시간을 단축하기 위해 만든 UI프레임워크 이다.

## 설치
* getbootstrap.com 접속
* bootstrapk.com (한글)

* 설치방법 : bootstrap CSS 파일은 head에 link태그를
* 이용해서 등록, bootstrap JS 파일은 body에 script태그를
* 이용해서 등록하면 됨
* 물론 bootstrap 관련 외부 라이브러리(제이쿼리)도 등록해두어야 함


## 사용예시1
* 부트스트랩만의 selectbox를 활용한 주소 데이터 가져오기
* 이 예시에서 중요한점은 부트스트랩을 활용하여 어떤 아이디를 가진 list태그가 추가되고있는지 이다. 
```html
<head>
    <meta charset="UTF-8">
    <title>js ajax zipcode</title>
    // 반응형을 위한 meta설정
    <meta name="viewport" content="width=device-width, initial-scale=1">
    //bootstrap css 파일 
    <link rel="stylesheet" href="./css/bootstrap.min.css">
</head>
<body>
    <div class="input-group mb-3" style="float: left; width: auto">
        <button class="btn btn-outline-secondary dropdown-toggle" type="button" data-bs-toggle="dropdown" aria-expanded="false">시-도 선택</button>
        <ul class="dropdown-menu">
        </ul>
    </div>
    <div class="input-group mb-3"  style="float: left; width: auto">
        <button class="btn btn-outline-secondary dropdown-toggle" type="button" data-bs-toggle="dropdown" aria-expanded="false">군-구 선택</button>
        <ul class="dropdown-menu">
        </ul>
    </div>
    <div class="input-group mb-3" style="float: left; width: auto">
        <button class="btn btn-outline-secondary dropdown-toggle" type="button" data-bs-toggle="dropdown" aria-expanded="false">동 선택</button>
        <ul class="dropdown-menu">
        </ul>
    </div>
    <div style="clear: both"></div>
    <h2>선택한 주소출력!</h2>

</div>
//bootstrap js파일 (여기서는, list toggle을 위해 사용함)
<script src="./js/bootstrap.bundle.min.js"></script>
<script>
    let url= ['./server/sido.jsp','./server/gugun.jsp','./server/dong.jsp'];
    let title = document.querySelectorAll('.dropdown-toggle');
    let menu = document.querySelectorAll('.dropdown-menu');
    let li = '';
    let txt= '';
    let addrList =[];
    let addTitle =  document.querySelector('h2');


    let getSido=()=>{
        fetch(url[0])
            .then(response=>response.text())
            .then(text=>setOpt(text,0));
    };
    let getGugun=(e)=>{
        url[1]=`./server/gugun.jsp?sido=${e}`
        fetch(url[1])
            .then(response=>response.text())
            .then(text=>setOpt(text,1));
    };
    let getDong=(e1,e2)=>{
        url[2]=`./server/dong.jsp?sido=${e1}&gugun=${e2}`
        fetch(url[2])
            .then(response=>response.text())
            .then(text=>setOpt(text,2));
    };
    let setOpt =(t,n)=> {
        //jsp에서 텍스트를 받은 뒤 ,로 구분하여 배열로 저장
        let txt = t.trim().split(',');
        menu[n].innerHTML = '';
        // 신규로 발생할 list태그의 dom이 저장될 자리 
        let listDom = [[],[],[]];
        txt.forEach(e => {
            if (e != '') {
                //리스트 추가
                li = document.createElement('li');
                li.className = 'dropdown-item';
                //리스트 안 텍스트 추가 : 여기서는 ajax통신을 통한 jsp파일내의 text를 파라미터로 받은 뒤 배열로 지정하여 각각넣어주는 작업이다. 
                txt = document.createTextNode(e);
                li.appendChild(txt);
                menu[n].appendChild(li);
                listDom[n].push(li);
            }
        });
        clik(listDom[n],n);
    }

    let clik=(dom,num)=>{
        dom.forEach(e=>{
           e.addEventListener('click',(e)=>{
               addrList[num]=e.currentTarget.innerHTML;
               title[num].innerHTML=e.currentTarget.innerHTML;
               if(num===0){
                   getGugun(addrList[num]);
                   title[1].innerHTML='군-구 선택';
                   title[2].innerHTML='동 선택';
               }else if(num===1){
                   getDong(addrList[0],addrList[1]);
                   title[2].innerHTML='동 선택';
               }else if(num===2){
                   addTitle.textContent = `당신이 선택한 주소는 ${addrList[0]} ${addrList[1]} ${addrList[2]}입니다.`
               }
           })
        })
    }

    getSido();


</script>
</body>
```
* 위의 예시는 ajax통신을 통한 jsp파일내의 text를 가지고 결과를 보여주므로, 위의 예시만으로는 결과가 나오지 않음 


>결과<br>
> ![이미지](./images/result0208005.png);
> ![이미지](./images/result0208006.png);
