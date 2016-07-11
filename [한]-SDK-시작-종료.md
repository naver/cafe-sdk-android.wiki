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


**4. startMenu**

네이버카페SDK를 메뉴 탭(menu)으로 실행

public static void startMenu(Activity activity)

```java

   /**
   * event 탭으로 시작.
   */
  Glink.startMenu(activity)
```


**5. startMenu(특정 게시판)**

네이버카페SDK를 특정 메뉴(menu)로 실행

public static void startMenu(Activity activity, int menuId)

```java

   /**
   * event 탭으로 시작.
   */
  Glink.startMenu(activity, 1);
```


