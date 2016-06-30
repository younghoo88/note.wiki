#### 어떠한 경우에 사용하는가?
- 굳이 처리할 필요가 없는 경우
  ex) content 필드의 내용에 변경이 없다면 다시 저장과정을 수행하지 않아도 되는 상황

- 가드 조건이 충족되기를 기다리고 싶지 않은 경우
  Balking 패턴의 특징은 '기다리지 않는다'라는 데 있다. 가드 조건을 만족하지 않으면 대기하지 않고, 바로 돌아가겠다. 바로 돌아가서 다음 작업을 수행하겠다고 하는 경우에 이 패턴을 사용한다. 이렇게 하면 응답성이 높아지겠지.

- 가드 조건을 만족하는 것이 처음 1회뿐인 경우
  (한번 초기화하고, 이후로는 initialized 변수의 값이 변경되지 않기 때문에 stateChangingMethod 메소드를 가지지 않는다.)
```
public class Something {
  private boolean initialized = false;
  public synchronized void init() {
    if (initialized) {
      return;
    }
    doInit();
    initialized = true;
  }
  private void doInit() {
    // 실제 초기화 처리
  }
}
```

여기에 다음과 같이 Guarded Suspension 패턴을 사용하는 것은 잘못된 방법이다.
```
while (initialized) {
  wait();
}
```

일단 한 번 true가 된 이후에는 두 번 다시 false가 되지 않기 때문이다.
가드 조건을 만족하는 것이 처음 한 번뿐인 구체적인 사례로서 인스턴스의 초기화나 종료 처리처럼 '2번 이상은 실행할 수 없는 처리'에 자주 등장한다. Something 클래스의 initialized 필드처럼 '단 한 번만 상태가 변하는 변수'를 일반적으로 래치(latch: 빗장)라고 한다.

#### 참고

- synchronized로 락을 취하려고 블록하고 있는 상태
- wait를 실행하고 wait 셋 안에 있는 상태

(1) synchronized로 락을 취하려고 블록하고 있는 상태
  이 쓰레드를 `엔트리 셋`에 있다고 표현한다. synchronized 안에 들어간 후에 wait, sleep, join 등의 인터럽트 상태를 직접 호출하거나 또는 isInterrupted 메소드나 interrupt 메소드를 사용하여 인터럽트 상태를 체크, 직접 throw해야 한다.

(2) wait 셋 안에 있는 경우 interrupt를 실행하면 InterruptedException이 통보된다.