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
```java
public interface Executor {
	void execute(Runnable command);
}
```
## ExecutorService
- `Executor`를 상속받은 인터페이스로, **작업 등록과 실행**에 대한 책임을 가진다. 
  - `ThreadPoolExecutor`가 `ExecutorService`를 구현한것으로 볼 수 있다. 
  - 내부에 Blocking Queue에 작업을 두고 Thread Pool의 놀고있는 Thread가 이를 가져가 일을 시작ㅎ나다. 
  - 
