# テスト設計パターン

## テストピラミッド

```
        /  UI Test  \           少数・遅い
       / Integration \
      /   Unit Test   \         多数・速い
```

| レベル | 対象 | ツール |
|--------|------|--------|
| Unit | ViewModel, Repository, Mapper | JUnit5 + MockK + Turbine |
| Integration | Room DAO, API連携 | Robolectric + Room in-memory |
| UI | Compose画面 | compose-ui-test |

## ViewModel テスト

```kotlin
@ExtendWith(MainDispatcherExtension::class)
class FeatureViewModelTest {

    private val repository = mockk<FeatureRepository>()
    private lateinit var viewModel: FeatureViewModel

    @Test
    fun `初期ロードで成功した場合、Success状態になる`() = runTest {
        val features = listOf(Feature(id = "1", name = "Test"))
        every { repository.getFeatures() } returns flowOf(features)

        viewModel = FeatureViewModel(repository)

        viewModel.uiState.test {
            assertThat(awaitItem()).isEqualTo(FeatureUiState.Loading)
            assertThat(awaitItem()).isEqualTo(FeatureUiState.Success(features))
        }
    }

    @Test
    fun `ロードでエラーが発生した場合、Error状態になる`() = runTest {
        every { repository.getFeatures() } returns flow {
            throw IOException("Network error")
        }

        viewModel = FeatureViewModel(repository)

        viewModel.uiState.test {
            assertThat(awaitItem()).isEqualTo(FeatureUiState.Loading)
            val error = awaitItem()
            assertThat(error).isInstanceOf(FeatureUiState.Error::class.java)
        }
    }
}
```

### MainDispatcherExtension

```kotlin
class MainDispatcherExtension : BeforeEachCallback, AfterEachCallback {
    private val dispatcher = UnconfinedTestDispatcher()

    override fun beforeEach(context: ExtensionContext?) {
        Dispatchers.setMain(dispatcher)
    }

    override fun afterEach(context: ExtensionContext?) {
        Dispatchers.resetMain()
    }
}
```

## Repository テスト

```kotlin
class FeatureRepositoryImplTest {

    private val api = mockk<FeatureApiService>()
    private val dao = mockk<FeatureDao>(relaxed = true)
    private val repository = FeatureRepositoryImpl(api, dao)

    @Test
    fun `getFeature - ローカルにあればAPIを呼ばない`() = runTest {
        val entity = FeatureEntity(id = "1", name = "Test", createdAt = 0L)
        coEvery { dao.getById("1") } returns entity

        val result = repository.getFeature("1")

        assertThat(result.name).isEqualTo("Test")
        coVerify(exactly = 0) { api.getFeature(any()) }
    }

    @Test
    fun `getFeature - ローカルになければAPIから取得してキャッシュ`() = runTest {
        coEvery { dao.getById("1") } returns null
        coEvery { api.getFeature("1") } returns FeatureDto(id = "1", name = "Remote", createdAt = "")

        val result = repository.getFeature("1")

        assertThat(result.name).isEqualTo("Remote")
        coVerify { dao.upsert(any()) }
    }
}
```

## Room DAO テスト

```kotlin
@RunWith(RobolectricTestRunner::class)
class FeatureDaoTest {

    private lateinit var db: AppDatabase
    private lateinit var dao: FeatureDao

    @Before
    fun setup() {
        db = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java
        ).allowMainThreadQueries().build()
        dao = db.featureDao()
    }

    @After
    fun teardown() {
        db.close()
    }

    @Test
    fun `upsertしたEntityをgetByIdで取得できる`() = runTest {
        val entity = FeatureEntity(id = "1", name = "Test", createdAt = 0L)
        dao.upsert(entity)

        val result = dao.getById("1")
        assertThat(result?.name).isEqualTo("Test")
    }

    @Test
    fun `observeAllがFlowでリアクティブに更新される`() = runTest {
        dao.observeAll().test {
            assertThat(awaitItem()).isEmpty()

            dao.upsert(FeatureEntity(id = "1", name = "Test", createdAt = 0L))
            assertThat(awaitItem()).hasSize(1)

            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

## Compose UI テスト

```kotlin
class FeatureScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun `Success状態でリストが表示される`() {
        composeTestRule.setContent {
            AppTheme {
                FeatureContent(
                    uiState = FeatureUiState.Success(
                        items = listOf(Feature(id = "1", name = "Test Item"))
                    ),
                    onAction = {},
                    onNavigateToDetail = {}
                )
            }
        }

        composeTestRule.onNodeWithText("Test Item").assertIsDisplayed()
    }

    @Test
    fun `Loading状態でインジケータが表示される`() {
        composeTestRule.setContent {
            AppTheme {
                FeatureContent(
                    uiState = FeatureUiState.Loading,
                    onAction = {},
                    onNavigateToDetail = {}
                )
            }
        }

        composeTestRule.onNode(hasProgressBarRangeInfo(ProgressBarRangeInfo.Indeterminate))
            .assertIsDisplayed()
    }

    @Test
    fun `Error状態でリトライボタンが押せる`() {
        var retried = false
        composeTestRule.setContent {
            AppTheme {
                FeatureContent(
                    uiState = FeatureUiState.Error("エラー発生"),
                    onAction = { retried = true },
                    onNavigateToDetail = {}
                )
            }
        }

        composeTestRule.onNodeWithText("再試行").performClick()
        assertThat(retried).isTrue()
    }
}
```

## テスト命名規則

日本語の `バッククォート` 記法でテスト名を記述する:

```kotlin
@Test
fun `条件 - 期待される結果`() { ... }
```

例:
- `` `初期ロードで成功した場合、Success状態になる` ``
- `` `ネットワークエラー時にError状態になる` ``
- `` `削除ボタンタップで確認ダイアログが表示される` ``
