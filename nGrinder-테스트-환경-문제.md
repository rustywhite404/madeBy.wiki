### 문제상황

`nGrinder`로 부하테스트를 진행하는데, **단순 상품 조회 기능**인데도 Vusers 수가 6 이상이 되면 실패율이 너무 높아졌다.  

<details><summary>1분에 4명, 6명, 1000명의 VUsers 를 기준으로 TPS 조회</summary>

![image.png](https://i.imgur.com/aideStc.png)
        
![image.png](https://i.imgur.com/NwfyDPr.png)
        
![image.png](https://i.imgur.com/Gcmf2kd.png)
</details>

실제 커머스 서비스라고 생각하면 TPS도 너무 낮고, 한계 상황에서의 Error 발생률이 너무 높다.  
 Error가 발생하는 최대 부하 상황도 너무 적은 Vusers부터 시작된다. 

---

### 시도해 본 방법 : 1차 → 실패

- nGrinder에서 로그를 확인해보니 Error는 모두 ConnectException였다.
DB에 연결하는 부분에서 병목이 생긴 것인가 싶어 스레드 수나 커넥션 풀 사이즈 등을 늘려보았지만 결과는 비슷했다.
    
    ```java
    java.net.ConnectException: Connection refused
    	at org.apache.hc.core5.reactor.InternalConnectChannel.onIOEvent(InternalConnectChannel.java:64)
    	at org.apache.hc.core5.reactor.InternalChannel.handleIOEvent(InternalChannel.java:51)
    	at org.apache.hc.core5.reactor.SingleCoreIOReactor.processEvents(SingleCoreIOReactor.java:179)
    	at org.apache.hc.core5.reactor.SingleCoreIOReactor.doExecute(SingleCoreIOReactor.java:128)
    	at org.apache.hc.core5.reactor.AbstractSingleCoreIOReactor.execute(AbstractSingleCoreIOReactor.java:85)
    	at org.apache.hc.core5.reactor.IOReactorWorker.run(IOReactorWorker.java:44)
    2025-01-03 13:44:37,550 ERROR java.util.concurrent.ExecutionException: java.net.ConnectException: Connection refused
    ```
    
    ```java
    datasource:
      hikari:
        maximum-pool-size: 100  # 최대 연결 수
          
    server:
    tomcat:
      max-threads: 500          # 최대 스레드 수
      accept-count: 500         # 대기 큐의 최대 연결 수
      connection-timeout: 2000 # 연결 타임아웃(ms)
      max-connections: 1000
    ```
    

---

### 이상한 점

- 다른 서버와 통신을 하거나 복잡한 로직이 필요한 기능이 아니다. 
리팩토링을 할 여지도 없을 만큼 간단한 코드인데 이렇게까지 성능이 안 나온다면 다른 문제가 있겠다는 생각이 들었다.
    - **너무 간단한 코드**
        
        ```java
        public ProductsDto getProduct(Long productId) {
                // 1. Product 조회
                Products product = productsRepository.findById(productId)
                        .orElseThrow(() -> new MadeByException(MadeByErrorCode.NO_PRODUCT));
        
                // 2. ProductsDto로 변환하여 반환
                return ProductsDto.builder()
                        .id(product.getId())
                        .name(product.getName())
                        .image(product.getImage())
                        .description(product.getDescription())
                        .category(product.getCategory())
                        .build();
            }
        ```
        
- `K6`를 이용해서 같은 기능을 테스트 해 보니 VUsers를 10,000명으로 설정 해도 94%의 성공률이 나왔다. 5,000명대일 때는 100%였다.
    - **K6를 이용한 테스트 결과**
        
        ![image.png](https://i.imgur.com/eyN9sEp.png)
        

     ⇒ K6로는 훨씬 높은 TPS(약 1001)에서도 훨씬 성공률이 높다. 내가 마련해 둔 두 테스트 툴의 환경 차이를 곰곰이 생각해보자 문제의 원인을 알 것 같았다.  

---

### 시도해 본 방법 : 2차 → 성공

정확히는 성능 개선에 성공했다기 보다 병목 원인에 대한 추리가 맞았다. 

로컬에서 사용하던 nGrinder를 Docker 환경에서 사용해보려고 controller와 agent를 모두 Docker로 띄워두고 실행했더니 
네트워크 병목이 생겨서 성능이 떨어졌던 거였다. K6는 로컬 개발환경에서 바로 CLI로 실행해서 호스트의 전체 자원을 사용 할 수 있었다. 

로컬 nGrinder에서 다시 테스트를 진행하자 K6와 근사한 수치의 TPS와 성공률이 나왔다. 

- 로컬 nGrinder에서 Vusers 2,500명으로 TPS 테스트
    
    ![image.png](https://i.imgur.com/vtuBrHu.png)


> 💡  **Docker에서 nGrinder를 사용할 예정이라면 염두에 두어야 할 것** 
> - Docker 컨테이너는 기본적으로 가상 네트워크를 통해 호스트와 통신하므로 네트워크 지연과 처리량 감소가 발생할 수 있다(-> TPS 감소).  
    → Docker 컨테이너를 host 네트워크 모드로 실행하여 네트워크 오버헤드를 제거해야 한다.
> - 로컬에서는 nGrinder가 호스트 머신 전체 자원을 사용할 수 있지만, Docker는 컨테이너에 제한된 CPU와 메모리를 사용한다.  
→ 명시적으로 CPU와 메모리 리소스를 늘려주어야 한다.  
> - 그 밖에, Window 환경에서는 Docker Desktop이 VM을 이용해서 Docker를 실행하므로 가상화 오버헤드가 발생할 수 있음
