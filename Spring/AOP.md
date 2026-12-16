# AOP(Aspect-Oriented Programming)와 Spring AOP

## 1. AOP란?

AOP는 관점 지향 프로그래밍(Aspect-Oriented Programming)의 약자로, 여러 객체나 모듈에서 공통적으로 수행하는 부가 기능을 핵심 기능과 분리하고, 필요한 곳에 해당 부가 기능을 적용할 수 있도록 하는 프로그래밍 방식이다.

애플리케이션을 개발하다 보면 각 객체가 담당하는 핵심 기능 이외에도 여러 객체에서 공통적으로 수행해야 하는 기능들이 존재한다.

예를 들어 회원 관리, 주문 관리, 결제 관리 기능이 존재하는 애플리케이션에서 각 기능을 수행할 때 실행 시간 측정, 로깅, 트랜잭션 관리 등의 작업을 공통적으로 수행해야 할 수 있다.

<a href="./images/01_cross_cutting.png"><img src="./images/01_cross_cutting.png" alt="여러 모듈의 핵심 기능에 걸쳐 공통적으로 필요한 부가 기능" width="460"></a>

이때 애플리케이션에서 실제로 제공하고자 하는 기능을 **핵심 관심사(Core Concern)**, 여러 핵심 기능에 걸쳐 공통적으로 적용되는 기능을 **횡단 관심사(Cross-Cutting Concern)**라고 한다.

| 구분 | 설명 | 예시 |
|---|---|---|
| 핵심 관심사 | 해당 객체나 모듈이 수행하고자 하는 주된 기능 | 회원 가입, 주문 생성, 결제 |
| 횡단 관심사 | 여러 객체나 모듈에서 공통적으로 필요한 기능 | 로깅, 보안, 트랜잭션 관리, 실행 시간 측정 |

AOP는 이러한 횡단 관심사를 핵심 관심사로부터 분리하고, 분리된 기능을 필요한 곳에 적용할 수 있도록 하는 방식이다.

### 1.1 AOP를 사용하는 이유

회원 가입과 주문 생성 기능에서 공통적으로 실행 시간을 측정해야 하는 상황을 생각해 보자.

```java
public class UserService {

    public void register() {

        long start = System.nanoTime();

        // 회원 가입 로직

        long end = System.nanoTime();
        System.out.println(end - start);
    }
}
```

```java
public class OrderService {

    public void order() {

        long start = System.nanoTime();

        // 주문 생성 로직

        long end = System.nanoTime();
        System.out.println(end - start);
    }
}
```

위 코드에서는 각 메서드가 수행해야 하는 핵심 기능 이외에 실행 시간을 측정하는 코드가 함께 작성되어 있다.

실행 시간을 측정해야 하는 메서드가 많아질수록 동일한 코드가 반복적으로 작성되며, 실행 시간을 측정하는 방식이 변경된다면 해당 코드가 작성된 메서드들을 모두 수정해야 한다.

또한 회원 가입이나 주문 생성이라는 핵심 기능과 직접적인 관련이 없는 코드가 함께 존재하기 때문에 핵심 기능에 대한 코드의 가독성도 떨어질 수 있다.

### 1.2 공통 기능을 별도의 메서드로 분리하는 것과 AOP의 차이

단순히 중복된 코드를 제거하는 것이 목적이라면 공통 기능을 별도의 클래스나 메서드로 분리하여 사용할 수도 있다.

```java
public void register() {

    long start = TimeUtil.start();

    // 회원 가입 로직

    TimeUtil.end(start);
}
```

하지만 이러한 경우에도 핵심 기능을 수행하는 메서드에서 부가 기능을 직접 호출해야 한다.

실행 시간을 측정하는 구체적인 로직은 분리되었지만, 회원 가입 메서드는 여전히 실행 시간 측정이라는 부가 기능에 대해 알고 있어야 한다.

AOP를 사용하면 핵심 기능을 수행하는 코드에서 부가 기능을 직접 호출하지 않아도 된다.

```java
public void register() {
    // 회원 가입 로직
}
```

별도로 실행 시간을 측정하는 기능을 정의하고, 해당 기능을 어떤 클래스의 어떤 메서드에 적용할 것인지 설정할 수 있다.

<a href="./images/02_util_vs_aop.png"><img src="./images/02_util_vs_aop.png" alt="일반적인 공통 기능 분리와 AOP의 차이" width="580"></a>

이를 통해 핵심 기능을 담당하는 객체는 자신이 수행해야 하는 핵심 기능에만 집중할 수 있으며, 공통적으로 사용되는 부가 기능은 별도로 관리할 수 있다.

**AOP의 핵심은 단순히 공통 코드를 분리하는 것이 아니라, 핵심 기능에서 부가 기능을 직접 호출하지 않아도 해당 기능이 적용될 수 있도록 하는 것이다.**

---

## 2. Spring AOP란?

AOP는 특정한 기술이나 라이브러리를 의미하는 것이 아니라, 핵심 기능과 횡단 관심사를 분리하여 개발하기 위한 프로그래밍 방식이다.

Spring AOP는 이러한 AOP를 Spring 환경에서 사용할 수 있도록 Spring Framework가 제공하는 기능이다.

Spring AOP는 핵심 기능을 수행하는 객체의 코드를 직접 수정하지 않고도 부가 기능을 적용할 수 있도록 **프록시 패턴(Proxy Pattern)**을 이용한다.

- AOP: 핵심 기능과 부가 기능을 분리하여 개발하는 프로그래밍 방식
- Spring AOP: 프록시 패턴을 기반으로 AOP를 사용할 수 있도록 Spring이 구현한 기능

AOP를 구현하는 방법이 반드시 프록시 패턴인 것은 아니다. AspectJ처럼 바이트코드를 조작하여 부가 기능을 적용하는 방식도 존재한다.

이 문서에서는 Spring에서 일반적으로 사용하는 프록시 기반 AOP에 대해 알아본다.

### 2.1 Spring AOP와 프록시 패턴

프록시 패턴은 클라이언트가 실제 객체를 직접 참조하지 않고, 실제 객체를 대신하는 프록시 객체를 통해 해당 객체의 기능을 사용할 수 있도록 하는 디자인 패턴이다.

[프록시 패턴 개념 및 구조](https://refactoring.guru/ko/design-patterns/proxy)

Spring AOP의 동작을 이해하기 위해 Spring에서 제공하는 `@Transactional`을 예시로 사용한다.

```java
@Service
public class AccountService {

    @Transactional
    public void transfer() {
        // 계좌 이체 로직
    }
}
```

`@Transactional`이 붙은 메서드가 프록시를 통해 호출되면 트랜잭션 관리 기능이 적용된다.

하지만 실제 `transfer()` 메서드에는 트랜잭션을 시작하거나 커밋, 롤백하는 코드가 존재하지 않는다.

이러한 기능을 수행할 수 있는 이유는 Spring이 `AccountService`에 대한 프록시 객체를 생성하고, 해당 프록시 객체를 통해 실제 `AccountService`의 기능을 호출하도록 하기 때문이다.

```java
@RestController
public class AccountController {

    private final AccountService accountService;

    public AccountController(AccountService accountService) {
        this.accountService = accountService;
    }

    public void transfer() {
        accountService.transfer();
    }
}
```

Spring은 `AccountController`에 의존성을 주입할 때 원본 `AccountService` 객체 대신 프록시 객체를 주입한다.

따라서 `AccountController`에서 `transfer()`를 호출하면 실제 객체의 메서드가 바로 실행되는 것이 아니라 프록시 객체를 거쳐 실행된다.

<a href="./images/03_proxy_transaction.png"><img src="./images/03_proxy_transaction.png" alt="프록시를 통해 핵심 기능의 실행 전후에 부가 기능을 적용하는 구조" width="560"></a>

클라이언트인 `AccountController`는 자신이 프록시 객체를 사용하고 있다는 사실을 알 필요가 없다. 기존과 동일한 방식으로 메서드를 호출하면 된다.

### 2.2 Spring은 프록시 클래스를 어떻게 생성하는가?

일반적으로 프록시 패턴을 직접 구현한다면 실제 객체와 프록시 객체에 대한 클래스를 각각 작성해야 한다.

하지만 Spring에서는 개발자가 각 Service 클래스에 대한 프록시 클래스를 직접 작성하지 않아도 된다.

Spring AOP는 실행 중에 프록시 클래스를 동적으로 생성하는 기능을 제공하며, 프록시 클래스를 생성하는 방식에는 인터페이스 기반 방식과 클래스 기반 방식이 존재한다.

#### 인터페이스 기반 프록시(JDK Dynamic Proxy)

원본 객체가 구현하는 인터페이스를 프록시 클래스도 구현하도록 생성하는 방식이다.

<a href="./images/04_jdk_proxy.png"><img src="./images/04_jdk_proxy.png" alt="JDK Dynamic Proxy의 인터페이스 구현 관계" width="440"></a>

원본 객체와 프록시 객체가 동일한 인터페이스를 구현하기 때문에 클라이언트는 해당 인터페이스 타입으로 원본 객체와 프록시 객체를 모두 참조할 수 있다.

```java
ServiceInterface service = proxy;
```

#### 클래스 기반 프록시(CGLIB)

원본 객체의 클래스를 상속하는 하위 클래스를 프록시 클래스로 생성하는 방식이다.

<a href="./images/05_cglib_proxy.png"><img src="./images/05_cglib_proxy.png" alt="CGLIB 프록시의 상속 관계" width="420"></a>

CGLIB 방식으로 `AccountService`에 대한 프록시를 생성한다고 가정하면 다음과 같은 구조로 이해할 수 있다.

```java
class AccountServiceProxy extends AccountService {

    private AccountService target;

    @Override
    public void transfer() {
        // 부가 기능 수행
        target.transfer();
        // 부가 기능 수행
    }
}
```

원본 객체와 프록시 객체는 서로 다른 객체이며, 프록시 객체는 원본 객체에 접근할 수 있는 참조를 가지고 있다.

프록시 클래스가 `AccountService`를 상속하기 때문에 `AccountService` 타입의 참조 변수에 프록시 객체를 대입할 수 있다.

```java
AccountService accountService = proxy;
```

따라서 별도의 인터페이스가 존재하지 않아도 프록시 객체를 생성할 수 있다.

| 구분 | JDK Dynamic Proxy | CGLIB |
|---|---|---|
| 생성 방식 | 인터페이스 구현 | 원본 클래스 상속 |
| 분류 | 인터페이스 기반 프록시 | 클래스 기반 프록시 |
| 인터페이스 필요 여부 | 필요 | 불필요 |
| 참조 타입 | 인터페이스 타입 | 원본 클래스 타입으로도 가능 |

Spring AOP는 두 가지 프록시 생성 방식을 모두 지원한다. Spring Boot의 일반적인 AOP 자동 설정에서는 기본적으로 클래스 기반 프록시인 CGLIB 방식을 사용한다.

```properties
spring.aop.proxy-target-class=true
```

이후 프록시 구조를 설명하는 코드에서는 CGLIB 방식을 예시로 사용한다.

위 코드는 실제로 생성되는 프록시 클래스의 소스 코드가 아니라, 상속 관계와 참조 관계를 이해하기 위해 단순화한 코드이다.

---

## 3. Spring AOP의 내부 구조

앞에서는 Spring이 프록시 객체를 생성하고, 프록시 객체를 통해 핵심 기능의 실행 전후에 부가 기능을 수행한다는 것을 알아보았다.

그렇다면 실제로 생성된 프록시 객체는 어떻게 부가 기능을 수행하고 원본 객체의 메서드를 호출할까?

이를 이해하기 위해 Spring AOP를 구성하는 객체들과 각각의 역할을 알아본다.

### 3.1 프록시 객체에 부가 기능을 직접 구현하지 않는 이유

앞서 사용한 `AccountService`의 프록시 클래스를 다음과 같이 구현할 수도 있다.

```java
class AccountServiceProxy extends AccountService {

    private AccountService target;
    private PlatformTransactionManager transactionManager;

    @Override
    public void transfer() {

        // 트랜잭션 시작

        target.transfer();

        // 트랜잭션 커밋 또는 롤백
    }
}
```

이와 같이 프록시 객체에서 직접 트랜잭션 관리 기능을 구현하더라도 프록시 패턴을 이용하여 부가 기능을 적용한다는 목적은 달성할 수 있다.

하지만 Spring AOP는 트랜잭션 관리 기능만을 위해 프록시 객체를 생성하는 것이 아니다.

트랜잭션 관리뿐만 아니라 캐싱, 로깅, 보안 등 다양한 부가 기능을 적용할 수 있어야 하며, 개발자가 직접 정의한 부가 기능도 적용할 수 있어야 한다.

프록시를 생성하는 코드에서 각각의 부가 기능을 직접 구현한다면 새로운 부가 기능이 추가될 때마다 프록시 생성 로직도 변경해야 한다.

따라서 Spring은 **부가 기능을 수행하는 코드를 별도의 객체로 분리하고, 프록시의 메서드 호출 처리 과정에서 해당 객체의 기능을 실행하도록 구현하였다.**

### 3.2 Interceptor

Interceptor는 메서드 호출을 가로채어 실제 메서드가 실행되기 전후에 부가 기능을 수행하거나, 실제 메서드의 실행 여부를 제어할 수 있는 객체이다.

Spring은 트랜잭션 관리, 캐싱 등의 기능을 수행하기 위한 Interceptor를 미리 구현해 놓았다.

| 구현 클래스 | 수행하는 기능 |
|---|---|
| `TransactionInterceptor` | 메서드 실행에 대한 트랜잭션 관리 |
| `CacheInterceptor` | 캐시 조회, 저장 및 제거 등의 관리 |

이러한 Interceptor를 이용하면 프록시 객체 자체에 구체적인 트랜잭션 관리 코드나 캐싱 코드를 구현할 필요가 없어진다.

### 3.3 MethodInterceptor 인터페이스

Spring AOP는 다양한 부가 기능을 수행하는 Interceptor들을 동일한 방식으로 실행할 수 있도록 `MethodInterceptor`라는 공통 인터페이스를 이용한다.

```java
public interface MethodInterceptor extends Interceptor {

    Object invoke(MethodInvocation invocation) throws Throwable;
}
```

`TransactionInterceptor`와 `CacheInterceptor`는 이 인터페이스를 구현하고 있다.

<a href="./images/06_interceptor_interface.png"><img src="./images/06_interceptor_interface.png" alt="MethodInterceptor 인터페이스와 구현 클래스" width="540"></a>

`MethodInterceptor`라는 인터페이스를 이용하면 어떤 종류의 부가 기능을 수행하는 Interceptor인지 알 필요 없이 `invoke()` 메서드를 호출할 수 있다.

```java
MethodInterceptor interceptor;

// 어떤 구현 객체이든 동일하게 호출
interceptor.invoke(invocation);
```

새로운 부가 기능을 구현한 Interceptor가 추가되더라도 동일한 인터페이스를 따르기 때문에 Interceptor를 실행하는 코드를 변경할 필요가 없다.

이는 인터페이스를 통한 추상화와 의존성 분리의 개념과도 연결된다.

### 3.4 MethodInvocation과 Interceptor Chain

Spring AOP에서는 하나의 메서드에 여러 부가 기능을 적용할 수도 있다.

```java
@Service
public class UserService {

    @Transactional
    @CacheEvict("users")
    public void deleteUser(Long id) {
        // 사용자 삭제 로직
    }
}
```

위 메서드에는 트랜잭션 관리 기능과 캐시 제거 기능을 모두 적용해야 한다.

따라서 두 부가 기능을 수행하는 Interceptor들을 순서대로 실행하고, 최종적으로 원본 객체의 `deleteUser()` 메서드도 실행할 수 있어야 한다.

Spring AOP에서는 이러한 작업을 `MethodInvocation`이라는 인터페이스를 구현한 객체를 이용하여 수행한다.

**MethodInvocation은 현재 메서드 호출에 필요한 정보를 가지고 있으며, 해당 메서드에 적용할 Interceptor들과 원본 메서드의 실행을 관리하는 객체이다.**

Spring에서는 대표적으로 `ReflectiveMethodInvocation`이라는 구현 클래스를 사용한다.

#### MethodInvocation이 가지고 있어야 하는 정보

현재 호출에 필요한 Interceptor들과 원본 메서드를 실행하기 위해서는 다음과 같은 정보가 필요하다.

| 정보 | 필요한 이유 |
|---|---|
| target | 원본 객체를 호출하기 위해 |
| method | 원본 객체의 어떤 메서드를 호출할지 알기 위해 |
| arguments | 원본 메서드에 전달할 인자를 알기 위해 |
| interceptors | 실행할 Interceptor들을 알기 위해 |
| currentIndex | 다음에 실행할 Interceptor의 위치를 알기 위해 |

이때 현재 메서드에 적용할 Interceptor들의 순서가 정해진 목록을 **인터셉터 체인(Interceptor Chain)**이라고 한다.

예를 들어 `deleteUser()`에 적용할 인터셉터 체인은 다음과 같다.

```text
interceptors
    [0] TransactionInterceptor
    [1] CacheInterceptor
```

인터셉터 체인은 각각의 Interceptor 객체가 서로의 참조를 가지고 연결되는 구조가 아니다.

목록에 Interceptor 객체들의 참조가 순서대로 저장되어 있으며, MethodInvocation 구현 객체가 이 목록을 이용하여 각각의 Interceptor를 실행한다.

### 3.5 프록시와 MethodInvocation의 관계

프록시 객체는 클라이언트로부터 메서드 호출을 받기 때문에 어떤 메서드가 호출되었고 어떤 인자가 전달되었는지 알 수 있다.

또한 원본 객체의 참조와 해당 메서드에 적용할 Interceptor들의 정보도 얻을 수 있다.

따라서 프록시에서는 이러한 정보들을 이용하여 MethodInvocation 구현 객체를 생성하고, `proceed()`를 호출하여 실행을 위임한다.

프록시 클래스의 구조를 단순화하면 다음과 같다.

```java
class UserServiceProxy extends UserService {

    private UserService target;
    private List<MethodInterceptor> interceptors;

    @Override
    public void deleteUser(Long id) {

        // 현재 호출된 메서드의 정보
        Method method =
            UserService.class.getMethod("deleteUser", Long.class);

        // 현재 호출에 필요한 정보를 전달하여 객체 생성
        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target,
                method,
                new Object[]{id},
                interceptors
            );

        // 인터셉터 및 원본 메서드 실행 시작
        invocation.proceed();
    }
}
```

여기서는 설명을 단순화하기 위해 `deleteUser()`에 적용할 Interceptor 목록이 이미 준비되어 있다고 가정한다.

실제로 어떤 메서드에 어떤 Interceptor를 적용할지 판단하는 과정은 이후에 설명한다.

또한 `SimpleMethodInvocation`은 실제 Spring의 `ReflectiveMethodInvocation`을 이해하기 위해 만든 학습용 클래스이다.

#### MethodInvocation의 내부 구현

```java
class SimpleMethodInvocation implements MethodInvocation {

    private Object target;
    private Method method;
    private Object[] arguments;

    private List<MethodInterceptor> interceptors;
    private int currentIndex = -1;

    public Object proceed() throws Throwable {

        // 더 이상 실행할 인터셉터가 없는 경우
        if (currentIndex == interceptors.size() - 1) {

            // 원본 객체의 메서드 실행
            return method.invoke(target, arguments);
        }

        // 다음 인터셉터 선택
        MethodInterceptor interceptor =
            interceptors.get(++currentIndex);

        // 선택한 인터셉터 실행
        return interceptor.invoke(this);
    }

    // 생성자 및 기타 메서드 생략
}
```

`proceed()`는 아직 실행할 Interceptor가 존재한다면 해당 Interceptor의 `invoke()`를 호출하고, 더 이상 실행할 Interceptor가 존재하지 않는다면 원본 객체의 메서드를 호출한다.

여기서 주목해야 할 부분은 다음 코드이다.

```java
return interceptor.invoke(this);
```

`this`는 현재 실행 중인 MethodInvocation 구현 객체 자신의 참조이다.

즉, **MethodInvocation 객체가 Interceptor를 직접 실행하고, 그 Interceptor에 자기 자신의 참조를 인자로 전달하는 구조이다.**

실제 Spring의 `ReflectiveMethodInvocation`도 이러한 방식으로 인터셉터 체인의 실행을 진행한다.

<a href="./images/07_invocation_structure.png"><img src="./images/07_invocation_structure.png" alt="MethodInvocation이 인터셉터와 원본 메서드의 실행을 담당하는 구조" width="560"></a>

### 3.6 Interceptor 내부의 동작

MethodInvocation에서 Interceptor의 `invoke()`를 호출하면 해당 Interceptor는 자신의 부가 기능을 수행한다.

그리고 인자로 전달받은 MethodInvocation 객체를 이용하여 현재 호출을 이어서 진행할 수 있다.

트랜잭션 Interceptor의 동작을 단순화하면 다음과 같다.

```java
class TransactionInterceptor implements MethodInterceptor {

    @Override
    public Object invoke(MethodInvocation invocation)
            throws Throwable {

        // 트랜잭션 시작

        Object result = invocation.proceed();

        // 트랜잭션 커밋

        return result;
    }
}
```

캐시 제거 기능을 수행하는 Interceptor도 동일한 구조로 구현할 수 있다.

```java
class CacheInterceptor implements MethodInterceptor {

    @Override
    public Object invoke(MethodInvocation invocation)
            throws Throwable {

        Object result = invocation.proceed();

        // 캐시 제거

        return result;
    }
}
```

위 코드는 정상적으로 실행이 종료되는 경우를 설명하기 위한 의사 코드이다. 실제 Spring의 트랜잭션 및 캐싱 구현과 예외 처리는 생략하였다.

각각의 Interceptor는 자신 다음에 어떤 Interceptor가 실행되어야 하는지 알 필요가 없다.

`invocation.proceed()`를 호출하면 MethodInvocation 객체가 다음에 실행할 Interceptor를 찾아 실행하기 때문이다.

따라서 TransactionInterceptor와 CacheInterceptor가 서로의 구체적인 클래스에 의존할 필요도 없다.

#### Interceptor와 MethodInvocation의 역할 구분

| 객체 | 역할 |
|---|---|
| Interceptor | 어떤 부가 기능을 수행할지, 언제 다음 실행을 진행할지 결정 |
| MethodInvocation | 다음에 어떤 Interceptor를 실행할지 판단하고 직접 실행. 남은 Interceptor가 없다면 원본 메서드 실행 |

**Interceptor는 실행을 이어갈 시점과 여부를 제어하고, MethodInvocation은 실제로 다음에 실행할 대상을 선택하여 호출한다.**

### 3.7 인터셉터 체인의 전체 실행 과정

다음과 같이 Controller에서 메서드를 호출한다고 가정한다.

```java
userService.deleteUser(10L);
```

프록시 객체에서는 현재 호출에 필요한 정보들을 이용하여 MethodInvocation 구현 객체를 생성한다.

```java
MethodInvocation invocation =
    new SimpleMethodInvocation(
        target,
        method,
        new Object[]{10L},
        interceptors
    );

invocation.proceed();
```

이때 생성된 객체의 인터셉터 목록과 인덱스는 다음과 같다.

```text
interceptors = [TransactionInterceptor, CacheInterceptor]
currentIndex = -1
```

이후 실제 실행 과정을 순서대로 살펴보자.

<a href="./images/08_chain_execution.png"><img src="./images/08_chain_execution.png" alt="인터셉터 체인의 실행 순서와 currentIndex 변화" width="760"></a>

> 트랜잭션 Interceptor가 먼저 실행되도록 구성했다고 가정한 예시이다. 실제 실행 순서는 설정에 따라 달라진다.

전체 메서드 호출 순서를 코드의 호출 관계로 표현하면 다음과 같다.

```text
UserServiceProxy.deleteUser(10L)
 │
 └─ invocation.proceed()
     │
     └─ TransactionInterceptor.invoke(invocation)
         │
         ├─ 트랜잭션 시작
         │
         ├─ invocation.proceed()
         │   │
         │   └─ CacheInterceptor.invoke(invocation)
         │       │
         │       ├─ invocation.proceed()
         │       │   └─ 원본 deleteUser(10L) 실행
         │       │
         │       └─ 캐시 제거
         │
         └─ 트랜잭션 커밋
```

여기서 `proceed()`를 호출할 때마다 새로운 MethodInvocation 객체가 생성되는 것이 아니다.

동일한 MethodInvocation 객체를 이용하며, 해당 객체의 `currentIndex`를 증가시키면서 다음에 실행할 Interceptor를 선택한다.

원본 메서드의 실행이 종료되면 Java의 일반적인 메서드 호출 및 반환 과정에 의해 각각의 Interceptor에서 `proceed()` 이후의 코드가 실행된다.

#### Interceptor는 실제 메서드의 실행 여부도 제어할 수 있다

예를 들어 캐싱 기능에서는 캐시에 이미 데이터가 존재한다면 실제 객체의 메서드를 실행할 필요가 없다.

```java
public Object invoke(MethodInvocation invocation)
        throws Throwable {

    if (/* 캐시에 데이터가 존재한다면 */) {
        return cachedData;
    }

    Object result = invocation.proceed();

    // 결과를 캐시에 저장

    return result;
}
```

`proceed()`를 호출하지 않으면 이후의 Interceptor 및 원본 메서드가 실행되지 않고 결과를 바로 반환할 수 있다.

즉, Interceptor는 단순히 실제 메서드의 실행 전후에 부가 기능을 수행하는 것뿐만 아니라 메서드 호출 자체를 제어할 수도 있다.

### 3.8 invoke()와 proceed() 메서드 구분

앞에서 동일한 이름을 가진 두 종류의 `invoke()` 메서드가 사용되었다.

| 코드 | 메서드가 정의된 곳 | 역할 |
|---|---|---|
| `interceptor.invoke(invocation)` | MethodInterceptor | Interceptor의 부가 기능 실행 |
| `invocation.proceed()` | MethodInvocation | 다음 Interceptor 또는 원본 메서드 실행 |
| `method.invoke(target, arguments)` | Java Reflection의 Method | 원본 객체의 실제 메서드 실행 |

`MethodInterceptor`의 `invoke()`와 Java Reflection의 `Method.invoke()`는 이름만 동일할 뿐 서로 다른 메서드이다.

예를 들어 다음 코드는 리플렉션을 이용하여 메서드를 호출하는 코드이다.

```java
Method method =
    UserService.class.getMethod("deleteUser", Long.class);

method.invoke(target, 10L);
```

개념적으로 다음 코드와 동일한 메서드를 실행한다.

```java
target.deleteUser(10L);
```

Reflection을 이용하면 호출할 메서드를 코드에 직접 지정하지 않고도 메서드 정보를 나타내는 `Method` 객체를 이용하여 호출할 수 있다.

따라서 MethodInvocation은 특정 클래스나 메서드에 의존하지 않고 다양한 객체의 메서드를 실행할 수 있다.

### 3.9 지금까지의 구조 정리

<a href="./images/09_invocation_summary.png"><img src="./images/09_invocation_summary.png" alt="프록시, MethodInvocation, Interceptor, 원본 객체 사이의 호출 관계" width="480"></a>

| 구성 요소 | 담당하는 역할 |
|---|---|
| Proxy | 메서드 호출을 받아 실행에 필요한 정보를 준비하고 전체 호출 시작 |
| MethodInvocation | Interceptor 목록과 호출 정보를 관리하고 Interceptor 및 원본 메서드를 직접 실행 |
| Interceptor | 부가 기능을 수행하고 다음 실행을 진행할 시점과 여부를 결정 |
| Target | 실제 핵심 기능 수행 |

지금까지는 현재 호출에 적용할 Interceptor 목록이 이미 존재한다고 가정하였다.

하지만 실제로는 어떤 Bean에 프록시를 생성해야 하는지, 어떤 메서드에 어떤 Interceptor를 적용해야 하는지도 판단해야 한다.

이를 위해 Spring AOP에서는 Advisor라는 객체를 이용한다.

---

## 4. Advisor, Pointcut, Advice

지금까지는 프록시 객체에서 어떻게 MethodInvocation을 이용하여 Interceptor와 실제 객체의 메서드를 실행하는지 알아보았다.

하지만 아직 해결되지 않은 문제가 존재한다.

- Spring은 어떤 Bean에 대해 프록시를 생성해야 하는지 어떻게 판단하는가?
- 하나의 프록시 객체에서 메서드마다 서로 다른 Interceptor를 어떻게 적용하는가?

이러한 문제를 해결하기 위해 Spring AOP에서는 Advisor라는 객체를 이용한다.

### 4.1 Advisor

Advisor는 **어떤 클래스와 메서드에 어떤 부가 기능을 적용할 것인지에 대한 정보를 관리하는 객체**이다.

Spring AOP에서 일반적인 메서드 단위의 부가 기능을 적용할 때는 `PointcutAdvisor`라는 인터페이스를 이용한다.

이러한 Advisor는 크게 Pointcut과 Advice로 구성된다.

<a href="./images/10_advisor_structure.png"><img src="./images/10_advisor_structure.png" alt="Advisor의 Pointcut과 Advice 구성" width="540"></a>

실제 인터페이스의 주요 부분은 다음과 같다.

```java
public interface Advisor {

    Advice getAdvice();
}
```

```java
public interface PointcutAdvisor extends Advisor {

    Pointcut getPointcut();
}
```

`Advisor` 인터페이스는 부가 기능인 Advice를 제공하며, `PointcutAdvisor`는 여기에 적용 조건인 Pointcut을 제공하는 기능까지 포함한다.

이 문서에서는 일반적인 `PointcutAdvisor`를 기준으로 Advisor의 동작을 설명한다.

### 4.2 Pointcut

Pointcut은 부가 기능을 적용할 클래스와 메서드를 판별하기 위한 조건이다.

여기서 중요한 것은 Pointcut이 특정 메서드들의 이름이나 프록시를 생성할 Bean의 목록을 미리 저장하고 있는 객체가 아니라는 것이다.

**클래스와 메서드의 정보를 전달받으면 해당 클래스와 메서드가 적용 대상에 해당하는지 판단할 수 있는 로직을 가지고 있는 객체이다.**

실제 Spring의 Pointcut 인터페이스는 다음과 같다.

```java
public interface Pointcut {

    ClassFilter getClassFilter();

    MethodMatcher getMethodMatcher();
}
```

`ClassFilter`는 클래스가 적용 대상에 해당하는지 판단하고, `MethodMatcher`는 메서드가 적용 대상에 해당하는지 판단한다.

`MethodMatcher` 인터페이스의 주요 메서드는 다음과 같다.

```java
boolean matches(Method method, Class<?> targetClass);
```

예를 들어 트랜잭션 관리 기능을 적용하기 위한 판단 로직을 단순하게 구현한다면 다음과 같이 작성할 수 있다.

```java
public boolean matches(Method method, Class<?> targetClass) {

    return method.isAnnotationPresent(Transactional.class);
}
```

전달받은 메서드에 `@Transactional`이 존재한다면 `true`, 존재하지 않는다면 `false`를 반환한다.

실제 Spring에서는 `TransactionAttributeSourcePointcut`이 트랜잭션 설정 정보의 존재 여부를 판단하며, 이를 확인하기 위해 `TransactionAttributeSource`를 이용한다. 메서드뿐만 아니라 클래스에 선언된 `@Transactional` 등의 정보도 고려한다.

즉, 위 코드는 적용 조건을 판별하는 원리를 이해하기 위해 단순화한 것이다.

Pointcut의 조건은 어노테이션에 한정되지 않는다.

특정 패키지에 속하는 클래스, 특정 이름을 가진 메서드, 특정 반환 타입을 가진 메서드 등 다양한 조건을 정의할 수 있다.

### 4.3 Advice와 Interceptor의 관계

앞에서 부가 기능을 수행하는 객체를 Interceptor라고 설명했는데, Advisor에서는 부가 기능을 Advice라고 표현한다.

두 개념은 별개의 기능이 아니라 서로 관련된 개념이다.

Advice는 AOP에서 수행할 부가 기능을 의미하며, Interceptor는 이러한 부가 기능을 구현하는 방식 중 하나이다.

실제로 Java 인터페이스의 상속 관계를 확인하면 다음과 같다.

```java
public interface Advice {
}
```

```java
public interface Interceptor extends Advice {
}
```

```java
public interface MethodInterceptor extends Interceptor {

    Object invoke(MethodInvocation invocation) throws Throwable;
}
```

<a href="./images/11_advice_hierarchy.png"><img src="./images/11_advice_hierarchy.png" alt="Advice, Interceptor, MethodInterceptor의 상속 관계" width="540"></a>

따라서 `TransactionInterceptor` 객체는 `Advice` 타입의 참조 변수에 대입할 수 있다.

```java
Advice advice = new TransactionInterceptor();
```

Advisor가 Advice 타입으로 부가 기능을 참조하기 때문에 `TransactionInterceptor`나 `CacheInterceptor`와 같은 객체를 연결할 수 있는 것이다.

Advice가 반드시 MethodInterceptor의 형태여야 하는 것은 아니다. 메서드 실행 전에 수행되는 Advice나 정상적으로 종료된 후 수행되는 Advice도 존재한다.

Spring은 이러한 Advice를 필요한 경우 MethodInterceptor 형태로 변환하여 인터셉터 체인에서 실행할 수 있도록 한다.

### 4.4 Advisor를 사용하는 이유

Spring AOP는 특정 어노테이션이나 특정 부가 기능만을 위해 만들어진 기능이 아니다.

만약 자동 프록시 생성기가 다음과 같은 방식으로 구현되어 있다고 가정해 보자.

```java
if (/* @Transactional이 존재하는가? */) {
    // 트랜잭션용 프록시 생성
}

if (/* @Cacheable이 존재하는가? */) {
    // 캐싱용 프록시 생성
}
```

이러한 구조에서는 새로운 부가 기능이 추가될 때마다 자동 프록시 생성기의 코드를 수정해야 한다.

하지만 Advisor를 이용하면 적용 대상을 판별하는 방법과 적용할 부가 기능을 자동 프록시 생성기의 외부에서 제공할 수 있다.

<a href="./images/12_advisor_auto_proxy.png"><img src="./images/12_advisor_auto_proxy.png" alt="트랜잭션 Advisor와 캐싱 Advisor를 이용하는 자동 프록시 생성기" width="560"></a>

자동 프록시 생성기는 트랜잭션이 무엇인지, 캐싱이 무엇인지, 어떤 어노테이션을 검사해야 하는지 알 필요가 없다.

등록된 Advisor의 Pointcut을 이용하여 적용 대상에 해당하는지 판단하고, 해당 Advisor를 이용할 수 있도록 프록시를 구성하면 된다.

새로운 부가 기능을 사용하고 싶다면 그에 맞는 Pointcut과 Advice를 가진 Advisor를 추가하면 된다.

**결국 Advisor는 Spring AOP가 특정 부가 기능에 의존하지 않고 범용적인 프록시 생성 및 관리 기능을 제공할 수 있도록 하는 구성 요소이다.**

### 4.5 Advisor가 사용되는 두 가지 시점

Advisor는 단순히 자동 프록시 생성기가 프록시 생성 대상을 판단하기 위해서만 사용하는 객체가 아니다.

자동 프록시 생성기는 현재 Bean에 적용할 수 있는 Advisor들을 찾아내고, 해당 Advisor들을 프록시에서 이용할 수 있도록 구성한다.

이후 생성된 프록시에서도 Advisor를 이용하여 현재 호출된 메서드에 어떤 Interceptor를 적용해야 하는지 판단한다.

| 사용 시점 | 사용 목적 |
|---|---|
| Bean 생성 시점 | 해당 Bean에 적용할 수 있는 Advisor를 찾고 프록시 생성 여부 판단 |
| 메서드 호출 처리 시점 | 프록시에 연결된 Advisor를 이용하여 현재 메서드에 적용할 Interceptor 판단 |

구체적인 동작 과정은 이후 프록시 생성 과정과 메서드 호출 처리 과정에서 설명한다.

---

## 5. Spring AOP의 프록시 생성 과정

Advisor에는 적용 대상을 판별하는 조건과 적용할 부가 기능이 존재한다는 것을 알아보았다.

그렇다면 Spring은 언제 Advisor를 이용하여 적용 대상을 판단하고 프록시 객체를 생성할까?

이를 이해하기 위해 Spring의 Bean 생성 과정을 먼저 알아볼 필요가 있다.

### 5.1 Spring Bean과 BeanDefinition

Spring Bean이란 Spring 컨테이너에 의해 생성 및 관리되는 객체이다.

Spring Bean은 기본적으로 싱글톤 스코프를 사용하기 때문에 일반적으로 하나의 Bean에 대해 하나의 인스턴스를 관리하고, 해당 객체가 필요한 곳에 동일한 객체의 참조를 전달한다.

하지만 Spring에서 Bean을 등록하고 관리하는 과정은 단순히 클래스의 객체를 생성하고 해당 객체의 참조를 저장하는 것으로 끝나지 않는다.

Spring은 먼저 Bean을 생성하기 위한 정보를 등록한다.

```java
@Service
public class UserService {
}
```

Spring은 컴포넌트 스캔 과정에서 `@Service` 등의 어노테이션이 붙은 클래스를 확인하고, 해당 클래스를 Bean으로 생성하고 관리하기 위한 정보를 등록한다.

이러한 정보를 `BeanDefinition`이라고 한다.

BeanDefinition에는 Bean의 클래스 정보, 스코프, 지연 초기화 여부 등 Bean을 생성하고 관리하기 위한 정보가 존재한다.

**BeanDefinition을 등록하는 것과 실제 Bean 객체를 생성하여 보관하는 것은 서로 다른 과정이다.**

<a href="./images/13_bean_definition.png"><img src="./images/13_bean_definition.png" alt="BeanDefinition 목록과 싱글톤 객체 저장소" width="560"></a>

따라서 아직 실제 객체가 생성되지 않은 상태에서도 Spring은 자신이 어떤 객체를 생성하고 관리해야 하는지 알고 있다.

### 5.2 Bean의 생성 과정과 의존성 주입

일반적인 Spring Bean의 생성 과정은 다음과 같이 이루어진다.

<a href="./images/14_bean_lifecycle.png"><img src="./images/14_bean_lifecycle.png" alt="일반적인 싱글톤 Bean의 생성 과정" width="560"></a>

위 그림은 순환 의존성이 없는 일반적인 싱글톤 Bean의 생성 과정이다. 생성자 주입은 객체 생성 단계에서 이루어진다.

#### 객체 생성과 의존성 주입

의존성 주입 방식에 따라 객체를 생성하는 시점과 의존성을 주입하는 시점이 달라질 수 있다.

예를 들어 필드 주입을 사용하는 경우를 생각해 보자.

```java
@Service
class UserService {

    @Autowired
    private UserRepository repository;
}
```

Spring의 동작을 단순화하면 다음과 같다.

```java
// UserService 객체 생성
UserService service = new UserService();

// Repository의 참조를 필드에 주입
// 실제로는 리플렉션 등을 이용
service.repository = repository;
```

먼저 객체를 생성한 후 의존성을 주입한다.

반면 생성자 주입을 사용하는 경우에는 다음과 같다.

```java
@Service
class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

위 객체를 생성하려면 생성자에 전달할 `UserRepository` 객체가 필요하다.

```java
UserService service = new UserService(repository);
```

즉, `UserService` 객체를 생성하기 위해서는 의존성을 먼저 확보해야 하며, 생성자를 호출하여 객체를 생성하는 과정에서 의존성 주입도 함께 이루어진다.

<a href="./images/15_injection_comparison.png"><img src="./images/15_injection_comparison.png" alt="필드 주입과 생성자 주입의 차이" width="580"></a>

#### Bean의 초기화란?

초기화(Initialization)는 객체를 생성하고 의존성을 주입한 후, 해당 객체를 실제로 사용하기 위해 필요한 추가적인 작업을 수행하는 과정이다.

예를 들어 애플리케이션에서 사용할 설정 파일을 미리 읽어 놓아야 하는 객체가 있다고 가정해 보자.

```java
@Component
class ConfigService {

    private Map<String, String> config;

    @PostConstruct
    public void init() {
        config = loadConfigFile();
    }

    public String getConfig(String key) {
        return config.get(key);
    }
}
```

Spring은 `ConfigService` 객체를 생성하고 필요한 의존성을 주입한 뒤, 초기화 과정에서 `@PostConstruct`가 붙은 `init()` 메서드를 호출한다.

따라서 다른 객체에서 일반적으로 `ConfigService`를 주입받아 사용할 때에는 설정 파일을 읽는 작업까지 완료된 상태이다.

Bean 초기화에 해당하는 작업에는 설정 정보 읽기, 내부 자료구조 준비, 필요한 설정값 검증 등이 있을 수 있다.

별도로 정의한 초기화 작업이 없다면 개발자가 작성한 추가 초기화 메서드가 실행되지 않을 수도 있다.

Spring은 `@PostConstruct`, `InitializingBean`, 사용자 정의 초기화 메서드 등의 방식을 지원한다.

#### Bean이 생성되기 전에 어떻게 의존성을 주입할 수 있을까?

Spring의 의존성 주입은 컨테이너에서 관리하는 Bean의 참조를 필요한 객체에 전달하는 방식이다.

그런데 Bean을 저장소에 보관하기 전에 의존성 주입을 수행한다면 아직 존재하지 않는 Bean을 어떻게 주입할 수 있을까?

이는 Spring이 모든 Bean의 객체를 먼저 생성하고, 모든 객체에 의존성을 주입한 후 일괄적으로 등록하는 방식으로 동작하는 것이 아니기 때문이다.

**각각의 Bean이 자신의 생성 과정을 개별적으로 거치며, 해당 Bean에 필요한 다른 Bean이 아직 생성되지 않았다면 그 Bean의 생성 과정부터 진행한다.**

예를 들어 다음과 같은 의존 관계가 존재한다고 가정해 보자.

<a href="./images/16_bean_dependencies.png"><img src="./images/16_bean_dependencies.png" alt="Controller → Service → Repository 의존 관계" width="480"></a>

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

```java
@RestController
public class UserController {

    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }
}
```

Spring이 `UserController`를 생성하려고 할 때 `UserService`가 필요하다.

이때 `UserService`가 이미 생성되어 있다면 해당 객체의 참조를 가져와 사용하면 된다.

하지만 아직 생성되지 않았다면 `UserService`를 먼저 생성해야 한다. 그리고 `UserService`를 생성하기 위해 `UserRepository`가 필요하다면 마찬가지로 `UserRepository`를 먼저 생성한다.

<a href="./images/17_dependency_creation.png"><img src="./images/17_dependency_creation.png" alt="아직 생성되지 않은 의존 대상 Bean부터 생성하는 과정" width="580"></a>

결과적으로 위와 같은 순서에서는 이미 생성 및 관리되고 있는 `UserRepository` Bean의 참조를 `UserService`에 주입하고, 이후 생성이 완료된 `UserService` Bean의 참조를 `UserController`에 주입하게 된다.

따라서 의존성을 주입하는 객체와 의존성을 주입받는 객체의 생성 상태는 서로 다를 수 있다.

### 5.3 BeanPostProcessor

Spring은 Bean의 생성 과정 중에 추가적인 작업을 수행할 수 있도록 `BeanPostProcessor`라는 인터페이스를 제공한다.

주요 메서드는 다음과 같다.

```java
public interface BeanPostProcessor {

    Object postProcessBeforeInitialization(
            Object bean, String beanName);

    Object postProcessAfterInitialization(
            Object bean, String beanName);
}
```

각 메서드는 Bean의 초기화 작업을 기준으로 이전과 이후에 호출되는 후처리 메서드이다.

여기서 주목할 점은 메서드가 Bean 객체의 참조를 인자로 전달받고, 다시 객체의 참조를 반환한다는 것이다.

전달받은 객체에 추가적인 설정을 수행하고 동일한 객체를 반환할 수도 있으며, 전달받은 객체를 대신할 다른 객체를 생성하고 반환할 수도 있다.

Spring AOP의 자동 프록시 생성기는 이러한 `BeanPostProcessor` 기능을 활용한다.

일반적인 경우 원본 객체의 생성과 의존성 주입, 초기화가 완료된 후 자동 프록시 생성기의 초기화 후처리 메서드가 호출된다.

그리고 해당 객체가 부가 기능의 적용 대상이라면 원본 객체에 대한 프록시를 생성하여 반환한다.

```java
public Object postProcessAfterInitialization(
        Object bean, String beanName) {

    if (/* 프록시 생성 대상이라면 */) {
        return createProxy(bean);
    }

    return bean;
}
```

위 코드는 동작을 이해하기 위해 단순화한 코드이다. 실제 Spring에서는 `AbstractAutoProxyCreator` 등의 클래스가 이러한 처리를 담당한다.

### 5.4 Advisor를 이용한 프록시 생성 대상 판단

Spring AOP의 자동 프록시 생성기는 Bean의 생성 과정에서 해당 Bean에 적용할 수 있는 Advisor가 존재하는지 확인한다.

이때 자동 프록시 생성기가 직접 `@Transactional`이나 `@Cacheable` 등의 어노테이션을 확인하는 것이 아니라, 등록된 Advisor들의 Pointcut을 이용하여 판단한다.

클래스와 메서드에 대한 정보는 Java 리플렉션(Reflection)을 활용하여 얻을 수 있다.

```java
Class<?> targetClass = bean.getClass();

Method[] methods = targetClass.getDeclaredMethods();
```

`Class` 객체를 이용하면 해당 클래스에 대한 정보를 확인할 수 있으며, `Method` 객체를 이용하면 메서드 이름, 반환 타입, 매개변수, 어노테이션 등의 정보를 확인할 수 있다.

자동 프록시 생성기는 이러한 정보를 Advisor의 Pointcut에 전달하여 부가 기능의 적용 대상인지 판단할 수 있다.

다음과 같은 Bean들이 존재한다고 가정해 보자.

```java
@Service
public class UserService {

    @Transactional
    public void saveUser(Long id) { }

    @Cacheable("users")
    public User findUser(Long id) { ... }

    @Transactional
    @CacheEvict("users")
    public void deleteUser(Long id) { }
}
```

```java
@Service
public class ProductService {

    public void findProduct() { }
}
```

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder() { }
}
```

그리고 Spring AOP에 트랜잭션 Advisor와 캐싱 Advisor가 등록되어 있다고 가정한다.

<a href="./images/18_proxy_selection.png"><img src="./images/18_proxy_selection.png" alt="각 Bean에 적용 가능한 Advisor 탐색 및 프록시 생성 여부 판단" width="580"></a>

자동 프록시 생성기의 판단 로직을 단순화하면 다음과 같다.

```java
List<Advisor> eligibleAdvisors = new ArrayList<>();

for (PointcutAdvisor advisor : advisors) {

    Pointcut pointcut = advisor.getPointcut();

    // 클래스가 적용 대상인지 확인
    if (!pointcut.getClassFilter().matches(targetClass)) {
        continue;
    }

    // 적용할 메서드가 존재하는지 확인
    for (Method method : methods) {

        if (pointcut.getMethodMatcher()
                    .matches(method, targetClass)) {

            eligibleAdvisors.add(advisor);
            break;
        }
    }
}
```

각 Advisor의 적용 조건을 만족하는 메서드가 하나라도 존재하면 해당 Bean에 적용 가능한 Advisor로 판단한다.

이때 `eligibleAdvisors`는 적용 가능한 Advisor들을 저장하기 위해 사용한 변수명이다.

```java
if (!eligibleAdvisors.isEmpty()) {
    return createProxy(bean, eligibleAdvisors);
}

return bean;
```

실제 Spring에서는 `AbstractAdvisorAutoProxyCreator` 등의 클래스가 적용 가능한 Advisor를 찾으며, 프록시 생성에 필요한 정보를 구성한다.

위 코드는 일반적인 PointcutAdvisor의 판단 방식을 표현한 의사 코드이다. 실제 Spring은 상속 관계, 인터페이스, 검사 제외 대상, Advisor의 실행 순서 등도 고려한다.

### 5.5 생성된 프록시 객체의 참조 관계

프록시 생성 대상으로 판단되면 Spring은 원본 객체와 해당 객체에 적용 가능한 Advisor들을 이용하여 프록시 객체를 생성한다.

개념적으로 프록시의 구조를 표현하면 다음과 같다.

```java
class UserServiceProxy extends UserService {

    private UserService target;

    private List<Advisor> advisors;
}
```

하지만 실제 Spring에서는 원본 객체와 Advisor 목록 등의 프록시 설정 정보를 `AdvisedSupport`라는 별도의 객체에서 관리한다.

따라서 개념적인 프록시 구조를 다음과 같이 수정할 수 있다.

```java
class UserServiceProxy extends UserService {

    private AdvisedSupport advised;
}
```

```java
class AdvisedSupport {

    private TargetSource targetSource;

    private List<Advisor> advisors;
}
```

`TargetSource`는 실제 메서드를 실행할 원본 객체를 얻기 위한 객체이다.

일반적인 싱글톤 Bean의 프록시에서는 동일한 원본 객체의 참조를 제공한다.

```java
Object target = advised.getTargetSource().getTarget();
```

그리고 `AdvisedSupport`의 `advisors` 필드에는 앞에서 자동 프록시 생성기가 선별한 Advisor들이 저장된다.

이 과정을 코드로 단순화하면 다음과 같다.

```java
// 자동 프록시 생성기에서 선별한 목록
List<Advisor> eligibleAdvisors = ...;

// 프록시의 설정 정보를 관리할 객체
AdvisedSupport advised = new AdvisedSupport();

advised.setTargetSource(targetSource);
advised.addAdvisors(eligibleAdvisors);
```

즉, `eligibleAdvisors`의 Advisor 참조들이 `AdvisedSupport`의 `advisors` 목록에 저장되는 것이다.

<a href="./images/19_eligible_advisors.png"><img src="./images/19_eligible_advisors.png" alt="eligibleAdvisors가 AdvisedSupport의 advisors에 전달되는 과정" width="560"></a>

| 변수명 | 의미 |
|---|---|
| `eligibleAdvisors` | 자동 프록시 생성기가 현재 Bean에 적용할 수 있다고 판단한 Advisor 목록 |
| `advisors` | 선별된 Advisor들을 프록시에서 사용하기 위해 AdvisedSupport가 관리하는 목록 |

실제로는 프록시의 메서드 호출을 담당하는 객체가 `AdvisedSupport`를 참조하도록 구성되어 있다.

이 중간 참조 관계는 이후 6장에서 설명하며, 지금은 프록시가 `AdvisedSupport`를 직접 참조한다고 단순화하여 이해한다.

#### Spring 컨테이너에 보관되는 객체

프록시가 생성되더라도 원본 객체가 사라지는 것은 아니다.

원본 객체와 프록시 객체는 서로 다른 객체이며, 프록시를 통해 원본 객체에 접근할 수 있는 참조 관계가 유지된다.

다만 Spring 컨테이너는 원본 객체 대신 프록시 객체를 최종적인 `userService` Bean으로 사용한다.

싱글톤 저장소에 객체의 참조를 보관하는 과정을 단순화하면 다음과 같다.

```java
// 프록시가 생성되지 않는 경우
singletonObjects.put("userService", target);

// 프록시가 생성되는 경우
singletonObjects.put("userService", proxy);
```

<a href="./images/20_singleton_proxy.png"><img src="./images/20_singleton_proxy.png" alt="싱글톤 저장소, 프록시, AdvisedSupport, 원본 객체의 참조 관계" width="580"></a>

따라서 다른 Bean에서 `UserService`의 참조가 필요하다면 생성된 프록시 객체의 참조가 주입된다.

원본 객체와 프록시 객체를 각각 독립적인 Bean으로 등록하는 것이 아니라, 하나의 Bean에 대해 외부에 제공할 객체를 프록시 객체로 변경한 것이다.

### 5.6 프록시 객체는 메서드마다 생성되는가?

프록시 객체는 일반적으로 메서드 단위가 아닌 **Bean 단위로 생성된다.**

```java
@Service
public class UserService {

    @Transactional
    public void saveUser(Long id) { }

    public User findUser(Long id) { ... }

    public void deleteUser(Long id) { }
}
```

위 클래스에서는 `saveUser()`에만 트랜잭션 관리 기능을 적용해야 하지만, 프록시는 `saveUser()`만을 위한 객체로 생성되는 것이 아니라 `UserService` Bean에 대해 생성된다.

다른 객체에는 `UserService`의 프록시 객체가 주입되기 때문에 프록시가 가로챌 수 있는 메서드라면 `findUser()`나 `deleteUser()`를 호출하는 경우에도 프록시를 거쳐 호출된다.

단, 해당 메서드에 적용할 부가 기능이 없다면 별도의 Interceptor를 실행하지 않고 실제 객체의 메서드를 호출한다.

**프록시 객체의 생성은 Bean 단위로 이루어지며, 부가 기능의 적용 여부는 메서드 단위로 판단한다.**

---

## 6. 프록시 객체의 메서드 호출 처리 과정

앞에서는 Spring이 Bean을 생성하는 과정에서 Advisor를 이용하여 프록시 생성 대상을 판단하고, 원본 객체와 Advisor의 정보를 이용할 수 있도록 프록시를 구성한다는 것을 알아보았다.

이제 생성된 프록시 객체가 실제로 메서드를 호출받았을 때 어떻게 동작하는지 알아본다.

### 6.1 프록시 클래스의 메서드 구현

다음과 같은 `UserService`가 존재한다고 가정해 보자.

```java
@Service
public class UserService {

    @Transactional
    public void saveUser(Long id) {
        // 사용자 저장
    }

    @Cacheable("users")
    public User findUser(Long id) {
        // 사용자 조회
    }

    @Transactional
    @CacheEvict("users")
    public void deleteUser(Long id) {
        // 사용자 삭제
    }

    public void printInfo() {
        // 정보 출력
    }
}
```

`UserService`에는 트랜잭션 관리 기능과 캐시 관리 기능을 적용해야 하므로 프록시의 `AdvisedSupport`에는 트랜잭션 Advisor와 캐싱 Advisor가 존재한다.

하지만 각각의 메서드에 적용해야 할 부가 기능은 서로 다르다.

| 메서드 | TransactionInterceptor | CacheInterceptor |
|---|:---:|:---:|
| saveUser() | O | X |
| findUser() | X | O |
| deleteUser() | O | O |
| printInfo() | X | X |

앞서 3장에서는 실행할 Interceptor 목록이 이미 준비되어 있다고 가정하였다.

```java
class UserServiceProxy extends UserService {

    private UserService target;

    private List<MethodInterceptor> interceptors;
}
```

하지만 실제로는 메서드에 따라 실행해야 할 Interceptor가 다르기 때문에 프록시에서 현재 호출된 메서드에 적용할 Interceptor 목록을 얻어야 한다.

따라서 기존 프록시의 구조를 앞에서 공부한 `AdvisedSupport`를 이용하는 구조로 수정한다.

```java
class UserServiceProxy extends UserService {

    private AdvisedSupport advised;

    @Override
    public void saveUser(Long id) {

        // 1. 원본 객체의 참조 가져오기
        Object target = advised.getTargetSource().getTarget();

        // 2. 현재 호출된 메서드의 정보 가져오기
        Method method =
            UserService.class.getMethod("saveUser", Long.class);

        // 3. 현재 메서드에 적용할 인터셉터 목록 가져오기
        List<MethodInterceptor> chain =
            advised.getInterceptors(method, target.getClass());

        // 4. 메서드 호출 정보와 인터셉터 목록을 전달
        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target,
                method,
                new Object[]{id},
                chain
            );

        // 5. MethodInvocation에 전체 실행 위임
        invocation.proceed();
    }
}
```

위 코드는 실제 Spring의 구현을 이해하기 위한 학습용 코드이다. 생성자와 예외 처리 등은 생략하였다.

여기서 프록시가 수행하는 작업은 다음과 같다.

<a href="./images/21_proxy_method_call.png"><img src="./images/21_proxy_method_call.png" alt="프록시의 메서드 호출 처리 과정" width="580"></a>

프록시의 메서드 내부에는 트랜잭션을 직접 시작하고 종료하거나 캐싱 기능을 직접 수행하는 코드가 존재하지 않는다.

또한 프록시가 Interceptor의 `invoke()`를 직접 호출하지도 않는다.

**프록시는 실행에 필요한 정보를 준비하고 MethodInvocation의 `proceed()`를 호출하여 전체 실행을 위임한다.**

### 6.2 AdvisedSupport에서 Interceptor 목록을 가져오는 과정

앞의 코드에서 다음 부분을 살펴보자.

```java
List<MethodInterceptor> chain =
    advised.getInterceptors(method, target.getClass());
```

`AdvisedSupport`에는 자동 프록시 생성기가 선별한 Advisor들이 저장되어 있다.

```java
private List<Advisor> advisors;
```

하지만 이 목록은 `UserService`라는 Bean 전체를 기준으로 선별한 Advisor 목록이다.

따라서 현재 호출된 `saveUser()` 메서드에 어떤 Advisor의 부가 기능을 적용해야 하는지 다시 판단할 필요가 있다.

이 작업을 수행하는 `AdvisedSupport`의 내부 코드를 단순화하면 다음과 같다.

```java
class AdvisedSupport {

    private TargetSource targetSource;
    private List<Advisor> advisors;

    public List<MethodInterceptor> getInterceptors(
            Method method, Class<?> targetClass) {

        List<MethodInterceptor> chain = new ArrayList<>();

        for (Advisor advisor : advisors) {

            PointcutAdvisor pa = (PointcutAdvisor) advisor;

            Pointcut pointcut = pa.getPointcut();

            // 클래스와 메서드가 적용 조건을 만족하는지 확인
            if (pointcut.getClassFilter().matches(targetClass)
                && pointcut.getMethodMatcher()
                           .matches(method, targetClass)) {

                // 조건을 만족하면 해당 Interceptor를 목록에 추가
                chain.add((MethodInterceptor) pa.getAdvice());
            }
        }

        return chain;
    }
}
```

`advisors`에 존재하는 Advisor들을 하나씩 확인하면서 현재 클래스와 메서드가 Pointcut의 적용 조건을 만족하는지 검사한다.

조건을 만족한다면 해당 Advisor가 참조하고 있는 Advice를 Interceptor 목록인 `chain`에 추가한다.

여기서는 모든 Advisor가 `PointcutAdvisor`이고 Advice가 `MethodInterceptor`라고 가정하였다.

<a href="./images/22_interceptor_selection.png"><img src="./images/22_interceptor_selection.png" alt="호출된 메서드에 따른 Interceptor 선택" width="680"></a>

이렇게 만들어진 목록이 바로 앞에서 공부한 인터셉터 체인이다.

**이 시점에서는 아직 Interceptor를 실행하지 않는다. 현재 메서드에 대해 실행해야 할 Interceptor들을 찾아서 목록을 구성하는 작업만 수행한다.**

실제 Spring에서는 위의 판단 로직을 `AdvisedSupport`에 직접 구현하지 않고 `DefaultAdvisorChainFactory`라는 별도의 클래스에 위임한다.

실제 메서드명은 `getInterceptorsAndDynamicInterceptionAdvice()`이며, 위 코드에서 생략한 Advice 변환과 동적 Pointcut 처리 등도 함께 수행한다.

### 6.3 자동 프록시 생성기와 AdvisedSupport의 판단 로직 비교

앞에서 자동 프록시 생성기의 판단 로직을 설명할 때에도 Advisor의 Pointcut을 사용하였다.

두 과정은 동일한 Pointcut을 이용하여 적용 조건을 검사한다는 점에서는 거의 동일하지만, 검사하는 대상의 범위와 목적이 다르다.

#### 자동 프록시 생성기

현재 Bean에 적용할 수 있는 Advisor들을 찾는다.

```java
List<Advisor> eligibleAdvisors = new ArrayList<>();

for (PointcutAdvisor advisor : advisors) {

    Pointcut pointcut = advisor.getPointcut();

    if (!pointcut.getClassFilter().matches(targetClass)) {
        continue;
    }

    for (Method method : methods) {

        if (pointcut.getMethodMatcher()
                    .matches(method, targetClass)) {

            eligibleAdvisors.add(advisor);
            break;
        }
    }
}
```

클래스의 메서드 중 하나라도 적용 조건을 만족하면 해당 Advisor를 `eligibleAdvisors`에 추가한다.

#### AdvisedSupport

현재 호출된 메서드에 적용할 Interceptor들을 찾는다.

```java
List<MethodInterceptor> chain = new ArrayList<>();

for (Advisor advisor : advisors) {

    PointcutAdvisor pa = (PointcutAdvisor) advisor;

    Pointcut pointcut = pa.getPointcut();

    if (pointcut.getClassFilter().matches(targetClass)
        && pointcut.getMethodMatcher()
                   .matches(method, targetClass)) {

        chain.add((MethodInterceptor) pa.getAdvice());
    }
}
```

이때 사용하는 `advisors`는 자동 프록시 생성기가 선별한 `eligibleAdvisors`의 Advisor들을 `AdvisedSupport`에 설정한 목록이다.

따라서 Spring에 존재하는 모든 후보 Advisor를 다시 검사하는 것이 아니라 현재 프록시에 연결된 Advisor들을 검사한다.

<a href="./images/23_advisor_chain_comparison.png"><img src="./images/23_advisor_chain_comparison.png" alt="Bean 단위의 Advisor 선별과 메서드 단위의 Interceptor 선별" width="580"></a>

| 구분 | 자동 프록시 생성기 | AdvisedSupport의 호출 처리 |
|---|---|---|
| 검사 시점 | Bean 생성 시 | 메서드 호출 처리 시 |
| 검사할 Advisor | 등록된 후보 Advisor들 | 해당 프록시에 연결된 Advisor들 |
| 검사할 메서드 | 대상 클래스의 메서드들 | 현재 호출된 메서드 |
| 선택하는 객체 | Advisor | Interceptor |
| 결과 목록 | `eligibleAdvisors` | `chain` |
| 목적 | 프록시 생성 및 구성 | 부가 기능 실행 준비 |

결국 동일한 Pointcut 판단 로직을 이용하여 첫 번째 단계에서는 Bean 단위로 Advisor를 선별하고, 두 번째 단계에서는 메서드 단위로 Interceptor를 선별하는 구조이다.

### 6.4 MethodInvocation을 이용한 실행

현재 메서드에 적용할 Interceptor 목록을 확보하였다면 프록시는 해당 목록과 현재 호출 정보를 이용하여 MethodInvocation 구현 객체를 생성한다.

```java
MethodInvocation invocation =
    new SimpleMethodInvocation(
        target,
        method,
        new Object[]{id},
        chain
    );

invocation.proceed();
```

이후에는 3장에서 공부한 방식과 동일하게 동작한다.

```java
public Object proceed() throws Throwable {

    if (currentIndex == interceptors.size() - 1) {
        return method.invoke(target, arguments);
    }

    MethodInterceptor interceptor =
        interceptors.get(++currentIndex);

    return interceptor.invoke(this);
}
```

`saveUser()`를 호출하였다면 TransactionInterceptor만 실행되며, `deleteUser()`를 호출하였다면 TransactionInterceptor와 CacheInterceptor가 실행된다.

즉, MethodInvocation의 `proceed()` 코드는 변경되지 않고 전달받은 인터셉터 목록에 따라 서로 다른 부가 기능을 실행할 수 있다.

### 6.5 프록시의 공통 호출 처리 로직

지금까지 `saveUser()` 메서드를 기준으로 프록시의 코드를 살펴보았다.

하지만 프록시에는 다른 메서드들도 존재한다.

앞에서 작성했던 프록시에 `deleteUser()` 메서드를 추가하면 다음과 같다.

```java
class UserServiceProxy extends UserService {

    private AdvisedSupport advised;

    @Override
    public void saveUser(Long id) {

        Method method =
            UserService.class.getMethod("saveUser", Long.class);

        Object target = advised.getTargetSource().getTarget();

        List<MethodInterceptor> chain =
            advised.getInterceptors(method, target.getClass());

        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target, method, new Object[]{id}, chain
            );

        invocation.proceed();
    }

    @Override
    public void deleteUser(Long id) {

        Method method =
            UserService.class.getMethod("deleteUser", Long.class);

        Object target = advised.getTargetSource().getTarget();

        List<MethodInterceptor> chain =
            advised.getInterceptors(method, target.getClass());

        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target, method, new Object[]{id}, chain
            );

        invocation.proceed();
    }
}
```

두 메서드를 비교해 보면 원본 객체의 참조를 가져오고, Interceptor 목록을 가져오고, MethodInvocation 객체를 생성하고 실행하는 코드가 반복되고 있다.

달라지는 것은 현재 호출된 메서드의 정보와 전달받은 인자뿐이다.

따라서 이러한 중복된 코드를 별도의 메서드로 분리할 수 있다.

```java
class UserServiceProxy extends UserService {

    private AdvisedSupport advised;

    @Override
    public void saveUser(Long id) {

        Method method =
            UserService.class.getMethod("saveUser", Long.class);

        handleCall(method, new Object[]{id});
    }

    @Override
    public void deleteUser(Long id) {

        Method method =
            UserService.class.getMethod("deleteUser", Long.class);

        handleCall(method, new Object[]{id});
    }

    // 공통 호출 처리 메서드
    private Object handleCall(Method method, Object[] args) {

        Object target = advised.getTargetSource().getTarget();

        List<MethodInterceptor> chain =
            advised.getInterceptors(method, target.getClass());

        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target, method, args, chain
            );

        return invocation.proceed();
    }
}
```

기존 코드에서 수행하던 공통적인 작업들을 `handleCall()`이라는 메서드로 옮긴 것이다.

<a href="./images/24_handle_call.png"><img src="./images/24_handle_call.png" alt="프록시 내부의 공통 호출 처리 메서드 handleCall" width="580"></a>

동일한 `handleCall()`을 호출하더라도 전달받은 `method`가 다르기 때문에 `advised.getInterceptors()`에서 반환하는 Interceptor 목록이 달라진다.

또한 MethodInvocation에 전달되는 메서드 정보가 다르기 때문에 최종적으로 실행하는 원본 메서드도 달라진다.

#### handleCall()에 전달하는 args의 의미

다음과 같이 메서드가 호출되었다고 가정한다.

```java
userService.saveUser(10L);
```

프록시의 `saveUser()`에서는 다음과 같이 메서드 정보와 인자를 전달한다.

```java
handleCall(method, new Object[]{id});
```

여기서 `args`는 최종적으로 원본 메서드를 호출할 때 전달해야 하는 인자들이다.

이러한 인자들은 MethodInvocation 구현 객체에 전달되어 저장되고, 최종적으로 원본 메서드를 실행하는 다음 코드에서 사용된다.

```java
return method.invoke(target, arguments);
```

결국 다음과 같은 메서드 호출이 이루어진다.

```java
target.saveUser(10L);
```

인자를 `Object[]` 형태로 전달하는 이유는 `handleCall()`이 특정 메서드만을 위한 메서드가 아니라, 매개변수의 개수와 타입이 서로 다른 여러 메서드의 호출을 공통적으로 처리해야 하기 때문이다.

```java
saveUser(10L);             // args = [10L]
updateUser(10L, "Kim");    // args = [10L, "Kim"]
findAll();                // args = []
```

`Method` 객체로 어떤 메서드를 호출할지 전달하고, `Object[]`로 해당 메서드에 어떤 인자를 전달할지 알려주는 구조이다.

여기서 말하는 공통 호출 처리 로직은 로깅이나 트랜잭션 등의 공통 부가 기능을 의미하는 것이 아니다.

**프록시가 메서드 호출을 받았을 때 수행해야 하는 일련의 처리 과정이 공통적이라는 의미이다.**

### 6.6 공통 호출 처리 로직을 별도의 객체로 분리

앞에서는 하나의 프록시 클래스에 존재하는 여러 메서드들의 공통 코드를 `handleCall()`이라는 메서드로 분리하였다.

하지만 `UserService` 외에도 `OrderService`, `AccountService` 등 프록시가 필요한 여러 클래스가 존재한다.

이러한 프록시들도 원본 객체와 메서드 정보를 확보하고, Interceptor 목록을 얻고, MethodInvocation 객체를 생성하여 실행하는 동일한 처리 과정을 수행해야 한다.

따라서 공통 호출 처리 메서드를 프록시 클래스마다 구현하는 것이 아니라 별도의 클래스로 분리하여 사용할 수 있다.

이를 설명하기 위해 `ProxyHandler`라는 학습용 클래스를 정의한다.

#### ProxyHandler 클래스

```java
class ProxyHandler {

    private AdvisedSupport advised;

    public ProxyHandler(AdvisedSupport advised) {
        this.advised = advised;
    }

    public Object handleCall(Method method, Object[] args) {

        Object target = advised.getTargetSource().getTarget();

        List<MethodInterceptor> chain =
            advised.getInterceptors(method, target.getClass());

        MethodInvocation invocation =
            new SimpleMethodInvocation(
                target, method, args, chain
            );

        return invocation.proceed();
    }
}
```

기존 프록시 클래스에 존재했던 `handleCall()` 메서드와 해당 메서드에서 사용하는 `advised` 필드를 `ProxyHandler` 클래스로 이동한 것이다.

이제 프록시 클래스에서는 `AdvisedSupport` 대신 공통 호출 처리를 담당하는 `ProxyHandler` 객체를 참조하도록 변경한다.

#### UserServiceProxy 클래스

```java
class UserServiceProxy extends UserService {

    private ProxyHandler handler;

    public UserServiceProxy(ProxyHandler handler) {
        this.handler = handler;
    }

    @Override
    public void saveUser(Long id) {

        Method method =
            UserService.class.getMethod("saveUser", Long.class);

        handler.handleCall(method, new Object[]{id});
    }

    @Override
    public void deleteUser(Long id) {

        Method method =
            UserService.class.getMethod("deleteUser", Long.class);

        handler.handleCall(method, new Object[]{id});
    }
}
```

객체들의 참조를 설정하는 과정까지 코드로 표현하면 다음과 같다.

```java
// 원본 객체와 Advisor 정보가 설정된 객체
AdvisedSupport advised = ...;

// 공통 호출 처리 객체 생성
ProxyHandler handler = new ProxyHandler(advised);

// 프록시 객체 생성
UserServiceProxy proxy = new UserServiceProxy(handler);
```

<a href="./images/25_handler_separation.png"><img src="./images/25_handler_separation.png" alt="공통 호출 처리 로직을 ProxyHandler로 분리하기 전과 후" width="560"></a>

기존에 프록시가 직접 가지고 있던 `AdvisedSupport`의 참조가 사라진 것이 아니라, 공통 호출 처리 로직을 담당하는 객체로 이동한 것이다.

이를 통해 여러 프록시 클래스에서 공통 호출 처리 기능을 동일한 방식으로 이용할 수 있다.

#### 실제 Spring에서의 호출 처리 객체

지금까지 사용한 `ProxyHandler`는 이해를 돕기 위해 만든 클래스이다.

실제 Spring의 CGLIB 프록시에서는 대표적으로 `CglibAopProxy`의 내부 클래스인 `DynamicAdvisedInterceptor`가 이러한 역할을 수행한다.

`DynamicAdvisedInterceptor`는 `AdvisedSupport`의 참조를 가지고 있으며, `intercept()` 메서드에서 호출 처리 작업을 수행한다.

| 학습용 코드 | 실제 Spring의 대표적인 구현 |
|---|---|
| `ProxyHandler` | `DynamicAdvisedInterceptor` |
| `handleCall()` | `intercept()` |
| `AdvisedSupport.getInterceptors()` | `getInterceptorsAndDynamicInterceptionAdvice()` |
| `SimpleMethodInvocation` | `ReflectiveMethodInvocation` |

실제 Spring에서는 프록시를 생성할 때 공통 호출 처리를 담당하는 DynamicAdvisedInterceptor 객체를 연결한다. 이후 프록시의 메서드가 호출되면 해당 객체의 intercept() 메서드에 호출된 메서드의 정보와 전달받은 인자 등을 넘겨주어 호출을 처리하도록 한다.

JDK Dynamic Proxy에서도 유사한 역할을 수행하는 호출 처리 객체를 이용한다.

이 문서에서는 CGLIB의 구체적인 바이트코드 생성 방식까지는 다루지 않는다.

### 6.7 인터셉터 체인의 캐싱

앞에서는 `AdvisedSupport`가 Advisor 목록을 이용하여 현재 호출된 메서드에 적용할 Interceptor 목록을 구성한다고 설명하였다.

그렇다면 다음과 같이 동일한 메서드가 여러 번 호출되는 경우를 생각해 보자.

```java
userService.deleteUser(10L);
userService.deleteUser(20L);
userService.deleteUser(30L);
```

세 번 모두 동일한 메서드에 대한 호출이며, 트랜잭션 관리 기능과 캐시 제거 기능을 적용해야 한다.

그런데 앞에서 작성한 코드에서는 호출할 때마다 다음과 같은 작업이 반복된다.

```java
for (Advisor advisor : advisors) {

    PointcutAdvisor pa = (PointcutAdvisor) advisor;

    Pointcut pointcut = pa.getPointcut();

    if (pointcut.getClassFilter().matches(targetClass)
        && pointcut.getMethodMatcher()
                   .matches(method, targetClass)) {

        chain.add((MethodInterceptor) pa.getAdvice());
    }
}
```

동일한 메서드에 대해 동일한 Advisor들의 적용 조건을 반복해서 확인하고, 같은 인터셉터 목록을 계속 구성하는 것이다.

따라서 Spring은 이러한 판단 작업을 반복하지 않도록 인터셉터 체인을 캐싱하여 재사용한다.

#### Advisor 목록과 인터셉터 체인 캐시의 차이

Advisor 목록과 인터셉터 체인 캐시는 서로 다른 정보를 가지고 있다.

<a href="./images/26_advisor_vs_cache.png"><img src="./images/26_advisor_vs_cache.png" alt="AdvisedSupport의 Advisor 목록과 메서드별 인터셉터 체인 캐시" width="580"></a>

Advisor 목록이 존재한다는 것은 해당 Bean에 어떤 부가 기능을 적용할 가능성이 있는지 알고 있다는 뜻이다.

인터셉터 체인 캐시가 존재한다는 것은 특정 메서드에 어떤 부가 기능을 적용해야 하는지에 대한 판단을 이미 마쳤다는 뜻이다.

#### 캐싱 기능을 추가한 AdvisedSupport

앞서 작성한 `AdvisedSupport`에 인터셉터 체인의 캐싱 기능을 추가하면 다음과 같은 구조가 된다.

```java
class AdvisedSupport {

    private TargetSource targetSource;
    private List<Advisor> advisors;

    // 메서드별 인터셉터 체인 보관
    private Map<Method, List<MethodInterceptor>> methodCache
        = new HashMap<>();

    public List<MethodInterceptor> getInterceptors(
            Method method, Class<?> targetClass) {

        // 1. 캐시에 저장된 인터셉터 체인 확인
        List<MethodInterceptor> chain =
            methodCache.get(method);

        // 2. 이미 판단한 메서드라면 기존 목록 반환
        if (chain != null) {
            return chain;
        }

        // 3. 저장된 목록이 없다면 인터셉터 체인 구성
        chain = new ArrayList<>();

        for (Advisor advisor : advisors) {

            PointcutAdvisor pa = (PointcutAdvisor) advisor;

            Pointcut pointcut = pa.getPointcut();

            if (pointcut.getClassFilter().matches(targetClass)
                && pointcut.getMethodMatcher()
                           .matches(method, targetClass)) {

                chain.add((MethodInterceptor) pa.getAdvice());
            }
        }

        // 4. 구성한 인터셉터 체인을 저장
        methodCache.put(method, chain);

        return chain;
    }
}
```

기존 코드에서 Advisor의 적용 조건을 확인하는 로직은 그대로 유지된다.

다만 해당 로직을 수행하기 전에 캐시에 이미 저장된 인터셉터 목록이 존재하는지 확인하고, 존재한다면 그 목록을 바로 반환한다.

실제 Spring의 `AdvisedSupport`도 인터셉터 체인 캐싱을 담당한다. 위 코드는 원리를 설명하기 위해 동시성 처리, 캐시 무효화 등 세부 구현을 생략한 것이다.

<a href="./images/27_chain_cache_flow.png"><img src="./images/27_chain_cache_flow.png" alt="인터셉터 체인 캐싱 과정: Cache Miss와 Cache Hit" width="620"></a>

빈 캐시에서 시작한다고 가정한 예시이다. 실제로는 프록시 구성 과정에서도 인터셉터 체인 정보가 조회될 수 있다.

여기서 캐싱하는 것은 실제 메서드의 실행 결과가 아니다.

`@Cacheable`을 이용한 데이터 캐싱과 달리, AOP에서 어떤 Interceptor를 실행해야 하는지에 대한 판단 결과를 캐싱하는 것이다.

#### MethodInvocation 객체도 재사용하는가?

```java
userService.deleteUser(10L);
userService.deleteUser(20L);
```

위 두 호출은 동일한 메서드에 대한 호출이므로 인터셉터 목록을 재사용할 수 있다.

하지만 전달받은 인자는 서로 다르고, 인터셉터 체인의 실행 상태를 나타내는 `currentIndex`도 각각 관리해야 한다.

따라서 인터셉터 목록을 재사용하더라도 MethodInvocation 구현 객체는 별도로 생성한다.

<a href="./images/28_invocation_chain_reuse.png"><img src="./images/28_invocation_chain_reuse.png" alt="서로 다른 MethodInvocation 객체가 동일한 인터셉터 체인을 참조하는 구조" width="560"></a>

### 6.8 정적 Pointcut과 동적 Pointcut

Pointcut의 적용 조건에 따라 클래스와 메서드 정보만으로 적용 여부를 판단할 수 있는 경우와 실제 메서드 호출 시 전달되는 인자까지 확인해야 하는 경우가 존재한다.

#### 정적 Pointcut(Static Pointcut)

클래스와 메서드 정보만으로 적용 여부를 판단할 수 있는 Pointcut이다.

```java
@Transactional
public void transfer(int amount) { }
```

위 메서드에 트랜잭션 관리 기능을 적용할 것인지 판단할 때는 `amount`의 값이 필요하지 않다.

```java
transfer(1000);     // 적용
transfer(1000000);  // 적용
```

두 호출 모두 `@Transactional`이 선언된 동일한 메서드이므로 부가 기능의 적용 여부가 달라지지 않는다.

#### 동적 Pointcut(Dynamic Pointcut)

실제 메서드 호출 시 전달되는 인자 등의 정보까지 확인하여 적용 여부를 판단하는 Pointcut이다.

예를 들어 100만 원 이상의 계좌 이체에 대해서만 추가적인 보안 검사 기능을 적용하는 Pointcut을 직접 구현하였다고 가정해 보자.

```java
transfer(1000);     // 추가 보안 검사 미적용
transfer(1000000);  // 추가 보안 검사 적용
```

동일한 메서드라도 실제 전달되는 인자에 따라 적용 여부가 달라진다.

| 구분 | 정적 Pointcut | 동적 Pointcut |
|---|---|---|
| 판단에 필요한 정보 | 클래스 및 메서드 정보 | 실제 호출 인자 등 추가 정보 |
| 동일 메서드의 적용 여부 | 동일 | 호출마다 달라질 수 있음 |
| 예시 | 특정 어노테이션 존재 여부 | 특정 금액 이상인지 검사 |

동적 Pointcut에서도 인터셉터 체인을 캐싱할 수 있지만, 해당 Interceptor를 실제로 실행할지에 대한 최종적인 조건 검사는 호출할 때마다 수행해야 한다.

### 6.9 현재까지의 프록시 내부 구조 정리

<a href="./images/29_proxy_internal_structure.png"><img src="./images/29_proxy_internal_structure.png" alt="학습용 클래스를 기준으로 표현한 Spring AOP의 내부 구조" width="500"></a>

각 객체의 역할을 구분하면 다음과 같다.

| 구성 요소 | 역할 |
|---|---|
| Proxy | 클라이언트의 메서드 호출을 받아 호출 처리 객체에 전달 |
| ProxyHandler | 원본 객체와 인터셉터 목록을 확보하고 MethodInvocation을 생성하여 실행 시작 |
| AdvisedSupport | 원본 객체 관련 정보, Advisor 목록, 인터셉터 체인 등을 관리 |
| Advisor | 부가 기능을 적용할 조건과 실제 부가 기능 제공 |
| MethodInvocation | 인터셉터 체인과 원본 메서드의 실행을 관리하고 직접 호출 |
| Interceptor | 부가 기능을 수행하고 다음 실행을 진행할 시점과 여부를 결정 |
| Target | 실제 핵심 기능 수행 |

---

## 7. Spring AOP를 사용하는 방법

지금까지 Spring AOP의 내부 구조와 프록시의 생성 및 동작 원리에 대해 알아보았다.

결국 Spring AOP를 이용하여 부가 기능을 적용하기 위해서는 적용 대상을 판단하는 Pointcut과 실제 수행할 부가 기능인 Advice를 정의해야 한다.

Spring AOP에서는 개발자가 Advisor를 직접 구성하여 등록할 수도 있으며, `@Aspect` 등의 어노테이션을 이용하여 보다 편리하게 적용 조건과 부가 기능을 정의할 수도 있다.

### 7.1 Advisor 직접 구성 및 등록

메서드가 실행되기 전후에 로그를 출력하는 부가 기능을 직접 구현한다고 가정해 보자.

먼저 `MethodInterceptor` 인터페이스를 구현하여 실제 부가 기능을 정의한다.

```java
public class LoggingInterceptor implements MethodInterceptor {

    @Override
    public Object invoke(MethodInvocation invocation)
            throws Throwable {

        System.out.println("메서드 실행 전");

        Object result = invocation.proceed();

        System.out.println("메서드 실행 후");

        return result;
    }
}
```

이후 부가 기능의 적용 조건을 정의하고, 해당 Interceptor와 함께 Advisor 객체를 구성하여 Bean으로 등록한다.

```java
@Configuration
@EnableAspectJAutoProxy
public class AopConfig {

    @Bean
    public Advisor loggingAdvisor() {

        AspectJExpressionPointcut pointcut =
            new AspectJExpressionPointcut();

        pointcut.setExpression(
            "execution(* com.example.service..*(..))"
        );

        return new DefaultPointcutAdvisor(
            pointcut, new LoggingInterceptor()
        );
    }
}
```

위 Pointcut 표현식은 `com.example.service` 패키지와 하위 패키지에 속하는 타입의 메서드 실행을 적용 대상으로 지정한다.

`DefaultPointcutAdvisor`를 이용하여 Pointcut과 Interceptor를 하나의 Advisor 객체로 구성하고, `@Bean`을 통해 Spring 컨테이너에 등록한다.

이후 자동 프록시 생성기가 해당 Advisor를 이용하여 적용 대상 Bean을 판단하고 프록시를 생성한다.

`@EnableAspectJAutoProxy`는 자동 프록시 생성 기능을 활성화하기 위해 사용하며, Spring Boot에서는 관련 자동 설정을 통해 활성화될 수도 있다.

### 7.2 @Aspect를 이용한 AOP 적용

앞의 방식처럼 Advisor를 직접 생성하고 설정할 수도 있지만, Spring은 개발자가 적용 조건과 부가 기능을 보다 편리하게 정의할 수 있도록 `@Aspect`와 관련 어노테이션을 지원한다.

```java
@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* com.example.service..*(..))")
    public Object logging(ProceedingJoinPoint joinPoint)
            throws Throwable {

        System.out.println("메서드 실행 전");

        Object result = joinPoint.proceed();

        System.out.println("메서드 실행 후");

        return result;
    }
}
```

위 코드는 앞에서 Advisor를 직접 등록한 예시와 동일한 부가 기능을 적용하기 위한 코드이다.

| 구성 요소 | 역할 |
|---|---|
| `@Component` | 해당 클래스의 객체를 Spring Bean으로 관리하도록 지정 |
| `@Aspect` | AOP의 적용 조건과 부가 기능을 정의하는 클래스임을 나타냄 |
| `@Around` | 메서드 호출 전후에 적용할 부가 기능과 적용 조건을 정의 |
| `execution(...)` | 부가 기능을 적용할 메서드에 대한 조건 표현식 |
| `ProceedingJoinPoint` | 현재 메서드 호출의 정보를 제공하고 호출을 이어서 진행할 수 있도록 함 |

`ProceedingJoinPoint`의 `proceed()`는 앞에서 공부한 `MethodInvocation`의 `proceed()`와 연결되어 현재 호출을 이어서 진행하는 역할을 한다.

즉, 개발자는 MethodInterceptor를 직접 구현하지 않아도 유사한 방식으로 부가 기능을 정의할 수 있다.

### 7.3 @Aspect와 Advisor의 관계

`@Aspect`를 이용한 코드에서는 개발자가 직접 Advisor 객체를 생성하지 않는다.

하지만 내부적으로는 Spring이 `@Aspect` 클래스와 `@Around` 등의 어노테이션에 정의된 정보를 이용하여 Advisor를 구성한다.

개발자가 작성한 Aspect 클래스 자체가 MethodInterceptor를 구현하는 것은 아니며, Spring이 해당 부가 기능을 인터셉터 체인에서 실행할 수 있도록 필요한 객체를 구성한다.

<a href="./images/30_aspect_vs_advisor.png"><img src="./images/30_aspect_vs_advisor.png" alt="Advisor 직접 등록과 @Aspect를 이용한 Advisor 구성 비교" width="560"></a>

두 방식은 Advisor를 구성하는 방법에 차이가 있을 뿐, 이후 프록시의 생성 및 메서드 호출 처리 과정에서는 앞에서 공부한 Spring AOP의 동작 구조를 이용한다.

### 7.4 주요 Advice 종류

앞에서는 실제 메서드의 실행 전후에 작업을 수행하고 메서드의 실행 여부도 제어할 수 있는 `@Around`를 사용하였다.

하지만 모든 부가 기능에서 메서드 호출 전체를 제어해야 하는 것은 아니다.

Spring AOP는 부가 기능을 적용할 시점에 따라 다음과 같은 어노테이션을 제공한다.

| 어노테이션 | 부가 기능을 수행하는 시점 및 특징 |
|---|---|
| `@Before` | 메서드 실행 전 |
| `@AfterReturning` | 메서드가 정상적으로 종료되었을 때 |
| `@AfterThrowing` | 메서드에서 예외가 발생하여 종료되었을 때 |
| `@After` | 정상 종료와 예외 발생 여부에 관계없이 실행 종료 후 |
| `@Around` | 메서드 호출 전후의 동작 및 호출 자체를 제어 |

`@Around`는 가장 유연하게 메서드 호출을 제어할 수 있지만, 단순히 메서드 호출 전이나 정상 종료 후에 특정 작업을 수행하려는 경우라면 목적에 맞는 다른 Advice를 사용할 수도 있다.

---

## 8. Spring AOP를 활용한 기능 — @Transactional

Spring은 앞서 알아본 AOP 구조를 이용하여 개발자들이 자주 필요로 하는 부가 기능들을 미리 구현해 놓았다.

대표적인 예시가 트랜잭션 관리 기능이다.

```java
@Transactional
public void transfer() {
    // 계좌 이체 로직
}
```

개발자는 `@Transactional`이라는 어노테이션만 선언하더라도 트랜잭션 관리 기능을 적용할 수 있다.

그렇다면 개발자가 직접 Advisor를 등록하거나 `@Aspect`를 작성하지 않았는데 어떻게 Spring AOP가 동작할 수 있을까?

### 8.1 트랜잭션 Advisor 등록

Spring은 트랜잭션 관리 기능을 적용하기 위한 Advisor와 Interceptor를 미리 구현해 놓았다.

트랜잭션 관리 기능을 활성화하면 내부적으로 `ProxyTransactionManagementConfiguration` 등의 설정 클래스가 트랜잭션 관리에 필요한 객체들을 Bean으로 등록한다.

실제 설정 코드를 단순화하면 다음과 같다.

```java
@Configuration
public class ProxyTransactionManagementConfiguration {

    @Bean
    public BeanFactoryTransactionAttributeSourceAdvisor
            transactionAdvisor(
                    TransactionAttributeSource source,
                    TransactionInterceptor interceptor) {

        BeanFactoryTransactionAttributeSourceAdvisor advisor =
            new BeanFactoryTransactionAttributeSourceAdvisor();

        advisor.setTransactionAttributeSource(source);
        advisor.setAdvice(interceptor);

        return advisor;
    }
}
```

트랜잭션용 Advisor 객체를 생성하고 트랜잭션 적용 여부를 판단하기 위한 정보를 설정하며, 실제 부가 기능을 수행할 `TransactionInterceptor` 객체를 연결한 후 Bean으로 등록한다.

이렇게 등록된 Advisor는 일반적인 Spring AOP의 자동 프록시 생성 과정에서 사용된다.

<a href="./images/31_transaction_advisor.png"><img src="./images/31_transaction_advisor.png" alt="트랜잭션 관리 기능 활성화와 Advisor 등록 및 프록시 생성" width="560"></a>

`@Transactional` 어노테이션 자체에 프록시를 생성하는 로직이나 트랜잭션을 관리하는 로직이 존재하는 것은 아니다.

Spring이 미리 등록한 트랜잭션 Advisor의 적용 조건을 판단하기 위한 정보로 사용되는 것이다.

| 구성 요소 | 역할 |
|---|---|
| `@Service` | Spring이 관리할 Bean 후보로 지정 |
| `@Transactional` | 트랜잭션 관리에 대한 설정 정보 제공 |
| 트랜잭션 Advisor | 적용 조건과 부가 기능 제공 |
| Spring AOP | 조건을 확인하고 프록시 생성 및 메서드 호출 처리 |

`@EnableTransactionManagement`는 이러한 트랜잭션 관리 기능에 필요한 구성 요소들을 활성화한다. Spring Boot에서는 관련 자동 설정 조건이 충족되면 이를 자동으로 활성화해 준다.

**결국 개발자가 `@Transactional`만 선언하여 부가 기능을 적용할 수 있는 이유는 Spring에서 필요한 Advisor와 Interceptor를 미리 구현하고 등록해 주기 때문이다.**

### 8.2 TransactionInterceptor와 TransactionManager

`TransactionInterceptor`는 실제 트랜잭션 관리 기능을 수행하기 위해 별도의 TransactionManager를 이용한다.

<a href="./images/32_transaction_manager.png"><img src="./images/32_transaction_manager.png" alt="TransactionInterceptor와 TransactionManager, MethodInvocation의 역할" width="560"></a>

일반적인 동기 방식의 트랜잭션 관리에서는 `PlatformTransactionManager`라는 공통 인터페이스를 이용한다.

Spring에서 제공하는 대표적인 구현 클래스에는 `JpaTransactionManager`, `DataSourceTransactionManager` 등이 존재한다.

이러한 구조를 사용하는 이유 역시 메서드 호출을 제어하는 책임과 실제 트랜잭션 관리 작업을 수행하는 책임을 분리하기 위해서이다.

TransactionManager의 구체적인 동작 방식, 영속성 컨텍스트와 트랜잭션의 관계, 전파 속성, 격리 수준, 롤백 조건 등의 내용은 별도의 트랜잭션 관련 문서에서 다룬다.

---

## 9. Spring AOP 사용 시 주의사항

Spring AOP는 프록시 객체를 기반으로 동작하기 때문에 프록시 패턴과 프록시 클래스의 생성 방식으로 인해 발생하는 제약사항이 존재한다.

### 9.1 Self-Invocation(자기 호출)

다음과 같은 Service가 존재한다고 가정해 보자.

```java
@Service
public class UserService {

    public void register() {
        saveUser();
    }

    @Transactional
    public void saveUser() {
        // 사용자 저장 로직
    }
}
```

외부 객체에서 다음과 같이 호출한다.

```java
userService.register();
```

`UserService`에는 `@Transactional`이 붙은 메서드가 존재하므로 Spring은 해당 Bean에 대한 프록시를 생성할 수 있다.

따라서 외부에서 `register()`를 호출하면 프록시를 거쳐 실제 객체의 `register()`가 실행된다.

하지만 실제 객체의 `register()` 내부에서 `saveUser()`를 호출하는 경우에는 프록시를 거치지 않는다.

```java
public void register() {
    this.saveUser();
}
```

이때 `this`는 프록시 객체가 아니라 현재 메서드를 실행하고 있는 원본 `UserService` 객체를 의미하기 때문이다.

<a href="./images/33_self_invocation.png"><img src="./images/33_self_invocation.png" alt="외부에서 직접 호출하는 경우와 자기 호출의 차이" width="580"></a>

이처럼 동일한 객체 내부에서 다른 메서드를 호출하여 프록시를 거치지 않게 되는 문제를 Self-Invocation 문제라고 한다.

프록시의 메서드 호출 처리 과정 자체를 거치지 않기 때문에 `saveUser()`에 대한 인터셉터 체인도 조회되지 않고 TransactionInterceptor도 실행되지 않는다.

따라서 Spring AOP에서는 단순히 메서드에 어노테이션이 붙어 있다는 사실만으로 부가 기능이 적용되는 것이 아니라, **해당 메서드의 호출이 실제로 프록시를 거쳐야 한다.**

동일한 객체 내부에서 다른 메서드를 호출하면 프록시를 거치지 않고 원본 객체의 메서드가 직접 실행된다.

따라서 메서드 자체는 정상적으로 실행되지만, 프록시를 거치지 않았기 때문에 해당 메서드에 적용하려던 부가 기능은 실행되지 않는다.

단, 외부 메서드에서 이미 트랜잭션을 시작했다면 내부 메서드도 기존 트랜잭션 내에서 실행될 수 있다.

대표적인 해결 방법은 부가 기능을 적용하고 싶은 메서드를 다른 Bean으로 분리하여 해당 Bean의 프록시를 통해 호출하도록 하는 것이다.

### 9.2 private 메서드와 final 메서드

Spring에서 CGLIB 방식으로 프록시를 생성하는 경우 원본 클래스의 하위 클래스를 생성하고 메서드를 오버라이딩하는 방식을 이용한다.

```java
@Service
public class UserService {

    @Transactional
    public void saveUser() {
        // 사용자 저장 로직
    }
}
```

CGLIB로 생성한 프록시 클래스를 단순화하면 다음과 같다.

```java
class UserServiceProxy extends UserService {

    @Override
    public void saveUser() {
        // 프록시의 메서드 호출 처리
    }
}
```

하지만 Java에서 `private` 메서드는 하위 클래스에서 오버라이딩할 수 없으며, `final` 메서드 역시 오버라이딩할 수 없다.

따라서 CGLIB는 이러한 메서드의 호출을 가로채도록 프록시를 구성할 수 없다.

<a href="./images/34_override_limits.png"><img src="./images/34_override_limits.png" alt="CGLIB의 메서드 오버라이딩 가능 여부 비교" width="500"></a>

따라서 다음과 같이 `private` 메서드에 `@Transactional`을 선언하더라도 일반적인 프록시 기반 트랜잭션 관리 기능이 별도로 적용되지 않는다.

```java
@Transactional
private void saveUser() {
    // 사용자 저장 로직
}
```

CGLIB 기반 프록시의 메서드 접근 및 오버라이딩 가능 여부를 정리하면 다음과 같다.

| 메서드 종류 | 오버라이딩 | AOP 적용 가능 여부 |
|---|:---:|:---:|
| public | O | 가능 |
| protected | O | 가능 |
| package-private | 조건부 가능 | 조건부 가능 |
| private | X | 불가능 |
| final | X | 불가능 |
| static | X | 불가능 |

Spring Framework 6.0 이후에는 클래스 기반 트랜잭션 프록시에서 `protected` 및 접근 가능한 package-private 메서드에도 기본적으로 `@Transactional`을 적용할 수 있다.

JDK Dynamic Proxy는 상속 방식이 아니라 인터페이스를 구현하는 방식이므로 위와 같은 CGLIB의 제약사항이 그대로 적용되는 것은 아니다. JDK Dynamic Proxy에서는 프록시가 제공하는 인터페이스의 public 메서드를 통해 호출해야 한다.

---

## 10. Spring AOP 전체 동작 과정 정리

지금까지 알아본 Spring AOP의 동작 과정을 크게 애플리케이션 실행 초기의 프록시 생성 과정과 실제 메서드 호출 과정으로 나눌 수 있다.

### 10.1 애플리케이션 초기화 및 프록시 생성 과정

<a href="./images/35_proxy_creation_summary.png"><img src="./images/35_proxy_creation_summary.png" alt="BeanDefinition 등록부터 프록시 생성 및 의존성 주입까지의 전체 과정" width="580"></a>

프록시가 필요한 Bean의 일반적인 생성 과정이다. 적용 가능한 Advisor가 없다면 원본 객체가 그대로 사용된다.

### 10.2 실제 메서드 호출 과정

<a href="./images/36_method_execution_summary.png"><img src="./images/36_method_execution_summary.png" alt="프록시, 호출 처리 객체, MethodInvocation, TransactionInterceptor를 통한 메서드 호출 과정" width="620"></a>

TransactionInterceptor만 적용된 일반적인 동기 방식의 메서드 호출 예시이다.

### 10.3 주요 구성 요소 및 역할

| 구성 요소 | 역할 |
|---|---|
| AOP | 핵심 기능과 횡단 관심사를 분리하여 개발하는 방식 |
| Spring AOP | 프록시를 기반으로 AOP를 사용할 수 있도록 Spring이 구현한 기능 |
| Proxy | 실제 객체 대신 요청을 받아 메서드 호출 처리 |
| Target | 실제 핵심 기능을 수행하는 원본 객체 |
| Join Point | 부가 기능을 적용할 수 있는 실행 지점. Spring AOP에서는 메서드 실행 |
| Advisor | 적용 조건과 부가 기능을 연결하여 관리 |
| Pointcut | 클래스와 메서드가 부가 기능의 적용 대상인지 판단하는 조건 |
| Advice | 적용하고자 하는 부가 기능 |
| Interceptor | 메서드 호출을 가로채어 부가 기능을 수행하는 Advice의 한 형태 |
| MethodInvocation | 현재 호출 정보를 관리하고 Interceptor 및 원본 메서드를 직접 실행 |
| Interceptor Chain | 현재 메서드에 적용할 Interceptor들의 순서가 정해진 목록 |
| AdvisedSupport | 원본 객체 관련 정보, Advisor 목록 및 인터셉터 체인 등을 관리 |
| 호출 처리 객체 | 원본 객체와 인터셉터 목록을 확보하고 MethodInvocation을 생성하여 실행 시작 |
| Aspect | 하나의 횡단 관심사에 대한 부가 기능과 적용 조건 등을 묶어 정의한 것 |
| AutoProxyCreator | Advisor를 이용하여 적용 대상 Bean의 프록시를 자동으로 생성 |
| BeanPostProcessor | Bean 초기화 전후에 추가적인 처리를 할 수 있도록 제공되는 인터페이스 |

### 10.4 정리

Spring AOP는 단순히 프록시 객체를 자동으로 생성해 주는 기능만을 의미하는 것은 아니다.

프록시 패턴을 기반으로 부가 기능을 적용할 대상을 판단하고, 필요한 프록시 객체를 생성하며, 메서드 호출 시 적절한 부가 기능이 수행되도록 하는 일련의 기능을 제공한다.

Spring AOP에서는 이러한 기능을 범용적으로 사용할 수 있도록 각각의 책임을 분리하였다.

프록시를 생성하고 관리하는 기능은 Spring AOP에서 공통적으로 제공하며, 어떤 객체와 메서드에 부가 기능을 적용할 것인지는 Pointcut을 이용하여 판단한다. 실제 부가 기능은 Advice나 Interceptor로 분리하여 구현할 수 있다.

또한 MethodInvocation이라는 객체를 이용하여 Interceptor의 실행 순서와 원본 메서드의 호출을 관리하며, 각각의 Interceptor는 다른 Interceptor나 원본 객체의 구체적인 구현에 직접 의존하지 않고도 부가 기능을 수행할 수 있다.

따라서 새로운 부가 기능을 적용할 때마다 프록시 클래스를 직접 구현하거나 기존의 프록시 생성 기능을 수정할 필요 없이, 적용 조건과 부가 기능을 정의하면 된다.

Spring은 이러한 AOP 구조를 활용하여 `@Transactional`, `@Cacheable` 등의 기능도 제공하고 있다.

---

## 참고 자료

**Spring 공식 문서**

- [AOP Concepts](https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html)
- [Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)
- [Spring Boot - Aspect-Oriented Programming](https://docs.spring.io/spring-boot/reference/features/aop.html)
- [Pointcut API](https://docs.spring.io/spring-framework/reference/core/aop-api/pointcuts.html)
- [Advice API](https://docs.spring.io/spring-framework/reference/core/aop-api/advice.html)
- [Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html)
- [Bean Lifecycle](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html)
- [Container Extension Points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html)

**Spring Framework 소스 코드**

| 클래스 | 확인할 수 있는 내용 |
|---|---|
| [ReflectiveMethodInvocation](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/ReflectiveMethodInvocation.java) | proceed() 및 인터셉터 체인 실행 |
| [AdvisedSupport](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/AdvisedSupport.java) | 프록시 설정 정보와 인터셉터 체인 캐싱 |
| [DefaultAdvisorChainFactory](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/DefaultAdvisorChainFactory.java) | Advisor를 이용한 Interceptor 선택 |
| [CglibAopProxy](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/CglibAopProxy.java) | DynamicAdvisedInterceptor 및 호출 처리 |
| [AbstractAutoProxyCreator](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/autoproxy/AbstractAutoProxyCreator.java) | Bean 후처리 및 프록시 생성 |
| [AbstractAdvisorAutoProxyCreator](https://github.com/spring-projects/spring-framework/blob/main/spring-aop/src/main/java/org/springframework/aop/framework/autoproxy/AbstractAdvisorAutoProxyCreator.java) | 적용 가능한 Advisor 탐색 |
| [ProxyTransactionManagementConfiguration](https://github.com/spring-projects/spring-framework/blob/main/spring-tx/src/main/java/org/springframework/transaction/annotation/ProxyTransactionManagementConfiguration.java) | 트랜잭션 Advisor 등록 |
