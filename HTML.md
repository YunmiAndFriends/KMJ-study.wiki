`<!DOCTYPE html>` : DOCument TYPE declaration
`<HTML></>` : HyperText Markup Language -> 제일 바깥쪽 태그

----------------부가적인정보`<head></>`-----------------<br>

`<title></>` : 페이지 열었을 때 위에 뜨는 파일 이름<br>
`<meta charset="utf-8">` : 글씨깨짐 해결<br>
#속성<br>
`<meta name = "description" content = "aa">` : 요약 (검색 시 밑에 보이는 글)<br>
           = "keywords" content = "1234" : 키워드<br>
           = "author" content = "ddd" : 저자<br>
           = "refresh" content = "30" : 30초마다 화면 전환 <br>
     -> 웹페이지 설명용<br><br>

----------------본문`<body></>`-----------------------

`<h1></>` : heading 1 -> 제목<br>
`<h2></>` : 소제목<br>
`<strong></>` : 굵게<br><br>

<속성><br>
 href = "https://~~" : 링크연결 (파일연결도 가능) <br>
 target = "_blank" : 새 창으로 연결<br>
 title = "aa" : 마우스 올렸을 때 뜨는 설명<br>
 src="" : 경로<br>
 width : 너비, height : 높이<br>
 alt(alternative text)="산" : 사진이 깨졌을 시 나오는 설명<br><br><br>


`<img src="" width="300" alt="산">` : 사진 불러오기<br><br>

`<li></>` : 목록으로 표시 -> 같은 목록은 `<ul></>`로 묶어주기 -> 그룹핑<br>
`<ul>`로 묶는건 순서 없음, 기호로 표시<br>
`<ol>`로 묶는건 번호로 표시<br><br>

`<p></>` : 단락나누기<br>
`<br>` : 줄바꿈 (닫는 태그 없음), 여러개 가능<br><br><br>


----------------[table]------------------<br>
 `<table></>` : 표 전체 묶어주기<br>
 `<td></>` : 표에 들어가는 데이터 (table data)<br>
 `<tr></>` : 행 구분 (table row)<br><br>

 `<thead></>` : 첫 행<br>
 `<th></>` : 굵어짐<br><br>

 `<tbody></>` : 중간<br>
 `<tfoot></>` : 무조건 맨 아래<br><br>

####### 표 속성 #######<br>
`border="2"` : 표 테두리 굵기<br>
`rowspan="2"` : 두 개의 행 병합 (수직)<br>
`colspan="3"` : 세 개의 열 병합 (수평) -> 합칠때 사라지는 부분 태그는 지워주기<br>
--------------------------------------------<br><br>

`<input>` : 텍스트 입력받기<br>
# 속성<br>
 type = "text" :  텍스트형<br>
      = "password" : 안보이게 ***** 이런식으로 나타남<br><br>
      

      = "radio" : 동그란 선택버튼 (name이 같을 시 그 중 하나만 선택가능)<br>
      = "checkbox" : 네모난 선택버튼 (name이 같을 시 중복선택 가능)<br>
      = "submit" : 서버로 전송 (버튼)<br>
      = "button" : 아무 일 일어나지 않는 그냥 버튼<br>
      = "reset" : 초기화<br><br>

      = "hidden" : 입력 값은 안보이지만 존재 (submit 했을 때 전송됨)<br>
      = "file" : 파일 선택 버튼<br><br><br>

      = "number" : 숫자 위아래 선택 화살표 (min, max)<br>
      = "date" : 달력 뜨고 날짜 선택 (연,월,일)
      = "month" : (연,월)
      = "week" : (몇 번째 몇 주)
      = "time" : (연,시간)
      = "email" : 이메일 형식 (모바일 키보드에 @ 포함시켜 줌)
      = "search" : 텍스트와 동일, 검색이라는 것만 명시 -> 정보가치 상승
      = "tel" : 모바일에서 숫자키패드 열어줌
      = "url" : url형식 작성
      = "range" : 좌우 움직이는 버튼..?

 `value = "aa"` : 입력하지 않아도 기본으로 들어가 있는 값<br>
 `name = "id"` : submit될 때 각각 이름지정<br>
 `checked` : 페이지 열자마자 체크표시 되어 있게 해줌<br>
 `onclick = "alert('aa')"` : 클릭 시 aa 팝업<br><br>
 `placeholder = "id를 입력해주세요"` : 입력 창 안에 연하게 보이는 글 (ex.id를 입력해주세요)
 `autofocus` : 페이지를 열었을 때 해당 input에 자동커서
 `required : 필수입력`
 `pattern = "[a-zA-Z].+[0-9]"` : 형식맞추기 []하나당 한글자, .은 모든문자, +는 하나이상

 `method="post" enctype="multipart/form-data"` -> 서버에 파일 업로드 시 *반드시* 필요<br><br><br>


-----------------[form]-------------------<br>
 `<form action = "https://local~">` : url로 전송<br>
 `<textarea></>` : 텍스트 여러 줄 작성창<br>
 `<option></>` : 선택지 -> `<select></>`로 묶어주기<br><br>

# 속성<br>
 `cols = "50"` : 입력 창 폭이 길어짐 (열 50자)<br>
 `rows = "2"` : 입력 창 높이 지정 (행 2자)<br>
 `multiple` : ctrl 누르고 다중선택<br>
 `method = "get" : default` -> url을 통해 전송 (주소에 나타남)<br>
         = "post"` : 다른 방식으로 숨겨서 전송 (주소X)<br>
 `autocomplete = "on"` : 로그인시 자동완성<br>
-------------------------------------------<br><br>

`<label></>` : 이름표 느낌, 하는 일은 없음<br>
 `<label for="id_aa">text</label>`<br>
 `<input id="id_aa" type="text">` -> label id지정가능<br><br>

`<font></>` : 폰트 설정(size, color ...)<br><br>

`encoding` : 컴퓨터에 저장<br>
`decoding` : 정보를 가지고 화면 출력<br><br>

-----------[semantic]-----------<br>
`<header></>` : 여기 정보가 완전 포인트 정보다 라는 것만 표시, 하는 일 없음<br>
`<footer></>` : 그냥 아래 들어가는 정보일랑가요?.?<br>
`<nav></>` : 컨텐츠를 탐색할 때 사용하는 내비게이션에 해당하는 정보 ?<br>
`<article></>` : 본문 (여러개 가능)<br>
`<section></>` : 나머지..?<br>
---------------------------------<br><br>

`<link rel = "canonical" href = "http://localhost/1.html"/>` : 1이 진짜 정보임을 알려줌<br>

`<meta name="viewport" content="width=device=width, initial-scale=1.0">` -> 모바일 화면크기 최적화























