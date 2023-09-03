# html, jsp Part
****Emp : 화면에 보여줄 정보가 있을 때

****Action : 정보를 보여줄 필요가 없어서 그냥 실행 결과만 알려줄 때

![jsp part](https://github.com/Mnet-F1/Java-Practice/assets/75743050/688d9217-71c6-4ea6-934f-2b99d26c4095)



***
>**conn.setAutoCommit**

oracle cmd 에서는 commit을 해야 데이터가 저장된다

Eclipse에서는 commit하는 과정이 없었는데 db에 자동저장 되는 걸 보고 의아했다

우리가 사용하는 jdbc에서 Connection이라는 클래스는 
.setAutoCommit(boolean)이라는 메소드가 있고

기본설정이 **true**이기 때문에 

**개발자가 코드상에서 commit/rollback을 하지 않아도,**
**프로그램이 정상으로 끝나면, commit**

**실행 중 에러가 발생하면, 자동으로 rollback을 해준다.**

혹여나 자동커밋을 해제하고 싶다면?

> `conn.setAutoCommit(false)`

> //sql 작업

> `conn.commit()`

> `conn.setAutoCommit(true)`
> //기본설정이 true이므로 다시 바꿔주자
***

# java part

![java part](https://github.com/Mnet-F1/Java-Practice/assets/75743050/a86b4bad-12da-403b-b8b8-18f0fd2c05b9)

insert , update 는 sql문에 넣을 데이터가 필요하므로 board를 argument로 받는다

즉, 실행할 sql문의 구조에 따라 트랜잭션 메소드의 인자들이 적절히 달라져야한다

※jdbc와 연결할 때 열어둔 connection이나 resultset은 항상 close하는 습관들이기
connectionPool을 사용할 때는 releaseConnection으로 반환
 