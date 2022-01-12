## LoginActivity

### 1. TextInputLayout & TextInputEditText를 이용해
이메일 & 비밀번호 입력시 hint 위로올라가도록 이벤트 설정.
- textColorHighlight : text에 해당하는 사각형 영역을 표현
- textCursorDrawable : Cursor색 변경
- textColorHint : Hint색 변경
- hintTextColor : edittext클릭시 hint색이 변경되도록
- passwordToggle로 비밀번호 hide/show 선택

```xml
<com.google.android.material.textfield.TextInputLayout
            android:id="@+id/login_password"
            android:layout_width="match_parent"
            android:layout_height="60dp"
            android:layout_marginLeft="50dp"
            android:layout_marginRight="50dp"
            android:background="@drawable/ic_login_edit_btn"
            android:layout_marginTop="20dp"
            app:layout_constraintTop_toBottomOf="@+id/login_email"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintVertical_bias="0.35"
            android:textColorHint="@color/white"
            app:hintTextColor="@color/gray"
            app:passwordToggleEnabled="true"
            app:passwordToggleTint="@color/white">
            <com.google.android.material.textfield.TextInputEditText
                android:id="@+id/login_password2"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:hint="@string/login_password"
                android:inputType="textPassword"
                android:backgroundTint="@color/gray"
                android:textColorHighlight="@color/gray"
                android:fontFamily="@font/netflixsansregular"
                android:textCursorDrawable="@color/white"
                android:paddingLeft="20dp"
                android:gravity="center_vertical"
                android:layout_marginBottom="10dp"
                android:background="@color/transparency"
                android:textColor="@color/white" />

</com.google.android.material.textfield.TextInputLayout>
```
### 2. Activity Animation
1). res >> anim >> slide_right.xml 을 만들어준다
2). Activity에 적용
- Intro > Login : 오른쪽에서 날라오기       
overridePendingTransition(R.anim.slide_left,R.anim.nothing)
- Login > Intro : 오른쪽으로 날라가기   
overridePendingTransition(R.anim.nothing,R.anim.slide_left_exit)

```kotlin
//Intro 로그인버튼 : IntroActivity >> LoginActivity
        intro_login_btn.setOnClickListener {
            val intent = Intent(this, LoginActivity::class.java)
            startActivity(intent)
            overridePendingTransition(R.anim.slide_left,R.anim.nothing)

        }
//백버튼
        login_back_btn.setOnClickListener {
            finish()
            overridePendingTransition(R.anim.nothing,R.anim.slide_left_exit)

        }
```