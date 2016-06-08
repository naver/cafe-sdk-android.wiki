###API 레퍼런스 Glink
네이버 카페 SDK를 제어하는 클래스. 

Glink 클래스의 메서드를 사용해 네이버 카페 SDK를 초기화하거나 시작, 중지하는 기능을 구현한다.

Glink 클래스의 메서드는 다음과 같다.


* init()
* isShowGlink()
* popBackStack()
* setGameUserId() 
* startEvent()
* startImageWrite()
* startHome()
* startMenu()
* startNotice()
* startProfile()
* startVideoWrite()
* startWrite()
* stop()

---
###**init()**

public static void init(String clientId, String clientSecret, int cafeId);

네이버 카페 SDK를 초기화한다.

파라미터|설명
---|---
clientId|String: 클라이언트 아이디. 네이버 아이디로 로그인에 애플리케 이션을 등록하고 받은 값이다.
clientSecret|String: 클라이언트 시크릿. 네이버 아이디로 로그인에 애플리케 이션을 등록하고 받은 값이다.
cafeId|int: 카페 ID. 네이버 카페 관리 페이지의 URL 가운데 clubid 파라미터의 값이다.

반환값|설명
---|---
없음|



    ￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼//네이버 아이디로 로그인 정보와 카페 ID로 네이버 카페 SDK를 초기화한다. 
    Glink.init(“abcd”, "aaaa", 33);