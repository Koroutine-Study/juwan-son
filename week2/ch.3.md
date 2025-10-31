CoroutineDispatcher 란 무엇인가?

coroutimeDispatcher 객체에 대해 알아보기 전에 디스패처가 무엇을 뜻하는지 알아보자. 무언가를 보내는 주체라는 뜻이다. 따라서 여기에 코루틴이 더해진 

코루틴을 보내는 주체가 된다.

코루틴을 어디로 보내는 것인가 바로 스레드 이다. 코루틴은 일시 중단이 가능한 ‘작업’ 이기 때문에 스레드가 있어야 실행될 수 있으며, 코루틴을 스레드로 보내 실행시키는 역할을 한다.

디스패쳐는 코루틴을 스레드로 보내는 데 사용할 수 있는 스레드나 스레드 풀을 가지며

![image.png](attachment:d316f255-20e2-453f-bea7-ad73138a7c0c:image.png)

코루틴을 실행시키는 데 2개의 스레드로 구성된 스레드 풀을 사용할 수 있는 객체가 있고,2개의 스레드 중 하나의 스레드에서 이미 

![image.png](attachment:caf6c613-14ba-4703-bd3a-7773310bdf00:image.png)

![image.png](attachment:9b114085-d872-4927-af6c-af88f188a5b1:image.png)

![image.png](attachment:8d904ca3-5e7a-44d9-b2d7-96716b9fdf83:image.png)

정리하면 CoroutineDispatcher 는 코루틴의 실행을 관리하는 주체로 자신에게 실행 요청된 코루틴들을 작업 대기열에 적재하고, 자신이 사용할 수 있는 스레드가 새로운 작업을 실행할 수 있는 상태라면 스레드로 코루틴을 보내 실행될 수 있게 만드는 역할을 한다.

couroutineDispatcher 에는 두 가지 종류가 있다. 

- 제한된 디스패처
    - 사용할 수 있는 스레드나 스레드풀이 제한된 디스패처
- 무제한 디스패처
    - 사용할 수 있는 스레드나 스레프 풀이 제한되지 않은 디스패처

![image.png](attachment:13f78a8b-5bd3-423d-889e-5c4826abc49c:image.png)

⇒ 일반적으로 CoroutineDispatcher 객체별로 어떤 작업을 처리할지 미리 역할을 부여하고 역할에 맞춰 실행을 요청하는 것이 효율적이다.

![image.png](attachment:4f7d7fac-a851-4ff7-b09a-07c9751f27ae:image.png)

그렇다면 무제한 디스패처는 무엇인가?

실행할 수 있는 스레드가 제한되지 않았다고 해서 실행 요청된 코루틴이 아무 스레드에서나 실행되는 것은 아니다. 무제한 디스패처는 실행 요청된 코루틴이 이전 코드가 실행되던 스레드에서 계속해서 실행하도록 한다.

- 제한된 디스패처 생성하기

제한된 디스패처는 코루틴을 실행시킬 때 보낼 수 있는 스레드가 제한된 Coroutine Dispatcher 객체를 뜻한다.  코루틴 라이브러리는 사용자가 직접 제한된 디스패처를 만들 수 있도록 몇가지 함수를 제공하는데 

```kotlin
val dispatcher : CoroutineDispatcher  = newSingleThreadContext(name = "SingleThread")
```

![image.png](attachment:5c7815e1-da13-4b0f-807a-33d6f0af7dce:image.png)

이 CoroutineDispatcher 객체에는 작업을 적재하기 위한 작업 대기열이 있고, 스레드 하나로 구성된 스레드풀을 사용할 수 있다. name 인자로 넘긴 ‘SingleThread’ 가 스레드의 이름이 된다.

- 멀티 스레드 디스패처

2개 이상의 스레드를 사용할 수 있는 멀티 스레드 디스패처를 만들기 위해서는 다음과 같이

```kotlin
val multiThreadDispatcher : CoroutineDispatcher = newFixedThreadPoolContext(
		nThread = 2,
		name = "MultiThread"
```

![image.png](attachment:1aa86b74-ae92-4c8b-998a-584364f4e1e5:image.png)

작업을 적재하기 위한 작업 대기열이 있고, 스레드 풀에는 MultiThread-1, MultiThread-2 라는 이름을 가진 스레드 2개가 존재한다.

- CoroutineDispatcher 사용해 코루틴 실행하기

1. launch의 파라미터로 CoroutineDispatcher 사용하기

```kotlin
fun main() = runBlocking<Unit> {
			val dispatcher = newSingleThreadContext(name = "SingleThread")
			launch(context = dispatcher) {
						println("[&{Thread.currentThread().name}] 실행")
						}
			}
			
```

![image.png](attachment:a0deb819-2d10-4b76-9967-b0c7363c3d2d:image.png)

멀티 스레드 디스패처 사용해 코루틴 실행하기

```kotlin
fun main() = runBloacking<Unit> {
		val multiThreadDispatcher = newFixedThreadPoolContext(
				nThreads = 2,
				name = "MultiThread"
		)
		launch(context = multiThreadDispatcher) {
				println("[&{Thread.currentThread().name}] 실행")
		}
		launch(context = multiThreadDispatcher) {
				println("[&{Thread.currentThread().name}] 실행")
		}
}
				
```

![image.png](attachment:1ea9f072-940a-47e9-a757-2e0c930e4612:image.png)

1. 부모 코루틴의 CoroutineDispatcher 사용해 자식 코루틴 실행하기

```kotlin
fun main() = runBloacking<Unit> {
		val multiThreadDispatcher = newFixedThreadPoolContext(
				nThreads = 2,
				name = "MultiThread"
		)
		launch(context = multiThreadDispatcher) {
				println("[&{Thread.currentThread().name}] 부모 코루틴 실행")
					launch(context = multiThreadDispatcher) {
						println("[&{Thread.currentThread().name}] 자식 코루틴 실행")

		}
}
				
```

이 코드에서는 가장 상단의 launch 함수로 생성되는 부모 코루틴이 전용 스레드가 2개인 multiDispatcher 를 사용한다. 이 부모 코투린의 launch 함수 람다식 내부에서는 다시 2개의 launch 함수가 호출돼 2개의 코투린을 추가로 생성하는데 이들이 바로 자식 코루틴이 된다.

- 미리 정의된 CoroutineDispatcher

앞서 다룬 newFixedThreadPoolContext 함수를 사용해 CoroutineDispatcher 객체를 생성하면 경고가 출려된다.

![image.png](attachment:9e17d6ad-9dd9-427e-b477-3f036e14b3b4:image.png)

newFixedThreadPoolContext 함수를 사용해 CoroutineDispatcher 객체를 만드는 것이 비효율적일 가능성이 높기 떄문이다. newFixedThreadPoolContext 함수를 사용해 CoroutineDispatcher 객체를 만들게 되면 특정 CoroutineDispatcher 객체에서만 사용되는 스레드풀이 생성되며, 스레드 풀에 속한 스레드의 수가 너무 적거나 많이 생성돼 비효율적으로 동작할 수 있다.

++ 특정 용도를 위해 만들어진 CoroutineDispatcher 객체가 이미 메모리상에 있음에도 해당 객체의 존재를 몰라 다시 CoroutineDispatcher 객체를 만들어 리소르를 낭비하게 될 수도있다.

이러한 개발자의 직접적인 객체 생성문제를 방지하기위해 미리 정의된 CoroutineDispathcer 의 목록을 제공한다.

1. [Dispatchers.IO](http://Dispatchers.IO) : 네트워크 요청이나 파일 입출력 등의 입출력 작업을 위한 CoroutineDispatcher
2. Dispatchers.Default : CPU를 많이 사용하는 연산 작업을 위한 Coroutine Dispatcher 
3. Dispatchers.Main : 메인 스레드를 사용하기 위한 CoroutineDispatcher

- [Dispatchers.IO](http://Dispatchers.IO) : 네트워크 요청이나 파일 입출력 등의 입출력 작업을 위한 CoroutineDispatcher

멀티 스레드 프로그래밍이 가장 많이 사용되는 작업은 입출력 작업이다. 애플리케이션에서는 네트워크 통신을 위해 HTTP 요청을 하거나 DB 작업 같은 입출력 작업 여러 개를 동시에 수행하므로 이런 요청을 동시에 수행하기 위해서는 많은 스레드가 필요하다. 이를 위해 코투린 라이브러리에서는 입출력 작업을 위해 미리 정의된 [Dispatchers.IO](http://Dispatchers.IO) 를  제공한다.

[Dispatchers.](http://Dispatchers.Id)IO 는 입출력 작업을 위해 사용되는 CoroutineDispatcher 객체이다. 코루틴 라이브러리 1.7.2 버전을 기준으로 [DIspatchers.IO](http://DIspatchers.IO) 가 최대로 사용할 수 있는 스레드의 수는 JVM에서 사용이 가능한 프로세서의 수와 64 중 큰 값으로 설정되어 있다. 사용시 여러 입출력 작업을 동시에 수행할 수 있다.

싱글톤 인스턴스이므로 다음과 같이 launch 함수의 인자로 곧 바로 넘겨 사용할 수 있다.

```kotlin
fun main() = runBlocking<Unit>{
		launch(Dispatchers.IO){
				println("[${Thread.currentThread().name}] 코루틴 실행")
			}
	}
	
```

- Dispatchers.Default

대용량 데이터를 처리해야 하는 작업처럼 CPU 연산이 필요한 작업이 있다. 이런 작업을 CPU 바운드 작업이라고 한다. DIspatchers.Default 는 CPU 바운드 작업이 필요할 때 사용하는 CoroutineDispatcher이다.

```kotlin
fun main () = runBlocking<Unit> {
		launch(Dispatchers.Default){
				println("[${Thread.currentThread().name}] 코루틴 실행")
		}
		
	}
```

![image.png](attachment:2d696fd3-3fc5-443c-8aa6-555935c15d78:image.png)

공유 스레드풀을 사용하는 [DIspatchers.IO](http://DIspatchers.IO) 와 Dispatchers.Default

어떻게 이 둘이 같은 스레드풀을 사용할 수 있을까? 그것은 바로 [Dispatchers.IO](http://Dispatchers.IO) 와 Dispatchers.Default 가 코투린 라이브러리의 공유 스레드풀을 사용하기 때문이다.

코루틴 라이브러리는 스레드의 생성과 관리를 효율적으로 할 수 있도록 애플리케이션 레벨의 공유 스레드풀을 제공한다. 이 공유 스레드풀에서는 무제한으로 생성할 수 있으며, 코루틴 라이브러리는 공유 스레드풀에 스레드를 생성하고 사용할 수 있도록 하는 API를 제공한다 .Dispathcers.IO 와 Dispatchers.Default 는 모두 이 API 를 사용해 구현됐기 때문에 같은 스레드 풀을 사용하는 것이다. 물론 , 스레드풀 내에서 [Dispatchers.IO](http://Dispatchers.IO) 와 Dispatchers.Default 가 사용하는 스레드느 구분된다.

![image.png](attachment:7718f5db-f202-42ce-9532-887bdc5fd8a2:image.png)

[Dispatchers.IO](http://Dispatchers.IO) 와 Dispatchers.Default 가 사용하는 스레드는 구분되며, Dispatchers.Default.limitedParallelism(2) 는 Dispatchers.Default 의 여러 스레드 중 2개의 스레드만 사용하는 것을 볼 수 있다.

newFixedThreadPoolContext 함수로 만들어지는 디스패처가 자신만 사용할 수 있는 전용 스레드풀을 생성하는 것과 다르게 [Dispatchers.IO](http://Dispatchers.IO) 와 Dispatchers.Default 는 공유 스레드풀의 스레드를 사용한다는 것을 확실히 짚고 넘아가자.