* Restful System || Representational state transfer (REST) 이란
>
기존의 구축되있던 웹서버내의 기능들을 browser가 아닌 다른 형태의 기기에서
접근하기 위해선 별도의 application서버가 필요했다.
그점을 개선하기위해 단순히 Data만을 다른기종에 전달하여 기존 기능들을 재활용 하고자했다.
그러하기 위해 JSON(Java Script Object Notaion)로 정형화된 DATA전달 방식을 사용하여 전달해준다.

* [JSON(Java Script Object Notation)](http://www.json.org/)
>
문자를 기반으로 일련의 데이터를 전송하기 위한방식
사용방식이 정형화되있기에 다양한 언어에서도 사용이 가능하다.

* [Jackson](https://github.com/FasterXML/jackson)
>
JSON의 훌륭한 전달방식은 다양한 Data를 전송함에 문제가 없었지만
그 Data를 parsing & generating 할때 복잡한 일련의 과정을 반복 해야하기에 
대신하여 내부적으로 처리해주는 기능을 제공한다
