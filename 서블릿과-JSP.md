<html>
<body>
<!--StartFragment--><h1>서블릿과 JSP</h1>
<ul>
<li>
<p>Apach, Tomcat, Oracle</p>
<p>아파치 : 웹 서버 기능</p>
<p>아파치 톰캣 : WAS 기능 = 웹 컨테이너</p>
<p>웹 애플리케이션은 톰캣과 같은 웹 컨테이너에서 실행되는 구조</p>
<p>
![img1 daumcdn](https://github.com/Mnet-F1/Java-Practice/assets/109481825/0565ac02-c17f-42f5-98d1-df3a09a77795)
</p>
</li>
</ul>
<h1><strong>서블릿이란?</strong></h1>
<ul>
<li>클라이언트의 요청에 따라 동적으로 서비스를 제공하는 자바 클래스. 서버 쪽에서 실행.</li>
<li>독자적으로 실행되지 못하고 JSP/Servlet 컨테이너에서 실행</li>
<li>스레드 방식</li>
</ul>
<p>
![jsp1](https://github.com/Mnet-F1/Java-Practice/assets/109481825/922aa346-3368-4f3a-a1e6-34769c5335f1)
</p>
<p>
![jsp2](https://github.com/Mnet-F1/Java-Practice/assets/109481825/11a0ee50-8bd7-4b3c-a98f-f6c9b4de6ce4)
</p>
<p>
![img1 daumcdn](https://github.com/Mnet-F1/Java-Practice/assets/109481825/d2431919-94ed-4b59-811a-5781905f74ca)
</p>
<p>xml에서 매핑하기</p>
<p>
![매핑명](https://github.com/Mnet-F1/Java-Practice/assets/109481825/36ffe235-7b06-4e97-acb0-2c150e5852fb)
</p>
<p>서블릿 동작 과정</p>
<p>
![톰캣](https://github.com/Mnet-F1/Java-Practice/assets/109481825/731174b7-688f-41db-a0f7-f11e5db4b9a1)
</p>
<p>서블릿 생명 주기</p>
<p>
![서블릿주기](https://github.com/Mnet-F1/Java-Practice/assets/109481825/15b296a5-5e29-482a-b4e6-0cb116de63e8)
</p>
<h3>클라이언트가 최초로 서블릿을 요청했을 때</h3>
<p>→ WAS는 서블릿이 메모리에 로드되어 있는지 확인</p>
<p>→ 최초의 요청이라면 init() 메서드를 호출하여 servlet 인스턴스를 메모리에 로드</p>
<p>→ doGet() / doPost() 메서드를 호출하여 서비스</p>
<h3>클라이언트가 동일한 서블릿을 재요청 했을 때</h3>
<p>→ WAS 서블릿이 메모리에 로드되어 있는지 확인</p>
<p>→메모리에 있으므로 이를 재사용하여 바로 doGet() / doPost() 메서드 호출하여 서비스</p>
<p>결론 : 서블릿 스레드 방식으로 동작 : 메모리에 존재하는 서블릿을 재사용함으로써 훨씬 효율적으로 동작</p>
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
![SE-c9ee730d-79ee-48d2-b9ee-d1d82a1cf870](https://github.com/Mnet-F1/Java-Practice/assets/109481825/ec528a50-bca6-461f-9316-a186e7dd29b6)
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
<p>같은 name에 대해 여러 개의 값을 얻을 때 사용</p>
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
<h1>JSP란?</h1>
<p>기능 다양 → 화면 구성 복잡 → 디자이너 역할이 커짐 → 서블릿에서 화면 기능을 분리 → 개발 후 재사용성과 유지관리 수월</p>
<p>톰캣 컨테이너에서 JSP 변환 과정</p>
<ul>
<li>변환 단계 : JPS → JAVA 파일</li>
<li>컴파일 단계 : JAVA 파일 → 클래스 파일</li>
<li>실행 단계 : 클래스 파일을 실행하여 결과(THML, CSS, 자바스크립트 코드)를 브라우저로 전송해 출력</li>
</ul>
<!--EndFragment-->
</body>
</html>