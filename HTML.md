`<!DOCTYPE html>` : DOCument TYPE declaration
`<HTML></>` : HyperText Markup Language -> 제일 바깥쪽 태그

----------------부가적인정보`<head></>`-----------------

`<title></>` : 페이지 열었을 때 위에 뜨는 파일 이름
`<meta charset="utf-8">` : 글씨깨짐 해결
#속성
`<meta name = "description" content = "aa">` : 요약 (검색 시 밑에 보이는 글)
           = "keywords" content = "1234" : 키워드
           = "author" content = "ddd" : 저자
           = "refresh" content = "30" : 30초마다 화면 전환 
     -> 웹페이지 설명용

----------------본문`<body></>`-----------------------

`<h1></>` : heading 1 -> 제목
`<h2></>` : 소제목
`<strong></>` : 굵게

<속성>
 href = "https://~~" : 링크연결 (파일연결도 가능) 
 target = "_blank" : 새 창으로 연결
 title = "aa" : 마우스 올렸을 때 뜨는 설명
 src="" : 경로
 width : 너비, height : 높이
 alt(alternative text)="산" : 사진이 깨졌을 시 나오는 설명


`<img src="" width="300" alt="산">` : 사진 불러오기

`<li></>` : 목록으로 표시 -> 같은 목록은 `<ul></>`로 묶어주기 -> 그룹핑
`<ul>`로 묶는건 순서 없음, 기호로 표시
`<ol>`로 묶는건 번호로 표시

`<p></>` : 단락나누기
`<br>` : 줄바꿈 (닫는 태그 없음), 여러개 가능


----------------[table]------------------
 `<table></>` : 표 전체 묶어주기
 `<td></>` : 표에 들어가는 데이터 (table data)
 `<tr></>` : 행 구분 (table row)

 `<thead></>` : 첫 행
 `<th></>` : 굵어짐

 `<tbody></>` : 중간
 `<tfoot></>` : 무조건 맨 아래

####### 표 속성 #######
`border="2"` : 표 테두리 굵기
`rowspan="2"` : 두 개의 행 병합 (수직)
`colspan="3"` : 세 개의 열 병합 (수평) -> 합칠때 사라지는 부분 태그는 지워주기
--------------------------------------------

`<input>` : 텍스트 입력받기
# 속성
 type = "text" :  텍스트형
      = "password" : 안보이게 ***** 이런식으로 나타남

      = "radio" : 동그란 선택버튼 (name이 같을 시 그 중 하나만 선택가능)
      = "checkbox" : 네모난 선택버튼 (name이 같을 시 중복선택 가능)
      = "submit" : 서버로 전송 (버튼)
      = "button" : 아무 일 일어나지 않는 그냥 버튼
      = "reset" : 초기화

      = "hidden" : 입력 값은 안보이지만 존재 (submit 했을 때 전송됨)
      = "file" : 파일 선택 버튼


 `value = "aa"` : 입력하지 않아도 기본으로 들어가 있는 값
 `name = "id"` : submit될 때 각각 이름지정
 `checked` : 페이지 열자마자 체크표시 되어 있게 해줌
 `onclick = "alert('aa')"` : 클릭 시 aa 팝업

 `method="post" enctype="multipart/form-data"` -> 서버에 파일 업로드 시 *반드시* 필요


-----------------[form]-------------------
 `<form action = "https://local~"> : url로 전송
 `<textarea></>` : 텍스트 여러 줄 작성창
 `<option></>` : 선택지 -> `<select></>`로 묶어주기

# 속성
 `cols = "50"` : 입력 창 폭이 길어짐 (열 50자)
 `rows = "2"` : 입력 창 높이 지정 (행 2자)
 `multiple` : ctrl 누르고 다중선택
 `method = "get" : default` -> url을 통해 전송 (주소에 나타남)
         = "post"` : 다른 방식으로 숨겨서 전송 (주소X)
-------------------------------------------

`<label></>` : 이름표 느낌, 하는 일은 없음
 `<label for="id_aa">text</label>`
 `<input id="id_aa" type="text">` -> label id지정가능

`<font></>` : 폰트 설정(size, color ...)

`encoding` : 컴퓨터에 저장
`decoding` : 정보를 가지고 화면 출력

-----------[semantic]-----------
`<header></>` : 여기 정보가 완전 포인트 정보다 라는 것만 표시, 하는 일 없음
`<footer></>` : 그냥 아래 들어가는 정보일랑가요?.?
`<nav></>` : 컨텐츠를 탐색할 때 사용하는 내비게이션에 해당하는 정보 ?
`<article></>` : 본문 (여러개 가능)
`<section></>` : 나머지..?
---------------------------------

`<link rel = "canonical" href = "http://localhost/1.html"/>` : 1이 진짜 정보임을 알려줌













