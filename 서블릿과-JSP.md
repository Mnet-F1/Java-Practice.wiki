<html>
<body>
<!--StartFragment--><h1>서블릿과 JSP</h1>
<ul>
<p>Apach, Tomcat, Oracle</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/08e2130b-8e7f-40d1-af94-02bdd1c62557">
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/7add2035-08a2-445e-99f4-e46b7949e947">
</p>
<li>아파치 : 웹 서버 기능</li>
<li>아파치 톰캣 : WAS 기능 = 웹 컨테이너</li>
<li>웹 애플리케이션은 톰캣과 같은 웹 컨테이너에서 실행되는 구조</li>
</ul>
<h1><strong>서블릿이란?</strong></h1>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/75cb5b66-74ca-40b4-b2b8-a573d9271607">
</p>
<ul>
<li>클라이언트의 요청에 따라 동적으로 서비스를 제공하는 자바 클래스. 서버 쪽에서 실행.</li>
<li>독자적으로 실행되지 못하고 JSP/Servlet 컨테이너에서 실행</li>
<li>스레드 방식</li>
</ul>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/1cb5e337-2986-434b-92cb-55656fff711a">
</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/77c7292e-7e5e-4064-878a-2667f329aef9">
</p>
<p>xml에서 매핑하기</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/e59e5075-9d99-48e0-a30b-eca294b19435">
</p>
<p>서블릿 동작 과정</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/58b2c389-8c72-4c11-8bd1-75039e70b0b2">
</p>
<p>서블릿 생명 주기</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/754f2f3f-d2ba-4972-9cb1-59a50b93a8ad">
</p>
<h3>클라이언트가 최초로 서블릿을 요청했을 때</h3>
<p>→ WAS는 서블릿이 메모리에 로드되어 있는지 확인</p>
<p>→ 최초의 요청이라면 init() 메서드를 호출하여 servlet 인스턴스를 메모리에 로드</p>
<p>→ doGet() / doPost() 메서드를 호출하여 서비스</p>
<h3>클라이언트가 동일한 서블릿을 재요청 했을 때</h3>
<p>→ WAS 서블릿이 메모리에 로드되어 있는지 확인</p>
<p>→메모리에 있으므로 이를 재사용하여 바로 doGet() / doPost() 메서드 호출하여 서비스</p>
<p>결론 : 서블릿 스레드 방식으로 동작 : 메모리에 존재하는 서블릿을 재사용함으로써 훨씬 효율적으로 동작</p>
<p></p>

<h2>GET / POST 전송 방식</h2>
<p><strong>GET</strong> : URL 주소에 데이터를 붙여서 전송하는 방식</p>
<p><strong>POST</strong> : 전송하는 데이터를 숨겨서 전송 -&gt; 보안성이 좋음</p>

  | GET 방식 | POST 방식
-- | -- | --
서블릿에 데이터를 전송할 때 | URL 뒤에 name=value 형태로 붙음 | TCP/IP 프로토콜 데이터의 body 영역에 숨겨진 채 전송
여러 개 데이터 전송할 때 | &로 구분 | body에 들어감
보안 | 취약 (노출되어 있음) | 유리
데이터 용량 | 최대 255자 | 무제한
default | 기본 전송 방식 | 지정해 줘야 함
속도 | 빠름 | 느림
주소창으로 데이터 전송 | 가능 | 불가능
사용 메서드 | doGet() | doPost()


<h3>GET 방식과 POST 방식 요청 동시에 처리하기</h3>
<pre><code class="language-java">protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
     doHandle(request, response); // doHandle 메서드 호출
}

protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
     doHandle(request, response); // doHandle 메서드 호출
}

// doHandle 메서드 정의
private void doHandle(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
     request.setCharacterEncoding(&quot;utf-8&quot;);
     // 실행 코드
}
</code></pre>
<ul>
<li>
<p>서블릿을 활용한 CalcServlet 예시</p>
<p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/084dc0a8-87a4-497e-ab6b-a7451211c6d7">
</p>
<h2>입력</h2>
<h3>HttpServletRequest request, HttpServletResponse response</h3>
<p>클라이언트가 서블릿에 요청을 하면 톰캣 컨테이너가 받음</p>
<p>사용자의 요청이나 응답에 대한 HttpServletRequest 객체와 HttpServletResponse 객체를 만듦</p>
<p>서블릿의 doGet()이나 doPost() 메서드를 호출해서 이 객체들을 전달</p>
<h3>String won = request.getParameter(”won”)</h3>
<p>name의 값을 알고 있을 때 name에 대한 전송된 값을 받아옴</p>
<h3>String[] subject = request.getParameterValues(”subject”)</h3>
<pre><code class="language-java">String[] subject = request.getParameterValues(&quot;subject&quot;);
for (String str : subject) {
     System.out.println(str);
}
</code></pre>
<p>같은 name에 대해 여러 개의 값을 얻을 때 사용 : checkbox나 select와 같이 중복값 받을 때</p>
<h3>Enumeration value = request.getParameterNames()</h3>
<pre><code class="language-java">Enumeration enu = request.getParameterNames(); // name을 모를 때
while (enu.hasMoreElements()) {
     String name = (String) enu.nextElement(); // name을 가져옴
     String[] values = request.getParameterValues(name); // 같은 name에 대해 여러 개의 값을 얻음
     for (String value : values) {
          System.out.println(value);
     }
}
</code></pre>
<p>name 값을 모를 때</p>
<h2>출력</h2>
<h3>MIME-TYPE</h3>
<p>서버(서블릿)에서 웹 브라우저로 데이터를 전송할 때는 어떤 종류의 데이터를 전송하는지 웹 브라우저에게 미리 알려줘야 빠르게 처리 할 수 있음 → 톰캣 컨테이너에서 미리 제공하는 여러 가지 전송 데이터 종류 중 하나를 지정해 웹 브라우저로 전송하게 됨</p>
<p>이 때 톰캣 컨테이너에서 미리 설정해 놓은 데이터 종류 :  MIME-TYPE</p>
<h3>I/O 스트림</h3>
<p>I/O 스트림을 통해 HTML 코드를 출력</p>
</li>
</ul>
<h2>커넥션풀 동작 과정</h2>
<ol>
<li>톰캣 컨테이너를 실행(Server)한 후 응용 프로그램(F11)을 실행</li>
<li>톰캣 컨테이너 실행 시 ConnectionPool 객체를 생성</li>
<li>생성된 커넥션 객체는 DBMS와 연결</li>
<li>select()와 같이 DB와의 연동이 필요한 경우 ConnectionPool에서 제공하는 메서드를 호출하여 연동</li>
</ol>
<h2>JNDI</h2>
<p>필요한 자원을 키/값(Key/Value) 쌍으로 저장한 후 필요할 때 키를 이용해 값을 얻는 방법</p>
<p>ex) getParameter(name)으로 값을 가져올 때</p>
<p>
<h2>Servlet & http package list</h2>
<p>JSP에서는 사용하지 않음 -> JSP의 편리함</p>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/109481825/e6e8c88d-c297-47c2-a4d1-646695de3844">
</p>
<h1>JSP란?</h1>
<p>기능 다양 → 화면 구성 복잡 → 디자이너 역할이 커짐 → 서블릿에서 화면 기능을 분리 → 개발 후 재사용성과 유지관리 수월</p>
<p>
JSP는 컨테이너에서 자바로 변환되는 과정을 거치므로 JSP에서 제공하는 스크립트 요소를 이용하면 조건이나 상황에 맞게 HTML 태그를 선택적으로 전송할 수 있음 → 화면을 동적으로 구성
</p>
<p>톰캣 컨테이너에서 JSP 변환 과정</p>
<ul>
<li>변환 단계 : JPS → JAVA 파일</li>
<li>컴파일 단계 : JAVA 파일 → 클래스 파일</li>
<li>실행 단계 : 클래스 파일을 실행하여 결과(THML, CSS, 자바스크립트 코드)를 브라우저로 전송해 출력</li>
</ul>
<!--EndFragment-->
</body>
</html>