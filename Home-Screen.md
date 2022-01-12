1. Status Bar :  
- style태그안에 입력
```xml
<item name="android:windowTranslucentStatus">true</item>
<item name="android:windowTranslucentNavigation">true</item>
```
- 해당 액티비티의 부모 레이아웃에 입력
```xml
android:fitsSystemWindows="true"
```
- state bar 색상 적용하기위한 코드
```kotlin
        val window = window
        window.setFlags(WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS,
            WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS)
```