### 메세지 기반 Spring Integration 적용

트래픽이 높을 경우 애플리케이션에 과부하가 된다는 것을 알게되었습니다. <br/>
Spring Integration을 사용하여 메세지 기반 비동기 처리방식을 알게되었고 비동기 처리를 적용하여 API의 처리량을 늘려보았습니다.

🔗[[Spring Integration 개발 과정](https://github.com/ReadnThink/SNS_project/issues/32)](https://github.com/ReadnThink/SNS_project/issues/32)

![image](https://github.com/ReadnThink/architecture_study_project/assets/103480627/48675724-ad16-4440-8262-70d25be0f6c5)


### ExecutorChannel

Spring Integration의 ExecutorChannel을 사용해 Create, Update, Delete 작업시 비동기 처리를 하여 API의 처리량과 속도를 늘렸습니다.

### ThraedPool을 재정의

ThreadPool을 재정의하고 ExecutorChannel에서 사용할 수 있게 주입해주었습니다.
ThreadPool의 동작을 알게되었고  QueueCapacity 설정에 대한 장단점을 알게되었습니다.

### TransactionManager

TransactionSynchronizationManager, ThreadLocal을 사용하여 트랜잭션 성공시 Event 발행하여 트랜잭션을 동기화 하였습니다.

### CQRS적용

**Flow (SpringIntegration + Kafka)**

![image](https://github.com/ReadnThink/architecture_study_project/assets/103480627/2c53b6e1-2c77-4d3b-8ef4-974359449897)

### Read 모듈, CUD 모듈 분리

데이터 조작과 조회만하는 쿼리를 분리하여 성능과 확장성을 최대화하였습니다.<br/>

기존 아키텍처에서는 DB를 조회, 변경시 동일한 데이터 모델을 사용합니다. <br/>
이 구조는 기본적인 CRUD 작업에 적합합니다. <br/>
더 복잡한 애플리케이션에서는 레이어드 아키텍처를 사용하기 어려울 수 있습니다. <br/>
조회 작업이 많은 서비스의 특성상 CQRS를적용하여 해결할 수 있습니다.<br/>
사용빈도가 높은 조회 작업을 별도의 모델로 분리하여 요청을 분산할 수 있습니다.<br/>

![image](https://github.com/ReadnThink/architecture_study_project/assets/103480627/878124fc-d1f2-4426-997f-71f35bd6d05d)

### Spring (Kafka, Integration) 를 이용한 비동기식 모듈 통신

Spring Integration의 메세징을 이용해 커맨드를 발행하고, 트랜잭션 성공시 Producer에 Event를 발행하여 Kafka Consumer를 통해 받아 후처리를 하게 적용했습니다. <br/>
이 구조의 장점은 커맨드 발행 이후에는 비동기 처리로 정의한 스레드풀을 활용하여 cpu활용도가 향상되고 API처리량과 응답 시간이 짧아진다는 것입니다.