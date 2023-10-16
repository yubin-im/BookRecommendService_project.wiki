# 로그인

![image](https://github.com/yubin-im/BookRecommendService_MVC2_Project/assets/141232792/9da43b61-6dc5-43f1-b712-2770fa259945)

### 구현 방법

1. 클라이언트에게 입력 받은 데이터를 UserDTO에 채워 넣고(getter, setter활용)
2. 그 값을 UserDAO에서 데이터 베이스에 있는 데이터인지 확인 후 일치 하면 로그인 합니다.
3. loginAction.jps로 이동하고 로그인 정보를 세션에 저장 후 main.jsp 페이지로 이동합니다.

### 로그인을 구현 할 때 만났던 문제점

로그인을 할 때 데이터 베이스로 데이터가 바로 이동하다 보니까 (preparedStatement를 써서 쿼리문을 만들었으면 괜찮은데 처음에 만들 때는 잘 몰라서 그렇게 개발을 하지 못했습니다) 

“ ‘ ”나 “ = ” 같이 데이터 베이스에서 사용하는 특수 문자 같은 것들이 sql문 exception을 일으켰었습니다.

### 해결 방법

preparedStatement를 사용하는 것이 가장 옳은 방법이었겠지만, 당시에 저는 자바스크립트를 사용하여 DB sql문에 사용되는 특수문자는 사용할 수 없게 끔 코드를 수정하였습니다.
