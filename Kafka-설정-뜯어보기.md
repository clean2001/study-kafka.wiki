

```java
spring.config.activate.on-profile: auto-config
spring:
  kafka:
    bootstrap-servers: localhost:9092,localhost:9093,localhost:9094
    consumer:
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      auto-offset-reset: latest
      properties:
        spring.json.trusted.packages: "*"
        allow.auto.create.topics: false
    listener:
      concurrency: 1
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: 1
```

### spring.kafka.consumer.auto-offset-reset

컨슈머가 kafka에서 해당 topic의 메세지를 어디까지 구독했는지 저장하는게 offset이다.

해당 옵션은 **컨슈머가 처음으로 토픽을 읽거나 커밋된 오프셋이 유효하지 않을때 어디서부터 읽을지를 결정하는 설정이다.**

커밋된 오프셋이 있다면, 해당 설정은 무시된다.

해당 옵션이 가질 수 있는 값은 아래 3가지이다.

- earliest: 마지막 커밋 기록이 없을 경우, 가장 예전(낮은 번호 오프셋) 레코드부터 처리한다.
- latest: 마지막 커밋 기록이 없을 경우, 가장 최근(높은 번호 오프셋) 레코드부터 처리한다.
- none: 커밋 기록이 없을 경우 Exception을 던진다.

해당 옵션은 입력을 하지 않으면 자동으로 latest로 설정된다.

일반적으로 컨슈머를 운영할 때 이 옵션을 건드리는 경우가 드문데, 이렇게 되면 알게 모르게 데이터의 유실이 발생할 수도 있다.

earliest는 디버깅이나 재처리용으로 많이 사용되며

latest는 실시간 처리의 성격의 시스템에서 많이 사용된다.

![스크린샷 2025-07-08 오후 10.53.09.png](Kafka%20%E1%84%89%E1%85%A5%E1%86%AF%E1%84%8C%E1%85%A5%E1%86%BC%20%E1%84%84%E1%85%B3%E1%86%AE%E1%84%8B%E1%85%A5%E1%84%87%E1%85%A9%E1%84%80%E1%85%B5%2022a16b3e940c80189f34c6bda52bcc8c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-07-08_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.53.09.png)

### spring.kafka.properties.spring.json.trusted.packages

해당 설정은 Spring Kafka에서 JSON 메시지를 역직렬화(deserialization)할 때, 어떤 패키지의 클래스들을 신뢰할지 지정하는 설정이다.

Kafka에서 JSON 메시지를 수신할 때, 메시지를 Java 객체로 역직렬화하기 위해 클래스 이름을 로드한다.

이때 신뢰할 수 없는 클래스가 역직렬화되면 보안 문제가 발생할 수 있다.

Spring Kafka는 멸시적으로 허용된 패키지의 클래스만 역직렬화할 수 있게 제한하는 것이다.

### spring.kafka.producer.acks

해당 설정은 Kafka 프로듀서가 메시지를 브로커에 보낼 때,

메시지를 성공적으로 전송했다고 간주하기 위한 응답 수준을 설정하는 옵션이다.

0: 응답을 기다리지 않는다.

1: 리더 파티션이 받은 것만 확인하고 응답한다.

all, -1: 리더와 모든 ISR(복제본)에 메시지가 기록되어야 응답한다.

### spring.kafka.listener.concurrency

기본 값은 1.

동일한 리스너에 대해 여러 개의 스레드를 생성해서 **하나의 컨슈머 그룹 안에서 병렬로 처리되도록 한다.**

내부적으로 **컨슈머 컨테이너를 concurrency의 수만큼 생성**한다.

이 수는 토픽 파티션 수보다 크면 아무 의미 없다.

출처:

[https://blog.voidmainvoid.net/514](https://blog.voidmainvoid.net/514)