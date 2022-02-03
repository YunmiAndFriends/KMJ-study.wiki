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

link href="https://fonts.~~"<br><br>

중첩 시 우선순위 : !important >>> style > id > class > tag<br><br>

display : inline; : 문자가 포함하는 부분만 해당 -> width, height 무시<br>
        : block; : 문자가 있는 줄 전체<br><br>

padding : 문자 안쪽 여백<br>
margin : 바깥쪽 여백<br><br>

box-sizing:border-box; : 모두 동일하게 너비, 높이 사용?<br><br>

부모와 자식의 마진이 겹치면 자식꺼 사용<br>
위 아래의 마진이 다를 때 큰 마진을 가짐<br>
left가 우선/top 이 우선<br><br>

position : static; : 기본 (아무것도 동작안함 정적)<br>
         : relative : 상대적 (동작함) offset사용가능<br>
         : absolute : 부모와 무관해짐, 있어야할 곳<br><br>

`<aside></>` : 부가내용<br><br>

------------------flex------------------<br>
display:flex;<br>
flex-direction : row -> 기본값<br>
               : reverse (반대로)<br>
               : column (열)<br>
flex-basis : 크기 지정하기 (기본이라는 의미)<br>
flex-grow : 1 : 배경영역을 균등하게 나눠 가짐 (기본0) *코드 위치에 따라 달라짐<br>
flex-shrink : 0 : 화면 크기를 줄여도 여백이 줄어들지 않음 (1이면 줄어듦)<br>
                : 1,2 두개의 부분이 있으면 1/3,2/3으로 2가 더 많이씩 줄어든다<br>
flex-wrap : nowrap : 컨테이너에 맞게 분배<br>
          : wrap : 컨테이너보다 커지면 줄바꿈이 되서 내려감<br>
          : wrap-reverse : 순서 반대로<br>
align-items : stretch : 기본값 -> 컨테이너의 높이 너비 같아짐<br>
            : flex-start : 시작점에 맞추기<br>
            : flex- end : 끝점<br>
            : baseline : 밑줄?에 맞추기<br>
justify-content : flex-start, flex-end, center : 화면 중앙 정렬<br>
align-content : space-between : 컨테이너간 간격 일정하게<br>
align-self : 한가지만 달라짐<br><br>

`flex:grow[shrink][basis];` -> 한 줄로 모아쓰기<br><br>

`order:1;` : 컨테이너 순서<br>
----------------------------------------<br><br>

column-count : 만들고 싶은 단의 개수<br>
column-width : 단의 최소 폭<br>
column-gap : 단 사이 간격<br>
column-rule-style : solid, dotted, dashed : 단 사이 선 스타일<br>
column-rule-width : 1px : 점선간격? 크기?<br>
column-rule-color : 선 색상<br>
column-span : all : 컬럼 무시, 해당 칸은 그 내용만 들어감<br><br>

***나중에 오는 코드가 우선순위가 됨!<br>
`@media(width:500px){}` : 페이지너비가 500일때 반응<br>
      `(max-width:500px){}` : 500이하<br>
      `(min-width:500px){}` : 500이상<br>
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` : 모바일 모양 안이상하게 해줌<br><br>

float:left; : 이미지가 왼쪽에 있을 때 오른쪽에 내용이 들어가게 해줌<br>
clear:both; : float위치에 따라감<br><br>

너비 값은 테두리까지 포함한다 : box-sizing:border-box; 추가 시 사라짐<br><br>

background-repeat : repeat; -> 기본값<br>
                  : repeat-x : 가로로 반복<br>
                  : repeat-y : 세로로 반복<br>
background-attatchment : scroll -> 기본값<br>
                        : fixed : 스크롤해도 배경은 안 늘어남<br>
background-size : contain : 화면 크기에 사진이 다 들어가게 -> 여백이 생길 수 있음<br>
                : cover : 화면은 꽉 채우지만 넘칠 수 있음<br>
background-position : left top; : 사진 위치<br>
background:red url('a.jpg'); no-repeat fixed center: 빨간 배경에 사진까지 스크롤해도 중간에 멈춰있음<br>
background-blend-mode : color; 색이 섞이는? 특이해짐<br>
mix-blend-mode : screen; 여러가지 합성<br><br>

-webkit, -o : filter가 아직 지원이 안되는 곳이 있음 실험적으로 사용할 때 앞에 붙임<br>
filter : grayscale(%흑백), invert(색반전) ,opacity(투명도), contrast(대비?), blur(px흐릿)<br>
transition : all 1s -> 부드럽게 전환됨(마우스가 올라갔을 때)<br><br>

transform : scaleX(0.5); x축에서 0.5변형 -> 양옆으로 좁아짐<br>
          : scaleY(0.5)<br>
          : scale(0.5,0.5) x,y 한번에 사용가능<br>
          : rotate(45deg) 회전<br>
          : skewX(45deg) 가로로 기울이기<br>
          : translateX(45px) 45만큼 오른쪽으로 이동<br>
          : matrix(2,2,0,2,45,0) 행렬?<br>
transform-origin : 100% 0 0 scale(2); 꼭짓점을 100%로 정하고 거기가 기준점이 됨<br>
                 : left top; 이렇게도 가능<br>
-> 라이브러리가 있음<br>
href="#" -> 연결은 없지만 링크처럼 보이게<br>
transition-property : all; 앞이 전환이 됐을 때 반응??<br>
transition-duration : 1s; 1초동안 전환<br>
transition : all 0.1s (위에 두개 한줄로 합쳐서)<br><br>

ceaser -> transition 만들어주는 사이트<br><br>

`<link rel="stylesheet" href="style.css">`<br>
`<style>@import url("style.css")</style>`<br><br>

minify하기 -> clean-css : 최소화한 파일은 a-min.css 이렇게 뒤에 min을 붙임<br>
cleancss -o minify.min.css minify.css : 최소화해서 minify.min.css로 저장하겠다<br><br>

stylus auto compile 설치<br>
// out: pp.css -> a.styl에 필요<br><br>

fontello : 아이콘? 폰트? 웹폰트 사용할 수 있는 사이트<br>
&#65; : A<br><br>

demo.html을 열어보면 아이콘마다 저렇게 써져있음<br><br>

font-family : fontello; 로 적용시켜주고<br>
앞에 0자리에 "&#" 붙여주기 -> &#xe811 ---> 복잡<br><br>

show codes 체크 해제 해주면 아이콘 이름 나타나게 된다<br>
`<i class="icon-github-1"></i>` -> font-family 적용 안해도 됨<br><br>

#test:before{content:"s"} : test 클래스 문자 앞에 s 가 들어감<br>
     :after 도 가능<br><br>

animate-spin : 아이콘 회전<br>















