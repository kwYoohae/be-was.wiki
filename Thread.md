# Thread의 History
- Java라는 언어와 Java virtual machine (JVM)은 동시성 프로그래밍을 지원하기 위해 만들어졌다
  - 모든 실행은 `Thread` Context에서 발생을 합니다.
- JDK1.0 에서는 `Thread`클래스를 통해서 Thread를 생성할 수 있도록 하였습니다
  - `Memory Model`은 우선 JVM의 메모리구조라고 생각을 하면된다.
- JDK1.2에서는 `Runnable` 인터페이스가 도입이 되어 Thread의 실행로직과 동작을 분리하게 되었습ㄴ디ㅏ.
- 이후, Java 5부터는 Thread를 미리 생성해두는 `Thread Pool`, `Concurrent collection` 등을 도입하게 되었다.
  - 기존 `Collection`은 Thread-Safe하지 않았지만 `Concurrent collection`을 통해 내부적으로 Thread-safe한 컬렉션을 지원하기 시작하였다.
- JDK 7부터는 우리가 잘아는 `fork()`, `join()`을 제공하였다
- 이후, JDK 8부터는 `Stream`을 지원하면서 `synchronized`를 사용하지 않고 간결하게 병렬처릴르 사용할 수 있게 되었습니다.
- JDK9에서는 Reactive Stream API를 발표하였습니다.
- 이후에도 지속적으로 발전해 나가고 있습니다.

# Thread의 향후 지향점
- 초기버전에서는 **직접** 쓰레드를 다루면서 `synchronized`로 쓰레드의 동기화를 처리하는등 **개발자가 직접 Thread를 관리하고 동기화를 구현하였습니다**
- 이후 JDK 5부터는 `concurrent` 패키지가 나오면서, Thread관리와 동기화, `Thread Pool`등의 인터페이스를 통해, 저수준이 아닌 고수준으로 Thread를 다루게 되었습니다
- JDK8 부터는 람다와 스트힘의 도입으로 `paralle`등으로 쉽게 함수형 프로그램밍을 통해서 동시적 작업을 효과적으로 구현하였습니다.
- 앞으로의 행보는 직접 `Thread`를 다루게 하는것 보다는 높은 추상화를 통한 고수준 API를 통해서 직접관리하지 않게 할것이빈다
  - 리액티브 프로그래밍등을 통해서 개발자의 부담을 줄일것 ㅇ비니다.

# Java에서의 Thread
- Java에서는 JVM 안에서 여러개의 Thread가 실행이 됩니다.
  - Thread는 Process보다 가볍습니다. `Stack`과 `PC Register`의 영역만 새로 생성하고 나머지 영역은 공유를 합니다.

# Java의 Thread 모델
- Thread는 User Level Thread와 Kernel Level Thread 2가지가 존재한다.
- `User Level Thread`
  - 사용자 라이브러리를 통해 사용자가 만든 Thread
- `Kernel Level Thread`
  - 커널에 의해 생성되고 운영체제가 직접 관리하는 Thread
- 이런 `User Level Thread`는 `Kernel Level Thread`에 매핑되어 실행하게 됩니다.
- 이때 매핑하는 방법은 Many-to-One, One-to-One, Many-to-Many 총 3가지가 존재하니다.
### Many-to-One Model
- 여러 사용자 쓰레드를 하나의 커널 쓰레드에매핑합니다.
  - 한 쓰레드가 Blocking되면 전체 프로세스가 Block됩니다.
  - 하나의 쓰레드만 커널을 이용할 수 있습니다. 이는 **멀티 코어에서 병렬로 실행될 수 없다는** 소리입니다.
  - 동기화와 리소스 공유가 쉽습니다.
  - Java의 초기 모델인 `Green Thread`의 쓰레드 모델과 같습니다.
### One-to-One Model
- 사용자의 Thread와 커널 Thread를 1:1로 매핑합니다.
  - 하나가 Blocking되도 다른 쓰레드가 실행이 될 수 있습니다.
  - 단점으로는 사용자 쓰레드를 간단히 만들고 싶어도 커널 쓰레드를 함께 생성해야합니다.
  - 이는 시스템 성능에 큰 부담을 줍니다.
### Many-to-Many
- 여러개의 사용자 쓰레드를 작거나 같은 수의 커널 쓰레드로 연결합니다.
  - 개발자는 원하는 만큼 쓰레드를 생성할 수 있습니다.
  - 하나의 쓰레드가 Blocking되면 커널은 다른 쓰레드의 수행을 스케쥴이 가능합니다.
  - 이는 1:1 모델로 동작하는것도 허용이 됩니다.
## Green Thread vs Native Thread
### Green Thread
- Green Thread는 Many-To-One 모델로 멀티코어에서 효율이 낮다
- Application 수준에서 구현이 된다
- 동기화 및 자원 공유가 용이하다
### Native Thread Model
- JDK 8까지 사용되고 있는 Model이다
- OS 수준에서 구현이되고 커널에서 관리한다
- 높은 정확도의 동시성처리를 하고 Green과 달리 멀티 코어 시스템을 활용한다
- 하지만, **쓰레드의 동기화 및 자원 공유가 복잡하다**
### Fiber Thread Model
- JDK 9이후에 사용되고 있는 Model이다
- Java의 Thread와는 별도로 동작하는 경량화된 쓰레드이다.
- 기존 Thread보다 가벼워 많은 개수를 생성해도 괜찮고, 비동기 및 병렬처리를 효율적으로 처리한다.

# 그래서 Java에서 Thread는 어떻게 써?
## 1. Thread 상속받기
- 쓰레드를 만드는 가장 간단한 방식으로는 Thread를 상속하는 방식이다.
  - `Thread`를 상속하면 `run()`이라는 메서드를 구현해야하는데, 이곳에 원하는 작업을 하면 된다.
  - 이후 실행을 할때는 `start()`라는 메서드를 호출하면 된다.
  - 그냥 `run()`을 호출하면, Thread가 생성되지 않고 `main` 쓰레드에서 실행이된다.
```java
public class Test extends Thread{

  @Override
  public void run() {
    final String threadName = getName();
    System.out.println("threadName = " + threadName);
  }
}

  public static void main(String[] args) {
    for (int i = 0 ; i < 5; i++) {
      final Test test = new Test();
      test.start();
    }
  }
```
![img](https://github.com/kwYoohae/be-was/assets/74089271/aae28893-b468-4fd1-9f79-71eb89c17dc3)
- 다음과 같이 `Thread`의 이름을 보면, `main`과는 다른 `Thread`인것을 알 수 있다.
- 이 방식은 `extends`를 사용하기 때문에, Java는 **단일 상속**을 지원하므로 **다른 클래스를 상속받을 수 없어서 잘 사용되지 않는다**

## 2. `Runnable` 인터페이스 구현
- `Runnable`은 `public void run()` 만 정의 되어있는 인터페이스이다.
```java
public class ThreadRunnable implements Runnable{
	@Override
	public void run() {
		final String name = Thread.currentThread().getName();
		System.out.println("name = " + name);
	}
}

public class Main {
  public static void main(String[] args) {
    for (int i = 0 ; i < 5; i++) {
      final ThreadRunnable runnable = new ThreadRunnable();
      final Thread thread = new Thread(runnable);
      thread.start();
    }
  }
}
```
- 다음처럼 `Runnable`의 `run()`에 실행하고싶은 로직을 넣고 이후 `Thread`의 생성자에 구현체를 넣고 thread를 실행하면 된다
- 이때, Thread는 순서대로 실행되는것이 아니다.   
  ![img_1](https://github.com/kwYoohae/be-was/assets/74089271/8f9baa8d-9e73-417f-a640-c2d8fcfb29e9)

## 3. 람다식으로 생성하기 
- 지금까지 상속을 받고 이리저리하였지만, 람다의 등장으로 빠르게 생성할 수 있게 되었다.
```java
public class ThreadRunnable {
	public static void main(String[] args) {
		Thread thread = new Thread(() -> {
			System.out.println("안녕하세요!!");
			System.out.println(Thread.currentThread().getName());
		});

		thread.start();
	}
}
```
- 다음과 같이 생성하여도 작동하는데는 문제가 없다.

# Thread 실행제어하기
## Thread의 상태
1. Thread를 만들고 `start()`를 호출하면, 실행 대기열에 저장이된다.
- 이런 대기열은 `Queue`로 구성이 되어있고, 자신의 차례가 될때까지 기다린다.
2. 실행대기 상태로 있다가 자신의 차례가 온다면 실행상태가 된다.
3. 주어진 실행시간이 다되가거나, `yield()`를 만난다면 실행대기 상태가된다.
- 이후 다음 차례의 쓰레드가 실행상태가 된다.
4. 실행중 `suspend()`, `sleep()`, `wait()`, `join()`, I/O Block에 의해 일시정지가 될 수 있다.
- I/O Block은 우리가 입출력에서 기다리는것을 말한다.
5. 지정된 일시 정지 시간이 다되어 `time-out`이 되거나 `notify()`, `resume()`, `interrupt()`가 호출된다면 일시정지 상태를 벗어난다
- 이후, 다시 실행대기열에 저장되고 자신의 차례를 기다린다.
6. 실행을 모두 마치거나. `stop()`이 호출되면 쓰레드는 소멸이 된다.

### Sleep
- `Thread.sleep()`으로 쓰레드를 일정시간동안 중지시킬 수 있다.

### Interrupts
- 쓰레드에게 하던것을 멈추고 다른것을 하라고 하는 메서드입니다.
- `interrupt()` 메서드로 사용이 가능합니다.
- `interrupt()`그저 쓰레드의 상태를 `interrupted`로 바꾸는것이지, 작업을 멈추라고 하는것이 아니다 (즉, 강제종료와는 다름)
```java
public class InterruptExample implements Runnable {

	@Override
	public void run() {
		try	{
			while (true) {
				System.out.println("코드 실행중");
				Thread.sleep(10);
			}
		} catch (InterruptedException e) {
			e.printStackTrace();
		}
	}

	public static void main(String[] args) {
		Thread thread = new Thread(new InterruptExample());
		thread.start(); // 스레드 시작

		try {
			Thread.sleep(3000); // 3초 후에 스레드를 인터럽트
			thread.interrupt(); // 스레드에 인터럽트 요청
		} catch (InterruptedException e) {
			e.printStackTrace();
		}
	}
}
```


### suspend(), resume(), stop()
- `suspend()`는 일시정지고 `resume()`을 호출하면 다시 실행된다.
- `stop()`은 호출되는 즉시 쓰레드가 종료가 된다

### yield()
- 말 그대로 다른 쓰레드에게 주어진 실행시간을 다음 쓰레드에게 양보하는것이다.

### join()
- 쓰레드가 종료될때까지 기다리는것이다.
```java
public class JoinExample extends Thread{
	@Override
	public void run() {
		System.out.println("thread name = " + getName());
	}

	public static void main(String[] args) {
		for (int i = 0; i < 10; i++) {
			final JoinExample joinThread = new JoinExample();
			joinThread.start();
			try {
				joinThread.join();
			} catch (InterruptedException e) {
				
			}
		}
	}
}
```
- 이전에는 순서대로 나오지 않던 결과가, 순서대로 나오게 되었다.
  <img width="224" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/44a9f506-d6a1-4a33-bd7c-08e7fd890566">


### 지금까지의 단점
- `Thread`를 상속받는 것은 **더 이상 클래스를 상속** 못한다는 단점이 존재한다
- `Runnable`은 `Thread` 대신 사용할 수 있는 좋은 방법이지만, 이는 **반환 값이 없다**라는 단점이 존재한다.
  - 또한, 매번 쓰레드 생성과 종료를 해야하기 때문에 큰 오버헤드가 발생이 된다.
- 이들은 이후에 설명할 `Executor`, `Callable`에서 해결할 수 있다

# Thread의 우선순위는 어떻게 판단할까?
- `Thread`에서는 우선순위가 존재하며 **특정 Thread가 더 많은 작업시간을 가지도록** 할 수 있습니다.
## Thread의 우선순위 지정하는 법
- `Thread`안의 메서드를 통해서 지정할 수 있고, 해당하는 상수도 존재한다
```java
/* 쓰레드의 우선순위를 변경하는 메서드 */
void setPriority(int new Priority)

/* 쓰레드의 우선순위를 반환하는 메서드 */
int getPriority()

/* 쓰레드의 최대 우선 순위 */
public static final int MAX_PRIORITY = 10; 
/* 쓰레드의 최소 우선 순위 */
public static final int MIN_PRIORITY = 1;
/* 쓰레드의 기본 우선 순위 */ 
public static final int NORM_PRIORITY = 5;
```
- **숫자가 높을 수록 우선순위가 높다**
- 우선순위의 변경은 **쓰레드를 실행하기 전에** 변경해야한다
- 멀티코에서는 사실, 우선순위에 따른 차이가 거의 존재하지 않는다.
  - OS 스케쥴러에 따라서 다른 결과를 얻는다

# `Thread`, `Runnable` 단점 해결하기
## Callable
- `Runnable`은 반환값을 못받지만 `Callable`은 반환값을 얻을 수 있다.
```java
@FunctionalInterface
public interface Callable<V> {
  V call() throws Exception;
}
```
- `call()`을 이전의 `Runnable`과 똑같이 재정의 하면 된다. 

## Future
- 비동기적인 작업의 현재 상태를 조회하거나 결과를 가져올 수 있는 인터페이스이다
  - 비동기작업이란, 현재 진행중인 Thread가 아닌, 별도의 Thread에서 작업을 하는것을 말합니다. 
- 이를 통해 멀티쓰레드 환경에서 처리된 데이터를 다른 쓰레드에게 전달이 가능합니다.

```java
public interface Future<V> {
	/* 작업을 취소시키는 메서드 */
  boolean cancel(boolean mayInterruptIfRunning);
    /* 작업의 취소 여부를 반환하는 메서드 */
  boolean isCancelled();
    /* 작업의 완료 여부를 반환하는 메서드 */
  boolean isDone();
  
    /* 블로킹 방식으로 결과를 가져오는 메서드 */
  V get() throws InterruptedException, ExecutionException;
  V get(long timeout, TimeUnit unit) throws InterruptedException, ExecutionException, TimeoutException;
}
```
## Executor
- Thread를 매번 사용하기 위해서 생성하고, 종료하는것은 비효율적이라 **Thread Pool**이라는 것이 나오게 되었다
  - `Executor` 인터페이스는 쓰레드 풀의 구현을 위한 인터페이스라고 볼 수 있다. 
- 이는 **등록된 작업을 실행하는 책임만을 가진다**
- 기존 쓰레드를 만들고 관리하는 작업을 Application에서 분리한것이라고 볼 수 있다. 
```java
public interface Executor {
	void execute(Runnable command);
}
```
## ExecutorService
- `Executor`를 상속받은 인터페이스로, **작업 등록과 실행**에 대한 책임을 가진다. 
  - `ThreadPoolExecutor`가 `ExecutorService`를 구현한것으로 볼 수 있다.
- `ExecutorService`는 `Runnable`이나 `Callable`을 구현한 Task의 실행과 종료를 수행합니다. 
```java
/* ExecutroService의 구현체 불러오기 */ 

/* 지정된 수 만큼의 고정된 쓰레드 풀을 생성 */
Executors.newFixedThreadPool(int nThreads);

/* 호출 당시에 필요한 만큼의 쓰레드 풀을 생성 */ 
Executors.newCachedThreadPool();

/* 일정 시간 뒤에 실행되는 작업 및 주기적으로 수행되는 Thread Pool을 인자만큼 생성 */ 
Executors.newScheduledThreadPool(int corePoolSize);

/* Thread를 병렬가능하게 갯수를 유지하고 동적으로 늘리고 줄임 */
Executors.newWorkStealingPool(int parallelism); // Java 8부터 
```
### execute(), shutdown()
```java
public class ExcutorExample {
	public static void main(String[] args) {
		final ExecutorService executorService = Executors.newFixedThreadPool(5);
		Runnable runnable = () -> System.out.println(Thread.currentThread().getName());
		executorService.execute(runnable);

		// 사용하면 종료를 해줘야함
		executorService.shutdown();

		// 완료된 작업(shutdown)은 다시 돌릴 수 없음
		executorService.execute(runnable);
	}
}
```
- 다음과 같이 `execute`를 통해서 실행시킬 수 있다. 실행시키고 `shutdown()`을 하지 않으면 계속돌고 종료가 되지 않는다
- `shutdown()`을 호출하면 종료가 되고 이후, 다시 `execute`를 하면 실행되지 않는다
### shutdownNow()
- 이 방식은 `Interrupt`를 발생시켜서 즉시 종료하는 방법입니다.
```java
public class ExcutorExample {
	public static void main(String[] args) {
		Runnable runnable = () -> {
			System.out.println(Thread.currentThread().getName() + " 이 시작되었습니다");
			while (true) {
				if (Thread.currentThread().isInterrupted()) {
					System.out.println(Thread.currentThread().getName() + " 이 Interrupt 되었습니다");
					break;
				}
			}
			System.out.println(Thread.currentThread().getName() + " 이 종료되었습니다");
		};
		final ExecutorService executorService = Executors.newFixedThreadPool(5);
		executorService.execute(runnable);

		/* interrupt를 발생시켜서 바로 종료 시킨다 */
		executorService.shutdownNow();
	}
}
```
## Executor에서의 비동기 작업
- `ExecutorSevice`는 동시에 여러 작업을 실행시키는 메서드를 제공한다 
  - 이를 추적할 수 있도록 `Future`를 반환한다. 
  - 반환된 것들은 모두 **실행된 작업이다**
### submit()
- 실행한 작업들은 추가한다, 또한, 반환값으로 `Future`를 반환하여 작업 내역도 알 수 있다. 
  - 위의 `Future`에서 `get` 메서드를 다시 살펴보자 
- `execute()`와 달리 `Runnable`과 `Callable` 인터페이스 둘다 인자로 받습니다. 
```java

public class ExcutorExample {
  public static void main(String[] args) throws ExecutionException, InterruptedException {
    Callable<String> callable = () ->  {
      return "Hi Haechan";
    };
    final ExecutorService executorService = Executors.newFixedThreadPool(5);
    final Future<String> submit = executorService.submit(callable);
    final String s = submit.get();
    System.out.println("Futer의 반환값 : " + s);
    executorService.shutdown();
  }
}
```
<img width="227" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/4cb41c6c-8707-4193-8066-323aaef81917">

### invokeAll
- 주어진 작업을 동시에 모두 실행을하고, 모든 작업이 끝날때 `List<Future>` 값을 반환함
- **모든 결과가 나올때까지 대기를 함**
  - 그래서 끝나는 시간은 가장 긴 작업의 시간과 같다 
```java
public class ExecutorServiceTest {
	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final ExecutorService executorService = Executors.newFixedThreadPool(5);

		Callable<String> second3 = () -> {
			Thread.sleep(3000L);
			System.out.println("3초가 걸리는 작업이 이제 시작되었습니다.");
			return "3초걸린 작업 \n";
		};

		Callable<String> second1 = () -> {
			Thread.sleep(1000L);
			System.out.println("1초가 걸리는 작업이 이제 시작되었습니다.");
			return "1초걸린 작업 \n";
		};

		final long startTime = System.currentTimeMillis();
		final List<Future<String>> futures = executorService.invokeAll(Arrays.asList(second1, second3));
		for (Future<String> future : futures) {
			System.out.println(future.get());
		}

		final long endTime = System.currentTimeMillis();
		System.out.println("수행시간은 다음과 같습니다 : " + (endTime - startTime));
		executorService.shutdown();
	}
}
```
<img width="317" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/b11e6c01-62b7-4b53-b56b-b813094cd877">
- 다음과 같이 수행시간은 3초인것을 알 수 있다. 

### invokeAny
- 가장 빨리 끝난 작업 결과만 구한다. 
  - 그래서 가장 짧게 걸리는 작업이 걸리는 시간과 같다. 
  - 나머지 작업들은, 완료가 된것이 아니기 때문에 `cancel`처리가 된다
```java
public class ExecutorServiceTest {
	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final ExecutorService executorService = Executors.newFixedThreadPool(5);

		Callable<String> second3 = () -> {
			Thread.sleep(3000L);
			System.out.println("3초가 걸리는 작업이 이제 시작되었습니다.");
			return "3초걸린 작업 \n";
		};

		Callable<String> second1 = () -> {
			Thread.sleep(1000L);
			System.out.println("1초가 걸리는 작업이 이제 시작되었습니다.");
			return "1초걸린 작업 \n";
		};

		final long startTime = System.currentTimeMillis();
		final String result = executorService.invokeAny(Arrays.asList(second1, second3));
		System.out.println(result);

		final long endTime = System.currentTimeMillis();
		System.out.println("수행시간은 다음과 같습니다 : " + (endTime - startTime));
		executorService.shutdown();
	}
}
```
<img width="275" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/3e5420e1-1eb8-4903-a0fa-8f754b12f94f">   

- 확인해보면 `second3`의 작업은 실행조차 되지 않은것을 볼 수 있다.

## `Futrue`의 단점
- `Future`는 결과를 얻기 위해서 Blocking 방식으로 차례로 대기를 해야한다는 단점이 존재한다. 
  - 또한, 외부에서 완료시킬 수 없다. 
  - 여러개의 `Future`를 조합할 수 없다 
  - 작업완료는 오직 `get`을 호출할때 timeout기능을 이용을 해야한다. 
- 이 단점을 보완한 것이 `CompletableFuture`이다 

# CompletableFuture 클래스 
- `Future`의 단점을 해결하기 위해서 Java 8부터 생겨난 클래스이다. 
  Thread Pool의 기본값은`ForkJoinPool`을 사용하는데, 이는 프로세서 수에 따라 최적의 성능을 낸다, 그렇기 때문에 따로 생성할 필요가 없다
## CompletableFuture의 기능 
### runAsync
- 반환값이 없는 경우에 사용을 하는 함수로, 비동기 작업으로 실행한다. 
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
			System.out.println(Thread.currentThread().getName());
		});

		future.get();
	}
}
```
- 이때, `get()`의 반환값은 `Void`이다 
- 작업은 다음과 같이 실행이 되고, Thread는 **ForkJoinPool**에서 가져온것을 알 수 있다.
  - **ForkJoinPool`은 JVM에 의해서 자동으로 관리가 된다 
- 물론, 인자를 변경하면 원하는 ThreadPool을 사용할 수 있다.

<img width="312" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/63e97125-1f4f-4ab4-8825-2d329ea0a807">

### supplyAsync
- 반환값이 필요한경우 해당함수를 사용한다. 
```java
public class CompletableFutureExample {

  public static void main(String[] args) throws ExecutionException, InterruptedException {
    /* 원하는 ThreadPool 생성 */
    final ExecutorService executorService = Executors.newFixedThreadPool(2);

    final CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
      System.out.println(Thread.currentThread().getName());
      return "작업완료";
    }, executorService);

    final String result = future.get();
    System.out.println("result = " + result);

	/* 종료 까먹지 말기 */
    executorService.shutdown();
  }
}
```
- 결과를 보면, 제대로 반환하는것을 볼 수 있다. 또한, Thread Pool을 직접 명시했으므로 ForkJoinPool이 아닌것도 확인이 가능하다

<img width="339" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/df66d99e-c280-4094-87db-7c8493008b66">

## Callback 지원 함수
- 기존에는 어떤것이 동작한후, 혹은 동작이 끝나면 다른것을 진행하라는 것을 지시하지 못했다
- 하지만, Callback함수의 기능이 생기면서 동작후 다른 동작을 명령할 수 있게 되었다. 

### thenApply, thenAccept
- `thenApply`는 반환 값을 받고, 다시 다른값을 반환하는 콜백함수이다 
```java
public class CompletableFutureExample {

  public static void main(String[] args) throws ExecutionException, InterruptedException {
    final CompletableFuture<String> thenApplyTest = CompletableFuture.supplyAsync(() ->
            "반환 값은 내 쓰레드 이름이야 : " + Thread.currentThread().getName()
    ).thenApply((result) -> result.toUpperCase());

    final String result = thenApplyTest.get();
    System.out.println(result);
  }
}
```

<img width="444" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/bb6f861d-0ac6-470d-980b-5e4c6b65b2d2">

### thenAccept
- `thenAccept`는 반환 값을 받고, 더 이상 반환값이 없는 콜백함수이다
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<Void> thenAcceptTest = CompletableFuture.supplyAsync(() ->
			"반환 값은 내 쓰레드 이름이야 : " + Thread.currentThread().getName()
		).thenAccept((result) -> System.out.println("Accept는 반환값이 없어 -> result : " + result));

		thenAcceptTest.get();
	}
}
```

### thenRun
- 반환값을 받는것 없이 바로 다른 작업을 실행합니다. 
  - 다른 작업을 실행하기 때문에 안에 `Runnable`을 사용하면 됩니다
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<Void> future = CompletableFuture.runAsync(
				() -> {
					System.out.println("이 작업은 : " + Thread.currentThread().getName() + "가 실행해");
				})
			.thenRun(() -> {
				System.out.println("ThenRun에서의 작업은 :" + Thread.currentThread().getName() + "가 실행해");
			});

		future.get();
	}
}
```
- 어차피 반환값을 안받기 때문에 `runAsync()`로 돌리게 되었다. 
- 또한, 끝나고 이후 콜백함수이므로, 같은 Thread가 작업을 하는것을 볼 수 있다. 

### thenCombine
- 각각의 작업을 독립적으로 한뒤, 둘다 완료되었을때, `thenCombine`이 실행이 됩니다.
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<String> firstTask = CompletableFuture.supplyAsync(() -> {
			System.out.println("1번 작업 : " + Thread.currentThread().getName());
			return "1번 작업 종료";
		});

		final CompletableFuture<String> secondTask = CompletableFuture.supplyAsync(() -> {
			System.out.println("2번 작업 : " + Thread.currentThread().getName());
			return "2번 작업 종료";
		});

		final CompletableFuture<String> combineFuture = firstTask.thenCombine(secondTask, (f, s) -> {
			System.out.println("combine작업 : " + Thread.currentThread().getName());
			System.out.println("첫번째 인자 : " + f);
			System.out.println("두번째 인자 : " + s);
			return f + "\n" + s;
		});

		final String result = combineFuture.get();
		System.out.println(result);
	}
}
```

<img width="348" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/7e174a37-0fd0-402d-8280-e639c572ac54">

- `thenCombine`에서 실행한 쓰레드는 2번작업의 Thread인것을 확인할 수 있다. 

### ThenCompose
- 두 작업을 이어서 실행하도록 한다. 
- 이전작업의 결과를 받아서 사용이 가능하다
```java
	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<String> firstTask = CompletableFuture.supplyAsync(() -> {
			System.out.println("1번 작업 : " + Thread.currentThread().getName());
			return "1번 작업 종료";
		});

		final CompletableFuture<String> composeFuture = firstTask.thenCompose((result) ->
			CompletableFuture.supplyAsync(() -> {
				System.out.println("compose작업 : " + Thread.currentThread().getName());
				return result + "\n" + "compose 작업도 종료";
			})
		);

		final String result = composeFuture.get();
		System.out.println(result);
	}
```
- 구현시 주의 사항으로는 `thenCompose`안은 `CompletableFuture<>`를 반환해야한다

<img width="376" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/ef5c4d7b-a975-4c24-b609-6e77f242bf70">

- `thenCompose`작업과 이전 작업은 Thread가 다른것을 볼 수 있다. 

### anyOf
- `invokeAny`와 같이 `anyOf`는 먼저 끝난 하나의 작업에 대해 콜백함수를 적용합니다.

```java
/* anyOf */
public class CompletableFutureExample {

  public static void main(String[] args) throws ExecutionException, InterruptedException {
    final CompletableFuture<String> firstTask = CompletableFuture.supplyAsync(() -> {
      System.out.println("1번 작업 : " + Thread.currentThread().getName());
      return "1번 작업";
    });

    final CompletableFuture<String> secondTask = CompletableFuture.supplyAsync(() -> {
      try {
        Thread.sleep(1000L);
      } catch (InterruptedException e) {
        throw new RuntimeException(e);
      }
      System.out.println("2번 작업 : " + Thread.currentThread().getName());
      return "2번 작업";
    });

    final List<CompletableFuture<String>> futures = Arrays.asList(firstTask, secondTask);

    final CompletableFuture<String> future = CompletableFuture.anyOf(firstTask, secondTask)
            .thenApply((result) -> result + "(콜백 적용)");

    final String result = future.get();
    System.out.println(result);
  }
}
```
- 결과를 확인해보면 `secondTask`는 실행도안되고 끝난것을 알 수 있다. 
  - 또한, 콜백의 결과도 1번작업에만 적용이 된것을 알 수 있다. 

<img width="389" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/d98e268a-2f8d-4614-b654-53fdf8bd0350">

### allOf
- 한번에 Blocking할때 아주 유용한 메서드입니다. 
  - 모든 작업이 끝나는것을 기다리고 어떤 동작을 하고싶을때 해당 메서드를 사용합니다. 
- 사용방법이 위의 `anyOf`와 다르게, 콜백함수의 리턴값으로는 `Void`를 가지게 됩니다. 
  - 그래서, 함수들의 결과값을 받고싶다면 `join`이라는 함수를 통해서 값을 기다려야합니다. 
  - 이후 콜백을 적용하면 됩니다. 
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<String> firstTask = CompletableFuture.supplyAsync(() -> {
			System.out.println("1번 작업 : " + Thread.currentThread().getName());
			return "1번 작업";
		});

		final CompletableFuture<String> secondTask = CompletableFuture.supplyAsync(() -> {
			try {
				Thread.sleep(1000L);
			} catch (InterruptedException e) {
				throw new RuntimeException(e);
			}
			System.out.println("2번 작업 : " + Thread.currentThread().getName());
			return "2번 작업";
		});

		final CompletableFuture<String> future = CompletableFuture.allOf(firstTask, secondTask)
			.thenApply((x) -> {
				final String firstResult = firstTask.join();
				final String secondResult = secondTask.join();
				return firstResult + secondResult + "(콜백 적용)";
			});

		final String result = future.get();
		System.out.println(result);
	}
}
```
- 각각 끝나는시간이 다르기 때문에, `join()`을 통해서 값을 가져와야한다. 사실상 `thenApply()`안에 있는 인자인 `x`는 사용하지 않고 `null`을 반환한다

<img width="343" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/e050c70a-fe31-44db-93c2-9e9c9b72c242">

## 예외 처리하기 

### exceptionally
- 이는 발생한 에러를 받아서 예외를 처리하는 예외처리 콜백이다. 
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
			try {
				Thread.sleep(1000L);
			} catch (InterruptedException e) {
				throw new RuntimeException(e);
			}
			System.out.println("future를 실행하는 Thread : " + Thread.currentThread().getName());
			if (1 == 1) {
				throw new IllegalArgumentException("Exception을 터트렸습니다");
			}
			return "Thread 테스트 : " + Thread.currentThread().getName();
		}).exceptionally(e -> {
			System.out.println("exceptionally 에서 실행하는 쓰래드 : " + Thread.currentThread().getName());
			return e.getMessage();
		});

		future.get();
	}
}
```
- 실행할 수 있는 방법이 많지 않아서 다음과 같이 구성하였다 
- 중요한점은 return으로 꼭 제네릭값이 `String`이어야한다는것이다. 그래서 `runAsync()`로는 안된다
  - 만약, `runAsync()`로 하고 싶다면 `thenApply`를 붙여서 `String`을 반환하게 하면 실행할 수 있다. 

<img width="506" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/92ad73c3-1df9-4750-ace8-3bb787b6145f">

- 쓰레드는 같은 쓰레드가 진행하는것을 알 수 있다. 

### handle, handleAsync
- 결과 및 에러를 반환시켜서, `exceptionally`보다 많은 행동을 처리할 수 있다.
```java
public class CompletableFutureExample {

	public static void main(String[] args) throws ExecutionException, InterruptedException {
		final CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
			try {
				Thread.sleep(1000L);
			} catch (InterruptedException e) {
				throw new RuntimeException(e);
			}
			System.out.println("future를 실행하는 Thread : " + Thread.currentThread().getName());
			if (1 == 1) {
				throw new IllegalArgumentException("Exception을 터트렸습니다");
			}
			return "Thread 테스트 : " + Thread.currentThread().getName();
		}).handle((result, e) -> {
			System.out.println("exceptionally 에서 실행하는 쓰래드 : " + Thread.currentThread().getName());
			return result;
		});

		final String result = future.get();
		System.out.println(result);
	}
}
```
- 그냥 이전에 비해 좀더 많은 것을 할 수 있다고 생각하면된다. 또한, 이 상태에서 `result`의 값은 `null`로 나오게 된다. 

# 동시성 문제 해결하기 
- 이제 멀티쓰레드를 잘 활용하게 된다면 동시성 문제가 발생하게 된다 예를들면 다음과 같은 예제가 존재한다. 
```java
public class ConcurrentExample {

	private static int count = 0;

	public static void main(String[] args) {

		for (int i = 0; i < 10; i++) {
			Thread thread = new Thread(() -> {
				for (int j = 0; j < 10; j++) {
					count++;
				}
			});
			thread.start();
		}

		System.out.println(count);
	}
}
```
<img width="258" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/a026dc6d-3c76-4d47-a3a6-edb10bbaf521">

- 쓰레드에서는 공용 변수인 `count`의 값을 총 10번 올리고 중지한다. 
  - 이때, 읽고있는데 이미 `count`의 값이 다른 쓰레드에 의해 올라갈 수 도 있다. 
  - 이는 동시에 접근해서 발생한 문제로 볼 수 있다. 그래서 동시성 문제라고 한다. 
- 이를 해결하는 방법은 쓰레드끼리 차례대로 접근하라고 하는 방식이다 이제 그 방식에 대해서 알아보자 

## 직접 Lock 호출
- `Lock`을 호출해서 `lock()`과 `unlock()`으로 임계구역내의 데이터를 변경하지 못하게 막는 방식이다. 
```java

public class ConcurrentExample {

	private static int count = 0;

	public static void main(String[] args) throws InterruptedException {

		Lock lock = new ReentrantLock();

		for (int i = 0; i < 10; i++) {
			Thread thread = new Thread(() -> {
				try {
					lock.lock();
					for (int j = 0; j < 10; j++) {
						count++;
					}
				} catch (Exception e) {
					e.printStackTrace();
				} finally {

					lock.unlock();
				}
			});
			thread.start();
		}

		Thread.sleep(1000L);
		System.out.println(count);

	}
}
```
- 여기서 `main` 메서드 마지막에 `sleep()`을 걸지 않으면, 계산이 끝나기도전에 출력이 되어서 동시성을 확인하지 못한다

<img width="262" alt="image" src="https://github.com/kwYoohae/be-was/assets/74089271/dcc1b5e8-cb25-450f-8134-454bd6b33780">

- 확인해보면 제대로 100이라는 계산값이 나오는것을 알 수 있다. 
### Lock의 종류
- `ReentrantLock` : 기본적인 lock으로 lock이 있어야 임계지역에 들어가서 읽고 쓸 수 있습니다. 
- `ReentrantReadWriteLock` : 이 락은 lock이 없어도 **읽는것**은 가능하지만, 쓰는것은 불가합니다. 
- `StampedLock` : 낙관적 읽기 락으로 만약, 쓰기 `lock`이 사용을하면, `lock`이 해제됩니다. 그래서 다시 `lock`을 얻어야 읽을 수 있습니다. 

## synchronized
- `synchronized`는 `Lock`에 비해서, 공정성 있게 쓰레드에게 `Lock`을 분배한다. 
  - 그래서 `Lock`을 받지 못하는 쓰레드가 없도록 노력한다 
  - 즉, **공정성**이 존재한다. 

### Example
```java
public class ConcurrentExample {

	private static int count = 0;

	public static void main(String[] args) throws InterruptedException {

		for (int i = 0; i < 10; i++) {
			Thread thread = new Thread(() -> {
				for (int j = 0; j < 10; j++) {
					increaseCount();
				}
			});
			thread.start();
		}

		Thread.sleep(1000L);
		System.out.println(count);

	}

	private static synchronized void increaseCount() {
		count++;
	}
}
```
- `synchronized`는 메서드 또는 코드 블록 앞에서 사용을 할 수 있다. 
```java
    for (int j = 0; j < 10; j++) {
	    synchronized(this) {
			count++;
		}
    }
```
- 그래서 `static` 메서드가 아니면 다음과 같은 방법으로 `this`를 불러서 사용할 수 도 있다. 
  - 이때 `this`처럼 `synchronized` 안에 들어가는 값은, 락을 걸고자 하는 객체의 참조변수를 넣으면 된다.

## Atomic Type
- `Atomic` 타입은 Compare And Swap 방식으로 이 문제를 해결한다.

### Example
```java
public class ConcurrentExample {

	private static AtomicInteger count = new AtomicInteger(0);

	public static void main(String[] args) throws InterruptedException {

		for (int i = 0; i < 10; i++) {
			Thread thread = new Thread(() -> {
				for (int j = 0; j < 10; j++) {
					count.compareAndSet(count.intValue(), count.intValue() + 1);
				}
			});
			thread.start();
		}

		Thread.sleep(2000L);
		System.out.println(count.get());

	}
}
```
- 이번에는 값을 변경하는데 시간이 조금 더 걸려서, 2초를 기다리니까 제대로 값이 나오는것을 볼 수 있었다. 
- `Atomic` 타입은 `AtomicInteger` 말고도 다양하게 존재한다. 

## Concurrent Collection
- `Concurrent Collection`은 **Thread-Safe**한 자료구조로, 이전에는 동시성을 위해서 `synchronized Collection`을 사용했었다
  - `Concurrent Collection`은 `synchronized Collection`과는 달리, 데이터를 여러 부분으로 나누어 락을 걸어서 Thread가 동시 접근 가능하게 하였다
- 종류는 `ConcurrentHashMap<>` 과 같은것들이 존재한다. 