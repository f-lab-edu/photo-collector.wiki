## 💥AS-IS

**[Business]**

* 사용자가 이미지를 탐색하기 위해 검색 query를 작성하면 자동 검색 활동이 시작되어 이미지를 출력한다.

**[Tech]**

* 타이핑 과정에서 잦은 api 호출이 연속될 시 불필요한 통신이 생길 수 있다.

* api 호출 도중에 또 다른 요청이 들어오게 되면 네트워크 통신 과정에서 충돌이 생길 수 있다.

<br>

## 💭Challenge

* 이벤트 핸들링에 대해 알아보다 `debounce`라는 개념을 알게 되어, query가 작성되는 동안 0.3초 정도 대기하도록 제어가 가능해졌다. <br> 이와 같은 문제를 해결한 블로그를 참고하여 타이핑 이벤트가 끝나면 마지막에 api 호출로 이어지게 하여 잦은 호출을 방지하였다.

* `CoroutineScope` 내부적으로 `Job`을 가지고 있어, 이를 통해 실행 중인 코루틴을 추적하고 제어할 수 있다는 것을 알게 되었다. <br> 따라서 api 호출이 겹치게 되면 요청을 `cancel()`하고 마지막 이벤트의 결과값만 반환하는 게 가능해졌다.

<br>

```
object Debounce {
    fun <T> debounce(
        timeMillis: Long = 300L,
        coroutineScope: CoroutineScope,
        block: suspend (T) -> Unit
    ): (T) -> Unit {
        var debounceJob: Job? = null
        return { param: T ->
            debounceJob?.cancel()
            debounceJob = coroutineScope.launch {
                delay(timeMillis)
                block(param)
            }
        }
    }
}
```

<br>

## 💡TO-BE

* 단순 타이핑으로 이미지를 바로 보여주는 편리 기능을 수행하면서도, 타이핑 활동에 있어 안정성 있는 이벤트 핸들링이 가능해졌다.

* 이벤트 핸들링을 고려해보면서, `Debounce`와 `Throttle`의 차이를 알게 되었고, `CoroutineScope`를 행하는 `Job`의 세부 동작 원리를 알게 되었다.