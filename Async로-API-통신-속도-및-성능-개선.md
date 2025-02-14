## 💥As-is

**[Business]**

* 사용자가 검색어를 입력하면 query를 search하여 해당 이미지의 id 리스트를 받아와 id들을 파싱하여 개별 api 호출 후 결과값(이미지)을 받는다.

**[Tech]**

* api 통신 과정에서 여러 개의 개별 호출 개수가 많아짐에 따라 속도가 느려지거나 통신이 불안정하다.

<br>

## 💭Challenge

* `delay()`로 api 호출에 대기 시간을 걸고, `okhttp-profiler`로 트래킹 해보니, 0.2초 단위로 flat하게 반환 되는 것을 확인하였다.

![IMG_6629](https://github.com/user-attachments/assets/7d6eed75-d20a-49ec-ba54-bc42c75be5d7)

<br>

* `Deffered`를 반환하는 `async`의 구동 방식을 알게 되어, 반환값이 있는 비동기 통신 시 Non-Blocking으로 병렬 처리한 `awaitAll()`로 한 번에 채워진 list를 가져올 수 있었다.

<br>

```
    private suspend fun getSearchPhotos(query: String, page: Int, perPage: Int): List<UiItem> {
        return coroutineScope {
            try {
                unsplashRepository.getSearchPhotos(query, page, perPage)
                    .results
                    ?.mapNotNull { result ->
                        async {
                            result?.takeIf { it.description != null }?.id?.let { photoId ->
                                runCatching {
                                    unsplashRepository.getSinglePhotoById(photoId).toUiItem()
                                }.getOrNull()
                            }
                        }
                    }?.awaitAll()?.filterNotNull() ?: emptyList()
            } catch (e: Exception) {
                e.printStackTrace()
                emptyList()
            }
        }
    }
```

<br>

## 💡To-be

* `Coroutine`으로 네트워크 중첩 구조의 비동기 처리를 Non-blocking으로 해결하여 API 실행 속도 8초에서 2초로 **75% 감소**되었습니다.

* `Deferred`와 `Job`의 차이를 알게 되었고, `CoroutineScope`로 비동기 작업을 수행할 때 목적에 따라 어떻게 사용해야 하는지 알게 되었습니다.