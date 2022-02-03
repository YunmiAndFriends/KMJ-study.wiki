`<style></>` : 스타일 전체 태그<br>
`*` : 모든 태그 선택<br>
id : # / class : .<br><br>


`<li><ol><li><li>` : 안에 li만 주려면 `ol li {}`<br>
                 : 바로 밑에 li만 주려면 `ol>li` (color제외)<br>
`ul,ol {}` : 중복되는 값 동시 적용 가능<br><br>

color:red; -> 글자색<br>
text-decoration:underline; : 글자 밑에 밑줄<br>
               :line-through : 글자 지워주는 선<br>
background-color:blue;<br><br>

a:active{color:green;} : 꾹 선택하고 있을 때 반응<br>
a:hover{color:yellow;} : 마우스를 올려놓은 상태<br>
=> 두개 동시에 적용하면 밑에 있는 코드를 적용함<br><br>

a:visitied{} : 이미 들어갔다온 페이지 색 바뀜<br>
a:link{} : 아직 보지 않은 페이지<br>
a:focus{} : 선택할 때 박스?처럼 잡아줌, 코드를 가장 뒤에 쓰는 것이 좋음<br><br>

------------css diner 게임--------------<br>
plate+apple : 옆에 바로 붙어있는 하나에 적용<br>
plate~apple : 옆에 여러개 다 적용<br>
orange:first-child : 오렌지 여러개 중에 첫번째꺼<br>
      :only-child : 한개씩 있는거<br>
      :last-child : 해당 태그 안에서 가장 마지막에 있는거<br>
      :nth-child(3) : 3번째<br>
      :nth-last-child(4) : 뒤에서 4번째<br>
      :first-of-type : 유형에 첫번째?<br>
      :nth-of-type(even) : 짝수에 있는거 (odd:홀수)<br>
      :nth-of-type(2n+3) : n에 0부터 대입해서 해당하는 곳<br>
      :only-of-type : 타입이 다른..?<br>
      :last-of-type : 타입중에 마지막꺼<br>
      :empty : 태그가 없는..?<br>
      :not(.small) : 클래스가 small이 아닌 것들<br>
--------------------------------------------<br><br>

px : 사용자가 폰트크기를 바꿔도 안바뀜<br>
rem : 사용자에 따라 바뀜<br><br>

text-align: center;<br>
          : left;<br>
          : justify; : 양쪽 균등하게 분배 <br><br>

monospace : 폰트 고정폭<br>
font-size:50px;<br>
font-family:arial; : 폰트 변경<br>
font-weight:bold; : 두껍<br>
line-height:2; : 줄 간격 (기본1.2)<br>
font:bold 5rem/2 arial : 한줄로 요약해서 쓰기(weight, size, height, family)<br><br>

link href="https://fonts.~~"

중첩 시 우선순위 : !important >>> style > id > class > tag

display : inline; : 문자가 포함하는 부분만 해당 -> width, height 무시
        : block; : 문자가 있는 줄 전체

padding : 문자 안쪽 여백
margin : 바깥쪽 여백

box-sizing:border-box; : 모두 동일하게 너비, 높이 사용?

부모와 자식의 마진이 겹치면 자식꺼 사용
위 아래의 마진이 다를 때 큰 마진을 가짐
left가 우선/top 이 우선

position : static; : 기본 (아무것도 동작안함 정적)
         : relative : 상대적 (동작함) offset사용가능
         : absolute : 부모와 무관해짐, 있어야할 곳

`<aside></>` : 부가내용

------------------flex------------------
display:flex;
flex-direction : row -> 기본값
               : reverse (반대로)
               : column (열)
flex-basis : 크기 지정하기 (기본이라는 의미)
flex-grow : 1 : 배경영역을 균등하게 나눠 가짐 (기본0) *코드 위치에 따라 달라짐
flex-shrink : 0 : 화면 크기를 줄여도 여백이 줄어들지 않음 (1이면 줄어듦)
                : 1,2 두개의 부분이 있으면 1/3,2/3으로 2가 더 많이씩 줄어든다
flex-wrap : nowrap : 컨테이너에 맞게 분배
          : wrap : 컨테이너보다 커지면 줄바꿈이 되서 내려감
          : wrap-reverse : 순서 반대로
align-items : stretch : 기본값 -> 컨테이너의 높이 너비 같아짐
            : flex-start : 시작점에 맞추기
            : flex- end : 끝점
            : baseline : 밑줄?에 맞추기
justify-content : flex-start, flex-end, center : 화면 중앙 정렬
align-content : space-between : 컨테이너간 간격 일정하게
align-self : 한가지만 달라짐

`flex:grow[shrink][basis];` -> 한 줄로 모아쓰기

`order:1;` : 컨테이너 순서
----------------------------------------

column-count : 만들고 싶은 단의 개수
column-width : 단의 최소 폭
column-gap : 단 사이 간격
column-rule-style : solid, dotted, dashed : 단 사이 선 스타일
column-rule-width : 1px : 점선간격? 크기?
column-rule-color : 선 색상
column-span : all : 컬럼 무시, 해당 칸은 그 내용만 들어감

***나중에 오는 코드가 우선순위가 됨!
`@media(width:500px){}` : 페이지너비가 500일때 반응
      `(max-width:500px){}` : 500이하
      `(min-width:500px){}` : 500이상
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` : 모바일 모양 안이상하게 해줌

float:left; : 이미지가 왼쪽에 있을 때 오른쪽에 내용이 들어가게 해줌
clear:both; : float위치에 따라감

너비 값은 테두리까지 포함한다 : box-sizing:border-box; 추가 시 사라짐

background-repeat : repeat; -> 기본값
                  : repeat-x : 가로로 반복
                  : repeat-y : 세로로 반복
background-attatchment : scroll -> 기본값
                        : fixed : 스크롤해도 배경은 안 늘어남
background-size : contain : 화면 크기에 사진이 다 들어가게 -> 여백이 생길 수 있음
                : cover : 화면은 꽉 채우지만 넘칠 수 있음
background-position : left top; : 사진 위치
background:red url('a.jpg'); no-repeat fixed center: 빨간 배경에 사진까지 스크롤해도 중간에 멈춰있음

filter : grayscale(흑백), invert(색반전) ,opacity(투명도), contrast(대비?), blur(흐릿)

























