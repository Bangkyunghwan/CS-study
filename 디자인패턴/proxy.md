# 프록시 패턴 (Proxy Pattern)

## 1. 프록시 패턴이란?

프록시 패턴은 클라이언트가 실제 객체에 직접 접근하지 않고, 같은 인터페이스를 따르는 대리 객체(프록시)를 거쳐 접근하도록 하는 디자인 패턴이다. 

Proxy는 대리자라는 뜻으로, 원본 객체에 대한 접근을 대신 처리하는 객체를 프록시 객체라고 한다.

클라이언트는 실제 객체 대신 프록시 객체를 참조하고, 프록시 객체를 통해 실제 객체의 기능을 사용할 수 있다. 프록시 객체는 실제 객체에 대한 요청을 전달하기 전후에 추가적인 작업을 수행하거나, 필요에 따라 요청을 실제 객체에 전달하지 않을 수도 있다.

![프록시 적용 전후의 호출 관계](./images/proxy_flow.png)

실제 객체와 프록시 객체가 같은 인터페이스를 따르기 때문에 클라이언트는 실제 객체를 사용하는 것과 같은 방식으로 프록시 객체를 사용할 수 있다.

## 2. 프록시 패턴을 사용하는 이유

### 원본 객체를 수정하지 않고 부가 기능 추가

원본 객체가 외부 라이브러리에서 제공되는 객체처럼 직접 수정하기 어려운 경우, 프록시를 통해 기능 수행 전후에 추가적인 작업을 수행할 수 있다.

직접 수정할 수 있는 객체라도 본래의 기능과 부가 기능을 분리하기 위해 프록시를 사용할 수 있다. 로깅, 실행 시간 측정 등이 이에 해당한다.

### 접근 제어

원본 객체가 민감한 정보를 가지고 있거나 특정 사용자에게만 기능을 제공해야 하는 경우, 프록시에서 접근 권한이나 요청의 유효성을 검사한 뒤 원본 객체의 기능을 호출할 수 있다. 조건을 만족하지 않으면 호출하지 않는다.

### 지연 초기화 (Lazy Initialization)

인스턴스를 생성하는 비용이 크다면 처음에는 프록시 객체만 생성하고, 실제 객체의 기능이 필요한 시점에 원본 객체를 생성할 수 있다. 프록시만으로 처리할 수 있는 요청이라면 실제 객체의 생성을 미룰 수 있다.

### 원본 객체에 대한 호출 감소

같은 요청이 반복적으로 발생할 경우, 프록시가 이전 요청의 결과를 저장해 두었다가 반환할 수 있다. 프록시에서 처리할 수 있는 요청은 원본 객체까지 전달하지 않아도 되므로 원본 객체에 대한 호출 횟수와 부담을 줄일 수 있다. 캐싱이 대표적인 예이다.

### 원격 객체에 대한 접근

다른 서버에 존재하는 객체의 기능을 사용해야 하는 경우, 프록시가 원격 객체와의 통신을 대신 처리하도록 할 수 있다. 클라이언트는 원격 통신의 세부 구현을 직접 다루지 않고 프록시를 통해 기능을 호출한다.

이처럼 프록시는 원격 객체 접근, 보안, 캐싱, 유효성 검사, 지연 초기화, 로깅 등 다양한 목적으로 사용된다.

## 3. 프록시 패턴의 구조 및 Java 코드 예시

![프록시 패턴의 구조](./images/proxy_structure.webp)

> 이미지 출처: [Refactoring Guru - 프록시 패턴](https://refactoring.guru/ko/design-patterns/proxy)

그림의 구조와 동일하게 실제 객체에 대한 접근 권한을 검사하는 프록시를 구현해 보자.

### ① ServiceInterface (공통 인터페이스)

```java
interface ServiceInterface {
    void operation();
}
```

실제 객체와 프록시 객체가 공통으로 제공하는 기능을 정의한다. 클라이언트는 이 인터페이스에 의존한다.

### ② Service (실제 객체)

```java
class Service implements ServiceInterface {

    @Override
    public void operation() {
        System.out.println("실제 서비스 기능 수행");
    }
}
```

실제 기능을 수행하는 클래스이다. 접근 권한을 검사하는 코드 없이 본래의 기능만 구현한다.

### ③ Proxy (프록시 객체)

```java
class Proxy implements ServiceInterface {

    private final Service realService;
    private final boolean hasAccess;

    public Proxy(Service realService, boolean hasAccess) {
        this.realService = realService;
        this.hasAccess = hasAccess;
    }

    private boolean checkAccess() {
        return hasAccess;
    }

    @Override
    public void operation() {
        if (checkAccess()) {
            realService.operation();
        } else {
            System.out.println("접근 권한이 없습니다.");
        }
    }
}
```

프록시 클래스는 실제 객체와 같은 인터페이스를 구현하고, 실제 객체에 대한 참조를 가진다.

클라이언트가 `operation()`을 호출하면 프록시는 먼저 `checkAccess()`를 통해 접근 권한을 확인하고, 권한이 있을 때만 실제 객체의 `operation()`을 호출한다.

실제 객체의 코드를 수정하지 않고도 접근 제어 기능을 추가할 수 있다. 위 예제의 권한 검사는 이해를 위해 단순화한 것으로, 실제 인증·인가 구현은 아니다.

### ④ Client (클라이언트)

```java
class Client {

    public void execute(ServiceInterface service) {
        service.operation();
    }
}
```

클라이언트는 구체적인 클래스가 아닌 공통 인터페이스에 의존한다. 따라서 실제 객체와 프록시 객체를 구분하지 않고 같은 방식으로 사용할 수 있다.

```java
Client client = new Client();
Service realService = new Service();

// 실제 객체를 직접 전달하는 경우
client.execute(realService);

// 프록시 객체를 전달하는 경우 (접근 허용)
client.execute(new Proxy(realService, true));

// 프록시 객체를 전달하는 경우 (접근 거부)
client.execute(new Proxy(realService, false));
```

실행 결과

```text
실제 서비스 기능 수행
실제 서비스 기능 수행
접근 권한이 없습니다.
```

클라이언트의 `execute()` 메서드를 수정하지 않고도 프록시 객체를 전달함으로써 접근 제어 기능을 적용할 수 있다.

## 4. 장점 및 단점

### 장점

- 실제 객체의 코드를 수정하지 않고 부가 기능을 추가하거나 접근을 제어할 수 있다.
- 실제 객체의 핵심 기능과 부가 기능을 분리할 수 있다.
- 공통 인터페이스를 사용하므로 클라이언트의 기능 사용 코드를 수정하지 않고 프록시를 적용할 수 있다.

### 단점

- 프록시 클래스와 객체가 추가되므로 코드 구조가 복잡해질 수 있다.
- 실제 객체에 접근하기 위해 프록시를 거치므로 추가적인 호출 비용이 발생할 수 있다.

## 5. Spring에서의 프록시 패턴 활용

Spring AOP는 핵심 기능과 공통 부가 기능을 분리하여 적용하기 위해 프록시 패턴을 활용한다.

대표적으로 `@Transactional`을 사용하면 일반적인 프록시 기반 트랜잭션 관리 환경에서 Spring이 해당 Bean의 프록시를 생성하고, 메서드 호출 전후에 트랜잭션 관리 기능이 수행되도록 한다.

Spring AOP의 프록시 생성 과정, Advisor, Interceptor, MethodInvocation 및 트랜잭션의 동작 원리는 Spring 섹터에서 별도로 정리한다.

<!-- Spring AOP 정리 파일 작성 후 실제 상대 경로로 링크 추가 -->
