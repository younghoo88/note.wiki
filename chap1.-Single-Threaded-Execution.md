#### Thread Programming의 어려움

수십만번의 동작에서야 오류가 검출되는 경우가 있기 때문에 단순히 동작테스트만으로 안정성을 증명할 수 없다.

Single Threaded Execution pattern에서는 Shared Resource 역할을 하는 클래스가 등장한다. 이 Shared Resource에서 unsafe한 method를 synchronized로 함으로써 보호할 수 있다. 즉, 락을 이용해 single thread로 동작시켜야 한다는 말인데 이 범위를 `Critical section`이라 한다.

```
thread safe method - get execution
thread unsafe method - set execution(Shared resource의 필드값을 변경시키는 등의 작업)
```

##### Single Threaded Execution 패턴의 클래스 다이어그램

|SharedResource|
|--------------|
|safeMethod1|
|safeMethod2|
|unsafeMethod1 {guarded}|
|unsafeMethod1 {guarded}|

#### Single Threaded Execution에서의 데드락

데드락이 생기는 조건

(1) SharedResource 역할을 하는 쓰레드가 복수이다.

(2) 쓰레드가 어떠한 SharedResource 역할을 하는 쓰레드의 락을 취한 상태에서 또 다른 SharedResource역할을 하는 쓰레드의 락을 취하러 간다.

(3) SharedResource역할을 하는 쓰레드의 락을 취하는 순서가 정해져 있지 않다. (SharedResource 역할을 하는 쓰레드가 대칭이다.)


예제) 브라운과 코니가 큰 접시에 담긴 스파게티를 먹으려 합니다. 접시 위에는 스푼과 포크 한 쌍만이 놓여있습니다. 그런데 스파게티를 먹으려면 스푼과 포크 모두 필요합니다. 한 개뿐인 스푼을 코니가 잽싸게 낚아챘습니다. 그러자 브라운은 한 개뿐인 포크를 낚아챘습니다.

이 예제를 위 데드락 조건에 대입시켜보면 다음과 같다.

(1) Multiple SharedResource -> 스푼과 포크

(2) 하나의 SharedResource를 취한 상태에서 또 다른 SharedResource를 취하려는 행동(스푼을 쥐고선 포크를 쥐려는 행동 또는 포크를 쥐고선 스푼을 쥐려는 행동)

(3) 쓰레드가 대칭이다 -> 스푼을 쥐고선 포크를 쥐려는 행동 또는 포크를 쥐고선 스푼을 쥐려는 행동 (즉, 우선 순위가 존재하지 않는다는 말)

#### synchronized 키워드와 명시적 락의 차이점

아래와 같이 명시적으로 lock과 unlock을 지정해주고 호출해주는 형태는 synchronized 키워드를 사용한 방법과 같은 방법일까? 결론적으로 아니다.

```
void method() {
    lock();
    ...
    unlock();
}
```

##### 예외 1) return문이 있으면 락이 해제되지 않는다.

```
void method() {
    lock();
    if (조건식) {
        return; // 여기서 return을 한다면 unlock()메소드가 수행되지 않는다.
    }
    unlock();
}
```

##### 예외 2) 예외가 발생한 경우

```
void method() {
    lock();
    doMethod(); // 여기서 예외가 통보되면 락이 해제되지 않을 수 있다.
    unlock();
}
```

##### 해결방법 

이런 모든 문제를 해결할 수 있는 synchronized 키워드를 사용하는 편이 권장되지만, 굳이! lock(), unlock()을 사용하고 싶다면 다음과 같이 사용한다.

```
void method() {
    lock();
    try {
        ...
    } catch () {
        ...
    } finally {
        unlock();
    }
}
```

#### 최소 단위의 조작

synchronized 메소드는 동시에 한 개의 쓰레드만이 실행할 수 있다. -> 당연한 말이지만 ㅋㅋ

즉, synchronized 메소드가 실행하고 있는 조작은 멀티 쓰레드 관점에서 볼 때 `분할이 불가능한 조작`인 셈이다.  이러한 분할이 불가능한 조작을 일반적으로 `최소 단위(automic)`조작이라고 한다.