# API / Repository 設計パターン

## Retrofit API Service

```kotlin
interface FeatureApiService {
    @GET("features")
    suspend fun getFeatures(): List<FeatureDto>

    @GET("features/{id}")
    suspend fun getFeature(@Path("id") id: String): FeatureDto

    @POST("features")
    suspend fun createFeature(@Body dto: FeatureDto): FeatureDto

    @PUT("features/{id}")
    suspend fun updateFeature(@Path("id") id: String, @Body dto: FeatureDto): FeatureDto

    @DELETE("features/{id}")
    suspend fun deleteFeature(@Path("id") id: String)
}
```

### Hilt での提供

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object ApiModule {
    @Provides
    @Singleton
    fun provideFeatureApiService(retrofit: Retrofit): FeatureApiService =
        retrofit.create(FeatureApiService::class.java)
}
```

## DTO (Data Transfer Object)

```kotlin
@JsonClass(generateAdapter = true)
data class FeatureDto(
    @Json(name = "id") val id: String,
    @Json(name = "name") val name: String,
    @Json(name = "created_at") val createdAt: String
)
```

## Room Entity / DAO

### Entity

```kotlin
@Entity(tableName = "features")
data class FeatureEntity(
    @PrimaryKey val id: String,
    val name: String,
    val createdAt: Long,
    val updatedAt: Long = System.currentTimeMillis()
)
```

### DAO

```kotlin
@Dao
interface FeatureDao {
    @Query("SELECT * FROM features ORDER BY updatedAt DESC")
    fun observeAll(): Flow<List<FeatureEntity>>

    @Query("SELECT * FROM features WHERE id = :id")
    suspend fun getById(id: String): FeatureEntity?

    @Upsert
    suspend fun upsert(entity: FeatureEntity)

    @Upsert
    suspend fun upsertAll(entities: List<FeatureEntity>)

    @Query("DELETE FROM features WHERE id = :id")
    suspend fun deleteById(id: String)
}
```

### Database

```kotlin
@Database(entities = [FeatureEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun featureDao(): FeatureDao
}
```

## Offline-First Repository パターン

```kotlin
class FeatureRepositoryImpl @Inject constructor(
    private val api: FeatureApiService,
    private val dao: FeatureDao
) : FeatureRepository {

    override fun getFeatures(): Flow<List<Feature>> =
        dao.observeAll().map { entities -> entities.map { it.toDomain() } }

    override suspend fun refreshFeatures() {
        val remote = api.getFeatures()
        dao.upsertAll(remote.map { it.toEntity() })
    }

    override suspend fun getFeature(id: String): Feature {
        val local = dao.getById(id)
        if (local != null) return local.toDomain()

        val remote = api.getFeature(id)
        dao.upsert(remote.toEntity())
        return remote.toDomain()
    }
}
```

**ポイント:**
- `Flow` でローカルDBを observe → UI にリアクティブに反映
- `refreshFeatures()` でAPIから取得してローカルを更新
- ローカルが source of truth

## ページネーション

```kotlin
class PagedFeatureRepository @Inject constructor(
    private val api: FeatureApiService,
    private val dao: FeatureDao
) {
    fun getFeaturesPager(): Flow<PagingData<Feature>> = Pager(
        config = PagingConfig(pageSize = 20, prefetchDistance = 5),
        remoteMediator = FeatureRemoteMediator(api, dao),
        pagingSourceFactory = { dao.pagingSource() }
    ).flow.map { pagingData -> pagingData.map { it.toDomain() } }
}
```

## 認証インターセプター

```kotlin
class AuthInterceptor @Inject constructor(
    private val tokenProvider: TokenProvider
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = tokenProvider.getAccessToken()
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()
        return chain.proceed(request)
    }
}
```

## マルチパートアップロード

```kotlin
@Multipart
@POST("upload")
suspend fun uploadFile(
    @Part file: MultipartBody.Part,
    @Part("description") description: RequestBody
): UploadResponse

// 使用例
val filePart = MultipartBody.Part.createFormData(
    "file",
    file.name,
    file.asRequestBody("image/*".toMediaType())
)
```
