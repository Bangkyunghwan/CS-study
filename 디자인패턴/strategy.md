# 전략 패턴 (Strategy Pattern)

기존 코드를 수정하지 않고 알고리즘이나 객체의 동작 방식을 변경할 수 있게 하는 행위 디자인 패턴이다. 프로그램 실행 중에도 사용하는 전략, 즉 동작 방식을 변경할 수 있다.

공통된 행위를 수행하지만 구체적인 동작 방식이 여러 가지일 경우, 공통된 행위를 추상화하여 인터페이스로 정의하고 각각의 동작 방식은 별도의 클래스에서 구현한다.

## 공통된 행위와 구체적인 동작 방식의 코드 예시

```java
interface PaymentStrategy {
    void pay(int amount);
}
```

**공통된 행위** : 결제라는 행위이며, 이를 인터페이스의 `pay()` 메서드로 정의한다.

```java
class CardPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        // 카드 결제 로직
    }
}

class CashPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        // 현금 결제 로직
    }
}
```

**구체적인 동작 방식** : 결제라는 공통 행위를 수행하는 구체적인 방식으로, 카드 결제와 현금 결제를 각각의 클래스에서 구현한다.

결제 모듈에서는 `PaymentStrategy`라는 인터페이스에 의존하도록 구현한다.
런타임 중에 사용자의 결제 방식이 결정되면 해당 방식을 구현한 객체를 전달받아 결제를 수행한다.
이를 통해 결제 모듈의 코드를 수정하지 않고 새로운 결제 방식을 추가하거나 사용하는 결제 방식을 변경할 수 있다.

전략 패턴에서 전략 객체를 전달받아 사용하는 클래스를 컨텍스트(Context) 클래스라고 한다. 위의 예시에서는 결제 모듈에 해당한다.

## 전략 패턴의 구조

![전략 패턴의 구조](https://refactoring.guru/images/patterns/diagrams/strategy/structure-indexed.png?id=ff55c5a6273cf82a5667f3cab5b605c7)

출처: [Refactoring.Guru - 전략 패턴](https://refactoring.guru/ko/design-patterns/strategy)

## 전략 패턴 예시 코드

### 1. 전략 인터페이스 (Strategy)

```java
interface PaymentStrategy {
    void pay(int amount);
}
```

### 2. 구체적인 전략 클래스 (Concrete Strategy)

```java
class CardPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        System.out.println(amount + "원 카드 결제");
    }
}

class CashPayment implements PaymentStrategy {
    @Override
    public void pay(int amount) {
        System.out.println(amount + "원 현금 결제");
    }
}
```

### 3. 컨텍스트 클래스 (Context)

```java
class PaymentService {
    private PaymentStrategy strategy;

    public PaymentService(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public void processPayment(int amount) {
        // 결제 방식과 관계없이 공통으로 수행하는 동작
        if (amount <= 0) {
            throw new IllegalArgumentException("결제 금액이 올바르지 않습니다.");
        }

        // 실제 결제 로직은 전략 객체에 맡긴다.
        strategy.pay(amount);

        System.out.println("결제 완료");
    }
}
```

`PaymentService`는 결제 금액 확인과 같은 공통적인 동작을 수행하고, 실제 결제 로직은 전달받은 전략 객체에 맡긴다.

### 4. 클라이언트 코드 (Client)

```java
public class Main {
    public static void main(String[] args) {
        PaymentService paymentService = new PaymentService(new CardPayment());
        paymentService.processPayment(10000);

        // 프로그램 실행 중 결제 전략 변경
        paymentService.setStrategy(new CashPayment());
        paymentService.processPayment(20000);
    }
}
```

실행 결과

```text
10000원 카드 결제
결제 완료
20000원 현금 결제
결제 완료
```

동일한 `PaymentService` 객체를 사용하면서 전략 객체만 변경하여 실제 결제 방식을 바꿀 수 있다.

새로운 결제 방식이 필요하다면 `PaymentStrategy` 인터페이스를 구현하는 클래스를 추가하면 된다. 클라이언트에서 새로운 전략을 선택하여 전달하면 `PaymentService`의 코드는 수정하지 않아도 된다.

## 전략 패턴의 단점

- 전략을 선택하는 쪽에서는 적절한 전략을 선택하기 위해 전략 간의 차이를 알고 있어야 한다.
- 전략이 몇 개 되지 않고 거의 변하지 않는다면, 인터페이스와 클래스를 별도로 만드는 것이 오히려 코드 구조를 복잡하게 할 수 있다.
