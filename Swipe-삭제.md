노블라블라에서는 내가 쓴 데이터들을 삭제하기 위해 스와이프를 택했다.
오른쪽에서 왼쪽으로 스와이프를 하면 삭제되는 방식이다.

이 전에는 외부 라이브러리를 사용해 offset을 변경해 사용했다
이렇게 진행하니 이후 반응형 UI를 만들때 dp값이 고정되어 있어서 UI를 고치기 힘들었다.

그래서 외부 라이브러리를 사용하지 않고 Material3를 사용해 해결했다.

```
val dismissState = rememberDismissState(
    positionalThreshold = { 스와이프가 얼마나 되면 DismissStart 상태가 되는지 },
    confirmValueChange = { DismissValue에 따라 결과를 내보냄 }
)

기본 구조
@Composable
@ExperimentalMaterial3Api
fun rememberDismissState(
    initialValue: DismissValue = Default,
    confirmValueChange: (DismissValue) -> Boolean = { true },
    positionalThreshold: Density.(totalDistance: Float) -> Float =
        SwipeToDismissDefaults.FixedPositionalThreshold,
): DismissState {
    return rememberSaveable(
        saver = DismissState.Saver(confirmValueChange, positionalThreshold)) {
        DismissState(initialValue, confirmValueChange, positionalThreshold)
    }
}
```

사용 예시
```
val dismissState = rememberDismissState(
    confirmStateChange = { dismissValue ->
        when (dismissValue) {
            DismissValue.Default -> {
                false
            }
            DismissValue.DismissedToStart -> { // 밀리기 시작하면
                remove(item) // 삭제
                true
            }
            DismissValue.DismissedToEnd -> {
                false
            }
        }
    }
)

val dismissState = rememberDismissState(
    positionalThreshold = { it * 0.50f }, // 스와이프가 50%가 되면 상태가 바뀜
    confirmValueChange = {
        if (isCurrentUser) { // 현재 유저이면
            deleteContents(it) { viewModel.deleteComment(documentId, comment) } // 삭제
        } else {
            false // 아니면 스와이프 삭제가 안됨
        }
    }
)
```

스와이프 상태를 이용한 UI는 어떻게 구성되나
이는 SwipeToDismiss() Composable함수를 사용

```
SwipeToDismiss(
    modifier = Modifier 설정,
    state = dismissState를 이곳에서 선언,
    directions = 초기 dismissState의 위치? 선언,
    background = { 스와이프 하면 나오는 UI Composable 함수 선언 },
    dismissContent = { 기존 UI(dismiss가 필요한 UI) }
)

기본 구조
@Composable
@ExperimentalMaterial3Api
fun SwipeToDismiss(
    state: DismissState,
    background: @Composable RowScope.() -> Unit,
    dismissContent: @Composable RowScope.() -> Unit,
    modifier: Modifier = Modifier,
    directions: Set<DismissDirection> = setOf(EndToStart, StartToEnd),
) {
    val isRtl = LocalLayoutDirection.current == LayoutDirection.Rtl

    Box(
        modifier
            .swipeableV2(
                state = state.swipeableState,
                orientation = Orientation.Horizontal,
                enabled = state.currentValue == Default,
                reverseDirection = isRtl,
            )
            .swipeAnchors(
                state = state.swipeableState,
                possibleValues = setOf(Default, DismissedToEnd, DismissedToStart)
            ) { value, layoutSize ->
                val width = layoutSize.width.toFloat()
                when (value) {
                    DismissedToEnd -> if (StartToEnd in directions) width else null
                    DismissedToStart -> if (EndToStart in directions) -width else null
                    Default -> 0f
                }
            }
        ) {
            Row(
                content = background,
                modifier = Modifier.matchParentSize()
            )
            Row(
                content = dismissContent,
                modifier = Modifier.offset { IntOffset(state.requireOffset().roundToInt(), 0) }
            )
        }
}
```

사용 예시(리스트에서 항목을 스와이프로 삭제하는 코드)
```
@OptIn(ExperimentalMaterial3Api::class, ExperimentalFoundationApi::class)
@Composable
fun Comments(
    modifier: Modifier,
    auth: FirebaseAuth,
    documentId: String,
    commentList: List<Comment>,
    viewModel: CommentViewModel,
) {
    LazyColumn(
        modifier = modifier
    ) {
        items(commentList, key = { item -> item.documentID ?: "ERROR" }) { comment ->
            val user = auth.currentUser
            val isCurrentUser = user?.uid == comment.userID

            val dismissState = rememberDismissState(
                positionalThreshold = { it * 0.50f }, // 50%이상 스와이프 되면
                confirmValueChange = {
                    if (isCurrentUser) { // 유저가 같으면
                        deleteContents(it) { viewModel.deleteComment(documentId, comment) } // 코멘트를 삭제
                    } else {
                        false // 스와이프가 안됨
                    }
                }
            )

            val color by animateColorAsState(
                targetValue = if (dismissState.targetValue == DismissValue.DismissedToStart) Color.Red else Blue789,
                label = "ColorAnimation"
            )

            SwipeToDismiss(
                modifier = Modifier.animateItemPlacement(), // 어아탬이 재정렬 되거나 삭제, 추가될 때 애니메이션이 적용
                state = dismissState, // 현 상태 표시
                directions = setOf(DismissDirection.EndToStart), // 오른쪽이 스와이프 시작부분
                background = { // 스와이프를 했을 때 나오는 UI
                    if (isCurrentUser) {
                        DeleteComment(
                            color = color,
                            text = "삭제하기",
                            imageVector = Icons.Default.Delete
                        )
                    } else {
                        DeleteComment(
                            color = Color.Red,
                            text = "타인의 코멘트는 삭제 할 수 없습니다.",
                            imageVector = Icons.Default.Lock
                        )
                    }
                },
                dismissContent = { MyCommentColumn(comment) } // 스와이프 하기전 UI
            )
        }
    }
}


@OptIn(ExperimentalMaterial3Api::class)
fun deleteContents(
    it: DismissValue,
    onConfirmValueChanged: () -> Unit
): Boolean {
    if (it == DismissValue.DismissedToStart) { // 스와이프가 시작됐을때 참값을 반환(50%)
        CoroutineScope(Dispatchers.Main).launch {
            onConfirmValueChanged()
            delay(200)
        }
    }
    return true
}
```

