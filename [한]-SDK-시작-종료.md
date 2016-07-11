###SDK 시작/종료

* NAVER CAFE SDK를 시작/종료하기 위한 메소드에 대하여 기술합니다.



--
**1. StartHome**

네이버카페SDK를 기본 탭(home)으로 실행

public static void startHome(Activity activity)

```java

   /**
   * home 탭으로 시작.
   */
  Glink.startHome(activity)
```

--
**2. startNotice**

네이버카페SDK를 공지 탭(notice)으로 실행

public static void startNotice(Activity activity)

```java

   /**
   * notice 탭으로 시작.
   */
  Glink.startNotice(activity)
```

--
**3. startEvent**

네이버카페SDK를 이벤트 탭(event)으로 실행

public static void startEvent(Activity activity)

```java

   /**
   * event 탭으로 시작.
   */
  Glink.startEvent(activity)
```

--
**4. startMenu**

네이버카페SDK를 메뉴 탭(menu)으로 실행

public static void startMenu(Activity activity)

```java

   /**
   * menu 탭으로 시작.
   */
  Glink.startMenu(activity)
```

--
**5. startMenu(특정 게시판)**

네이버카페SDK를 특정 게시판으로 실행

public static void startMenu(Activity activity, int menuId)

```java

   /**
   * 특정 menu 탭으로 시작.
   */
  Glink.startMenu(activity, 1);
```


--
**6. startProfile**

네이버카페SDK를 프로필 탭(profile)으로 실행

public static void startProfile(Activity activity)

```java

   /**
   * profile 탭으로 시작.
   */
  Glink.startProfile(activity)
```


--
**7. startArticle**

네이버카페SDK를 특정 게시글로 실행

public static void startArticle(Activity activity, int articleId)

```java

   /**
   * 특정 게시글로 바로 시작.
   */
  Glink.startArticle(activity, 121);
```


--
**8. startWrite**

네이버카페SDK를 글쓰기 작성 화면으로 실행

public static void startWrite(Activity activity, int menuId, String subject, String text)

```java

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   */
  public static void startWrite(activity, 1, "title", "text")
```


--
**9. startImageWrite**

네이버카페SDK를 이미지 첨부 글쓰기 작성 화면으로 실행

public static void startImageWrite(Activity activity, int menuId, String subject, String text, String imageUri)

```java

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param imageUri 유효한 경로이면 이미지를 첨부하여 글쓰기 화면에 진입합니다.
   */
  Glink.startImageWrite(activity, 1, "title", "text", imageUri)
```


--
**10. startVideoWrite**

네이버카페SDK를 동영상 첨부 글쓰기 작성 화면으로 실행

public static void startVideoWrite(Activity activity, int menuId, String subject, String text, String videoUri)

```java

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param videoUri 유효한 경로이면 동영상을 첨부하여 글쓰기 화면에 진입합니다.
   */
  Glink.startImageWrite(activity, 1, "title", "text", videoUri)
```


--
**11. stop**

네이버카페SDK를 종료합니다.

public static void stop(final Activity activity)

```java

   /**
   * 카페 SDK를 종료합니다.
   */
  Glink.stop(activity)
```


--
**12. isShowGlink**

카페 SDK가 노출되어 있는지 체크합니다

public static boolean isShowGlink(Activity activity)

```java

   /**
   * 카페 SDK가 노출되어 있는지 체크합니다.
   *
   * @return true이면 노출된 상태이고, false이면 노출되지 않은 상태입니다.
   */
  Glink.isShowGlink(activity)
```