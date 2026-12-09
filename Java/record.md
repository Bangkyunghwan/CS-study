# 레코드(Record)

## 1. 레코드란?

레코드(Record)는 불변 데이터 객체를 간결하게 정의하기 위해 도입된 특별한 종류의 클래스이다. Java 16에서 정식으로 도입되었다.

객체 중에는 상태를 지속적으로 변경하기보다는 단순히 데이터를 저장하고, 필요할 때 해당 데이터를 꺼내 사용하거나 다른 곳으로 전달하기 위한 객체들이 존재한다.

이러한 객체는 생성 이후 상태를 변경할 필요가 없으므로 불변 객체로 설계할 수 있다. 레코드를 사용하면 이러한 객체를 생성하기 위한 클래스를 간결하게 정의할 수 있다.

단, 레코드가 기본적으로 보장하는 것은 완전한 불변성이 아닌 **얕은 불변성(Shallow Immutability)**이다.

### 1.1 기존 클래스 정의 방식

기존 자바에서는 단순히 데이터를 저장하고 전달하기 위한 클래스를 정의할 때도 상당히 많은 코드를 작성해야 했다.

```java
import java.util.Objects;

public final class Person {

    private final String name;
    private final int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String name() {
        return name;
    }

    public int age() {
        return age;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Person other)) return false;

        return age == other.age
                && Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    @Override
    public String toString() {
        return "Person[name=" + name + ", age=" + age + "]";
    }
}
```

실제로 저장하고자 하는 데이터는 이름과 나이뿐이지만, 필요한 기능을 갖추기 위해 다음과 같은 코드를 직접 작성해야 한다.

- final 필드 선언
- 생성자
- 필드 접근 메서드
- equals()
- hashCode()
- toString()



### 1.2 레코드를 사용한 클래스 정의

```java
public record Person(String name, int age) {}
```

레코드를 사용하면 앞서 정의한 클래스와 유사한 기능을 한 줄의 코드로 구현할 수 있다.



## 2. 레코드의 기본 문법과 구조

```java
public record Person(String name, int age) {
}
```

![레코드의 기본 문법과 구조](images/record_structure.png)

- **record 키워드**: 레코드를 선언하기 위한 키워드이다.
- **레코드 헤더(Record Header)**: 레코드가 가지는 데이터의 구성을 선언하는 부분이다.
- **레코드 컴포넌트(Record Component)**: 헤더에 선언되는 각각의 데이터 요소이다.
- **레코드 본문(Record Body)**: 생성자, 메서드 등을 추가로 정의할 수 있는 부분이다.

### 2.1 객체 생성 및 사용

레코드도 클래스의 일종이므로 일반 클래스와 동일하게 `new` 키워드를 사용하여 객체를 생성할 수 있다.

```java
Person person = new Person("Kim", 25);

System.out.println(person.name()); // Kim
System.out.println(person.age());  // 25
```

일반적인 Getter와 달리 레코드는 컴포넌트와 동일한 이름의 접근자 메서드를 제공한다.

따라서 `getName()`이 아닌 `name()`을 호출하여 값을 가져온다.

## 3. 레코드 선언 시 컴파일러가 자동으로 제공하는 요소

```java
public record Person(String name, int age) {}
```

위와 같이 레코드를 선언하면 다음과 같은 요소들이 자동으로 제공된다.

### 3.1 필드

레코드 컴포넌트에 대응하는 필드가 `private final`로 선언된다.

```java
private final String name;
private final int age;
```

따라서 초기화 이후 필드에 다른 값을 대입할 수 없다.

### 3.2 생성자

모든 레코드 컴포넌트를 순서대로 전달받아 필드를 초기화하는 생성자가 제공된다.

```java
public Person(String name, int age) {
    this.name = name;
    this.age = age;
}
```

이를 정규 생성자(Canonical Constructor)라고 한다.

### 3.3 접근자(Accessor)

레코드 컴포넌트와 동일한 이름의 접근자 메서드가 제공된다.

```java
public String name() {
    return this.name;
}

public int age() {
    return this.age;
}
```

필드의 값을 가져올 수 있으며, Setter는 제공되지 않는다.

### 3.4 equals()와 hashCode()

레코드는 기본적으로 같은 레코드 타입에 속하고 각 컴포넌트의 값이 동등한지를 기준으로 객체의 동등성을 판단하도록 `equals()`가 구현된다.

```java
Person p1 = new Person("Kim", 25);
Person p2 = new Person("Kim", 25);
Person p3 = new Person("Kim", 30);

System.out.println(p1 == p2);      // false
System.out.println(p1.equals(p2)); // true
System.out.println(p1.equals(p3)); // false
```

`p1`과 `p2`는 서로 다른 객체이지만, 모든 컴포넌트의 값이 동등하므로 `equals()`의 결과는 `true`이다.

`hashCode()` 역시 컴포넌트를 기반으로 계산되며, `equals()`가 `true`인 객체는 동일한 해시 코드를 가진다.

단, 참조 타입 컴포넌트는 해당 타입의 `equals()` 비교 방식에 영향을 받는다. 배열의 경우 내부 요소까지 자동으로 비교하지는 않는다.

### 3.5 toString()

레코드의 이름과 각 컴포넌트의 이름 및 값을 확인할 수 있는 `toString()`이 제공된다.

```java
Person person = new Person("Kim", 25);

System.out.println(person);
```

출력 결과:

```text
Person[name=Kim, age=25]
```

## 4. 레코드의 생성자

레코드는 생성자를 자동으로 제공하지만, 개발자가 직접 생성자를 정의하는 것도 가능하다.

주로 전달받은 데이터를 검증하거나 가공하기 위해 사용한다.

### 4.1 정규 생성자(Canonical Constructor)

레코드 컴포넌트와 동일한 이름, 타입, 순서의 매개변수를 가지는 생성자이다.

```java
public record Person(String name, int age) {

    public Person(String name, int age) {
        if (age < 0) {
            throw new IllegalArgumentException(
                    "나이는 음수일 수 없습니다."
            );
        }

        this.name = name;
        this.age = age;
    }
}
```

정규 생성자를 위와 같은 방식으로 직접 정의하는 경우 각 인스턴스 변수를 직접 초기화해야 한다.

### 4.2 압축 생성자(Compact Constructor)

압축 생성자는 레코드에서 사용할 수 있는 특별한 형태의 정규 생성자이다.

매개변수 선언을 생략할 수 있으며, 인스턴스 변수의 초기화도 컴파일러가 처리한다.

```java
public record Person(String name, int age) {

    public Person {
        if (age < 0) {
            throw new IllegalArgumentException(
                    "나이는 음수일 수 없습니다."
            );
        }

        name = name.trim();
    }
}
```

```java
Person person = new Person("  Kim  ", 25);

System.out.println(person.name()); // Kim
```

압축 생성자에서는 레코드 컴포넌트에 대응하는 매개변수를 사용할 수 있다.

생성자 본문이 정상적으로 실행된 이후, 각 매개변수의 최종 값이 인스턴스 변수에 자동으로 대입된다.

![압축 생성자의 동작 과정](images/compact_constructor_flow.png)

**주의할 점**

압축 생성자 내부에서는 `this.name`과 같이 인스턴스 변수에 직접 값을 대입할 수 없다.

```java
public Person {
    this.name = name.trim(); // 컴파일 오류
}
```

값을 변경하고 싶다면 인스턴스 변수가 아닌 매개변수의 값을 변경해야 한다.

```java
public Person {
    name = name.trim(); // 정상
}
```

### 4.3 생성자 오버로딩

레코드에서도 생성자 오버로딩이 가능하다.

```java
public record Person(String name, int age) {

    public Person(String name) {
        this(name, 0);
    }
}
```

```java
Person p1 = new Person("Kim", 25);
Person p2 = new Person("Kim");
```

단, 정규 생성자가 아닌 생성자는 `this()`를 사용하여 최종적으로 정규 생성자를 호출해야 한다.

## 5. 레코드와 불변성(Immutability)

### 5.1 불변 객체(Immutable Object)

불변 객체란 생성된 이후 객체의 상태를 변경할 수 없는 객체를 의미한다.

객체의 상태는 인스턴스 변수를 통해 표현되며, 인스턴스 변수에 `final`을 사용하면 초기화 이후 해당 변수에 다른 값을 대입하지 못하도록 할 수 있다.

레코드의 컴포넌트에 대응하는 필드는 모두 `private final`로 선언된다.

```java
public record Person(String name, int age) {}
```

```java
Person person = new Person("Kim", 25);

person.age = 30;   // 컴파일 오류
person.setAge(30); // 존재하지 않는 메서드
```

다른 값을 가진 객체가 필요하다면 새로운 객체를 생성할 수 있다.

```java
Person updated = new Person(person.name(), 30);
```

기존 객체의 상태를 변경하는 것이 아니라 새로운 객체를 생성하는 것이다.

### 5.2 얕은 불변성(Shallow Immutability)

인스턴스 변수가 모두 `final`로 선언되어 있다고 해서 반드시 완전한 불변 객체인 것은 아니다.

기본 타입 변수와 참조 타입 변수에 적용되는 `final`의 특성을 살펴볼 필요가 있다.

- 기본 타입 변수: 저장된 값을 변경할 수 없다.
- 참조 타입 변수: 다른 객체의 참조를 대입할 수 없다. 단, 참조하는 객체의 내부 상태는 변경될 수 있다.

```java
public record Team(String name, List<String> members) {}
```

```java
List<String> members = new ArrayList<>();
members.add("Kim");

Team team = new Team("A팀", members);

members.add("Park");

System.out.println(team.members()); // [Kim, Park]
```

`Team`의 인스턴스 변수인 `members`는 `final`로 선언되어 있지만, 해당 변수가 참조하는 `ArrayList` 객체는 가변 객체이다.

따라서 참조 자체는 변경할 수 없더라도 참조하는 객체의 내부 상태는 변경할 수 있다.

![얕은 불변성](images/shallow_immutability.png)

접근자를 통해 참조하는 객체의 내부 상태를 변경하는 것도 가능하다.

```java
team.members().add("Lee");
```

이처럼 필드에 저장된 값이나 참조 자체는 변경할 수 없지만, 참조하는 객체의 내부 상태까지 변경 불가능하도록 보장하지는 않는 특성을 **얕은 불변성(Shallow Immutability)**이라고 한다.

레코드가 기본적으로 보장하는 것은 얕은 불변성이다.

### 5.3 방어적 복사(Defensive Copy)

객체의 완전한 불변성을 확보하려면 인스턴스 변수가 참조하는 객체의 상태까지 고려해야 한다.

참조하는 객체가 불변 객체이도록 설계하거나, 가변 객체가 외부에서 수정되지 않도록 관리하는 등의 방법을 사용할 수 있다.

대표적인 방법 중 하나가 방어적 복사이다.

```java
public record Team(String name, List<String> members) {

    public Team {
        members = List.copyOf(members);
    }
}
```

`List.copyOf()`를 사용하면 원본 리스트의 이후 변경에 영향을 받지 않는 수정 불가능한 리스트를 얻을 수 있다.

```java
List<String> members = new ArrayList<>();
members.add("Kim");

Team team = new Team("A팀", members);

members.add("Park");

System.out.println(team.members()); // [Kim]
```

접근자를 통해 리스트에 요소를 추가하는 것도 불가능하다.

```java
team.members().add("Lee");
// UnsupportedOperationException 발생
```

단, 리스트에 저장된 요소 자체가 가변 객체라면 해당 요소의 내부 상태는 여전히 변경될 수 있다.

따라서 완전한 불변성을 확보하기 위해서는 참조하는 객체와 그 내부 요소의 상태까지 고려해야 한다.

## 6. 레코드의 다른 특징

### 6.1 인스턴스 메서드 선언 가능

레코드도 클래스의 일종이므로 본문에 인스턴스 메서드를 정의할 수 있다.

```java
public record Rectangle(int width, int height) {

    public int area() {
        return width * height;
    }
}
```

단, 레코드의 인스턴스 변수는 `final`로 선언되므로 인스턴스 변수에 다른 값을 대입하는 메서드는 정의할 수 없다.

```java
public void changeWidth(int width) {
    this.width = width; // 컴파일 오류
}
```

앞서 살펴본 것처럼 참조하는 가변 객체의 내부 상태를 변경하는 메서드는 정의할 수 있으므로 주의해야 한다.

### 6.2 static 필드 및 메서드 선언 가능

정적 필드와 정적 메서드도 선언할 수 있다.

```java
public record Point(int x, int y) {

    public static final Point ORIGIN = new Point(0, 0);

    public static Point of(int x, int y) {
        return new Point(x, y);
    }
}
```

### 6.3 추가적인 인스턴스 변수 선언 불가능

레코드의 인스턴스 변수는 레코드 헤더에 선언된 컴포넌트를 통해서만 정의할 수 있다.

레코드 본문에서 추가적인 인스턴스 변수를 선언할 수 없다.

```java
public record Person(String name, int age) {

    private String address; // 컴파일 오류
}
```

`final`을 붙여도 추가적인 인스턴스 변수 선언은 불가능하다.

### 6.4 클래스 상속 불가능

모든 레코드는 암묵적으로 `java.lang.Record` 클래스를 상속하며, 레코드 클래스 자체는 암묵적으로 `final`로 선언된다.

![레코드의 상속 구조](images/record_inheritance.png)

따라서 다음과 같은 제약이 존재한다.

- 레코드는 다른 클래스를 직접 상속받을 수 없다.
- 다른 클래스가 레코드를 상속받을 수 없다.

### 6.5 인터페이스 구현 가능

클래스 상속은 제한되지만 인터페이스 구현은 가능하다.

```java
public interface Shape {
    int area();
}
```

```java
public record Rectangle(int width, int height)
        implements Shape {

    @Override
    public int area() {
        return width * height;
    }
}
```

인터페이스를 활용한 다형성도 사용할 수 있다.

### 6.6 제네릭 사용 가능

일반 클래스와 마찬가지로 제네릭을 사용할 수 있다.

```java
public record Pair<T, U>(T first, U second) {}
```

```java
Pair<String, Integer> pair = new Pair<>("Kim", 25);

System.out.println(pair.first());  // Kim
System.out.println(pair.second()); // 25
```

## 7. 일반 클래스와 레코드 비교

| 구분                   | 일반 클래스          | 레코드           |
| -------------------- | --------------- | ------------- |
| 선언 키워드               | class           | record        |
| 객체 생성                | new             | new           |
| 필드 선언                | 직접 선언           | 컴포넌트 기반 자동 선언 |
| 필드 재대입               | 설계에 따라 가능       | 불가능           |
| 생성자                  | 직접 정의 또는 기본 생성자 | 정규 생성자 자동 제공  |
| 접근자                  | 직접 정의           | 자동 제공         |
| equals(), hashCode() | 필요에 따라 재정의      | 컴포넌트 기반 자동 구현 |
| toString()           | 필요에 따라 재정의      | 자동 구현         |
| 인스턴스 메서드             | 가능              | 가능            |
| static 필드 및 메서드      | 가능              | 가능            |
| 추가 인스턴스 변수 선언        | 가능              | 불가능           |
| 클래스 상속               | 조건에 따라 가능       | 불가능           |
| 인터페이스 구현             | 가능              | 가능            |
| 제네릭                  | 가능              | 가능            |

## 8. 레코드 활용 예시

### 8.1 DTO(Data Transfer Object)

DTO는 계층 간 또는 시스템 간 데이터를 전달하기 위해 사용되는 객체이다.

데이터를 전달하는 것이 주된 목적이며, 전달할 데이터를 생성 이후 변경할 필요가 없는 경우가 많으므로 레코드를 활용하기 적합하다.

기존에는 다음과 같이 DTO 클래스를 정의할 수 있었다.

```java
@Getter
@AllArgsConstructor
public class StockResponse {

    private final String symbol;
    private final String companyName;
    private final BigDecimal price;
}
```

레코드를 사용하면 다음과 같이 간결하게 정의할 수 있다.

```java
public record StockResponse(
        String symbol,
        String companyName,
        BigDecimal price
) {}
```

Spring Controller에서도 일반 객체와 동일하게 반환할 수 있다.

```java
@GetMapping("/stocks/{symbol}")
public StockResponse getStock(@PathVariable String symbol) {
    return stockService.getStock(symbol);
}
```

실제로 Spring Data JPA 공식 문서에서도 레코드가 값 기반의 동등성 비교와 자동으로 제공되는 메서드 등의 특징을 가지므로 DTO Projection을 정의하기에 적합하다고 설명한다.

### 8.2 여러 값을 하나의 객체로 반환

자바에서는 메서드가 여러 개의 값을 개별적으로 반환할 수 없다.

여러 개의 관련된 값을 반환해야 하는 경우, 해당 값을 담기 위한 레코드를 정의한 후 레코드 객체를 반환할 수 있다.

```java
public record Statistics(
        int min,
        int max,
        double average
) {}
```

```java
public Statistics calculate(int a, int b) {
    int min = Math.min(a, b);
    int max = Math.max(a, b);
    double avg = (a + (double) b) / 2;

    return new Statistics(min, max, avg);
}
```

```java
Statistics result = calculate(10, 30);

System.out.println(result.min());     // 10
System.out.println(result.max());     // 30
System.out.println(result.average()); // 20.0
```

배열이나 컬렉션을 이용하여 여러 값을 반환하는 것과 달리, 각각의 데이터가 어떤 의미를 가지는지 명확하게 표현할 수 있다.

## 9. 정리

레코드는 데이터를 저장하고 전달하기 위한 클래스를 간결하게 정의할 수 있도록 제공되는 자바 문법이다.

필드, 생성자, 접근자, equals(), hashCode(), toString() 등을 자동으로 제공하므로 반복적으로 작성해야 하는 보일러플레이트 코드를 줄일 수 있다.

또한 인스턴스 변수가 모두 `private final`로 선언되므로 얕은 불변성을 보장한다. 완전한 불변성을 확보하기 위해서는 참조하는 객체의 내부 상태까지 고려해야 한다.

객체 자체의 상태를 지속적으로 변경할 필요가 없고, 데이터를 저장하고 전달하는 것이 주된 목적이라면 레코드를 사용하는 것이 적합하다.

반면 인스턴스 변수의 값을 지속적으로 변경해야 하거나 클래스 상속 등이 필요한 경우에는 일반 클래스를 사용하는 것이 적합하다.


