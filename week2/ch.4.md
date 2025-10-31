코루틴 빌더와 Job

runblocking 과 launch 를 다뤘다.

코루틴을 생성하는 데 사용하는 함수라고 해서 코루틴 빌더 함수라고 불리는데 코루틴 빌더함수가 호출되면 새로운 코루틴이 생성된다.

모든 코루틴 빌더 함수는 코루틴을 만들고 코루틴을 추상화한 Job 객체를 생성한다. launch 함수 또한 코루틴 빌더이므로 다음과 같이 launch 함수를 호출하면 코루틴이 만들어지고 Job 객체가 생성돼 반환된다.

> join , joinAll 함수를 사용한 코루틴 간 순차 처리
CoroutineStart,LAZY를 사용한 코루틴 지연 시작
코루틴 실행 취소하기
코루틴의 상태
> 

---

# 1. join, joinAll - 코루틴 간 순차 처리

들어가며 ) 코루틴 간에는 순차 처리가 필요한 경우가 종종 발생한다. 예를 들어 데이터 베이스 작업을 순차적으로 처리해야 하는 상황이나 캐싱된 토큰 값이 업데이트된 이후에 네트워크 요청을 해야하는 상황에서는 각 작업을 하는 코루틴이 순차 처리돼야 한다.

Job 객체는 순차 처리가 필요한 상황을 위해 join 험슈룰 제공해 먼저 처리돼야 하는 코루틴의 실행이 완료될 때까지 호출부의 코루틴을 일시 중단하도록 만들 수 있다. 순차 처리가 안 될 경우에 어떤 문제가 발생하며, join 함수를 사용해 어떻게 순차 처리를 할 수있는지 살펴보자.

## 1. 정의

### join()

```kotlin
suspend fun Job.join()
```

**코루틴의 실행이 완료될 때까지 현재 코루틴을 일시 중단하는 함수**

### joinAll()

```kotlin
suspend fun Collection<Job>.joinAll()
```

**여러 코루틴들이 모두 완료될 때까지 현재 코루틴을 일시 중단하는 함수**

---

## 1.2  동작 원리

### join() 동작 흐름

```kotlin
*fun main() = runBlocking {
    println("[${currentTime()}] 메인 시작")
    val job = launch {
        println("[${currentTime()}] 작업 시작")
        delay(2000)
        println("[${currentTime()}] 작업 완료")
    }
    println("[${currentTime()}] join 호출 전")
    job.join()  //  여기서 대기    println("[${currentTime()}] join 호출 후")
}
/*
출력:
[0ms] 메인 시작
[5ms] join 호출 전
[8ms] 작업 시작
[2010ms] 작업 완료
[2012ms] join 호출 후
흐름:
메인 코루틴 ━━━━━━━━━━━━━━━━▶ join 대기 ━━▶ 재개
                ↓
자식 코루틴     ━▶ 시작 ━━▶ delay ━━▶ 완료
                           2000ms
*/*
```

---

### 단일 코루틴 대기

```kotlin
*fun main() = runBlocking {
    println("1. 작업 시작")
    val job = launch {
        repeat(5) { i ->
            println("  작업 진행: ${i + 1}/5")
            delay(500)
        }
    }
    println("2. 메인 코루틴 작업")
    job.join()  // 작업이 끝날 때까지 대기    println("3. 모든 작업 완료!")
}
/*
출력:
1. 작업 시작
2. 메인 코루틴 작업
  작업 진행: 1/5
  작업 진행: 2/5
  작업 진행: 3/5
  작업 진행: 4/5
  작업 진행: 5/5
3. 모든 작업 완료!
*/*
```

---

### 순차 실행 보장

```kotlin
*suspend fun downloadFile(fileName: String): String {
    println("[$fileName] 다운로드 시작")
    delay(1000)
    println("[$fileName] 다운로드 완료")
    return "$fileName.data"
}
suspend fun processFile(data: String) {
    println("[$data] 처리 시작")
    delay(500)
    println("[$data] 처리 완료")
}
fun main() = runBlocking {
    // 파일 다운로드    val downloadJob = launch {
        val file1 = downloadFile("파일1")
        val file2 = downloadFile("파일2")
    }
    // 다운로드 완료까지 대기    downloadJob.join()
    // 다운로드 완료 후에만 처리 시작    println("\n=== 다운로드 완료, 처리 시작 ===\n")
    val processJob = launch {
        processFile("파일1.data")
        processFile("파일2.data")
    }
    processJob.join()
    println("\n=== 모든 작업 완료 ===")
}
/*
출력:
[파일1] 다운로드 시작
[파일1] 다운로드 완료
[파일2] 다운로드 시작
[파일2] 다운로드 완료
=== 다운로드 완료, 처리 시작 ===
[파일1.data] 처리 시작
[파일1.data] 처리 완료
[파일2.data] 처리 시작
[파일2.data] 처리 완료
=== 모든 작업 완료 ===
*/*
```

![image.png](attachment:4eb6c961-842e-4efa-8768-5c04348c6ff7:image.png)

---

## joinAll() 사용법

### 여러 작업 병렬 처리 후 대기

```kotlin
*fun main() = runBlocking {
    val jobs = List(5) { index ->
        launch {
            println("작업 $index 시작")
            delay((index + 1) * 500L)  // 각각 다른 시간            println("작업 $index 완료")
        }
    }
    println("모든 작업 시작됨, 대기 중...")
    jobs.joinAll()  //  모든 작업 완료까지 대기    println("=== 모든 작업 완료 ===")
}
/*
출력:
작업 0 시작
작업 1 시작
작업 2 시작
작업 3 시작
작업 4 시작
모든 작업 시작됨, 대기 중...
작업 0 완료     (500ms 후)
작업 1 완료     (1000ms 후)
작업 2 완료     (1500ms 후)
작업 3 완료     (2000ms 후)
작업 4 완료     (2500ms 후)
=== 모든 작업 완료 ===
*/*
```

---

### 여러 API 병렬 호출

```kotlin
*data class User(val id: Int, val name: String)
data class Post(val userId: Int, val title: String)
data class Comment(val postId: Int, val text: String)
suspend fun fetchUser(id: Int): User {
    println("[User $id] API 호출 시작")
    delay(1000)  // 네트워크 지연 시뮬레이션    println("[User $id] API 호출 완료")
    return User(id, "사용자$id")
}
suspend fun fetchPosts(userId: Int): List<Post> {
    println("[Posts] API 호출 시작")
    delay(1500)
    println("[Posts] API 호출 완료")
    return listOf(Post(userId, "게시글1"), Post(userId, "게시글2"))
}
suspend fun fetchComments(postId: Int): List<Comment> {
    println("[Comments] API 호출 시작")
    delay(800)
    println("[Comments] API 호출 완료")
    return listOf(Comment(postId, "댓글1"), Comment(postId, "댓글2"))
}
fun main() = runBlocking {
    val startTime = System.currentTimeMillis()
    //  나쁜 예: 순차 실행 (총 3300ms)    println("=== 순차 실행 ===")
    val user = fetchUser(1)           // 1000ms    val posts = fetchPosts(user.id)   // 1500ms    val comments = fetchComments(1)   // 800ms    println("순차 실행 시간: ${System.currentTimeMillis() - startTime}ms\n")
    //  좋은 예: 병렬 실행 (총 1500ms)    println("=== 병렬 실행 ===")
    val startTime2 = System.currentTimeMillis()
    val jobs = listOf(
        async { fetchUser(1) },
        async { fetchPosts(1) },
        async { fetchComments(1) }
    )
    // 모든 작업 완료 대기    jobs.joinAll()
    val user2 = jobs[0].await()
    val posts2 = jobs[1].await()
    val comments2 = jobs[2].await()
    println("병렬 실행 시간: ${System.currentTimeMillis() - startTime2}ms")
    println("\n결과:")
    println("- User: $user2")
    println("- Posts: ${posts2.size}개")
    println("- Comments: ${comments2.size}개")
}
/*
출력:
=== 순차 실행 ===
[User 1] API 호출 시작
[User 1] API 호출 완료
[Posts] API 호출 시작
[Posts] API 호출 완료
[Comments] API 호출 시작
[Comments] API 호출 완료
순차 실행 시간: 3305ms
=== 병렬 실행 ===
[User 1] API 호출 시작
[Posts] API 호출 시작
[Comments] API 호출 시작
[Comments] API 호출 완료
[User 1] API 호출 완료
[Posts] API 호출 완료
병렬 실행 시간: 1502ms
결과:
- User: User(id=1, name=사용자1)
- Posts: 2개
- Comments: 2개
 성능 개선: 3300ms → 1500ms (약 54% 단축!)
*/*
```

## 

![image.png](attachment:6170188a-caf9-4718-b4f7-f2594b9fbfb5:image.png)

---

## join vs await 비교

### join() - Job 완료 대기

```kotlin
fun main() = runBlocking {
    val job = launch {
        delay(1000)
        println("작업 완료")
    }
    
    job.join()  *// 완료까지 대기// 반환값 없음*
}
```

### await() - Deferred 결과 대기

```kotlin
fun main() = runBlocking {
    val deferred = async {
        delay(1000)
        "결과"
    }
    
    val result = deferred.await()  *// 결과값 반환*
    println(result)  *// "결과"*
}
```

---

---

# 2. CoroutineStart.LAZY - 코루틴 지연 시작

## 정의

```kotlin
enum class CoroutineStart {
    DEFAULT,  *// 즉시 시작 (기본값)*
    LAZY,     *// 지연 시작 (명시적 start() 호출 필요)*
    ATOMIC,   *// 원자적 시작*
    UNDISPATCHED  *// 디스패치 없이 시작*
}
```

**CoroutineStart.LAZY**: 코루틴을 생성만 하고 즉시 시작하지 않는 옵션. start() 또는 join()/await() 호출 시 시작됨.

---

## 동작 원리

### DEFAULT vs LAZY 비교

```kotlin
*fun main() = runBlocking {
    println("[${currentTime()}] 시작")
    //  DEFAULT: 즉시 시작    val job1 = launch {
        println("[${currentTime()}] DEFAULT 코루틴 실행")
        delay(1000)
    }
    //  LAZY: 생성만, 시작 안 함    val job2 = launch(start = CoroutineStart.LAZY) {
        println("[${currentTime()}] LAZY 코루틴 실행")
        delay(1000)
    }
    println("[${currentTime()}] 코루틴 생성 완료")
    delay(2000)
    println("[${currentTime()}] 이제 LAZY 시작")
    job2.start()  // 명시적 시작}
/*
출력:
[0ms] 시작
[10ms] DEFAULT 코루틴 실행          ← 즉시 실행
[15ms] 코루틴 생성 완료
[2020ms] 이제 LAZY 시작
[2025ms] LAZY 코루틴 실행           ← start() 호출 후 실행
*/*
```

---

## 조건부 실행

```kotlin
*fun main() = runBlocking {
    val heavyJob = launch(start = CoroutineStart.LAZY) {
        println("무거운 작업 시작")
        delay(2000)
        println("무거운 작업 완료")
    }
    print("무거운 작업을 실행할까요? (y/n): ")
    val answer = readLine()
    if (answer == "y") {
        println("작업 시작!")
        heavyJob.start()  // 조건 만족 시에만 실행        heavyJob.join()
    } else {
        println("작업 취소")
        heavyJob.cancel()
    }
}
/*
실행 예시 1:
무거운 작업을 실행할까요? (y/n): y
작업 시작!
무거운 작업 시작
무거운 작업 완료
실행 예시 2:
무거운 작업을 실행할까요? (y/n): n
작업 취소
*/*
```

---

### 필요한 시점에만 초기화

```kotlin
*class DatabaseConnection {
    init {
        println("[DB] 연결 초기화 (비용이 큰 작업)")
    }
    fun query(sql: String): String {
        println("[DB] 쿼리 실행: $sql")
        return "결과"
    }
}
fun main() = runBlocking {
    //  LAZY: DB 연결을 필요한 시점에만 초기화    val dbJob = async(start = CoroutineStart.LAZY) {
        println("[시작] DB 연결 생성")
        delay(1000)  // 연결 시간 시뮬레이션        DatabaseConnection()
    }
    println("앱 시작 - DB 아직 연결 안 됨")
    delay(2000)
    println("\n이제 DB가 필요함")
    val db = dbJob.await()  //  await() 호출 시 시작됨    println(db.query("SELECT * FROM users"))
}
/*
출력:
앱 시작 - DB 아직 연결 안 됨
(2초 대기)
이제 DB가 필요함
[시작] DB 연결 생성
(1초 대기)
[DB] 연결 초기화 (비용이 큰 작업)
[DB] 쿼리 실행: SELECT * FROM users
결과
*/*
```

---

## start() vs join() vs await()

### start() - 시작만

```kotlin
*fun main() = runBlocking {
    val job = launch(start = CoroutineStart.LAZY) {
        println("실행")
        delay(1000)
    }
    job.start()  //  시작만, 대기 안 함    println("다음 작업")  // 바로 실행}
/*
출력:
다음 작업
실행
*/*
```

---

### join() - 시작 + 완료 대기

```kotlin
*fun main() = runBlocking {
    val job = launch(start = CoroutineStart.LAZY) {
        println("실행")
        delay(1000)
    }
    job.join()  //  시작 + 완료 대기    println("다음 작업")  // 1초 후 실행}
/*
출력:
실행
(1초 대기)
다음 작업
*/*
```

---

### await() - 시작 + 결과 대기

```kotlin
*fun main() = runBlocking {
    val deferred = async(start = CoroutineStart.LAZY) {
        println("계산 중")
        delay(1000)
        42
    }
    val result = deferred.await()  //  시작 + 결과 대기    println("결과: $result")
}
/*
출력:
계산 중
(1초 대기)
결과: 42
*/*
```

---

---

# 코루틴 실행 취소하기

## 정의

```kotlin
fun Job.cancel(cause: CancellationException? = null)
```

**실행 중인 코루틴을 취소하는 함수**

---

## 취소 동작 원리

### 기본 취소

```kotlin
*fun main() = runBlocking {
    val job = launch {
        repeat(10) { i ->
            println("작업 $i 실행 중...")
            delay(500)
        }
    }
    delay(1300)  // 1.3초 대기    println("\n취소 요청!")
    job.cancel()  //  취소    println("취소 완료")
}
/*
출력:
작업 0 실행 중...
작업 1 실행 중...
작업 2 실행 중...
 취소 요청!
취소 완료
설명:
- delay(500) 3번 실행 (0, 1, 2)
- 1300ms 후 취소
- delay()는 취소 가능 지점이므로 즉시 취소됨
*/*
```

---

---

## 취소 가능한 코드 작성

### isActive 체크

```kotlin
*fun main() = runBlocking {
    val job = launch {
        var i = 0
        // isActive 체크        while (isActive && i < 10) {
            Thread.sleep(500)
            println("작업 $i")
            i++
        }
        println("코루틴 정리 작업")
    }
    delay(1300)
    println("\n취소 요청!")
    job.cancel()
    job.join()
    println("종료")
}
/*
출력:
작업 0
작업 1
작업 2
취소 요청!
코루틴 정리 작업
종료
isActive가 false가 되어 루프 종료
*/*
```

---

---

### yield() 사용

```kotlin
*fun main() = runBlocking {
    val job = launch {
        repeat(10) { i ->
            yield()  //  취소 체크 + 양보            Thread.sleep(500)
            println("작업 $i")
        }
    }
    delay(1300)
    println("\n 취소 요청!")
    job.cancelAndJoin()  // cancel + join 합친 함수    println("종료")
}
/*
출력:
작업 0
작업 1
작업 2
취소 요청!
종료
yield()가 취소 감지
*/*
```

---

---

# 코루틴의 상태

## 정의

코루틴(Job)은 생명주기 동안 6가지 상태를 가짐:

```kotlin
*/*
상태 다이어그램:
    NEW ──────────► ACTIVE ──────────► COMPLETING ──────────► COMPLETED
     │               │                                            ▲
     │               │                                            │
     │               └────► CANCELLING ──────────────────────────┘
     │                           ▲
     └───────────────────────────┘
                              CANCELLED
*/*
```

---

## 상태별 설명

### 1. 생성

![image.png](attachment:350caf1d-632c-4689-92c7-cb4735d5bc94:image.png)

```kotlin
*// CoroutineStart.LAZY로 생성한 경우에만 NEW 상태*
val job = launch(start = CoroutineStart.LAZY) {
    delay(1000)
}

println("isActive: ${job.isActive}")       *// false*
println("isCompleted: ${job.isCompleted}") *// false*
println("isCancelled: ${job.isCancelled}") *// false// NEW 상태*
```

---

### 2. 실행중

![image.png](attachment:de55bcc4-8a68-453a-bc72-07ce8d0d8a5f:image.png)

```kotlin
val job = launch {  *// 즉시 시작 → ACTIVE*
    delay(1000)
}

println("isActive: ${job.isActive}")       *// true* 
println("isCompleted: ${job.isCompleted}") *// false*
println("isCancelled: ${job.isCancelled}") *// false// ACTIVE 상태*
```

---

### 3. 실행 완료

![image.png](attachment:1057ef16-c0e3-49b8-8834-ffb93eb9a036:image.png)

```kotlin
*val job = launch {
    launch {  // 자식 코루틴        delay(2000)
    }
    println("부모 코드 완료")
    // 여기서 COMPLETING 상태    // (자식 코루틴이 끝날 때까지 대기)}
/*
부모 코드 완료
(2초 대기)
← COMPLETING 상태
*/*
```

---

---

### 4. 취소 중

![image.png](attachment:a107585c-dc0b-4dfd-8f34-dd5823525483:image.png)

```kotlin
val job = launch {
    try {
        delay(10000)
    } finally {
        println("정리 중...")
        delay(1000)  *// 정리 작업// 이 시간 동안 CANCELLING 상태*
    }
}

job.cancel()

*// CANCELLING 상태 (정리 중)*
```

---

### 5. 취소 완료

![image.png](attachment:4aab8c7d-04e6-427d-be47-1ce0a744624f:image.png)

```kotlin
val job = launch {
    delay(10000)
}

job.cancelAndJoin()

println("isActive: ${job.isActive}")       *// false*
println("isCompleted: ${job.isCompleted}") *// true* 
println("isCancelled: ${job.isCancelled}") *// true // CANCELLED 상태*
```

---