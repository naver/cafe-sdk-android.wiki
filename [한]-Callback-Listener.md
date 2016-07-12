>해당 기능은 NAVER CAFE SDK 1.4.0 이상부터 지원합니다.

###Callback Listener

* NAVER CAFE SDK에서 제공하는 Callback Listener에 대하여 기술합니다.



--
**1. 카페SDK 시작 Listener**

네이버카페SDK 실행 시에 대한 리스너를 등록합니다.

public static void setOnSdkStartedListener(Glink.OnSdkStartedListener onSdkStartedListener)

```java

   // SDK 시작 리스너 설정.
    Glink.setOnSdkStartedListener(new Glink.OnSdkStartedListener() {
      @Override public void onSdkStarted() {
        Toast.makeText(MainActivity.this, "SDK 시작", Toast.LENGTH_LONG).show();
      }
    });
```


--
**2. 카페SDK 종료 Listener**

네이버카페SDK 종료 시에 대한 Listener를 등록합니다.

public static void setOnSdkStoppedListener(Glink.OnSdkStoppedListener onSdkStoppedListener)

```java

   // SDK 종료 리스너 설정.
    Glink.setOnSdkStoppedListener(new Glink.OnSdkStoppedListener() {
      @Override public void onSdkStopped() {
        Toast.makeText(MainActivity.this, "SDK 종료", Toast.LENGTH_LONG).show();
      }
    });
```


--
**3. 앱스킴 Listener**

앱스킴 리스너를 등록합니다. 

자세한 내용은 [[App Scheme|[한] App Scheme]] 을 참조해주세요.

public static void setOnClickAppSchemeBannerListener(
      OnClickAppSchemeBannerListener onClickAppSchemeBannerListener)

```java

   // 앱스킴 터치 리스너 설정.
    Glink.setOnClickAppSchemeBannerListener(new Glink.OnClickAppSchemeBannerListener() {
      @Override public void onClickAppSchemeBanner(String appScheme) {
        // 카페 관리에서 설정한 appScheme 문자열을 SDK에서 넘겨줍니다.
        // 각 appScheme 처리를 이곳에서 하시면 됩니다.
        Toast.makeText(MainActivity.this, appScheme, Toast.LENGTH_LONG).show();
      }
    });
```

