# Ajax(Asynchronous JavaScript And XML)
[w3School](https://www.w3schools.com/xml/ajax_intro.asp),[wikipedia](https://en.wikipedia.org/wiki/Ajax_(programming))

* 기존 웹과 데이터가 교환되는 구조 비교
![기존webApplication과 차이](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Ajax-vergleich-en.svg/585px-Ajax-vergleich-en.svg.png)

>일반적인 web application과 마찬가지로 httpRequest를 통해 요청하지만 그 요청의 header를 임의적으로 만들어주어야 한다.
>Ajax는 client가 javascript로 call했을때 xml서버를 같이 거치거나 xml서버만을 거치게 된다.
>또한 반환값으로 html외에 xml,javascript data를 전달해주고 그 값을 client가 Ajax engine을 거쳐서 html과 css data를 응답해준다.
>그리고 받은 값을 동적으로 변경시켜주기위해 JavaScript를 사용했지만 JavaScript를 캡슐화한 jQuery를 사용하여서
>페이지 이동을 통한 전환이 아닌 변경하고자 하는 일부외엔 유지한채 변경할수있다.
>기존에는 xml을 사용했지만 최근엔 JSON을 이용한다.


* 기존 웹과의 데이터 동기화의 차이
![synchronous & asynchronous](http://adaptivepath.org/uploads/archive/images/publications/essays/ajax-fig2_small.png?timestamp=1490836612690)
>흐름이 동기화 되어 요청을 하더라도 그에 따른 모든 HTML과 css들이 구성되어
>전달되길 기다리는게 아닌 비동기적으로 부분만 load할 수 있는 것 이다.

* ajax 연결 방식
1.xmlHttpRequest 생성
2.open(method,url,동기화T/F) 를 통한 연결
3.callback function 지정
4.send(data) -> request 실행
-get은 head에 post는 body에 내용이 들어가기에 null / data를 넣어야함
5.callback function 실행



`    // XMLHttpRequest Object GET`
    `var request = null;`
    	`try{`
    		`request = new XMLHttpRequest();`
    		`//Debug..`
    		`//alert ("XMLHttpRequest() 로 request instancet생성완료");`
    	`}catch(trymicrosoft){`
    		`try{`
    			`request = new ActiveXObject("Msxml2.XMLHTTP");`
    			`//Debug..`
    			`//alert ("ActiveXObject(Msxml2.XMLHTTP) 로 request instancet생성완료");`
    		`}catch(othermicrosoft){`
    			`try{`
    				`request =new ActiveXObject("Microsoft.XMLHTTP");`
    				`//Debug..`
    				`//alert ("new ActiveXObject(Microsoft.XMLHTTP) 로 request instancet생성완료");`
    			`}catch(failed){`
    				`request = null;`
    			`}`
    		`}`
    	`}`
	
    	`if( request == null ){`
    		`alert ("request객체 생성시 error 발생함.");`
    	`}`


    `//phone 번호를 server로 GET 방식 전송 function    `
    `function getCustomerInfo(){`
    	`var phone = document.getElementById("phone").value;`
    	`var url ="02afterAjax-orderServer.jsp?phone="+phone;`
    	`//Debug..`
    	`//alert(url);`
	
    	`//request GET 방식 , 해당url , 비동기로 연결할 것을 결정 : 연결초기화`
    	`request.open("GET",url,true);`

    	`//updatePage()호출 지정(Call Back function 지정)			`
    	`request.onreadystatechange =  updatePage;`
	
    	`//request : GET`
    	`request.send(null);`
    `}`

    `//Call Back Method `
    `function updatePage(){`
	
    	`if(request.readyState == 4){`
    		`//상태코드 200확인`
    		`if(request.status == 200){`
    			`var value = request.responseText;`
    			`// 공백문자제거 `
    			`var customerAddress =  trim(value);`
			
    			`//Debug..`
    			`alert("Server에서 받은 내용 : \n"+customerAddress);`
			
    			`//server 에서 전송받은 주소 html에 적용`
    			`document.getElementById("address").value = "\n"+customerAddress;`
    		`}else{`
    			`alert("에러 발생 : "+request.status);`
    		`}`
    	`} `
    `}`

    `//trim 정의 Function`
    `function trim(str) {  `
  		`return str.replace(/^\s\s*/, '').replace(/\s\s*$/, '');  `
  `}`