#### Suspension 패턴의 가드조건

`getRequest`메소드로 실행하고자 하는 것은 requestQueue로부터 한개의 Request 인스턴스를 꺼내고싶다는 것이다. 이것이 안전하게 실행되려면 다음 조건을 만족해야 한다.

`queue.peek() != null`

이는 꺼낼 요소가 존재한다는 조건이며, 이렇게 충족시켜야 할 조건을 Suspension 패턴의 가드 조건이라고 부른다.

