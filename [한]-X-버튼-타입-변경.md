## X 버튼 타입 변경

X 버튼 클릭 시 동작할 타입을 변경한다.

> * X 버튼 옵션 변경 기능은 플러그 SDK 2.2.0 이상부터 지원한다.  


![theme](https://oss.navercorp.com/GLink/Android-public/blob/master/guide/images/wiki/xbutton_wiki.png?raw=true)

```
X 버튼 클릭 시 닫기 기능으로 동작할 지 접기 기능으로 동작할 지 결정할 수 있다.

접기 : X 버튼 클릭 시 PLUG 창이 닫히고 다시 열면 마지막으로 보던 화면으로 시작한다.
닫기 : X 버튼 클릭 시 PLUG 창이 닫히고 다시 열면 무조건 처음부터 시작한다.
```

setXButtonTypeClose() 메서드로 타입을 변경한다.

> default 타입은 접기이다.

```java
/**
* X버튼 닫는 타입을 결정한다
*
* @param use true일 경우 닫기 기능이고 false일 경우 접기 기능이다.
* default 는 false 이다.
*/
public static void setXButtonTypeClose(Activity activity, boolean use);
```
use 값이 true 일 경우 닫기, false 일 경우 접기이다.


다음은 X 버튼 타입 변경을 구현한 예다.

```java
Glink.setXButtonTypeClose(activity, false); 
```