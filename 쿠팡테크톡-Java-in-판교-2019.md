* 테크톡 목적
  * 쿠팡의 Vision 과 쿠팡에서 하고 있는 백앤드 기술에 대한 공유
  * 우회적으로 쿠팡을 홍보하면서 리크루팅 목적도 함께 있음

* 주요 내용
  * MSA 와 서비스 구성 현황
    * 현재 쿠팡은 300+ 의 서비스가 있고 300+ 의 개발팀이 각각 1개씩 서비스를 담당
    * 현재는 모두 HTTP API 를 사용 중
    * 앞으로는 gRPC + Swagger 3.0 으로 가는 시도를 하는 중임
    * 너무 비젼과 포괄적인 내용이라 디테일하게 물어볼 부분은 없었음.
    * 발표자도 PoC 정도라고 밝힘.

   * 장애처리를 위한 방법
     * MSA 에서 장애 처리를 위해 Hystrix 사용
       * 굉장히 세부적으로 사용하고 있다고 하여 몇가지 문의
         * Circuit Breaker Option 은 어떻게 사용하고 있는가?
            * 기본 Option 을 사용하고 있음
            * 단, 강제 Open 기능을 가능하도록 열어 둠
         * 강제 Open 기능은 언제 사용하는가?
            * Application Method 또는 Application Server 이슈가 아닌 경우
            * Redis, 카산드라 또는 특정 DB 이슈가 발생하여 서비스 유지가 어려운 경우
            * 강제로 CB를 컨트롤 하고 있음.
         * 문서 상으로는 Thread pool 을 권장하고 실제 Pool size 를 작게 하라고 추천하고 있다. 그러나 이럴 경우 HystrixRejectedException 이 Fallback 보다 더 많이 발생해서 Pool size 를 늘릴 수 밖에 없는데 이때 size 의 계산은 어떻게 하는가?
           * 모니터링으로 결정한다. 
           * 쿠팡은 Hystrix 의 모든 metric 을 수집하고 있는데 그 중, Hystrix Active Thread 개수를 볼 수 있는 옵션이 있다.
           * 옵션을 통해 트래픽이 몰렸을 때, 늘어나는 Thread 개수 * 110% 정도로 설정해서 사용하고 있다.
         * QueueSize 나 Queue 에 대한 설정은 하고 있지 않은가?
           * 하지 않는다.
           * 필요없어서 안하는건 아니고 Queue Size 까지 줬을때는 복잡도가 올라간다고 판단하여 사용하고 있지 않다.

         * Hystrix Monitoring 은 Hystrix 에서 제공해주는 것을 사용하는가?
           * 아니다 별도 모니터링 툴이 있고 그쪽에 모든 metric 을 보내고 있다.
         * 그럼 쿠팡에서는 Hystrix 옵션은 세마포어와 Thread Pool 모두 사용하는가?
           * 그렇다, RestTemplate 과 같이 동기 , 블로킹 처리 하는 서비스에서는 Thread pool 을 사용한다.
           * 비동기 예를들어 Netty 를 사용하는 서비스에서는 세마포어를 사용하고 있다.
         * Thread Pool 은 공용을 쓰기 보다 각 서비스 단위로 나눠서 사용하는가?
           * 나눠서 사용하고 있다. 
           * 쿠팡에서 실서비스 나가기 전 검증 과정이 신기해서 문의 한 부분이 있음
         * 쿠팡의 실서비스 나가기전 검증 방법 
![](https://s3.ap-northeast-2.amazonaws.com/image.creaton60.com/coopang_kafka.png)

            * 쿠팡은 실서비스 나가기전 Kafka 를 통해 실 트래픽의 일부를 실 서비스와 동일하게 구성해놓은 환경에 보냄
            * 이 환경은 새로 나갈 feature 와 현재 운영중인 실제 DB 가 붙어 있음.
            * 이 환경에서 검증하고 이상이 없다면 나감.


          * 문의 사항
            * Kafka 가 죽거나 하면 어떻게 하는가 그럴 때 대응 방안이 있는가?
              * 맞다. 실제로 죽은 적이 있다. 그래서 예전에는 모든 서비스에서 Kafka Client 를 붙여서 테스트 환경으로 다 연결했으나
              * 이슈가 발생 후, 서비스의 앞단에서만 Kafka 를 붙여서 검증하고 있다.

            * AWS 기반인데 Kafka 를 직접 구축하지 않고 AWS 키네시스 와 같은 서비스는 사용하지 않았는가?
              * 아직 AWS의 여러 서비스를 조화롭게 쓰고 있는 단계는 아니다. 나중에 고려 할 수는 있다.
            * 논외의 질문이긴 한데 gRPC 를 반영한다고 하셨는데 gRPC 가 Protobuf 뿐만아니라 좀 더 성능이 좋은 Flatbuffer 도 지원하는걸로 
              알고 있다. 혹시 이 부분에 대해 고려해보셨는지 protobuf 로 가는 이유가 뭔지 궁금하다.
              * FlatBuffer 는 모르고 있었다. Protobuf 로 우선 해보는 단계라고 보면 되겠다.

* 요약
  * Hystrix 의 여러가지 Metric 을 걸어서 헤르메스 등을 통해 보면 더 자세하게 모니터링 할 수 있다고 생각이 듬
  * Hystrix 를 여러 method 에서 걸어야 할 경우 좀 더 세밀하게 Thread pool 이나 세마포어 설정이 가능할 것 같음.
  * force CB Control 도 필요하다면 써도 된다 생각이 듬.
  * Swagger 3.0 이 좋은가? 한번 살펴보면 좋을 듯 함.
  * Kafka 이용한 QA 는 아 저렇게도 할 수 있구나 정도로 이해하고 넘어가는게 좋겠음.