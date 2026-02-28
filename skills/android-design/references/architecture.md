# アーキテクチャパターン (MVVM)

## レイヤー構成

```
┌─────────────────────────────┐
│  UI Layer (ui/)             │
│  Screen ← ViewModel ← UiState
├─────────────────────────────┤
│  Domain Layer (domain/)     │
│  Model, Repository Interface│
├─────────────────────────────┤
│  Data Layer (data/)         │
│  RepositoryImpl, API, DAO   │
├─────────────────────────────┤
│  DI Layer (di/)             │
│  Hilt Modules               │
└─────────────────────────────┘
```

## UiState パターン

```kotlin
sealed interface FeatureUiState {
    data object Loading : FeatureUiState
    data class Success(val items: List<Feature>) : FeatureUiState
    data class Error(val message: String) : FeatureUiState
}
```

## ViewModel パターン

```kotlin
@HiltViewModel
class FeatureViewModel @Inject constructor(
    private val repository: FeatureRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<FeatureUiState>(FeatureUiState.Loading)
    val uiState: StateFlow<FeatureUiState> = _uiState.asStateFlow()

    init {
        loadFeatures()
    }

    private fun loadFeatures() {
        viewModelScope.launch {
            repository.getFeatures()
                .catch { e -> _uiState.value = FeatureUiState.Error(e.message ?: "Unknown error") }
                .collect { items -> _uiState.value = FeatureUiState.Success(items) }
        }
    }

    fun onAction(action: FeatureAction) {
        when (action) {
            is FeatureAction.Refresh -> loadFeatures()
            is FeatureAction.Delete -> deleteFeature(action.id)
        }
    }
}
```

## Action パターン

ユーザーアクションを sealed interface で定義し、ViewModel で一元管理する。

```kotlin
sealed interface FeatureAction {
    data object Refresh : FeatureAction
    data class Delete(val id: String) : FeatureAction
}
```

## Repository パターン

```kotlin
// domain/repository/
interface FeatureRepository {
    fun getFeatures(): Flow<List<Feature>>
    suspend fun getFeature(id: String): Feature
    suspend fun saveFeature(feature: Feature)
    suspend fun deleteFeature(id: String)
}

// data/repository/
class FeatureRepositoryImpl @Inject constructor(
    private val api: FeatureApiService,
    private val dao: FeatureDao
) : FeatureRepository {

    override fun getFeatures(): Flow<List<Feature>> =
        dao.observeAll().map { entities ->
            entities.map { it.toDomain() }
        }

    override suspend fun getFeature(id: String): Feature {
        val local = dao.getById(id)
        if (local != null) return local.toDomain()

        val remote = api.getFeature(id)
        dao.insert(remote.toEntity())
        return remote.toDomain()
    }

    override suspend fun saveFeature(feature: Feature) {
        api.saveFeature(feature.toDto())
        dao.insert(feature.toEntity())
    }

    override suspend fun deleteFeature(id: String) {
        api.deleteFeature(id)
        dao.deleteById(id)
    }
}
```

## マッピング関数

各レイヤー間のデータ変換は拡張関数で定義する。

```kotlin
// data/remote/dto/FeatureDto.kt
fun FeatureDto.toDomain() = Feature(id = id, name = name, ...)
fun Feature.toDto() = FeatureDto(id = id, name = name, ...)

// data/local/entity/FeatureEntity.kt
fun FeatureEntity.toDomain() = Feature(id = id, name = name, ...)
fun Feature.toEntity() = FeatureEntity(id = id, name = name, ...)
```

## エラーハンドリング

```kotlin
sealed interface AppResult<out T> {
    data class Success<T>(val data: T) : AppResult<T>
    data class Error(val exception: Throwable) : AppResult<Nothing>
}

suspend fun <T> safeApiCall(block: suspend () -> T): AppResult<T> =
    try {
        AppResult.Success(block())
    } catch (e: Exception) {
        AppResult.Error(e)
    }
```

## 画面間データ受け渡し

### Navigation 引数

```kotlin
composable(
    route = "detail/{id}",
    arguments = listOf(navArgument("id") { type = NavType.StringType })
) { backStackEntry ->
    val id = backStackEntry.arguments?.getString("id") ?: return@composable
    DetailScreen(id = id)
}

// 遷移
navController.navigate("detail/$itemId")
```

### SavedStateHandle（ViewModel で引数を受け取る）

```kotlin
@HiltViewModel
class DetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repository: FeatureRepository
) : ViewModel() {
    private val id: String = checkNotNull(savedStateHandle["id"])
}
```
