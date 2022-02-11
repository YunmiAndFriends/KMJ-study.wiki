src : source의 약자

`onclick = "alert('Hello world')"` -> onclick : html / alert : javascript
`<script></>` : 안에 자바스크립트 코드 작성 -> html과 js코드 분리 (body에 작성하는 것이 좋음)
`<script src="./script.js"></>` : 외부 파일 불러오기
`window.onload = function() {}` : script를 head에 위치시켰을시 추가해주어야함
`var imgs = getElementsByTagName('img');` : 배열 형태로 저장 ?, 객체이름 찾아내기
* 객체 이름을 찾아내면 렌더링 후 수정 가능

window.document

BOM : Browser Object Model
전역변수, 전역함수
window:전역객체

console.log : 내역확인
alert : 경고창 / confirm : 경고창(확인,취소 버튼) / prompt : 경고창(텍스트입력받기)
*입력받은 값으로 alert를 한번더 사용할 수 있음
`console.log(location.toString(), location.href);` : 현재 url 알아내기
`console.log(location);` : url
`console.log(location.protocol);` : https://
`console.log(location.host);` : 홈페이지 이름
`console.log(location.port);` : 포트번호
`console.log(location.pathname);` : 홈페이지 주소 뒤에 붙는 주소
`console.log(location.search);` : url속 ? 뒤에 오는 정보
`console.log(loaction.hash);` : #hash?

`location.href = 'http://';`, `location = 'http://';` 같음
`location.reload();` : 새로고침









