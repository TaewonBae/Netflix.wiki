# Welcome to the Netflix wiki!

## 1. Splash Screen
gif를 이용하여 Netflix 로딩화면 설정
```kotlin
 Glide.with(this).load(R.drawable.splash_gif).override(1000,1000).into(gif)


        // we used the postDelayed(Runnable, time) method
        // to send a message with a delayed time.
        Handler().postDelayed({
            val intent = Intent(this, IntroActivity::class.java)
            startActivity(intent)
            finish()
        }, 500) // 3000 is the delayed time in milliseconds.
```
## 2. Intro Screen

### 1). IntroFragment : ViewPager2 
- Fragment 이동 스무스하게 + IntroActivity Widget(이미지, indicator, 로그인버튼) 유지
- TabLayout을 이용한 Indicator

### 2). IntroCustomerService & IntroMyInformation
- Intro_고객센터 & 개인정보 : BottomSheetDialogFragment 이용 >> 클릭시 고객센터 & 개인정보지침 관련정보 올라옴.
- BottomSheetDialogFragment 해상도 조정 >> offsetFromTop 변수에 숫자 지정후 위에서 어느정도 떨어져있는지 지정
- BottomSheetDialogFragment 백그라운드 설정 >> corner radius 설정 까다로움
스타일에 밑 3개 추가한뒤
```xml
<style name="AppTheme">
    <item name="bottomSheetDialogTheme">@style/AppBottomSheetDialogTheme</item>
</style>
<style name="AppBottomSheetDialogTheme"
       parent="Theme.Design.Light.BottomSheetDialog">
    <item name="bottomSheetStyle">@style/AppModalStyle</item>
</style>

<style name="AppModalStyle"
       parent="Widget.Design.BottomSheet.Modal">
    <item name="android:background">@drawable/corner_radius</item>
</style>
```
해당 프래그먼트에 getTheme메소드 입력해야 백그라운드 적용됨.
```kotlin
override fun getTheme(): Int = R.style.AppBottomSheetDialogTheme
```