#### Immutable 패턴을 사용한 클래스

```
public class Person {
    private final String name;
    private final String address;

    public Person(String name, String address) {
        this.name = name;
        this.address = address;
    }

    public String getName() {
        return name;
    }

    public String getAddress() {
        return address;
    }

    @Override
    public String toString() {
        return "Person{" +
            "name='" + name + '\'' +
            ", address='" + address + '\'' +
            '}';
    }
}
```

constructor에서 입력받는 변수들을 class내에서 `final` 키워드와 `private` 키워드로 선언하여 서브클래스의 상속을 방지하고, `getter`만 둠으로써 쓰레드 안전성을 보장하였다. 다른 말로 해당 클래스에 `setter`메소드가 존재한다면 그 클래스는 Immutable 패턴이 아니다.

<Person 클래스의 UML>

|Person|
|------|
|name { frozen } |
|address { frozen } |
|getName {concurrent} |
|getAddress {concurrent} |
|toString {concurrent} |

{frozen} : 인스턴스가 만들어지고 필드가 초기화된 후 값이 변경되지 않는다.

{concurrent} : 복수의 쓰레드에서 동시에 실행해도 괜찮다.

#### Immutable 패턴이 적용되는 경우

1. 인스턴스 생성 후 상태가 변하지 않을 때

2. 인스턴스가 공유되어 빈번하게 액세스될 때

#### 불변성을 위협하는 경우

1.필드가 보유하고 있는 인스턴스를 그대로 getter()메소드의 반환 값으로 사용

```
public final class UserInfo {
    private final StringBuffer info;

    public UserInfo(String name, String address) {
        this.info = new StringBuffer("<info name=\"" + name + "\"address=\"" + address + "\" />");
    }

    public StringBuffer getInfo() {
        return info;
    }

    @Override
    public String toString() {
        return "UserInfo{" +
            "info=" + info +
            '}';
    }
}

public class Main {
    public static void main(String[] args) {
        UserInfo userInfo = new UserInfo("0hoo", "Seoul");
        System.out.println(userInfo.getInfo()); // result: <info name="0hoo"address="Seoul" />
        userInfo.getInfo().append("This String is appended String!");
        System.out.println(userInfo.getInfo()); // result: <info name="0hoo"address="Seoul" />This String is appended String!
    }
}
```

2.생성자에게 인수로서 건넨 인스턴스를 그대로 필드에 대입

```
public class NewPerson {

    private final StringBuffer name;
    private final StringBuffer address;

    public NewPerson(StringBuffer name, StringBuffer address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public String toString() {
        return "NewPerson{" +
            "name=" + name +
            ", address=" + address +
            '}';
    }
}

public class Main {
    public static void main(String[] args) {
        StringBuffer name = new StringBuffer("younghoo");
        StringBuffer address = new StringBuffer("Seoul");
        NewPerson hoo = new NewPerson(name, address);
        System.out.println(hoo);
        name.append(" hey");
        address.append(" appended!");
        System.out.println(hoo);

    }
}

```

결론적으로 클래스의 Immutable을 보장하려면 해당 클래스의 필드가 Immutable인 것이 가장 중요하다고 생각한다. 만일 Immutable한 필드가 아닌 경우에는 생성자의 파라미터값을 그대로 필드에 대입하지 않아야 하고, getter메소드의 반환값이 날 것의 필드값 자체여서도 안된다. (당연한 말이지만 setter는 없어야 한다.)

#### 표준 클래스 라이브러리에서 사용되는 Immutable 패턴

`java.lang.String`

`java.math.BigInteger`

`java.util.regex.Pattern`

`java.lang.Integer`