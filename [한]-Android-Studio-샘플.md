###제공된 샘플 실행해보기

1. Android Stuido에서 sample/navercafesdk-sample-android-studio 폴더 안의 프로젝트를 open 합니다.

2. build 합니다.

3. 정상적으로 실행되는 것을 확인합니다.

--------

###Sample 프로젝트 설정

* Sample 프로젝트를 새로 작성 시 필요한 정보를 기술합니다. (제공되는 샘플 프로젝트에는 이미 설정이 다 되어 있습니다.)

**1. 카페 SDK 사용을 위하여 init을 합니다.**

MainActivity의 onCreate에서 init 실행
```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * "네아로 개발자 센터"에서 받은 정보로 SDK를 초기화 합니다.
     * Glink의 다른 메소드를 호출하기 전에 반드시 초기화를 먼저해야 합니다.
     * 개발자 센터 주소: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

-

**2. startHome을 통하여 CAFE SDK 실행**
```java
Glink.startHome(MainActivity.this);
```

-

**3. AndroidManifest.xml 설정**
aar 라이브러리 파일에 모두 포함되어 있기에 따로 설정하지 않으셔도 됩니다.