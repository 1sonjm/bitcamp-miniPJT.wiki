* mybastis dynamicSQL
-paramterType을 map으로 전달했으나 그안의 domain객체로 전달받는 상황
+(07)각각의 if문과 값들을 원자로 전달하니 이상없이 실행됨


* BeanCreationException
-Error creating bean with name 'userController': Injection of autowired dependencies failed; 발생 
+(06)<listener>
   <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
web.xml에 누락됨


* Controller @ModelAttribute
-실행시 전부 wiring이 되고 get방식으로 param을 전달할경우 받아지지만
@ModelAttribute로는 값이 전달되지 않았다.
+(06)JSP안 form의 속성중 enctype="multipart/form-data" 은 이미지를 보낼수있지만
getParameter를 사용할 수 없었다. 하지만 spring에선 getprameter를 사용하여
mapping했었기에 값전달이 불가능했다.
