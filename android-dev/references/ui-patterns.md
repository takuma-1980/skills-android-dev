# UI設計パターン (Jetpack Compose + Material 3)

## Screen 構成の基本

```kotlin
@Composable
fun FeatureScreen(
    onNavigateToDetail: (String) -> Unit,
    viewModel: FeatureViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    FeatureContent(
        uiState = uiState,
        onAction = viewModel::onAction,
        onNavigateToDetail = onNavigateToDetail
    )
}

@Composable
private fun FeatureContent(
    uiState: FeatureUiState,
    onAction: (FeatureAction) -> Unit,
    onNavigateToDetail: (String) -> Unit
) {
    when (uiState) {
        is FeatureUiState.Loading -> LoadingIndicator()
        is FeatureUiState.Success -> FeatureList(
            items = uiState.items,
            onItemClick = onNavigateToDetail,
            onRefresh = { onAction(FeatureAction.Refresh) }
        )
        is FeatureUiState.Error -> ErrorMessage(
            message = uiState.message,
            onRetry = { onAction(FeatureAction.Refresh) }
        )
    }
}
```

**ポイント:**
- 外側の Screen が ViewModel を持ち、内側の Content は Stateless
- `collectAsStateWithLifecycle()` でライフサイクルに安全に Flow を収集
- Navigation コールバックは Screen レベルで受け取る

## リスト表示

```kotlin
@Composable
private fun FeatureList(
    items: List<Feature>,
    onItemClick: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    LazyColumn(
        modifier = modifier.fillMaxSize(),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(items, key = { it.id }) { item ->
            FeatureCard(
                feature = item,
                onClick = { onItemClick(item.id) }
            )
        }
    }
}
```

**ポイント:**
- `key` を指定してリストの再コンポジションを最適化
- `contentPadding` と `verticalArrangement` でスペーシングを管理

## フォーム入力

```kotlin
@Composable
fun InputForm(
    onSubmit: (String, String) -> Unit
) {
    var title by rememberSaveable { mutableStateOf("") }
    var description by rememberSaveable { mutableStateOf("") }

    Column(modifier = Modifier.padding(16.dp)) {
        OutlinedTextField(
            value = title,
            onValueChange = { title = it },
            label = { Text("タイトル") },
            singleLine = true,
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = description,
            onValueChange = { description = it },
            label = { Text("説明") },
            minLines = 3,
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(
            onClick = { onSubmit(title, description) },
            enabled = title.isNotBlank(),
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("保存")
        }
    }
}
```

**ポイント:**
- `rememberSaveable` でプロセス再生成後もフォーム状態を保持
- バリデーションは `enabled` プロパティで制御

## Pull to Refresh

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RefreshableContent(
    isRefreshing: Boolean,
    onRefresh: () -> Unit,
    content: @Composable () -> Unit
) {
    val pullToRefreshState = rememberPullToRefreshState()

    PullToRefreshBox(
        isRefreshing = isRefreshing,
        onRefresh = onRefresh,
        state = pullToRefreshState
    ) {
        content()
    }
}
```

## ダイアログ

```kotlin
@Composable
fun ConfirmDeleteDialog(
    itemName: String,
    onConfirm: () -> Unit,
    onDismiss: () -> Unit
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("削除の確認") },
        text = { Text("「$itemName」を削除しますか？この操作は元に戻せません。") },
        confirmButton = {
            TextButton(onClick = onConfirm) { Text("削除") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("キャンセル") }
        }
    )
}
```

## Scaffold パターン

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun FeatureScreenScaffold(
    title: String,
    onBack: (() -> Unit)? = null,
    floatingActionButton: @Composable () -> Unit = {},
    content: @Composable (PaddingValues) -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(title) },
                navigationIcon = {
                    if (onBack != null) {
                        IconButton(onClick = onBack) {
                            Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "戻る")
                        }
                    }
                }
            )
        },
        floatingActionButton = floatingActionButton
    ) { paddingValues ->
        content(paddingValues)
    }
}
```

## Preview

```kotlin
@Preview(showBackground = true)
@Composable
private fun FeatureContentPreview() {
    AppTheme {
        FeatureContent(
            uiState = FeatureUiState.Success(
                items = listOf(
                    Feature(id = "1", name = "Item 1"),
                    Feature(id = "2", name = "Item 2")
                )
            ),
            onAction = {},
            onNavigateToDetail = {}
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun FeatureContentLoadingPreview() {
    AppTheme {
        FeatureContent(
            uiState = FeatureUiState.Loading,
            onAction = {},
            onNavigateToDetail = {}
        )
    }
}
```

## パフォーマンス最適化

- `remember` / `derivedStateOf` で不要な再計算を防ぐ
- `LazyColumn` の `key` を必ず指定
- ラムダの安定性を確保（ViewModel のメソッド参照を使用）
- `Modifier` は呼び出し側から渡せるようにする
- 大きなリストでは `items` の `contentType` を指定
