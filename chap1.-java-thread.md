###쓰레드란?
쓰레드(실이라는 뜻) : 프로그램을 실행하고 있는 주체 

우리가 싱글 쓰레드 프로그램을 작성하여 자바 프로그램을 실행시킬지라도 실제로는 가비지컬렉션용 쓰레드와 같은 백그라운드 쓰레드(`데몬쓰레드`)가 동시에 수행되고 있다. 

###순차, 병렬, 병행

순차(Sequential): 복수의 업무를 순서대로 처리해나가는 모습을 표현한 말.  

병렬(Parallel): 복수의 업무를 동시에 처리하는 모습을 표현한 말. 예를 들어, 10개의 업무를 2명이 분담하여 처리할 때 두 사람이 업무를 병렬적으로 처리해 나가는 것과 같은 이치. 

병행(Concurrent): 순차, 병렬보다 추상도가 높은 표현. 이것은 한 개의 업무를 어떠한 순서로 처리하든 상관없는 여러 개의 작업으로 분할하는 모습을 표현한 말. 10개의 업무를 2종류의 독립된 작업으로 분할해 두면 병행 처리할 수 있는 준비가 끝난다. 작업자가 한 명이라면 병행 처리할 수 있도록 분할해 둔 작업을 순차적으로 처리하게 되지만, 작업자가 2명이라면 같은 작업을 병렬적으로 처리할 수도 있다. 

###쓰레드의 배타제어 

<Example> 

은행계좌에서 돈을 인출한다고 하자. 예금 잔고를 체크하는 부분의 코드는 다음과 같을 것이다. 
```
if (예금 잔고는 필요 금액 이상) {
    예금 잔고를 필요 금액 만큼 줄인다
}
```
이 코드를 2개의 쓰레드가 병행되어 실행된다면 문제가 생긴다.(원자성이 보장되지 않음) 다음의 경우를 살펴보자. 

<쓰레드A가 실행하고 있는 도중에 쓰레드B로 제어권이 넘어간 경우>

|ThreadA                       |ThreadB                          |
|---|---|
|IF 예금 잔고가 필요금액 이상인가? |                                 |
|YES                           |                                 |
|                              |<<<< 여기에서 쓰레드 B로 바뀐다 >>>>|
|                              |IF 예금 잔고가 필요금액 이상인가?    |
|                              |YES                              |
|                              |예금잔고를 필요금액 만큼 줄인다.     |
|                              |예금잔고가 0원이 되었습니다.         |
|                              |<<<< 여기에서 쓰레드 A로 바뀐다 >>>> |
|예금잔고를 필요금액 만큼 줄인다.  |                                  |
|예금 잔고가 -10000원이 되었습니다.|                                 |

이러한 상황을 데이터 레이스 혹은 레이스 컨디션이라고 부른다. 이런 경우를 방지하기 위해서는 교통 정리가 필요한데 이를 일컬어 배타제어 혹은 상호배타(`mutual exclusion`)라 한다. Java에서는 쓰레드의 배타제어를 위해 `synchronized`라고 하는 키워드를 사용한다.

####synchronized 메소드를 적용한 코드
```
public class Bank {

    private int money;
    private String name;

    public Bank(int money, String name) {
        this.money = money;
        this.name = name;
    }

    // 예금
    public synchronized void deposit(int m) {
        money += m;
    }

    // 출금
    public synchronized boolean withdraw(int m) {
        if (money >= m) {
            money -= m;
            return true;
        } else {
            return false;
        }
    }

    public String getName() {
        return name;
    }
}
```

별건 아니지만, 유의해야할 점은 여러개의 Bank 인스턴스를 만든 경우 각 인스턴스들은 각각의 락을 가진다.

##### 락과 모니터
쓰레드의 배타제어를 하는 구조를 모니터(monitor)라 하며 락을 취하고 있는 것을 `모니터를 소유한다` 혹은 `락을 홀드한다`고 표현한다.
현재의 쓰레드가 어떠한 객체의 락을 설정하고 있는지 여부는 `Thread.holdsLock` 메소드로 조사할 수 있다. 현재의 쓰레드가 객체 obj의 락을 설정하고 있다는 내용은 assert를 사용하여 다음과 같이 표현할 수 있다.
`assert Thread.holdsLock(obj)`

#### synchronized block

메소드 전체가 아니라 메소드 일부를 하나의 쓰레드로 동작하게 하고 싶은 경우에는 synchronized block을 사용한다.
```
synchronized(this) {

}
```

#### wait, notify, notifyAll

`java.lang.Object` 클래스의 메소드
- wait: (Lock을 가지고 있는) 인스턴스의 wait set에 현재 쓰레드를 넣는다.
- notify: (Lock을 가지고 있는) 인스턴스의 wait set에서 1개의 쓰레드를 깨운다.
- notifyAll: (Lock을 가지고 있는) 인스턴스의 wait set에서 모든 쓰레드를 깨운다.

#### thread state transition
thread의 상태는 각각 다음과 같다. `Thread.State`의 `enum` 클래스로 정의되어 있다.

`NEW`, `RUNNABLE`, `TERMINATED`, `WAITING`, `TIMED_WAITING`, `BLOCKED`

