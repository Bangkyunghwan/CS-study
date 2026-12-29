# Enum (열거형)

Enum이 상수를 표현하기 위해 사용하는 것은 알고 있었으나, 실제로 다양하게 응용되는 상황에서 정확히 어떤 구조로 동작하는지 이해하기 어려웠다. 그래서 Enum의 사용법뿐 아니라 내부 구조를 중심으로 정리해 보았다.

## 1. Enum이 필요한 이유

어떠한 상태를 표현하려고 할 때 그 상태에는 미리 정해진 여러 종류의 상태가 있을 수 있다. 좀 더 단순하게 말하면 어떤 변수에 값을 대입할 때 대입할 수 있는 값의 후보가 정해져 있는 경우이다.

예를 들어 주문 상태에는 다음과 같은 값이 있다고 가정하자.

- 주문 대기 (PENDING)
- 결제 완료 (PAID)
- 배송 중 (SHIPPING)
- 배송 완료 (DELIVERED)

### 문자열을 사용하는 경우

```java
String status = "PENDING";
String invalidStatus = "PENDNG"; // 오타인데도 컴파일 오류가 발생하지 않음
```

문자열을 사용하면 주문 상태로 정해진 값 이외의 문자열도 변수에 대입할 수 있다.

일반적인 상수로 주문 상태를 정의하더라도 마찬가지이다.

```java
public class OrderStatusString {
    public static final String PENDING = "PENDING";
    public static final String PAID = "PAID";
}
```

```java
String status = OrderStatusString.PENDING;
status = "HELLO"; // 여전히 대입 가능
```

상수로 정의하면 정해진 값을 재사용하기 편하지만, 변수가 String 타입인 것은 변하지 않기 때문에 대입할 수 있는 값 자체를 제한하지 못한다.

### Enum을 사용하는 경우

```java
public enum OrderStatus {
    PENDING,
    PAID,
    SHIPPING,
    DELIVERED
}
```

```java
OrderStatus status = OrderStatus.PENDING;

status = "HELLO";           // 컴파일 오류
status = OrderStatus.READY; // 컴파일 오류: 존재하지 않는 열거 상수
```

Enum을 사용하면 새로운 열거형 타입을 정의하고, 해당 타입으로 선언한 변수에 정해진 열거 상수만 대입하도록 제한할 수 있다. 이러한 특성을 타입 안전성(Type Safety)이라고 한다.

단, Enum도 참조 타입이기 때문에 `null`은 대입할 수 있다. null까지 제한하려면 별도의 검증이 필요하다.

## 2. Enum 사용법

### 2.1. Enum 정의

```java
public enum OrderStatus {
    PENDING,
    PAID,
    SHIPPING,
    DELIVERED
}
```

`enum` 키워드를 통해 열거형을 정의할 수 있다. 각각의 값은 열거 상수(Enum Constant)라고 하고, 관례적으로 대문자로 작성한다.

### 2.2. 변수 사용

```java
OrderStatus status = OrderStatus.PENDING;
```

열거형 타입의 변수를 선언하고 해당 타입의 열거 상수를 대입하여 사용할 수 있다. 위 코드에서 status 변수에는 OrderStatus의 열거 상수만 대입할 수 있다(null 제외).

열거형 타입은 일반적인 참조 타입처럼 클래스의 필드, 메서드의 매개변수, 반환 타입으로도 사용할 수 있다.

```java
public class Order {

    private OrderStatus status;

    public Order(OrderStatus status) {
        this.status = status;
    }

    public OrderStatus getStatus() {
        return status;
    }
}
```

```java
Order order = new Order(OrderStatus.PENDING);
```

### 2.3. 조건문에서 사용

열거형은 특정 상태를 표현하고 각 상태에 따라 다른 동작을 수행하기 위해 사용되는 경우가 많다.

**if문**

```java
if (status == OrderStatus.PENDING) {
    System.out.println("주문 대기 중");
} else if (status == OrderStatus.PAID) {
    System.out.println("결제 완료");
}
```

**switch문**

```java
switch (status) {
    case PENDING:
        System.out.println("주문 대기 중");
        break;
    case PAID:
        System.out.println("결제 완료");
        break;
    case SHIPPING:
        System.out.println("배송 중");
        break;
    case DELIVERED:
        System.out.println("배송 완료");
        break;
}
```

Enum을 switch문에서 사용할 때에는 case에 열거 상수의 이름만 작성하면 된다(Java 8의 switch문 기준). 이 예시에서는 status가 null이면 NullPointerException이 발생한다.

## 3. Enum의 내부 구조

Enum은 사실 클래스의 일종이다. 일반 클래스와 비교하면 인스턴스 생성 등에 여러 제한이 있는 클래스라고 이해할 수 있다.

**각 열거 상수는 해당 열거형 타입의 인스턴스를 나타낸다.**

### 3.1. 열거 상수와 클래스 변수

```java
public enum OrderStatus {
    PENDING,
    PAID,
    SHIPPING,
    DELIVERED
}
```

위의 Enum을 일반적인 클래스로 나타내 보면 다음과 비슷한 구조이다.

```java
// Enum의 구조를 이해하기 위해 일반 클래스로 표현한 예시
public final class OrderStatus {

    public static final OrderStatus PENDING = new OrderStatus();
    public static final OrderStatus PAID = new OrderStatus();
    public static final OrderStatus SHIPPING = new OrderStatus();
    public static final OrderStatus DELIVERED = new OrderStatus();

    private OrderStatus() {
    }
}
```

실제 컴파일된 Enum의 코드와 완전히 동일한 것은 아니지만, 열거 상수가 어떻게 객체를 참조하는지를 이해하기 위한 코드이다.

![열거 상수와 Enum 객체의 관계](images/enum-refs.png)

각 열거 상수와 같은 이름의 클래스 변수가 암묵적으로 선언되고, 각각의 변수가 해당 열거 상수에 해당하는 객체를 참조한다.

즉, OrderStatus라는 클래스의 서로 다른 객체들을 각각 다른 이름의 클래스 변수를 통해 참조할 수 있는 것이다.

열거 상수에 대응하는 클래스 변수는 암묵적으로 `public static final`로 선언된다.

| 키워드 | 의미 |
| --- | --- |
| public | 열거형에 접근할 수 있는 외부 코드에서 접근할 수 있다. |
| static | 별도의 인스턴스 생성 없이 클래스 이름으로 접근할 수 있다. |
| final | 해당 변수가 참조하는 객체를 다른 객체로 변경할 수 없다. |

그래서 `OrderStatus.PENDING`과 같이 클래스 이름으로 사용할 수 있다.

실제 Enum 클래스는 `java.lang.Enum` 클래스를 암묵적으로 상속한다. OrderStatus의 경우 직접적인 상위 타입은 `Enum<OrderStatus>`이다. 일반 클래스와 달리 다른 클래스를 상속할 수 없으며, 외부에서 new를 통해 열거형 인스턴스를 생성할 수도 없다.

```java
OrderStatus status = new OrderStatus(); // 컴파일 오류
```

### 3.2. 객체 생성 시점과 객체 비교

Enum 클래스가 초기화될 때 각 열거 상수에 해당하는 객체가 하나씩 생성되고, 이후에는 생성된 객체를 공유해서 사용한다.

```java
OrderStatus status1 = OrderStatus.PENDING;
OrderStatus status2 = OrderStatus.PENDING;
```

status1과 status2에 값을 대입할 때마다 새 객체가 생성되는 것이 아니라 동일한 PENDING 객체를 참조하게 된다.

![동일한 Enum 객체를 참조하는 변수](images/enum-shared.png)

각 열거 상수에 해당하는 객체를 하나씩 생성해 공유한다는 점에서 싱글톤과 비슷한 느낌이지만, Enum 전체에 하나의 객체만 존재하는 것은 아니다.

참조 타입의 `==`는 두 변수가 동일한 객체를 참조하는지 비교한다. 문자열은 같은 내용을 가진 서로 다른 객체가 존재할 수 있기 때문에 equals()로 내용을 비교하지만, Enum은 같은 열거 상수라면 동일한 객체를 참조하기 때문에 `==`로 비교할 수 있다.

Enum도 equals()를 통해 비교할 수 있으며, 이 경우에도 동일한 객체인지 비교한다.

```java
System.out.println(status1 == status2);      // true
System.out.println(status1.equals(status2)); // true
System.out.println(status1 == OrderStatus.PAID); // false
```

두 방법 모두 사용할 수 있지만, Enum은 `==`만으로도 비교할 수 있고 비교하는 변수가 null이어도 NullPointerException이 발생하지 않기 때문에 일반적으로 `==`를 사용한다.

### 3.3. 필드와 생성자

Enum이 클래스이고 열거 상수가 각각의 객체를 나타내기 때문에 일반 클래스처럼 필드와 생성자를 추가할 수 있다.

각 주문 상태에 대한 한글 설명을 함께 관리하는 예시이다.

```java
public enum OrderStatus {
    PENDING("주문 대기"),
    PAID("결제 완료"),
    SHIPPING("배송 중"),
    DELIVERED("배송 완료");

    private final String description;

    OrderStatus(String description) {
        this.description = description;
    }
}
```

각 열거 상수 뒤의 괄호에 작성하는 값은 해당 인스턴스를 생성할 때 생성자에 전달되는 인자이다. 열거 상수에 해당하는 객체가 생성되면서 해당 생성자가 호출된다.

이를 앞서 살펴본 일반 클래스 구조로 비유하면 다음과 같다.

```java
// 이해를 위한 비유
public static final OrderStatus PENDING =
        new OrderStatus("주문 대기");

public static final OrderStatus PAID =
        new OrderStatus("결제 완료");
```

결국 각각의 열거 상수는 서로 다른 인스턴스를 참조하고, 각각의 인스턴스는 자신만의 인스턴스 변수와 그 값을 가진다.

| 인스턴스 | description |
| --- | --- |
| PENDING | 주문 대기 |
| PAID | 결제 완료 |
| SHIPPING | 배송 중 |
| DELIVERED | 배송 완료 |

**Enum 생성자의 접근 제어자**

Enum의 생성자는 접근 제어자를 생략하면 암묵적으로 private이다. 일반 클래스의 생성자에서 접근 제어자를 생략할 때 패키지 접근 범위(package-private)가 되는 것과 다르다.

```java
OrderStatus(String description) {
    this.description = description;
}

// 위 생성자와 접근 범위가 동일하다.
private OrderStatus(String description) {
    this.description = description;
}
```

Enum 생성자는 public이나 protected로 선언할 수 없으며, 생성자를 아예 선언하지 않으면 private 기본 생성자가 제공된다.

**필드의 불변성**

Enum의 인스턴스 필드를 선언할 때 final은 필수가 아니다.
하지만 Enum 객체는 여러 곳에서 공유되어 사용되므로 일반적으로 필드를 불변으로 관리하는 것이 좋다.

특정 코드에서 열거 상수의 필드 값을 변경하면 그 객체를 참조하는 다른 코드에서도 변경된 값을 보게 되기 때문이다.

참고로 final인 참조 타입 필드도 참조 대상 객체 자체의 변경까지 막지는 않는다.

### 3.4. 여러 필드와 메서드

당연히 여러 개의 필드를 가질 수도 있고 메서드도 정의할 수 있다.

```java
public enum OrderStatus {
    PENDING(100, "주문 대기"),
    PAID(200, "결제 완료"),
    SHIPPING(300, "배송 중"),
    DELIVERED(400, "배송 완료");

    private final int code;
    private final String description;

    OrderStatus(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() {
        return code;
    }

    public String getDescription() {
        return description;
    }
}
```

필드나 생성자, 메서드 등을 추가로 정의할 때에는 마지막 열거 상수 뒤에 세미콜론(;)을 작성하여 구분한다.

```java
OrderStatus status = OrderStatus.PAID;

System.out.println(status.getCode());        // 200
System.out.println(status.getDescription()); // 결제 완료
```

각각의 열거 상수가 해당 열거형의 객체이므로 해당 객체의 필드에 메서드를 통해 접근할 수 있다. 또한 특정 상태에 관련된 데이터들을 함께 관리할 수 있다.

결국 Enum이 특정 제한이 있는 클래스라는 것과 열거 상수에 대응하는 클래스 변수가 각각 Enum 객체를 참조한다는 것을 이해하면 필드, 생성자, 메서드의 사용이나 다양한 응용 방식도 이해하기 쉬워진다.

## 4. Enum에서 기본적으로 제공하는 메서드

| 메서드 | 설명 | 사용 예시 |
| --- | --- | --- |
| values() | 모든 열거 상수를 선언 순서대로 배열에 담아 반환 | `OrderStatus.values()` |
| valueOf(String name) | 이름이 일치하는 열거 상수를 반환 | `OrderStatus.valueOf("PAID")` → OrderStatus.PAID |
| name() | 선언된 열거 상수의 이름을 문자열로 반환 | `OrderStatus.PAID.name()` → "PAID" |
| ordinal() | 열거 상수의 선언 순서 반환 (0부터 시작) | `OrderStatus.PAID.ordinal()` → 1 |
| toString() | 열거 상수의 문자열 표현 반환 | `OrderStatus.PAID.toString()` → "PAID" (기본 동작) |
| compareTo() | 같은 Enum 타입의 열거 상수를 선언 순서대로 비교 | `OrderStatus.PENDING.compareTo(OrderStatus.PAID)` → 음수 |

`values()`와 열거형 타입별 `valueOf(String)`는 컴파일러가 자동으로 제공하는 static 메서드이며, 나머지는 java.lang.Enum에서 상속하는 메서드이다.

- valueOf()는 열거 상수 이름의 대소문자까지 일치해야 하며 존재하지 않는 이름이면 IllegalArgumentException이 발생한다.
- name()은 재정의할 수 없지만 toString()은 재정의할 수 있다.
- ordinal()은 열거 상수의 선언 순서가 변하면 값이 바뀔 수 있으므로 고정된 식별자로는 사용하지 않는 것이 좋다.

## 5. Enum을 통한 동작 정의

Enum의 열거 상수를 단순히 값과 데이터를 표현하는 용도가 아니라, 각 상수에 특정 동작을 정의하는 용도로 사용할 수도 있다.

```java
public enum Operation {
    ADD {
        @Override
        public int calculate(int a, int b) {
            return a + b;
        }
    },

    SUBTRACT {
        @Override
        public int calculate(int a, int b) {
            return a - b;
        }
    },

    MULTIPLY {
        @Override
        public int calculate(int a, int b) {
            return a * b;
        }
    };

    public abstract int calculate(int a, int b);
}
```

```java
Operation.ADD.calculate(10, 5);      // 15
Operation.SUBTRACT.calculate(10, 5); // 5
Operation.MULTIPLY.calculate(10, 5); // 50
```

Operation은 calculate라는 추상 메서드를 정의하고, 각각의 열거 상수에 해당하는 객체는 자신만의 동작을 구현한다.

각 열거 상수 뒤에 중괄호를 작성하는 것은 열거 상수별 클래스 본체(constant-specific class body)를 정의하는 Enum 문법이다. 중괄호가 사용되면 Operation을 상속하는 익명 하위 클래스가 만들어지고 해당 클래스의 인스턴스가 열거 상수가 된다.

![열거 상수마다 다른 동작을 구현하는 구조](images/enum-operation.png)

이 구조 역시 열거 상수에 대응하는 클래스 변수가 객체를 참조하고 있다고 이해하면 편하다. 일반 클래스의 익명 클래스 문법으로 비유하면 다음과 비슷하다.

```java
// 구조를 이해하기 위한 일반 클래스 예시 (Enum 자체의 실제 문법은 아님)
public abstract class OperationExample {

    public static final OperationExample ADD = new OperationExample() {
        @Override
        public int calculate(int a, int b) {
            return a + b;
        }
    };

    public abstract int calculate(int a, int b);
}
```

즉, 추상 메서드가 있는 클래스를 직접 인스턴스화하는 것이 아니라 추상 메서드를 구현한 익명 하위 클래스의 인스턴스를 생성하는 것이다.

Enum에 구현되지 않은 추상 메서드가 있다면 위 예시처럼 각 열거 상수의 클래스 본체에서 해당 메서드를 구현해야 한다.

공통된 행위를 정의하고 구체적인 동작을 각 열거 상수에서 다르게 구현한다는 점에서 앞서 공부한 전략 패턴과 비슷한 방식으로 활용할 수도 있다.

## 6. 인터페이스 구현

Enum은 이미 java.lang.Enum을 상속하기 때문에 다른 클래스를 상속할 수 없지만, 인터페이스를 구현하는 것은 가능하다.

아래 예시는 위의 Operation과 비슷하지만, 추상 메서드를 Enum에서 직접 선언하는 대신 인터페이스의 메서드를 구현하는 방식이다.

```java
public interface Calculable {
    int calculate(int a, int b);
}
```

```java
public enum Operation implements Calculable {
    ADD {
        @Override
        public int calculate(int a, int b) {
            return a + b;
        }
    },

    SUBTRACT {
        @Override
        public int calculate(int a, int b) {
            return a - b;
        }
    };
}
```

```java
Calculable operation = Operation.ADD;
System.out.println(operation.calculate(10, 5)); // 15
```

이처럼 Enum도 인터페이스를 구현하는 일반 클래스와 마찬가지로 다형성을 활용할 수 있다. 위 예시처럼 열거 상수별로 구현하는 것 외에 Enum의 본체에서 하나의 공통 구현을 정의할 수도 있다.

## 7. Enum 활용

### 7.1. JPA에서 Enum을 DB에 저장

JPA에서 엔티티의 필드가 Enum 타입일 경우 @Enumerated를 사용하여 Enum을 DB에 어떻게 저장할지 지정할 수 있다.

```java
@Entity
@Table(name = "orders")
public class OrderEntity {

    @Id
    @GeneratedValue
    private Long id;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;
}
```

일반적인 Enum 매핑에서는 다음 두 가지 저장 방식을 사용할 수 있다.

| 매핑 방식 | PENDING 저장 값 | PAID 저장 값 | SHIPPING 저장 값 |
| --- | --- | --- | --- |
| EnumType.STRING | PENDING | PAID | SHIPPING |
| EnumType.ORDINAL | 0 | 1 | 2 |

- STRING: 열거 상수의 이름을 저장한다.
- ORDINAL: 열거 상수의 선언 순서를 숫자로 저장한다.

ORDINAL 방식은 나중에 상수의 선언 순서가 달라지면 기존에 저장된 값이 다른 상태로 해석될 수 있으므로 일반적으로 STRING 방식을 명시하여 사용하는 것이 좋다. 다만 STRING 방식도 상수의 이름을 변경하면 기존 DB 데이터에 대한 마이그레이션이 필요할 수 있다.

Entity의 Enum 타입 필드는 Java 코드에서 잘못된 상태의 대입을 제한해 준다. 하지만 Enum을 사용한다고 해서 SQL로 직접 값을 넣는 경우까지 제한되는 것은 아니다. DB 수준에서도 정해진 값만 저장하도록 하려면 DB의 CHECK 제약 조건이나 DB 자체의 Enum 타입 등 추가적인 제약이 필요하다.

### 7.2. Controller에서 사용

주식 분석 서비스에서 국내 주식과 미국 주식을 구분해서 조회한다고 가정하자.

```java
public enum Market {
    KR,
    US
}
```

```java
@RestController
public class StockController {

    @GetMapping("/stocks")
    public List<Stock> getStocks(@RequestParam("market") Market market) {
        return stockService.findStocks(market);
    }
}
```

위 코드는 stockService가 주입되어 있다고 가정한 컨트롤러 예시이다.

```http
GET /stocks?market=KR
```

Spring MVC는 HTTP 요청에서 전달받은 문자열 KR을 기본 타입 변환 기능을 통해 Market.KR로 변환한다. 컨트롤러와 서비스에서는 String이 아닌 Market 타입으로 값을 사용할 수 있다.

```http
GET /stocks?market=OTHER
```

정의되지 않은 열거 상수 이름이 입력되면 Market 타입으로 변환할 수 없으므로 타입 변환 오류가 발생한다. 별도의 변환기나 예외 처리 설정이 없으면 일반적으로 HTTP 400 응답으로 처리된다.

미리 지정된 값의 범위를 제한하는 Enum의 특성을 통해 입력값에 대한 검증의 일부를 수행할 수 있는 것이다. 다만 그 값이 실제 비즈니스 상황에서 유효한지 등의 검증은 별도로 필요하다.

### 7.3. 예외 처리에서 에러 코드 관리

Spring Boot에서 예외 처리를 구현할 때에도 Enum을 활용하면 에러 코드, 메시지, HTTP 상태 코드 등을 하나의 열거형으로 관리할 수 있다.

```java
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    USER_NOT_FOUND(
        HttpStatus.NOT_FOUND, "USER_001", "사용자를 찾을 수 없습니다."
    ),

    STOCK_NOT_FOUND(
        HttpStatus.NOT_FOUND, "STOCK_001", "종목을 찾을 수 없습니다."
    ),

    INVALID_INPUT(
        HttpStatus.BAD_REQUEST, "COMMON_001", "잘못된 입력입니다."
    );

    private final HttpStatus status;
    private final String code;
    private final String message;
}
```

위 코드에서 @Getter와 @RequiredArgsConstructor는 Lombok을 사용해 getter와 생성자를 작성하는 부분을 줄인 것이다. HttpStatus도 Spring에서 제공하는 Enum이다.

각 열거 상수에 해당하는 객체는 해당 에러와 관련된 HTTP 상태 코드, 서비스 에러 코드, 메시지를 필드로 가지고 있다.

**커스텀 예외 클래스**

```java
@Getter
public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```

**Service에서 예외 발생**

```java
public Stock findStock(Long id) {
    return stockRepository.findById(id)
        .orElseThrow(() ->
            new BusinessException(ErrorCode.STOCK_NOT_FOUND)
        );
}
```

예외 객체를 생성할 때 ErrorCode 타입으로 어떤 에러가 발생했는지만 지정하면 된다.

**전역 예외 처리**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handle(
            BusinessException e) {

        ErrorCode errorCode = e.getErrorCode();

        return ResponseEntity
            .status(errorCode.getStatus())
            .body(new ErrorResponse(
                errorCode.getCode(),
                errorCode.getMessage()
            ));
    }
}
```

ErrorResponse는 에러 코드와 메시지를 담아 응답하는 DTO라고 가정한다.

![ErrorCode Enum을 활용한 예외 처리 흐름](images/enum-error.png)

예외 처리 클래스에서는 예외 객체가 참조하고 있는 ErrorCode 객체를 통해 응답에 필요한 데이터를 가져오면 된다.

**응답 예시 (HTTP 404 Not Found)**

```json
{
    "code": "STOCK_001",
    "message": "종목을 찾을 수 없습니다."
}
```

각 에러에 대한 정보를 Enum에 정의하여 일관되게 관리할 수 있고, 예외 객체를 생성할 때 에러 코드나 메시지를 직접 반복해서 작성할 필요가 없다.

### 7.4. 정리

위의 활용법 외에도 권한, 결제 수단, 주문 상태 등 Enum을 사용할 수 있는 상황이 다양하다.

결국 Enum은 미리 지정한 열거 상수만 사용할 수 있도록 값의 범위를 제한한다는 것이 핵심이다. 또한 각각의 열거 상수가 객체이기 때문에 해당 값과 관련된 데이터나 동작을 함께 정의하고 관리할 수 있다.

- 특정 상태 또는 유형을 표현할 때
- 정해진 값만 입력되도록 제한할 때
- 각 상태 또는 유형에 관련된 데이터를 함께 관리할 때
- 정해진 상태나 유형에 따라 다른 동작을 수행할 때

이러한 상황에서 Enum을 활용할 수 있다.
