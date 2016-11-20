
# **Clone**
![folder](http://i64.tinypic.com/e0r6mu.jpg)


# **11/20**
xml : UI

java : 기능

<!-- android:id="@+id/inputIdEdit" :  ID text 필드의 id를 inputIdEdit으로 지정-->


ID ex)

xml : android :id= "@+id/loginBtn"

java : loginBtn = (Button)fintViewByld(R.id.loginBtn);

public void onButtonCliked(view V)

{

	Intent myIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://m.naver.com"));

		startActivity(myIntent);

/*

	Intent myIntent = new Intent(Intent.ACTION_VIEW, U ri.parse("tel:010-1000-1000"));

		startActivity(myIntent);

*/

}

=> 1. 버튼 누르면 네이버 열리게

=> 2. 버튼 누르면 전화 창 열리게

인텐트 이용 하면 간단.


/* toast : 안드로이드에서 간단한 메시지를 잠깐 보여줄수 있는 방법.*/




### **@ setContentView**

네이버 블로그 : [setContentView링크](http://blog.naver.com/highkrs/220659011959)

setContentView(R.layout.activity_splash);

: 레이아웃 리소스(xml)를 activity(java)에 적용
: 어떻게 이 id가 xml레이아웃 파일을 가리킬수 있는가? -> 안드로이드에서는 자동으로 리소스 관리해주는 기능이 있다. 

안드로이드에서 생성하는 모든 리소스에 자동으로 아이디를 부여한다 -> R.java파일
이미지를 넣거나, 레이아웃을 생성하거나, view에 아이디를 부여하거나 등등 모든 리소스 작업이 R클래스 내부에 자동으로 아이디 생성하게된다.

### **@ findViewById**

 goGithubBtn = (Button)findViewById(R.id.goGitub);
- 레이아웃 안에 있는 뷰들을 가져와 사용

  /*  findViewById로 id부여한 view들을 가져와서 사용할수 있게 한다.*/


Q : id는 setContentView안한곳에도 쓸 수 있나?

## **Github로 가는 버튼 추가**

![](http://kinimage.naver.net/20161120_122/1479647978657Ybaya_PNG/1479647978561.PNG)


![](http://kinimage.naver.net/20161120_41/1479647869847ykvNc_PNG/1479647869736.PNG)



### **java Login activity:**


![](http://kinimage.naver.net/20161120_253/1479645510695YXzde_PNG/1479645510613.PNG)


### **xml activity_login:**


![](http://blogfiles.naver.net/MjAxNjExMjBfMjcy/MDAxNDc5NjQ1MjQ2Mjc3.hwM_C6lq6jBrzK1QcX_iuq5jolg7qHSCdhkB7aBygYUg.NMRCWQCDkT3SQxEbFCB5j2PQ-cVb_g5oNXfm5BFDHkcg.PNG.littlecold2/2016-11-20%2021;33;40.png)






