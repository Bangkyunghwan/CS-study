# Optional

## 1. null의 문제점과 Optional의 등장 배경

### 1.1 null이란?

```java
String name = null;
```

참조형 변수에 null이 할당되어 있다는 것은 해당 변수가 어떠한 객체도 참조하고 있지 않다는 것을 의미한다.

이러한 상태에서 객체의 메서드를 호출하려고 하면 NullPointerException(NPE)이 발생한다.

```java
name.length(); // NullPointerException
```

이를 방지하기 위해서는 조건문을 통해 참조형 변수에 null이 할당되어 있는지 검사한 후 객체를 사용해야 한다.

```java
if (name != null) {
    System.out.println(name.length());
}
```

### 1.2 null의 문제점

참조형 변수가 항상 특정 객체를 참조한다면 문제가 없지만, 정상적인 로직을 수행하는 과정에서도 참조할 객체가 존재하지 않는 상황이 발생할 수 있다.

예를 들어 특정 ID에 해당하는 사용자를 조회하는 메서드가 있다고 가정하자.

```java
public User findUser(Long id) {
    // 사용자 조회
}
```

해당 ID의 사용자가 존재하지 않는다면 null을 반환할 수 있다.

하지만 메서드의 반환 타입만으로는 반환값이 null일 가능성이 있는지 알 수 없다.

극단적으로 말하면 이러한 가능성이 명확하게 표현되거나 전달되지 않는다면, 개발자는 모든 참조형 변수에 대해 null 검사를 수행한 후 객체를 사용해야 안전하다는 문제가 발생한다.

### 1.3 반복적인 null 검사

사람(Person), 자동차(Car), 보험(Insurance) 사이에 다음과 같은 관계가 있다고 가정하자.

![Person, Car, Insurance의 객체 관계](images/person_car_insurance.png)

각 클래스는 다음과 같은 구조를 가진다. (Getter 생략)

```java
class Person {
    private Car car;
}

class Car {
    private Insurance insurance;
}

class Insurance {
    private String name;
}
```

특정 사람이 가입한 자동차 보험의 이름을 가져오는 메서드를 작성하면 다음과 같다.

```java
public String getInsuranceName(Person person) {
    return person.getCar().getInsurance().getName();
}
```

하지만 자동차를 소유하지 않은 사람도 있을 수 있고, 자동차는 있지만 보험에 가입하지 않은 사람도 있을 수 있다.
보험에 가입한 경우에는 보험 이름이 항상 존재한다고 가정한다.

따라서 NPE를 방지하기 위해 각각의 참조형 변수에 대해 null 검사를 수행해야 한다.

```java
public String getInsuranceName(Person person) {
    if (person != null) {
        Car car = person.getCar();

        if (car != null) {
            Insurance insurance = car.getInsurance();

            if (insurance != null) {
                return insurance.getName();
            }
        }
    }

    return "Unknown";
}
```

위와 같이 각 객체의 존재 여부를 확인하기 위해 반복적인 null 검사가 필요하며, 객체 사이의 관계가 복잡해질수록 핵심 로직보다 null을 검사하는 코드가 많아지게 된다.

### 1.4 null의 문제점 정리

- **가독성 저하:** 반복적인 null 검사로 인해 코드가 복잡해지고 핵심 로직을 파악하기 어려워진다.
- **의미 전달 부족:** 변수의 타입이나 메서드의 반환 타입만으로는 값이 존재하지 않을 가능성을 알 수 없다.
- **NPE 발생 가능성:** 참조형 변수가 당연히 객체를 참조하고 있을 것이라고 생각하여 사용하는 경우 NPE가 발생할 수 있다.
- **null의 의미가 모호함:** 정상적인 로직에서 값이 존재하지 않아 null이 반환된 것인지, 초기화되지 않은 것인지, 의도하지 않은 오류로 인해 null이 반환된 것인지 구분하기 어렵다.

이러한 문제를 개선하기 위해 Java 8에서 Optional 클래스가 도입되었다.

---

## 2. Optional이란?

**Optional은 값이 존재하거나 존재하지 않는 상황을 표현하기 위해 사용하는 제네릭 컨테이너 클래스이다.**

컨테이너라고 불리는 이유는 하나의 값을 담을 수 있는 클래스이기 때문이다. Optional에는 값이 존재하는 상태와 값이 존재하지 않는 상태가 있다.

![값이 존재하는 Optional과 값이 없는 Optional](images/optional_concept.png)

두 변수 모두 Optional 객체를 참조하고 있으며, 내부 값의 존재 여부만 다르다.

```java
Optional<String> name = Optional.of("Kim");

Optional<String> emptyName = Optional.empty();
```

위와 같이 실제 값이 존재하는 Optional 객체와 값이 존재하지 않는 Optional 객체가 있다.

Optional 타입의 변수를 사용하는 개발자는 해당 Optional 내부에 값이 존재하지 않을 수도 있다는 사실을 인지할 수 있으며, Optional에서 제공하는 여러 메서드를 이용하여 값의 존재 여부에 따른 처리를 수행할 수 있다.

### Optional을 이용한 의미 전달

기존의 사용자 조회 메서드와 Optional을 반환하는 사용자 조회 메서드를 비교해 보자.

```java
public User findUser(Long id) {
    // ...
}
```

```java
public Optional<User> findUser(Long id) {
    // ...
}
```

두 번째 메서드는 반환 타입에 Optional을 명시함으로써 메서드를 사용하는 개발자에게 User 객체가 존재하지 않을 수도 있다는 사실을 전달한다.

즉, 반환 타입 자체에 **사용자를 반환할 수도 있지만, 사용자가 존재하지 않을 수도 있다.** 라는 의미가 포함되어 있다.

```java
Optional<User> user = findUser(1L);

user.ifPresent(u -> System.out.println(u.getName()));
```

반환 타입이 Optional이므로 User 객체를 직접 반환받는 것이 아니라 User를 담을 수 있는 Optional 객체를 반환받는다.

따라서 User 객체의 메서드를 직접 호출할 수 없으며, Optional에서 제공하는 메서드를 통해 내부 값에 접근하거나 값이 존재하지 않는 상황을 처리해야 한다.

---

## 3. Optional의 내부 구조

Optional은 특별한 문법이나 JVM의 기능이 아닌 일반적인 Java 클래스이다.

OpenJDK의 Optional 클래스 내부 구조를 단순화하면 다음과 같다.

```java
public final class Optional<T> {

    private static final Optional<?> EMPTY =
            new Optional<>(null);

    private final T value;

    private Optional(T value) {
        this.value = value;
    }

    // 여러 메서드
}
```

- `final class` : Optional 클래스는 상속할 수 없다.
- `private final T value` : 내부에 값을 저장하기 위한 필드이다. 객체 생성 이후 다른 값을 할당할 수 없다.
- `private Optional(T value)` : 생성자가 private이기 때문에 외부에서 new 키워드를 통해 직접 객체를 생성할 수 없다.
- `EMPTY` : 값이 존재하지 않는 Optional 객체를 재사용하기 위한 정적 필드이다.

Optional은 내부적으로도 null을 사용한다. 내부의 `value` 필드가 특정 객체를 참조하고 있는지, null이 할당되어 있는지를 통해 값의 존재 여부를 판단한다.

![Optional의 내부 구조](images/optional_internal.png)

결국 Optional은 null 자체를 제거하는 클래스가 아니다.

기존에는 개발자가 직접 조건문을 통해 null을 검사했다면, Optional은 클래스 내부에서 null을 검사하고 값의 존재 여부에 따라 적절한 처리를 수행할 수 있는 메서드들을 제공한다.

또한 내부 필드인 `value`가 final로 선언되어 있기 때문에 Optional이 담고 있는 참조는 변경할 수 없다.

다만 Optional이 참조하는 객체 자체의 내부 상태까지 변경할 수 없는 것은 아니다.

---

## 4. Optional 객체 생성

Optional은 생성자가 private이므로 정적 팩토리 메서드를 통해 객체를 생성한다.

### 4.1 Optional.empty()

값이 존재하지 않는 Optional 객체를 반환한다.

```java
Optional<String> optional = Optional.empty();
```

OpenJDK에서는 값이 없는 Optional 객체를 매번 새롭게 생성하지 않고, static 필드에 빈 Optional 객체를 하나 생성해 두고 이를 반환하여 재사용한다.

```java
private static final Optional<?> EMPTY =
        new Optional<>(null);

public static <T> Optional<T> empty() {
    @SuppressWarnings("unchecked")
    Optional<T> t = (Optional<T>) EMPTY;
    return t;
}
```

![빈 Optional 객체의 재사용](images/optional_empty.png)

내부에 실제 값이 존재하지 않기 때문에 서로 다른 제네릭 타입에 대해서도 동일한 빈 Optional 객체를 사용할 수 있다.

단, Java API 명세에서 빈 Optional 객체가 항상 동일한 객체임을 보장하는 것은 아니므로 `==`를 이용하여 빈 Optional인지 검사해서는 안 된다.

### 4.2 Optional.of()

null이 아닌 값을 담은 Optional 객체를 생성한다.

```java
Optional<String> optional = Optional.of("Kim");
```

인자로 null을 전달하면 NPE가 발생한다.

```java
Optional<String> optional = Optional.of(null);
// NullPointerException
```

값이 반드시 존재한다고 가정하는 경우에 사용하며, null이 전달되었을 때 즉시 오류를 발견할 수 있다.

### 4.3 Optional.ofNullable()

값이 null일 가능성이 있는 경우에 사용한다.

```java
Optional<String> optional =
        Optional.ofNullable(name);
```

전달받은 값이 null이 아니라면 해당 값을 담은 Optional을 반환하고, null이라면 빈 Optional을 반환한다.

내부 동작을 단순화하면 다음과 같다.

```java
public static <T> Optional<T> ofNullable(T value) {
    return value == null
            ? Optional.empty()
            : Optional.of(value);
}
```

### Optional 객체 생성 메서드 비교

| 메서드 | 인자 | 동작 |
|---|---|---|
| `Optional.empty()` | 없음 | 빈 `Optional`을 반환한다. |
| `Optional.of(value)` | `null`이 아닌 값 | 값을 담은 `Optional`을 반환한다. `null`을 전달하면 `NullPointerException`이 발생한다. |
| `Optional.ofNullable(value)` | `null`일 수 있는 값 | 값이 있으면 그 값을 담은 `Optional`을, `null`이면 빈 `Optional`을 반환한다. |

---

## 5. Optional의 다양한 메서드

Optional은 내부 값의 존재 여부에 따라 특정 동작을 수행하거나, 값을 변환하고 추출할 수 있는 다양한 메서드를 제공한다.

### 5.1 값의 존재 여부를 확인하고 동작을 수행하는 메서드

**isPresent()**

Optional 내부에 값이 존재하는지 확인한다.

```java
Optional<String> optional = Optional.of("Kim");

optional.isPresent(); // true
```

내부적으로는 다음과 같이 value가 null인지 검사한다.

```java
public boolean isPresent() {
    return value != null;
}
```

**isEmpty()**

isPresent()와 반대로 내부에 값이 존재하지 않는 경우 true를 반환한다. (Java 11부터 지원)

```java
Optional<String> optional = Optional.empty();

optional.isEmpty(); // true
```

**ifPresent()**

내부에 값이 존재하는 경우에만 전달받은 동작을 수행한다.

```java
optional.ifPresent(name -> System.out.println(name));
```

`Consumer` 함수형 인터페이스를 인자로 전달받으며, 내부 동작을 단순화하면 다음과 같다.

```java
public void ifPresent(Consumer<T> action) {
    if (value != null) {
        action.accept(value);
    }
}
```

개발자가 직접 null 검사와 그 이후의 동작을 작성하는 것이 아니라, 값이 존재할 때 수행할 동작을 Optional에 전달하는 방식이다.

반환 타입은 void이므로 값을 변환하여 반환하는 것이 아니라 특정 동작을 수행하는 용도로 사용한다.

**ifPresentOrElse()**

값이 존재할 때 수행할 동작과 존재하지 않을 때 수행할 동작을 각각 전달한다. (Java 9부터 지원)

```java
optional.ifPresentOrElse(
    name -> System.out.println(name),
    () -> System.out.println("값이 존재하지 않습니다.")
);
```

첫 번째 인자는 `Consumer`, 두 번째 인자는 `Runnable` 함수형 인터페이스이다.

| 메서드 | 역할 | 반환 타입 |
|---|---|---|
| `isPresent()` | 값의 존재 여부 확인 | boolean |
| `isEmpty()` | 값이 없는지 확인 | boolean |
| `ifPresent()` | 값이 존재할 때 동작 수행 | void |
| `ifPresentOrElse()` | 값의 존재 여부에 따라 동작 수행 | void |

### 5.2 내부 값을 추출하는 메서드

Optional 내부에 존재하는 값을 꺼내는 것을 언래핑(Unwrapping)이라고 한다.

**get()**

Optional 내부의 값을 반환한다.

```java
Optional<String> optional = Optional.of("Kim");

String name = optional.get();
```

값이 존재하지 않는 경우 NoSuchElementException이 발생한다.

따라서 값의 존재 여부를 확인하지 않고 get()을 사용하는 것은 권장되지 않는다.

**orElse()**

값이 존재하면 내부 값을 반환하고, 값이 존재하지 않으면 인자로 전달받은 기본값을 반환한다.

```java
String name = optional.orElse("Unknown");
```

내부 동작은 다음과 같다.

```java
public T orElse(T other) {
    return value != null ? value : other;
}
```

**orElseGet()**

orElse()와 마찬가지로 값이 존재하지 않는 경우 기본값을 반환한다.

다만 기본값 자체를 인자로 전달하는 것이 아니라, 기본값을 생성하는 동작을 전달한다.

```java
String name = optional.orElseGet(() -> "Unknown");
```

`Supplier` 함수형 인터페이스를 전달받는다.

```java
public T orElseGet(Supplier<T> supplier) {
    return value != null ? value : supplier.get();
}
```

**orElse()와 orElseGet()의 차이**

두 메서드의 가장 큰 차이는 기본값을 생성하는 동작이 실행되는 시점이다.

```java
public String createDefault() {
    System.out.println("기본값 생성");
    return "Unknown";
}
```

```java
Optional<String> optional = Optional.of("Kim");

// orElse()
String name1 = optional.orElse(createDefault());

// orElseGet()
String name2 = optional.orElseGet(() -> createDefault());
```

두 코드 모두 최종적으로 `"Kim"`을 반환한다.

하지만 orElse()에서는 createDefault()가 실행되고, orElseGet()에서는 실행되지 않는다.

![orElse와 orElseGet의 실행 시점 비교](images/or_else_comparison.png)

Java에서는 메서드를 호출하기 전에 인자로 전달되는 표현식을 먼저 평가한다.

따라서 orElse()는 Optional 내부에 값이 존재하는지와 관계없이 기본값을 생성하는 메서드가 실행된다.

반면 orElseGet()은 기본값을 생성하는 동작 자체를 전달하기 때문에 Optional 내부에 값이 존재하지 않는 경우에만 해당 동작이 실행된다.

단순한 상수나 이미 생성된 값을 기본값으로 사용하는 경우에는 orElse()를 사용하고, 객체 생성, DB 조회, 외부 API 호출 등의 추가적인 동작이 필요한 경우에는 orElseGet()을 사용하는 것이 적절하다.

**orElseThrow()**

값이 존재하면 내부 값을 반환하고, 값이 존재하지 않으면 예외를 발생시킨다.

```java
User user = findUser(id)
        .orElseThrow(() -> new UserNotFoundException(id));
```

`Supplier` 함수형 인터페이스를 이용하여 예외 객체를 생성하는 동작을 전달한다.

Java 10부터는 인자가 없는 orElseThrow()도 사용할 수 있으며, 값이 존재하지 않는 경우 NoSuchElementException이 발생한다.

여기서 반환 타입 `T`는 `Optional<T>`의 제네릭 타입, 즉 Optional이 담고 있는 값의 타입을 의미한다. 아래 메서드들은 Optional 객체를 반환하는 것이 아니라 내부 값을 직접 반환한다. 예를 들어 `Optional<String>`에서는 `String`, `Optional<User>`에서는 `User`가 반환 타입이 된다.

| 메서드 | 값이 존재하지 않는 경우 | 반환 타입 (Optional 내부 값의 타입) |
|---|---|---|
| `get()` | NoSuchElementException 발생 | `T` (예: `String`) |
| `orElse()` | 전달받은 기본값 반환 | `T` (예: `String`) |
| `orElseGet()` | 기본값 생성 동작 수행 후 반환 | `T` (예: `String`) |
| `orElseThrow()` | 예외 발생 | `T` (예: `String`) |

참고로 Java 9부터 추가된 `or()` 메서드는 값이 존재하지 않는 경우 대체 Optional 객체를 반환한다.

```java
Optional<User> user = findFromCache(id)
        .or(() -> findFromDatabase(id));
```

orElseGet()과 달리 Optional을 반환하기 때문에 이후에도 Optional의 메서드들을 연결하여 사용할 수 있다.

### 5.3 map()과 flatMap()

map()과 flatMap()은 Optional 내부에 값이 존재하는 경우에만 전달받은 변환 동작을 수행하는 메서드이다.

두 메서드 모두 `Function` 함수형 인터페이스를 전달받으며, Optional 객체를 반환하기 때문에 여러 변환 동작을 메서드 체이닝을 통해 연결할 수 있다.

#### map()

Optional 내부의 값을 다른 값으로 변환하고, 변환된 값을 담은 Optional을 반환한다.

```java
Optional<String> optional = Optional.of("Hello");

Optional<Integer> length =
        optional.map(String::length);
```

![map의 값 변환 과정](images/optional_map.png)

map()의 내부 동작을 단순화하면 다음과 같다.

```java
public <U> Optional<U> map(Function<T, U> mapper) {
    if (value == null) {
        return Optional.empty();
    }

    return Optional.ofNullable(mapper.apply(value));
}
```

내부에 값이 존재하지 않는 경우에는 전달받은 Function의 동작을 수행하지 않고 빈 Optional을 반환한다.

또한 내부에 값이 존재하더라도 변환된 결과가 null이라면 빈 Optional을 반환한다.

따라서 map()을 연속적으로 사용하여 여러 객체에 접근하는 과정에서 각각의 객체에 대해 직접 null 검사를 수행하지 않아도 된다.

앞서 살펴보았던 보험의 이름을 가져오는 메서드를 다음과 같이 변경할 수 있다.

```java
public String getInsuranceName(Person person) {
    return Optional.ofNullable(person)
            .map(Person::getCar)
            .map(Car::getInsurance)
            .map(Insurance::getName)
            .orElse("Unknown");
}
```

![map의 연속적인 동작 과정](images/optional_map_chain.png)

중간 과정에서 하나의 객체라도 존재하지 않는다면 빈 Optional이 반환되고, 이후 map()에 전달된 변환 동작들도 수행되지 않는다.

최종적으로 orElse()를 통해 값이 존재하지 않는 경우의 처리를 수행할 수 있다.

#### flatMap()

map()을 사용하는 경우, 전달하는 변환 함수의 반환 타입이 이미 Optional이라면 Optional이 중첩되는 문제가 발생한다.

예를 들어 Person 클래스의 getCar()가 Optional을 반환한다고 가정하자.

```java
class Person {
    private Car car;

    public Optional<Car> getCar() {
        return Optional.ofNullable(car);
    }
}
```

이러한 상황에서 map()을 사용하면 다음과 같은 결과가 발생한다.

```java
Optional<Person> person = Optional.of(p);

Optional<Optional<Car>> car =
        person.map(Person::getCar);
```

getCar()에서 이미 Optional을 반환했지만, map()에서 해당 반환값을 다시 Optional로 감싸기 때문이다.

이를 해결하기 위해 flatMap()을 사용한다.

```java
Optional<Car> car =
        person.flatMap(Person::getCar);
```

![map과 flatMap의 반환 구조 비교](images/map_flatmap_comparison.png)

flatMap()의 내부 동작을 단순화하면 다음과 같다.

```java
public <U> Optional<U> flatMap(
        Function<T, Optional<U>> mapper) {

    if (value == null) {
        return Optional.empty();
    }

    return Objects.requireNonNull(mapper.apply(value));
}
```

map()과 달리 변환 함수가 이미 Optional 객체를 반환하기 때문에 다시 Optional로 감싸지 않고 그대로 반환한다.

단, flatMap()에 전달한 변환 함수는 반드시 Optional 객체를 반환해야 하며, null을 반환하면 NPE가 발생한다.

#### map()과 flatMap() 비교

```java
// map()
return Optional.ofNullable(mapper.apply(value));

// flatMap()
return Objects.requireNonNull(mapper.apply(value));
```

| 구분 | map() | flatMap() |
|---|---|---|
| 전달받는 함수 | Function | Function |
| 함수의 반환 타입 | `U` | `Optional<U>` |
| 메서드의 반환 타입 | `Optional<U>` | `Optional<U>` |
| 내부 값이 없는 경우 | 빈 Optional 반환 | 빈 Optional 반환 |
| 함수의 결과가 null인 경우 | 빈 Optional 반환 | NPE 발생 |

결국 두 메서드는 **전달하려는 변환 함수의 반환 타입에 따라 구분하여 사용하면 된다.**

Person의 getCar()와 Car의 getInsurance()가 Optional을 반환하고, Insurance의 getName()은 String을 반환한다고 가정하면 다음과 같이 작성할 수 있다.

```java
String name = Optional.ofNullable(person)
        .flatMap(Person::getCar)
        .flatMap(Car::getInsurance)
        .map(Insurance::getName)
        .orElse("Unknown");
```

### 5.4 filter()

filter()는 Optional 내부의 값이 존재하면서 특정 조건을 만족하는 경우에만 해당 값을 유지하는 메서드이다.

```java
Optional<Integer> number = Optional.of(20);

Optional<Integer> result =
        number.filter(n -> n > 10);
```

`Predicate` 함수형 인터페이스를 전달받아 내부 값이 조건을 만족하는지 검사한다.

내부 동작을 단순화하면 다음과 같다.

```java
public Optional<T> filter(Predicate<T> predicate) {
    if (value == null) {
        return Optional.empty();
    }

    return predicate.test(value)
            ? this
            : Optional.empty();
}
```

내부 값이 존재하지 않거나 조건을 만족하지 않는 경우에는 빈 Optional을 반환한다.

![filter의 조건 검사 과정](images/optional_filter.png)

조건을 만족하는 경우 OpenJDK 구현에서는 기존 Optional 객체를 그대로 반환하며, 내부 값을 변경하지 않는다.

---

## 6. Optional과 Stream

Optional과 Stream은 서로 다른 클래스이지만 map(), flatMap(), filter() 등 유사한 역할을 수행하는 메서드들을 제공한다.

| 구분 | Optional | Stream |
|---|---|---|
| 처리 대상 | 0개 또는 1개의 값 | 0개 이상의 요소 |
| map() | 내부 값 변환 | 각 요소 변환 |
| flatMap() | Optional 중첩 방지 | Stream 평탄화 |
| filter() | 조건에 따라 값 유지 | 조건에 따라 요소 유지 |
| 실행 시점 | 메서드 호출 시 수행 | 중간 연산은 지연 실행 |

### 6.1 Stream에서의 Optional

Stream의 일부 최종 연산은 Optional을 반환한다.

```java
Optional<Integer> max = numbers.stream()
        .max(Integer::compareTo);
```

Stream에 요소가 하나도 존재하지 않는다면 최댓값 역시 존재하지 않기 때문이다.

대표적으로 findFirst(), findAny(), max(), min(), 초기값이 없는 reduce() 등이 Optional을 반환한다.

### 6.2 Optional을 Stream으로 변환

Java 9부터 Optional의 stream() 메서드를 이용하여 Optional을 Stream으로 변환할 수 있다.

```java
Stream<String> stream = optional.stream();
```

값이 존재하면 하나의 요소를 가진 Stream을 반환하고, 값이 존재하지 않으면 빈 Stream을 반환한다.

이를 이용하면 여러 Optional 객체에서 실제로 존재하는 값들만 추출할 수 있다.

```java
List<Optional<String>> names = List.of(
    Optional.of("Kim"),
    Optional.empty(),
    Optional.of("Lee")
);

List<String> result = names.stream()
        .flatMap(Optional::stream)
        .collect(Collectors.toList());

// [Kim, Lee]
```

---

## 7. Optional을 지원하지 않는 기존 Java API

Optional은 Java 8에서 도입되었기 때문에 기존 Java API 중에는 값이 존재하지 않는 경우 null을 반환하거나 예외를 발생시키는 메서드들이 존재한다.

이러한 메서드들도 Optional을 이용하여 처리할 수 있다.

### 7.1 null을 반환하는 API

대표적으로 Map의 get() 메서드는 해당 키에 대한 매핑이 존재하지 않는 경우 null을 반환한다.

```java
String value = map.get("name");
```

ofNullable()을 통해 반환값을 Optional로 감쌀 수 있다.

```java
Optional<String> value =
        Optional.ofNullable(map.get("name"));
```

### 7.2 예외를 발생시키는 API

Integer.parseInt()는 문자열을 정수로 변환할 수 없는 경우 NumberFormatException을 발생시킨다.

```java
Integer.parseInt("abc");
// NumberFormatException
```

문자열을 정수로 변환할 수 없는 상황을 정상적인 로직에서 발생할 수 있는 상황으로 처리하고 싶다면, 기존 메서드를 감싸는 새로운 메서드를 구현하여 예외 대신 빈 Optional을 반환하도록 만들 수 있다.

```java
public static Optional<Integer> stringToInt(String value) {
    try {
        return Optional.of(Integer.parseInt(value));
    } catch (NumberFormatException e) {
        return Optional.empty();
    }
}
```

다만 모든 예외를 빈 Optional로 처리하는 것은 적절하지 않다.

DB 조회 결과가 존재하지 않는 것과 DB 연결에 실패한 것은 서로 다른 상황이므로, 실제로 발생한 오류를 무조건 값의 부재로 처리해서는 안 된다.

---

## 8. Optional 종합 예시

설정 파일에서 timeout 값을 읽어 정수로 변환하는 메서드를 작성한다고 가정하자.

설정값이 존재하지 않거나 정수로 변환할 수 없는 경우, 또는 양수가 아닌 경우 기본값인 30을 반환한다.

```java
public int getTimeout(Properties properties) {
    return Optional.ofNullable(
                properties.getProperty("timeout")
           )
           .flatMap(MyUtils::stringToInt)
           .filter(value -> value > 0)
           .orElse(30);
}
```

위에서 구현했던 stringToInt() 메서드와 Optional의 여러 메서드를 함께 사용하였다.

각 단계의 동작은 다음과 같다.

1. **ofNullable():** 설정값을 가져와 Optional로 감싼다. 설정값이 존재하지 않는다면 빈 Optional을 반환한다.
2. **flatMap():** 문자열을 정수로 변환한다. stringToInt()가 Optional을 반환하기 때문에 flatMap()을 사용한다.
3. **filter():** 변환된 정수가 양수인 경우에만 값을 유지한다.
4. **orElse():** 최종적으로 값이 존재한다면 해당 값을 반환하고, 존재하지 않는다면 기본값인 30을 반환한다.

![Optional 종합 예시 실행 과정](images/optional_timeout.png)

어느 단계에서든 값이 존재하지 않게 되면 최종적으로 기본값을 반환한다.

| 설정값 | 처리 결과 | 최종 반환값 |
|---|---|---:|
| `"60"` | 모든 조건 만족 | 60 |
| `"abc"` | 정수 변환 실패 | 30 |
| `"-10"` | filter 조건 불만족 | 30 |
| `"0"` | filter 조건 불만족 | 30 |
| null | 설정값이 존재하지 않음 | 30 |

Optional을 이용하면 각 단계에서 값이 존재하는지 직접 검사하는 대신, 값이 존재할 때 수행할 동작들을 정의하고 연결할 수 있다.

중간 과정에서 값이 존재하지 않게 되면 이후의 변환 및 조건 검사 동작은 실행되지 않으며, 마지막에 값이 존재하지 않는 상황에 대한 처리를 수행할 수 있다.

---

## 9. Spring에서의 Optional 사용

Spring Data JPA에서는 조회 결과가 존재하지 않을 수 있다는 사실을 표현하기 위해 Optional을 사용한다.

대표적으로 Repository의 findById() 메서드는 Optional을 반환한다.

```java
Optional<User> user = userRepository.findById(id);
```

직접 정의한 조회 메서드에서도 Optional을 반환 타입으로 사용할 수 있다.

```java
public interface UserRepository
        extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);
}
```

### 9.1 조회 결과가 존재하지 않는 경우의 처리

Service 계층에서 해당 객체가 반드시 필요한 경우 orElseThrow()를 이용하여 예외를 발생시킬 수 있다.

```java
public User findUser(Long id) {
    return userRepository.findById(id)
            .orElseThrow(
                () -> new UserNotFoundException(id)
            );
}
```

![Spring에서 Optional 조회 결과 처리](images/spring_optional.png)

Repository는 조회한 결과가 존재하는지 여부를 Optional을 통해 전달하고, Service에서는 조회 결과가 존재하지 않는 것이 비즈니스 로직상 허용되는 상황인지 판단하여 적절한 처리를 수행할 수 있다.

### 9.2 조회한 Entity를 DTO로 변환

map()을 이용하여 조회 결과를 DTO로 변환할 수도 있다.

```java
public UserResponse findUser(Long id) {
    return userRepository.findById(id)
            .map(UserResponse::from)
            .orElseThrow(
                () -> new UserNotFoundException(id)
            );
}
```

사용자가 존재하는 경우에만 DTO로 변환하는 동작이 수행되며, 존재하지 않는 경우에는 예외를 발생시킨다.

---

## 10. Optional의 올바른 사용 방법

Optional은 모든 null을 제거하기 위해 사용하는 클래스가 아니다. 값이 존재하지 않을 가능성을 표현하고 그에 따른 처리를 수행하기 위해 사용하는 클래스이므로 적절한 상황에 사용하는 것이 중요하다.

### 10.1 주로 메서드의 반환 타입으로 사용한다

```java
public Optional<User> findUser(Long id) {
    // ...
}
```

Optional의 대표적인 사용 목적은 메서드를 사용하는 개발자에게 반환할 값이 존재하지 않을 수도 있다는 사실을 전달하는 것이다.

따라서 정상적인 로직을 수행하는 과정에서 반환할 값이 존재하지 않을 수 있는 메서드의 반환 타입으로 사용하는 것이 적절하다.

반드시 값이 존재해야 하는 경우라면 굳이 Optional로 감쌀 필요는 없다.

### 10.2 Optional 변수 자체에 null을 할당하지 않는다

```java
// 잘못된 사용
Optional<String> optional = null;
```

```java
// 올바른 사용
Optional<String> optional = Optional.empty();
```

Optional은 내부 값이 존재하는 경우와 존재하지 않는 경우를 표현하기 위한 클래스이다.

Optional 타입의 변수 자체에 null을 할당하면 Optional 객체가 존재하는지 검사하는 과정이 다시 필요해지므로 Optional을 사용하는 의미가 사라진다.

### 10.3 클래스의 필드로 사용하는 것은 일반적으로 피한다

```java
class User {
    private Optional<String> nickname;
}
```

클래스의 필드에 Optional을 사용하여 값의 부재 가능성을 표현할 수도 있지만, 일반적으로는 권장되지 않는다.

Optional을 클래스의 필드로 사용할 때는 다음과 같은 제약이 있다.

- **Java 직렬화:** Optional은 `Serializable` 인터페이스를 구현하지 않는다. 따라서 직렬화 가능한 클래스의 일반적인 필드로 Optional을 사용하면, 기본 Java 객체 직렬화 과정에서 `NotSerializableException`이 발생할 수 있다.
- **JPA 필드 매핑:** Optional은 JPA에서 표준 기본 매핑 타입으로 지원하는 타입이 아니다. 따라서 Entity의 영속 필드에 `Optional<String>` 등을 사용하면 일반적인 `String` 필드처럼 DB 컬럼에 바로 매핑할 수 없으며, 별도의 변환이나 매핑 처리가 필요할 수 있다.

이러한 제약이 없는 일반 클래스에서는 Optional을 필드로 사용하는 것 자체가 잘못된 것은 아니다.

따라서 내부 필드는 일반적인 참조형 변수로 관리하고, 필요한 경우 Getter에서 Optional을 반환하는 방법을 사용할 수 있다.

```java
class User {
    private String nickname;

    public Optional<String> getNickname() {
        return Optional.ofNullable(nickname);
    }
}
```

### 10.4 메서드의 매개변수로 사용하는 것도 신중하게 결정한다

```java
public void updateUser(Optional<String> nickname) {
    // ...
}
```

Optional을 매개변수로 사용하면 호출하는 쪽에서 전달하려는 값을 Optional로 감싸야 하는 번거로움이 발생할 수 있다.

```java
updateUser(Optional.of("Kim"));
updateUser(Optional.empty());
```

메서드 오버로딩이나 일반적인 매개변수를 사용하는 것이 더 자연스러운지 고려해야 한다.

다만 Optional을 매개변수로 사용하는 것이 문법적으로 잘못된 것은 아니며, 값의 존재 여부 자체를 명확하게 전달해야 하는 상황에서는 사용할 수도 있다.

### 10.5 일반적으로 컬렉션을 Optional로 감싸는 것은 불필요하다

```java
public Optional<List<User>> findUsers() {
    // ...
}
```

컬렉션은 이미 빈 컬렉션을 통해 요소가 존재하지 않는 상황을 표현할 수 있다.

따라서 단순히 조회 결과가 하나도 존재하지 않는 상황을 표현하기 위해 컬렉션을 Optional로 감쌀 필요는 없다.

```java
public List<User> findUsers() {
    return Collections.emptyList();
}
```

다만 빈 컬렉션과 컬렉션 자체가 제공되지 않은 상황을 구분해야 한다면 Optional을 사용할 수도 있다.

### 10.6 Optional은 NPE를 방지하는 만능 API가 아니다

```java
optional.map(user -> user.getAddress().getCity());
```

Optional 내부의 User 객체가 존재하더라도 getAddress()가 null을 반환한다면 람다 표현식 내부에서 NPE가 발생한다.

이 경우 각각의 변환 동작을 분리할 수 있다.

```java
optional.map(User::getAddress)
        .map(Address::getCity);
```

Optional은 내부 값의 존재 여부를 확인하여 전달받은 동작을 수행할지 결정하는 클래스이지, 전달받은 동작에서 발생하는 예외까지 자동으로 처리하는 클래스는 아니다.

### 10.7 단순한 null 검사를 무조건 Optional로 변경한다고 좋은 것은 아니다

```java
if (name != null) {
    System.out.println(name);
}
```

```java
Optional.ofNullable(name)
        .ifPresent(System.out::println);
```

두 코드 모두 동일한 동작을 수행하며, 단순한 null 검사에서는 기존의 조건문을 사용하는 것이 더 직관적일 수도 있다.

Optional을 사용하는 목적은 단순히 null이나 조건문을 제거하는 것이 아니다.

**값이 존재하지 않을 가능성을 명시적으로 표현하고, 값의 존재 여부에 따른 처리를 명확하게 작성하기 위해 사용하는 것이다.**


