# 옵저버 패턴(Observer Pattern)

한 객체의 상태가 변할 때 그 객체에 의존하는 다른 객체들에게 변경 사실을 자동으로 통지하도록 하는 디자인 패턴이다.

## 옵저버 패턴의 구성 요소

- **객체(Object)**: 변화하는 상태를 가진 관찰 대상 객체이다.
- **주체(Subject)**: 관찰 대상 객체의 상태 변화를 감지하고 옵저버들에게 통지하는 객체이다.
- **옵저버(Observer)**: 상태 변경에 대한 알림을 받는 객체이다.

여기서 말하는 객체는 일반적인 객체지향 프로그래밍에서의 객체라는 용어와 달리, 관찰 대상이라는 역할을 가리킨다. 주체, 관찰 대상 객체, 옵저버는 모두 코드상 객체로 구현될 수 있다.

![주체, 객체, 옵저버의 관계](./images/observer-components.png)

그림에서 점선 화살표는 주체가 객체의 상태 변화를 관찰하는 관계를 나타내고, 실선 화살표는 주체가 옵저버들에게 변경 사실을 통지하는 방향을 나타낸다. 상태 변화를 어떤 방식으로 감지하는지는 구현에 따라 달라질 수 있다.

주체와 객체가 합쳐져서 구별되지 않는 경우도 많다.

즉, 변화하는 상태를 가진 객체가 자신의 상태에 변화가 발생했을 때 직접 옵저버들에게 통지하는 역할까지 맡는 경우이다. 일반적으로 이러한 관찰 대상 객체를 주체(Subject) 또는 발행자(Publisher)라고 부르기도 한다.

### 옵저버 패턴의 이해를 위한 예시

**트위터(X) 알림**

어떤 사용자를 팔로우하고 게시물 알림을 설정해 두었다고 가정하자. 해당 사용자가 새로운 게시물을 작성하면 알림을 설정한 팔로워들에게 게시물이 작성되었다는 사실을 알려준다. 팔로워가 직접 게시물이 올라왔는지 계속 확인할 필요가 없다.

- 주체이자 객체: 게시물을 작성하는 사용자의 계정
- 상태 변화: 새로운 게시물이 작성됨
- 옵저버: 해당 계정의 게시물 알림을 설정한 팔로워

## 옵저버 패턴의 코드 구조

![옵저버 패턴의 코드 구조](./images/observer-structure.webp)

출처: [Refactoring Guru - 옵저버 패턴](https://refactoring.guru/ko/design-patterns/observer)

- `Publisher`: 주체이자 관찰 대상 객체이다. 옵저버 목록과 자신의 상태를 관리한다.
- `Subscriber`: 옵저버들이 공통으로 구현하는 인터페이스이다. 통지를 받을 때 호출되는 `update()` 메서드를 정의한다.
- `ConcreteSubscriber`: `Subscriber` 인터페이스를 구현한 구체적인 옵저버이다.
- `Client`: 옵저버 객체를 생성하고 주체에 등록하는 등의 작업을 수행하는 외부 코드이다.

주체는 `subscribe()`와 `unsubscribe()`를 통해 옵저버를 등록하고 해제한다. 자신의 기능(`mainBusinessLogic()`)을 수행하는 과정에서 상태가 변경되면 `notifySubscribers()`를 호출하여 등록된 옵저버들에게 변경 사실을 통지한다.

## Java 예시 코드

 `Topic`과 `TopicSubscriber` 예제 구조를 바탕으로 핵심 동작을 확인할 수 있도록 작성한 코드이다.

### 1. Subject와 Observer 인터페이스

```java
import java.util.ArrayList;
import java.util.List;

interface Subject {
    void register(Observer observer);
    void unregister(Observer observer);
    void notifyObservers();
    Object getUpdate(Observer observer);
}

interface Observer {
    void update();
}
```

`Subject`는 주체가 수행하는 옵저버 등록, 해제, 통지 등의 기능을 정의한다. 이 예시에서는 옵저버가 주체의 데이터를 가져올 수 있도록 `getUpdate()`도 정의한다.

옵저버들은 공통 인터페이스인 `Observer`를 구현한다. 주체가 옵저버 목록을 순회하며 통지할 때 호출하는 `update()` 메서드를 공통으로 정의해 두는 것이다. 이를 통해 주체는 각각의 구체적인 옵저버 클래스를 알 필요 없이 `Observer` 인터페이스를 통해 통지할 수 있다.

### 2. 주체이자 관찰 대상 객체인 Topic

```java
class Topic implements Subject {
    private final List<Observer> observers = new ArrayList<>();
    private String message;

    @Override
    public void register(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void unregister(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers() {
        for (Observer observer : observers) {
            observer.update();
        }
    }

    @Override
    public Object getUpdate(Observer observer) {
        return this.message;
    }

    public void postMessage(String message) {
        this.message = message;
        notifyObservers();
    }
}
```

`Topic`은 변화하는 상태인 `message`와 옵저버들의 목록을 가진다. 또한 옵저버를 등록하거나 해제하는 메서드와 통지를 보내는 메서드도 가진다. 즉, 주체와 관찰 대상 객체의 역할을 모두 맡고 있다.

`postMessage()`가 호출되면 `message`를 변경하고 `notifyObservers()`를 호출한다. 해당 메서드는 옵저버 목록을 순회하며 각 옵저버의 `update()` 메서드를 호출하여 변경 사실을 통지한다.

이 예시에서는 `update()`에 데이터를 전달하지 않으므로, 통지를 받은 옵저버가 `getUpdate()`를 통해 `message`를 직접 가져오도록 한다.

### 3. 구체적인 옵저버인 TopicSubscriber

```java
class TopicSubscriber implements Observer {
    private final String name;
    private final Subject topic;

    public TopicSubscriber(String name, Subject topic) {
        this.name = name;
        this.topic = topic;
    }

    @Override
    public void update() {
        String message = (String) topic.getUpdate(this);
        System.out.println(name + " : " + message);
    }
}
```

`TopicSubscriber`는 `Observer` 인터페이스를 구현한 구체적인 옵저버이다.

주체로부터 통지를 받으면 `update()`가 실행된다. 해당 옵저버는 주체이자 관찰 대상 객체인 `Topic`에 접근하여 `getUpdate()`를 통해 데이터를 직접 가져오고 출력한다. 그렇기 때문에 이 예시에서는 옵저버 객체도 `Topic` 객체의 참조를 멤버 변수로 가지고 있다.

또한 `getUpdate(Observer observer)` 메서드는 옵저버를 파라미터로 받지만 실제로는 이를 사용하지 않고 `message`만 반환한다. 따라서 이 예시에서는 인터페이스와 호출부를 함께 수정한다면 옵저버를 파라미터로 받지 않아도 된다.

### 4. 옵저버 등록 및 실행

```java
public class Main {
    public static void main(String[] args) {
        Topic topic = new Topic();

        Observer observer1 = new TopicSubscriber("옵저버 1", topic);
        Observer observer2 = new TopicSubscriber("옵저버 2", topic);

        topic.register(observer1);
        topic.register(observer2);

        topic.postMessage("새로운 메시지");
    }
}
```

`Main`은 위의 코드 구조 그림에서 Client에 해당한다. `Topic` 객체와 옵저버 객체들을 생성하고, `register()`를 통해 옵저버들을 `Topic`에 등록한다.

이후 `postMessage()`를 호출하여 상태를 변경하면 이미 등록되어 있는 옵저버들의 `update()`가 호출된다. 옵저버들은 각각 `Topic`의 변경된 데이터를 가져와 출력한다.

실행 결과

```text
옵저버 1 : 새로운 메시지
옵저버 2 : 새로운 메시지
```

### 5. Push 방식과 Pull 방식

옵저버에게 통지하면서 필요한 데이터를 직접 전달할 수도 있고, 변경 사실만 통지한 후 필요한 데이터를 가져오는 것은 옵저버에게 맡길 수도 있다.

- **Push 방식**: 주체가 변경 사실을 통지하면서 필요한 데이터도 직접 전달하는 방식이다. 예를 들어 `observer.update(message)`와 같이 호출한다.
- **Pull 방식**: 주체는 변경 사실을 통지하고, 옵저버가 주체에 접근하여 필요한 데이터를 직접 가져오는 방식이다.

위 Java 예시는 Pull 방식이다. 옵저버는 데이터를 직접 가져오기 위해 `Topic`의 참조를 멤버 변수로 가지고 있다.

다만 Pull 방식에서도 `observer.update(this)`처럼 통지할 때 주체의 참조를 전달해 줄 수 있으므로 반드시 멤버 변수로 가지고 있어야 하는 것은 아니다. 위 코드 구조 그림에서는 이 방법을 사용하며, 옵저버가 전달받은 주체에서 데이터를 직접 가져온다면 Pull 방식에 해당한다.

## 정리

옵저버 패턴은 어느 한 객체의 상태 변화가 다른 객체들의 상태 변화 또는 동작의 트리거가 되어야 할 때 활용할 수 있을 것 같다.
