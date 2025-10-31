Async 와 Deferred 

launch 코투린 빌더를 통해 생성되는 코루틴은 기본적으로 작업 실행 후 결과를 반환하지 않는다. 하지만 우리가 코루틴을 다룰 때는 코루틴으로부터 결과를 수신해야 하는 경우가 빈번하다. 예를 들어 네트워크 통신을 실행하고 응답을 받아 처리해야 할 경우 네트워크 통신을 실행하는 코루틴으로 부터 결과를 수신받아야 한다.

## Async 사용해 결과값 수신하기

- async 사용해 Deferred 만들기

```kotlin
public fun <T> CoroutineScope.async(
			context: CoroutineContext = EmptyCoroutineContext,
			start: CoroutineStart = CoroutineStart.DEFAULT,
			block: suspend CoroutineScope.() -> T
): Deferred<T>
```

> async-await 사용해 코루틴으로부터 결과값 수신하기
awaitAll 함수를 사용해 복수의 코루틴으로부터 결괏값 수신하기
withContext 사용해 실행 중인 코루틴의 CoroutineContext 변경하기
> 

---

## 1. async-await 사용해 코루틴으로부터 결과값 수신하기

async-await 패턴은 코루틴이 작업을 수행하고 **최종 결과값을 반환**받을 수 있게 해준다

- **async 함수**:
    - launch와 유사하게 코루틴 빌더 역할을 하지만, 작업의 결과를 담는 **Deferred<T>** 객체를 즉시 반환하며, 여기서 T는 코루틴 블록이 최종적으로 반환할 결과의 타입
    - async는 비동기 작업을 시작하며, 호출하는 코루틴(Parent Coroutine)은 **블록킹 없이** 다음 코드로 즉시 진행할 수 있다
    - 일반적으로 시간이 오래 걸리는 계산이나 네트워크 호출 등, 결과가 필요한 작업에 사용
- **.await() 확장 함수**:
    - Deferred<T> 객체에 대해 호출되는 정지 함수(suspending function)
    - await()를 호출하면, 해당 비동기 작업(코루틴)이 **완료되어 결과를 반환할 때까지** 현재 코루틴을 일시 중지(suspend)
    - 작업이 완료되면, await()는 async 블록에서 반환된 실제 결과값 T를 반환

시간이 오래 걸리는 작업을 백그라운드에서 병렬로 실행한 후, 메인 스레드나 다른 코루틴이 해당 결과가 필요할 때만 기다렸다가(await) 사용하는 방식

```kotlin

suspend fun fetchUserData(): String {
    val deferredResult: Deferred<String> = CoroutineScope(Dispatchers.IO).async {
        delay(1000) // 1초 대기 (비동기 작업 시뮬레이션)
        return@async "User Data Fetched"
    }

    // 다른 작업을 계속 수행...

    // 결과가 필요할 때 .await() 호출
    val result: String = deferredResult.await()
    return "Final: $result"
}
```

---

## 2. awaitAll 함수를 사용해 복수의 코루틴으로부터 결괏값 수신하기

awaitAll 함수는 **여러 개의 Deferred 객체**가 모두 완료될 때까지 기다렸다가, 그들의 **결과값을 리스트 형태로 한 번에 반환**받을 때 사용한ㄷ

- **작동 방식**:
    - 여러 개의 async 작업을 동시에 시작하여 Deferred<T> 객체들을 리스트로 수집합니다.
    - awaitAll()에 이 Deferred 객체 리스트를 인자로 전달하면, 리스트 내의 **모든 비동기 작업**이 완료될 때까지 호출하는 코루틴을 일시 중지
    - 모든 작업이 완료되면, 각 Deferred 객체가 반환한 결과값들을 모아서 **List<T>** 형태로 반환한다

**독립적인 여러 개의 데이터를 동시에 요청**하고, **모든 데이터가 도착해야만 다음 단계로 진행**할 수 있을때에 유용하며, 가장 오래 걸리는 작업 시간에 맞춰 전체 대기 시간이 결정되므로, 순차적으로 호출하는 것보다 훨씬 효율적이다.

```kotlin
suspend fun fetchMultipleData() {
    val scope = CoroutineScope(Dispatchers.IO)

    // 3개의 작업을 동시에 비동기로 시작
    val deferred1 = scope.async { delay(1500); "Data A" }
    val deferred2 = scope.async { delay(500); "Data B" }
    val deferred3 = scope.async { delay(1000); "Data C" }

    // 모든 작업이 완료될 때까지 기다리고 결과를 리스트로 받음
    val results: List<String> = awaitAll(deferred1, deferred2, deferred3)

    // results는 ["Data A", "Data B", "Data C"] (작업 완료 순서와 관계없이 Deferred를 인자로 넣은 순서대로)
    println("All data fetched: $results")
}
```

---

## 3. withContext 사용해 실행 중인 코루틴의 CoroutineContext 변경하기

withContext는 **현재 실행 중인 코루틴의 CoroutineContext를 일시적으로 변경**할 때 사용되는 핵심 정지 함수이다

- **작동 방식**:
    - 새로운 Context (주로 다른 **Dispatcher**)를 인자로 받아 블록을 실행
    - 블록이 실행되는 동안 코루틴은 새로운 Context의 설정(예: 지정된 스레드 풀)
    - withContext 블록 내부의 작업이 완료되면, 코루틴은 **원래의 Context로 자동 복귀**
    - withContext는 그 자체로 **정지 함수**이므로, 블록 내부의 작업이 완료될 때까지 호출한 코루틴을 일시 정지시킨다

코루틴의 **Context를 전환**하는 데 사용됩니다. 가장 흔한 예시는 UI 스레드에서 시작된 코루틴이 무거운 작업을 수행하기 위해 Dispatchers.Default나 Dispatchers.IO로 전환했다가, 결과를 UI에 반영하기 위해 다시 Dispatchers.Main으로 돌아오는 경우

| **Dispatcher** | **용도** |
| --- | --- |
| **Dispatchers.Main** | UI 상호작용 및 빠른 작업 (Android의 메인 스레드) |
| **Dispatchers.IO** | 디스크 또는 네트워크 I/O 작업 (파일 읽기, API 호출 등) |
| **Dispatchers.Default** | CPU를 많이 사용하는 작업 (정렬, JSON 파싱 등) |

```kotlin
suspend fun heavyOperationAndShowResult() {
    // 1. 현재 Context: Dispatchers.Main (가정)
    println("Start on: ${Thread.currentThread().name}") // Main Thread

    // 2. withContext를 사용해 Context를 IO로 전환
    val result: String = withContext(Dispatchers.IO) {
        // 이 블록은 IO 스레드 풀에서 실행됨
        println("Working on: ${Thread.currentThread().name}") // Default/IO Thread
        delay(2000) // I/O 작업 시뮬레이션
        return@withContext "Processing Done"
    }

    // 3. IO 블록이 완료되면 원래 Context (Main)로 자동 복귀
    println("Back on: ${Thread.currentThread().name}") // Main Thread
    println("Result: $result")
}
```

**withContext는 코루틴 내부에서 스레드를 안전하게 전환하고, 작업 완료를 명시적으로 기다리게 하는 매우 강력한 도구이다.**