
# **Clone**
![folder](http://i64.tinypic.com/e0r6mu.jpg)


# **11/20 소스 분석 및 안드로이드 공부**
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

## **#Github로 가는 버튼 추가**

![](http://kinimage.naver.net/20161120_122/1479647978657Ybaya_PNG/1479647978561.PNG)



![](http://kinimage.naver.net/20161120_41/1479647869847ykvNc_PNG/1479647869736.PNG)



### 1.**java Login activity:**


![](http://kinimage.naver.net/20161120_253/1479645510695YXzde_PNG/1479645510613.PNG)


### 2.**xml activity_login:**


![](http://blogfiles.naver.net/MjAxNjExMjBfMjcy/MDAxNDc5NjQ1MjQ2Mjc3.hwM_C6lq6jBrzK1QcX_iuq5jolg7qHSCdhkB7aBygYUg.NMRCWQCDkT3SQxEbFCB5j2PQ-cVb_g5oNXfm5BFDHkcg.PNG.littlecold2/2016-11-20%2021;33;40.png)




## #**splash activity**

![](http://kinimage.naver.net/20161120_181/1479649747334X0a6B_PNG/1479649747224.PNG)


## #**라디오그룹**
### xml
![](http://kinimage.naver.net/20161120_296/1479653026319QVmRM_PNG/1479653026235.PNG)


### java
![](http://kinimage.naver.net/20161120_243/1479653112859rYfwO_PNG/1479653112697.PNG)


![](http://kinimage.naver.net/20161121_128/1479654464765QKw21_PNG/1479654464473.PNG)



[라디오버튼 링크(http://mainia.tistory.com/1159)


[putExtra 링크(http://pds0819.tistory.com/198)





## **#리니어레이아웃을 이미지 버튼 같이 사용**


xml

![](http://kinimage.naver.net/20161121_148/14796551347364n3Ft_PNG/1479655134662.PNG)


java

![](http://kinimage.naver.net/20161121_103/1479655215464GcKla_PNG/1479655215308.PNG)

## **#알림창이 뜨고 확인을 누르면 putExtra 한 것을 받아서 다시 넘기기**
![](http://kinimage.naver.net/20161121_87/147965773099571Jwr_PNG/1479657730799.PNG)
[알림창 만들기 블로그 링크](http://rosaria1113.tistory.com/145)

## **#넘겨온 extras들을 string변수에 대입 후 setText**
![](http://kinimage.naver.net/20161121_173/1479658072008vVGW1_PNG/1479658071909.PNG) 


![](http://kinimage.naver.net/20161121_140/1479658186660uFyCv_PNG/1479658186557.PNG)


## **#잘못된 코드 수정**
![](http://kinimage.naver.net/20161121_104/1479657927372sieHj_PNG/1479657927261.PNG)

에서

![](http://kinimage.naver.net/20161121_79/1479658005811rgcwj_PNG/1479658005669.PNG)

- 그림을 바꾸는게 count한 값(0=첫이미지, 1=두번쨰이미지, 2=세번째이미지)을 가져와서  비교해 바꾸는건데 잘못되었다.


### 순서
1. 클래스 생성
2. 변수선언
3. protected void onCreate~~
4. setContentView(R.layout.레이아웃가져올xml이름)
5. ~~

# **11/21**

## #노트북에 새로 클론, 브랜치 가져옴
![](http://kinimage.naver.net/20161121_255/1479660690181UOtoN_PNG/1479660690105.PNG)

### #전 팀원 pull 하고 브런치 merge후 다시 push 


## #merge시 자동으로 되지 않고 충돌이 있어서 해결.

![](http://kinimage.naver.net/20161122_168/1479740457740Nm9yu_PNG/1479740457566.PNG)

![](http://kinimage.naver.net/20161122_159/14797405002417G321_PNG/1479740500063.PNG)

![](http://kinimage.naver.net/20161122_206/1479740519689vaUjS_PNG/1479740519577.PNG)


충돌한 일부분들 적절히 수정후 commit, push 하였다.


memo
-리스트뷰 사용
-메뉴페스트에 넣어준다.
# **11/26**

## **list view**

[리스트뷰 예제 블로그 링크](http://blog.naver.com/dynw007/30186702283)


![](http://blogfiles.naver.net/MjAxNjExMjZfMTE0/MDAxNDgwMTAxNzk1Njg3.nmfqc5R3OA1naVOz3l2QN1JGHKRCKIn9qM6Skgde1NAg.ukd-DzqeBg4KEdd-BkFoi1ejdYlfT0uVtWWHieoK0JEg.PNG.littlecold2/2016-11-26%2004;20;38.png)

## **마진, 패딩 차이**

[마진 패딩 차이 블로그 링크](http://blog.naver.com/wmi1258/30112552613)

![](http://blogfiles.naver.net/MjAxNjExMjZfMjAy/MDAxNDgwMTU0NTY3NzQ2.U0yKMfD1Npomv7yM3bMoVJEhpxG2qRI3r-vYVrnfiWog.p7dfNy6I8erjIy4MWoGBbsYMh1uTZpG2tRx8mcxw40cg.PNG.littlecold2/2016-11-26%2019;02;15.png)


# **11/27**
## **리스트뷰 사이 간격**

[리스트뷰 사이 간격 링크](http://blog.naver.com/dlgusdk419/220333473389)

![](http://blogfiles.naver.net/MjAxNjExMjdfMTUx/MDAxNDgwMTgxNzI1MTA2.MOtCvIRoH_8VNlcCH1CQNSUNSa7rz75OV_EUQfivk9Mg.qXNbM2Uzrty-owFLDJl2Vi2q1WOGIAm_lmJw77_JrMAg.PNG.littlecold2/2016-11-27%2002;34;35.png)

## ** 앱이름, 앱아이콘 변경 **

[블로그 링크](http://jhongkk.tistory.com/21)

![](http://blogfiles.naver.net/MjAxNjExMjdfMTQw/MDAxNDgwMTg0MjQyNjg1.wIAQ8_CK0Ak-iKZqCmIHcOPVfYsFC6kp_L4khFmhiUog.0OGvf1VaKoYFxOaB3eYclypD_vYF9B-mXBDe6E4hteEg.PNG.littlecold2/2016-11-27%2003;15;24.png)

![](http://blogfiles.naver.net/MjAxNjExMjdfNDIg/MDAxNDgwMTg1NzQwODE3.TJgYUNyXJnEzv_E2fN80XcmYv9XJjnhX0eAhlK11K3sg.nUmV4IQ3vwR5ngwK-CWvuPgNQ-kqfv-DxD-unzGjbssg.PNG.littlecold2/2016-11-27%2003;42;09.png)

아이콘, 이름변경 해봄
