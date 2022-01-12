## LoginActivity

### 1. TextInputLayout & TextInputEditText를 이용해
이메일 & 비밀번호 입력시 hint 위로올라가도록 이벤트 설정.
- textColorHighlight : text에 해당하는 사각형 영역을 표현
- textCursorDrawable : Cursor색 변경
- textColorHint : Hint색 변경
- hintTextColor : edittext클릭시 hint색이 변경되도록
- passwordToggle로 비밀번호 hide/show 선택

### 2. Activity Animation
1). res >> anim >> slide_right.xml 을 만들어준다
2). Activity에 적용
- Intro > Login : 오른쪽에서 날라오기       
overridePendingTransition(R.anim.slide_left,R.anim.nothing)
- Login > Intro : 오른쪽으로 날라가기   
overridePendingTransition(R.anim.nothing,R.anim.slide_left_exit)