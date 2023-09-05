<html>
<body>
<!--StartFragment--><h2><strong>1. 지시자: &lt;%@ %&gt;</strong></h2>
<ul>
<li>jsp 페이지의 전반적인 동작이나 속성을 설정한다.</li>
<li>어떤 부분을 import해와서 써야 할지, 인코딩방식은 어떻게 될지 등등…</li>
</ul>
<h3>1. page 지시자</h3>
<pre><code>ex)
&lt;%@ page import=&quot;test.jdbc.ConnectionPool,test.jdbc.Board,java.sql.*,java.util.Date&quot;&gt;

&lt;%@ page language=&quot;java&quot; contentType=&quot;text/html; charset=UTF-8&quot; pageEncoding=&quot;UTF-8&quot;%&gt;
</code></pre>
<ul>
<li>jsp페이지의 문서 타입, 언어, import문 등을 설정할 때 사용한다.</li>
</ul>
<h3>2. include 지시자</h3>
<pre><code class="language-java">ex)
&lt;%@ include file=&quot;header.jsp&quot; %&gt;
</code></pre>
<ul>
<li>다른 jsp페이지나 외부 리소스를 현재 페이지에 포함시킬 때 사용한다.</li>
<li>예시 그림</li>
</ul>
<img src="https://github.com/Mnet-F1/Java-Practice/assets/112153004/2e2b497c-bbc1-45f0-ae2e-0bcdf5c08117">
<h3>3. Taglib 지시자</h3>
<pre><code class="language-java">&lt;%@ taglib prefix=&quot;접두사&quot; uri=&quot;URI&quot; %&gt;

ex)
&lt;%@ taglib uri=&quot;&lt;http://java.sun.com/jsp/jstl/core&gt;&quot; prefix=&quot;c&quot; %&gt;
</code></pre>
<ul>
<li>JSTL(JavaServer Pages Standard Tag Library) 또는 사용자 지정 태그 라이브러리의 선언을 할 때 사용한다.</li>
<li>JSTL은 JSP 페이지에서 반복문, 조건문, 데이터 출력 및 포맷팅, 데이터베이스 액세스 등과 같은 작업을 수행하는 데 도움을 주는 태그들로 구성되어있는 라이브러리</li>
</ul>
<pre><code class="language-java">ex)
&lt;%@ taglib prefix=&quot;c&quot; uri=&quot;&lt;http://java.sun.com/jsp/jstl/core&gt;&quot; %&gt;

&lt;c:forEach items=&quot;${myArray}&quot; var=&quot;item&quot;&gt; //EL 작성법 사용 (반복문)
    &lt;c:out value=&quot;${item}&quot; /&gt;
&lt;/c:forEach&gt;
</code></pre>
<h2><strong>2. 선언부: &lt;%! %&gt;</strong></h2>
<ul>
<li>변수와 메서드를 선언하는 부분</li>
<li>변수와 메서드는 페이지 내 어디서나 접근 가능한 필드와 메소드를 의미한다.</li>
<li>표현식 &lt;% %&gt;에서 변수를 선언하는 것과 다르지 않지만 메소드를 작성할 수 있다는 점에서 다르다.</li>
</ul>
<pre><code class="language-java">&lt;%-- 변수 및 메소드 선언 --%&gt; 
	&lt;%! 
		int a; 
		int b;
		
		public int sum(int a, int b) {
		return a + b;
		}
	%&gt;

	&lt;%-- 자바 코드 삽입 --%&gt;
	&lt;% 
		a = 10;
		b = 20;
		out.println(sum(a, b));
	%&gt;
</code></pre>
<ul>
<li><strong>loginAction.jsp 적용 예제</strong></li>
</ul>
<pre><code class="language-java">&lt;%!
static String url =  &quot;jdbc:oracle:thin:@localhost:1521:xe&quot;; // database마다 url은 모두 다르다. 각 DB회사 홈페이지에서 찾으면 됨.
static String user = &quot;hr&quot;;
static String password = &quot;hr&quot;;

	private static Board select(Board input) throws SQLException {
		ConnectionPool pool = ConnectionPool.getInstance(url, user, password, 3, 5, true, 500); // 커넥션pool 객체 생성
		Connection conn = pool.getConnection(); //커넥션pool로부터 오라클DB와 연동
		Statement stmt = conn.createStatement(); // DB와 java가 통신하기 위해 Statement 생성
		String sql = &quot;select * from board where email = '&quot; + input.getEmail() + &quot;'and pwd = '&quot;+ input.getPwd() + &quot;'&quot;; //java로부터 받은 id,pwd로 sql문 작성
		
		// 4. execute (sql)
		ResultSet result = stmt.executeQuery(sql); //java로부터 받은 id,pwd로 DB에서 sql문 실행하고 결과를 ResultSet에 담음.
				
		Board board = null;
		// 5. result( , int, recordset) = read한 값을 resultset으로
		// 6. get data
		while (result.next()) { //sql문이 정상적으로 실행되면 그 결과를 가지고 Board 객체 생성 
			board = new Board(result.getInt(1), result.getString(2), result.getString(3), result.getString(4), 
					result.getString(5),result.getString(6),result.getDate(7),result.getInt(8),result.getInt(9),
					result.getInt(10),result.getInt(11),result.getString(12)); //인덱스 번호로 쓰지 않고 보통 컬럼명을 사용함.
		}
		System.out.println(board); // 만들어진 board객체 출력
				
		result.close(); // '5.'를 닫음.
		stmt.close(); // Statement 닫음.
		pool.releaseConnection(conn); //커넥션을 반환
		return board; // 생성된 board 객체를 반환
	}
	
%&gt;
</code></pre>
<h2><strong>3. 표현식 &lt;%= %&gt;</strong></h2>
<ul>
<li>jsp 페이지에서 변수나 표현식의 값을 출력할 때 사용한다.</li>
<li>동적인 데이터를 간편하게 출력하는데 유용하다.</li>
</ul>
<pre><code class="language-java">	&lt;%
    String msg = &quot;&quot;;
	if (board == null) {
		msg = &quot;사용자 아이디 또는 패스워드가 틀렸습니다. 다시 입력하세요.&quot;;
	%&gt;
	&lt;%=msg%&gt; -&gt; 변수를 화면에 보여주게 됨. (변수를 출력)
	&lt;%
	} else {
	%&gt;
	id : &lt;%=board.getEmail() %&gt;&lt;br&gt;
pwd : &lt;%=board.getPwd() %&gt;
	&lt;%
	}
	%&gt;
</code></pre>
<h2><strong>4. &lt;% %&gt; 스크립트릿태그</strong></h2>
<ul>
<li>jsp 페이지 내에서 java코드를 실행할 때 사용한다.</li>
</ul>
<h2>5. &lt;%- -  - -%&gt; 태그</h2>
<ul>
<li>jsp페이지 내에서 주석처리를 할 때 사용</li>
<li>보통은 html의 주석태그를 사용한다.</li>
</ul>
<h3>*정리 표</h3>


구분 | JSP 태그 | 용도
-- | -- | --
지시자 | <%@    %> | 페이지 속성 지정
주석 | <%--  --%> | 주석 처리
선언 | <%!     %> | 변수, 메소드의 선언
표현식 | <%=    %> | 결과값 출력
스크립트릿 | <%     %> | JAVA 코드 삽입

<p>
<h2>JSP 표준 action태그</h2>
<h3>&lt;JSP 액션태그를 사용하는 이유&gt;</h3>
<p>JSP 페이지에서 Java 코드 블록을 사용하지 않고도 동적 웹페이지를 생성하는데 도움을 준다. 즉, java 코드로 작성하면 복잡했던 코드를 간소화할 수 있고, 정보들을 처리하는 실행영역과 화면을 보여주는 뷰 영역을 분리하여 가독성을 향상시키고 유지관리를 쉽게 할 수 있다.</p>
<h2><strong><a href="jsp:useBean">&lt;jsp:useBean&gt;</a></strong></h2>
<ul>
<li>javaBean 객체를 생성할 수 있는 태그 (javaBean : 재사용이 가능한 java클래스)</li>
<li>즉, 이 태그를 통해 java클래스의 객체를 생성할 수 있다.</li>
</ul>
<pre><code class="language-html">&lt;jsp:useBean id=&quot;고유 별명&quot; class=&quot;패키지명을 포함한 클래스 이름&quot; scope=&quot;사용할 영역&quot;/&gt;

//ex)
pakage 경로 = test.jdbc.User
User emp = new User();//java식 객체생성//변경
&lt;jsp:useBean id=&quot;emp&quot; class=&quot;test.jdbc.User&quot; scope=&quot;page&quot;/&gt;
</code></pre>
<ul>
<li>id는 객체 생성 시, 만드는 변수명에 해당하는 부분으로 고유 이름명을 사용한다.</li>
<li>class는 클래스 이름을 작성하는 부분으로 해당 클래스가 존재하는 패키지 경로를 다 포함하여 작성해야한다.</li>
<li>scope는 javaBean 객체를 어느 영역까지 사용할지 결정하는 값이다. (범위 : page/request/ session/ application)
<ul>
<li>page : 자바빈 클래스를 현재 페이지 내에서만 사용가능</li>
<li>request : 리퀘스트 요청을 받고 처리가 완료될 때까지 유지</li>
<li>session : 세션 영역이 유지되는 동안 (브라우저 종료 전까지) 사용 가능</li>
<li>application : 서버 종료 전까지 유지</li>
</ul>
</li>
</ul>
<h2><strong><a href="jsp:setProperty">&lt;jsp:setProperty&gt;</a><a href="jsp:getProperty">&lt;jsp:getProperty&gt;</a></strong></h2>
<ul>
<li>java에서 getter/setter 메서드를 javaBean으로 사용하는 형태이다.</li>
<li>이 태그를 통해 java 클래스의 get, set메서드들을 사용할 수 있다.</li>
</ul>
<pre><code class="language-html">&lt;jsp:setProperty property=&quot;name의 필드명&quot; name=&quot;javaBean의 객체명(id)&quot; value=&quot;넣을 값&quot;/&gt;
&lt;jsp:setProperty property=&quot;name의 필드명&quot; name=&quot;javaBean의 객체명(id)&quot; param=&quot;파라미터명&quot;/&gt;
&lt;jsp:getProperty property=&quot;name의 필드명&quot; name=&quot;javaBean의 객체명(id)&quot;/&gt;

ex)
//set// '*': 클라이언트로부터 받은 모든 파라미터 값을 emp의 모든 set메서드에 적용
&lt;jsp:setProperty property=&quot;*&quot; name=&quot;emp&quot;/&gt;

Date regDate = new Date();
&lt;jsp:setProperty property=&quot;regdate&quot; name=&quot;emp&quot; value=&quot;&lt;%=regDate %&gt;&quot;/&gt;
// = emp.setRegdate(regDate);//get
&lt;jsp:getProperty property=&quot;name&quot; name=&quot;emp&quot;/&gt;
// = emp.getName();
</code></pre>
<ul>
<li>name은 javaBean객체명을 의미한다. 따라서, useBean태그의 id와 동일해야 한다.</li>
<li>property는 해당 javaBean 객체의 속성 즉, 필드를 의미한다.</li>
<li>value는 property에 할당할 값을 지정한다.</li>
<li>param은 클라이언트로부터 받아오는 파라미터 값을 불러온다.(ex. &lt;input name=&quot;userName&quot;&gt;에서 &quot;userName&quot;을 param=&quot;userName&quot;으로 설정하면 input 태그에서 입력받아온 파라미터 값을 불러오게 된다.)</li>
<li>property에 *을 사용하면 클라이언트로부터 받는 모든/일부 파라미터 값을 해당 필드에 할당한다.</li>
</ul>
<p>이러한 코드들을 사용하면 웹구조를 좀 더 모듈화할 수 있고 유지보수성과 가독성이 좋아진다.</p>
<!--EndFragment-->
</body>
</html>