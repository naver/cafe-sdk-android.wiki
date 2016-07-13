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

앱스킴 Listener를 등록합니다. 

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



--
**4. 카페 가입 Listener**

카페 가입 Listener를 등록합니다. 

public static void setOnJoinedListener(Glink.OnJoinedListener onJoinedListener)

```java

   // 카페 가입 리스너를 설정.
    Glink.setOnJoinedListener(new Glink.OnJoinedListener() {
      @Override public void onJoined() {
        Toast.makeText(MainActivity.this, "카페에 가입하였습니다.", Toast.LENGTH_SHORT).show();
      }
    });
```

--
**5. 게시글 등록 Listener**

게시글 등록 Listener를 등록합니다. 

public static void setOnPostedArticleListener(
      Glink.OnPostedArticleListener onPostedArticleListener)

```java

   /** 게시글 등록 Listener를 설정.
     * @param menuId 게시글이 등록된 menuId
     * @param imageCount 첨부한 image 갯수
     * @param videoCount 첨부한 video 갯수
     **/
    Glink.setOnPostedArticleListener(new Glink.OnPostedArticleListener() {
      @Override public void onPostedArticle(int menuId, int imageCount, int videoCount) {
        String message = String.format("게시글이 작성되었습니다. (from listener, 메뉴: %d)", menuId);
        Toast.makeText(MainActivity.this, message, Toast.LENGTH_SHORT).show();
      }
    });
```


--
**6. 댓글 등록 Listener**

댓글 등록 Listener를 등록합니다. 

public static void setOnPostedCommentListener(
      Glink.OnPostedCommentListener onPostedCommentListener)

```java

   // 댓글 등록 리스너를 설정.
    Glink.setOnPostedCommentListener(new Glink.OnPostedCommentListener() {
      @Override public void onPostedComment(int articleId) {
        String message = String.format("댓글이 작성되었습니다. (from listener, 게시글: %d)", articleId);
        Toast.makeText(MainActivity.this, message, Toast.LENGTH_SHORT).show();
      }
    });
```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**7. 투표 완료 Listener**

투표 완료 Listener를 등록합니다. 

투표가 있는 게시글에서 투표를 하였을 시 발생합니다.

public static void setOnVotedListener(Glink.OnVotedListener listener)

```java

   // 투표 완료 리스너를 설정.
    Glink.setOnVotedListener(new Glink.OnVotedListener() {
      @Override public void onVoted(int articleId) {
        String message = String.format("투표가 완료 되었습니다. (from listener, 게시글: %d)", articleId);
        Toast.makeText(MainActivity.this, message, Toast.LENGTH_SHORT).show();
      }
    });
```


--
>해당 기능은 NAVER CAFE SDK 1.6.0 이상부터 지원합니다.

**8. 위젯 스크린샷 버튼 클릭 Listener**

위젯 스크린샷 버튼 클릭 Listener를 등록합니다. [[위젯|[한] 위젯]]을 참조해 주세요.

위젯에서 스크린샷 버튼을 클릭 시에 발생하는 이벤트. 

(해당 이벤트에 스크린샷을 찍는 기능을 넣어야 스크린샷이 동작합니다)


public static void setOnWidgetScreenshotClickListener(Glink.OnWidgetScreenshotClickListener onWidgetScreenshotClickListener);
```java

  /**
   * 위젯 스크린샷 버튼 클릭 리스너를 설정합니다.
   */
  Glink.setOnWidgetScreenshotClickListener(new Glink.OnWidgetScreenshotClickListener() {
      @Override public void onScreenshotClick() {
        //TODO 스크린 캡쳐 및 CAFE SDK 실행. (아래는 sudo 코드)
        String uri = screenCapture();
        Glink.startImageWrite(getActivity(), "title", uri);
      }
    });
```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**9. 녹화 완료 Listener**

녹화 완료 Linstener를 등록합니다.

녹화 완료시 이벤트가 발생합니다.

public static void setOnRecordFinishListener(OnRecordFinishListener onRecordFinishListener) 
```java

  /** 녹화 완료 리스너 등록
   * 동영상 녹화 기능을 사용 할지 결정한다
   *
   * @param uri 동영상이 녹화된 파일 경로에 대한 uri
   */
  Glink.setOnRecordFinishListener(new Glink.OnRecordFinishListener() {
      @Override public void onRecordFinished(String uri) {
        Glink.startVideoWrite(MainActivity.this, -1, "title", "subject", uri);
      }
    });
```