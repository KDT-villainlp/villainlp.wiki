# Button Color
```
    @Composable
    public fun buttonColors(
        backgroundColor: Color = MaterialTheme.colors.primary,
        contentColor: Color = contentColorFor(backgroundColor),
        disabledBackgroundColor: Color = backgroundColor.copy(alpha = ContentAlpha.disabled),
        disabledContentColor: Color = contentColor.copy(alpha = ContentAlpha.disabled)
    ): ButtonColors = DefaultButtonColors(
        backgroundColor = backgroundColor,
        contentColor = contentColor,
        disabledBackgroundColor = disabledBackgroundColor,
        disabledContentColor = disabledContentColor
    )
```
ButtonDefaults.buttonColors() 내부에는 contentColor, backgroundColor, disabledContentColor, disabledBackgroundColor가 있다.
contentColor는 버튼 내부 컨텐츠에 대한 색이라는데, 적용은 안됐다(???)
backgroundColor는 버튼의 색이라고 보면 된다. 이건 바꿨을 때 적용이 바로 됐다(???)

또한 ButtonDefaults에도 primaryButtonColors(), secondaryButtonColors(), iconButtonColors(), outlinedButtonColors(), buttonBorder(), outlinedButtonBorder() , buttonColors() 등 여러 버튼에 대한 색을 지정해 줄 수 있으며, 버튼의 크기를 담당하는 상수값도 다수 포함되어 있다.

일반적인 버튼 색을 조절할 때는 buttonColors로 조절한다고 한다.


사용예시
```
@Composable
fun SubmitButton(
    viewModel: CommentViewModel,
    onClick: () -> Unit
) {
    val commentText by viewModel.commentText.collectAsState()
    val textColor = if (commentText != "") MaterialTheme.colorScheme.onSurface else Color(0xFFBBBBBB)

    Button(
        onClick = { onClick() },
        colors = ButtonDefaults.buttonColors(
            backgroundColor = Color.Transparent, // 버튼이 활성화 되어 있을 때 배경색
            disabledBackgroundColor = Color.Transparent // 비활성화 되어 있을 때 배경색
        ),
        enabled = commentText != ""
    ) {
        Text(
            text = BottomText.Submit.text,
            color = textColor // contentColor가 적용이 안돼서 따로 설정해둠...
        )
    }
}
```

