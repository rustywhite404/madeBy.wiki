### 시나리오

- 동시에 10,000명이 10개의 물건을 구매 시도한다. 10명은 구매 성공해야 하고, 9,900명은 구매 실패해야 한다. 
20% 이하의 결제 중 이탈, 20% 이하의 결제 실패가 발생한다.
- 데이터 정합성을 맞추기 위한 동시성 제어가 관건.

---

### 1차 설계

- 상품 상세페이지에 표기되는 각 옵션 별 재고 수량은 Redis와 DB에서 이중으로 관리한다.
- 사용자가 구매 버튼을 누르면 분산 락을 이용해서 재고를 임시로 예약 처리 → 예약된 재고는 제한된 시간 동안만 락 상태 → 결제가 완료되면 감소된 수량 만큼 DB의 실제 재고에서도 차감 / 결제에 실패하면 예약된 재고를 복구.
- Redisson의 `RMap`을 활용해서 `RMap<String, Integer>`: 상품 ID를 키로, 예약된 재고 수량을 값으로 사용.
- **TTL**: 예약된 재고는 Redisson의 `RMap`과 함께 Redis TTL로 자동 삭제되도록 설정.
- 코드
    
    ```java
    public boolean reserveStock(Long productInfoId, int quantity) {
            String lockKey = "lock:product_stock:" + productInfoId;
            RLock lock = redissonClient.getLock(lockKey);
    
            try {
                // 락 획득 시도
                if (!lock.tryLock(10, 5, TimeUnit.SECONDS)) {
                    return false; // 다른 스레드가 처리 중
                }
    
                // Redis에서 재고 확인 및 감소
                String redisKey = STOCK_KEY + productInfoId;
                Integer currentStock = (Integer) redissonClient.getBucket(redisKey).get();
    
                if (currentStock == null || currentStock < quantity) {
                    return false; // 재고 부족
                }
    
                // 재고 감소
                redissonClient.getBucket(redisKey).set(currentStock - quantity);
                return true;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return false;
            } finally {
                if (lock.isHeldByCurrentThread()) {
                    lock.unlock();
                }
            }
        }
    ```
    

<details><summary>테스트 결과(실패)</summary>  

    ```java
    (...) 
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 17
    결제 화면으로 진입: 주문 ID = 465, 결제 상태 = PENDING
    재고 예약 성공: productInfoId = 6, quantity = 1
    결제 완료: 주문 ID = 465, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 465
    결제 화면으로 진입: 주문 ID = 466, 결제 상태 = PENDING
    결제 완료: 주문 ID = 466, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 466
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 13
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 12
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 11
    결제 화면으로 진입: 주문 ID = 467, 결제 상태 = PENDING
    재고 예약 성공: productInfoId = 6, quantity = 1
    결제 완료: 주문 ID = 467, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 467
    (...) 
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 4
    결제 화면으로 진입: 주문 ID = 473, 결제 상태 = PENDING
    결제 완료: 주문 ID = 473, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 473
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 2
    재고 예약 성공: productInfoId = 6, quantity = 1
    결제 화면으로 진입: 주문 ID = 474, 결제 상태 = PENDING
    결제 완료: 주문 ID = 474, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 474
    결제 화면으로 진입: 주문 ID = 475, 결제 상태 = PENDING
    결제 완료: 주문 ID = 475, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 475
    결제 화면으로 진입: 주문 ID = 476, 결제 상태 = PENDING
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 0
    결제 완료: 주문 ID = 476, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 476
    재고 감소: productInfoId = 6, 감소량 = 1, 남은 재고 = 0
    재고 예약 성공: productInfoId = 6, quantity = 1
    결제 화면으로 진입: 주문 ID = 477, 결제 상태 = PENDING
    결제 완료: 주문 ID = 477, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 477
    결제 화면으로 진입: 주문 ID = 478, 결제 상태 = PENDING
    결제 완료: 주문 ID = 478, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 478
    결제 화면으로 진입: 주문 ID = 479, 결제 상태 = PENDING
    결제 완료: 주문 ID = 479, 결제 상태 = COMPLETED
    결제 성공: 주문 ID = 479
    
    성공한 주문 수: 40
    실패한 주문 수: 60
    
    재고를 초과하지 않도록 성공한 주문은 재고와 일치해야 합니다.  
    ==> expected: <60> but was: <40>
    Expected :60
    Actual   :40
    ```
  </details>


### 실패 원인 분석

> **🤔 나의 의도 :**   
락(`RLock`)을 통해 **재고 조회와 재고 감소 작업을 하나의 논리적 단위**로 묶고, 다른 스레드가 간섭하지 못하도록 한다.   
⇒ 락이 걸려있는 시간(5초) 동안은 다른 스레드가 데이터에 접근 할 수 없을 거라고 기대했음.  
즉, `락 획득 → 재고 조회 → 재고 감소/저장 → 락 해제` 가 독립적으로 보장 될 거라고 생각했다. 

> ✅**잘못 이해하고 있었던 점 :**  
> - 락 상태가 데이터에 대한 조회/수정 권한을 보장한다고 생각했다.  
⇒ 레디스 락은 작업 순서를 강제하지만 데이터와는 별개로 관리 된다. 따라서 락이 걸려있어도 다른 스레드가 데이터 조회/수정을 할 수 있다.  
> - 레디스는 단일 명령어(데이터 조회, 재고 감소, 저장) 각각은 즉시 반영되지만 **여러 명령어를 하나의 트랜잭션처럼 처리하려면 명령어들을 결합**해야 한다. `데이터 조회-재고 감소-저장`이 한 덩어리의 작업, 즉 **원자적으로 수행되지 않았기 때문**에 다른 스레드의 간섭이 생겼던 것이다.

>❗ 락 상태와 데이터 처리 권한이 별개로 동작한다는 것을 이해하는 데 시간이 좀 걸렸다. 아래와 같이 현실의 상황에 대입해서 생각해보니 이해가 쉬웠기에 기록해 둔다.   
⇒ 학생 A와 B는 지우개 하나를 같이 쓰고 있다. 그리고 수업을 들으며 필기를 해야 한다.  
> - A가 지우개를 쓰려고 가져왔다. A가 지우개를 가진 채로 필기를 한다.
> - B는 A가 지우개를 다 쓸 때까지 기다리며 필기를 한다. 지우개가 없어도 필기는 가능.
> - B가 지우개를 넘겨받는다.

### 대안

- 레디스 사용 1 : Pub/Sub 방식으로 비동기 처리 + Kafka 사용
- 레디스 사용 2 : Lua 스크립트로 원자적 처리

10,000명 정도의 트래픽은 레디스 단일 노드로도 충분히 처리가 가능하고, 재고 감소 로직 외에는 주문-결제 프로세스에서 동시성 문제가 발생할 여지가 적다. 특정 시간대에만 잠깐 트래픽이 몰리는 프로그램이므로 Lua 스크립트 방식으로도 충분히 처리 가능하겠다는 생각이 들었다. 대안1은 추후 더 많은 트래픽을 목표로 할 때 리팩토링 하며 도입해보기로 했다. 

---

### Redis + Lua 스크립트로 원자적 처리

- Lua스크립트로 재고 감소 코드
    
    ```java
    private boolean decrementStockWithLua(Long productInfoId, int quantity) {
            // Lua 스크립트 실행 로직
            String stockKey = "product_stock:" + productInfoId;
            String luaScript = """
                        local stockKey = KEYS[1]
                        local quantity = tonumber(ARGV[1])
                        local currentStock = tonumber(redis.call('GET', stockKey))
                        if currentStock == nil or currentStock < quantity then
                            return -1
                        end
                        local newStock = redis.call('DECRBY', stockKey, quantity) -- 재고 감소 후 남은 재고
                                            return newStock -- 남은 재고 반환
                    """;
    
            Object result = redissonClient.getScript().eval(
                    RScript.Mode.READ_WRITE,
                    luaScript,
                    RScript.ReturnType.INTEGER,
                    Collections.singletonList(stockKey),
                    quantity
            );
    
            if ((Long) result == -1) {
                log.info("재고 부족: productInfoId = {}, 요청 수량 = {}", productInfoId, quantity);
                return false;
            }
    
            log.info("[재고 감소 완료] 남은 재고 : {}", result);
            return true;
        }
    
        /**
         * 재고 예약 취소 (Redis 재고 복구)
         */
        public void cancelReservation(Long productInfoId, int quantity) {
            String redisKey = STOCK_KEY + productInfoId;
    
            String luaScript = """
                local stockKey = KEYS[1]
                local quantity = tonumber(ARGV[1])
                redis.call('INCRBY', stockKey, quantity)
                return 1
            """;
    
            redissonClient.getScript().eval(
                    RScript.Mode.READ_WRITE,
                    luaScript,
                    RScript.ReturnType.INTEGER,
                    Collections.singletonList(redisKey),
                    quantity
            );
            log.info("재고 복구 완료: productInfoId = {}, quantity = {}", productInfoId, quantity);
        }
    ```
    
- 테스트 결과(성공)
    
    ```java
    성공한 주문 수: 10
    실패한 주문 수(결제 실패): 0
    실패한 주문 수(재고 부족): 9989
    취소된 주문 수(결제 이탈): 1
    ``` 
  
    ![image.png](https://i.imgur.com/G7XGMJF.png)
    
    11개의 주문이 생성되었고, 10개의 결제 성공 로그와 1건의 결제 이탈 로그가 남았다. 
    
    ![image.png](https://i.imgur.com/l4PliJI.png)